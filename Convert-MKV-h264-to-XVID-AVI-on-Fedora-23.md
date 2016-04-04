### CLI Convert MKV file to XVID avi file with FFMPEG CONVERTER on Fedora 23


**CLI Command:** 

`ffmpeg -i ******.mkv -f avi -vcodec libxvid -b:v 4000k -acodec libmp3lame -b:a 192k -map 0:v:0 -map 0:1 ********.avi`


** Info**

<pre>
-i INPUT File (mkv,hs64,avi,hdavi)
-f ==> file extension (avi)
-vcodec ==> libxvid (usable for dvdplayers,tv`s)
-b:v ==> bitrate VIDEO (4000kbits)
-acodec ==> audiocodec for ceonversion
-b:a ==> bitrate AUDIO (192kbit,320kbit)
-map 0:v:0 ==> video source nr. 0 (mkv h264)
-map 0:1 ==> audio source nr. 1 (deu)
</pre>