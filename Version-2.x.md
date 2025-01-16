![Full Screenshot](https://github.com/ashmanix/obs-plugin-countdown/blob/master/images/fullScreenshot-version2.png)

## Installation

To install the plugin, run the installer for your operating system. These are available [here](https://github.com/ashmanix/obs-plugin-countdown/releases). This should install the plugin into the correct folder.

## Usage Guide
You can have multiple timers. There will always be at least one in the list.

### Main Widget Buttons
The main widget, that hosts the list of timers, contains the following buttons:
- Stop All Timers - This button will stop all timers at the same time.
- Start All Timers - This button will start all timers at the same time.
- Add Timer - This button will add a new timer to the list.

### Timer Setup
To set up a timer do the following:
1. Add an `OBS Text Source` to your scene.
2. Select the `Docks` menu and click on `Countdown Timers`. (This should display the countdown dockable widget on screen)
3. Either keep the plugin as a floating window or dock it on the OBS screen by dragging to a relevant area.
4. You have two ways to set the timer:
   1. [Option 1](https://github.com/ashmanix/obs-plugin-countdown/wiki/Home/_edit#countdown-option-1---set-hoursminutesseconds) - Set the counter by manually setting the number of days, hours, minutes and seconds.
   2. [Option 2](https://github.com/ashmanix/obs-plugin-countdown/wiki/Home/_edit#countdown-option-2---set-time-to-countdown-to) - Set a datetime for the timer to countdown to.
5. You can move a timer up and down the timer list by using the `up` and `down` arrow buttons next to the timer display.
6. Hovering over the timer display will show a tooltip summarising the settings for that timer.
7. Hovering the mouse over the digital display of the timer will show a tooltip summarising the settings for that timer.
8. To delete a timer click on the `Delete timer` button of that timer. This will be greyed out if it is the only timer in the list.

#### Countdown Option 1 - Set Days/Hours/Minutes/Seconds

1. Click on the `P` (period) button to manually set the counter datetime.
2. Set the days, hours, minutes and seconds in the edit fields. 
3. Click the `set/reset` button (left button) to set the time to the timer and text field.
4. Click the `play` button (right button) to start the timer.
5. Clicking the `pause` button will pause the timer. To continue press the `play` button again.
6. After pausing, clicking the `set/reset` button will reset the timer to the datetime in the input fields.

#### Countdown Option 2 - Set Time to Countdown to

1. Click on the `D` (datetime) button to set the time.
2. In the time edit field set what date and time you want to count down to. 
3. Click the `play` button (right button) to start the timer.
4. Clicking the `stop` button will pause the timer. To continue press the `play` button again. This will update the timer and carry on counting down.

## Settings Dialog Options

To see the settings for each timer click on the `Settings` button with the cog icon to open the settings dialog window. You till then have the following options:

### General

#### Timer ID

Modify the timer ID in the text edit field. You will get a popup warning if you try to set an ID that already exists in the list, as duplicate ID's are not allowed.

#### Source

From the `Source` dropdown menu select the text source you wish to use for the timer. This can be left blank if you don't want to use a text source.

### Timer End Settings

#### End Message

The `End Message` feature will play a measure when the timer hits zero. Click the tickbox next to `Message` field to enable it. Enter the message in the text field that you want displayed when the timer runs out. If you use the keyword `%time%` this will put the formatted time at the end of the timer count in place in the message.

#### Scene

The `Scene` feature allows you to switch to a scene when the timer runs out. Click the checkbox next to the `Scene` dropdown to enable it. Select the source you wish to switch automatically to once the timer runs out.

### Display Format

You can choose what to display on the Text Source (days, hours, minutes and or seconds). Click on the checkbox next to the unit of time you wish to display. As an example: selecting minutes and seconds only will show the time in the `mm:ss` format. 

You can select whether to show leading zeros or not by ticking/unticking the `Leading Zero` tick box.

You can format the output of the timer where a message is shown instead where `%time%` is where the formatted time will be shown. To enable this tick the `Format Output` option and then set the timer output.

### Timer Type

Ticking the `Count Up` tick box will have the timer count up to the set time. 

- For `period` when clicking the `set` button the timer will reset to zero and then the `play` button till start the timer to count up to the set period.
- For `datetime` clicking the `play` button will reset the timer to zero and then start counting up to the period between when the timer was started and the datetime entered in the `datetime` field.

Ticking the `Steady Second Increment (Period Timer)` option will change `Period` timer countdown from using timestamps to just incrementing the timer by 1s each timer loop. This will ensure smooth counting of the timer at the cost of accuracy.

## OBS Hotkeys

The following are the general hotkeys available for the plugin:

- Add New Timer - `add timer` button
- Start All Timers - `start all timers` button
- Stop All Timer - `stop all timers` button

Each timer in the list will have the following hotkeys:

- Start Countdown Timer - `period` start button
- Pause Countdown Timer - `period` pause button
- Set Countdown Timer - `period` set button
- Start Countdown To Time - `time` start button
- Stop Countdown To Time - `time` stop button
- Add New Timer - `add timer` button

## Websocket Hooks

Connect to the OBS websocket connection using the instructions for Websocket here: [OBS Websocket](https://github.com/obsproject/obs-websocket/blob/master/docs/generated/protocol.md)

**Note: The `timer_id` field shown in the examples below are optional. This is the timer name shown on the top of each timer in list. If the field is not included then the first timer in the list will be used.**

#### Send Messages

- The vendor name for the plugin is: `ashmanix-countdown-timer`
- To activate a function you need to send a message with the following JSON data:

```JSON
{
    "op": 6,
    "d": {
        "requestType": "CallVendorRequest",
        "requestId": "{{customId}}",
        "requestData": {
            "vendorName": "ashmanix-countdown-timer",
            "requestType": "{{requestType}}"
            "requestData": {
                "timer_id": "option_timer_id"
            }
        }
    }
}
```

The `requestType` value will determine what function will be activated. To send a message use the above template message JSON and replace `{{custom ID}}` with a custom ID string and `{{requestType}}` with one of the request type strings listed below:

- Start Countdown Timer - activates `period` start button - requestType: `period_play`
- Pause Countdown Timer - activates `period` pause button - requestType: `period_pause`
- Set Countdown Timer - activates `period` set button - requestType: `period_set`
- Start Countdown To Time - activates `time` start button - requestType: `to_time_play`
- Stop Countdown To Time - activates `time` stop button - requestType: `to_time_stop`



- Add Time To Timer - adds more time to the timer - requestType: `add_time`, requestData.requestData: `dd:hh:mm:ss`. An example is shown below for sending a message to add time to the timer:

  ```JSON
  {
      "op": 6,
      "d": {
          "requestType": "CallVendorRequest",
          "requestId": "{{customId}}",
          "requestData": {
              "vendorName": "ashmanix-countdown-timer",
              "requestType": "add_time",
              "requestData": {
                  "timer_id": "option_timer_id",
                  "time_to_add": "00:01:01:01"
              }
          }
      }
  }
  ```

- Set Timer Time - sets the timer - requestType: `set_time`, requestData.requestData: `dd:hh:mm:ss`. An example is shown below for sending a message to add time to the timer:

  ```JSON
  {
      "op": 6,
      "d": {
          "requestType": "CallVendorRequest",
          "requestId": "{{customId}}",
          "requestData": {
              "vendorName": "ashmanix-countdown-timer",
              "requestType": "set_time",
              "requestData": {
                  "timer_id": "option_timer_id",
                  "time_to_set": "00:02:02:02"
              }
          }
      }
  }
  ```

- Start All Timers - requestType: `play_all`. An example is shown below for sending a message to add time to the timer:

  ```JSON
  {
      "op": 6,
      "d": {
          "requestType": "CallVendorRequest",
          "requestId": "{{customId}}",
          "requestData": {
              "vendorName": "ashmanix-countdown-timer",
              "requestType": "play_all"
          }
      }
  }
  ```

- Stop All Timers - requestType: `stop_all`. An example is shown below for sending a message to add time to the timer:

  ```JSON
  {
      "op": 6,
      "d": {
          "requestType": "CallVendorRequest",
          "requestId": "{{customId}}",
          "requestData": {
              "vendorName": "ashmanix-countdown-timer",
              "requestType": "stop_all"
          }
      }
  }
  ```

#### Emitted Messages

The following are emitted from each timer:

- Timer State Changed - emitted when the timer:

  - Starts
  - Pauses
  - Stops
  - Completes
  - It will be in the form of:

  ```JSON
  {
      "op": 5,
      "d": {
          "eventData": {
              "inputName": "{{NameOfTextSource}}",
              "inputSettings": {
                  "state": "{{stateChangeType}}",
                  "text": "01:00:00:00",
                  "timer_id": "{{timerID}}"
              },
          },
          "eventIntent": 8,
          "eventType": "InputSettingsChanged"
      }
  }
  ```

- Timer Tick - emitted when the timer ticks.

  - It will be in the form of:

  ```JSON
  {
      "op": 5,
      "d": {
          "eventData": {
              "eventData": {
                  "time_display": "00:00:00:01",
                  "time_left_ms": 1000,
                  "timer_id": "{{timerID}}"
              },
              "eventType": "timer_tick",
              "vendorName": "ashmanix-countdown-timer"
          },
          "eventIntent": 512,
          "eventType": "VendorEvent"
      }
  }
  ```