# Step 1 - Decompressing = DAT (sparse data) -> EXT4 (raw image)
`./sdat2img.py system.transfer.list system.new.dat system.img`

# Step 2 - Decompress EXT4 (raw image) -> OUTPUT folder -> Compress EXT4 (raw image)
`Now we need to mount or ext4 raw image into an output folder so we can see apks/jars etc.`
`To do this we need to type this command:`

    `sudo mount -t ext4 -o loop system.img output/`

`As you can see there is a new folder called output which we can edit/modify/delete your files (not able to? see here)`

`Now we need to compress it back to a raw ext4 image, to do this we need the make_ext4fs binary. Make sure you have the file_contexts file (taken from the Rom zip) inside the make_ext4fs path. Then type this (got issues? see here)`

    `./make_ext4fs -T 0 -S file_contexts -l 1073741824 -a system system_new.img output/`

`You will get the new raw ext4 image called 'system_new.img' ready for the next step.`

# Step 3 - Converting = EXT4 (raw image) -> IMG (sparse image)
`img2simg <raw_image_file> <sparse_image_file>`

# Step 4 - Converting = IMG (sparse image) -> DAT (sparse data)
`Now we need the img2sdat binary, the usage is very simple (make sure you have python 2.7+ installed):`

    `./img2sdat.py <system_img>`

`- <system_img> = name of input sparse image file (from step 3)`

`As you can see the output is composed by system.transfer.list, (system.patch.dat) & system.new.dat, ready to be replaced inside your Rom zip.`
