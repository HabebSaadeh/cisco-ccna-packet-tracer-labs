# My Cisco CCNA Infrastructure Portfolio

Welcome! This repository documents my practical learning journey as I learn networking and prepare to break into the field. Instead of just reading theory, I built these 100 (They are less than that at the moment, I said 100 just to challenge myself) topologies to understand the real-world networking, configurations, and cause-and-effect of engineering choices. 

---

## Laboratory Catalog

### Part 1: Small Office & Local Connectivity

* **[Lab 01: Single-Switch LAN Baseline](./Part-01-Small-Office-LAN/lab-01-switch-lan-baseline.pkt)**
    * **What I did:** Built a secure local network layer from scratch. Initialized line access, locked down Privileged EXEC mode with Type 5 MD5 hashing, and masked plain-text credentials.
    * **The Validation:** Verified how the switch dynamically maps physical source hardware addresses to internal ports and monitored table properties.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW1# show mac address-table dynamic
                  Mac Address Table
        -------------------------------------------
        Vlan    Mac Address       Type        Ports
        ----    -----------       --------    -----
          1    0004.9ae9.1322    DYNAMIC     Fa0/2
          1    0030.f250.c189    DYNAMIC     Fa0/4
          1    0060.5cd5.d8ed    DYNAMIC     Fa0/1
          1    00d0.bc28.d912    DYNAMIC     Fa0/3
        ```
        </details>

* **[Lab 02: Advanced Switch Port Diagnostics & Duplex Mismatches](./Part-01-Small-Office-LAN/lab-02-switch-duplex-diagnostics.pkt)**
    * **What I did:** Intentionally forced a speed and duplex configuration anomaly between two interconnecting switches (one side hardcoded to full-duplex, the neighbor left to fall back to half-duplex).
    * **The Validation:** Analyzed why the link deceptively displays an "up/up" state while tracking physical port interface counters to watch packet drops, late collisions, and CRC errors accumulate.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW1# show interfaces fastEthernet 0/24
        FastEthernet0/1 is up, line protocol is up (connected)
          Full-duplex, 100Mb/s, media type is 100BaseTX
          1423 input errors, 1423 CRC, 0 frame
          0 output errors, 0 collisions, 0 late collisions

        SW2# show interfaces fastEthernet 0/24
        FastEthernet0/1 is up, line protocol is up (connected)
          Half-duplex, 100Mb/s, media type is 100BaseTX
          0 input errors, 0 CRC, 0 frame
          915 output errors, 1240 collisions, 915 late collisions
        ```
        </details>

* **[Lab 03: Inter-Subnet Edge Gateway Deployment](./Part-01-Small-Office-LAN/lab-03-edge-gateway-deployment.pkt)**
    * **What I did:** Brought up a localized corporate file server on a completely separate subnet and bound the default gateway interfaces on a 2911 router.
    * **The Validation:** Tracked the exact execution mechanics of end-host ARP requests and documented why the first ICMP ping packet invariably drops (`.!!!!`) while waiting for address resolution.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        PC-A> ping 192.168.2.10
        Pinging 192.168.2.10 with 32 bytes of data:
        Request timed out.
        Reply from 192.168.2.10: bytes=32 time=10ms TTL=127
        
        R1# show arp
        Protocol  Address          Age (min)  Hardware Addr   Type   Interface
        Internet  192.168.1.50             2  0002.14a3.11b2  ARPA   GigabitEthernet0/0
        Internet  192.168.2.10             0  000d.bd61.c11a  ARPA   GigabitEthernet0/1
        ```
        </details>

* **[Lab 04: Classless Addressing & VLSM Design](./Part-01-Small-Office-LAN/lab-04-classless-vlsm-constraints.pkt)**
    * **What I did:** Took a flat network block and carved it out using custom classless prefix boundaries to support a tight 30-host maximum per subnet segment.
    * **The Validation:** Audited the Layer 3 routing database to differentiate how the router tracks parent classless summary routes versus its internal `/32` host paths.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R1# show ip route connected
             192.168.50.0/24 is variably subnetted, 4 subnets, 2 masks
        C       192.168.50.0/27 is directly connected, GigabitEthernet0/0
        L       192.168.50.1/32 is directly connected, GigabitEthernet0/0
        ```
        </details>

---

### Part 2: Medium Enterprise Topologies

* **[Lab 05: Multi-Router WAN Link Baseline](./Part-02-Medium-Enterprise/lab-05-dual-router-core.pkt)**
    * **What I did:** Linked two regional corporate branch offices using a tight, isolated `/30` point-to-point transit subnet between the router interfaces.
    * **The Validation:** Proved why cross-subnet communications fail immediately out of the box despite "up/up" interface configurations, due to the empty state of remote networks in the routing table.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R1# show ip interface brief | include Gigabit
        GigabitEthernet0/0     192.168.12.1    YES manual up                    up
        GigabitEthernet0/1     10.1.1.1        YES manual up                    up
        
        R1# show ip route
        -- Output truncated: Only directly connected subnets visible --
        ```
        </details>

* **[Lab 06: Next-Hop IPv4 Static Routing](./Part-02-Medium-Enterprise/lab-06-next-hop-static-routing.pkt)**
    * **What I did:** Manual traffic engineering between branch sites using next-hop IP static route statements.
    * **The Validation:** Examined the routing table logic to show how next-hop routing forces recursive lookups, and verified the default Administrative Distance (AD) metrics of static routes.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R1# show ip route static
        Codes: L - local, C - connected, S - static
        
        S    10.2.2.0/24 [1/0] via 192.168.12.2
        ```
        </details>

* **[Lab 07: Exit-Interface Static Routing & Proxy ARP](./Part-02-Medium-Enterprise/lab-07-exit-interface-proxy-arp.pkt)**
    * **What I did:** Cleared out the previous next-hop routes and re-engineered path maps using only the outbound physical exit interface designator.
    * **The Validation:** Witnessed the deceptive "directly connected" illusion the router displays in the routing table and analyzed how this forces the device to rely completely on Proxy ARP resolution for every destination.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R1# show ip route static
        Codes: L - local, C - connected, S - static
        
        S    10.2.2.0/24 is directly connected, GigabitEthernet0/0
        ```
        </details>

* **[Lab 08: Multi-Router Ring Backbone Topology](./Part-02-Medium-Enterprise/lab-08-three-router-ring-backbone.pkt)**
    * **What I did:** Built a highly available, triangular three-router core ring infrastructure linking Alpha, Beta, and Gamma sites.
    * **The Validation:** Programmed and verified Fully Specified Static Routes (mapping both the local exit port and the exact neighbor gateway IP) to ensure predictable, deterministic loop-free forwarding.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R_Alpha# show ip route static
        S    192.168.20.0/24 [1/0] via 10.12.0.2, GigabitEthernet0/0
        S    192.168.30.0/24 [1/0] via 10.31.0.2, GigabitEthernet0/1
        ```
        </details>

---

### Part 3: Large Corporate Edge Infrastructure

