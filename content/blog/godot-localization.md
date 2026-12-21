---
title: "Godot Localization with EditorTranslationParserPlugin"
description : Getting what I need from Godots localization system
draft: false
date: 2026-12-21
categories:
 - "programming"
tags:
 - "godot"
 - "gamedev"
---

Today, I had the pleasure of diving into Godot Localization for the first time. While the localization capabilities of Godot are new to me, it's not my first foray into internationalization. I was the localization owner for a large UnrealEngine project, including some very custom localization handling (namely, getting 'Author Once' localization retrofitted into a mature project), as well as handling localization for a few minecraft projects, which required full-round trip parsing between .po and .json formats.

Given my experience in Unreal, I had a few pre-conceptions about how I expected Localization to work in Godot, and how much work I would need to put in:
- I expected term gathering to be relatively easy
- I expected author-once (id based) localization to be possible
- I expected import/export to services like POEditor to be fairly painless

I found Godots localization system to be fairly good, but there were some sharp corners that required me to put in more effort than I expected. I will document that here, and my solution(s).

## Gathering Terms

Term gathering in Godot is handled inside of [Project Settings->Localization->Template Generation](https://docs.godotengine.org/en/latest/tutorials/i18n/localization_using_gettext.html#creating-the-po-template), here, you can specify the list of files which you want to gather terms from. 

**Sharp corner #1:** *You have to manually specify every single file which contains terms*. Every single GDScript file, scene file, etc. Manually. There is no ability to add a folder or glob pattern.

This is particularlly annoying, because even if you specify every folder in your project, there is no ability to specify those files in a future-forward format (e.g., cannot specify "all scene files in this folder"). This means that as you add new files, you will need to remember to go back and add them to the term generation list.

My solution was to implement two new felds inside of the project settings: A list of glob-strings for files to include in POT generation, and a list of glob-strings to ignore. At the time of writing, my settings look like this:

![alt text](/images/godot-localization/globs.png)

Then I customized the Editor Settings with a new button, which eventually calls `ProjectSettings.set_setting("internationalization/locale/translations_pot_files", ...)` with my files. This term-gathering plugins is currently private and internal, but I will likely clean it up and add it to my [Editor Tweaks](https://github.com/SirLich/godot-editor-tweaks) plugin later.

I also opened a [Godot Proposal](https://github.com/godotengine/godot-proposals/issues/15902) for glob-based POT generation, but I don't think it will go anywhere.

## Localizing Resources?

**Sharp corner #2:** *`.tres` files are not supported for term gathering*.

Godot term extraction is implemented by something called `EditorTranslationParserPlugin`. Godot ships with plugins for `.tscn` and `.gd` files -not for `.tres` files. What this means in practice is that resources like the following cannot easily be translated:

```gdscript
extends Resource
class_name Item

@export var item_name : String
@export var item_description : String
```

My project has many of these sort of files, with the english text written into the resources export fields. I don't necesarily view this as ideal, but it's what I have to work with.

### Plan #1: Make a EditorTranslationParserPlugin for tres files

This was fairly painless to do. There is a proposal/thread with some code you can [adapt here.](https://github.com/godotengine/godot/issues/73565).

The basic idea is that exported string fields will be treated as localizable text, for the purpose of term gathering.

But very quickly, I discovered that my plan was a bit annoying. If I had a resource called `FlameSword.tres`, I would need to manually update the name field to `FlameSword_name` and the description to `FlameSword_descrition`. This was busy work that I would need to repeat for every resource -old and new, and the pattern was always completely deterministic.

### Plan #2: A smart term-gathering plugin

The basic idea is that instead of relying on a one-size-fits all strategy for localizing resources, I could simply write custom term extraction for the string fields I needed.

I ended up with a resource like this, which I used as the base-class for all my data resources:


```gdscript
@tool

extends Resource
class_name LocalizableResource

@export var identifier : String

func _init() -> void:
	if Engine.is_editor_hint():
		return
	
	set_terms()

static func get_term_key(resource: Resource, term: String):
	var id = resource.identifier
	if id == "":
		push_error("Resource identifier is blank")
	
	return id + "_" + term
	
func set_terms():
	await Utils.wait_frame()
	
	var terms = get_terms()
	for term in terms:
		var key = LocalizableResource.get_term_key(self, term)
		var translation = TranslationServer.translate(key)
		if key != translation:
			print("Setting term: %s -> %s" % [key, translation])
		set(term, translation)
			
func get_terms() -> Array[String]:
	return []
```

And a child class would do something like this:

```gdscript

var name : String
var description: String

func get_terms() -> Array:
	return ["name", "description"]
```

Then, when gathering terms, I could automatically extract terms based on the identifier and property name.

```gdscript
func _customize_strings(strings: Array[PackedStringArray]) -> Array[PackedStringArray]:
	for file in Glob.find_files("*.tres"):
		strings.append_array(parse_file(file))
	return strings
```

There is a lot going on here, but the basic idea is that I declare an `identifier` field (I view this as an acceptable amount of work per-resource), which when combined with the terms, becomes a key like `FlameSword_name` automatically. 

During term extraction, I loop over all resource files, check if they inherit from `LocalizableResource`, and extract the terms. 

At runtime, I add some logic into `_init` which sets all of the localized variables to the correct values. 

## Addendum: Selecting Keys in Properties Panel

I was a bit suprised that there wasn't something like the [LOCTABLE](https://dev.epicgames.com/documentation/unreal-engine/text-localization-in-unreal-engine) workflow from Unreal Engine. Even after defining your terms in a PO or CSV file, there wasn't any way to reference one of those terms in a an exported string variable. If you wanted to reference a localized string by key, you just had to manually write the key into the export var. 

This is one point where I do feel that Godot could improve. I've seen a couple plugins and proposals, but nothing that seems like it has any real adoption.

## Closing Thoughts

Localization in Godot was pretty straight forward, and mostly aligned with my expectations. The lack of a default `EditorTranslationParserPlugin` for resource files came as a huge suprise, but I think it was a blessing in disguise, because my final solution was probably better anyways.