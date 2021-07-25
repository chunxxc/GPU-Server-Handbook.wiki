It is software RAID on dgx-station, mainly managed by **mdadm**

Currently, there are 5 identical SSDs on the dgx-station, among which No1 is the OS disk (/ and /boot/efi), cards No2-4 the storage disk (/raid). The later 3 cards form a Raid-0 array (/dev/md0). Card No5 is the mirror of No1, forming a Raid 1 array (/sda2 + /sde2 -> /dev/md123).

### How to create new RAID 1 with existing disk
**The first thing is to shut down the station and gets the spare SSD card physically mounted;**
(don't forget the 4 tiny screws in the package and bring a screwer!)

I(Xuechun) decided to have a RAID1 on / but not on /root/efi. It seems not necessary and also complicated to set up one boot path from RAID, instead, the feasible and modern solution is to just ask grup to remember two places of boot path (/sda1 -> /boot/efi and /sde1 -> /boot/eficopy)

1. Prepare the new card and partition. Create identical partition on /sde with /sda and set the /sde2 to Linux Raid (fd00)
This step will erase all data on /sde
```
$lsblk (to check the new disk name)
$sudo sfdisk -d /dev/sda | sfdisk --force /dev/sde
$sudo fdisk /dev/sde
```
The last line will open a dialog where press 't' to modify the partition type, then chose '2' for partition index, then chose 'fd00' for RAID type. Finally, type 'w' to write the partition and exit.
You can then use ```$lsblk -f``` to verify the partitions. The next step is to creat another efi part in /dev/sde1 and reconfigure grup2
```
$sudo mkfs.vfat /dev/sde1
$sudo mount /dev/sde1 /boot/eficopy
$sudo cp -a /boot/efi/. /boot/eficopy
$dpkg-reconfigure grub-efi-amd64 (let grup2 checkout the new ESP path)
```
And add an entry in /etc/fstab so that the system automatically mount the /boot/eficopy as well.
2. Create RAID 1 with the pre-existing disk set as 'missing'
```
$sudo mdadm --create /dev/md123 --level=1 --raid-devices=2 missing /dev/sde2 #(no need to use metadata=0.9)
```
Now you should see /dev/md123 existing

3. Format the new RAID, mount it and copy the old data
This step will erase all data in the formated card
```
$lsblk -f (this will list all file system type in all card, which in our case is all ext4)
$sudo mkfs.ext4 /dev/md123
```
Now temporally mount the /dev/md123 and copy the pre-existing disk (remember to exclude /raid/*!) into it (and better to use 'rsync' than 'cp' or 'dd')
```
$sudo mkdir /mnt/new_raid
$sudo mount /dev/md123 /mnt/new_raid
$rsync -aAXHv --exclude={"/dev/*","/proc/*","/sys/*","/tmp/*","/run/*","/mnt/*","/media/*","/lost+found","/raid/*"} / /mnt/new_raid
```
This will take 12h++ since we are talking about 2TB... go home and relax!
### Commandline tool to check SSD health and recover
```
$lsblk
$sudo mdadm -D /dev/md0
```
These two commands show useful information about the current Raid array. In rare cases, you will need to stop the raid and completely rebuild it (data will be lost if operating under Raid0)
```
$sudo mdadm --stop
$sudo configure_raid_array.py -r
```
Most commonly, the Raid array is broken due to SSD failure. If this is the case, do not hesitate to **contact the suppliers for replacement**, Joakim will happily pay for it.
```
$sudo hdfparm -I /dev/*
$sudo smartctl -a /dev/*
$sudo hdfparm -I /dev/*
$sudo smartctl -a /dev/*
```
> smartctl is also usefull to monitoring the general health status, e.g. temperature, of the SSDs.
### Ressurect SSD with ERRORMODE firmware (ONLY IF NO WARRANTY)
Now with SAMSUNG MZ7LM1T9HMJP-00005, if you can still communicate via SATA and it shows 'ERRORMODE' on firmware and 1Gb size(instead of 1.9Tb) from SMART data, there is a way to save the SSD but the data will be lost. Given the SSD is worth 6000+SEK, it will be useful.
> basically it follows the guide here: https://blog.muwave.de/2019/09/samsung-ssd-resurrection/