* **[Lab 09: Hub-and-Spoke Enterprise Core](./Part-03-Large-Corporate-Edge/lab-09-hub-and-spoke-enterprise.pkt)**
    * **What I did:** Provisioned a central corporate headquarters (Hub) routing core acting as the single transit path for two isolated branch operations (Spokes) using a wide `/23` address block.
    * **The Validation:** Tracked data packets mid-transit to verify the absolute immutability of Layer 3 IP headers versus the constant rewrite and translation of Layer 2 MAC address frames at every single router hop.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R_HQ# show ip route static
        S    172.16.2.0/24 [1/0] via 10.0.1.2
        S    172.16.3.0/24 [1/0] via 10.0.2.2
        ```
        </details>

* **[Lab 10: Enterprise Edge & Gateway of Last Resort](./Part-03-Large-Corporate-Edge/lab-10-enterprise-edge-default-routing.pkt)**
    * **What I did:** Established a strict border perimeter network connecting a multi-subnet corporate topology to an external simulated ISP endpoint over a public IP space (`203.0.113.0/30`).
    * **The Validation:** Configured and evaluated a candidate default path (`0.0.0.0/0`) to verify how the routing engine populates its "Gateway of Last Resort" flag.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R_CorpEdge# show ip route
        Gateway of last resort is 203.0.113.2 to network 0.0.0.0
        
        S* 0.0.0.0/0 [1/0] via 203.0.113.2
        ```
        </details>

---

### Part 4: Classless Subnetting Mastery & VLSM Design

* **[Lab 11: Fixed Class C Subdivision](./Part-04-Subnetting-and-VLSM/lab-11-fixed-class-c-subdivision.pkt)**
    * **What I did:** Partitioned a generic Class C block into 4 identical, structured blocks using the classic subnet formula to isolate broadcast boundaries for 45-device rooms.
    * **The Validation:** Verified successful cross-subnet transit across the newly structured `/26` segments and monitored local interface tracking.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R1# show ip route connected
             192.168.1.0/24 is variably subnetted, 4 subnets, 2 masks
        C       192.168.1.0/26 is directly connected, GigabitEthernet0/0
        C       192.168.1.64/26 is directly connected, GigabitEthernet0/1
        ```
        </details>

* **[Lab 12: High-Speed Arbitrary Subnet Mapping](./Part-04-Subnetting-and-VLSM/lab-12-block-size-trick-mapping.pkt)**
    * **What I did:** Practiced the real-world decimal **Block Size Trick** (`256 - Mask Value`) to find network boundaries instantly without tedious binary-to-decimal expansion.
    * **The Validation:** Verified that host `192.168.5.57/27` falls cleanly inside the native `192.168.5.32` subnet container block.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R1# show ip route connected
        C       192.168.5.32/27 is directly connected, GigabitEthernet0/0
        ```
        </details>

* **[Lab 13: Zero-Waste Router Interconnects](./Part-04-Subnetting-and-VLSM/lab-13-point-to-point-zero-waste.pkt)**
    * **What I did:** Optimized serial-equivalent link configurations between point-to-point routers by transitioning away from heavy subnet masks down to zero-overhead limits.
    * **The Validation:** Compared a traditional `/30` point-to-point allocation against a modern, zero-overhead `/31` mask config to prove the router handles directed links without network or broadcast ID padding.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R_Left# show ip interface brief | include Gigabit0/0
        GigabitEthernet0/0     10.10.10.0      YES manual up                    up
        
        R_Right# show ip interface brief | include Gigabit0/0
        GigabitEthernet0/0     10.10.10.1      YES manual up                    up
        ```
        </details>

* **[Lab 14: Class B Subnetting Matrix Optimization](./Part-04-Subnetting-and-VLSM/lab-14-class-b-matrix-optimization.pkt)**
    * **What I did:** Shifted subnetworking boundaries into a large Class B address environment, managing block size changes directly in the third octet.
    * **The Validation:** Isolated an arbitrary host block (`172.25.217.192/21`) and proved it resolves directly to the `172.25.216.0` prefix space.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R1# show ip route | include 172.25
        C       172.25.216.0/21 is directly connected, GigabitEthernet0/0
        ```
        </details>

* **[Lab 15: Class A Massive Scaling Scheme](./Part-04-Subnetting-and-VLSM/lab-15-class-a-massive-scaling.pkt)**
    * **What I did:** Borrowed 11 bits out of a default `/8` enterprise block to generate thousands of isolated corporate subnets with customizable host spaces.
    * **The Validation:** Tracked down the exact network parameters for a specific host IP (`10.217.182.223`) out of millions of possible combinations.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R1# show ip route | include 10.
        C       10.192.0.0/11 is directly connected, GigabitEthernet0/0
        ```
        </details>

* **[Lab 16: Chronological VLSM Network Engineering](./Part-04-Subnetting-and-VLSM/lab-16-chronological-vlsm-design.pkt)**
    * **What I did:** Hard-enforced the golden rule of Variable-Length Subnet Masking: sorting and provisioning varied site requirements chronologically from the absolute largest host footprint down to the smallest link.
    * **The Validation:** Carved out Tokyo and Toronto offices cleanly out of a single `/24` space without overlapping a single bit boundary.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R_Tokyo# show ip route connected
        C       192.168.1.0/25 is directly connected, GigabitEthernet0/0   (Tokyo LAN A)
        C       192.168.1.224/28 is directly connected, GigabitEthernet0/1 (Tokyo LAN B)
        ```
        </details>

---

### Part 5: Virtual LAN Isolation & Layer 2 Segmentation

* **[Lab 17: Flat Network Broadcast Domain Audit](./Part-05-VLAN-and-Layer2-Segmentation/lab-17-flat-network-broadcast-audit.pkt)**
    * **What I did:** Analyzed a flat, unsegmented Layer 2 switch fabric where multiple departments shared the default factory configuration.
    * **The Validation:** Utilized Simulation Mode to watch a single broadcast frame clone itself and force every host NIC in the company to waste CPU resources processing a localized broadcast storm.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW1# show vlan brief
        VLAN Name                             Status    Ports
        ---- -------------------------------- --------- -------------------------------
        1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
        ```
        </details>

* **[Lab 18: Logical VLAN Database Creation](./Part-05-VLAN-and-Layer2-Segmentation/lab-18-logical-vlan-database-creation.pkt)**
    * **What I did:** Broke up the flat layout by creating custom logical database containers for Engineering, HR, and Sales inside the switch database.
    * **The Validation:** Verified database persistence and checked that named VLAN matrices are ready before connecting devices.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW1# show vlan brief
        VLAN Name                             Status    Ports
        ---- -------------------------------- --------- -------------------------------
        10   Engineering                      active    
        20   HumanResources                   active    
        30   Sales                            active    
        ```
        </details>

* **[Lab 19: Access Port VLAN Binding](./Part-05-VLAN-and-Layer2-Segmentation/lab-19-access-port-vlan-binding.pkt)**
    * **What I did:** Hardcoded individual physical switchports into single-VLAN access mode, removing them from the global default network.
    * **The Validation:** Audited the switch's hardware allocation map to prove that the interfaces have migrated into completely isolated forwarding pools.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW1# show vlan brief
        VLAN Name                             Status    Ports
        ---- -------------------------------- --------- -------------------------------
        10   Engineering                      active    Fa0/1
        20   HumanResources                   active    Fa0/2
        30   Sales                            active    Fa0/3
        ```
        </details>

* **[Lab 20: Layer 2 Broadcast Isolation Verification](./Part-05-VLAN-and-Layer2-Segmentation/lab-20-layer2-broadcast-isolation-test.pkt)**
    * **What I did:** Executed a full validation test across the newly segmented access layer to verify BUM (Broadcast, Unknown Unicast, Multicast) traffic constraints.
    * **The Validation:** Proved via Simulation Mode that a broadcast originating in VLAN 10 is completely blocked from bleeding into ports assigned to VLAN 20 or 30.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW1# show mac address-table vlan 10
                  Mac Address Table
        -------------------------------------------
        Vlan    Mac Address       Type        Ports
        ----    -----------       --------    -----
          10    000a.f311.a102    DYNAMIC     Fa0/1
        ```
        </details>

