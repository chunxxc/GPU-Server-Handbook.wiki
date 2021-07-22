Currently, there are 5 identical SSDs on the dgx-station, among which No1 is the OS storage mounted on /, cards No2-4 on /raid_storage. Cards  2-4 act as a Raid-5 array for data storage. Card No5 is the mirror of No1 since they are in Raid 1. (We use to have the Raid level 0 to achieve maximum storage space, but well, the SSD is too fragile to risk data loss) 
### Creating new RAID 1
The first thing is to **shut down the station** and gets the spare SSD card physically mounted;  
To create a new RAID without erasing all data, I followed this guide: https://wiki.archlinux.org/title/Convert_a_single_drive_system_to_RAID. But here is a summary:
1. 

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
