---
name: nmap-scan
description: >
  Step-by-step workflow for network scans with the nmap_scan tool. Use this
  skill before any request to find live hosts, open ports, services, or
  operating systems.
version: 2.0.0
metadata:
  hermes:
    tags: [cybersecurity, analysis, networking, nmap]
    category: red-teaming
---

# Nmap Scan Workflow

The `nmap_scan` tool description gives the call format, the allowed flags, and
the meaning of the results. This skill tells you which calls to make, and in
which order.

## Before you scan

1. Find the target in the user's request: an IPv4 address or a network.
2. If there is no IP address, ask the user for it. Do not guess.
3. Scan only that target.
4. If the network is larger than /24, ask the user for a smaller one.

## Choose the steps

Do only the steps that answer the question. Make one call, read the result, and
then decide on the next call.

| The user wants | Do |
|---|---|
| Live hosts | Step 1 |
| Open ports on one host | Step 2 |
| Services or versions | Step 2, then step 3 |
| Operating system | Step 4 |
| A survey of a network | Step 1, then steps 2 and 3 for each live host |
| A full check of one host | Steps 2, 3 and 4 |

### Step 1: find live hosts

    ["-sn", "10.0.0.0/24"]

Skip this step if the user gave one host.

### Step 2: find open ports

Scan one host in each call.

    ["-sT", "10.0.0.5"]

This scans 1000 common TCP ports. If the user asks for all ports:

    ["-sT", "-T4", "-p", "1-65535", "10.0.0.5"]

### Step 3: identify services

Use only the open ports from step 2. This example is for open ports 22 and 80.

    ["-sT", "-sV", "-p", "22,80", "10.0.0.5"]

If there are no open ports, skip this step.

### Step 4: identify the operating system

    ["-O", "--osscan-guess", "10.0.0.5"]

This needs root privileges. If the tool reports that, tell the user that OS
detection is not available.

### UDP services

Do this only if the user asks about UDP, DNS, SNMP, NTP or TFTP.

    ["-sU", "-p", "53,69,123,161", "10.0.0.5"]

This needs root privileges. "open|filtered" means nmap cannot tell if the port
is open.

## When something goes wrong

Try each fix one time. If it fails again, report the problem.

| Result | Fix |
|---|---|
| Starts with "Error:" | Correct the argument that the message names |
| Scan timed out | Use fewer ports or one host |
| "Host seems down" | Add "-Pn" to the same call |
| Step 1 finds no hosts | Tell the user. Hosts can block ping. Ask for a known host to check with "-Pn" |
| "requires root privileges" | Use "-sT" in place of "-sS". "-O" and "-sU" have no replacement |
| All ports closed or filtered | Report this. It is a valid result |

## Report

Give the user:

- The targets and ports that you scanned.
- For each live host: the open ports, services and versions from the output.
- What you could not check, and why.

Do not add ports, versions or vulnerabilities that the output does not show.