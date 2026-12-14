---
tags: [huawei, cloud, dr, backup, chapter-3, vbs, evs, karbor, ebackup, hcs]
source: "Volume Backup Service"
---

# Chapter 3 — Volume Backup Service (VBS)

> [!NOTE]
> **Source**
>
> [03 Volume Backup Service](../Presentations/03%20Volume%20Backup%20Service.md) (28 slides + cover)
> Numbers below are slide numbers. Each section has a collapsed block with the original slides.

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Explain **what VBS is** (backup of **EVS disks**) and the key concepts: **full, incremental, replication, copies**
> 2. List VBS **functions, scenarios and benefits**
> 3. Describe the **backup, restore and intra-region replication** flows step by step (with **snapshots**)
> 4. Describe the **physical and logical architecture** and the **deployment rules** of each component (Console, Karbor, eBackup, storage, latency limits)
> 5. Do the **basic operations**: apply for space, create a policy, back up, execute manually, restore, manage
>
> Prerequisite: the CSBS architecture from [Chapter 2](<Chapter 2.md#21-logical-architecture>). VBS uses the **same** Console, Karbor and eBackup.

## Contents
1. [1. Functions and Applicable Scenarios](#1-functions-and-applicable-scenarios) — slides 2–9
   - [1.1 What is VBS](#11-what-is-vbs)
   - [1.2 Key concepts](#12-key-concepts)
   - [1.3 Functions, scenarios and benefits](#13-functions-scenarios-and-benefits)
2. [2. Logical Architecture and Technical Details](#2-logical-architecture-and-technical-details) — slides 10–17
   - [2.1 Backup flow](#21-backup-flow)
   - [2.2 Backup service architecture](#22-backup-service-architecture)
   - [2.3 Logical architecture and components](#23-logical-architecture-and-components)
   - [2.4 Restoration and intra-region replication](#24-restoration-and-intra-region-replication)
   - [2.5 Related services](#25-related-services)
3. [3. Basic Operations](#3-basic-operations) — slides 18–27
   - [3.1 Backup procedure and roles](#31-backup-procedure-and-roles)
   - [3.2 Console operations](#32-console-operations)
4. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet) · [Acronyms](#acronyms)

---

## 1. Functions and Applicable Scenarios

### 1.1 What is VBS
###### Slides 2–5

> [!IMPORTANT]
> **Definition**
>
> **Volume Backup Service (VBS)** creates backups of **Elastic Volume Service (EVS) disks** and uses the backups to **restore EVS disks**, ensuring data security, correctness and service security.

What you can do with a backup (diagram, Region 1 with AZ1 and AZ2):

| From | Action |
|---|---|
| **Backup** (AZ1) | **Create an EVS disk**, restore to the **source or another disk** (same AZ) |
| **Backup** (AZ1) | **Cross-AZ restoration** to another disk / create an EVS disk in AZ2 |
| **Replica** (AZ2, after intra-region replication) | Cross-AZ restoration to the source/another disk in AZ1, create an EVS disk; **restore to another disk** in AZ2 |

> [!TIP]
> **How to remember**
>
> **CSBS = the whole server, VBS = one disk.** Both use the same CSBS-VBS Console.

> [!example]- Slides 2–5
> ![Volume Backup Service-1797223764998.webp](../attachments/Volume%20Backup%20Service-1797223764998.webp)
> ![Volume Backup Service-1797223772165.webp](../attachments/Volume%20Backup%20Service-1797223772165.webp)
> ![Volume Backup Service-1797223779894.webp](../attachments/Volume%20Backup%20Service-1797223779894.webp)
> ![Volume Backup Service-1797223787019.webp](../attachments/Volume%20Backup%20Service-1797223787019.webp)

---

### 1.2 Key concepts
###### Slide 6

| Concept | Description |
|---|---|
| **Backup** | Copying all or part of an application's data from the host's disks or storage to **another storage medium**, to restore it if the original is lost (misoperation, system failure) |
| **Full backup** | Backs up **all** target data |
| **Incremental backup** | Copies only data **changed since the last full or incremental** backup |
| **Replication** | Stores a backup that has not been replicated yet on a **remote storage device in the local or another region**, to improve backup reliability |
| **Copies** | All data sets produced: **backups** (from full and incremental tasks) **and replicas** (from replication tasks) |

> [!example]- Slide 6
> ![Volume Backup Service-1797223794132.webp](../attachments/Volume%20Backup%20Service-1797223794132.webp)

---

### 1.3 Functions, scenarios and benefits
###### Slides 7–9

**Functions (slide 7)**: EVS disk backup · policy-driven backup · backup data management · backup **replication and storage** · EVS disk **restoration** from backups or replicas · EVS disk **creation** from backups or replicas · task management.

**Applicable scenarios (slide 8)**

| Scenario | What VBS does |
|---|---|
| Hacker attacks / virus | Restores EVS disk data to the **latest backup before the attack** |
| Data misdeletion | Restores to the latest backup **before the deletion** |
| Application update errors | Restores to the backup **before the update** |
| Server breakdown | Restores the disk data to **the same or another server** |
| **Server creation** | Use a backup to **register an image** for creating servers |
| **Long-term storage at a remote site** | Backups are replicated to a remote site for a long time; if the local backup **expires or is faulty**, the remote replica is used |
| Local AZ fault | Restores data **in other AZs** from remote replicas |

**Customer benefits (slide 9)**: **full and incremental** backup, **replication** of backups, **one-click** backup and restoration → **easy to use · flexible and efficient · cost-effective**.

> [!TIP]
> **How to remember**
>
> Compared with CSBS, VBS adds two scenarios: **server creation from an image** and **long-term remote storage**. There is **no region-fault** row for VBS (CSBS has it).

> [!example]- Slides 7–9
> ![Volume Backup Service-1797223807852.webp](../attachments/Volume%20Backup%20Service-1797223807852.webp)
> ![Volume Backup Service-1797223856212.webp](../attachments/Volume%20Backup%20Service-1797223856212.webp)
> ![Volume Backup Service-1797223862647.webp](../attachments/Volume%20Backup%20Service-1797223862647.webp)

---

## 2. Logical Architecture and Technical Details

### 2.1 Backup flow
###### Slides 10–11

1. A user accesses **CSBS-VBS Console**.
2. The console delivers the backup task to **Karbor**.
3. Karbor delivers a **snapshot creation command** and a **backup command** to **Cinder**.
4. Cinder delivers the snapshot command to **Cinder Driver**.
5. Cinder Driver creates a **backup snapshot on the production storage**.
6. Cinder delivers the backup command to **eBackup Driver**.
7. eBackup Driver delivers it to the chosen **eBackup Server&Proxy**.
8. eBackup Server&Proxy **mounts the volume snapshot** from production storage to get **full or incremental** data.
9. eBackup Server&Proxy **writes** the data to **backup storage**.
10. After success, Karbor calls the Cinder API to **delete the snapshot of the previous backup** (if it exists).

> [!IMPORTANT]
> **Key idea**
>
> Backup works from a **snapshot**, so the disk stays online. The **latest snapshot is kept** until the next backup: it is the base for finding the changes of the next **incremental** backup.

> [!example]- Slides 10–11
> ![Volume Backup Service-1797223868783.webp](../attachments/Volume%20Backup%20Service-1797223868783.webp)
> ![Volume Backup Service-1797223874713.webp](../attachments/Volume%20Backup%20Service-1797223874713.webp)

---

### 2.2 Backup service architecture
###### Slide 12

Two regions, each with **FusionSphere** and these management nodes (virtualized deployment):

- **ManageOne** (including **CSBS-VBS Console**), common components and basic services
- **CSBS-VBS Karbor**
- **eBackup Manager & Workflow**

Each DC (Region 1: DC1 and DC2; Region 2: DC1) has **eBackup Server&Proxy**, **production storage** and **backup storage**.

| Network | Purpose |
|---|---|
| **Replication private line network** | Replication between DCs/regions |
| **DR and backup IP network** | eBackup ↔ storage over IP |
| **FC SAN** | Storage network inside the DC |

> [!example]- Slide 12
> ![Volume Backup Service-1797223880532.webp](../attachments/Volume%20Backup%20Service-1797223880532.webp)

---

### 2.3 Logical architecture and components
###### Slides 13–14

**Layers of the cloud DC (slide 13)**

| Layer | Component |
|---|---|
| Cloud access network | Cloud external access network |
| Cloud management layer | **ManageOne** (with **CSBS-VBS Console**) |
| Backup management layer | **Karbor** |
| Cloud platform layer | **FusionSphere OpenStack** |
| Virtualization layer | **EVS** disks |
| Storage and backup implementation layer | **Production storage · eBackup Server&Proxy · backup storage** |

**Components and deployment rules (slide 14)**

| Component | Function | Typical deployment |
|---|---|---|
| **CSBS-VBS Console** | Apply for VBS, back up and restore EVS disks | **2 ManageOne tenant nodes** at the **Global** layer |
| **Karbor** | Saves and schedules **backup policies**, provides APIs to the cloud platform | **3 VMs** at the **Region** layer |
| **eBackup Driver** | Communicates with the Cinder driver, eBackup Server&Proxy and FusionSphere OpenStack | On **compute and controller nodes** connected to backend storage |
| **eBackup Server&Proxy** | Works with production and backup storage to run backup/restore | **At least 2 physical machines per AZ**, with **HA**. With **FusionStorage** as production storage: **one set per FusionStorage system**. **VBS and CSBS at the same site can share** eBackup Server&Proxy |
| **Production storage** | Stores production data: **OceanStor V3, V5, Dorado V3, Dorado V6, FusionStorage** | **Same DC** as Server&Proxy, latency **< 2 ms** |
| **Backup storage** | Stores backups: OceanStor V3/V5 NAS, OceanStor 9000 NAS/S3, FusionStorage File/Object, FusionStorage OBS, HCS OBS, Huawei Cloud OBS | Same or different DC. **Level-1**: NAS **≤ 2 ms**, OBS **≤ 20 ms**. **Level-2**: NAS **≤ 2 ms**, OBS **≤ 20 ms** without protocol acceleration (with acceleration a higher limit, partly hidden by the logo on the slide, likely ≤ 200 ms) |

> [!TIP]
> **How to remember**
>
> **Console 2 · Karbor 3 · eBackup ≥ 2 PMs per AZ.** Latency: **2 ms** for production storage and NAS, **20 ms** for OBS.

> [!example]- Slides 13–14
> ![Volume Backup Service-1797223886779.webp](../attachments/Volume%20Backup%20Service-1797223886779.webp)
> ![Volume Backup Service-1797223892614.webp](../attachments/Volume%20Backup%20Service-1797223892614.webp)

---

### 2.4 Restoration and intra-region replication
###### Slides 15–16

**Restoration (slide 15)**

1. The user selects the backup and the **destination volume**: **source volume, another volume, or a new volume**.
2. Console → **Karbor** restoration task.
3. Karbor calls the **Cinder restoration API** and **eBackup Driver**.
4. eBackup Driver → **eBackup Server&Proxy**.
5. eBackup **reads** data from **backup storage**.
6. eBackup **writes** it to the physical storage of the **destination volume**.

**Intra-region replication (slide 16)**: the same 6 steps as for CSBS ([Chapter 2, 2.4](<Chapter 2.md#24-intra-region-replication>)): replication policy → Karbor → **Cinder import API** (new backup records) → eBackup → **read local backup storage (AZ1)** → **write remote backup storage (AZ2)**.

> [!example]- Slides 15–16
> ![Volume Backup Service-1797223899197.webp](../attachments/Volume%20Backup%20Service-1797223899197.webp)
> ![Volume Backup Service-1797223907442.webp](../attachments/Volume%20Backup%20Service-1797223907442.webp)

---

### 2.5 Related services
###### Slide 17

| Service | Relation to VBS |
|---|---|
| **EVS** | VBS **depends on EVS** and backs up EVS disks. Restore to the **source disk**, to **another existing disk**, or **create a new EVS disk** from a backup or replica |
| **OBS** | VBS uses OBS as **backup storage**: backups and replicas are kept in **OBS buckets** |

> [!example]- Slide 17
> ![Volume Backup Service-1797223916951.webp](../attachments/Volume%20Backup%20Service-1797223916951.webp)

---

## 3. Basic Operations

### 3.1 Backup procedure and roles
###### Slides 18–19

| Stage | Tasks | Who |
|---|---|---|
| **Preparation** | Prepare the environment | Operation admin, O&M admin, VDC admin, agent admin |
| **Configuration** | Configure **intra-region replication**, configure **cross-AZ restore** | **O&M administrator** |
| **Creation** | **Apply for backup space**, create a **periodic backup task**, execute a backup policy manually, execute a replication policy manually | VDC admin, VDC operator |
| **Usage** | **Create a disk** from a backup, restore to the **source** EVS disk, restore to **another** EVS disk | VDC admin, VDC operator |
| **Management** | Manage **backups and replicas**, **policies**, **tasks** | VDC admin, VDC operator, O&M admin |

> [!TIP]
> **How to remember**
>
> **Prepare → Configure → Create → Use → Manage** (P-C-C-U-M).

> [!example]- Slides 18–19
> ![Volume Backup Service-1797223925141.webp](../attachments/Volume%20Backup%20Service-1797223925141.webp)
> ![Volume Backup Service-1797223931479.webp](../attachments/Volume%20Backup%20Service-1797223931479.webp)

---

### 3.2 Console operations
###### Slides 20–27

All on **Cloud Backup Console → Volume Backup Service**, tabs **Backups · Policies · Tasks**.

| Operation | Where | Details |
|---|---|---|
| **Apply for backup space** (20) | Backups → **Apply for Space** | Needed on first use or when space is not enough. Space holds **backups and replicas**. You can also **free** spare space for other users. Add 1 / 2 / 5 TB or custom |
| **Create a backup policy** (21) | Policies → **Create** | Name, **AZ**, validity period. **Incremental backup policy**: backup time (interval **≥ 1 hour**), period (day/week/month/year), **retention rule** (by time / **by quantity** 30, 90, 180, 365 / permanently). **Full backup policy**: configure later / now |
| **Create VBS backup** (22) | Backups → **Create VBS Backup** | Select disks. **A policy can be associated with up to 64 EVS disks**; a disk associated with another policy is moved to the new one. **Auto backup** (bind to a policy) and/or **Back up now** (incremental or full) |
| **Execute policy manually** (23) | Policies → **Execute** | Choose **Incremental Backup, Full Backup or Replication** (aperiodic, on demand) |
| **Restore** (24) | Backups → **Create Disk** or **Restore** | Create Disk: new disk with data as of the backup point. Restore: to the **source disk** or **another disk** |
| **View backups/replicas** (25) | Backups → ▸ | Backup details (name, ID, status, AZ, replication status) and disk details |
| **Manage policies** (26) | Policies → ▸ / **More** | View, **edit, delete**, change **status or validity period** |
| **Manage tasks** (27) | **Tasks** | Status of **backup, replication, restoration and deletion** tasks for the **last 30 days** |

> [!example]- Slides 20–27
> ![Volume Backup Service-1797223938064.webp](../attachments/Volume%20Backup%20Service-1797223938064.webp)
> ![Volume Backup Service-1797223943769.webp](../attachments/Volume%20Backup%20Service-1797223943769.webp)
> ![Volume Backup Service-1797223950595.webp](../attachments/Volume%20Backup%20Service-1797223950595.webp)
> ![Volume Backup Service-1797223957263.webp](../attachments/Volume%20Backup%20Service-1797223957263.webp)
> ![Volume Backup Service-1797223966651.webp](../attachments/Volume%20Backup%20Service-1797223966651.webp)
> ![Volume Backup Service-1797223976201.webp](../attachments/Volume%20Backup%20Service-1797223976201.webp)
> ![Volume Backup Service-1797223986917.webp](../attachments/Volume%20Backup%20Service-1797223986917.webp)
> ![Volume Backup Service-1797223993681.webp](../attachments/Volume%20Backup%20Service-1797223993681.webp)

---

## Quiz

> [!question]- 1. (Multiple answer) In VBS, which methods restore a disk using a backup or replica? A. Create a disk using a backup or replica · B. Restore data to another disk · C. Replicate data to a new disk · D. Restore data to the source disk (slide 28)
> **A, B, D.** "Replicating data to a new disk" is not a restore method: replication copies **backups** to remote storage, not to disks.

> [!question]- 2. What does VBS back up, and how is it different from CSBS?
> VBS backs up **individual EVS disks**. CSBS backs up a **whole server** (all its disks and configuration) consistently.

> [!question]- 3. Full vs incremental backup?
> Full copies **all** data. Incremental copies only data **changed since the last full or incremental** backup.

> [!question]- 4. What are "copies" in VBS?
> **Backups** (from full and incremental tasks) **plus replicas** (from replication tasks).

> [!question]- 5. Why does Karbor delete the previous snapshot after a successful backup?
> Only the **latest snapshot** is needed as the base for the next incremental backup; the older one is deleted to free space.

> [!question]- 6. How does eBackup get the data during backup?
> It **mounts the volume snapshot** from production storage and reads full or incremental data.

> [!question]- 7. Where are Karbor and the CSBS-VBS Console deployed?
> Console: **2 ManageOne tenant nodes at the Global layer**. Karbor: **3 VMs at the Region layer**.

> [!question]- 8. Deployment rule for eBackup Server&Proxy?
> **At least 2 physical machines per AZ** with HA; **one set per FusionStorage system**; **can be shared by VBS and CSBS** at the same site.

> [!question]- 9. Latency between production storage and Server&Proxy?
> **Less than 2 ms**, and they must be in the **same DC**.

> [!question]- 10. Latency requirements for level-1 backup storage?
> **NAS ≤ 2 ms**, **OBS ≤ 20 ms**.

> [!question]- 11. Restore destinations for a VBS backup?
> **Source volume, another volume, or a new volume**.

> [!question]- 12. Maximum number of EVS disks per backup policy?
> **64**.

> [!question]- 13. Minimum interval between scheduled backups?
> **1 hour**.

> [!question]- 14. Which policy actions can be executed manually?
> **Incremental backup, full backup, replication**.

> [!question]- 15. How long does the Tasks tab keep task history?
> **30 days** (backup, replication, restoration, deletion tasks).

> [!question]- 16. Who configures intra-region replication and cross-AZ restore?
> The **O&M administrator**.

---

## Exam Cheat Sheet

> [!SUCCESS]
> **Key points**
>
> - **VBS** = backup of **EVS disks**; restore to source/another/new disk; create disks or **images** from backups.
> - Concepts: **full**, **incremental** (since last full or incremental), **replication** (to remote storage in local or another region), **copies** = backups + replicas.
> - Scenarios: attack, misdeletion, bad update, server breakdown, **server creation (image)**, **long-term remote storage**, **local AZ fault**.
> - Benefits: **easy to use · flexible and efficient · cost-effective**; one-click backup and restore.
> - Backup flow: Console → Karbor → Cinder → **Cinder Driver creates snapshot** → **eBackup Driver** → **eBackup mounts snapshot** → writes to backup storage → Karbor **deletes previous snapshot**.
> - Restore: backup storage → eBackup → destination volume. Replication: AZ1 backup storage → AZ2 backup storage.
> - Layers: ManageOne (Console) → **Karbor** → **FusionSphere OpenStack** → EVS → production storage / eBackup / backup storage.
> - Deploy: Console **2 nodes Global** · Karbor **3 VMs Region** · eBackup **≥ 2 PMs per AZ** (HA, shared by VBS and CSBS).
> - Latency: production ↔ eBackup **< 2 ms, same DC** · NAS **≤ 2 ms** · OBS **≤ 20 ms**.
> - Console: **Apply for space → Create policy (interval ≥ 1 h, retention 30/90/180/365) → Create backup (≤ 64 disks per policy) → Execute manually → Restore / Create disk → Tasks (30 days)**.
> - Procedure: **Prepare → Configure (O&M admin) → Create → Use → Manage**.

---

## Acronyms

| Acronym | Meaning |
|---|---|
| VBS | Volume Backup Service |
| EVS | Elastic Volume Service |
| CSBS | Cloud Server Backup Service |
| OBS | Object Storage Service |
| NAS | Network Attached Storage |
| S3 | Simple Storage Service (object storage protocol) |
| FC SAN | Fibre Channel Storage Area Network |
| PM | Physical Machine |
| VM | Virtual Machine |
| HA | High Availability |
| AZ | Availability Zone |
| DC | Data Center |
| VDC | Virtual Data Center |
| O&M | Operations and Maintenance |
| HCS | Huawei Cloud Stack |
