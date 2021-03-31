### install python virtual env
```
sudo  apt-get install python3-venv
sudo apt install python3-pip
```
### create virtual env
```
mkdir imageprocessing
cd imageprocessing
python3.6 -m venv imageproc
```

### install
```
sudo apt install cmake
pip install scikit-build
pip install opencv-python
```
in the case of runtime erro like this:
```
Traceback (most recent call last):
  File "displayserver.py", line 6, in <module>
    cv2.imshow('image',img)
cv2.error: OpenCV(4.4.0) /tmp/pip-build-yb8bq3aq/opencv-python/opencv/modules/highgui/src/window.cpp:651: error: (-2:Unspecified error) The function is not implemented. Rebuild the library with Windows, GTK+ 2.x or Cocoa support. If you are on Ubuntu or Debian, install libgtk2.0-dev and pkg-config, then re-run cmake or configure script in function 'cvShowImage'

```
install
```
sudo apt install libgtk2.0-dev  pkg-config
pip3 install opencv-contrib-python
```



