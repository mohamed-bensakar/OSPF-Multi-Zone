# OSPF Multi-Zone Network

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-1BA0D7)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-8.2.2-orange)
![Routing](https://img.shields.io/badge/Routing-OSPF%20multi--area-green)

A Cisco Packet Tracer lab that splits a network into **three OSPF areas**: a backbone (area 0) and two areas connected to it through Area Border Routers.

![Network topology](images/topology.svg)

## At a Glance

| Routers | Switches | PCs | OSPF areas | Links |
|:---:|:---:|:---:|:---:|:---:|
| 3 (Cisco 2911) | 5 (Catalyst 2960) | 5 | 3 | 12 |

## Objectives

- Build a multi-area OSPF design around a backbone area.
- Connect areas 1 and 2 to area 0 through Area Border Routers (ABRs).
- Link the routers with serial WAN connections using /30 subnets.
- Provide full connectivity between all five LANs.

## Area Design

| Area | Networks | Routers | Role |
|:---:|---|---|---|
| 0 | 192.168.1.0/24, 10.0.0.0/30, 20.0.0.0/30 | Router4, Router5, Router6 | Backbone |
| 1 | 192.168.4.0/24, 192.168.5.0/24 | Router6 | ABR between areas 0 and 1 |
| 2 | 192.168.2.0/24, 192.168.3.0/24 | Router5 | ABR between areas 0 and 2 |

## Addressing Plan

### Router interfaces

| Device | Interface | IP address | Mask | OSPF area |
|---|---|---|---|:---:|
| Router4 | Gi0/0 | 192.168.1.1 | /24 | 0 |
| Router4 | Se0/0/0 | 20.0.0.1 | /30 | 0 |
| Router4 | Se0/0/1 | 10.0.0.1 | /30 | 0 |
| Router5 | Se0/0/0 | 10.0.0.2 | /30 | 0 |
| Router5 | Gi0/0 | 192.168.3.1 | /24 | 2 |
| Router5 | Gi0/1 | 192.168.2.1 | /24 | 2 |
| Router6 | Se0/0/0 | 20.0.0.2 | /30 | 0 |
| Router6 | Gi0/0 | 192.168.4.1 | /24 | 1 |
| Router6 | Gi0/1 | 192.168.5.1 | /24 | 1 |

### PCs (static addressing)

| PC | IP address | Mask | Default gateway | Switch |
|---|---|---|---|---|
| PC7 | 192.168.1.2 | /24 | 192.168.1.1 | Switch7 |
| PC6 | 192.168.2.2 | /24 | 192.168.2.1 | Switch5 |
| PC5 | 192.168.3.2 | /24 | 192.168.3.1 | Switch6 |
| PC3 | 192.168.4.2 | /24 | 192.168.4.1 | Switch3 |
| PC4 | 192.168.5.2 | /24 | 192.168.5.1 | Switch4 |

The switches use their default configuration. See the full [cabling table](docs/cabling.md).

## OSPF Configuration

### Router4 (backbone)

```cisco
router ospf 1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 20.0.0.0 0.0.0.3 area 0
```

### Router6 (ABR, area 1)

```cisco
router ospf 1
 network 20.0.0.0 0.0.0.3 area 0
 network 192.168.4.0 0.0.0.255 area 1
 network 192.168.5.0 0.0.0.255 area 1
```

### Router5 (ABR, area 2)

```cisco
router ospf 1
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.3.0 0.0.0.255 area 2
 network 192.168.2.0 0.0.0.255 area 2
```

Full device configurations are in [`configs/`](configs/).

## How to Run

1. Install **Cisco Packet Tracer 8.2.2** or newer.
2. Clone the repository:
   ```bash
   git clone https://github.com/mohamed-bensakar/OSPF-Multi-Zone.git
   ```
3. Open `OSPF-Multi-Zone.pkt` and wait for the links and OSPF neighbors to come up.
4. Follow the [verification guide](docs/verification.md).

## Repository Structure

```text
OSPF-Multi-Zone/
├── README.md
├── OSPF-Multi-Zone.pkt
├── configs/          # running-config of every router and switch
├── docs/
│   ├── cabling.md
│   ├── verification.md
│   └── improvements.md
└── images/
    └── topology.svg
```

## Roadmap

Planned enhancements are listed in [docs/improvements.md](docs/improvements.md).

## Author

**Mohamed Bensakar** · Networking | Linux | Cybersecurity
GitHub: [@mohamed-bensakar](https://github.com/mohamed-bensakar)
