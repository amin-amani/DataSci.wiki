first of all update apt source list :
```
sudo cp /etc/apt/sources.list ${HOME}/cubic/custom-root/etc/apt
```
inside cubic virtual command line update repository:
```
apt update
```

```
sudo add-apt-repository ppa:graphics-drivers/ppa
apt update
```
checking installed graphic card:
```
ubuntu-drivers devices
```
