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