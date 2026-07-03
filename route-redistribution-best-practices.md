# Route Redistribution Best Practices

## Overview

Route redistribution enables routes learned from one routing protocol to be advertised into another. It should be implemented carefully to prevent routing loops and instability.

## Common Use Cases

- OSPF to BGP
- BGP to OSPF
- EIGRP to OSPF
- Static routes into dynamic routing protocols

## Design Considerations

- Define redistribution points
- Minimize the number of redistribution boundaries
- Avoid mutual redistribution where possible
- Use route filtering to control advertised prefixes

## Route Control

- Route Maps
- Prefix Lists
- Distribute Lists
- Route Tags

## Common Issues

- Routing loops
- Suboptimal routing
- Missing routes
- Incorrect administrative distance
- Excessive routing updates

## Verification Commands

### Cisco

show ip route
show ip protocols
show ip ospf database
show ip bgp
show route-map

## Best Practices

- Tag redistributed routes
- Filter unnecessary prefixes
- Document redistribution policies
- Validate routing after changes
- Monitor routing table stability
