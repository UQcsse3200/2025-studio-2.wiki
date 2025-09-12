# Cutscene Scripts

## Overview
The script (text to use, backgrounds to use, etc.) of a cutscene is not defined in code, but rather in text files. These are special assets that are parsed to generate the sequencing of a cutscene at runtime.

### But Why?
This approach to writing cutscenes has two benefits:
* **Runtime Parsing**: Simple modifications to a cutscene script (correcting a typo, changing a background asset) means that the game does not need to be recompiled. Unit tests do not need to be rerun, either.
* **Abstraction**: Writing cutscenes this way means you need not fully understand the parsing or rendering process for cutscenes. You only need to understand the basic syntax for creating cutscenes.

## Syntax

### Text
Cutscenes are made up of a sequence of text boxes. Text boxes are rendered one after another as a user clicks through them, and the cutscene ends once the final text box is clicked through. Text boxes are automatically created based on a newline delimeter. Once you begin writing on a newline, the previous line of text is considered one, single text box. The final text box in a script file does not need to terminate with a newline.

#### Tokens
The text in a given text box is actually "typed" out as it is displayed, and can support adding visual effects to specific characters. The special text effects can be set using tokens, which clarify the effect to be used with any parameters it needs. This functionality is supported by the [TextraTypist](https://github.com/tommyettinger/textratypist) library, and you can find a full list of effects (with demonstrations) [here](https://github.com/tommyettinger/textratypist/wiki/Tokens#tokens).
#### Example
Consider this an excerpt from a full script:
```text
This is a {SHAKE}single text box{ENDSHAKE}. As long as I don't create a newline, the text is grouped in the same text box.
{EASE}This is a new text box, since I used a newline character at the end of the first text box!{ENDEASE}
```

### Backgrounds
Cutscenes use an image asset as a background. This image can be changed after a text box concludes. Aditionally, every script file's first line **MUST** be the first background to be used. You can set the background by specifying the image's path relative to the resources root (the asset folder). The line containing the image's path must begin with a `#` character so that it does not get interpreted as regular text. Backgrounds do not need to be clicked through like text boxes. They are set instantaneously when a new text box is loaded. 

**Note on `#`**: You cannot start a text box with the `#` character, or else it will be interpreted as a file path. You may, however, use it in a text box assuming it's not the first character.

#### Example
Consider this a full script file:
```text
#images/background.png
This is a text box with the background 'images/background.png'
#images/background2.png
This is a text box with the background 'images/background2.png'
```

## Bad Practice

### Setting Backgrounds
The following script file may not work like how you'd expect:
```text
#images/background.png
Some text with initial background.
#images/background2.png
#images/background3.png
Some new text.
#images/background4.png
```
Because backgrounds are only set when a new text box appears, there are two cases here in which a background will never actually be set.
* **Case 1**: The background is never set as `images/background2.png` because it actually gets overwritten by `images/background3.png`.
* **Case 2**: There is no text box after the line containing `#images/background4.png`, so it actually never gets rendered.

**Only ever set a background should it immediately be followed by a line for a text box.**

### Newlines
You may be tempted to make a textbox more readable by padding the file with newline characters, but you should not do this.

Consider the script file:
```text
This text box might be long, So I might choose to
start writing on a newline.

I made this textbox more visually clear by adding an extra newline above it.
```
Manually using a newline to write a text box across two lines actually creates two unique text boxes the user will need to click through. If you are writing a large text box and you want to do it on multiple lines in your text editor, use line wrapping.

Additionally, adding a newline character between two text boxes has the side effect of creating a third text box with no text!

## Good Example
```text
#images/background.png
This is some {RAINBOW}text{ENDRAINBOW} in a box.
{EASE}This is another box with text in it{ENDEASE}.
A user clicks through these to progress the {SHAKE}cutscene{ENDSHAKE}.
#images/background2.png
This new text box introduces a new {RAINBOW}background{ENDRAINBOW}.
This background persists as the user clicks through the text boxes.
```