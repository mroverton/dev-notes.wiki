# Ubuntu Notes

## apt notes
```
apt-get install --no-install-recommends --no-install-suggests -y a b c
```

## Add swap
```
fallocate -l 4G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile

EDITOR=vi vi /etc/fstab
/swapfile   none    swap    sw    0   0
```
