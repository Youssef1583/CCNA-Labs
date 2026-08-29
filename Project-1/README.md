# CCNA Lab 1 – Basic Router Configuration

## Description

This lab demonstrates the basic configuration and initial setup of Cisco routers using Cisco Packet Tracer.

The topology simulates a company with two branches connected through a Core Router that represents a Service Provider.

## Network Topology

- 3 Cisco Routers
- 2 Company Branches
- 1 Core Router acting as a Service Provider
- The Core Router connects both branches

## Configuration

Basic configurations were applied to all routers, including:

- Hostname configuration
- Privileged EXEC password (`enable secret`)
- VTY line configuration
- VTY password and login authentication

## Cisco IOS Commands

```bash
enable
configure terminal
hostname <hostname>
enable secret <password>

line vty 0 4
password <password>
login
