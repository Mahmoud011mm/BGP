# BGP

## Topology & Addressing

### Autonomous Systems
* **Enterprise AS:** `AS 65000` (`R1`, `R2`, `R3`)
* **Service Provider AS:** `AS 65001` (`SPR1`)

### IP Addressing Table

| Device | Interface | IP Address / Prefix | Role / Notes |
| :--- | :--- | :--- | :--- |
| **R1** | `Loopback0` | `1.1.1.1/32` | Router ID / Loopback |
| **R1** | `GigabitEthernet0/0` | `100.0.0.2/30` | eBGP link to `SPR1` |
| **R1** | `GigabitEthernet0/1` | `10.0.12.1/30` | Link to `R2` |
| **R1** | `GigabitEthernet0/2` | `10.0.13.1/30` | Link to `R3` |
| **R2** | `Loopback0` | `2.2.2.2/32` | Loopback interface |
| **R2** | `GigabitEthernet0/0` | `10.0.12.2/30` | Link to `R1` |
| **R2** | `GigabitEthernet0/1` | `10.0.23.1/30` | Link to `R3` |
| **R3** | `Loopback0` | `3.3.3.3/32` | Loopback interface |
| **R3** | `GigabitEthernet0/1` | `10.0.13.2/30` | Link to `R1` |
| **R3** | `GigabitEthernet0/0` | `10.0.23.2/30` | Link to `R2` |
| **SPR1** | `GigabitEthernet0/0` | `100.0.0.1/30` | eBGP peer (`AS 65001`) |
| **Remote Server** | — | `15.0.0.1` | External test destination |

---

## Lab Objectives
1. Attempt to ping the remote server (`15.0.0.1`) from `R2` or `R3` (expected to fail initially).
2. Configure **eBGP** between `R1` (`AS 65000`) and `SPR1` (`AS 65001`) (`SPR1` is pre-configured).
3. Advertise each loopback interface (`1.1.1.1/32`, `2.2.2.2/32`, `3.3.3.3/32`) into BGP.
4. Advertise the `10.0.12.0/30`, `10.0.23.0/30`, and `10.0.13.0/30` subnets using a **single** BGP `network` command with a `/16` mask by creating a static route to `Null0` on `R1`.
5. Verify end-to-end connectivity by pinging `15.0.0.1` from `R2` or `R3`.

---

## Solution Configuration (R1)

```ios
! 1. Create a static summary route to Null0 so the /16 prefix exists in R1's RIB
ip route 10.0.0.0 255.255.0.0 Null0

! 2. Configure eBGP and advertise loopbacks + summary route
router bgp 65000
 bgp log-neighbor-changes
 neighbor 100.0.0.1 remote-as 65001
 !
 network 1.1.1.1 mask 255.255.255.255
 network 2.2.2.2 mask 255.255.255.255
 network 3.3.3.3 mask 255.255.255.255
 network 10.0.0.0 mask 255.255.0.0
```

### Why `Null0` Is Required
* **BGP RIB Match Rule:** BGP only advertises a network statement if an **exact prefix and subnet mask match** already exists in the local routing table (`show ip route`). Because `R1` only knows the individual `/30` subnets, `ip route 10.0.0.0 255.255.0.0 Null0` injects the `/16` route into the routing table so BGP can advertise it.
* **Loop Prevention:** Any traffic arriving at `R1` for an unassigned subnet within `10.0.0.0/16` is dropped locally at `Null0` instead of following R1's default route (`0.0.0.0/0`) back toward `SPR1`, while active `/30` subnets still match via longest-prefix match[cite: 2, 3].

---

## Verification Commands

### On R1
```ios
show ip bgp summary
show ip bgp
show ip route
```
* Confirm `100.0.0.1` is in the **Established** state (a number under `State/PfxRcd`).
* Verify `S 10.0.0.0/16 is directly connected, Null0` appears in the routing table[cite: 2].

### On R2 / R3
```ios
ping 15.0.0.1
