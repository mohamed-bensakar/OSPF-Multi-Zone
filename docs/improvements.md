# Planned Improvements

These changes are **not yet applied** to the `.pkt` file or to `configs/`.

## 1. Set hostnames and router IDs

All routers are named `Router`, and no OSPF router ID is configured.

| Device | Hostname | Router ID |
|---|---|---|
| Router4 | R4-Backbone | 4.4.4.4 |
| Router5 | R5-ABR | 5.5.5.5 |
| Router6 | R6-ABR | 6.6.6.6 |

Example for Router4 (run `clear ip ospf process` in privileged mode afterwards):

```cisco
hostname R4-Backbone
router ospf 1
 router-id 4.4.4.4
```

## 2. Stop OSPF hellos on LAN interfaces

```cisco
! Router4
router ospf 1
 passive-interface GigabitEthernet0/0
! Router5 and Router6
router ospf 1
 passive-interface GigabitEthernet0/0
 passive-interface GigabitEthernet0/1
```

## 3. Summarize routes at the area borders

```cisco
! Router6
router ospf 1
 area 1 range 192.168.4.0 255.255.254.0
! Router5
router ospf 1
 area 2 range 192.168.2.0 255.255.254.0
```

## 4. Secure the devices

No passwords or SSH are configured yet. Add `enable secret`, console passwords, SSH and OSPF authentication.

## 5. Further additions

- DHCP for the PCs.
- VLANs and port security on the switches.
