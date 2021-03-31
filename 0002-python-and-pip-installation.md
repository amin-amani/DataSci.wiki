install python 3.7
```
apt install python3.7 -y
```

install pip for python 3.7
```
python3.7 -m pip install pip
```
install pip3.7
```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
```
Then this command with sudo:
```
python3.7 get-pip.py
```
set default python version:
```
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.4 1
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.6 2
```
Then run :
```
sudo update-alternatives --config python
```
Set python3.6 as default.

Or use the following command to set python3.6 as default:
```
sudo update-alternatives  --set python /usr/bin/python3.6
```