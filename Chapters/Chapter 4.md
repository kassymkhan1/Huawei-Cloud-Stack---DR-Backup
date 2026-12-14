---
tags: [huawei, cloud, dr, chapter-4, csdr, ereplication, remote-replication, hcs]
source: "Cloud Server Disaster Recovery"
---

# Chapter 4 — Cloud Server Disaster Recovery (CSDR)

> [!NOTE]
> **Source**
>
> [04 Cloud Server Disaster Recovery](../Presentations/04%20Cloud%20Server%20Disaster%20Recovery.md) (27 slides + cover; slide 9 is not in the export)
> Numbers below are slide numbers. Each section has a collapsed block with the original slides.

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Explain **what CSDR protects** (ECS, BMS, SFS) and how it differs from **traditional server DR**
> 2. List CSDR **functions and benefits** (sync/async storage replication, consistency, transparency, DR tests)
> 3. Describe the **logical architecture** (ManageOne + CSDR Console, **BCManager eReplication**, FusionSphere OpenStack, storage replication) and the **protection and failover** flows
> 4. Know the **distance, RTT and RPO limits** for synchronous and asynchronous replication
> 5. Compare the three solutions: **CSDR alone**, **VHA + CSDR**, **CSHA + CSDR (geo-redundant)**
>
> Prerequisite: RPO/RTO and the service comparison from [Chapter 1](<Chapter 1.md#51-service-comparison>).

## Contents
1. [1. Functions and Features](#1-functions-and-features) — slides 2–8
   - [1.1 What is CSDR](#11-what-is-csdr)
   - [1.2 CSDR vs traditional server DR](#12-csdr-vs-traditional-server-dr)
   - [1.3 Functions and benefits](#13-functions-and-benefits)
2. [2. Logical Architecture and Technical Details](#2-logical-architecture-and-technical-details) — slides 10–14
   - [2.1 Logical architecture](#21-logical-architecture)
   - [2.2 Protection and fault recovery flows](#22-protection-and-fault-recovery-flows)
3. [3. CSDR Solutions](#3-csdr-solutions) — slides 15–26
   - [3.1 Applicable scenarios and limits](#31-applicable-scenarios-and-limits)
   - [3.2 CSDR alone: remote replication](#32-csdr-alone-remote-replication)
   - [3.3 VHA + CSDR](#33-vha--csdr)
   - [3.4 CSHA + CSDR: geo-redundant DR](#34-csha--csdr-geo-redundant-dr)
   - [3.5 Comparison of the three solutions](#35-comparison-of-the-three-solutions)
4. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet) · [Acronyms](#acronyms)

---

## 1. Functions and Features

### 1.1 What is CSDR
###### Slides 2–5

> [!IMPORTANT]
> **Definition**
>
> **Cloud Server Disaster Recovery (CSDR)** provides **remote DR protection** for **ECSs, BMSs and SFSs** (Scalable File Service). When the production center fails, protected servers and file systems are **restored in a remote DR center**.

CSDR works alone or together with the HA services:

| Combination | Protects | What happens |
|---|---|---|
| **CSDR** | ECS, BMS, SFS | Production center fails → recover in the **remote DR center** |
| **CSHA + CSDR** | **ECS** | Production center fails → **automatic or manual** switch to the **intra-city DR center** with **no data loss**. If both production and intra-city centers fail → recover in the **remote** center |
| **VHA + CSDR** | **ECS and BMS** | Local storage active-active + remote replication |

> [!example]- Slides 2–5
> ![Cloud Server Disaster Recovery-1797224061614.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224061614.webp)
> ![Cloud Server Disaster Recovery-1797224068040.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224068040.webp)
> ![Cloud Server Disaster Recovery-1797224073978.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224073978.webp)
> ![Cloud Server Disaster Recovery-1797224082708.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224082708.webp)

---

### 1.2 CSDR vs traditional server DR
###### Slide 6

| Feature | **CSDR** | Traditional server DR |
|---|---|---|
| **Service configuration** | **GUI**-based application and DR configuration: enabling takes **half an hour instead of a week** | Many configurations on many devices and systems, **several days** |
| **Security** | **Storage array-based replication**, **agent-free**, uses **no compute resources** of ECSs/BMSs; **real-time sync**, zero data loss | **Agents** installed on physical machines reduce performance |
| **Cost** | **On-demand** resources and elastic expansion, low initial investment | **One-off purchase** of DR-dedicated storage, high investment |

> [!TIP]
> **How to remember**
>
> CSDR = **GUI, no agent, pay as you go**. Traditional = **days, agents, big upfront cost**.

> [!example]- Slide 6
> ![Cloud Server Disaster Recovery-1797224089051.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224089051.webp)

---

### 1.3 Functions and benefits
###### Slides 7–8

**Functions (slide 7)**

| Function | Details |
|---|---|
| **Cross-region DR for ECS/BMS/SFS** | Tenants add **multiple ECSs or BMSs** to one **CSDR service instance** for **consistent** remote replication, in **sync or async** mode |
| **DR tests** for ECS/BMS | Verify that data is usable in the DR center; **tests do not affect production** |
| **Remote recovery on DC fault** | On a power outage, fire, etc., the **DR administrator** recovers and starts ECSs/BMSs in the DR center |
| **Cross-AZ/region DR for SFS** | Based on **Dorado V6 NAS active-active**: file systems on active-active Dorado devices switch **automatically or manually**; the **external IP stays the same**; **RPO = 0, RTO = minutes** |

**Benefits (slide 8)**

- **Storage-based replication**: **synchronous (RPO = 0)** and **asynchronous** (minimum replication period **5 minutes**). Replication **does not affect ECS/BMS compute performance**.
- **Data consistency**: consistent replication for **all volumes of one or more** ECSs/BMSs.
- **Transparent to applications**: replication at the storage layer (IaaS), **applications in VMs are not aware** of it.

> [!example]- Slides 7–8
> ![Cloud Server Disaster Recovery-1797224095243.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224095243.webp)
> ![Cloud Server Disaster Recovery-1797224101528.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224101528.webp)

---

## 2. Logical Architecture and Technical Details

### 2.1 Logical architecture
###### Slides 10–11

| Site | Components |
|---|---|
| **Site 1** (production) | **ManageOne (active) + CSDR Console**, **BCManager eReplication (active)**, common services (**LVS, Nginx, DNS**), FusionSphere OpenStack, VM1, Storage1 |
| **Site 2** (DR) | **ManageOne (standby) + CSDR Console**, **BCManager eReplication (standby)**, common services, FusionSphere OpenStack, **VM1' (DR copy of VM1)**, VM2', Storage1', Storage2' |
| **Site 3…N** (optional) | DNS, FusionSphere OpenStack, VM2, Storage2 |

Flows:
- **Management data flow**: eReplication manages the FusionSphere OpenStack of **all sites**.
- **Management system backup/replication**: ManageOne and eReplication on site 1 are replicated to their **standby** copies on site 2.
- **Service data replication**: **storage to storage** (Storage1 → Storage1', Storage2 → Storage2').

> [!IMPORTANT]
> **Key idea**
>
> **BCManager eReplication** is the DR "brain" of CSDR (like Karbor for backup). Data is copied by the **storage arrays**, not by the servers.

> [!example]- Slides 10–11
> ![Cloud Server Disaster Recovery-1797224110626.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224110626.webp)
> ![Cloud Server Disaster Recovery-1797224116611.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224116611.webp)

---

### 2.2 Protection and fault recovery flows
###### Slides 12–14

Each resource pool (**production** and **DR**) has **Nova** (VM pool), **Cinder** and **DRExtend** (block storage pool). The control plane goes **CSDR Console → eReplication → both pools**; the data plane is **block storage pool → block storage pool**.

| Flow | Steps (reading of the diagram) |
|---|---|
| **Protection (service flow)** (12) | Console → **eReplication** → production Nova/Cinder/**DRExtend** get the VMs and volumes → DR Cinder/DRExtend prepare target volumes → **storage replication** production pool → DR pool |
| **Fault recovery** (13) | Console → **eReplication** → **DR pool only**: DRExtend/Cinder take over the replicated volumes, **Nova creates/starts VMs** in the DR VM pool from them → replication can later be reversed |

**Related services (slide 14)**: CSDR provides DR protection for **ECS, BMS and SFS**.

> [!NOTE]
> The slides show only numbered arrows. The text above is a reading of the diagrams.

> [!example]- Slides 12–14
> ![Cloud Server Disaster Recovery-1797224122495.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224122495.webp)
> ![Cloud Server Disaster Recovery-1797224127974.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224127974.webp)
> ![Cloud Server Disaster Recovery-1797224140556.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224140556.webp)

---

## 3. CSDR Solutions

### 3.1 Applicable scenarios and limits
###### Slides 15–17

CSDR is for **active/standby DR between two DCs**: if a **whole DC** fails, the cloud servers fail over.

| Replication | RPO | Recommended distance | RTT |
|---|---|---|---|
| **Synchronous** | **≈ 0** | **< 100 km** | **< 2 ms** (**< 1 ms** for high DB performance) |
| **Asynchronous** | Enterprise storage **≥ 10 min**; **FusionStorage ≥ 1 hour** | **< 3,000 km** | **< 100 ms** |

- For systems where **web, app and DB are all on ECSs** and the application has **no DR of its own**: the cloud platform provides it.
- Covers **device faults, DC faults, regional disasters, planned downtime** (planned power outage, routine O&M).
- **RTO: within hours**. Async RPO: **minutes**.

**Scenarios (slide 17)**: disaster in the production center (power outage, fire, regional disaster) · **foreseeable risks** (typhoons, floods) · **planned downtime**. Diagram: Internet → **GSLB** → EIP1 (active, Region1.AZ1) / EIP2 (standby, Region2.AZ1) → ELB → WEB/APP/DB servers, **CSDR DR protection** to the standby region.

> [!TIP]
> **How to remember**
>
> **Sync: 100 km / 2 ms / RPO 0.** **Async: 3,000 km / 100 ms / RPO ≥ 10 min** (FusionStorage ≥ 1 h). Minimum async period: **5 min**.

> [!example]- Slides 15–17
> ![Cloud Server Disaster Recovery-1797224147274.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224147274.webp)
> ![Cloud Server Disaster Recovery-1797224153218.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224153218.webp)
> ![Cloud Server Disaster Recovery-1797224161885.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224161885.webp)

---

### 3.2 CSDR alone: remote replication
###### Slides 18–19

| Layer | Region 1 → Region 2 |
|---|---|
| **Management plane DR** | ManageOne (active) + CSDR Console, BCManager eReplication (active) → **standby** copies: DR of management components in the **Global zone** |
| **Virtualization layer** | **CSDR**: VM1 → VM1'. Optional **Region 3–N** can also replicate to Region 2 (VM3 → VM3') |
| **Storage layer** | **Storage remote replication**: **Master LUN → Slave LUN** |

**Key technologies and specifications (slide 19)**

- **Storage replication**: sync (**RPO = 0**) and async (minimum period of the enterprise SAN **5 min**); no impact on compute.
- **Data consistency** for all volumes of one or more servers.
- **Transparent to applications** (IaaS-level).
- **DR tests**: check that DR servers can be restored, **no impact on production VMs**.
- **DR management**: the DR admin does **fault recovery, reprotection and planned migration**.
- **Mutual DR**: servers in **any DC can be protected in the other DC**. But CSDR **between independent Huawei Cloud Stacks is not supported**.
- **N:1 DR**: **1:1 or N:1** for two or more regions; but **one cloud server can be protected only 1:1**.

> [!example]- Slides 18–19
> ![Cloud Server Disaster Recovery-1797224168580.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224168580.webp)
> ![Cloud Server Disaster Recovery-1797224178768.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224178768.webp)

---

### 3.3 VHA + CSDR
###### Slides 20–23

**Local active-active storage + remote replication.** Used with **VHA** to protect **ECSs and BMSs** (slides 20–21 show the same diagram, slide 20 is titled "SFS Cross-AZ DR").

| Layer | Region 1 (production) | Region 2 (DR) |
|---|---|---|
| Management | ManageOne + eReplication (active) | Standby copies |
| Compute | VM1, VM2', **BMS1** | **VM1'**, VM2, **BMS1'** (cross-DC DR for cloud servers) |
| Storage | **A-A LUN ↔ A-A LUN** (**active-active storage**, VHA) | **Slave LUN** (storage remote replication) |

**Key technologies (slide 23)**

- Based on **storage DR Star**: **active-active storage inside a DC** → no data loss and no interruption if **one storage system fails**; **asynchronous** replication between DCs (minimum period **5 min**).
- Data consistency, transparency, DR tests, DR management: as for CSDR alone.

> [!TIP]
> **How to remember**
>
> **VHA protects the storage locally, CSDR protects the region remotely.**

> [!example]- Slides 20–23
> ![Cloud Server Disaster Recovery-1797224188348.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224188348.webp)
> ![Cloud Server Disaster Recovery-1797224195625.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224195625.webp)
> ![Cloud Server Disaster Recovery-1797224201981.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224201981.webp)
> ![Cloud Server Disaster Recovery-1797224208866.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224208866.webp)

---

### 3.4 CSHA + CSDR: geo-redundant DR
###### Slides 24–26

**Intra-city active-active storage + remote replication.** Used with **CSHA** to protect **ECSs** (three sites: AZ1 and AZ2 in Region 1, plus Region 2).

| Layer | AZ1 ↔ AZ2 (Region 1) | → Region 2 |
|---|---|---|
| **Quorum site** | **Storage arbitration** + **cross-AZ HA arbitration for management components** (storage, cloud platform and cloud DR service layers) | — |
| Network | External traffic **switched across sites**, **Layer 2** interworking | — |
| Management | **ManageOne, CSHA/CSDR Console, eReplication** with **cross-AZ HA** (Global and Region zones) | **DR of management components in the Global zone** |
| Cloud platform | **FusionSphere OpenStack cross-AZ HA** | Own FusionSphere OpenStack |
| Compute | **Cross-site ECS switchover** | VM1', VM2' |
| Storage | **HyperMetro** A-A LUNs, **zero data loss** | **Slave LUN**, **storage remote replication** |

**Key technologies (slide 26)**

- **HyperMetro** = intra-city **active-active storage**: one storage device fails → **no data loss, no interruption**.
- **HyperReplication** = **cross-region asynchronous** replication (**RPO > 0**), no impact on VM performance.
- **Management plane**: AZ disaster → management **automatically** switches to the other AZ in the same city. Both DCs of the active region fail → Global-zone management nodes are **manually** switched to the other region.
- Data consistency, transparency, DR tests, DR management (fault recovery, reprotection, planned migration).

> [!TIP]
> **How to remember**
>
> **HyperMetro = Metro = city (sync, active-active). HyperReplication = far away (async).** Geo-redundant = **3 data centers** (2 in the city + 1 remote).

> [!example]- Slides 24–26
> ![Cloud Server Disaster Recovery-1797224214940.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224214940.webp)
> ![Cloud Server Disaster Recovery-1797224221227.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224221227.webp)
> ![Cloud Server Disaster Recovery-1797224227320.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224227320.webp)

---

### 3.5 Comparison of the three solutions

| | **CSDR alone** | **VHA + CSDR** | **CSHA + CSDR** |
|---|---|---|---|
| Protects | ECS, BMS (and SFS) | ECS, BMS | **ECS** |
| Local / intra-city part | — | Active-active storage **in one DC** | **HyperMetro** across **2 AZs** in a city + server failover |
| Remote part | Sync or async replication | **Async** replication | **Async** (HyperReplication) |
| Single storage fault | Failover to remote | **No loss, no interruption** | **No loss, no interruption** |
| Production DC fault | **Manual** recovery in remote DC | Recovery in remote DC | **Auto or manual** switch to intra-city DC, **no data loss** |
| Production + intra-city fault | — | — | Recovery in **remote** DC |

> [!example]- Slides 27–28
> ![Cloud Server Disaster Recovery-1797224233858.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224233858.webp)
> ![Cloud Server Disaster Recovery-1797224240271.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224240271.webp)

---

## Quiz

> [!question]- 1. Which protection types are supported by CSDR? A. CSDR only: remote DR for ECSs and BMSs, manual recovery in the remote center · B. VHA + CSDR: no loss on single storage fault; recovery in the remote center if the production center fails · C. CSHA + CSDR: automatic/manual switch to the intra-city center without data loss; remote recovery if both fail (slide 27)
> **A, B and C.** All three are supported protection types.

> [!question]- 2. Which resources can CSDR protect?
> **ECS, BMS and SFS**.

> [!question]- 3. Why does CSDR not affect server performance?
> Replication is done by the **storage arrays** (agent-free), it uses **no compute resources** of the servers.

> [!question]- 4. Which component orchestrates CSDR?
> **BCManager eReplication** (active on the production site, standby on the DR site), managed through the **CSDR Console** in ManageOne.

> [!question]- 5. Limits for synchronous replication?
> **RPO ≈ 0**, distance **< 100 km**, RTT **< 2 ms** (< 1 ms for high DB performance).

> [!question]- 6. Limits for asynchronous replication?
> Distance **< 3,000 km**, RTT **< 100 ms**, RPO **≥ 10 min** (enterprise storage) or **≥ 1 hour** (FusionStorage); minimum replication period **5 min**.

> [!question]- 7. What is the typical RTO of CSDR?
> **Within hours** (manual failover by the DR administrator).

> [!question]- 8. Can CSDR protect servers between two independent Huawei Cloud Stack deployments?
> **No.** Mutual DR works between DCs of the same HCS, not between independent HCS installations.

> [!question]- 9. Is N:1 DR supported?
> **Yes, 1:1 or N:1** between regions, but **one server can only be protected 1:1**.

> [!question]- 10. What do HyperMetro and HyperReplication do in CSHA + CSDR?
> **HyperMetro**: intra-city active-active storage (zero data loss). **HyperReplication**: cross-region asynchronous replication (RPO > 0).

> [!question]- 11. What does the quorum site do?
> **Storage arbitration** and **cross-AZ HA arbitration** for management components: it decides which side survives when the two AZs lose contact.

> [!question]- 12. Which operations can the DR administrator perform?
> **Fault recovery, reprotection, planned migration** (and DR tests).

> [!question]- 13. How does SFS cross-AZ/region DR work?
> Based on **Dorado V6 NAS active-active**: automatic or manual switch, external IP unchanged, **RPO 0, RTO minutes**.

> [!question]- 14. Give three advantages of CSDR over traditional server DR.
> **GUI configuration in half an hour** (instead of days), **agent-free** storage replication, **on-demand** cost instead of a one-off purchase.

---

## Exam Cheat Sheet

> [!SUCCESS]
> **Key points**
>
> - **CSDR** = remote DR for **ECS, BMS, SFS** at the **region** level; failover **manual** by the DR admin; **RTO hours**.
> - Combos: **CSDR alone**, **VHA + CSDR** (local A-A storage + remote, ECS/BMS), **CSHA + CSDR** (geo-redundant, ECS only).
> - vs traditional DR: **GUI, ½ hour instead of a week**, **agent-free** storage replication, **on-demand** cost.
> - Benefits: storage replication **sync (RPO 0) / async (min period 5 min)**, consistency across all volumes, **transparent to apps**, **DR tests** do not affect production.
> - Architecture: **ManageOne + CSDR Console**, **BCManager eReplication** (active/standby), FusionSphere OpenStack, **Nova / Cinder / DRExtend**, storage-to-storage replication. Management plane DR in the **Global zone**.
> - Limits: **sync < 100 km, RTT < 2 ms (DB < 1 ms)**; **async < 3,000 km, RTT < 100 ms, RPO ≥ 10 min (FusionStorage ≥ 1 h)**.
> - Storage: **Master LUN → Slave LUN**. **Mutual DR** yes, between independent HCSs **no**. **N:1** yes, but 1 server = 1:1.
> - VHA + CSDR: **DR Star**, A-A storage inside the DC + async to remote.
> - CSHA + CSDR: **HyperMetro** (city, zero loss) + **HyperReplication** (remote async), **quorum site**, management auto-switch between AZs, manual switch between regions.
> - DR admin: **fault recovery, reprotection, planned migration**.

---

## Acronyms

| Acronym | Meaning |
|---|---|
| CSDR | Cloud Server Disaster Recovery |
| CSHA | Cloud Server High Availability |
| VHA | Volume High Availability |
| ECS | Elastic Cloud Server |
| BMS | Bare Metal Server |
| SFS | Scalable File Service |
| NAS | Network Attached Storage |
| LUN | Logical Unit Number |
| A-A | Active-Active |
| SAN | Storage Area Network |
| IaaS | Infrastructure as a Service |
| LVS | Linux Virtual Server (load balancer) |
| DNS | Domain Name System |
| GSLB | Global Server Load Balancing |
| ELB | Elastic Load Balance |
| EIP | Elastic IP |
| RTT | Round-Trip Time |
| PM | Physical Machine |
| O&M | Operations and Maintenance |
