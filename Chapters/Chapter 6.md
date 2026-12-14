---
tags: [huawei, cloud, dr, ha, chapter-6, vha, hypermetro, drextend, evs, hcs]
source: "Volume High Availability"
---

# Chapter 6 — Volume High Availability (VHA)

> [!NOTE]
> **Source**
>
> [06 Volume High Availability](../Presentations/06%20Volume%20High%20Availability.md) (27 slides + cover)
> Numbers below are slide numbers. Each section has a collapsed block with the original slides.

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Explain **what VHA is** (local **active-active storage** for EVS disks of **ECSs and BMSs** in one AZ) and its **scenarios, constraints and key indicators**
> 2. Describe the **logical architecture** (VHA Console, **BCManager eReplication**, **DRExtend**, HyperMetro production storage) and the **instance creation flow**
> 3. Do the **basic operations**: apply for VHA / VHA+CSDR, change the protection type, add/cancel ECS/BMS and EVS protection, manage tasks
>
> Prerequisite: HyperMetro write/read I/O from [Chapter 5](<Chapter 5.md#23-hypermetro-write-and-read-io>). VHA + CSDR is in [Chapter 4](<Chapter 4.md#33-vha--csdr>).

## Contents
1. [1. VHA Overview](#1-vha-overview) — slides 2–9
   - [1.1 What is VHA](#11-what-is-vha)
   - [1.2 Scenarios, constraints, related services](#12-scenarios-constraints-related-services)
   - [1.3 Key indicators](#13-key-indicators)
2. [2. Logical Architecture and Technical Details](#2-logical-architecture-and-technical-details) — slides 10–13
   - [2.1 Logical architecture](#21-logical-architecture)
   - [2.2 HyperMetro storage](#22-hypermetro-storage)
   - [2.3 Creating a VHA instance: flow](#23-creating-a-vha-instance-flow)
3. [3. Basic Operations](#3-basic-operations) — slides 14–25
   - [3.1 Operation process](#31-operation-process)
   - [3.2 Applying for VHA and VHA+CSDR](#32-applying-for-vha-and-vhacsdr)
   - [3.3 Managing instances and changing the type](#33-managing-instances-and-changing-the-type)
   - [3.4 Adding and canceling protection](#34-adding-and-canceling-protection)
4. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet) · [Acronyms](#acronyms)

---

## 1. VHA Overview

### 1.1 What is VHA
###### Slides 2–5

> [!IMPORTANT]
> **Definition**
>
> **Volume High Availability (VHA)** provides **local storage active-active protection** for **EVS disks** of **ECSs and BMSs**. If a **single storage device** fails, **no data is lost** and **services are not interrupted**.

Diagram (one **AZ1**): ECS/BMS → EVS → **HyperMetro access** to **A-A LUN1 (Storage A)** and **A-A LUN2 (Storage B)**. Storage A ↔ Storage B: **HyperMetro with zero data loss**. A **Storage Arbitration VM** watches both.

Features: **active-active storage · data consistency · transparent to applications**.

> [!TIP]
> **How to remember**
>
> **VHA = two storage arrays in one AZ.** CSHA = two AZs (ECS only). VHA = **ECS and BMS**.

> [!example]- Slides 2–5
> ![Volume High Availability-1797224695845.webp](../attachments/Volume%20High%20Availability-1797224695845.webp)
> ![Volume High Availability-1797224703331.webp](../attachments/Volume%20High%20Availability-1797224703331.webp)
> ![Volume High Availability-1797224709649.webp](../attachments/Volume%20High%20Availability-1797224709649.webp)
> ![Volume High Availability-1797224716132.webp](../attachments/Volume%20High%20Availability-1797224716132.webp)

---

### 1.2 Scenarios, constraints, related services
###### Slides 6–8

**Scenarios (slide 6)**: protects the data of **one data center** in high-reliability industries: **finance, healthcare, social insurance, government**. Local active-active for **system and data disks** of ECSs and BMSs: if a storage system or some storage pools fail, no data loss and no impact on services.

**Constraints (slide 7)**

- All EVS disks of ECSs/BMSs in one instance must come from the **same set of production storage** with local active-active DR.
- **No partial-disk protection.** To cancel active-active protection for some disks of an ECS, **detach** them first.
- A **newly attached** EVS disk must be protected **manually**.
- ECSs/BMSs that share a **shared disk** must be in the **same VHA instance**.
- When creating a DR instance, the involved **BMSs must be started**.

**Related services (slide 8)**: VHA provides local storage active-active protection for EVS disks on **ECSs**, on **BMSs**, and for **EVS** disks attached to them.

> [!example]- Slides 6–8
> ![Volume High Availability-1797224722277.webp](../attachments/Volume%20High%20Availability-1797224722277.webp)
> ![Volume High Availability-1797224729039.webp](../attachments/Volume%20High%20Availability-1797224729039.webp)
> ![Volume High Availability-1797224735926.webp](../attachments/Volume%20High%20Availability-1797224735926.webp)

---

### 1.3 Key indicators
###### Slide 9

| Indicator | Value |
|---|---|
| **RTO** | **About 0** (depends on the application) |
| **RPO** | **0** |
| Max **cloud servers per instance** | **64** (max pairs in a storage consistency group) |
| Max **EVS disks per instance** | **256** |
| Max **instances per system** | **512** |

> [!TIP]
> **How to remember**
>
> Same **64 / 256 / 512** as CSHA. VHA adds **RTO ≈ 0** because the switch happens inside the storage.

> [!example]- Slide 9
> ![Volume High Availability-1797224741854.webp](../attachments/Volume%20High%20Availability-1797224741854.webp)

---

## 2. Logical Architecture and Technical Details

### 2.1 Logical architecture
###### Slides 10–11

Inside one data center: **VHA Console** (management) → **BCManager eReplication** (DR) → **FusionSphere OpenStack** with **DRExtend** (cloud platform) → compute nodes with ECS1/BMS1 on a **logical LUN** via **multipathing** and WWN → two **production storage** arrays with **A-A LUNs** linked by **HyperMetro**: **zero data loss and automatic failover**.

| Component | Function | Deployment |
|---|---|---|
| **VHA Console** | VHA management console | **ManageOne static server** |
| **OceanStor BCManager eReplication** | The **VHA server**: receives requests from the console | On a **FusionSphere OpenStack management node** in virtualization mode at the **Global** layer |
| **DRExtend** | Creates the **HyperMetro pair** and **consistency group** for primary and secondary volumes and adds the pair to the group | On a **controller node**. **One storage system = one DR rule**; rules cannot be generated twice for the same storage. Active-active DR is compatible with the replication service |
| **Production storage** | Stores service data: **OceanStor V3, V5, Dorado V3** | In **PODs or AZs**. **At least 2 storage systems per AZ** with an active-active relationship |

> [!example]- Slides 10–11
> ![Volume High Availability-1797224747686.webp](../attachments/Volume%20High%20Availability-1797224747686.webp)
> ![Volume High Availability-1797224755826.webp](../attachments/Volume%20High%20Availability-1797224755826.webp)

---

### 2.2 HyperMetro storage
###### Slide 12

The same **write I/O** (optimistic lock → log → dual write to both caches → delete log, or DCL + split on failure) and **read I/O** (local first, remote if local fails) as in [Chapter 5, 2.3](<Chapter 5.md#23-hypermetro-write-and-read-io>). The difference is that both arrays are **in the same AZ**.

> [!example]- Slide 12
> ![Volume High Availability-1797224761710.webp](../attachments/Volume%20High%20Availability-1797224761710.webp)

---

### 2.3 Creating a VHA instance: flow
###### Slide 13

1. A **VDC operator** applies for a VHA instance on the **VHA Console**.
2. **BCManager eReplication** calls the **Nova API** to query the volumes attached to the ECS/BMS.
3. eReplication calls the **Cinder API** to create a **secondary HyperMetro volume** on the target HyperMetro storage.
4. eReplication calls the **DRExtend API** to create **HyperMetro pairs** (primary + secondary) and adds all pairs of the instance to a **HyperMetro consistency group**.
5. eReplication calls the **Nova API** to **attach the HyperMetro LUNs** to the ECS/BMS.

> [!TIP]
> **How to remember**
>
> **Nova (query) → Cinder (create secondary) → DRExtend (pair + group) → Nova (attach).** Nova at the start and at the end.

> [!example]- Slide 13
> ![Volume High Availability-1797224768133.webp](../attachments/Volume%20High%20Availability-1797224768133.webp)

---

## 3. Basic Operations

### 3.1 Operation process
###### Slides 14–15

**Start → Preparation → Creation (VHA service / VHA+CSDR instance) → Management (VHA instances, protected ECSs/BMSs, background tasks) → End.**

| Operation | Description | Portal / role |
|---|---|---|
| **Creation** | Apply for instances for service continuity. **VHA+CSDR**: a single storage fault → no loss, no interruption; production center disaster → **manual** recovery of ECSs/BMSs in the **remote** DR center | **ManageOne Operation Portal** (Tenant Portal in B2B): **VDC administrator, VDC operator** |
| **Management** | Update, view, modify, delete instances; add ECSs/BMSs or EVS disks; cancel protection; view tasks and deletion failures | same |

> [!example]- Slides 14–15
> ![Volume High Availability-1797224774389.webp](../attachments/Volume%20High%20Availability-1797224774389.webp)
> ![Volume High Availability-1797224783672.webp](../attachments/Volume%20High%20Availability-1797224783672.webp)

---

### 3.2 Applying for VHA and VHA+CSDR
###### Slides 16–17

**VHA (slide 16)**: cloud DR console → **Volume High Availability** → **Apply for VHA**. Pair a **production ECS/BMS** with a **DR ECS/BMS**. If the production ECS has a **static IP**, the DR ECS must have the **same IP**.

**VHA+CSDR (slide 17)** prerequisites:

- Production and DR ECSs/BMSs created with **Same Storage = Yes**.
- EVS disks on the operation plane set to **attach/detach automatically** on production and DR BMS (or a scheduled task does it).
- **Production ECSs running or stopped, production BMSs running, DR ECSs stopped, DR BMSs running or stopped.**
- The **DR administrator** configured **AZ mapping, volume type mapping and region** in **eReplication**.
- Volume type mapping example: **csdr01 ↔ vha02 (VHA)**, both → **csdr02 (CSDR)**.

> [!example]- Slides 16–17
> ![Volume High Availability-1797224789957.webp](../attachments/Volume%20High%20Availability-1797224789957.webp)
> ![Volume High Availability-1797224795660.webp](../attachments/Volume%20High%20Availability-1797224795660.webp)

---

### 3.3 Managing instances and changing the type
###### Slides 18–20

On the **Volume High Availability** page: view instances, change name/description, delete, **update protected objects**.

**Instance statuses (slide 18)**: **Normal · Locked · Deleting · Deletion failed · Maintenance in progress · Failed to change the protection type** (VHA+CSDR → VHA failed).

**Replication statuses**: **Synchronizing · Normal · Inactivated** (suspended) **· Faulty** (failed) **· Disconnect** (interrupted). The same as CSHA.

**Changing the protection type**

| Change | Requirements |
|---|---|
| **VHA → VHA+CSDR** (19) | AZs of production and DR ECS/BMS configured in the **VDC resource pool** and with **volume type mapping**. Choose replication policy (**asynchronous**) and **sync period** (minutes) |
| **VHA+CSDR → VHA** (20) | Select the region, AZ and instance, then Next |

> [!IMPORTANT]
> **Key idea**
>
> VHA **can** change type (VHA ↔ VHA+CSDR). **CSHA cannot** (CSHA ↮ CSHA+CSDR, see [Chapter 5](<Chapter 5.md#12-constraints>)).

> [!example]- Slides 18–20
> ![Volume High Availability-1797224801290.webp](../attachments/Volume%20High%20Availability-1797224801290.webp)
> ![Volume High Availability-1797224806829.webp](../attachments/Volume%20High%20Availability-1797224806829.webp)
> ![Volume High Availability-1797224813729.webp](../attachments/Volume%20High%20Availability-1797224813729.webp)

---

### 3.4 Adding and canceling protection
###### Slides 21–25

| Operation | Rules |
|---|---|
| **Add ECS/BMS** (21) | Not supported: ECSs/BMSs **already under DR protection**, ECSs **booted from local disks**. Adding **pre-occupies quotas**. Max **64** per instance. For an **ECS you cannot select disks** (all protected by default), for a **BMS you can**. A new BMS must be **running**; if it shares a volume with other BMSs, they must be running too |
| **Add EVS disk** (22) | ECS/BMS already added, disk mounted. The BMS (and other BMSs sharing the disk) must be **running**. For VHA+CSDR only at the **original production end**. Max **60** disks per operation |
| **Cancel ECS/BMS protection** (23) | Instance status **Normal**; at least **two** ECSs/BMSs added; the BMS must be **running**; **keep at least one** ECS/BMS protected. The DR data and system disks are deleted |
| **Cancel EVS protection** (24) | Disks on an **ECS must be detached** first; on a **BMS can be canceled directly**. Status **Normal**; BMS running; max **60** per operation |
| **Background tasks** (25) | **View Background Tasks**: view operation tasks or **delete failed tasks** |

> [!example]- Slides 21–25
> ![Volume High Availability-1797224819852.webp](../attachments/Volume%20High%20Availability-1797224819852.webp)
> ![Volume High Availability-1797224829191.webp](../attachments/Volume%20High%20Availability-1797224829191.webp)
> ![Volume High Availability-1797224835321.webp](../attachments/Volume%20High%20Availability-1797224835321.webp)
> ![Volume High Availability-1797224841320.webp](../attachments/Volume%20High%20Availability-1797224841320.webp)
> ![Volume High Availability-1797224848206.webp](../attachments/Volume%20High%20Availability-1797224848206.webp)

---

## Quiz

> [!question]- 1. (True or false) When applying for a VHA instance, you need to stop the ECS or BMS to be added to ensure that the VHA instance is available. (slide 26)
> **False.** The opposite for BMS: the involved **BMSs must be running (started)**. Production ECSs can be running or stopped.

> [!question]- 2. (True or false) Multiple ECSs or BMSs can be added to one VHA instance, and one ECS or BMS can be added to multiple VHA instances. (slide 27)
> **False.** One instance holds **up to 64** ECSs/BMSs, but an ECS/BMS **already under DR protection cannot be added** to another instance.

> [!question]- 3. What does VHA protect against, and what are RPO and RTO?
> Failure of a **single storage device** (in one AZ). **RPO = 0, RTO ≈ 0**.

> [!question]- 4. VHA vs CSHA?
> **VHA**: two storage arrays **in one AZ**, **ECS and BMS**, protects storage. **CSHA**: **two AZs** in a city, **ECS only**, protects against storage **and AZ** failure.

> [!question]- 5. What does DRExtend do?
> Creates **HyperMetro pairs** and the **consistency group** for primary and secondary volumes.

> [!question]- 6. Order of API calls when a VHA instance is created?
> **Nova** (query volumes) → **Cinder** (create secondary volume) → **DRExtend** (pairs + consistency group) → **Nova** (attach LUNs).

> [!question]- 7. Which storage models are supported as VHA production storage?
> **OceanStor V3, V5, Dorado V3**. At least **two** storage systems per AZ.

> [!question]- 8. How do you cancel protection for only some EVS disks of an ECS?
> **Detach** those disks first, then cancel EVS protection (on a BMS you can cancel directly).

> [!question]- 9. Can you change a VHA instance to VHA+CSDR?
> **Yes**, if the AZs are in the VDC resource pool and volume type mapping is configured. And back from VHA+CSDR to VHA.

> [!question]- 10. Which ECSs/BMSs cannot be added to a VHA instance?
> Those **already under DR protection** and ECSs **booted from local disks**.

> [!question]- 11. Who configures AZ mapping and volume type mapping in eReplication?
> The **DR administrator**.

> [!question]- 12. What is the maximum number of EVS disks per add/cancel operation?
> **60**; more must be done in batches.

---

## Exam Cheat Sheet

> [!SUCCESS]
> **Key points**
>
> - **VHA** = local **active-active storage** for EVS disks of **ECS and BMS** in **one AZ**; single storage failure → **RPO 0, RTO ≈ 0**.
> - Industries: finance, healthcare, social insurance, government.
> - Limits: **64 servers / 256 EVS per instance, 512 instances**. Same production storage set, shared-disk servers together, no partial-disk protection (detach to cancel), new disks protected manually, **BMS must be running**.
> - Components: **VHA Console** (ManageOne static server) · **eReplication** (FusionSphere OpenStack management node, Global) · **DRExtend** (controller node, 1 storage = 1 DR rule) · storage **OceanStor V3/V5/Dorado V3**, **≥ 2 per AZ**.
> - Flow: **Nova → Cinder → DRExtend → Nova**; pairs go into a **HyperMetro consistency group**.
> - VHA+CSDR: Same Storage = Yes; prod ECS run/stop, **prod BMS running**, DR ECS **stopped**, DR BMS run/stop; mappings in eReplication.
> - Type change **VHA ↔ VHA+CSDR** is allowed (unlike CSHA).
> - Add: no already-protected servers, no local-disk boot ECS; ECS disks all protected, BMS disks selectable. Cancel server: status Normal, ≥ 2 servers, keep ≥ 1. Max **60** EVS per operation.
> - Statuses: instance (Normal, Locked, Deleting, Deletion failed, Maintenance, **Failed to change the protection type**); replication (Synchronizing, Normal, Inactivated, Faulty, Disconnect).

---

## Acronyms

| Acronym | Meaning |
|---|---|
| VHA | Volume High Availability |
| EVS | Elastic Volume Service |
| ECS | Elastic Cloud Server |
| BMS | Bare Metal Server |
| CSDR | Cloud Server Disaster Recovery |
| CSHA | Cloud Server High Availability |
| A-A | Active-Active |
| LUN | Logical Unit Number |
| WWN | World Wide Name |
| POD | Point of Delivery |
| VDC | Virtual Data Center |
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |
