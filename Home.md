# OBS Countdown Timer Plugin Wiki

Welcome to the wiki!

## Installation

To install the plugin, run the installer for your operating system. These are available [here](https://github.com/ashmanix/obs-plugin-countdown/releases). This should install the plugin into the correct folder.

## Usage Guide

To use the plugin:
1. Add an `OBS Text Source` to your scene.
1. Select the `Docks` menu and click on `Countdown Timer`. (This should display the countdown dockable widget on screen.)
1. Either keep the plugin as a floating window or dock it on the OBS screen by dragging to a relevant area.
1. Add an `OBS Text Source` to the scene you wish to have the countdown timer on.
1. On the plugin select the text source, you created in step 1, from the `Source` dropdown menu.
1. Set the hours, minutes and seconds in the edit fields. 
1. Click the `set/reset` button (left button) to set the time to the timer and text field.
1. Click the `play` button (right button) to start the timer.
1. Clicking the `pause` button will pause the timer. To continue press the `play` button again.
1. After pausing, clicking the `set/reset` button will reset the timer to the time in the input fields.

### Options

#### Time Display Options
You can choose what to display on the Text Source (hours, minutes and or seconds). Click on the checkbox next to the unit of time you wish to display. As an example: selecting minutes and seconds only will show the time in the `mm:ss` format. 
#### End Message
The `End Message` feature will play a measure when the timer hits zero. Click the tickbox next to `Message` field to enable it. Enter the message in the text field that you want displayed when the timer runs out.

### Switch Scene
The `Scene` feature allows you to switch to a scene when the timer runs out. Click the checkbox next to the **Scene** dropdown to enable it. Select the source you wish to switch automatically to once the timer runs out.