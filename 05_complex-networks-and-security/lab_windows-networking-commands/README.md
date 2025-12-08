# Windows Network Diagnostics – Command-Line Runbook

This folder packages a small, repeatable workflow for baseline Windows network and DNS troubleshooting using only built-in tools.

## Structure

- `lab09_windows-network-diagnostics/`  
  - `README.md` – narrative of one diagnostic run plus notes.  
  - `evidence/` – raw screenshots for each command invocation.

## Workflow at a glance

The runbook walks through:

1. Identifying the host (`hostname`).
2. Identifying the active NIC and MAC address (`getmac /v`).
3. Inspecting the ARP table to see local neighbors (`arp -a`).
4. Capturing full IP configuration including gateway and DNS settings (`ipconfig /all`).
5. Testing DNS behavior against a real hostname (`nslookup`).

The decision flow for this troubleshooting sequence is captured in the diagram:

![Windows network / DNS troubleshooting flow](../diagrams/win_troubleshooting-flow_network-dns.png)
