# Test plan

**Author:** HAMAILI Ahmed-Imad

This test plan is meant to be executed inside Cisco Packet Tracer after opening `packet-tracer/network-lab.pkt`.

## 1. Check VLAN placement

On Switch1:

```txt
show vlan brief
show interfaces trunk
```

Expected result:

- VLAN 10 contains the blue-group PCs.
- VLAN 30 contains the pink-group PCs.
- `Fa0/7` is a trunk link toward Router0.

## 2. Check router subinterfaces

On Router0:

```txt
show ip interface brief
show running-config | section GigabitEthernet0/0/0
```

Expected result:

- VLAN 10 has gateway `192.168.1.254/26`.
- VLAN 30 has gateway `192.168.1.190/26`.
- The trunk uses 802.1Q encapsulation.

## 3. Check static routing

On both routers:

```txt
show ip route
```

Expected result:

- Router0 has a default route through `10.0.0.2`.
- Router1 has a default route through `10.0.0.1`.

## 4. Check NAT

On Router0:

```txt
show ip nat translations
show ip nat statistics
```

Expected result:

- The static translation maps `192.168.1.2` to `193.13.13.5`.
- Dynamic overload uses the configured public NAT pool.

## 5. Check ACL behavior

On Router0:

```txt
show access-lists
show running-config | include ip access-group
```

Expected result:

- ACL 100 controls traffic coming from VLAN 10.
- ACL 110 protects the internal HTTP server.
- ACL 1 selects internal traffic for NAT overload.

## 6. End-to-end tests

From PCs:

```txt
ping 202.15.13.4
```

From the browser:

```txt
http://192.168.1.2
http://202.15.13.4
```

These tests validate connectivity, routing, HTTP access and the filtering rules.
