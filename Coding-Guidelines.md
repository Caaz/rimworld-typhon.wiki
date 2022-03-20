In the interest of developing good code here, I've got some ground rules if you'd like to contribute. Right now, none of this is set in stone, and I would love to hear arguments to the contrary of anything I have here. They are open for conversation, as I don't consider myself an expert, just opinionated.

That said, it's my project, and I will die opinionated. I'll add to this as I go along.

# Commandments

## Rimworld code is not a guideline

Rimworld code exists, and while it has ways of doing things, and naming things, that doesn't mean this project needs to follow those ways. Nothing in rimworld is going to explode because I named a `JobDriver` `GetThisBread`. It'll execute it fine, it doesn't raise any warnings, so why bother following their pattern of `JobDriver_GetThisBread`

## Hungarian Notation at its worst must be avoided

Why bring up `JobDriver`s? Because (_probably, I haven't checked_) in Rimworld, every job driver is prefixed with the string `JobDriver_`, every `JobGiver`, prefixed with `JobGiver_`. This is unnecessary. C# is a typed language, using the wrong type will throw an error, we don't need to denote type in every class name.

## Commented code is dead code, remove it.

The point of using git is to keep track of the project's history. Should we ever need to grab old code that got changed, we can refer to that. It doesn't need to live in main. If commented code sticks around long enough, it goes stale and becomes not relevant, at a certain point it won't even make sense with the context around it, and at that point, what is it contributing, and when do we know it's not useful? Repo mold is all it is.

## Dependencies should be optional if possible

One of the neat things about patches is that we can enable optional features and defs if certain mods exist. Some players hate Vanilla Expanded Framework, for whatever reason. By making it a dependency, we exclude those players as potential users of the mod. 
As a developer, I don't want to have to re-write VEF features in this mod. Instead, we can design around the possibility of VEF not being enabled, and use VEF features only if they exist. This same mentality can be applied to any dependency. 