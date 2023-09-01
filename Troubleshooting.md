### The full manual of DGX station is available (https://docs.nvidia.com/dgx/dgx-station-user-guide/)
It contains information for most troubleshooting on hardware and kernels.
### Driver/Kernel mismatch after reboot
Run ```sudo nvidia-bug-report.sh``` to get the nvidia-bug-report.log.gz. You can unzip it ```uzip -d nvidia-bug-report.log.gz``` and use vim to read through it. It is a very long log file so I recommend you to just search for keywords like 'mismatch'. You can also send the file directly to Nvidia support for further instructions.