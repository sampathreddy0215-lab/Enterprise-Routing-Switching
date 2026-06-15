# BGP Route Optimization

## Objective

Optimize BGP routing to improve network performance, path selection, redundancy, and traffic engineering.

## Key BGP Attributes

### Local Preference

- Preferred within an AS
- Higher value wins

### AS Path

- Shortest AS path preferred
- Used for inbound traffic engineering

### MED

- Influences external path selection
- Lower value preferred

### Weight

- Cisco proprietary
- Higher value preferred

## Best Practices

### Route Summarization

Benefits:
- Smaller routing tables
- Faster convergence
- Reduced CPU utilization

### Route Filtering

Use:
- Prefix Lists
- Route Maps
- AS Path Filters

### Redundancy

- Dual ISP Connectivity
- Diverse Physical Paths
- BGP Fast Failover

## Monitoring

- Neighbor State
- Route Changes
- Prefix Advertisements
- Flapping Detection

## Troubleshooting Commands

show ip bgp summary

show ip bgp

show ip route bgp

show bgp ipv4 unicast

## Real-World Example

Optimized BGP path selection across multiple WAN providers by tuning Local Preference and AS Path attributes, reducing latency and improving application performance for enterprise branch locations.
