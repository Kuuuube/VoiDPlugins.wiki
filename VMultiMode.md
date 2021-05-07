## About

VMultiMode is a plugin providing two new output modes

      VMulti Absolute Mode
      VMulti Relative Mode

These output modes allow OTD to use the same techniques that the classic TabletDriver (hawku/Devocub/InfinityGhost) use for input injection. 

### Advantages
   
The advantage over OTD's built-in output modes is the ability to inject inputs to elevated processes like Task Manager, and other apps that you may run with administrator privileges.

### Disadvantages

This method is not recommended by OTD and peppy since this is a *kernel-level input injection driver* which cannot be detected easily if used for malicious purposes like cheating. Although not humanly perceivable, it also has a slightly higher latency since the input has to pass through the VMulti device first before reaching Windows.

## Requirements

It is necessary that you install [VMulti](https://github.com/X9VoiD/vmulti-bin/releases/latest)

## Installation

OTD -> Plugins -> Plugin Manager -> VMultiMode -> Install

## Setup

In order for VMultiMode to work, you'll have to set it as the active output mode of OTD as follows:

![image](https://user-images.githubusercontent.com/10338031/103215576-b6ea0980-494e-11eb-9a57-b6b6648a4c48.png)

(You may choose either the absolute or relative variant)

Then go to OTD -> Bindings, and then click on the small button on the right side of the tip binding. Set it as follows:

![image](https://user-images.githubusercontent.com/10338031/103215773-4c859900-494f-11eb-8e47-86b5e47769ee.png)

At this point, VMultiMode plugin is now properly set up, but for better experience it is recommended that you also do the following bindings:

![image](https://user-images.githubusercontent.com/10338031/103215856-8f477100-494f-11eb-92b1-a40bb569bda2.png)

Don't forget to hit Apply! 🍞