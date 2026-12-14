---
tags: [huawei, cloud, dr, backup, chapter-1, rpo, rto, hbr, hcs]
source: "Huawei Cloud Stack - DR and Backup Overview"
---

# Chapter 1 — DR and Backup Overview

> [!NOTE]
> **Source**
>
> [01 DR and Backup Overview](../Presentations/01%20DR%20and%20Backup%20Overview.md) (14 slides + cover)
> Numbers below are slide numbers. Each section has a collapsed block with the original slides.

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Explain the **difference between backup and disaster recovery (DR)** and why both are needed
> 2. Define **RPO** and **RTO** and place them on a timeline
> 3. Name the three DR tiers: **local HA**, **intra-city DR**, **remote DR**
> 4. Compare the HCS services **CSBS/VBS, VHA, CSHA, CSDR** by scenario, fault type, RPO and RTO
> 5. Describe what **HBR** (HCS Backup Recovery) covers

## Contents
1. [1. Backup vs DR](#1-backup-vs-dr) — slides 2–4
2. [2. Why backup and DR are needed](#2-why-backup-and-dr-are-needed) — slides 5–7
   - [2.1 Necessity of a backup system](#21-necessity-of-a-backup-system)
   - [2.2 Necessity of a DR system](#22-necessity-of-a-dr-system)
   - [2.3 Faults and disasters](#23-faults-and-disasters)
3. [3. RPO and RTO](#3-rpo-and-rto) — slides 8–9
4. [4. DR solution tiers and challenges](#4-dr-solution-tiers-and-challenges) — slides 10–11
5. [5. HCS DR and backup services](#5-hcs-dr-and-backup-services) — slides 12–13
   - [5.1 Service comparison](#51-service-comparison)
   - [5.2 HBR](#52-hbr)
6. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet) · [Acronyms](#acronyms)

---

## 1. Backup vs DR
###### Slides 2–4

The course covers why data centers (DCs) need DR and backup, the reference architectures, the technical implementation and typical cases of cloud DR and backup.

| | **Backup** | **Disaster recovery (DR)** |
|---|---|---|
| What it is | **Copy data** and save it to **another storage medium** | **Design the system architecture** so that **other systems carry the services** when a disaster occurs (DC powered off, server damaged) |
| What it protects | **Data security**: reduces data **loss** risks and losses | **Service continuity**: reduces losses caused by **service interruption** |
| Typical recovery | Manual restore from a copy | Failover to another site/system |

> [!IMPORTANT]
> **Key idea**
>
> Backup protects **data**; DR protects **services**. They **complement each other** (slide 15): DR does not replace backup, because DR replicates a logical error or a virus as well, while a backup keeps old copies.

> [!TIP]
> **How to remember**
>
> **Backup = "save a copy"**, **DR = "keep running somewhere else"**.

> [!example]- Slides 2–4
> ![Huawei Cloud Stack - DR  & Backup Overview-1797223357337.webp](../attachments/Huawei%20Cloud%20Stack%20-%20DR%20%20%26%20Backup%20Overview-1797223357337.webp)
> ![Huawei Cloud Stack - DR  & Backup Overview-1797223365023.webp](../attachments/Huawei%20Cloud%20Stack%20-%20DR%20%20%26%20Backup%20Overview-1797223365023.webp)
> ![Huawei Cloud Stack - DR  & Backup Overview-1797223374247.webp](../attachments/Huawei%20Cloud%20Stack%20-%20DR%20%20%26%20Backup%20Overview-1797223374247.webp)

---

## 2. Why backup and DR are needed

### 2.1 Necessity of a backup system
###### Slide 5

**Downtime loss per hour** by industry (unit: US$10,000; source: Network Computing, Meta Group, Contingency Planning Research):

| Media | Healthcare | Retail | Manufacturing | Telecom | Energy | Financial services |
|---|---|---|---|---|---|---|
| 9 | 63 | 110 | 160 | 200 | 280 | **648** |

**Cost of rebuilding 20 GB of data** (Ontrack 2010):

| Data type | Time to rebuild | Cost |
|---|---|---|
| Sales and marketing | 19 days | $17,000 |
| Finance | 21 days | $19,000 |
| Project | 42 days | $98,000 |

- **Risks of data loss**: human errors · software and hardware faults · viruses and hacker attacks · natural disasters.
- **Legal requirements on data protection**: China **Cybersecurity Law**, EU **GDPR**.

> [!example]- Slide 5
> ![Huawei Cloud Stack - DR  & Backup Overview-1797223381841.webp](../attachments/Huawei%20Cloud%20Stack%20-%20DR%20%20%26%20Backup%20Overview-1797223381841.webp)

---

### 2.2 Necessity of a DR system
###### Slide 6

- **IDC**: among companies hit by disasters in the decade before 2000, **55% collapsed** at once, **29% collapsed within 2 years** due to data loss, only **16% survived**.
- **University of Minnesota**: of enterprises hit by disasters **without a DRP** (disaster recovery plan), **over 60%** did not survive **2–3 years** later.

**Financial loss during 1 hour of downtime**:

| Service | Industry | Loss / hour |
|---|---|---|
| Economic service operation | Finance | **6.45 M USD** |
| Credit card authorization | Finance | 2.6 M USD |
| Broadcast services | Media | 150,000 USD |
| Home shopping (TV) | Retail | 113,000 USD |
| Catalog sales | Retail | 90,000 USD |
| Flight bookings | Transport | 90,000 USD |
| E-commerce sales | Media | 69,000 USD |
| ATMs | Finance | 14,500 USD |

> [!TIP]
> **How to remember**
>
> IDC: **55 / 29 / 16**: more than half die immediately, only 1 in 6 survives.

> [!example]- Slide 6
> ![Huawei Cloud Stack - DR  & Backup Overview-1797223390354.webp](../attachments/Huawei%20Cloud%20Stack%20-%20DR%20%20%26%20Backup%20Overview-1797223390354.webp)

---

### 2.3 Faults and disasters
###### Slide 7

Faults are placed on two axes: **incidence per year** (how often) and **loss per disaster** (how bad).

| Group | Examples | Frequency | Loss |
|---|---|---|---|
| **Device faults** | Data corruption, application interruption, disk faults, component faults, network faults | **High** | Low |
| **DC faults** | Power outage, air conditioner faults, network faults, fire | Medium | Medium |
| **Regional disasters** | Fire, terrorism/riot, natural disasters | **Low** | **High** |

Statistics: **97%** are **partial faults** that interrupt enterprises' external services; **3%** are **global failures** that cause data loss or even bankruptcy.

> [!example]- Slide 7
> ![Huawei Cloud Stack - DR  & Backup Overview-1797223397279.webp](../attachments/Huawei%20Cloud%20Stack%20-%20DR%20%20%26%20Backup%20Overview-1797223397279.webp)

---

## 3. RPO and RTO
###### Slides 8–9

Why DR matters: **data centralization increases data loss risks**, **service interruption greatly affects enterprises**, and **backup for DR is required by government policies and regulations**.

| | **RPO: Recovery Point Objective** | **RTO: Recovery Time Objective** |
|---|---|---|
| Meaning | The **point in time** to which the system and data must be recovered after a disaster | The **time duration** within which the system and service must be recovered after a disaster |
| Measures | **How much data** you lose | **How long** the service is down |
| Smaller is better | Shorter RPO → **less data loss** | Smaller RTO → **shorter interruption** |
| On the timeline | From the **last backup completion** to the **disaster** | From the **disaster** to **full restoration** |

```
Past ──── backup done ────── DISASTER ────── fully restored ──── Future
          |←───── RPO ─────→|←────── RTO ──────→|
```

> [!TIP]
> **How to remember**
>
> RP**O** looks **back** (Point = which data **point** you return to), RT**O** looks **forward** (Time = how long until you are back). **RPO = 0** means no data loss, **RTO = 0** means no downtime.

> [!example]- Slides 8–9
> ![Huawei Cloud Stack - DR  & Backup Overview-1797223403936.webp](../attachments/Huawei%20Cloud%20Stack%20-%20DR%20%20%26%20Backup%20Overview-1797223403936.webp)
> ![Huawei Cloud Stack - DR  & Backup Overview-1797223410096.webp](../attachments/Huawei%20Cloud%20Stack%20-%20DR%20%20%26%20Backup%20Overview-1797223410096.webp)

---

## 4. DR solution tiers and challenges
###### Slides 10–11

| Tier | Where | Solutions |
|---|---|---|
| **Local HA** | Local production center | Local high availability solution |
| **Intra-city DR** | Intra-city DR center, **≤ 100 km** | **Active-active** DC solution; **active/standby** DR (RTO > 0) |
| **Remote DR** | Remote DR center, **> 100 km** | **Geo-redundant** DR; **active/standby** DR (RTO > 0) |

**Challenges in building a DR system (slide 11)**

| Figure | Problem | Customer quote |
|---|---|---|
| **1/3** | Enterprises **cannot finish backing up** massive data within the time window | Top-1 carrier: bought **1.2 PB** of backup media in 4 years, some backups still take **> 8 hours** |
| **50% vs 10%** | Data grows **> 50%** per year, data protection budget grows **< 10%** | ISV: minimize **TCO** for backing up **200 TB** |
| **100%** | Enterprises **want to use DR data** | Power-equipment maker: use DR data to build a **low-cost and efficient test environment** |

> [!TIP]
> **How to remember**
>
> **Local → City (≤ 100 km) → Remote (> 100 km)**. Active-active only in the **city** tier, because it needs low latency.

> [!example]- Slides 10–11
> ![Huawei Cloud Stack - DR  & Backup Overview-1797223420480.webp](../attachments/Huawei%20Cloud%20Stack%20-%20DR%20%20%26%20Backup%20Overview-1797223420480.webp)
> ![Huawei Cloud Stack - DR  & Backup Overview-1797223428590.webp](../attachments/Huawei%20Cloud%20Stack%20-%20DR%20%20%26%20Backup%20Overview-1797223428590.webp)

---

## 5. HCS DR and backup services

### 5.1 Service comparison
###### Slide 12

| Item | **CSBS / VBS** (backup) | **VHA** | **CSHA** | **CSDR** |
|---|---|---|---|---|
| **DC requirements** | 1) **Local backup** in one DC; 2) **Remote backup** between DCs (two AZs in one region); 3) **Remote replication**: inter-region data replication | **Active-active** between two storage systems **in one AZ** | **Two AZs within a region**; two intra-city DCs with active-active storage, **RTT < 2 ms** | **Two regions**: synchronous replication RTT **< 2 ms** (intra-city); asynchronous replication RTT **< 100 ms** (intra-city or remote) |
| **Fault scenarios** | Logical fault of the server/application, storage fault, single-AZ fault (remote backup), single-region fault (remote replication) | Fault of a **single storage device** | Fault of a **single storage device or a single AZ** | Fault of a **single region** |
| **Fault recovery** | Tenants **manually restore** data from backups | **Automatic** storage failover | Storage fault: **automatic** failover. AZ fault: **automatic or manual** failover by the admin | **Manual** failover by the administrator |
| **RPO** | **Hours or days** (depends on backup frequency) | **0** (active-active) | **0** (active-active) | Sync: **0**; async: **≥ 10 minutes** |
| **RTO** | **Hours or days** (depends on data volume) | **0** | Storage fault: **0**. AZ fault: automatic failover **≥ 10 min** for 20 VMs; manual failover **within hours** | Admin triggers failover manually, **within hours** |

> [!TIP]
> **How to remember**
>
> Scope grows from left to right: **VHA = storage**, **CSHA = AZ**, **CSDR = region**. Only backup (**CSBS/VBS**) protects against **logical errors**, and it has the worst RPO/RTO (hours/days). Only **CSDR** is always **manual**.

> [!example]- Slide 12
> ![Huawei Cloud Stack - DR  & Backup Overview-1797223435650.webp](../attachments/Huawei%20Cloud%20Stack%20-%20DR%20%20%26%20Backup%20Overview-1797223435650.webp)

---

### 5.2 HBR
###### Slide 13

> [!IMPORTANT]
> **Definition**
>
> **HCS Backup Recovery (HBR)** provides data **backup and restoration** for **VMs, file systems, applications, databases, big data and storage**. HBR and **ManageOne** are managed on the **same GUI**. It suits cloud platform backup, virtualization platform backup, traditional DC backup and cloud-based backup.

Huawei Cloud Stack "All-in-One": **ManageOne · Backup and restoration · Data archiving · Wide compatibility**.

| Layer | Contents |
|---|---|
| **Advanced service backup** | **MRS** big data backup · **DWS** data warehouse backup · **OBS** object storage backup |
| **Basic service backup** | Cloud host · NAS · third-party database · operating system · file backup |
| **Backup storage media** | **OBS** (object storage) · **OceanStor Pacific** (distributed storage) · **OceanStor/Dorado** (centralized storage) |

> [!example]- Slide 13
> ![Huawei Cloud Stack - DR  & Backup Overview-1797223442390.webp](../attachments/Huawei%20Cloud%20Stack%20-%20DR%20%20%26%20Backup%20Overview-1797223442390.webp)

---

## Quiz

> [!question]- 1. (True or false) DR can only replicate data and cannot ensure service continuity. (slide 14)
> **False.** DR is designed so that **other systems take over services** when a disaster occurs: it ensures **service continuity**. Copying data only is what backup does.

> [!question]- 2. What is the main difference between backup and DR?
> Backup copies **data** to another medium and protects against data loss. DR designs the **architecture** so that services keep running on another system and protects against service interruption.

> [!question]- 3. Define RPO and RTO.
> **RPO**: the point in time to which data must be recovered (how much data you can lose). **RTO**: how long it takes to recover the service (how long the outage lasts).

> [!question]- 4. Where is RPO on the timeline, and where is RTO?
> RPO: from the **last completed backup** to the **disaster**. RTO: from the **disaster** to **full restoration**.

> [!question]- 5. Name the three DR tiers and their distances.
> **Local HA** (same DC), **intra-city DR** (**≤ 100 km**: active-active or active/standby), **remote DR** (**> 100 km**: geo-redundant or active/standby).

> [!question]- 6. Which service protects against the failure of a single region, and is its failover automatic?
> **CSDR**. Failover is **manual** (triggered by the administrator), RTO within hours.

> [!question]- 7. Which services give RPO = 0?
> **VHA**, **CSHA** (active-active storage) and **CSDR with synchronous replication**.

> [!question]- 8. What are the RTT requirements for CSHA and CSDR?
> CSHA: **< 2 ms** between the two DCs. CSDR: synchronous **< 2 ms**, asynchronous **< 100 ms**.

> [!question]- 9. What RPO does CSDR asynchronous replication give?
> **≥ 10 minutes**.

> [!question]- 10. What are the three CSBS/VBS deployment options?
> **Local backup** (in one DC), **remote backup** (between two AZs in one region), **remote replication** (between regions).

> [!question]- 11. What is HBR, and which storage media can it back up to?
> **HCS Backup Recovery**: backup and restore for VMs, file systems, applications, databases, big data and storage, managed on the ManageOne GUI. Media: **OBS, OceanStor Pacific, OceanStor/Dorado**.

> [!question]- 12. According to IDC, what share of companies survived a disaster?
> Only **16%** (55% collapsed immediately, 29% within 2 years).

> [!question]- 13. Which group of faults is most frequent, and which causes the highest loss?
> **Device faults** are the most frequent; **regional disasters** cause the highest loss per event.

---

## Exam Cheat Sheet

> [!SUCCESS]
> **Key points**
>
> - **Backup** = copy data to another medium → **data security**. **DR** = architecture where other systems take over → **service continuity**. They complement each other.
> - **RPO** = how much data is lost (backup → disaster). **RTO** = how long the service is down (disaster → restored). Smaller is better.
> - Tiers: **Local HA** → **Intra-city DR ≤ 100 km** (active-active, active/standby) → **Remote DR > 100 km** (geo-redundant, active/standby).
> - **CSBS/VBS**: backup, local / remote (2 AZs) / replication (2 regions), manual restore, RPO/RTO **hours–days**.
> - **VHA**: 2 storage systems in **1 AZ**, active-active, automatic, **RPO = 0, RTO = 0**.
> - **CSHA**: **2 AZs** in a region, RTT **< 2 ms**, RPO = 0; RTO = 0 for storage fault, **≥ 10 min** auto AZ failover (20 VMs), hours if manual.
> - **CSDR**: **2 regions**, sync (**< 2 ms**, RPO 0) or async (**< 100 ms**, RPO **≥ 10 min**), **manual** failover, RTO hours.
> - **HBR**: HCS Backup Recovery, same GUI as **ManageOne**; media **OBS / OceanStor Pacific / OceanStor Dorado**.
> - IDC: **55% / 29% / 16%**. Laws: **Cybersecurity Law (China), GDPR (EU)**.

---

## Acronyms

| Acronym | Meaning |
|---|---|
| DR | Disaster Recovery |
| DC | Data Center |
| DRP | Disaster Recovery Plan |
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |
| RTT | Round-Trip Time |
| HA | High Availability |
| AZ | Availability Zone |
| HCS | Huawei Cloud Stack |
| CSBS | Cloud Server Backup Service |
| VBS | Volume Backup Service |
| VHA | Volume High Availability |
| CSHA | Cloud Server High Availability |
| CSDR | Cloud Server Disaster Recovery |
| HBR | HCS Backup Recovery |
| MRS | MapReduce Service (big data) |
| DWS | Data Warehouse Service |
| OBS | Object Storage Service |
| NAS | Network Attached Storage |
| TCO | Total Cost of Ownership |
| ISV | Independent Software Vendor |
| IDC | International Data Corporation |
| GDPR | General Data Protection Regulation |
