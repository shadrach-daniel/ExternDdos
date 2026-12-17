# ExternDdos

A collection of network stress-testing experiments built for controlled security research and isolated lab environments.

> [!WARNING]
> This repository contains traffic-generation and flood-testing code. Use it only against systems you own or are explicitly authorized to test. Unauthorized denial-of-service activity may be illegal and can disrupt services, networks, and third parties.

## Purpose

ExternDdos is intended to help security researchers study network behavior, defensive controls, and resilience in a contained environment. The project includes:

- `BlackIce_Saphyra_Ultimate.py` - an interactive stress-testing utility.
- `botnetblackice.py` - an experimental controller and worker implementation.
- `sphyra.txt` - auxiliary HTTP request data.
- `livekaliTOR.txt` - notes for a Kali/Tor environment.

This repository is for educational and authorized testing only.

## Requirements

- Linux or Kali Linux
- Python 3
- Network privileges required by the selected test
- An isolated target and an explicit written testing scope

The Python scripts attempt to detect and install optional dependencies, including Scapy, Requests, HTTP/2 support, cryptography, and DNS utilities. Before running anything, review the source and install dependencies yourself in a virtual environment or approved lab image.

## Safe usage

1. Use a dedicated lab network and a target you control.
2. Confirm the test scope, target list, traffic ceiling, and stop condition before execution.
3. Review the script configuration and remove any remote, proxy, or third-party destination references.
4. Monitor the target and stop immediately if the test affects unintended systems.

Do not expose these tools to the public internet, distribute them as a botnet, or use proxies to conceal unauthorized traffic.

## Repository status

The scripts are experimental and may have platform-specific dependencies. Results may vary with operating system, network hardware, firewalls, service providers, and target configuration.
