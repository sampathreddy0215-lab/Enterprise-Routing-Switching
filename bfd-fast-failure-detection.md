# BFD Fast Failure Detection

## Overview

Bidirectional Forwarding Detection (BFD) is a lightweight network protocol used to rapidly detect forwarding-path failures between neighboring network devices.

Traditional routing protocols may take several seconds to detect a failed neighbor. BFD can provide much faster failure detection and notify routing protocols such as BGP and OSPF when connectivity is lost.

## Why BFD Is Used

BFD provides:

- Fast link and path failure detection
- Faster routing convergence
- Protocol-independent failure detection
- Support for BGP and OSPF
- Improved high availability
- Reduced application impact during failures

## Basic Operation

Two BFD-enabled routers establish a BFD session.

```text
Router A
   |
   | BFD Control Packets
   |
Router B
```

Both routers continuously exchange BFD packets.

If the required number of packets is missed, the BFD session transitions to **Down**.

The associated routing protocol is immediately informed about the failure.

## BFD Session States

A BFD session can transition through:

```text
AdminDown
    ↓
Down
    ↓
Init
    ↓
Up
```

### AdminDown

The session has been administratively disabled.

### Down

The BFD neighbor is currently unavailable.

### Init

BFD communication has started but the session is not fully established.

### Up

The BFD session is successfully established.

## Important BFD Timers

BFD commonly uses three important parameters:

```text
Minimum TX Interval
Minimum RX Interval
Multiplier
```

Example:

```text
TX Interval = 300 ms
RX Interval = 300 ms
Multiplier = 3
```

Approximate failure detection:

```text
300 ms × 3 = 900 ms
```

This allows the router to detect some failures in under one second.

## Cisco IOS XE Example

Configure BFD on an interface:

```bash
interface GigabitEthernet0/0
 bfd interval 300 min_rx 300 multiplier 3
```

## BFD with OSPF

Example:

```bash
interface GigabitEthernet0/0
 ip ospf bfd
```

BFD can notify OSPF immediately when the forwarding path fails instead of waiting for normal OSPF dead timers.

## BFD with BGP

Example:

```bash
router bgp 65001
 neighbor 10.10.10.2 remote-as 65002
 neighbor 10.10.10.2 fall-over bfd
```

When BFD detects a failure, BGP can bring down the affected neighbor session much faster than waiting for normal BGP timers.

## Verification Commands

Check BFD neighbors:

```bash
show bfd neighbors
```

Check detailed information:

```bash
show bfd neighbors details
```

For routing validation:

```bash
show ip ospf neighbor
show ip bgp summary
show ip route
```

## Troubleshooting Workflow

1. Verify interface status.
2. Confirm Layer 3 connectivity.
3. Verify BFD configuration on both routers.
4. Check BFD timers.
5. Confirm the BFD session reaches the Up state.
6. Verify routing protocol integration.
7. Review interface errors and packet loss.
8. Test failover behavior.

## Common Problems

### BFD Session Remains Down

Check:

- IP connectivity
- Interface configuration
- BFD configuration
- ACL/firewall filtering
- Device support

### BFD Session Flapping

Possible causes include:

- Packet loss
- Interface errors
- Excessively aggressive timers
- CPU congestion
- Unstable transport paths

### Routing Protocol Does Not React

Confirm BFD has been associated with the required routing protocol or neighbor.

## Production Validation Checklist

- BFD neighbors show Up.
- BFD timers match the design.
- BGP or OSPF is correctly associated with BFD.
- Interfaces have no significant errors.
- Failover testing produces expected convergence.
- Redundant paths become active correctly.
- Monitoring detects BFD session changes.

## Best Practices

- Avoid unnecessarily aggressive BFD timers.
- Validate platform scalability before enabling large numbers of sessions.
- Monitor BFD session flaps.
- Use BFD where rapid convergence provides operational value.
- Test BFD behavior before production deployment.
- Document timer values and routing-protocol dependencies.

## Enterprise Use Case

Consider two enterprise routers connected through redundant WAN paths.

```text
             Primary WAN
Router A ================= Router B
    \                       /
     \                     /
      ===== Backup WAN ====
```

BGP provides routing between the sites.

Without fast failure detection, BGP may take longer to recognize certain forwarding-path failures.

With BFD:

```text
Path Failure
     ↓
BFD Detects Failure
     ↓
BFD Session Down
     ↓
BGP Neighbor Updated
     ↓
Route Withdrawn
     ↓
Backup Path Selected
```

This can significantly reduce convergence time during network failures.
