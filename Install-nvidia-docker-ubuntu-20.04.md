###  Install docker first
```
sudo apt -y install docker.io
sudo usermod -aG docker SOMEUSERNAME
docker --version
```
###  Installing nvidia-docker 

```
sudo curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | apt-key add -
```
`OK`
```
sudo curl -s -L https://nvidia.github.io/nvidia-docker/ubuntu20.04/nvidia-docker.list > /etc/apt/sources.list.d/nvidia-docker.list
sudo apt update
sudo apt -y install nvidia-container-toolkit
sudo systemctl restart docker
```
### now we want to pull nvidia container

```
docker run --gpus all nvidia/cuda:11.6.0-base-ubuntu20.04 nvidia-smi
```

### references
https://www.server-world.info/en/note?os=Ubuntu_20.04&p=docker&f=1

https://www.server-world.info/en/note?os=Ubuntu_20.04&p=nvidia&f=2