---

### Part 6: Advanced Trunking, Native Overheads & Router-on-a-Stick (RoAS)

* **[Lab 21: Explicit Dot1q Trunking & VLAN Matrix Filters](./Part-06-Trunking-and-InterVLAN-Routing/lab-21-explicit-vlan-trunk-filtering.pkt)**
    * **What I did:** Built a link between two switches. Hardcoded the port into trunk mode and modified the allowed VLAN trunking matrix to filter out unneeded data.
    * **The Validation:** Manually dropped VLAN 20 traffic from entering the inter-switch link, proving you can secure paths by controlling which VLAN IDs can pass over a trunk.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW1# show interfaces trunk
        Port        Mode         Encapsulation  Status        Native vlan
        Gi0/1       on           802.1q         trunking      1
        
        Port        Vlans allowed on trunk
        Gi0/1       10,30
        ```
        </details>

* **[Lab 22: Native VLAN Manipulation & Mismatch Analysis](./Part-06-Trunking-and-InterVLAN-Routing/lab-22-native-vlan-mismatch-analysis.pkt)**
    * **What I did:** Moved the untagged traffic pathway away from the default VLAN 1 down to a custom native VLAN 1001 ID, then intentionally mismatched the configuration between neighbors.
    * **The Validation:** Analyzed CDP error logs to see how native mismatches misdirect untagged frames, accidentally leaking traffic across separate broadcast domains.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW1# show interfaces trunk | include Native
        Gi0/1       on           802.1q         trunking      1001
        
        -- CDP Console Log Event Generated --
        %CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/1 (1001), with SW2 GigabitEthernet0/1 (1).
        ```
        </details>

* **[Lab 23: Router-on-a-Stick (RoAS) Logical Gateway Architecture](./Part-06-Trunking-and-InterVLAN-Routing/lab-23-router-on-a-stick-gateways.pkt)**
    * **What I did:** Connected a single physical 2911 router port to a trunking switch interface to handle inter-VLAN routing without using up multiple hardware interfaces.
    * **The Validation:** Split a physical interface into subinterfaces, hardcoded dot1q encapsulation tags on each, and successfully routed packets across separate networks.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R1# show ip interface brief | include .
        GigabitEthernet0/0.10  192.168.1.62    YES manual up                    up
        GigabitEthernet0/0.20  192.168.1.126   YES manual up                    up
        GigabitEthernet0/0.30  192.168.1.190   YES manual up                    up
        ```
        </details>

* **[Lab 24: Advanced Native Gateways on Logical Subinterfaces](./Part-06-Trunking-and-InterVLAN-Routing/lab-24-advanced-subinterface-native.pkt)**
    * **What I did:** Configured a router to process untagged native frames coming from a switch trunk, exploring two different configuration methods.
    * **The Validation:** Validated Method A (using the `native` keyword on a subinterface) and Method B (binding the IP directly to the physical interface) to see how the router strips 802.1Q tags for native traffic.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        R1# show running-config interface g0/0.10
        interface GigabitEthernet0/0.10
         encapsulation dot1Q 10 native
         ip address 192.168.1.62 255.255.255.192
        ```
        </details>

---

### Part 7: Multilayer Switching Fabric & Switch Virtual Interfaces (SVIs)

* **[Lab 25: Switch Virtual Interface (SVI) Fabric Core Design](./Part-07-Multilayer-Switching-and-SVIs/lab-25-switch-virtual-interface-svi.pkt)**
    * **What I did:** Turned on a multilayer switch's internal routing table (`ip routing`) to handle inter-VLAN routing inside the switch at wire speed, bypassing the single-link router bottleneck.
    * **The Validation:** Created logical Switch Virtual Interfaces (SVIs) and tracked down the exact physical requirements (like an active access port or trunk) needed to keep an SVI "up/up".
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW_Core# show ip interface brief | include Vlan
        Vlan10                 192.168.1.62    YES manual up                    up
        Vlan20                 192.168.1.126   YES manual up                    up
        ```
        </details>

* **[Lab 26: Routed Interface Ports & Default Static Gateways](./Part-07-Multilayer-Switching-and-SVIs/lab-26-routed-ports-static-uplinks.pkt)**
    * **What I did:** Converted a standard Layer 2 switchport into a Layer 3 routed port using the `no switchport` command, establishing a point-to-point connection to an edge router.
    * **The Validation:** Verified that the port's role switched from switching to routing, and pointed a default static route to the edge router to reach external networks.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW_Core# show interfaces status | include Gi0/1
        Port      Name               Status       Vlan       Duplex  Speed Type
        Gi0/1     Uplink_To_R1       connected    routed     full    1000BaseTX
        ```
        </details>

---

### Part 8: Spanning Tree Protocol (STP) Calculations & Advanced Toolkit Optimization

* **[Lab 27: Spanning Tree Baseline Calculations & Root Election](./Part-08-Spanning-Tree-Protocol-and-Toolkit/lab-27-stp-root-bridge-elections.pkt)**
    * **What I did:** Wired three switches in a redundant triangle loop and analyzed how Spanning Tree calculates a loop-free path out of the box.
    * **The Validation:** Logged system parameters to analyze Root Bridge election variables (Priority + MAC address tie-breakers) and mapped out exactly which non-root port gets blocked.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW3# show spanning-tree brief
        VLAN0001
          Root ID      Priority    32769
                       Address     0001.c9a1.a105
                       Cost        4
                       Port        Gi0/1 (GigabitEthernet0/1)
        
        Interface        Role Stet Cost      Prio.Nbr Type
        ---------------- ---- ---- --------- -------- ------------------------
        Gi0/1            Root FWD  4         128.1    Shr
        Gi0/2            Altn BLK  4         128.2    Shr
        ```
        </details>

* **[Lab 28: Manual Topology Tuning & Per-VLAN Load Balancing](./Part-08-Spanning-Tree-Protocol-and-Toolkit/lab-28-manual-stp-load-balancing.pkt)**
    * **What I did:** Overrode the default Spanning Tree values using the mandatory `4096` priority increments to configure custom root choices per VLAN.
    * **The Validation:** Configured SW1 as primary root for VLAN 10 and SW2 as primary root for VLAN 20, keeping both links active by load balancing different VLANs across different paths.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW1# show spanning-tree vlan 10 | include root
        This bridge is the root
        
        SW1# show spanning-tree vlan 20 | include root
        Root ID      Priority    24596
                     Address     0002.b4a2.c202
        ```
        </details>

