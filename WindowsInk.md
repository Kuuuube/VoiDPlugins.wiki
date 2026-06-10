## About

WindowsInk provides two new output modes

      Windows Ink Absolute Mode
      Windows Ink Relative Mode

These output modes enable pen pressure support for all apps compatible with Windows Ink API like:
  * Adobe Photoshop
  * Paint Tool SAI 2 (SAI 1 is not supported)
  * Clip Studio Paint
  * Krita
  * Corel Painter
  * etc...

## Requirements

- **Install [VMulti driver](https://github.com/X9VoiD/vmulti-bin/releases/latest).**
- **[Enable "Windows Ink" or "Windows 8+ Mode"](https://opentabletdriver.net/Wiki/FAQ/WindowsAppSpecific#art-programs) in settings of your drawing application.**
- When experiencing issues, make sure to read and follow the entirety of this page, or visit "Commonly Asked Questions" below.

## Installation

OTD -> Plugins -> Plugin Manager -> WindowsInk -> Install

## Setup

### Output Mode

In order for WindowsInk to work, you'll have to set it as the active output mode of OTD as follows:

![Absolute](https://user-images.githubusercontent.com/10338031/103213362-68d20780-4948-11eb-806e-a013928466d0.png)

(You may choose either the absolute or relative variant)

### Bindings

Then go to OTD -> Pen Settings. Verify that the pen tip is set to `Adaptive Binding: (Binding: Tip)` or click on the small button on the right side of the tip binding and set it as follows:

![image](https://user-images.githubusercontent.com/10338031/103213787-b69b3f80-4949-11eb-8f69-695a1096c139.png)

At this point, WindowsInk plugin is now properly set up, but for better experience it is recommended that you also do the following bindings:

![image](https://user-images.githubusercontent.com/10338031/103214016-58bb2780-494a-11eb-9633-a80fcc213564.png)

Don't forget to hit Apply! 🍞

## Commonly Asked Questions

### Windows Ink is not responding to pen input!

If you're not receiving a notification saying that [you should install VMulti driver](https://github.com/X9VoiD/vmulti-bin), follow its instructions for updating VMulti driver.

### Mouse bindings are not working!

Windows Ink cursor and the normal mouse cursor are separate entities within Windows and has different capabilities. A Windows Ink cursor does not have the ability to send a "normal" mouse left/right/middle click.

You should try to use the Windows Ink or adaptive bindings instead.

- Left click is equivalent to Pen tip.
- Right click is equivalent to Pen button.

Also consider using keyboard key bindings if you are able to set a keyboard key shortcut in your application for the action you need.

If you must use mouse button bindings, there is partial support by switching and syncing cursors on the fly as mouse button binds are pressed. However, some applications may not respond properly to this.

## Acknowledgements

Huge thanks to [skyborgff](https://github.com/skyborgff) for the [base implementation](https://github.com/skyborgff/OpenTabletDriverPlugins/tree/WindowsInk)!