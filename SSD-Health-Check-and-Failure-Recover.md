Currently, there are 4 identical SSDs on the dgx-station, among which one is the OS storage mounted on /, other three cards formating Raid5 array as data storage. Set the Raid level to 5 to prevent total data loss.

### Commandline tool to check SSD health
```
$lsblk
$sudo mdadm -D /dev/md0
```
These two commands show useful information about the current Raid array. In rare case, you will need to stop the raid and completely rebuild it with (data will be lost if operating under Raid0)
```
$sudo mdadm --stop
$sudo configure_raid_array.py -r
```
Most commonly, the Raid array is broken due to SSD failure. If this is the case, do not hesitate to **contact the suppliers for replacement** as although we bought the dgx-station with one-year warranty. 'if you purchase	a one-year plan	the following hardware-related	Support	Services will have a	duration of three years	following your purchase	of a DGX Station' https://images.nvidia.com/content/technologies/deep-learning/pdf/NVIDIA-DGX-Support-Services-170817.pdf
```
$sudo hdfparm -I /dev/*
$sudo smartctl -a /dev/*
```
> smartctl is also usefull to monitoring the general health status, e.g. temperature, of the SSDs.
### SSD with ERRORMODE firmware (only use this method when the warranty expired (hardware warranty is three years and until 2022 summer perhaps)
Now with SAMSUNG MZ7LM1T9HMJP-00005, if you can still communicate via SATA and it shows 'ERRORMODE' on firmware and 1Gb size(instead of 1.9Tb) from SMART data, there is a way to save the SSD but the data will be lost. Given the SSD is worth 6000+SEK, it will be useful.
> basically it follows the guide here: https://blog.muwave.de/2019/09/samsung-ssd-resurrection/