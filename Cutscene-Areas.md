# Cutscene Areas
## Overview
A `CutsceneArea` is a special class for representing levels inside of the game engine that functionally act as cutscenes. You can create and transition between cutscenes similarly to other level's in the game engine that are also extensions as a `GameArea`.

Cutscene area's hold an entity for reading a [cutscene script](../wiki/Cutscene-Scripts) at runtime, and another entity that then configures and displays a UI for navigating through the loaded cutscene.

Instantiating and creating a `CutsceneArea` does the following:
1. Setup a dummy player entity and load player/minimap assets to prevent a crash (unfortunate side effect of extending from `GameArea`).
2. Spawn a reader entity that reads a [cutscene script](../wiki/Cutscene-Scripts), parsing it to create a list of backgrounds and text boxes for the cutscene that need to be loaded.
3. Load background images required for cutscene.
4. Spawn a new entity for managing the UI of the cutscene (displaying background and text box, handling button clicks for navigating between textboxes, etc).

The area can be disposed of like a regular `GameArea` in order to unload assets no longer needed.

## Usage
### Instantiating
Like all other levels inside of the game engine, a `CutsceneArea` should be created and managed inside of `MainGameScreen`. Any instance of the class requires a path (as a `String`) to a [cutscene script](../wiki/Cutscene-Scripts) file relative to the resource root/asset folder.

For example,
```java
GameArea cutsceneArea = new CutsceneArea("cutscene-scripts/cutscene.txt");
cutsceneArea.create();
```
will instantiate and then create a new `CutsceneArea` which loads a script file from `cutscene-scripts/cutscene.txt`.

### Changing Level
In order to change to the next area, you'll need to add a listener to the area that detects when the cutscene has ended.

For example,
```java
cutsceneArea.getEvents().addListener("cutsceneFinished", (String key, Entity player) -> something());
```
will invoke a method named `something()` once it has detected the cutscene has finished (the player clicks 'next' button on final text box).

## What Cutscenes Mean to Players
Cutscenes, at any point, consist of a background and a text box. The text box contains a paragraph that is gradually typed out, and will contain information that builds on the story of the game. User's may click a button on the text box at any time to progress the cutscene. This renders the next text box, or, if there are none left, ends the cutscene. This may also change the background.

In short, cutscenes are an interactive method for telling the game's stories, and can be inserted before, between, and after regular gameplay levels to deliver exposition.

## UML for `CutsceneArea` and components
<img src="https://github.com/user-attachments/assets/b44d3372-d4c1-4cc1-82ad-b5ccc13e39aa" />
