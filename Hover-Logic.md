# HoverEffectHelper Wiki

## Overview

HoverEffectHelper is a utility for LibGDX Scene2D UI, providing animated effects for menu and dialog buttons. These effects improve menu responsiveness and user feedback, supporting more engaging game interfaces.

## Features

- Animated hover scale and group effects
- Idle pulse and color transitions
- Smooth fade-ins for reveals
- Shake/jitter feedback
- Gentle pulsing animation
- Slinky wave/group effect
- Interruptible pulse with hover-aware logic


## Quick Start

```java
List<TextButton> buttons = Arrays.asList(restartButton, mainMenuButton, exitButton);

// Group hover and scaling
HoverEffectHelper.applyHoverEffects(buttons);

// Slinky menu entry animation
HoverEffectHelper.applySlinkyEffect(buttons, 1.2f, 0.3f, 0.2f);

// Idle pulse with hover interruption
for (TextButton btn : buttons) {
    HoverEffectHelper.applyHoverInterruptiblePulse(btn, 1.05f, 0.6f);
}
```


## API Reference

| Method | Description | Use Case |
| :-- | :-- | :-- |
| `applyHoverEffects(List<TextButton>)` | Shrink all, enlarge hovered | Main menu, grouped navigation |
| `applyIdlePulse(TextButton, Color, Color, float)` | Color pulse | Death or highlight screen |
| `applyFadeIn(TextButton, float, float)` | Delayed fade-in | UI transitions |
| `applyJitter(TextButton, float, float)` | Shake | Alert/warning |
| `applySubtlePulse(TextButton, float, float)` | Scale pulse | Gentle highlight |
| `applySlinkyEffect(List<TextButton>, float, float, float)` | Sequential wave effect | Death Screen |
| `applyHoverInterruptiblePulse(TextButton, float, float)` | Idle pulse, scale on hover | Death Screen usage |

## Function Descriptions

### applyHoverEffects

Adds listeners to a group of TextButtons; all buttons shrink while the hovered one enlarges for clear feedback.

### applyIdlePulse

Applies a continuous color transition (loop) between two colors. Great for prominent buttons or "try again" prompts.

### applyFadeIn

Smoothly fades in a TextButton after a set delay; useful for dramatic UI reveals or stepwise interfaces.

### applyJitter

Quickly moves the button left-right for urgent feedback or warning states.

### applySubtlePulse

Gently scales button up and down in a loop. Recommended for soft attention-cues or attractimodes.

### applySlinkyEffect

Animates a sequential "wave" effect through a group of buttons, perfect for animated menus or progressive reveals.

### applyHoverInterruptiblePulse

Idles with a pulse until hovered, then scales up for feedback, and resumes pulsing on exit.


## Integration Tips

- Apply effects after button layout is complete.
- Combine slinky for menu entry and subtle pulse for idle periods.
- Works with all LibGDX Scene2D UI elements. Extend for custom widgets as needed.

<img width="1312" height="833" alt="image" src="https://github.com/user-attachments/assets/443f0b2e-13ca-4f19-bfb6-b7b34a5082d5" />

----

#Testing

## Testing

JUnit tests verify the following behaviors of HoverEffectHelper:

- **Idle pulse** (`idlePulseAddsAction`)  
  Ensures that applying an idle pulse attaches a looping action to the button, so it continuously animates between colors.

- **Fade-in** (`fadeInSetsAlpha`)  
  Confirms that when fade-in is applied, the button’s alpha is initially set to 0, making it invisible until the fade animation runs.

- **Subtle pulse** (`subtlePulseAddsAction`)  
  Verifies that applying a subtle pulse attaches a looping scale action, causing the button to gently grow and shrink.

- **Hover interruptible pulse** (`hoverInterruptiblePulseAddsListenerAndAction`)  
  Checks that the helper attaches both a listener and an initial pulse action, so the button idles with a pulse but scales up responsively when hovered.
