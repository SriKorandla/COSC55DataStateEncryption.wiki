
## Commands used to mount drive: 
** List the volumes** 
```sh
lsblk
```
**Format the Volume**:

```sh
sudo mkfs -t ext4 /dev/xvdb
```

**Create a Mount Point and Mount**

```sh
sudo mkdir /mnt/mydata
sudo mount /dev/xvdf /mnt/mydata
```

**Verify the Mount:**

```sh
df -h
```