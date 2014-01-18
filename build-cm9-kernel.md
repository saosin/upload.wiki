# How to get the sources :
Setup Android Build Environment (http://source.android.com)

Code:

`mkdir ~/cm9`> 
`cd ~/cm9`>
`repo init -u git://github.com/CyanogenMod/android.git -b ics`>

(Type in your name and email address when asked)
Code:

`repo sync`>

(^^This'll take a while, as ~7GB of sources are downloaded initially)

How to build :
Code:

source build/envsetup.sh
cd device/samsung/p1 ; ./extract-files.sh
brunch p1

Replace p1 with p1c for CDMA variants.
Building may take a long time depending on your machine, might range from a few minutes to many hours
After the build is done, navigate to ~/cm9/out/target/product/p1
The zip you'll be looking for would be update-cm-9.0.0-RC0-p1-UNOFFICIAL-signed.zip

If you want to build just the kernel, type the below commands
Code:

source build/envsetup.sh
make out/target/product/p1/boot.img