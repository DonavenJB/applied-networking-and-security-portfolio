# Lab 09 — Windows Network Diagnostics (Evidence)

## Where I was
I ran these checks from the Windows VM’s Command Prompt (cmd.exe) to capture a baseline snapshot of host identity, adapter identity, IP settings, and DNS behavior.

## What I captured (screenshots)

### 01 — Host identity
**File:** `01_win_hostname.png`  
**Command:** `hostname`  
**Why I ran it:** Confirms the machine name used in logs and troubleshooting.

### 02 — Adapter + MAC address
**File:** `02_win_getmac-v.png`  
**Command:** `getmac /v`  
**Why I ran it:** Identifies the active NIC and its MAC address (Layer 2 identity).

### 03 — ARP neighbor table
**File:** `03_win_arp-a.png`  
**Command:** `arp -a`  
**Why I ran it:** Shows recent IP→MAC mappings, which helps confirm local segment activity and gateway presence.

### 04 — Full IP configuration
**File:** `04_win_ipconfig-all.png`  
**Command:** `ipconfig /all`  
**Why I ran it:** Captures IP, subnet, gateway, and DNS settings used by the host.

### 05 — DNS resolution test
**File:** `05_win_nslookup-www-lasc-edu.png`  
**Command:** `nslookup www.lasc.edu`  
**Why I ran it:** Confirms DNS resolution behavior and what the configured DNS server returns.

## Commands 
hostname
getmac /v
arp -a
ipconfig /all
nslookup www.lasc.edu
