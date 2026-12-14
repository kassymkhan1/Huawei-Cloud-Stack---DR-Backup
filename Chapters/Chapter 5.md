---
tags: [huawei, cloud, dr, ha, chapter-5, csha, hypermetro, quorum, ereplication, hcs]
source: "Cloud Server High Availability"
---

# Chapter 5 — Cloud Server High Availability (CSHA)

> [!NOTE]
> **Source**
>
> [05 Cloud Server High Availability](../Presentations/05%20Cloud%20Server%20High%20Availability.md) (42 slides + cover)
> Numbers below are slide numbers. Each section has a collapsed block with the original slides.

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Define **CSHA** (HA for **ECSs** across **intra-city DCs / two AZs**) and list its **constraints and key metrics**
> 2. Describe the **logical architecture**: arbitration site, ManageOne + CSHA Console, **BCManager eReplication**, **HyperMetro** storage
> 3. Explain **HyperMetro write and read I/O**, **network DR switchover**, **automatic failover** and the **9 quorum arbitration cases**
> 4. Walk through the **operation process**: prepare → configure production ECS → DR ECS → instance → policy → DR operations → manage
> 5. Explain **planned migration, live (hot) migration, fault recovery and reprotection**, instance and replication **statuses**
>
> Prerequisite: the CSHA column of the comparison in [Chapter 1](<Chapter 1.md#51-service-comparison>) and CSHA + CSDR in [Chapter 4](<Chapter 4.md#34-csha--csdr-geo-redundant-dr>).

## Contents
1. [1. CSHA Overview](#1-csha-overview) — slides 2–9
   - [1.1 Definition and scenarios](#11-definition-and-scenarios)
   - [1.2 Constraints](#12-constraints)
   - [1.3 Related services and key metrics](#13-related-services-and-key-metrics)
2. [2. Technical Details](#2-technical-details) — slides 10–20
   - [2.1 Logical architecture](#21-logical-architecture)
   - [2.2 HyperMetro storage](#22-hypermetro-storage)
   - [2.3 HyperMetro write and read I/O](#23-hypermetro-write-and-read-io)
   - [2.4 Network DR switchover](#24-network-dr-switchover)
   - [2.5 Automatic failover](#25-automatic-failover)
   - [2.6 Arbitration policies in quorum server mode](#26-arbitration-policies-in-quorum-server-mode)
   - [2.7 Service flows](#27-service-flows)
3. [3. Operation Process](#3-operation-process) — slides 21–39
   - [3.1 Process and roles](#31-process-and-roles)
   - [3.2 Configuring production ECS DR (NIC name)](#32-configuring-production-ecs-dr-nic-name)
   - [3.3 DR ECS and service instances](#33-dr-ecs-and-service-instances)
   - [3.4 Fault recovery policy](#34-fault-recovery-policy)
   - [3.5 DR management operations](#35-dr-management-operations)
   - [3.6 Managing instances](#36-managing-instances)
4. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet) · [Acronyms](#acronyms)

---

## 1. CSHA Overview

### 1.1 Definition and scenarios
###### Slides 2–6

> [!IMPORTANT]
> **Definition**
>
> **Cloud Server High Availability (CSHA)** provides **HA protection for ECSs across intra-city data centers** (two AZs of one region). When a disaster occurs in the production center, services on the protected ECSs are **automatically or manually** switched to the DR center.

Five features (slide 5): **active-active storage · management DR · data consistency · transparent to applications · automatic/manual switchover**.

**Scenarios (slide 6)**: a **disaster in the production center** and **planned downtime**. Diagram: Internet → GSLB → EIP1 (production, **Region 1 AZ1, active**) / EIP2 (DR center, **AZ2, standby**) → ELB → WEB/APP/DB ECSs; **CSHA protection synchronizes data** to the DR servers.

> [!TIP]
> **How to remember**
>
> **CSHA = same city, same region, two AZs, ECS only, RPO 0.** (CSDR = two regions.)

> [!example]- Slides 2–6
> ![Cloud Server High Availability-1797224286528.webp](../attachments/Cloud%20Server%20High%20Availability-1797224286528.webp)
> ![Cloud Server High Availability-1797224301249.webp](../attachments/Cloud%20Server%20High%20Availability-1797224301249.webp)
> ![Cloud Server High Availability-1797224307213.webp](../attachments/Cloud%20Server%20High%20Availability-1797224307213.webp)
> ![Cloud Server High Availability-1797224313044.webp](../attachments/Cloud%20Server%20High%20Availability-1797224313044.webp)
> ![Cloud Server High Availability-1797224318991.webp](../attachments/Cloud%20Server%20High%20Availability-1797224318991.webp)

---

### 1.2 Constraints
###### Slide 7

- Protects **ECSs, not the applications** on them.
- EVS disks of ECSs in **one CSHA instance** must be from the **same storage**.
- ECSs that share a **shared disk** must be in the **same CSHA instance**.
- Production ECS and DR ECS must be in the **same project**.
- For **hot migration**, compute nodes must meet the *Migrating a VM* restrictions.
- **No partial-disk protection**: all EVS disks of an ECS are protected; a **newly attached disk must be protected manually**.
- Huawei **distributed block storage** active-active: if a node of the replication cluster fails, the CSHA-protected ECS **in the same AZ** cannot be accessed.
- **Automatic failover only on a site-level fault**: the controller node, **all** compute nodes **and** active-active storage replication are all faulty. A service network fault or a fault of **some** compute nodes does **not** trigger failover (the service may be interrupted).
- **CSHA ↛ CSHA+CSDR** and **CSHA+CSDR ↛ CSHA**: the protection type **cannot be changed**.

> [!example]- Slide 7
> ![Cloud Server High Availability-1797224337218.webp](../attachments/Cloud%20Server%20High%20Availability-1797224337218.webp)

---

### 1.3 Related services and key metrics
###### Slides 8–9

| Service | Role |
|---|---|
| **ECS** | Apply for and create the **production and DR ECSs** |
| **EVS** | Provides EVS disks for production and DR ECSs (CSHA creates DR EVS disks and configures active-active storage) |

| Metric | Value |
|---|---|
| **RPO** | **0** |
| Max **ECSs per CSHA instance** | **64** (= max pairs in a storage consistency group) |
| Max **EVS disks per instance** | **256** (same reason) |
| Max **service instances per system** | **512** |

> [!TIP]
> **How to remember**
>
> **64 · 256 · 512**: each number doubles twice.

> [!example]- Slides 8–9
> ![Cloud Server High Availability-1797224344843.webp](../attachments/Cloud%20Server%20High%20Availability-1797224344843.webp)
> ![Cloud Server High Availability-1797224351088.webp](../attachments/Cloud%20Server%20High%20Availability-1797224351088.webp)

---

## 2. Technical Details

### 2.1 Logical architecture
###### Slides 10–11

Layers between **Region1.AZ1** and **Region1.AZ2**: network layer (cross-site switchover of access traffic) · cloud DR service layer (**Layer 2** communication, cross-AZ HA of Global + Region management) · **FusionSphere OpenStack cross-AZ** · compute layer (**cross-site ECS switchover**) · storage layer (**zero data loss by HyperMetro**). An **arbitration site** watches all of them.

| Component | Function | Deployment |
|---|---|---|
| **CSHA storage arbitration service** | Provides **HyperMetro arbitration** for the storage arrays when they **split** | PMs or **FusionCompute VMs** at the Region layer **and at the third site** |
| **Cross-AZ HA arbitration service for management components** | Detects faults at the sites with management and other cross-AZ components | PMs or FusionCompute VMs at the Region layer and the third site |
| **CSHA Console** | Service console | **ManageOne static server** |
| **OceanStor BCManager eReplication** | The **CSHA server**: receives requests from the console | **2 VMs at the Global layer** |
| **Storage** | Provides **HyperMetro LUNs** and mounts them to production or DR ECSs | **In an AZ** |

> [!example]- Slides 10–11
> ![Cloud Server High Availability-1797224358629.webp](../attachments/Cloud%20Server%20High%20Availability-1797224358629.webp)
> ![Cloud Server High Availability-1797224369303.webp](../attachments/Cloud%20Server%20High%20Availability-1797224369303.webp)

---

### 2.2 HyperMetro storage
###### Slide 12

- Apps and DBs run on VMs in the primary cloud DC (**AZ1**). I/Os from the DBs go to **two storage devices** (AZ1 and AZ2) at the same time, then return to the VMs: **real-time data mirroring**.
- Protected objects (system + data disks) are grouped in a **consistency group**.
- Normally **both the production and DR LUNs are attached to the production ECS**. The **DR ECS has no volume**, so it **cannot be started**.

> [!example]- Slide 12
> ![Cloud Server High Availability-1797224376259.webp](../attachments/Cloud%20Server%20High%20Availability-1797224376259.webp)

---

### 2.3 HyperMetro write and read I/O
###### Slides 13–14

**Write I/O (slide 13)**

1. The host sends a write I/O to the **HyperMetro I/O processing module**.
2. The local storage takes the **local optimistic lock** and records a **log** (address only, no data).
3. The module writes data to the **caches of both local and remote** LUNs **concurrently**; the remote side also takes its optimistic lock (3.1, 3.2).
4. Both caches return the result.
5. Result:
   - **Both succeed** → the log is **deleted**.
   - **One fails** → the log becomes a **DCL** (data change log, records the difference between local and remote LUNs); the **pair is split**, status **To be synchronized**; I/Os go only to the side that succeeded; the failed side stops serving the host. In the background the **DCL resynchronizes** the data, then HyperMetro resumes.
6. The module returns **success** to the host.

**Read I/O (slide 14)**: the host reads through the module from the **local** storage; if the local storage is not working, the module reads from the **remote** storage and returns the data.

> [!TIP]
> **How to remember**
>
> Write = **lock → log → write both → delete log** (or **log → DCL → split → resync**). Read = **local first, remote if local fails**.

> [!example]- Slides 13–14
> ![Cloud Server High Availability-1797224383979.webp](../attachments/Cloud%20Server%20High%20Availability-1797224383979.webp)
> ![Cloud Server High Availability-1797224390719.webp](../attachments/Cloud%20Server%20High%20Availability-1797224390719.webp)

---

### 2.4 Network DR switchover
###### Slide 15

- Uses the **network active/standby egress** solution.
- The production and DR egresses are **active/standby** to the same external network. **Priority-based routing**: high-priority route to the production center, low-priority to the DR center; if production is unreachable, packets go to DR automatically.
- Production and DR sites use the **same VPC across two AZs** (VPC1, Subnet1).
- Production and DR ECS NICs are in the same VPC. On a site fault the **NIC of the production ECS is migrated to the DR ECS**, which gets the **same private and public IP**. Clients keep using the **same IP** after switchover.

> [!example]- Slide 15
> ![Cloud Server High Availability-1797224397960.webp](../attachments/Cloud%20Server%20High%20Availability-1797224397960.webp)

---

### 2.5 Automatic failover
###### Slide 16

Primary DC and secondary DC each have a **Quorum Monitor**, **BCManager eReplication** (active / standby), FusionSphere OpenStack management node, compute nodes (KVM) and storage. A **Quorum Server** in a **third DC** connects to both over Layer 3. Heartbeats: **Quorum Monitor heartbeat** and **HA heartbeat**.

1. eReplication monitors the **arbitration status** of the sites in real time. If **all arbitration services at a site** fail, it checks the whole site.
2. It checks the **storage replication link** of every CSHA instance and **all compute nodes in the AZ**. **All faulty** → whole site faulty → **automatic failover**. Otherwise → **partial fault**, **no automatic failover**.

In a partial fault you can **manually** switch service VMs to the DR site.

> [!example]- Slide 16
> ![Cloud Server High Availability-1797224406313.webp](../attachments/Cloud%20Server%20High%20Availability-1797224406313.webp)

---

### 2.6 Arbitration policies in quorum server mode
###### Slides 17–18

| # | What fails | Pair status | Result |
|---|---|---|---|
| 1 | **Quorum server** | Normal | Both LUNs keep serving; HyperMetro switches to **static priority mode** |
| 2 | Link **DC A ↔ quorum** | Normal | Both keep serving; switches to **static priority mode** |
| 3 | **DC A storage** | To be synchronized | **DC A stops**, **DC B** keeps serving |
| 4 | **HyperMetro link A ↔ B** | To be synchronized | The **preferred site** (e.g. DC A) keeps serving, the other stops |
| 5 | **Quorum + DC A** at once | To be synchronized | **Both stop**; **force start** the pair to serve from DC B |
| 6 | **A ↔ quorum link + A ↔ B link** at once | To be synchronized | **DC A stops**, DC B keeps serving |
| 7 | **B ↔ quorum link + DC A** at once | To be synchronized | **Both stop**; force start to serve from DC B |
| 8 | **Quorum + A ↔ B link** at once | To be synchronized | **Both stop**; force start DC A **or** B |
| 9 | **Both links to quorum** | Normal | Both keep serving |

> [!TIP]
> **How to remember**
>
> **One failure** → service continues. **Two failures at once** that leave a site without both the quorum and its peer → **both stop** and you **force start**. If the quorum is lost first, HyperMetro falls back to **static priority** (the preferred site wins).

> [!example]- Slides 17–18
> ![Cloud Server High Availability-1797224413442.webp](../attachments/Cloud%20Server%20High%20Availability-1797224413442.webp)
> ![Cloud Server High Availability-1797224419858.webp](../attachments/Cloud%20Server%20High%20Availability-1797224419858.webp)

---

### 2.7 Service flows
###### Slides 19–20

**Applying for CSHA (slide 19)**: CSHA Console → **eReplication** (1) → resource pool: **Nova** (2, VM pools in AZ1 and AZ2), **Cinder** (3) and **DRExtend** (4) → block storage pools in AZ1 and AZ2, linked by **HyperMetro** (data plane).

**Fault recovery (slide 20)**: ManageOne / CSHA Console → **eReplication** → **Nova, Cinder, Neutron, DRExtend** (steps 1–7): the network (Neutron, NIC migration), storage (DRExtend/Cinder) and VMs (Nova) are switched to AZ2; **HyperMetro** (8) keeps the data.

> [!NOTE]
> The slides show only numbered arrows. The text above is a reading of the diagrams.

> [!example]- Slides 19–20
> ![Cloud Server High Availability-1797224428626.webp](../attachments/Cloud%20Server%20High%20Availability-1797224428626.webp)
> ![Cloud Server High Availability-1797224436331.webp](../attachments/Cloud%20Server%20High%20Availability-1797224436331.webp)

---

## 3. Operation Process

### 3.1 Process and roles
###### Slides 21–22

**Start → Preparation → Configuring production ECS DR → Applying for a DR ECS → Creation (CSHA instance / CSHA+CSDR instance) → Usage (restoration policy, optional DR operations) → Management (instances, protected ECSs, background tasks) → End.**

| Step | Description | Portal / role |
|---|---|---|
| **Configure production ECS DR** | Linux ECS with the same IP on production and DR: **bind the NIC name to the PCI slot** so the IP and NIC name stay the same after migration | **ManageOne Operation Portal** (Tenant Portal in B2B): **VDC admin, VDC operator** |
| **Apply for a DR ECS** | Create DR ECSs for later CSHA use | same |
| **Apply for CSHA** | HA instance for specific ECSs: fast recovery in the DR center | same |
| **Apply for CSHA+CSDR** | Auto/manual switch to the **intra-city** center with zero loss; if both fail, **manual** recovery in the **remote** center | same |
| **Usage** | Restoration policy; DR admin runs **planned migration, hot migration, fault recovery, reprotection** | **ManageOne Maintenance Portal: DR administrator** (or VDC admin/operator after the DR admin grants permission) |
| **Management** | Update, view, modify, delete instances; add ECSs/EVS disks, cancel protection; view tasks and deletion failures | Operation Portal: VDC admin, VDC operator |

> [!example]- Slides 21–22
> ![Cloud Server High Availability-1797224442606.webp](../attachments/Cloud%20Server%20High%20Availability-1797224442606.webp)
> ![Cloud Server High Availability-1797224450819.webp](../attachments/Cloud%20Server%20High%20Availability-1797224450819.webp)

---

### 3.2 Configuring production ECS DR (NIC name)
###### Slide 23

Problem: after migration or fault recovery, Linux may give the NIC with the same IP a **different name** on the DR ECS, and services bound to the NIC name fail. Fix: **bind the NIC name to the PCI slot number**.

1. Query the PCI slot: `udevadm info /sys/class/net/eth0 | grep ID_PATH` → `ID_PATH=pci-0000:04:03.0`
2. Edit the udev rule in `/etc/udev/rules.d/` (e.g. `70-persistent-ipoib.rules`):
   `SUBSYSTEM=="net", ACTION=="add", DRIVERS=="virtio-pci", KERNELS=="0000:04:03.0", KERNEL=="eth*", NAME="eth0"`
3. In `/etc/sysconfig/network-scripts/ifcfg-eth0` **delete the NAME** parameter.
4. Delete the other `ifcfg-ethX` files in `network-scripts`.

> [!example]- Slide 23
> ![Cloud Server High Availability-1797224457218.webp](../attachments/Cloud%20Server%20High%20Availability-1797224457218.webp)

---

### 3.3 DR ECS and service instances
###### Slides 24–26

**DR ECS requirements (slide 24)**: AZ = **DR AZ** · **same CPU architecture and vendor** · **Same Storage = Yes** · DR ECS **stopped** (Initial Status = Stopped) · **only one system disk** · same **image disk device type** · **same specifications** · system disk **boots the same way**.

**CSHA instance prerequisites (slide 25)**, in addition:
- Production ECS **running or stopped**, DR ECS **stopped**; neither deleted/expired nor used by another instance.
- DR ECS has **one system disk or no disk**.
- A **VDC administrator or VDC operator** account.
- Volumes of all production ECSs in one instance from the **same storage device**.
- **AZ Mapping, Volume Type Mapping and Region** configured in **eReplication**.
- If **Network Adapter Switchover** is disabled and the ECS runs **Ubuntu**, the NIC config file **must not contain a MAC address**.

**CSHA+CSDR instance (slide 26)**: uses **3 quotas** (1 CSHA + 1 CSDR for the production region + 1 CSDR for the DR region). Production ECSs running or stopped, **DR ECSs at both sites stopped**. DR ECS at the production site: one system disk or none; at the DR site: **exactly one system disk**. Topology: **csha01 ↔ csha02 (CSHA)**, both → **csdr01 (CSDR)**.

> [!example]- Slides 24–26
> ![Cloud Server High Availability-1797224464720.webp](../attachments/Cloud%20Server%20High%20Availability-1797224464720.webp)
> ![Cloud Server High Availability-1797224471407.webp](../attachments/Cloud%20Server%20High%20Availability-1797224471407.webp)
> ![Cloud Server High Availability-1797224478509.webp](../attachments/Cloud%20Server%20High%20Availability-1797224478509.webp)

---

### 3.4 Fault recovery policy
###### Slide 27

| Setting | Range | Default |
|---|---|---|
| **Instance startup priority** | **1–5** | **3** |
| **ECS startup priority** | **1–10** | **1** |

- **Smaller value = higher priority.**
- Instances with the same priority start **at the same time**; inside a batch, ECSs with the same priority start together.
- You can also set a **start waiting time** per ECS, so it starts only after the ECSs it depends on.

> [!example]- Slide 27
> ![Cloud Server High Availability-1797224484321.webp](../attachments/Cloud%20Server%20High%20Availability-1797224484321.webp)

---

### 3.5 DR management operations
###### Slides 28–32

The **DR administrator** runs DR operations on the **eReplication GUI**. A VDC admin/operator must **ask the DR admin for permission** to do them on the console. The EVS disk type of production/DR BMS must match the configured **volume type mapping**.

| Operation | When | Notes |
|---|---|---|
| **Planned migration** (29) | Planned event (routine O&M) | Status becomes **Planned migration paused** → check data → **Run** → **reprotection** (DR data overwrites production). After migration you **cannot add/remove protected objects** |
| **Live (hot) migration** (30) | Move A → B with **zero interruption** | Based on **memory copy**: do it **off-peak**. Preconditions: NIC switch enabled, only ECSs, **no shared volume**, **no snapshots**, VMs **running**, instance in **normal protection**. If it fails → planned migration for the rest (not allowed if all VMs already migrated) |
| **Fault recovery** (31) | Disaster/fault in production | **Automatic** only if at the ECS's site **all management nodes**, **all compute nodes** and the **service storage** (or its links to storage and quorum at the peer site) are faulty. Otherwise **manual**. Uses the **latest data at the DR site**. Not during **initial synchronization**. Do not detach/attach volumes before reprotection |
| **Reprotection** (32) | After fault recovery | Restores replication **DR → production**; the old DR center becomes the **new production center**. Then **clear residual LUN info** on hosts in the old production center. Custom policies are **not saved** |

> [!TIP]
> **How to remember**
>
> **Planned** = scheduled, short stop. **Hot** = no stop, memory copy. **Fault recovery** = after disaster. **Reprotection** = reverse the replication afterwards.

> [!example]- Slides 28–32
> ![Cloud Server High Availability-1797224490261.webp](../attachments/Cloud%20Server%20High%20Availability-1797224490261.webp)
> ![Cloud Server High Availability-1797224497260.webp](../attachments/Cloud%20Server%20High%20Availability-1797224497260.webp)
> ![Cloud Server High Availability-1797224503122.webp](../attachments/Cloud%20Server%20High%20Availability-1797224503122.webp)
> ![Cloud Server High Availability-1797224509925.webp](../attachments/Cloud%20Server%20High%20Availability-1797224509925.webp)
> ![Cloud Server High Availability-1797224515799.webp](../attachments/Cloud%20Server%20High%20Availability-1797224515799.webp)

---

### 3.6 Managing instances
###### Slides 33–39

**Execution records and updates (33)**: view DR execution records (reprotection, fault recovery, planned migration with times). When an EVS disk on the production ECS changes, the link between production and DR ECS turns **from green to yellow**; **update** the instance (it is **locked** during the update).

**Instance statuses (34)**: Normal · Locked · Deleting · Deletion failed · Planned migration in progress / failed / **paused** · Hot migration in progress / failed · Fault recovery in progress / completed / failed · Reprotection in progress / failed · Maintenance in progress.

**Replication statuses (34)**

| Status | Meaning |
|---|---|
| **Synchronizing** | Active-active EVS disks are syncing |
| **Normal** | Sync complete |
| **Inactivated** | Sync **suspended** |
| **Faulty** | Sync **failed** |
| **Disconnect** | Sync **interrupted** |

**Modify / delete (35)**: modify name and description. Deleting an instance **does not delete the DR ECS**. In statuses Normal, Deletion failed, Maintenance, Planned/Hot migration failed, Fault recovery failed, Reprotection failed → **DR EVS disks are deleted**. Status **Fault recovery completed** → deletion **fails**.

**Adding ECSs and EVS disks (36–37)**

- Adding an ECS **pre-occupies quotas**. Max **64 ECSs** per instance. All EVS disks of the ECS are protected by default.
- Cannot add: ECSs not **Normal/Stopped**, **already protected**, **booted from local disks**, with a **shared or SCSI disk** (unless that function is enabled).
- Add EVS disks when the link is **yellow**, only at the **original production end**. Max **60 EVS disks per operation** (else in batches).

**Canceling protection (38–39)**

- **CSHA**: cancel ECS or EVS protection only at the **original production end**.
- **CSHA+CSDR**: allowed at the original production end, after **planned migration between regions**, after **reprotection between regions**. **Not allowed** after planned migration **in a region**, after fault recovery/reprotection **in a region**, after **hot migration**.
- EVS protection can be canceled when the link is **yellow and the disk is detached**; max **60** per operation.

> [!example]- Slides 33–39
> ![Cloud Server High Availability-1797224524245.webp](../attachments/Cloud%20Server%20High%20Availability-1797224524245.webp)
> ![Cloud Server High Availability-1797224530363.webp](../attachments/Cloud%20Server%20High%20Availability-1797224530363.webp)
> ![Cloud Server High Availability-1797224536659.webp](../attachments/Cloud%20Server%20High%20Availability-1797224536659.webp)
> ![Cloud Server High Availability-1797224547817.webp](../attachments/Cloud%20Server%20High%20Availability-1797224547817.webp)
> ![Cloud Server High Availability-1797224555093.webp](../attachments/Cloud%20Server%20High%20Availability-1797224555093.webp)
> ![Cloud Server High Availability-1797224601085.webp](../attachments/Cloud%20Server%20High%20Availability-1797224601085.webp)
> ![Cloud Server High Availability-1797224612091.webp](../attachments/Cloud%20Server%20High%20Availability-1797224612091.webp)

---

## Quiz

> [!question]- 1. (True or false) CSHA can provide DR capabilities for BMSs in different AZs of the same region. (slide 40)
> **False.** CSHA protects **ECSs** only. For BMSs use **VHA** (and VHA + CSDR).

> [!question]- 2. (Multiple answer) Which statements about the CSHA fault recovery policy are true? A. Instance startup priority 1–5, default 3 · B. ECS startup priority 1–10, default 1 · C. A smaller value means a higher priority · D. Instances with the same priority start at the same time (slide 41)
> **A, B, C, D**: all are true.

> [!question]- 3. What are the RPO and the limits of a CSHA instance?
> **RPO = 0.** Up to **64 ECSs** and **256 EVS disks** per instance, **512 instances** per system.

> [!question]- 4. When does CSHA fail over automatically?
> Only on a **site-level fault**: the controller/management nodes, **all** compute nodes **and** the active-active storage replication are faulty. Partial faults need a **manual** switch.

> [!question]- 5. Why can the DR ECS not be started in normal operation?
> Both HyperMetro LUNs are attached to the **production ECS**; the DR ECS has **no volume**.

> [!question]- 6. What happens if a write to one storage system fails in HyperMetro?
> The log turns into a **DCL**, the pair is **split** (status **To be synchronized**), I/O continues on the healthy side, and the DCL is used to **resynchronize** later.

> [!question]- 7. How does a client keep the same IP after a CSHA switchover?
> Same **VPC across two AZs**, **NIC migration** from the production ECS to the DR ECS, and **priority-based routing** on active/standby egresses.

> [!question]- 8. The quorum server fails, everything else works. What happens?
> Both DCs continue; HyperMetro switches to **static priority mode**.

> [!question]- 9. The HyperMetro link between DC A and DC B breaks. Which site keeps serving?
> The **preferred site**; the other stops.

> [!question]- 10. Where is BCManager eReplication deployed, and where is the CSHA Console?
> eReplication: **2 VMs at the Global layer**. Console: the **ManageOne static server**.

> [!question]- 11. Why bind the Linux NIC name to the PCI slot?
> So the NIC with the same IP keeps the **same name** on the DR ECS; otherwise services bound to the NIC name fail after migration.

> [!question]- 12. How many quotas does a CSHA+CSDR instance use?
> **Three**: 1 CSHA + 1 CSDR (production region) + 1 CSDR (DR region).

> [!question]- 13. Planned migration vs hot migration?
> Planned: scheduled event, short stop, ends in **Planned migration paused** then reprotection. Hot: **zero interruption**, based on **memory copy**, best **off-peak**.

> [!question]- 14. What does reprotection do?
> Restores replication **from the DR center back to production**; the old DR center becomes the new production center.

> [!question]- 15. Can you change a CSHA instance to CSHA+CSDR?
> **No**, and not the other way round either.

> [!question]- 16. What do the replication statuses Inactivated, Faulty and Disconnect mean?
> **Inactivated**: sync suspended. **Faulty**: sync failed. **Disconnect**: sync interrupted.

---

## Exam Cheat Sheet

> [!SUCCESS]
> **Key points**
>
> - **CSHA** = HA for **ECS only**, **2 AZs in one region** (intra-city), **RPO 0**, auto or manual switchover. Not for BMS (→ VHA).
> - Limits: **64 ECS / 256 EVS per instance, 512 instances per system**. Same storage, same project, shared-disk ECSs together, no partial-disk protection.
> - Auto failover only on **whole-site** fault (management + all compute + storage replication). Partial fault → **manual**.
> - Architecture: **arbitration site** (storage arbitration + management HA arbitration) · **CSHA Console on ManageOne** · **eReplication 2 VMs Global** · **HyperMetro LUNs** per AZ.
> - HyperMetro write: **optimistic lock → log → dual write → delete log**; on failure **DCL + split ("To be synchronized") + resync**. Read: **local first**.
> - Network: **active/standby egress**, priority routing, **same VPC in 2 AZs**, **NIC migration** keeps IPs.
> - Quorum: **1 failure → continue** (quorum lost → **static priority**); A↔B link lost → **preferred site** wins; double failures → **both stop, force start**.
> - Process: Prepare → **NIC ↔ PCI slot** → DR ECS (stopped, same spec/CPU/storage, 1 system disk) → instance (eReplication **AZ/volume type mapping**) → policy → DR ops → manage.
> - Policy: **instance 1–5 (default 3)**, **ECS 1–10 (default 1)**, smaller = higher.
> - DR ops by **DR admin on eReplication GUI**: **planned migration**, **hot migration** (memory copy, off-peak), **fault recovery**, **reprotection**.
> - Link **green → yellow** when disks change. Max **60 EVS** per add/cancel operation. CSHA+CSDR = **3 quotas**.

---

## Acronyms

| Acronym | Meaning |
|---|---|
| CSHA | Cloud Server High Availability |
| CSDR | Cloud Server Disaster Recovery |
| ECS | Elastic Cloud Server |
| BMS | Bare Metal Server |
| EVS | Elastic Volume Service |
| AZ | Availability Zone |
| LUN | Logical Unit Number |
| DCL | Data Change Log |
| VPC | Virtual Private Cloud |
| NIC | Network Interface Card |
| PCI | Peripheral Component Interconnect |
| KVM | Kernel-based Virtual Machine |
| GSLB | Global Server Load Balancing |
| ELB | Elastic Load Balance |
| EIP | Elastic IP |
| WAN | Wide Area Network |
| SCSI | Small Computer System Interface |
| VDC | Virtual Data Center |
| PM | Physical Machine |
| RPO | Recovery Point Objective |
