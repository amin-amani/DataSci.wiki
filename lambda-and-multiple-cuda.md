first, install lambda

then install multiple cuda 

copy cudnn inside /usr/local/cuda-xx

if use sudo ldconf u can see a new Cuda take place.

in order to coming back to default lambda  cuda and cudnn just remove file 

```
sudo rm /etc/ld.so.conf.d/cuda-11-*
sudo ldconfig
```
again bringup cuda 11-0
```
sudo cp /home/amin/Desktop/cuda-11-0.conf /etc/ld.so.conf.d/
sudo ldconf
```

cuda-11-0.conf content:
```
/usr/local/cuda-11.0/targets/x86_64-linux/lib
```


