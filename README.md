# IAS 2 Final Project – Warehouse Stock Server

IT 65 Information Assurance and Security 2 – Team 1.

We are the security team for a small warehouse. Clerks update the stock list
and the manager reads reports. We build, secure, check, and defend the server.

## Lab

| VM | OS | IP | Role |
|---|---|---|---|
| Server VM | Ubuntu Server 24.04 LTS | 10.10.10.10 | Apache (stock report), SSH (admin), `/srv/inventory` |
| Analyst VM | Kali Linux | 10.10.10.20 | Admin source, Nmap, Wireshark |

Network: `10.10.10.0/24`, VMware host-only (VMnet1).

## Docs

- [Lab setup guide](docs/lab-setup.md)
