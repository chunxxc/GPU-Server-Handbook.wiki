Currently, there are 5 identical SSDs on the dgx-station, among which No1 is the OS storage mounted on /, cards No2-4 on /raid_storage. Cards  2-4 act as a Raid-5 array /dev/md0 for data storage. Card No5 is the mirror of No1 since they are in Raid 1 /dev/md1. (We use to have the Raid level 0 to achieve maximum storage space, but well, the SSD is too fragile to risk data loss) 
### Creating new RAID 1
**The first thing is to shut down the station and gets the spare SSD card physically mounted;**  
(and you will need to get 4 screws somewhere somehow)

To create a new RAID without erasing all data, I followed this guide skipping the new boot setting (not degrading anycard): https://wiki.archlinux.org/title/Convert_a_single_drive_system_to_RAID. But here is a summary:
1. Prepare the new card and partition. Just go with the largest partition and set the type to Linux Raid (fd00)  
This step will erase all data in the parted card
```
$lsblk (to check the new disk name)
$sudo gdisk /dev/new_disk_name
```
It will open a dialog where press 'n' to create a new partition on it, then chose '1'(default) for partition index, also first and last (default) sectors which gives you largest space, the chose 'fd00' for RAID type. Finally, type 'i' to write the partition.  

Then  ```$lsblk``` should give you a new partition new_disk_name1, which also appears in /dev/new_disk_name1

2. Create RAID 1 with the pre-existing disk set as 'missing'
```
$sudo mdadm --create /dev/md1 --level=1 --raid-devices=2 missing /dev/new_disk_name1
```
Now you should see /dev/md1 existing

3. Format the new RAID and copy the pre-existing disk  
This step will erase all data in the formated card  
```
$lsblk -f (this will list all file system type in all card, which in our case is all ext4)
$sudo mkfs.ext4 /dev/md1
```
Now temporally mount the /dev/md1 and copy the pre-existing disk (remember to exclude /raid/*!) into it (and better to use 'rsync' than 'cp' or 'dd')
```
$sudo mkdir /mnt/new_raid
$sudo mount /dev/md1 /mnt/new_raid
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
```
> smartctl is also usefull to monitoring the general health status, e.g. temperature, of the SSDs.
### Ressurect SSD with ERRORMODE firmware (ONLY IF NO WARRANTY)
Now with SAMSUNG MZ7LM1T9HMJP-00005, if you can still communicate via SATA and it shows 'ERRORMODE' on firmware and 1Gb size(instead of 1.9Tb) from SMART data, there is a way to save the SSD but the data will be lost. Given the SSD is worth 6000+SEK, it will be useful.
> basically it follows the guide here: https://blog.muwave.de/2019/09/samsung-ssd-resurrection/
