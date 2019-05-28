### Force stop an application
- adb shell am force-stop com.snapchat.android

### Start specific activity of app
- adb shell am start -n 'com.android.settings/.wifi.WifiStatusTest'

### Get current activity
- adb shell dumpsys window windows | grep -E 'mCurrentFocus'

### Get xml dump of current view
- adb pull $(adb shell uiautomator dump | grep -oP '[^ ]+.xml') ./test.xml

### Get current disply dimensions
- adb shell wm density gets density
- adb shell wm size gets screen size

### Launch an app
- adb shell monkey -p com.whatsapp -v 1

### Record touchscreen events
- adb shell getevent -t /dev/input/event1 > recorded_touch_events.txt

### Replay setup
- setup = "adb push mysendevent /data/local/tmp/"
- sendToPhone = "adb push recorded_touch_events.txt /sdcard/"
- playback = "adb shell /data/local/tmp/mysendevent /dev/input/event1 /sdcard/recorded_touch_events.txt"

### Sample actions
- adb -s emulator-5554 shell input swipe 1040 1422 125 1422
- adb  shell pm list packages
- adb shell getevent -l
- adb -s 0283548d344b7a24 shell sendevent




- adb shell getevent -t /dev/input/event1 > recorded_touch_events
- adb push mysendevent /data/local/tmp/
- adb push recorded_touch_events /sdcard/
- adb shell /data/local/tmp/mysendevent /dev/input/event1 /sdcard/recorded_touch_events