* **[Lab 29: PortFast Edge Transitions & BPDU Guard Protection](./Part-08-Spanning-Tree-Protocol-and-Toolkit/lab-29-portfast-edge-bpdu-guard.pkt)**
    * **What I did:** Configured PortFast on user access ports to bypass the 30-second listening/learning delay, and locked them down with BPDU Guard to protect against unauthorized switches.
    * **The Validation:** Connected a rogue switch to a port to trigger BPDU Guard, verifying that the port immediately shuts down and drops into an `err-disabled` state to protect the network.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW1# show interfaces fa0/1 status
        Port      Name               Status       Vlan       Duplex  Speed Type
        Fa0/1     User_Workstation   err-disabled 10         full    100   100BaseTX
        ```
        </details>

* **[Lab 30: Unidirectional Loop Defense via Loop Guard](./Part-08-Spanning-Tree-Protocol-and-Toolkit/lab-30-loop-guard-unidirectional.pkt)**
    * **What I did:** Configured Loop Guard on root and non-designated ports to defend the backbone against physical link failures (like a fiber rx drop) that cause silent loops.
    * **The Validation:** Monitored the control plane to ensure that if BPDUs unexpectedly stop arriving, the port safely locks up in a `loop-inconsistent` broken state instead of opening up and creating a loop.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>

        ```text
        SW3# show spanning-tree inconsistentports
        Name                 Interface            Inconsistency
        -------------------- -------------------- ------------------
        VLAN0001             GigabitEthernet0/2   Loop Inconsistent
        
        Number of inconsistent ports: 1
        ```
        </details>

---

### Part 9: Fast Convergence & Link Aggregation
 
* **[Lab 31: Rapid PVST+ Migration & Edge Optimization](./Part-09-Fast-Convergence-and-Link-Aggregation/lab-31-rapid-pvst-edge-tuning.pkt)**
    * **What I did:** Migrated a three-switch redundant triangle from legacy 802.1D to Rapid PVST+ (802.1w). Configured root primary/secondary roles across VLANs 10 and 20, forced user-facing interfaces to operate as PortFast edge links, and hardcoded switch-to-switch links to `point-to-point`.
    * **The Validation:** Simulated an active root link failure to prove sub-second convergence, verifying that Alternate ports immediately take over forwarding roles without undergoing classic 30–50 second listening/learning delays.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>
       
        ```text
        SW1# show spanning-tree vlan 10
        VLAN0010
          Spanning tree enabled protocol rstp
          Root ID      Priority    24586
                       Address     0001.C710.A101
                       This bridge is the root
                       Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec
 
        Interface        Role Sts Cost      Prio.Nbr Type
        ---------------- ---- ---- --------- -------- --------------------------------
        Gi0/1            Desg FWD  4         128.1    P2p
        Gi0/2            Desg FWD  4         128.2    P2p
        Fa0/1            Desg FWD  19        128.3    Edge P2p
        ```
        </details>
 
* **[Lab 32: Multi-Vendor LACP EtherChannel Aggregation](./Part-09-Fast-Convergence-and-Link-Aggregation/lab-32-lacp-etherchannel-aggregation.pkt)**
    * **What I did:** Resolved access-to-distribution bandwidth oversubscription by bundling 4 parallel physical FastEthernet links into a single logical IEEE 802.3ad Port-Channel. Configured `active` mode on the access side, `passive` mode on the distribution side, and modified the global load-balancing algorithm to evaluate `src-dst-mac` hashes.
    * **The Validation:** Verified that Spanning Tree treats the entire 4-link bundle as one single logical interface (`Po1`), preventing port blocking while aggregating throughput and ensuring sub-second hardware failover if an individual link drops.
    * <details>
        <summary> Click to view Cisco IOS Verification Proof</summary>  
       
        ```text
        SW_Access# show etherchannel summary
        Flags:  D - down        P - bundled in port-channel
                I - stand-alone s - suspended
                H - Hot-standby (LACP only)
                R - Layer3      S - Layer2
                U - in use      N - allocated to Port-channel
 
        Group Port-Channel Protocol    Ports
        ------+-------------+-----------+-----------------------------------------------
        1     Po1(SU)        LACP        Fa0/1(P) Fa0/2(P) Fa0/3(P) Fa0/4(P)
 
        SW_Access# show port-channel load-balance
        Source & Destination MAC Address
        ```
        </details>
 
---

### Part 10: Dynamic Routing Foundations & Distance Vector Protocols

* **[Lab 33: Floating Static Backup Routes & Path Selection](./Part-010-Dynamic-Routing-Foundations-and-Distance-Vector-Protocols/lab-33-floating-static-route-failover.pkt)**
  * **What I did:** Configured redundant dual-homed ISP connectivity on an enterprise edge router. Mapped a primary static default route to ISP1 with default trustworthiness (AD 1) and built a secondary floating static route to ISP2 with a manually inflated Administrative Distance of 120.
  * **The Validation:** Proved Administrative Distance hierarchy mechanics: verified that the inflated static route stays hidden from the active RIB until the primary physical uplink fails, at which point the backup path immediately "floats" into the routing table to maintain internet connectivity.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Branch# show ip route static
    Codes: L - local, C - connected, S - static
    Gateway of last resort is 10.0.12.2 to network 0.0.0.0

    S*   0.0.0.0/0 [1/0] via 10.0.12.2

    -- Simulating Primary Link Drop (GigabitEthernet0/1 shutdown) --
    %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down

    R_Branch# show ip route static
    Gateway of last resort is 10.0.13.2 to network 0.0.0.0

    S*   0.0.0.0/0 [120/0] via 10.0.13.2
    ```
    </details>

* **[Lab 34: RIPv2 Classless Migration & Passive Interfaces](./Part-010-Dynamic-Routing-Foundations-and-Distance-Vector-Protocols/lab-34-ripv2-classless-passive-lan.pkt)**
  * **What I did:** Upgraded a multi-branch network from classful routing behavior to RIPv2. Explicitly disabled automatic classful boundary summarization (`no auto-summary`) to preserve VLSM subnet allocations and enforced the `passive-interface` rule on all host-facing access segments.
  * **The Validation:** Audited the control plane using `show ip protocols` to confirm that periodic 30-second RIP update broadcasts are blocked from leaking into client subnets, while verifying across the core link that classless subnet masks are exchanged via multicast 224.0.0.9.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_HQ# show ip protocols
    Routing Protocol is "rip"
      Sending updates every 30 seconds, next due in 18 seconds
      Invalid after 180 seconds, hold down 180, flushed after 240
      Outgoing update filter list for all interfaces is not set
      Incoming update filter list for all interfaces is not set
      Default version control: send version 2, receive version 2
        Interface             Send  Recv  Triggered RIP  Key-chain
        GigabitEthernet0/0    2     2     
      Passive Interface(s):
        GigabitEthernet0/1
      Routing for Networks:
        10.0.0.0
        172.16.0.0
      Automatic network number summarization is not in effect

    R_HQ# show ip route rip
    R    10.2.2.0/24 [120/1] via 172.16.0.2, 00:00:12, GigabitEthernet0/0
    ```
    </details>

* **[Lab 35: EIGRP Autonomous Systems & Wildcard Engineering](./Part-010-Dynamic-Routing-Foundations-and-Distance-Vector-Protocols/lab-35-eigrp-as-wildcard-engineering.pkt)**
  * **What I did:** Deployed EIGRP across a three-router enterprise mesh using Autonomous System 100. Bound interfaces dynamically using bitwise inverted Wildcard Masks (such as 0.0.0.3 for /30 point-to-point transit circuits), hardcoded manual 32-bit Router IDs, and muted local LAN segments with passive interface declarations.
  * **The Validation:** Validated instantaneous neighbor discovery over multicast 224.0.0.10 and confirmed that routes are inserted into the RIB with identifier `D`, reflecting the DUAL composite metric (bandwidth and delay) rather than simple hop counts.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Core# show ip eigrp neighbors
    IP-EIGRP neighbors for process 100
    H   Address                 Interface       Hold Uptime   SRTT   RTO  Q   Seq
                                                (sec)         (ms)       Cnt  Num
    0   10.1.12.1               Gi0/0             14 00:04:18   40   240  0    5
    1   10.1.23.2               Gi0/1             11 00:03:52   35   210  0    8

    R_Core# show ip route eigrp
    D    172.16.10.0/24 [90/30720] via 10.1.12.1, 00:04:18, GigabitEthernet0/0
    D    172.16.20.0/24 [90/30720] via 10.1.23.2, 00:03:52, GigabitEthernet0/1
    ```
    </details>

