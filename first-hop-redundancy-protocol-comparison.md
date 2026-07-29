# First Hop Redundancy Protocol (FHRP) Comparison

## Overview

First Hop Redundancy Protocols (FHRPs) provide gateway redundancy by allowing multiple routers to present a single default gateway IP address to end devices.

## HSRP

- Cisco proprietary
- Active/Standby operation
- Uses a virtual IP and virtual MAC
- Supports interface tracking and preemption

## VRRP

- Open standard
- Master/Backup operation
- Multi-vendor support
- Preemption enabled by default

## GLBP

- Cisco proprietary
- Load balancing with gateway redundancy
- Multiple Active Virtual Forwarders (AVFs)
- Better utilization of available gateways

## Comparison

| Feature | HSRP | VRRP | GLBP |
|---------|------|------|------|
| Standard | Cisco | Open | Cisco |
| Gateway Redundancy | Yes | Yes | Yes |
| Load Balancing | No | No | Yes |
| Multi-Vendor | No | Yes | No |

## Verification Commands

### Cisco

- show standby brief
- show vrrp brief
- show glbp brief

## Best Practices

- Enable interface tracking.
- Configure preemption where appropriate.
- Test failover during maintenance windows.
- Monitor state changes using SNMP or Syslog.
- Document virtual IP assignments.
