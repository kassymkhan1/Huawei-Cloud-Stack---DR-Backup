---
tags: [huawei, cloud, dr, backup, chapter-2, csbs, karbor, ebackup, hcs]
source: "Cloud Server Backup Service"
---

# Chapter 2 — Cloud Server Backup Service (CSBS)

> [!NOTE]
> **Source**
>
> [02 Cloud Server Backup Service](../Presentations/02%20Cloud%20Server%20Backup%20Service.md) (25 slides + cover)
> Numbers below are slide numbers. Each section has a collapsed block with the original slides.

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Explain **what CSBS backs up** (ECS/BMS: config + system and data disks) and list its **functions**
> 2. Match **fault scenarios** to CSBS recovery (attack, misdeletion, bad update, server breakdown, AZ fault, region fault)
> 3. Draw the **logical architecture**: Console → **Karbor** → Nova/Cinder → **eBackup** → backup storage
> 4. Walk through the **backup, restore, intra-region and cross-region replication** flows
> 5. Describe **application backup** (file system, database) and the console steps for a **SQL Server** backup
>
> Prerequisite: RPO/RTO and the CSBS/VBS row of the service comparison from [Chapter 1](<Chapter 1.md#51-service-comparison>).

## Contents
1. [1. Functions and Applicable Scenarios](#1-functions-and-applicable-scenarios) — slides 2–7
   - [1.1 What is CSBS](#11-what-is-csbs)
   - [1.2 Functions](#12-functions)
   - [1.3 Applicable scenarios](#13-applicable-scenarios)
2. [2. Logical Architecture and Technical Details](#2-logical-architecture-and-technical-details) — slides 8–15
   - [2.1 Logical architecture](#21-logical-architecture)
   - [2.2 Backup flow](#22-backup-flow)
   - [2.3 Restoration flow](#23-restoration-flow)
   - [2.4 Intra-region replication](#24-intra-region-replication)
   - [2.5 Cross-region replication](#25-cross-region-replication)
   - [2.6 Related services](#26-related-services)
   - [2.7 Application backup technologies](#27-application-backup-technologies)
3. [3. Basic Operations](#3-basic-operations) — slides 16–24
   - [3.1 Accessing CSBS and creating a policy](#31-accessing-csbs-and-creating-a-policy)
   - [3.2 Application backup: SQL Server step by step](#32-application-backup-sql-server-step-by-step)
4. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet) · [Acronyms](#acronyms)

---

## 1. Functions and Applicable Scenarios

### 1.1 What is CSBS
###### Slides 2–5

> [!IMPORTANT]
> **Definition**
>
> **Cloud Server Backup Service (CSBS)** creates backups of the **configuration specifications** and the **data on system and data disks** of **Elastic Cloud Servers (ECSs)** or **Bare Metal Servers (BMSs)**, and restores the service data of ECSs/BMSs from those backups, ensuring data correctness and data and service security.

- CSBS backs up a **whole server** (all its disks together, consistently). For a **single disk** there is VBS ([Chapter 3](<Chapter 3.md>)).

> [!example]- Slides 2–5
> ![Cloud Server Backup Service-1797223558708.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223558708.webp)
> ![Cloud Server Backup Service-1797223566258.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223566258.webp)
> ![Cloud Server Backup Service-1797223573688.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223573688.webp)
> ![Cloud Server Backup Service-1797223580670.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223580670.webp)

---

### 1.2 Functions
###### Slide 6

- **Server and disk backup**
- **Policy-driven** data backup
- **Intelligently associating servers** (servers are associated with a policy automatically)
- **Backup data management**
- **Intra-region and cross-region replication** of backup data
- **Cross-region restoration** to the original region or other regions
- **Restoration** of server data from backups or replicas
- **Creating an ECS** from backups or replicas
- **Task management**

> [!example]- Slide 6
> ![Cloud Server Backup Service-1797223587028.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223587028.webp)

---

### 1.3 Applicable scenarios
###### Slide 7

| Scenario | What CSBS does |
|---|---|
| **Hacker attacks / virus infection** | Restores the server to the **latest backup before the attack** |
| **Data misdeletion** | Restores to the backup point **before the deletion** |
| **Application update errors** | Restores to the backup point **before the update** |
| **Server breakdown** | Restores the disk data saved before the breakdown to **the same or another server** |
| **Local AZ fault** | Restores data **in other AZs** using **replicas** |
| **Local region fault** | Restores data **in other regions** using **replicas**; after the original region is rebuilt, replicas can be restored back to it |

> [!TIP]
> **How to remember**
>
> First 4 rows = **logical faults** (only backup helps, because DR would copy the error too). Last 2 rows = **site faults**, solved by **replicas** (another AZ or another region).

> [!example]- Slide 7
> ![Cloud Server Backup Service-1797223594401.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223594401.webp)

---

## 2. Logical Architecture and Technical Details

### 2.1 Logical architecture
###### Slides 8–9

```
Tenant → CSBS-VBS Console → Karbor ─┬─ Nova
                                    └─ Cinder ─┬─ Cinder Driver  → Production storage
                                               └─ eBackup Driver → eBackup Server&Proxy → Backup storage
```

| Component | Role |
|---|---|
| **CSBS-VBS Console** | One console for **both CSBS and VBS**: tenants create policies, backups, restores |
| **Karbor** | OpenStack **data protection orchestration** service: receives tasks from the console and drives Nova and Cinder |
| **Nova** | OpenStack compute: provides the **server** (ECS) information |
| **Cinder** | OpenStack block storage: manages the **disks (volumes)** |
| **Cinder Driver** | Talks to the **production storage** (e.g. creates snapshots) |
| **eBackup Driver** | Cinder backup driver that hands the job to eBackup |
| **eBackup Server & Proxy** | Huawei **backup software**: reads data from production storage and writes it to backup storage |
| **Production storage** | Where the server disks live |
| **Backup storage** | Where the backup copies are kept (e.g. OBS) |

> [!TIP]
> **How to remember**
>
> **Console → Karbor → Cinder → eBackup → Backup storage.** Karbor is the "conductor", eBackup is the "mover" of the data.

> [!example]- Slides 8–9
> ![Cloud Server Backup Service-1797223603397.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223603397.webp)
> ![Cloud Server Backup Service-1797223610350.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223610350.webp)

---

### 2.2 Backup flow
###### Slide 10

| Step | Control / data flow |
|---|---|
| 1 | Tenant starts a backup on **CSBS-VBS Console** |
| 2 | Console sends the task to **Karbor** |
| 3.1 / 3.2 | Karbor calls **Nova** (server information) and **Cinder** (disks) |
| 4–5 | Cinder → **Cinder Driver** → **production storage** (prepares the disk data, e.g. a snapshot) |
| 6–7 | Cinder → **eBackup Driver** → **eBackup Server&Proxy** |
| 8 | **Data flow**: eBackup reads data from **production storage** |
| 9 | **Data flow**: eBackup writes data to **backup storage** |
| 10 | Result returns through Cinder to Karbor |

> [!NOTE]
> The slide shows only the numbered arrows. The meaning of each step is a reading of the diagram.

> [!example]- Slide 10
> ![Cloud Server Backup Service-1797223616173.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223616173.webp)

---

### 2.3 Restoration flow
###### Slide 11

| Step | Control / data flow |
|---|---|
| 1–2 | Tenant → **Console** → **Karbor** |
| 3.1 / 3.2 | Karbor → **Nova** and **Cinder** |
| 3.2 / 3.3 | Cinder → **eBackup Driver** → **eBackup Server&Proxy** |
| 4 | **Data flow**: eBackup **reads from backup storage** |
| 5 | **Data flow**: eBackup **writes to production storage** |
| 6 | Karbor completes the task |

Restore is the **backup flow in reverse**: data goes **backup storage → eBackup → production storage**.

> [!example]- Slide 11
> ![Cloud Server Backup Service-1797223622535.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223622535.webp)

---

### 2.4 Intra-region replication
###### Slide 12

Replicates backups from **AZ1** to **AZ2** in the same region.

1. A tenant creates a **replication policy** on CSBS-VBS Console.
2. The console delivers the replication task to **Karbor** according to the backup scheduling policy.
3. Karbor calls the **Cinder import API** to import replication records for backup records, forming new backup records.
4. Karbor calls Cinder and the **eBackup driver** to deliver the replication task to the backup server and proxy.
5. **eBackup Server&Proxy reads** backup data from the **local backup storage** (AZ1).
6. **eBackup Server&Proxy writes** it into the **remote backup storage** (AZ2).

> [!example]- Slide 12
> ![Cloud Server Backup Service-1797223630246.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223630246.webp)

---

### 2.5 Cross-region replication
###### Slide 13

Two regions, each with its own **Karbor, Nova, Cinder, eBackup and backup storage**.

| Step | What happens |
|---|---|
| 1–2 | Tenant → **Console**, the task goes to **Karbor in Region 1** |
| 3 | Karbor (Region 1) → Cinder (Region 1) |
| 4 | **Karbor (Region 1) → Karbor (Region 2)** |
| 5–6 | Karbor (Region 2) → Cinder → **eBackup Driver (Region 2)** → eBackup Server&Proxy (Region 2) |
| 7 | eBackup (Region 2) contacts eBackup (Region 1) |
| 8 | **Data flow**: backup storage (R1) → eBackup (R1) → eBackup (R2) → backup storage (R2) |

> [!TIP]
> **How to remember**
>
> Intra-region: **one Karbor**, data goes AZ1 → AZ2. Cross-region: **Karbor talks to Karbor**, then **eBackup talks to eBackup**.

> [!example]- Slide 13
> ![Cloud Server Backup Service-1797223639057.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223639057.webp)

---

### 2.6 Related services
###### Slide 14

| Service | Relation to CSBS |
|---|---|
| **ECS** | Back up data of the **EVS disks** of an ECS, restore to the EVS disks, or **create a new ECS** to retrieve lost data. Backups can be used to **create images** for fast restoration of the running environment |
| **BMS** | Back up data of the **EVS disks** of a BMS and restore it if the original data is lost or corrupted |
| **OBS** | **Stores backups and replicas** |

> [!example]- Slide 14
> ![Cloud Server Backup Service-1797223648190.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223648190.webp)

---

### 2.7 Application backup technologies
###### Slide 15

| Technology | Description |
|---|---|
| **File system backup** | Backup of **unstructured files** on Windows and Linux (**SUSE, Red Hat, Kylin, EulerOS**) |
| **Database backup** | **Hot backup** and recovery of **Oracle RAC, MySQL, SQL Server, Dameng**: online protection of core databases |
| **Self-help push installation of application clients** | The tenant installs the **client assistant** on a host; the host is authenticated by **IAM** and **discovered automatically**. Then the tenant **pushes** the application client install; the system picks the right package and installs and configures it |
| **Self-service backup** | The tenant selects the data source and sets a **backup policy**; the system runs it automatically |
| **Self-service restoration** | The tenant picks a **historical point in time** and restores to the **original host or another host**, **without administrator help**: shorter **RTO** |

> [!example]- Slide 15
> ![Cloud Server Backup Service-1797223655030.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223655030.webp)

---

## 3. Basic Operations

### 3.1 Accessing CSBS and creating a policy
###### Slides 16–18

- **GUI**: log in to **ManageOne Operation Portal** (in B2B scenarios: **ManageOne Tenant Portal**) as a tenant → **Console** → **Cloud Server Backup Service**.
- The **Cloud Backup Console** has **Dashboard, Volume Backup Service, Cloud Server Backup Service**; the CSBS page has tabs **Backups · Policies · Tasks**.
- **Policies → Create**: name, **AZ**, **validity period** (never expires / by day / by date), **server smart association** (configure later / now), **incremental backup policy** (status, backup time…). Details are in the *Cloud Server Backup Service Lab Guide*.

> [!example]- Slides 16–18
> ![Cloud Server Backup Service-1797223662670.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223662670.webp)
> ![Cloud Server Backup Service-1797223669420.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223669420.webp)
> ![Cloud Server Backup Service-1797223675900.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223675900.webp)

---

### 3.2 Application backup: SQL Server step by step
###### Slides 19–24

| Step | What you do |
|---|---|
| **1. Install client assistant** (19) | **Client Resource Management** → download the client assistant package → upload to the ECS → unpack → run **`install.bat`** (enter IP and **activation code**) → **`start.bat`**. When the host is discovered, click **Install** and set the database type to **SQLServer** |
| **2. Apply for space** (20) | **Database Backup → Backups → Apply for Space** (e.g. 1 / 2 / 5 TB or custom) |
| **3. Register the database** (21) | **Databases/Instances → Register Database**: type SQL Server, select the server, registration type (**instance or database**), **Authenticate** → **Test** → status **Authenticated** → select the database → OK |
| **4. Create a policy** (22) | **Policies → Create**: database type SQL Server, **incremental, full and log backup**; advanced: **storage encryption** and **traffic control** |
| **5. Bind the database** (23) | Select the policy → **Bind Database** → choose the SQL Server DB → OK. Wait for the schedule or **back up manually** |
| **6. Restore** (24) | **Backups → Restore**: database, target host, **data file path, log file path**, restored DB name → Next → **overwrite DB with same name**, **custom script** → Finish. Check status on the **Task** tab |

**Authentication modes (slide 21)**

| Mode | Parameters |
|---|---|
| **SQL Server Authentication** | **Username and password** of the instance |
| **Windows Authentication** | No parameters, just click **OK** |

> [!TIP]
> **How to remember**
>
> **Install → Space → Register → Policy → Bind → Restore.**

> [!example]- Slides 19–24
> ![Cloud Server Backup Service-1797223681878.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223681878.webp)
> ![Cloud Server Backup Service-1797223688871.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223688871.webp)
> ![Cloud Server Backup Service-1797223694816.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223694816.webp)
> ![Cloud Server Backup Service-1797223701494.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223701494.webp)
> ![Cloud Server Backup Service-1797223708788.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223708788.webp)
> ![Cloud Server Backup Service-1797223716156.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223716156.webp)

---

## Quiz

> [!question]- 1. (True or false) CSBS cannot create backups for BMSs. (slide 25)
> **False.** CSBS backs up both **ECSs and BMSs** (the EVS disks of a BMS).

> [!question]- 2. What does CSBS back up?
> The **configuration specifications** and the data on the **system and data disks** of an ECS or BMS.

> [!question]- 3. Which OpenStack component orchestrates CSBS tasks?
> **Karbor**. It receives tasks from the CSBS-VBS Console and calls Nova and Cinder.

> [!question]- 4. Which component actually moves the backup data?
> **eBackup Server & Proxy**: it reads from production storage and writes to backup storage (and the reverse on restore).

> [!question]- 5. Data flow of a restore?
> **Backup storage → eBackup Server&Proxy → production storage**.

> [!question]- 6. In cross-region replication, which components talk to each other across regions?
> **Karbor ↔ Karbor** (control) and **eBackup ↔ eBackup** (data).

> [!question]- 7. A virus infected a server. Can CSDR help? Can CSBS help?
> CSDR replicates the infected data as well, so it does not help. **CSBS** restores the server to the **latest backup before the attack**.

> [!question]- 8. The local AZ fails. How does CSBS restore data?
> From **replicas** in another AZ (intra-region replication).

> [!question]- 9. Where are CSBS backups and replicas stored?
> In **OBS** (backup storage).

> [!question]- 10. Which databases does CSBS application backup support?
> **Oracle RAC, MySQL, SQL Server, Dameng** (hot backup).

> [!question]- 11. Which Linux distributions are listed for file system backup?
> **SUSE, Red Hat, Kylin, EulerOS** (plus Windows).

> [!question]- 12. How does self-service restoration shorten RTO?
> The tenant restores a historical point to the original or another host **without administrator intervention**.

> [!question]- 13. Where do you open CSBS in the GUI?
> **ManageOne Operation Portal** (Tenant Portal in B2B) → **Console** → **Cloud Server Backup Service**.

> [!question]- 14. Which backup types can a SQL Server database policy contain?
> **Incremental, full and log** backup.

> [!question]- 15. What are the two SQL Server authentication modes?
> **SQL Server authentication** (username + password) and **Windows authentication** (no parameters).

---

## Exam Cheat Sheet

> [!SUCCESS]
> **Key points**
>
> - **CSBS** = backup of **whole ECS/BMS** (config + system + data disks). Single disk → **VBS**.
> - Functions: server/disk backup · **policy-driven** · smart server association · **intra/cross-region replication** · cross-region restore · restore from backup or replica · **create ECS from backup** · task management.
> - Scenarios: attack/virus, misdeletion, bad update, server breakdown → **restore to point in time**; AZ fault / region fault → **replicas**.
> - Architecture: **CSBS-VBS Console → Karbor → Nova + Cinder → Cinder Driver (production storage) + eBackup Driver → eBackup Server&Proxy → backup storage**.
> - Backup data: production → eBackup → backup storage. Restore: the reverse.
> - Intra-region replication: **AZ1 backup storage → eBackup → AZ2 backup storage**. Cross-region: **Karbor↔Karbor**, **eBackup↔eBackup**.
> - Related: **ECS, BMS** (EVS disks), **OBS** stores backups and replicas.
> - App backup: files (Windows, SUSE/Red Hat/Kylin/EulerOS); DB hot backup (**Oracle RAC, MySQL, SQL Server, Dameng**); **client assistant** + IAM auth; self-service backup and restore.
> - Access: **ManageOne Operation Portal** → Console → CSBS (tabs Backups / Policies / Tasks).
> - SQL Server: **install client → apply space → register DB → policy (incr/full/log) → bind → restore**.

---

## Acronyms

| Acronym | Meaning |
|---|---|
| CSBS | Cloud Server Backup Service |
| VBS | Volume Backup Service |
| ECS | Elastic Cloud Server |
| BMS | Bare Metal Server |
| EVS | Elastic Volume Service (cloud disks) |
| OBS | Object Storage Service |
| AZ | Availability Zone |
| IAM | Identity and Access Management |
| RAC | Real Application Clusters (Oracle) |
| B2B | Business to Business |
| RTO | Recovery Time Objective |