---

### Part 11: OSPFv2 Architecture & Adjacency Optimization

* **[Lab 36: Single-Area OSPFv2 & Cost Path Adjustments](./Part-11-OSPFv2-Architecture-and-Adjacency-Optimization/lab-36-ospfv2-reference-bandwidth-cost.pkt)**
  * **What I did:** Deployed single-area OSPFv2 across a three-router ring topology in Area 0. Adjusted the global auto-cost reference-bandwidth from the legacy default of 100 Mbps to 1000 Mbps across all nodes to differentiate GigabitEthernet links from FastEthernet, and manually overrode cost metrics on specific transit interfaces to engineer asymmetric traffic paths.
  * **The Validation:** Verified that changing the reference bandwidth recalculated link metrics across the Link State Database (LSDB) and confirmed via the routing table that OSPF selects end-to-end paths based strictly on accumulated interface costs.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R1# show ip ospf interface gigabitEthernet 0/0
    GigabitEthernet0/0 is up, line protocol is up
      Header bytes 0, flag type 0
      Process ID 1, Router ID 1.1.1.1, Network Type BROADCAST, Cost: 1
      Enabled by interface config (or matching area)
      Transmit Delay is 1 sec, State DR, Priority 1

    R1# show ip ospf interface gigabitEthernet 0/1
    GigabitEthernet0/1 is up, line protocol is up
      Process ID 1, Router ID 1.1.1.1, Network Type BROADCAST, Cost: 50
      Enabled by interface config (or matching area)

    R1# show ip route ospf
    O    172.16.20.0/24 [110/51] via 10.1.12.2, 00:08:14, GigabitEthernet0/0
    ```
    </details>

* **[Lab 37: OSPF DR/BDR Non-Preemptive Elections on Multi-Access LANs](./Part-11-OSPFv2-Architecture-and-Adjacency-Optimization/lab-37-ospf-dr-bdr-multiaccess-elections.pkt)**
  * **What I did:** Engineered OSPF Designated Router (DR) and Backup Designated Router (BDR) roles across a multi-access broadcast Ethernet segment shared by three routers. Set interface priorities (255 on R_Master, 100 on R_Backup, and 0 on R_Member) and evaluated the non-preemptive election behavior during process resets.
  * **The Validation:** Verified that setting an interface priority to 0 permanently isolates a node from participating in elections, locking R_Member into a stable 2-Way/DROther state while validating that FULL adjacencies are formed exclusively with the elected DR and BDR.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Member# show ip ospf neighbor
    Neighbor ID     Pri   State           Dead Time   Address         Interface
    1.1.1.1         255   FULL/DR         00:00:36    192.168.100.1   GigabitEthernet0/0
    2.2.2.2         100   FULL/BDR        00:00:32    192.168.100.2   GigabitEthernet0/0

    R_Master# show ip ospf interface gigabitEthernet 0/0
    GigabitEthernet0/0 is up, line protocol is up
      Process ID 1, Router ID 1.1.1.1, Network Type BROADCAST, Cost: 1
      State DR, Priority 255
      Designated Router (ID) 1.1.1.1, Interface address 192.168.100.1
      Backup Dedicated Router (ID) 2.2.2.2, Interface address 192.168.100.2
    ```
    </details>

* **[Lab 38: Point-to-Point OSPF Optimization & Edge Default Propagation](./Part-11-OSPFv2-Architecture-and-Adjacency-Optimization/lab-38-ospf-p2p-default-route-propagation.pkt)**
  * **What I did:** Optimized OSPF performance by forcing point-to-point network types (`ip ospf network point-to-point`) on direct inter-router serial/Ethernet links to bypass unnecessary DR/BDR elections. Applied bulk passive interface enforcement (`passive-interface default`) with selective un-passivation, and injected an edge static route down to the internal campus using `default-information originate`.
  * **The Validation:** Confirmed that point-to-point links form instant FULL adjacencies without DR/BDR election overhead and verified that internal routers populate their routing tables with OSPF External Type 2 (`O*E2`) candidate default routes.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Branch# show ip ospf interface gigabitEthernet 0/0
    GigabitEthernet0/0 is up, line protocol is up
      Process ID 1, Router ID 3.3.3.3, Network Type POINT_TO_POINT, Cost: 1
      Enabled by interface config (or matching area)
      State POINT_TO_POINT, Priority 0
      No designated router on this network

    R_Branch# show ip route ospf
    O*E2 0.0.0.0/0 [110/1] via 10.1.13.1, 00:04:22, GigabitEthernet0/0
    ```
    </details>

---

### Part 12: Gateway Redundancy & Core Transport Mechanics

* **[Lab 39: HSRPv2 Multi-Group Active/Standby Load Balancing](./Part-12-Gateway-Redundancy-and-Core-Transport-Mechanics/lab-39-hsrpv2-multi-group-redundancy.pkt)**
  * **What I did:** Implemented dual-router first-hop gateway redundancy using HSRPv2 across two VLANs. Configured R_GW1 as Active for VLAN 10 (Sales) and Standby for VLAN 20 (Engineering), while setting R_GW2 as Active for VLAN 20 and Standby for VLAN 10 to achieve active/active multi-group load sharing across core uplinks.
  * **The Validation:** Simulated a primary gateway outage by shutting down an active interface to verify transparent failover. Confirmed that preemption restored the primary router to active status upon recovery, and audited the Virtual MAC format (`0000.0C9F.Fxxx`) to verify HSRPv2 operation.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_GW1# show standby brief
                 P indicates configured preempt.
                 |
    Interface   Grp  Pri P State   Active          Standby         Virtual IP
    Gi0/0.10    10   120 P Active  local           172.16.10.252   172.16.10.254
    Gi0/0.20    20   100 P Standby 172.16.20.252   local           172.16.20.254

    R_GW1# show standby gigabitEthernet 0/0.10
    GigabitEthernet0/0.10 - Group 10 (HSRP v2)
      State is Active
      Virtual IP address is 172.16.10.254
      Active virtual MAC address is 0000.0c9f.f00a (local)
      Local virtual MAC address is 0000.0c9f.f00a (v2 default)
      Preemption enabled
      Priority 120 (configured 120)
    ```
    </details>

