*This project has been created as part of the 42 curriculum by asylla.*

# NetPractice

## Description

**NetPractice** is an introduction to computer networking, and the first project of the 42
common core that deals with the network layer of the TCP/IP stack. There is no program to
write: the project is a set of **ten small simulated networks**, each one deliberately
broken, displayed in a browser interface. For every level the interface draws a topology
of hosts, switches, routers and sometimes the Internet, lists one or more **objectives**
("Client A must reach Client B"), and lets you edit the fields that are greyed out of the
diagram: **IP addresses, subnet masks, default gateways and routing table entries**.

The goal is to repair every topology — until each objective turns **OK** — and therefore to
build a working, practical understanding of:

- IPv4 addressing and **CIDR** notation (`/24`, `/26`, `/30` …);
- **subnet masks**, block sizes, network / broadcast / usable ranges;
- **private (RFC 1918) versus public** addressing;
- **default gateways** and **routing tables** (destination + next hop, longest-prefix match);
- the role of a **switch** (one broadcast domain) versus a **router** (one interface per network);
- how packets actually travel end to end, in **both directions**.

### What is in this repository

| File | Content |
| --- | --- |
| `level1.json` … `level10.json` | The ten exported configurations, one per level (levels 1 to 10) |
| `README.md` | This file |

## Instructions

### Getting and running the training interface

The training interface is provided as an archive attached to the project page on the 42
intranet (it is not redistributed here). Extract it and start the local web server:

```bash
# 1. get the archive from the intranet, then:
tar -xf netpractice.tar.gz          # or unzip, depending on the archive
cd netpractice

# 2. serve it locally
./run.sh                            # if the archive provides it
# or, without run.sh:
python3 -m http.server 8080
```

Then open **<http://localhost:8080/index.html>** in a browser.

> The page must be served over `http://`, not opened as a `file://` path — the interface
> loads its levels through HTTP requests.

### Using the interface

1. In the **Training** tab, enter your 42 intranet **login** and press *Start!*. The levels
   are generated from the login, so the addresses are reproducible.
2. Read the objectives at the top of the level. Only the **unshaded fields** are editable;
   shaded fields are locked and are part of the puzzle.
3. Fill in the addresses, masks, gateways and routes, then click **Check again**. The log
   panel at the bottom traces the packets and shows in red where a packet is dropped
   (missing route, unreachable next hop, invalid address, overlapping subnets…).
4. Click **Next level** once every objective is green.

### Exporting the configurations (mandatory)

For **each** of the ten levels, in **training mode with your login entered**, click
**Get my config**: a `levelN.json` file is downloaded. Keep the default file names.

### Submission requirements

- The project contains **exactly ten levels, numbered 1 to 10**. One configuration must be
  exported for each of them.
- **The 10 exported configuration files — one per level, from `level1.json` to
  `level10.json` — must be placed at the root of the Git repository**, named exactly
  `level1.json`, `level2.json`, `level3.json`, … `level10.json`.
- `README.md` must also be present at the root of the repository.
- Only the content of the repository is evaluated, so double-check the file names and the
  login used for the export before pushing.
- During the defense, **three levels chosen at random between 6 and 10** must be solved in
  the **Evaluation** tab within a limited time (15 minutes), with randomly generated
  addresses. **No external tool is allowed** — a simple calculator such as `bc` is the only
  tolerance, so all binary/subnet arithmetic has to be done mentally.

### How the levels progress

| Level | Topology | Concept introduced |
| --- | --- | --- |
| 1 | Two pairs of directly connected hosts | Two machines talk only if in the same subnet |
| 2 | Hosts with masks already set | One mask per link, valid host addresses, reserved addresses |
| 3 | Three hosts behind a switch | A switch does not split anything: one single subnet |
| 4 | Hosts, a switch, a router | A router's interfaces sit on distinct, non-overlapping subnets |
| 5 | Two hosts, one router, first routing tables | Default gateway and the structure of a route entry |
| 6 | A host reaching the Internet | Public vs private addressing, default route out |
| 7 | Two routers back to back | Splitting a range into non-overlapping subnets (`/30` links) |
| 8 | Hosts, two routers, an ISP, the Internet | Several routes per router, end-to-end path |
| 9 | Four hosts, two routers, a switch, the Internet | Everything at once, mixed mask sizes |
| 10 | Same scale, most fields locked | Deducing the free values from the locked constraints |

## Resources

### Documentation and references

- *Computer Networking: A Top-Down Approach* — Kurose & Ross (chapters 1, 4 and 5:
  the link layer, the network layer, routing).
- **Practical Networking — Subnetting Mastery** (video series): the fastest way to subnet
  mentally, which is the skill the defense actually tests.
- **Subnetting Practice**: drills to compute network / broadcast / usable ranges by hand.
- `man python3`, `man tar`, `man ss` — for serving and inspecting the interface locally.

### Networking concepts studied in this project

- **TCP/IP addressing** — IPv4 format, network part vs host part, CIDR (`/n`) notation.
- **Subnet masks** — contiguous masks, block size (`256 − mask octet`), network address,
  broadcast address, usable host range, `2^(32−n) − 2` hosts.
- **Private vs public addressing** — RFC 1918 ranges, why an interface facing the Internet
  cannot use one.
- **Default gateways** — what a host does when the destination is outside its own subnet.
- **Routers** — several interfaces, one subnet per interface, no overlapping subnets,
  directly connected networks known for free, static routes for remote networks,
  longest-prefix match, default route `0.0.0.0/0`.
- **Switches** — layer 2 forwarding inside one broadcast domain, MAC address learning, no
  IP configuration and no separation of networks.
- **OSI model and TCP/IP stack** — layers 1 to 7, which device and which address unit
  belongs to which layer (frames/MAC at layer 2, packets/IP at layer 3, segments/ports at
  layer 4).
- **End-to-end packet path** — the destination IP never changes along the path, while the
  MAC address is rewritten at every hop; routing must work in both directions, so the
  reply path has to be valid too.
- **ARP** — the reason a next hop must always be located on a directly connected subnet.

### Use of AI

AI was used **strictly as a study and documentation aid**, never to produce the
configurations:

- **Studying the concepts** — asking for plain-language explanations and worked examples of
  subnetting (block-size method), of the difference between a switch and a router, and of how
  a routing table resolves a destination (longest-prefix match).
- **Checking my reasoning** — submitting my own hand-computed network / broadcast / usable
  ranges and my draft routing tables to be reviewed, so that a mistake in my method was
  caught before the defense.
- **Writing this README** — drafting and structuring the Description, Instructions and
  Resources sections from my own notes and from the project subject.

All the subnet calculations were verified by hand, and the configuration files
(`level1.json` … `level10.json`) were produced by solving the ten levels directly in the
training interface with my own login, then exported with **Get my config**.
