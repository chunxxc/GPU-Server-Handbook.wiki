In this section, we detail the hardware available at each of the servers. This information can be useful to predict how much speed-up you can expect when transitioning from your local computer to the servers, or from one server to the other.

Most of the information included here is accessible from your command-line access, where launching `nvidia-smi`, `lscpu`, `lshw`, `cat /etc/fstab`, or `cat /proc/partitions` will detail the included hardware and some of its specifications.
[[/images/gpu.jpg]]
# DGX-station server (`ise-dgx.ee.kth.se`)
[Nvidia DGX-station](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/dgx-station/nvidia-dgx-station-datasheet-uk.pdf)
- Number of V100: 4
- VRAM Each: 32G
- Number of CPU: 40
- RAM Total: 252G
## System HD drive
- 1.8T
## External SSD drive
- 3X1.8T as raid0
# GPU-equipped server 1 (`gpu1.ee.kth.se`)
[Nvidia Tesla P100-PCIE-16GB](https://www.nvidia.com/en-us/data-center/tesla-p100/)
- Number of P100: 1
- VRAM: 16G

- CPU [Intel(R) Xeon(R) CPU E5-1650 3.50GHz](https://ark.intel.com/content/www/us/en/ark/products/82765/intel-xeon-processor-e5-1650-v3-15m-cache-3-50-ghz.html)
- Number of CPU: 12
- RAM: 62.8kB
## System HD drive
- 2.4T
## External SSD drive
- 800G


