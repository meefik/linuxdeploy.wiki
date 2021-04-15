On my phone, the autostart option in app is not working.  Therefore I was looking for an alternative.

According to `https://github.com/topjohnwu/Magisk/blob/master/docs/guides.md`, magisk does not use /etc/init.d 
Instead, users can put their executable scripts under /data/adb/post-fs-data.d or /data/adb/service.d

To start chroot on boot, create script under one of the mentioned folder, navigate to the location of linux-deploy root in /data/data/.../files

`./cli.sh start -m <config name>'

Then it should work.