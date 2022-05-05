Custos Attaching Volumes to Worker Nodes

Step 0 - Create mount point directories

```
sudo mkdir /bitnami
sudo mkdir /bitnami/mysql
sudo mkdir /bitnami/postgresql
sudo mkdir /hashicorp
sudo mkdir /hashicorp/consul
```

Step 1 - Change /etc/fstab

``` sudo vi /etc/fstab ```

![Volum1](https://user-images.githubusercontent.com/26362322/166981680-4c88fed9-73ad-4282-ae83-bac05ce8335b.jpeg)

Step 2 - Check if drive is present

``` sudo fdisk -l ```

Step 3 - Unmount drive

```
sudo umount /media/volume/sdb
sudo umount /media/volume/sdc
sudo umount /media/volume/sdd
```

Step 4 - Mount drive to path changed in /etc/fstab

```
sudo mount -o noatime /dev/sdb /bitnami/mysql
sudo mount -o noatime /dev/sdc /bitnami/postgresql
sudo mount -o noatime /dev/sdd /hashicorp/consul
```

Step 5 - Check if the volume is attached to the mount point directory set in Step 0

``` df -h ```

Step 6 - Restart the system at the end

``` sudo reboot ```

![vol2](https://user-images.githubusercontent.com/26362322/166982493-8bb4d827-884f-4f6e-9638-ddd728f89066.jpeg)


