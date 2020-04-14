Newer versions of Android do not allow apps to access external SD card normally. This can be overcome with teh following adb command:

adb shell cmd appops set ru.meefik.linuxdeploy android:legacy_storage allow
