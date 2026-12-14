# Linux and network labs

[Русская версия](README.ru.md)

Two School 21 DevOps lab reports: Linux server administration and Linux networking.

The reports contain commands, explanations and screenshots for each completed part. The original assignment files and School 21 materials are not included; some task wording remains in the reports. See [NOTICE](NOTICE).

## Labs

| Lab | Topic | Parts |
|---|---|---|
| D01 | Linux: installation, users, network, SSH, disks, logs, cron | 15 |
| D02 | Linux networking: ipcalc, routing, iperf3, firewall, DHCP, NAT, SSH tunnels | 8 |

## What is inside

D01:

- Ubuntu Server installation, users, sudo, timezone and time sync.
- netplan, DHCP, static IP, hostname and DNS.
- SSH server on a custom port, key authentication and UFW.
- Process and disk tools: top, htop, fdisk, df, du, ncdu.
- System logs and a cron job.

D02:

- Subnet and mask calculations with `ipcalc`.
- Static routes between virtual machines.
- `iperf3` throughput tests.
- `iptables` and `nmap`.
- Multi-machine static routing with two routers.
- DHCP with MAC binding.
- NAT and SSH local/remote tunnels.

## Results

- D01: 15 parts completed, with commands and screenshots.
- D02: 8 parts completed, including the SSH tunnel bonus.
- The reports show the full path from a clean Ubuntu Server to a configured host and a routed multi-VM network.

## Repository layout

```text
.
├── .gitignore
├── README.md
├── README.ru.md
├── LICENSE
├── NOTICE
├── d01-linux
│   ├── REPORT.md
│   └── screenshots
└── d02-network
    ├── REPORT.md
    └── screenshots
```

## How to read

Open the report for the lab:

- [D01 — Linux](d01-linux/REPORT.md)
- [D02 — Linux networking](d02-network/REPORT.md)

Screenshots are stored next to each report. The reports are step-by-step and include the commands used.

## Limitations

- Lab reports, not production documentation.
- The commands depend on the VirtualBox and Ubuntu versions used in the lab.
- Usernames and paths in screenshots are from the original lab environment.
- There is no automation code; this repository documents completed manual work.
- Original assignment files and School 21 materials are not included; some task wording remains in the reports.

## License

MIT for the original report text. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