* **[Lab 40: Transport Layer Mechanics & Application Port Filtering](./Part-12-Gateway-Redundancy-and-Core-Transport-Mechanics/lab-40-tcp-udp-transport-flow-analysis.pkt)**
  * **What I did:** Analyzed and documented Layer 4 end-to-end transport behavior across a dual-homed server farm. Captured connection-oriented TCP flows (HTTP/SSH) alongside connectionless UDP streams (DNS/TFTP) using Packet Tracer Simulation Mode to evaluate header overhead and session multiplexing.
  * **The Validation:** Examined PDU header details to contrast TCP’s 20-byte base header and 3-Way Handshake (SYN, SYN-ACK, ACK) sequence tracking against UDP’s lightweight 8-byte header and best-effort delivery mechanism.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_ServerFarm# show ip sockets
    Proto    Remote Address         Port  Local Address          Port  In Out Conn-ID
     17      -- free --             0     10.0.0.20              53    0   0  0     (UDP/DNS)
     6       192.168.1.50           49152 10.0.0.10              80    0   0  1     (TCP/HTTP ESTAB)

    -- TCP Session Handshake Capture --
    [TCP Header] Source Port: 49152, Destination Port: 80, Seq: 0, Ack: 0, Flags: [SYN]
    [TCP Header] Source Port: 80, Destination Port: 49152, Seq: 0, Ack: 1, Flags: [SYN, ACK]
    [TCP Header] Source Port: 49152, Destination Port: 80, Seq: 1, Ack: 1, Flags: [ACK]
    ```
    </details>

---

### Part 13: IPv6 Addressing, Auto-Configuration, & Static Routing

* **[Lab 41: Dual-Stack IPv6 Global Unicast & Modified EUI-64 Deployment](./Part-13-IPv6-Addressing-Auto-Configuration-and-Static-Routing/lab-41-ipv6-gua-eui64-dual-stack.pkt)**
  * **What I did:** Activated global IPv6 routing (`ipv6 unicast-routing`) across a dual-stack enterprise edge topology. Configured static Global Unicast Addresses (GUA) alongside dynamic Modified EUI-64 interface generation, mathematically splitting the 48-bit physical MAC address, inserting the `FFFE` delimiter, and inverting the 7th universal/local bit to form a compliant 64-bit Interface ID.
  * **The Validation:** Verified that the derived EUI-64 Interface ID matches manual calculations against the physical MAC address, and confirmed that automatic Link-Local addresses (`FE80::/10`) initialize alongside configured GUAs across all dual-stack interfaces.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Branch# show interfaces gigabitEthernet 0/0 | include Hardware
      Hardware is CN Gigabit Ethernet, address is 0001.c7a2.b101 (bia 0001.c7a2.b101)

    R_Branch# show ipv6 interface gigabitEthernet 0/0
    GigabitEthernet0/0 is up, line protocol is up
      IPv6 is enabled, link-local address is FE80::201:C7FF:FEA2:B101
      No Virtual link-local address(es):
      Global unicast address(es):
        2001:DB8:1:20:201:C7FF:FEA2:B101, subnet is 2001:DB8:1:20::/64 [EUI]
      Joined group address(es):
        FF02::1
        FF02::2
        FF02::1:FFA2:B101
    ```
    </details>

* **[Lab 42: Stateless Address Auto-Configuration (SLAAC) & NDP Operations](./Part-13-IPv6-Addressing-Auto-Configuration-and-Static-Routing/lab-42-ipv6-slaac-ndp-neighbor-discovery.pkt)**
  * **What I did:** Configured routers to act as default IPv6 gateway beacons, dispatching periodic ICMPv6 Router Advertisements (RA, Type 134) to allow end hosts to dynamically assemble their own /64 Global Unicast Addresses via SLAAC without a stateful DHCPv6 server.
  * **The Validation:** Monitored Neighbor Discovery Protocol (NDP) packet flows in Simulation Mode to observe Router Solicitations (RS, Type 133), Neighbor Solicitations (NS, Type 135) for Duplicate Address Detection (DAD), and inspected the IPv6 neighbor cache (`show ipv6 neighbor`) to verify Layer 2 MAC resolution using Solicited-Node multicast targets.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Core# show ipv6 neighbor
    IPv6 Address                              Age Link-layer Addr State Interface
    2001:DB8:ACAD:1:250:56FF:FE85:8501          2 0050.5685.8501  REACH Gi0/0
    FE80::250:56FF:FE85:8501                    2 0050.5685.8501  REACH Gi0/0

    PC-1> ipconfig
    IP Address......................: 0.0.0.0
    IPv6 Address....................: 2001:DB8:ACAD:1:260:3EFF:FE11:A2B1/64
    Default Gateway.................: FE80::201:C7FF:FE11:2233
    ```
    </details>

* **[Lab 43: IPv6 Static Routing Taxonomy & Floating Backup Routes](./Part-13-IPv6-Addressing-Auto-Configuration-and-Static-Routing/lab-43-ipv6-static-routing-floating-backup.pkt)**
  * **What I did:** Built multi-hop static IPv6 forwarding paths across a three-router mesh, implementing Fully Specified Static Routes (pairing outbound local exit interface with the next-hop IPv6 address) alongside a Floating Static Route configured with an Administrative Distance of 130 over a secondary circuit.
  * **The Validation:** Audited the IPv6 Routing Information Base (`show ipv6 route static`) to verify the priority hierarchy, then simulated a primary transit link failure to confirm the backup path floats into the active table to preserve cross-site reachability.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_SiteA# show ipv6 route static
    IPv6 Routing Table - 7 entries
    Codes: C - Connected, L - Local, S - Static, U - Per-user Static route
    S   2001:DB8:B::/64 [1/0]
         via 2001:DB8:12::2, GigabitEthernet0/1

    -- Simulating Primary Uplink Drop (GigabitEthernet0/1 shutdown) --
    %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down

    R_SiteA# show ipv6 route static
    S   2001:DB8:B::/64 [130/0]
         via 2001:DB8:13::2
    ```
    </details>

---

### Part 14: IPv4 Security & Traffic Filtering with ACLs

