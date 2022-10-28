
[python adb logcat reference link](https://www.yisu.com/zixun/313266.html)

`os.system(f"adb shell mkdir /sdcard/logs/{now}") # create log path`

`os.system(f"adb logcat -f /sdcard/logs/{now}/main_{now}.log &")`