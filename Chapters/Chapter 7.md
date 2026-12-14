---
tags: [huawei, cloud, dr, backup, chapter-7, reference-architecture, geo-redundant, management-plane, hcs]
source: "DR and Backup Reference Architecture"
---

# Chapter 7 — DR and Backup Reference Architecture

> [!NOTE]
> **Source**
>
> [07 DR and Backup Reference Architecture](../Presentations/07%20DR%20and%20Backup%20Reference%20Architecture.md) (28 slides + cover)
> Numbers below are slide numbers. Each section has a collapsed block with the original slides.

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Name the HCS DR tiers (**local HA, intra-city, remote, multi-DC, geo-redundant**) and **choose a reference architecture** by scenario, metric and service model
> 2. Describe each solution: **local HA, intra-city cloud host DR, intra-city cloud-native active-active, remote cloud host DR, remote application DR, cloud host DR + remote backup, N:1 DR, geo-redundant** (cloud host and application)
> 3. Explain **who fails over what** (automatic vs manual) in each solution
> 4. Describe the **management plane DR**: **cross-AZ HA**, **cross-region DR**, **geo-redundant DR**, and the single-AZ → dual-AZ evolution
>
> This chapter puts together the services of Chapters 2–6 (see the comparison in [Chapter 1](<Chapter 1.md#51-service-comparison>)).

## Contents
1. [1. Reference Architecture](#1-reference-architecture) — slides 2–8
   - [1.1 Solution overview](#11-solution-overview)
   - [1.2 Choosing an architecture](#12-choosing-an-architecture)
2. [2. DR and Backup Solutions](#2-dr-and-backup-solutions) — slides 9–20
   - [2.1 Local HA](#21-local-ha)
   - [2.2 Intra-city cloud host DR](#22-intra-city-cloud-host-dr)
   - [2.3 Intra-city cloud-native application active-active](#23-intra-city-cloud-native-application-active-active)
   - [2.4 Remote cloud host DR](#24-remote-cloud-host-dr)
   - [2.5 Remote application DR](#25-remote-application-dr)
   - [2.6 Cloud host DR + remote backup](#26-cloud-host-dr--remote-backup)
   - [2.7 Cloud host N:1 DR](#27-cloud-host-n1-dr)
   - [2.8 Geo-redundant DR: cloud hosts and applications](#28-geo-redundant-dr-cloud-hosts-and-applications)
3. [3. Management Plane DR](#3-management-plane-dr) — slides 21–27
   - [3.1 Cross-AZ HA of management components](#31-cross-az-ha-of-management-components)
   - [3.2 Evolution from single-AZ to dual-AZ](#32-evolution-from-single-az-to-dual-az)
   - [3.3 Cross-region DR of management components](#33-cross-region-dr-of-management-components)
   - [3.4 Geo-redundant DR of management components](#34-geo-redundant-dr-of-management-components)
4. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet) · [Acronyms](#acronyms)

---

## 1. Reference Architecture

### 1.1 Solution overview
###### Slides 2–5

The course covers four DR scenarios (**local HA, intra-city DR, remote DR, multi-center DR**), each described by **highlights, architecture and restrictions**, plus the **management plane DR**.

| Tier | Distance | Solutions |
|---|---|---|
| **Local HA** | one DC | **VM/container HA**, **storage HA (VHA)**, **data backup** |
| **Intra-city HA** | **≤ 100 km** | Intra-city **application active-active/DR**, intra-city **cloud host DR**, intra-city **big data DR** |
| **Remote DR and backup** | **> 100 km** | Remote **application DR**, remote **cloud host DR**, remote **data backup** |
| **Multi-DC DR and backup** | + public cloud | **Hybrid cloud DR**, **cross-cloud DR and backup**, joint solutions with partners |
| **Geo-redundant DR** | city + remote | **Intra-city application active-active + remote DR** |

> [!example]- Slides 2–5
> ![DR and Backup Reference Architecture-1797224936324.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224936324.webp)
> ![DR and Backup Reference Architecture-1797224943886.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224943886.webp)
> ![DR and Backup Reference Architecture-1797224952837.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224952837.webp)
> ![DR and Backup Reference Architecture-1797224959640.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224959640.webp)

---

### 1.2 Choosing an architecture
###### Slides 6–8

| Reference architecture | DR scenario | Metric | Service model | Scope | Main HCS components | Third party |
|---|---|---|---|---|---|---|
| **Active-active for stateless apps (intra-city)** | 2 intra-city DCs (**< 100 km, RTT < 2 ms**) + **quorum site** (RTT for external access **< 50 ms**, arbitration of the management plane) | Device and DC faults; RTO/RPO **depend on the application** | **Frontend stateless app + backend DB**, needs load balancing | **Cross-AZ** | EIP, ELB, ECS, CCE, APIC/MQ, ServiceStage, DCS, DDM/RDS/GaussDB, MRS, DWS, OBS, SFS, CSBS/VBS | DNS, GSLB |
| **DR for stateless apps (inter-city)** | 2 DCs within **3,000 km**, RTT **< 100 ms** | Device, DC faults, **regional disasters**; depends on the app | Stateless app + DB | **Cross-region** | EIP, ELB, ECS, CCE, RDS/GaussDB, DCS, MRS, DWS, OBS, CSBS/VBS | DNS |
| **Application geo-redundant DR** | 2 intra-city DCs + quorum + **1 remote DC** | Device, DC, regional; depends on the app | Stateless app + DB | Intra-city cross-AZ + remote cross-region | EIP, ELB, ECS, CCE, RDS/GaussDB, CSBS/VBS | DNS, GSLB |
| **CSHA** | **3 DCs** in one city: 2 DCs **< 100 km, RTT < 2 ms** (**< 1 ms** if a DB is protected), the **3rd DC = quorum** for automatic failover of the management plane. Whole-site fault → ECS failover | Device, DC faults, planned downtime. **RPO ≈ 0, RTO: dozens of minutes** | Web + app + DB **all on ECSs**, app has no DR of its own | **Cross-AZ** | EIP, ECS, **CSHA**, ELB, CSBS/VBS | DNS |
| **CSDR** | Active/standby between 2 DCs. Sync: **< 100 km, < 2 ms** (< 1 ms for DB). Async (min interval **5 min**): **< 3,000 km, < 100 ms** | Device, DC, regional, planned downtime. **RPO: minutes** (enterprise storage), **RTO: hours** | All on ECSs | **Cross-region** | EIP, ECS, **CSDR**, ELB, CSDR/VHA+CSDR, CSBS/VBS | DNS |
| **Geo-redundant DR for cloud hosts (CSHA+CSDR)** | 2 intra-city DCs + quorum + 1 remote DC; < 3,000 km, < 100 ms | Intra-city: **RPO ≈ 0, RTO dozens of min**; remote: **RPO ≥ 10 min, RTO hours** | All on ECSs | Intra-city cross-AZ + inter-city cross-region | EIP, ECS, **CSHA+CSDR**, ELB, CSBS/VBS (optional) | DNS |

> [!TIP]
> **How to remember**
>
> **Application-level** DR (stateless app + DB): RTO/RPO depend on the **app**, needs **GSLB**. **Cloud-host-level** DR (CSHA/CSDR): for apps **without their own DR**, metrics come from the **platform**. Third party is always **DNS** (+ **GSLB** for active-active).

> [!example]- Slides 6–8
> ![DR and Backup Reference Architecture-1797224967120.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224967120.webp)
> ![DR and Backup Reference Architecture-1797224973428.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224973428.webp)
> ![DR and Backup Reference Architecture-1797224978853.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224978853.webp)

---

## 2. DR and Backup Solutions

### 2.1 Local HA
###### Slides 9–10

**Scenario**: the customer has **one DC** and needs HA for servers, EVS disks or app clusters when some **physical devices (PMs, storage)** fail. VHA for finance, healthcare, social insurance, government.

**Architecture**: one region, one AZ. **HyperMetro** between **two SAN storage devices** + **VHA**; **storage quorum** on the cloud platform management plane. Service system on **different PMs in anti-affinity mode**, **ELB** at the app layer, DBs **active/standby cluster** on ECS/BMS, access via **EIP or DNS**. **CSBS/VBS** backs up ECSs/EVS (protects from viruses and accidental deletion).

| Fault | Recovery |
|---|---|
| **Single storage device** | **VHA** switches to the other storage **automatically**: no loss, no interruption |
| **PM breakdown** | Platform detects it, releases its storage to other PMs; **VM HA** restarts VMs on other PMs in the host group |

> [!example]- Slides 9–10
> ![DR and Backup Reference Architecture-1797224985818.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224985818.webp)
> ![DR and Backup Reference Architecture-1797224994159.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224994159.webp)

---

### 2.2 Intra-city cloud host DR
###### Slide 11

**Architecture**: **two DCs in two AZs** of one region (production + DR), **Layer 2** between them. **Network egresses active/standby** across AZs. A **third DC = quorum site** (arbitration for the cloud platform and storage), **Layer 3** to both. Services on ECSs protected by **CSHA**; **ELB** across DCs; **EIP 1** in external DNS. HCS components: EIP, ELB (opt.), ECS, CSBS/VBS (opt.), **CSHA**, arbitration. Third party: DNS (opt.).

Numbered features: ① **management plane cross-AZ HA** · ② **cross-site active/standby network egresses** · ③ **ELB cross-AZ HA** · ④ **CSHA protection** (data synchronization).

**Failover (all automatic)**: 1) the **network egress** switches, **EIP stays the same**; 2) **management components** switch to the DR center; 3) ECSs are switched **manually or automatically** by CSHA, **private IPs and EIP unchanged**.

> [!example]- Slide 11
> ![DR and Backup Reference Architecture-1797225001822.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225001822.webp)

---

### 2.3 Intra-city cloud-native application active-active
###### Slides 12–14

| Variant | Architecture | Failover when DC 1 fails |
|---|---|---|
| **(1) ECS apps** (12) | 2 intra-city DCs (2 AZs, Layer 2) + quorum DC. Apps **in cluster mode across AZs** (ServiceStage ECS clusters, **APIC**, **two-way sync of CSE instances**), **ELB**, middleware **DCS+MQS** cross-AZ HA, **OBS** data replication, **RDS active/standby** across AZs with automatic sync, access via **EIP** | 1) egress switches, **EIP unchanged**; 2) management switches to DC 2; 3) app layer is **stateless, no switch needed**; **DCS/MQS switch automatically**; DB failover **auto or manual**; 4) users reach the DB via EIP 1 → DR egress → ELB → app → DB in DR |
| **(2) Container apps** (13) | Same, but app clusters on **CCE**; access through **VPC-Peering, EIP or Direct Connect**; external access via **DNS or GSLB** | Same; **GSLB** switches service traffic to the DR site |
| **(3) Two regions** (14) | Production in Region 1, DR in Region 2, **Layer 3**. Full system in each region, **ELB1/ELB2**, DB **active/standby across regions** with **one-way async replication**, **DNS/GSLB** balances EIP1/EIP2. ① management plane cross-region DR ② cross-site load balancing ③ **middleware cross-region DR** ④ cross-region DB replication ⑤ **active/standby DR (CSDR) for non-core services** | Management: **manually** change DNS for ManageOne portals, **one-click manual** switch of management components. Service: **manual DB switchover** (change DB IP in DR apps); middleware **not switched**; GSLB → EIP; after recovery **DRS** reverse-syncs incremental data |

> [!TIP]
> **How to remember**
>
> **Same region (2 AZs)** → almost everything is **automatic**. **Two regions** → management and DB are switched **manually**.

> [!example]- Slides 12–14
> ![DR and Backup Reference Architecture-1797225009207.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225009207.webp)
> ![DR and Backup Reference Architecture-1797225016356.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225016356.webp)
> ![DR and Backup Reference Architecture-1797225022578.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225022578.webp)

---

### 2.4 Remote cloud host DR
###### Slide 15

**Architecture**: two DCs in **two regions**, **Layer 3**. Services protected by **VHA+CSDR** in the production center; ELB for clusters; **EIP 1** in external DNS. ① **cross-region DR for management components** (async data replication) · ② **CSDR/VHA+CSDR cloud host DR** (VHA active-active local storage + **DR Star** replication link).

**Failover (manual)**: 1) change external DNS for **ManageOne Operation/Maintenance Portal** to the DR center; 2) **one-click** switch of management components; 3) **manually** switch servers protected by CSDR/VHA+CSDR; 4) change external DNS to **EIP 2**. Optional: a **single storage failure** in production → **VHA** keeps ECSs running.

> [!example]- Slide 15
> ![DR and Backup Reference Architecture-1797225030707.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225030707.webp)

---

### 2.5 Remote application DR
###### Slide 16

**Architecture**: two regions, Layer 3, a full service system in each, ELB, DB **active/standby across regions** with **one-way async replication** (**DRS**), **EIP 1** in DNS. **Back up** ECSs/EVS (viruses, deletion) and **databases** (logical errors). ① cross-region DR for management · ② **middleware cross-region DR** (DCS async, OBS async) · ③ **cross-region replication at the data layer**.

**Failover (manual)**: 1) switch the DR **DB to read/write**; 2) change DNS so the domain points to **EIP 2**; 3) change DNS for ManageOne portals; 4) **one-click** switch of management components.

> [!example]- Slide 16
> ![DR and Backup Reference Architecture-1797225037186.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225037186.webp)

---

### 2.6 Cloud host DR + remote backup
###### Slide 17

Production in **Region 1**, DR in **Region 2**, optional **backup center in Region 3**. **CSDR** (sync/async) between regions 1 and 2; **CSBS/VBS local backup** in Region 1 and **CSBS/VBS remote backup** to Region 3. If regions are deployed in the backup center for provisioning, they must be managed by **ManageOne** at the active and standby sites.

**Failover (manual)**: DNS for ManageOne portals → one-click management switch → switch CSDR-protected servers → DNS to **EIP 2**.

> [!example]- Slide 17
> ![DR and Backup Reference Architecture-1797225043140.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225043140.webp)

---

### 2.7 Cloud host N:1 DR
###### Slide 18

Two intra-city DCs as **primary and secondary production centers** (**Region 1 and Region 2**) + a **remote DR center (Region 3)**. **CSDR asynchronous remote replication** from both production regions to Region 3. Each production region has **local backup**.

| Fault | Failover |
|---|---|
| **Region 1** | DNS for ManageOne portals → **one-click** switch of management to the **intra-city DR center** → switch servers to the DR center → DNS to **EIP1'** |
| **Region 2** | Switch servers to the DR center → DNS to **EIP2'** |

> [!example]- Slide 18
> ![DR and Backup Reference Architecture-1797225050293.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225050293.webp)

---

### 2.8 Geo-redundant DR: cloud hosts and applications
###### Slides 19–20

**Cloud host geo-redundant DR (slide 19)**: **three intra-city DCs in two AZs** of a region: **production center, DR center 1, quorum site** (Layer 2 between AZs, egresses active/standby). **DR center 2** in **another region**. **CSHA+CSDR** instances: **CSHA** to DR center 1 (intra-city HA), **CSDR** to DR center 2 (remote). ① geo-redundant DR for the management plane.

| Fault | Failover |
|---|---|
| **Production center** | **Automatic**: egress switch (EIP unchanged), management → DR center 1, servers switched (manually or automatically) with **unchanged private IPs** |
| **Both intra-city DCs** | **Manual**: one-click management → DR center 2, switch servers to DR center 2, DNS → **EIP 2** |

**Application geo-redundant DR (slide 20)**: three DCs in the same city + one in another city. Latency **< 1 ms** between intra-city DCs, **< 100 ms** to the remote DC. For **frontend stateless cluster + backend DB**. Services in production and DR center 1 with **cross-AZ HA of cloud services**; **database geo-redundant DR** (**DRS**) to remote DR center 2.

> [!example]- Slides 19–20
> ![DR and Backup Reference Architecture-1797225056871.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225056871.webp)
> ![DR and Backup Reference Architecture-1797225063187.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225063187.webp)

---

## 3. Management Plane DR

### 3.1 Cross-AZ HA of management components
###### Slides 21–23

Intra-city (**intra-region cross-AZ**) protection for management components in the **Global and Region** zones: on a disaster at the production site, management is **automatically** restored at the DR site.

- **Region1.manage_AZ** and **Region1.dr_manage_az**, Layer 2: ManageOne, cloud DR service layer, IaaS services and common components (ECS, EVS, VPC, LVS, Nginx, NTP, DNS), DR services (**CSBS, VBS, CSHA**), advanced services, **FusionSphere OpenStack cross-AZ HA**.
- Cloud platform quorum servers 1–2 and 3–4 in the AZs, **heartbeat detection**, recommended **< 100 km, RTT < 2 ms**.
- **Third-place quorum site** (FusionCompute virtualization): **ManageOne, cloud platform (5), APIG, PaaS** quorum servers.

**Arbitration logic of CPAS**

1. **Deployment**: FusionCompute virtualization; cloud platform quorum servers in **2+2+1** distributed mode; ManageOne, APIG and advanced service quorum servers deployed at the same time.
2. **Logic**: decides the status of production and DR AZs by **heartbeat**. On equipment room failure or **split-brain**, data is synchronized through the **etcd** cluster of the quorum servers; then it decides whether the standby management component must become active.
3. **Component switchover**: automatic recovery takes **about 15 minutes**.

| Category | Supported services |
|---|---|
| Basic | ECS, AS, EVS, VPC, IMS, BMS, APIG, CC, SMN, Cloud DNS, OBS, SFS |
| DR and backup | **CSBS, VBS, CSHA, VHA** |
| Advanced | Container (CCE, SWR, MCP, ASM), PaaS (ROMA Connect, ServiceStage, AOM, LTS, APM, AppCube, BCS), DB (RDS, DRS, GaussDB, DDS, DDM), EI (MRS, DWS), security (HSS, WAF, CBH, SOC, …) |
| Operation | Order, authentication, metering, quota |
| O&M | Alarm and log |

**Switching mode: automatic. RTO ≥ 15 min, RPO = 0.** Impact: VMs already provisioned in the other DC are not affected; **during the switchover no new services and no O&M**; afterwards everything works from the remote DC.

> [!example]- Slides 21–23
> ![DR and Backup Reference Architecture-1797225069618.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225069618.webp)
> ![DR and Backup Reference Architecture-1797225075768.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225075768.webp)
> ![DR and Backup Reference Architecture-1797225081270.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225081270.webp)

---

### 3.2 Evolution from single-AZ to dual-AZ
###### Slide 24

**Scenario**: HCS **8.0.3 or later** in one room must go **single-AZ → dual-AZ**; upgrade to **8.1.1** or later first. Manage_az → Manage_az + **Dr_manage_az** + **arbitration sites**.

**Process**: pre-check → network reconstruction (collect info, cross-AZ network planning) → **quorum node installation** (FusionCompute at the third site, quorum VMs) → cross-AZ HA of the management plane with **HCSD** (OpenStack, cloud services) → **ManageOne cross-AZ HA** with **HCSU** → **AZ capacity expansion** with HCSD (DR AZ, cross-AZ egresses) → post-processing (delete redundant resources) → verification.

**Key constraints**

1. Only **ManageOne, OpenStack and some IaaS basic services**. Not: advanced services, **VHA, SFS**, security, HiCloud, OCC, eSight.
2. **No reconstruction to geo-redundant DR**: only non-DR → cross-AZ DR (cross-region → geo-redundant is not supported).
3. **No cross-management-network-segment reconstruction**: only Layer 2 (Internal_Base, External_OM, DMZ_Service, Storage_Data, Provision in the same VLAN/subnet).
4. Only the **ManageOne 12-node** deployment (not 15-node, not G/R decoupling, not 100,000 VMs or 30,000 → 100,000 expansion, not independent IAM).
5. During the **APIG reconstruction, APIs are interrupted for about 20 minutes**.

> [!example]- Slide 24
> ![DR and Backup Reference Architecture-1797225087007.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225087007.webp)

---

### 3.3 Cross-region DR of management components
###### Slides 25–26

Remote DR (**two regions**) for management components in the **Global zone** (not region-level ones like FusionSphere OpenStack). On a disaster, management is restored in the DR center.

| Component type | How it is protected |
|---|---|
| **Global management components** (ManageOne Operation/Maintenance Portal, IAM, consoles of basic IaaS and DR services, **BCManager eReplication** optional) | One set **in each region** (active / standby), **asynchronous remote DB replication**. If the active region fails, the admin **manually** restores and starts them in the standby region. Supported: ManageOne, eReplication, Console Framework, CloudScope Lite; **CC is not** |
| **Common service components** (LVS, Nginx, internal DNS) | Deployed **independently** in each region, **no replication** |
| **Region-level components** (FusionSphere OpenStack) | Independent in each region, **no cross-region DR**; a region failure affects only that region. Region services register with both Global nodes, so they stay accessible after the Global switchover |

**Switching mode: one-click manual. RTO ≥ 15 min, RPO < 1 min.** Supported: basic (ECS, IMS, AS, EVS, BMS, VPC, ELB, **CSBS, VBS, CSDR, VHA**, SFS, OBS), advanced (containers, PaaS, DB, EI, security, IoT, Workspace), operation, O&M (inspection, alarm, log). After the switch, **upgrade, deployment and capacity expansion** can be done once the standby node is active.

> [!example]- Slides 25–26
> ![DR and Backup Reference Architecture-1797225092356.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225092356.webp)
> ![DR and Backup Reference Architecture-1797225100603.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225100603.webp)

---

### 3.4 Geo-redundant DR of management components
###### Slide 27

**Intra-city** (two AZs in a region, Global + Region zones) **plus remote** (two regions, Global zone only). A disaster in production → automatic recovery in the **intra-city** DR center; both intra-city sites fail → recovery in the **remote** DR center.

- Active region: management components in **HA across AZs**. Standby region: Global components at **one site**.
- Region-level components (OpenStack, region service backends) are per region, **no cross-region DR**.
- Supported global components: **ManageOne, BCManager eReplication, online console framework**.
- Constraints: only the **GR convergence** scenario (not GR decoupling); management plane of the first region across AZs **interconnects only with Swift, no OBS**; **no geo-redundant DR for CloudScopeLite and OBS**; after a Global switchover **no upgrade, deployment or capacity expansion**; other constraints are inherited from cross-AZ HA and cross-region DR.

| Management plane DR | Scope | Switch | RTO | RPO |
|---|---|---|---|---|
| **Cross-AZ HA** | 2 AZs, Global + Region | **Automatic** | **≥ 15 min** | **0** |
| **Cross-region DR** | 2 regions, Global only | **One-click manual** | **≥ 15 min** | **< 1 min** |
| **Geo-redundant DR** | Both | Auto in the city, manual to remote | — | — |

> [!example]- Slide 27
> ![DR and Backup Reference Architecture-1797225107216.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225107216.webp)

---

## Quiz

> [!question]- 1. (Multiple answer) Which DR solutions are supported by Huawei Cloud Stack? A. VM HA + VHA · B. VHA + CSDR · C. CSHA + CSDR · D. CSDR + CSBS (slide 28)
> **A, B, C, D.** A = local HA (slide 10), B = remote cloud host DR (15), C = geo-redundant DR (19), D = cloud host DR + remote backup (17).

> [!question]- 2. Name the HCS DR tiers and their distance.
> **Local HA** (one DC), **intra-city** (**≤ 100 km**), **remote** (**> 100 km**), **multi-DC** (with public cloud), **geo-redundant** (intra-city active-active + remote DR).

> [!question]- 3. In the local HA solution, what happens if a PM fails? If a storage device fails?
> PM: its storage is released to other PMs and **VM HA** restarts the VMs. Storage: **VHA** switches to the other storage automatically.

> [!question]- 4. Which third-party components are needed for intra-city active-active of stateless applications?
> **DNS and GSLB**.

> [!question]- 5. What RPO and RTO does the CSHA reference architecture give?
> **RPO ≈ 0, RTO: dozens of minutes**.

> [!question]- 6. In the intra-city cloud host DR solution, which steps happen when the production center fails?
> Network egress switches (EIP unchanged) → management components switch to DR → CSHA switches ECSs (private IPs and EIP unchanged). All **automatic**.

> [!question]- 7. In remote application DR, what is the first manual step?
> **Switch the DR database to read/write mode**.

> [!question]- 8. What does DRS do in the two-region active-active solution after recovery?
> **Reverse-synchronizes incremental data** back to the original production DB.

> [!question]- 9. Describe the N:1 DR solution.
> Two production regions (intra-city primary and secondary) replicate with **CSDR async** to **one remote DR region**.

> [!question]- 10. RTO and RPO of management components with cross-AZ HA vs cross-region DR?
> Cross-AZ HA: **automatic, RTO ≥ 15 min, RPO 0**. Cross-region: **one-click manual, RTO ≥ 15 min, RPO < 1 min**.

> [!question]- 11. What is the CPAS deployment model of cloud platform quorum servers?
> **2+2+1** distributed mode (2 per AZ + 1 at the third site), on **FusionCompute**; split-brain data sync through **etcd**.

> [!question]- 12. Which HCS version is needed to evolve from single-AZ to dual-AZ?
> Installed **8.0.3 or later**, upgraded to **8.1.1 or later** before reconstruction.

> [!question]- 13. Are region-level components (FusionSphere OpenStack) protected by cross-region DR?
> **No.** They are deployed independently per region; a region failure affects only that region.

> [!question]- 14. For how long are APIs interrupted during the APIG reconstruction?
> **About 20 minutes**.

---

## Exam Cheat Sheet

> [!SUCCESS]
> **Key points**
>
> - Tiers: **Local HA** (VM/container HA, **VHA**, backup) → **Intra-city ≤ 100 km** (app active-active, **CSHA**, big data DR) → **Remote > 100 km** (app DR, **CSDR**, remote backup) → **Multi-DC** (hybrid/cross-cloud) → **Geo-redundant** (city active-active + remote).
> - Selection: **app-level** (stateless app + DB, metrics depend on app, DNS + **GSLB**) vs **cloud-host-level** (CSHA/CSDR for apps without DR, DNS).
> - Limits: intra-city **< 100 km, RTT < 2 ms (DB < 1 ms)**, quorum external RTT **< 50 ms**; remote **< 3,000 km, < 100 ms**; async min interval **5 min**.
> - CSHA: **RPO ≈ 0, RTO dozens of min**. CSDR: **RPO minutes, RTO hours**. Geo-redundant remote: **RPO ≥ 10 min**.
> - Local HA: **HyperMetro + VHA**, anti-affinity PMs, **VM HA** for PM failure, CSBS/VBS backup.
> - Same region / 2 AZs → failover mostly **automatic** (egress, management, CSHA). Two regions → **manual**: DNS for ManageOne portals, **one-click** management switch, switch servers / DB to R/W, DNS to **EIP 2**.
> - **N:1**: 2 production regions → 1 remote DR region (CSDR async). **CSDR + CSBS**: DR in region 2, remote backup in region 3.
> - Management plane: **cross-AZ HA** (auto, RTO ≥ 15 min, RPO 0, CPAS **2+2+1**, etcd) · **cross-region DR** (Global zone only, one-click manual, RTO ≥ 15 min, RPO < 1 min) · **geo-redundant** (both; only GR convergence).
> - Single → dual AZ: HCS **8.0.3+ → 8.1.1+**, tools **HCSD/HCSU**, only ManageOne/OpenStack/basic IaaS, ManageOne **12-node** only, APIG APIs down **~20 min**.

---

## Acronyms

| Acronym | Meaning |
|---|---|
| HA | High Availability |
| DR | Disaster Recovery |
| VHA / CSHA / CSDR | Volume HA / Cloud Server HA / Cloud Server DR |
| CSBS / VBS | Cloud Server Backup Service / Volume Backup Service |
| ELB | Elastic Load Balance |
| EIP | Elastic IP |
| GSLB | Global Server Load Balancing |
| DNS | Domain Name System |
| APIC / APIG | API Connect / API Gateway |
| CSE | Cloud Service Engine |
| CCE | Cloud Container Engine |
| DCS / MQS | Distributed Cache Service / Message Queue Service |
| RDS / DRS | Relational Database Service / Data Replication Service |
| OBS / SFS | Object Storage Service / Scalable File Service |
| VPC | Virtual Private Cloud |
| PM | Physical Machine |
| SAN / FC | Storage Area Network / Fibre Channel |
| CPAS | Cloud platform arbitration service (quorum logic for management components; the slide does not expand it) |
| HCSD / HCSU | HCS deployment / upgrade tools |
| GR | Geo-Redundant |
| VLAN | Virtual LAN |
