Welcome to the os_project wiki!

1. To check the CPU utilization breakdown: `mpstat -P 0-9,20-29 1`

2. To check the number of packet rx/tx on a machine: `sar -w -n DEV 1 | grep "enp6s0f0"`