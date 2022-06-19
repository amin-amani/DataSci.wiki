```
udo dd if=/dev/zero of=/root/disk.img bs=2M count=10
```


```
losetup /dev/loop0 /root/disk.img
```

```
mkfs.ext3 /dev/loop22
```
```
sudo mount -t ext3 /dev/loop22 /home/sorter1/test
```


https://developpaper.com/how-to-limit-the-size-of-a-single-folder-in-linux-system/sudo mount -t ext3 /dev/loop22 /home/sorter1/test