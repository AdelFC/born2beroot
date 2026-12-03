# born2beroot

School 42 project · System administration · 2025

A Debian virtual machine installed and hardened by hand, following a strict set of security rules.

## What it does

- Installs Debian without a graphical interface, on encrypted partitions managed with LVM.
- Restricts access: SSH on port 4242 only with root login disabled, a UFW firewall, a strong password policy and a logged `sudo` configuration.
- Runs a monitoring script every ten minutes with cron, which broadcasts the machine's CPU, memory, disk and network status to every terminal.

## What is in this repository

The machine itself is not versioned. As the subject requires, the repository only holds `signature.txt`, the SHA-1 signature of the virtual disk that was evaluated.
