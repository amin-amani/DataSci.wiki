
### in the case of this error use below command:

fatal error: ffmpeg/avformat.h: No such file

```
sudo -i
mkdir /usr/include/ffmpeg
cd /usr/include/ffmpeg
ln -sf /usr/include/x86_64-linux-gnu/libavcodec/*.h ./
ln -sf /usr/include/x86_64-linux-gnu/libavformat/*.h ./
ln -sf /usr/include/x86_64-linux-gnu/libswscale/*.h ./
```


fatal error: sys/videoio.h: No such file or directory



```
sudo mkdir/usr/include/sys/#New folder
sudo cp/usr/local/include/opencv2/videoio/videoio_c.h/usr/include/sys/
sudo ln -s/usr/include/sys/videoio_c.h/usr/include/sys/videoio.h
```