* **[Lab 44: Standard Numbered & Named ACL Deployment](./Part-14-IPv4-Security-and-Traffic-Filtering-with-ACLs/lab-44-ipv4-standard-acl-placement-filtering.pkt)**
  * **What I did:** Designed and implemented Standard IPv4 Access Control Lists to restrict access to a sensitive Finance Server segment. Applied the golden rule of standard ACL placement by filtering outbound on the router interface closest to the destination, explicitly permitted a single administrative workstation (`/32`), blocked the remaining Sales and Engineering subnets using inverse wildcard masks, and overrode the implicit deny with an explicit permit rule.
  * **The Validation:** Verified sequential top-to-bottom rule execution and first-match behavior via `show ip access-lists`. Confirmed that packets from the permitted admin workstation increment the permit match counter, while traffic from unauthorized subnets is dropped immediately at the destination perimeter interface.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Finance# show ip access-lists BLOCK_FINANCE
    Standard IP access list BLOCK_FINANCE
        10 permit 192.168.20.50 (18 matches)
        20 deny   192.168.10.0, wildcard bits 0.0.0.255 (42 matches)
        30 deny   192.168.20.0, wildcard bits 0.0.0.255 (36 matches)
        40 permit any (114 matches)

    R_Finance# show ip interface gigabitEthernet 0/0 | include access list
      Inbound  access list is not set
      Outbound access list is BLOCK_FINANCE
    ```
    </details>

* **[Lab 45: Extended Named ACLs & Application Port Suppression](./Part-14-IPv4-Security-and-Traffic-Filtering-with-ACLs/lab-45-ipv4-extended-acl-port-security.pkt)**
  * **What I did:** Built an Extended Named ACL (`PERIMETER_FILTER`) to enforce granular Layer 3 and Layer 4 security boundaries. Followed best practice by binding the list inbound at the ingress interface closest to the traffic source to discard unauthorized packets early and conserve bandwidth across WAN circuits.
  * **The Validation:** Filtered bidirectional flows based on protocol types (TCP, UDP, ICMP) and specific Layer 4 destination port operators (`eq 80`, `eq 443`, `eq 20-21`, `eq 22`). Tested web browsing, secure management sessions, and file transfers to prove that HTTP/HTTPS traffic to the web server and dedicated SSH to the management host succeed, while FTP transfers and ICMP diagnostic pings are actively suppressed.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Branch# show ip access-lists PERIMETER_FILTER
    Extended IP access list PERIMETER_FILTER
        10 permit tcp 172.16.1.0 0.0.0.255 host 10.0.0.10 eq www (84 matches)
        20 permit tcp 172.16.1.0 0.0.0.255 host 10.0.0.10 eq 443 (52 matches)
        30 deny tcp 172.16.1.0 0.0.0.255 host 10.0.0.20 eq ftp (24 matches)
        40 deny tcp 172.16.1.0 0.0.0.255 host 10.0.0.20 eq ftp-data (0 matches)
        50 permit tcp host 172.16.1.10 host 10.0.0.30 eq 22 (16 matches)
        60 deny tcp 172.16.1.0 0.0.0.255 host 10.0.0.30 eq 22 (9 matches)
        70 deny icmp 172.16.1.0 0.0.0.255 10.0.0.0 0.0.0.255 (32 matches)
        80 permit ip any any (340 matches)

    R_Branch# show ip interface gigabitEthernet 0/1 | include access list
      Inbound  access list is PERIMETER_FILTER
      Outbound access list is not set
    ```
    </details>

---

### Part 15: Secure Infrastructure Management & Discovery

* **[Lab 46: Layer 2 Discovery, SVI Management, & SSHv2 Security](./Part-15-Secure-Infrastructure-Management-and-Discovery/lab-46-layer2-discovery-ssh-svi.pkt)**
  * **What I did:** Hardened device management access by replacing plain-text VTY access with encrypted SSHv2 using 2048-bit RSA keys, local user credentials (`login local`), and 5-minute console timeouts. Configured Layer 2 switch management via VLAN 1 SVIs and default gateways, and balanced Layer 2 visibility by enabling LLDP globally between routers while suppressing CDP advertisements on user-facing switch access ports.
  * **The Validation:** Verified encrypted remote CLI access from an end-host workstation and audited `show cdp neighbors` and `show lldp neighbors` to confirm accurate neighbor discovery across infrastructure trunks without leaking topology metadata to edge hosts.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Branch# show ip ssh
    SSH Enabled - version 2.0
    Authentication methods:publickey,keyboard-interactive,password
    Authentication timeout: 120 secs; Authentication retries: 3

    R_Branch# show cdp neighbors
    Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                      S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone

    Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
    R_Core           Gi0/0             162        R B         2911      Gi0/0
    SW_Access1       Gi0/1             158        S I         2960      Gi0/1

    R_Branch# show lldp neighbors
    Capability codes:
        (R) Router, (B) Bridge, (T) Telephone, (C) DOCSIS Cable Device
        (W) WLAN Access Point, (P) Repeater, (S) Station, (O) Other

    Device ID           Local Intf     Hold-time  Capability      Port ID
    R_Core              Gi0/0          105        R               Gi0/0
    ```
    </details>

* **[Lab 47: NTP Synchronization & Authentication](./Part-15-Secure-Infrastructure-Management-and-Discovery/lab-47-ntp-auth-calendar-sync.pkt)**
  * **What I did:** Configured R_Core as an authoritative Stratum 5 NTP Master clock and pointed R_Branch and the access switches to synchronize against it over UDP Port 123. Enforced cryptographic MD5 NTP authentication (`ntp authenticate` and `ntp trusted-key`) across all nodes and enabled `ntp update-calendar` to keep the physical hardware real-time clock (RTC) aligned with the software clock.
  * **The Validation:** Deliberately offset the software clock to a past date prior to enabling NTP, then verified via `show ntp associations` and `show clock` that clients lock onto the authenticated master (`* sys.peer`) and automatically correct their system timestamps.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Branch# show ntp associations

      address         ref clock       st   when   poll reach  delay  offset   disp
    *~10.0.12.1       127.127.1.1      5     14     64   377  1.024   0.142  0.215
    sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured

    R_Branch# show ntp status
    Clock is synchronized, stratum 6, reference is 10.0.12.1
    nominal freq is 250.0000 Hz, actual freq is 250.0000 Hz, precision is 2**18
    reference time is E648A210.4B218000 (01:15:28.293 UTC Wed Dec 2 2026)
    ```
    </details>

---

### Part 16: Core Network Services & Event Monitoring

* **[Lab 48: DHCP Relays & Local DNS Resolution](./Part-16-Core-Network-Services-and-Event-Monitoring/lab-48-dhcp-relay-dns-server.pkt)**
  * **What I did:** Centralized IP address assignment on R_HQ with excluded static ranges, DHCP pools, default gateways, and DNS server options, then configured `ip helper-address` on remote branch interfaces so broadcast DHCPDISCOVER frames forward as unicasts across subnets. Enabled the local DNS server on R_HQ with static `ip host` entries for branch workstations.
  * **The Validation:** Ran `ipconfig /renew` on client hosts to verify the full DORA exchange across routed hops and checked `show ip dhcp binding` along with router hostname pings to confirm DHCP leases and local name resolution.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_HQ# show ip dhcp binding
    Bindings from all pools not associated with VRF:
    IP address       Client-ID/              Lease expiration        Type
                     Hardware address/
                     User name
    10.1.1.11        0100.01c7.a2b1.01       Dec 03 2026 02:35 AM    Automatic
    10.2.2.11        0100.0d31.33a2.01       Dec 03 2026 02:38 AM    Automatic

    R_HQ# show hosts | include perm
    BranchA-PC1         None        (perm, OK)   IP    10.1.1.11
    BranchB-PC1         None        (perm, OK)   IP    10.2.2.11
    ```
    </details>

* **[Lab 49: SNMPv2c Polling & Syslog Event Tracking](./Part-16-Core-Network-Services-and-Event-Monitoring/lab-49-snmp-syslog-event-tracking.pkt)**
  * **What I did:** Enabled log sequence numbers and datetime timestamps across infrastructure devices, exported Syslog messages to the NMS server at severity level 4 (`logging trap 4`), and configured SNMPv2c read-only (`MonitorNOC`) and read-write (`AdminNOC`) community strings along with linkup/linkdown traps.
  * **The Validation:** Flapped a transit link between routers and checked the NMS server's Syslog and SNMP panels plus `show logging` to verify timestamped trap and log delivery.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Gateway# show logging | include %LINK-
    000018: Dec  2 02:14:11.842: %LINK-3-UPDOWN: Interface GigabitEthernet0/0, changed state to administratively down
    000019: Dec  2 02:14:16.210: %LINK-3-UPDOWN: Interface GigabitEthernet0/0, changed state to up

    R_Gateway# show snmp | include community
    Community string: MonitorNOC (RO)
    Community string: AdminNOC (RW)
    ```
    </details>

