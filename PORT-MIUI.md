# SMALI changes for GSM/DATA:

SMALI changes for GSM/DATA:

/system/framework/framework.jar/smali/com/android/internal/telephony/PhoneFactory.smali

/system/framework/framework.jar/smali/com/android/internal/telephony/RIL***.smali

/system/framework/framework.jar/smali/com/android/internal/telephony/SamsungRIL***.smali

/system/framework/framework.jar/smali/com/android/internal/telephony/SemcRIL***.smali

Taken from old FXP111

because both MIUI and CM based on Crespo (Google Nexus S / Samsung device)


# XLOUD on Xperia Phones need this(take from official ics rom):

- app/AudioEffectService.apk
 - etc/audio_effects.conf (add the libs address)
 - etc/permissions/com.sonyericsson.audioeffectif.xml
 - framework/semc_audioeffectif.jar
 - lib/soundfx/libxloudwrapper.so
 - vendor/etc/audio_effects.conf (same files as the one in /etc)


# Add smali code for special reboot menu:

http://www.mediafire.com/?ajdve1aflayaupz



# other smali changes
<pre>
1.
Download CM9 build 4 and baksmali framework.jar and service.jar
2.
download MIUI V4 for NS and baksmali framework.jar and service.jar too
then decompile framework-res.apk
3.
Compare these .smalis in framework (I use Beyond Compare 3)
Look into these .smalis
AssetManager.smali
Camera.smali and Cameraxxxxxx.smali
Power.smali
SystemProperties.smali
GLES20Canvas.smali
HardwareCanvas.smali
HardwareRenderer$GlRenderer.smali
HardwareRenderer$Gl20Renderer.smali
HardwareRenderer.smali
BluetoothA2dpService.smali
WifiNative.smali
webviewcore.smali
(maybe I miss some smali ,you can find it by adb logcat)
some smali just can be fully replaced by smalis from cm9
some need to be added to the method that cm9 don't have
4.
modify these smalis in
framework.jar/com/android/internal/telephony
you can just baksmali my v4 and compare it with cm9 build
then you can see what need to do
but I can be wrong
so you can use these smalis in miui scotland v4
5.
Add a string
<string name="config_legacyUmsLunFile">/sys/devices/platform/usb_mass_storage/lun0/file</string>
to framework-res.apk in MIUI V4
this string's ID will be 0x010404cb
then replace all the smalis in service.jar/com/android/service/usb by smalis in cm9 build 4(maybe I am wrong~),and change IDs in these smalis(This have something to do with Usb connection,without this step you can't connect you i9001 to PC
6.
Use these libxxx.so from other place
libmedia_jni.so(or you can Modify smalis in framework.jar,I failed so I change it,Fortunately it works!)
libinput.so from cm9 build 3 or my v4(or you can Modify smalis in service.jar)
libs
libandroid_servers(or you can modify PowerManagerService.smali ,but so many changes.so I just change the lib,luckly too it works...)
libskia.so from my V4(it has something to do with fronts change in miui theme)
Maybe I miss something ,you can compare my V4 with cm9 build
7.
first of all replace complete folders with miui4 one.
system/app
system/framework(remember smali framework.jar and service.jar)
8.
replace media folder with base rom (that themes, wallpaper, audio from miui work)
copy telocation.db and yellowpage.db.weather.db and xxxx.db(I forget) to /system/etc folder.
copy content-types.properties file to /system/lib
Add something that cm0 don't have in etc/permissions
9.
copy invoke-as from miui4 rom to /system/xbin and give it permissions on updater-script
set_perm(0, 0, 06755, "/system/xbin/invoke-as");
(for backup & themes app work)
copy liblbesec.so from miui 4 to /system/lib and give permission on updater-script
set_perm(0, 0, 0755, "/system/lib/liblbesec.so");
(for superuser app from miui work)
10.
change values from build.prop
11.
Down!
</pre>

# semc xperia arc lt15i smali changes :
<pre>
C:\home\smali\framework_thrisatria\android\content\res\PackageRedirectionMap$1.smali
C:\home\smali\framework_thrisatria\android\content\res\PackageRedirectionMap.smali


C:\home\smali\framework_thrisatria\android\hardware\Camera$CameraDataCallback.smali
C:\home\smali\framework_thrisatria\android\hardware\Camera$CameraMetaDataCallback.smali
C:\home\smali\framework_thrisatria\android\hardware\Camera$Coordinate.smali

C:\home\smali\framework_thrisatria\com\android\internal\telephony\SamsungHCRIL.smali
C:\home\smali\framework_thrisatria\com\android\internal\telephony\SamsungQualcommUiccRIL.smali
C:\home\smali\framework_thrisatria\com\android\internal\telephony\SamsungRIL$1.smali
C:\home\smali\framework_thrisatria\com\android\internal\telephony\SamsungRIL$ConnectivityHandler$ConnectivityBroadcastReceiver.smali
C:\home\smali\framework_thrisatria\com\android\internal\telephony\SamsungRIL$ConnectivityHandler.smali
C:\home\smali\framework_thrisatria\com\android\internal\telephony\SamsungRIL$SamsungDriverCall.smali
C:\home\smali\framework_thrisatria\com\android\internal\telephony\SamsungRIL.smali
C:\home\smali\framework_thrisatria\com\android\internal\telephony\SemcRIL$1.smali
C:\home\smali\framework_thrisatria\com\android\internal\telephony\SemcRIL$IccHandler.smali
C:\home\smali\framework_thrisatria\com\android\internal\telephony\SemcRIL.smali

</pre>
