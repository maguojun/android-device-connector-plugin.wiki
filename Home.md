Welcome to the android-device-connector-plugin wiki!

Common Pitfalls
Environment variables
If you don't see your connected devices then make sure:

the ANDROID_HOME environment variable set and visible to Jenkins
adb is in $ANDROID_HOME/platform-tools/
adb is in PATH
SSH slaves

If you are using SSH slaves, then the easies solution is to make an adb symbolic link to /usr/bin/adb on the Slave.

sudo ln -s /path/to/android_home/platform-tools/adb /usr/bin/adb

GitHub repo https://github.com/xfreebird/android-device-connector-plugin
Changelog
Version 1.3 (Feb 28, 2014)
Initial release