---

### Part 17: File Management & Network Address Translation

* **[Lab 50: TFTP Operations & Configuration Backups](./Part-17-File-Management-and-Network-Address-Translation/lab-50-tftp-flash-file-operations.pkt)**
  * **What I did:** Backed up the active router configuration to a TFTP server (`copy running-config tftp:`), inspected non-volatile flash contents (`show flash:`), and pulled a file from TFTP into flash memory (`copy tftp: flash:`) to simulate IOS image staging.
  * **The Validation:** Confirmed the configuration file appeared on the TFTP server and verified the staged file in flash memory alongside the existing IOS image.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Edge# show flash:

    System flash directory:
    File  Length   Name/status
      1   155792128 c2911-universalk9-mz.SPA.155-3.M4a.bin
      2   1024     staged-test-file.bin

    [155793152 bytes used, 98959872 available, 254753024 total]
    ```
    </details>

* **[Lab 51: Static NAT & Dynamic NAT Pools](./Part-17-File-Management-and-Network-Address-Translation/lab-51-static-and-dynamic-nat.pkt)**
  * **What I did:** Labeled internal (`ip nat inside`) and external (`ip nat outside`) interfaces on R_EnterpriseEdge, created a permanent 1:1 Static NAT mapping for the internal Web Server, and configured a Dynamic NAT pool tied via an ACL to the Admin PCs subnet.
  * **The Validation:** Tested reachability to the ISP router from the Web Server and Admin PCs, then audited `show ip nat translations` to confirm permanent static mappings alongside dynamic pool translations.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_EnterpriseEdge# show ip nat translations
    Pro Inside global      Inside local       Outside local      Outside global
    --- 203.0.113.10       192.168.10.10      ---                ---
    --- 203.0.113.11       192.168.20.11      203.0.113.2        203.0.113.2
    --- 203.0.113.12       192.168.20.12      203.0.113.2        203.0.113.2
    ```
    </details>

* **[Lab 52: Port Address Translation (PAT / NAT Overload)](./Part-17-File-Management-and-Network-Address-Translation/lab-52-pat-nat-overload-interface.pkt)**
  * **What I did:** Configured PAT (`overload`) using an ACL for the Standard PCs subnet bound directly to the external GigabitEthernet interface IP facing the ISP so multiple internal hosts share one public IPv4 address.
  * **The Validation:** Sent concurrent traffic from multiple Standard PCs to the ISP router and checked `show ip nat translations` to verify shared Inside Global IP mapping with unique translated Layer 4 port numbers.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_EnterpriseEdge# show ip nat translations
    Pro Inside global      Inside local       Outside local      Outside global
    icmp 203.0.113.1:1     192.168.30.11:1    203.0.113.2:1      203.0.113.2:1
    icmp 203.0.113.1:2     192.168.30.12:1    203.0.113.2:2      203.0.113.2:2
    ```
    </details>

---

### Part 18: Campus LAN Architectures & Wireless-Ready Switching

* **[Lab 53: Collapsed-Core (Two-Tier) Office & WLC Wired Staging](./Part-18-Campus-LAN-Architectures-and-Wireless-Ready-Switching/lab-53-two-tier-collapsed-core-lag-dhcp43.pkt)**
  * **What I did:** Built a Two-Tier (collapsed-core) LAN using 2911 routers and 2960-24TT switches with VLANs 10 (Management), 100 (Internal), and 200 (Guest), a static LAG (`mode on`) between switches, DHCP pools including Option 43 on the management scope, and `ntp master` for time alignment.
  * **The Validation:** Confirmed the static Port-Channel came up without negotiation mismatches, trunks carried the target VLANs, and client leases populated cleanly; noted why a single SOHO router cannot handle multi-VLAN LAG segmentation or controller discovery at scale.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    SW_Dist# show etherchannel summary
    Group  Port-channel  Protocol    Ports
    ------+-------------+-----------+-----------------------------------------------
    1      Po1(SU)       -           Gi0/1(P)   Gi0/2(P)

    R_Core_GW# show ip dhcp binding
    IP address       Client-ID/              Lease expiration        Type
    192.168.10.11    0100.01c7.a2b1.01       Infinite                Automatic
    ```
    </details>

* **[Lab 54: Three-Tier Enterprise Campus & Redundant Distribution](./Part-18-Campus-LAN-Architectures-and-Wireless-Ready-Switching/lab-54-three-tier-campus-redundant-core.pkt)**
  * **What I did:** Expanded the campus into Access, Distribution, and Core layers with redundant black-copper links and dynamic/backup routing across the Layer 3 core so traffic stays off heavy edge filtering paths.
  * **The Validation:** Shut down one core transit link and confirmed via `show ip route` that traffic reconverged across the remaining path without dropping server-to-client reachability.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Core1# show ip route ospf
    O        10.20.1.0/24 [110/2] via 10.0.12.2, 00:05:11, GigabitEthernet0/1
    O        10.20.2.0/24 [110/2] via 10.0.13.2, 00:05:11, GigabitEthernet0/2
    ```
    </details>

### Part 19: Data Center Fabrics, WAN Topologies & VPN Readiness

* **[Lab 55: Spine-Leaf East-West Fabric & Hub-and-Spoke WAN](./Part-19-Data-Center-Fabrics-WAN-Topologies-and-VPN-Readiness/lab-55-spine-leaf-fabric-hub-spoke-wan.pkt)**
  * **What I did:** Wired a Spine-Leaf server block (every leaf to every spine, zero leaf-to-leaf or spine-to-spine links) paired with a Hub-and-Spoke WAN and dual-homed HQ edge attachment.
  * **The Validation:** Verified equal-cost forwarding across spines, cross-leaf server reachability, and spoke-to-server pathing through the hub via `traceroute`.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Spine1# show ip route | include 172.16.
    O        172.16.2.0/24 [110/2] via 10.1.2.2, 00:03:40, GigabitEthernet0/1
    ```
    </details>

* **[Lab 56: Multi-Site WAN Edge, MPLS/VPN Design & Wireless VLAN Isolation](./Part-19-Data-Center-Fabrics-WAN-Topologies-and-VPN-Readiness/lab-56-wan-edge-vpn-design-guest-isolation.pkt)**
  * **What I did:** Modeled CE/PE boundary separation across HQ, provider handoff, and branch sites with Guest VLAN/subnet isolation, and documented why GRE over IPsec or DMVPN fits multicast routing (like OSPF) while TLS remote-access VPN fits on-demand endpoints.
  * **The Validation:** Confirmed guest-to-internal server traffic is blocked while gateway and branch reachability remain intact, and verified consistent NTP/DHCP staging.
  * <details>
    <summary>Click to view Cisco IOS Verification Proof</summary>

    ```text
    R_Campus_GW# show ip interface brief | include GigabitEthernet0/0
    GigabitEthernet0/0.10  192.168.10.1    YES manual up                    up
    GigabitEthernet0/0.200 10.200.0.1      YES manual up                    up
    ```
    </details>
