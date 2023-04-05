# Welcome To The Wiki!

![Full Screenshot](https://github.com/ashmanix/obs-plugin-countdown/blob/master/images/fullScreenshot.png)

## Installation

To install the plugin, run the installer for your operating system. These are available [here](https://github.com/ashmanix/obs-plugin-countdown/releases). This should install the plugin into the correct folder.

## Usage Guide

To use the plugin:
### General Settings
1. Add an `OBS Text Source` to your scene.
1. Select the `Docks` menu and click on `Countdown Timer`. (This should display the countdown dockable widget on screen)
1. Either keep the plugin as a floating window or dock it on the OBS screen by dragging to a relevant area.
1. On the plugin select the text source, you created in step 1, from the `Source` dropdown menu.
1. You have two ways to set the timer:
     1. [Option 1](https://github.com/ashmanix/obs-plugin-countdown/wiki/Home/_edit#countdown-option-1---set-hoursminutesseconds) - Set the counter by manually setting the number of hours, minutes and seconds.
     1. [Option 2](https://github.com/ashmanix/obs-plugin-countdown/wiki/Home/_edit#countdown-option-2---set-time-to-countdown-to) - Set a time for the timer to countdown to.

#### Countdown Option 1 - Set Hours/Minutes/Seconds
1. Click on the `period` tab to manually set the counter time.
1. Set the hours, minutes and seconds in the edit fields. 
1. Click the `set/reset` button (left button) to set the time to the timer and text field.
1. Click the `play` button (right button) to start the timer.
1. Clicking the `pause` button will pause the timer. To continue press the `play` button again.
1. After pausing, clicking the `set/reset` button will reset the timer to the time in the input fields.

#### Countdown Option 2 - Set Time to Countdown to
1. Click on the `time` tab to set the time.
1. In the time edit field set what time (up to midnight) you want to count down to. 
1. Click the `play` button (right button) to start the timer.
1. Clicking the `stop` button will pause the timer. To continue press the `play` button again. This will update the timer and carry on counting down.


### Options

#### Time Display Options
You can choose what to display on the Text Source (hours, minutes and or seconds). Click on the checkbox next to the unit of time you wish to display. As an example: selecting minutes and seconds only will show the time in the `mm:ss` format. 
#### End Message
The `End Message` feature will play a measure when the timer hits zero. Click the tickbox next to `Message` field to enable it. Enter the message in the text field that you want displayed when the timer runs out.

#### Switch Scene
The `Scene` feature allows you to switch to a scene when the timer runs out. Click the checkbox next to the `Scene` dropdown to enable it. Select the source you wish to switch automatically to once the timer runs out.

#### OBS Hotkeys
You can set the following hotkeys:
- Start Countdown Timer - `period` start button
- Pause Countdown Timer - `period` pause button
- Set Countdown Timer - `period` set button
- Start Countdown To Time - `time` start button
- Stop Countdown To Time - `time` stop button
