---
tags: [huawei, cloud, dr, backup, chapter-7, reference-architecture, geo-redundant, management-plane, hcs]
source: "DR and Backup Reference Architecture"
---

# Chapter 7 — DR and Backup Reference Architecture

> [!NOTE]
> **Источник**
>
> [07 DR and Backup Reference Architecture](../Presentations/07%20DR%20and%20Backup%20Reference%20Architecture.md) (28 слайдов + обложка)
> Номера ниже — номера слайдов. Под каждым разделом есть свёрнутый блок с картинкой слайда.

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Назвать уровни DR в HCS (**local HA, intra-city, remote, multi-DC, geo-redundant**) и **выбрать эталонную архитектуру** по сценарию, метрикам и модели сервиса
> 2. Описать каждое решение: **local HA, intra-city cloud host DR, intra-city cloud-native active-active, remote cloud host DR, remote application DR, cloud host DR + remote backup, N:1 DR, geo-redundant** (хосты и приложения)
> 3. Объяснить, **кто и что переключает** (автоматически или вручную) в каждом решении
> 4. Описать **DR плоскости управления**: **cross-AZ HA**, **cross-region DR**, **geo-redundant DR** и переход с одного AZ на два
>
> Эта глава собирает вместе сервисы глав 2–6 (см. сравнение в [Chapter 1](<Chapter 1.md#51-сравнение-сервисов>)).

## Содержание
1. [1. Reference Architecture](#1-reference-architecture) — слайды 2–8
   - [1.1 Обзор решений](#11-обзор-решений)
   - [1.2 Выбор архитектуры](#12-выбор-архитектуры)
2. [2. DR and Backup Solutions](#2-dr-and-backup-solutions) — слайды 9–20
   - [2.1 Local HA](#21-local-ha)
   - [2.2 Intra-city cloud host DR](#22-intra-city-cloud-host-dr)
   - [2.3 Intra-city cloud-native application active-active](#23-intra-city-cloud-native-application-active-active)
   - [2.4 Remote cloud host DR](#24-remote-cloud-host-dr)
   - [2.5 Remote application DR](#25-remote-application-dr)
   - [2.6 Cloud host DR + remote backup](#26-cloud-host-dr--remote-backup)
   - [2.7 Cloud host N:1 DR](#27-cloud-host-n1-dr)
   - [2.8 Geo-redundant DR: хосты и приложения](#28-geo-redundant-dr-хосты-и-приложения)
3. [3. Management Plane DR](#3-management-plane-dr) — слайды 21–27
   - [3.1 Cross-AZ HA компонентов управления](#31-cross-az-ha-компонентов-управления)
   - [3.2 Переход с одного AZ на два](#32-переход-с-одного-az-на-два)
   - [3.3 Cross-region DR компонентов управления](#33-cross-region-dr-компонентов-управления)
   - [3.4 Geo-redundant DR компонентов управления](#34-geo-redundant-dr-компонентов-управления)
4. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом) · [Acronyms](#acronyms)

---

## 1. Reference Architecture

### 1.1 Обзор решений
###### Слайды 2–5

Курс разбирает четыре сценария DR (**local HA, intra-city DR, remote DR, multi-center DR**) по трём измерениям — **особенности, архитектура, ограничения** — плюс **DR плоскости управления**.

| Уровень | Расстояние | Решения |
|---|---|---|
| **Local HA** | один DC | **HA ВМ/контейнеров**, **HA хранилища (VHA)**, **backup данных** |
| **Intra-city HA** | **≤ 100 км** | **Active-active/DR приложений** в городе, **DR облачных хостов** в городе, DR big data в городе |
| **Remote DR и backup** | **> 100 км** | Удалённый **DR приложений**, удалённый **DR облачных хостов**, удалённый **backup данных** |
| **Multi-DC DR и backup** | + публичное облако | **Гибридный DR**, **DR и backup между облаками**, совместные решения с партнёрами |
| **Geo-redundant DR** | город + удалённо | **Active-active приложений в городе + удалённый DR** |

> [!example]- Слайды 2–5
> ![DR and Backup Reference Architecture-1797224936324.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224936324.webp)
> ![DR and Backup Reference Architecture-1797224943886.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224943886.webp)
> ![DR and Backup Reference Architecture-1797224952837.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224952837.webp)
> ![DR and Backup Reference Architecture-1797224959640.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224959640.webp)

---

### 1.2 Выбор архитектуры
###### Слайды 6–8

| Эталонная архитектура | Сценарий DR | Метрики | Модель сервиса | Охват | Основные компоненты HCS | Сторонние |
|---|---|---|---|---|---|---|
| **Active-active для stateless-приложений (город)** | 2 DC в городе (**< 100 км, RTT < 2 мс**) + **quorum site** (RTT внешнего доступа **< 50 мс**, арбитраж плоскости управления) | Отказы устройств и DC; RTO/RPO **зависят от приложения** | **Stateless фронтенд + БД**, нужна балансировка | **Cross-AZ** | EIP, ELB, ECS, CCE, APIC/MQ, ServiceStage, DCS, DDM/RDS/GaussDB, MRS, DWS, OBS, SFS, CSBS/VBS | DNS, GSLB |
| **DR для stateless-приложений (между городами)** | 2 DC в пределах **3 000 км**, RTT **< 100 мс** | Устройства, DC, **региональные катастрофы**; зависят от приложения | Stateless + БД | **Cross-region** | EIP, ELB, ECS, CCE, RDS/GaussDB, DCS, MRS, DWS, OBS, CSBS/VBS | DNS |
| **Geo-redundant DR приложений** | 2 DC в городе + quorum + **1 удалённый DC** | Устройства, DC, регион; зависят от приложения | Stateless + БД | Cross-AZ в городе + cross-region | EIP, ELB, ECS, CCE, RDS/GaussDB, CSBS/VBS | DNS, GSLB |
| **CSHA** | **3 DC** в одном городе: 2 DC **< 100 км, RTT < 2 мс** (**< 1 мс**, если защищается БД), **3-й DC = quorum** для автоматического failover управления. Отказ всей площадки → failover ECS | Устройства, DC, плановые остановки. **RPO ≈ 0, RTO: десятки минут** | Веб + приложение + БД **всё на ECS**, у приложения нет своего DR | **Cross-AZ** | EIP, ECS, **CSHA**, ELB, CSBS/VBS | DNS |
| **CSDR** | Active/standby между 2 DC. Sync: **< 100 км, < 2 мс** (< 1 мс для БД). Async (мин. интервал **5 мин**): **< 3 000 км, < 100 мс** | Устройства, DC, регион, плановые остановки. **RPO: минуты** (enterprise-СХД), **RTO: часы** | Всё на ECS | **Cross-region** | EIP, ECS, **CSDR**, ELB, CSDR/VHA+CSDR, CSBS/VBS | DNS |
| **Geo-redundant DR хостов (CSHA+CSDR)** | 2 DC в городе + quorum + 1 удалённый; < 3 000 км, < 100 мс | В городе: **RPO ≈ 0, RTO десятки мин**; удалённо: **RPO ≥ 10 мин, RTO часы** | Всё на ECS | Cross-AZ в городе + cross-region | EIP, ECS, **CSHA+CSDR**, ELB, CSBS/VBS (опц.) | DNS |

> [!TIP]
> **Как запомнить**
>
> DR **уровня приложения** (stateless + БД): RTO/RPO зависят от **приложения**, нужен **GSLB**. DR **уровня облачного хоста** (CSHA/CSDR): для приложений **без своего DR**, метрики даёт **платформа**. Из сторонних всегда **DNS** (+ **GSLB** для active-active).

> [!example]- Слайды 6–8
> ![DR and Backup Reference Architecture-1797224967120.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224967120.webp)
> ![DR and Backup Reference Architecture-1797224973428.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224973428.webp)
> ![DR and Backup Reference Architecture-1797224978853.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224978853.webp)

---

## 2. DR and Backup Solutions

### 2.1 Local HA
###### Слайды 9–10

**Сценарий**: у заказчика **один DC**, нужна HA серверов, EVS-дисков или кластеров приложений при отказе части **физических устройств (серверов, СХД)**. VHA — для финансов, здравоохранения, соцстраха, госсектора.

**Архитектура**: один регион, один AZ. **HyperMetro** между **двумя SAN СХД** + **VHA**; **storage quorum** на плоскости управления облаком. Система на **разных физ. серверах в режиме anti-affinity**, **ELB** на уровне приложений, БД — **active/standby кластер** на ECS/BMS, доступ через **EIP или DNS**. **CSBS/VBS** делают backup ECS/EVS (защита от вирусов и случайного удаления).

| Отказ | Восстановление |
|---|---|
| **Одна СХД** | **VHA** **автоматически** переключается на другую СХД: без потерь и простоя |
| **Падение физ. сервера** | Платформа видит отказ, отдаёт его хранилище другим серверам; **VM HA** перезапускает ВМ на других серверах группы |

> [!example]- Слайды 9–10
> ![DR and Backup Reference Architecture-1797224985818.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224985818.webp)
> ![DR and Backup Reference Architecture-1797224994159.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797224994159.webp)

---

### 2.2 Intra-city cloud host DR
###### Слайд 11

**Архитектура**: **два DC в двух AZ** одного региона (production + DR), связь **Layer 2**. **Сетевые выходы active/standby** между AZ. **Третий DC = quorum site** (арбитраж облачной платформы и СХД), связь **Layer 3** с обоими. Сервисы на ECS под защитой **CSHA**; **ELB** между DC; **EIP 1** во внешнем DNS. Компоненты HCS: EIP, ELB (опц.), ECS, CSBS/VBS (опц.), **CSHA**, арбитраж. Сторонние: DNS (опц.).

Пронумерованные элементы: ① **cross-AZ HA плоскости управления** · ② **active/standby сетевые выходы между площадками** · ③ **ELB cross-AZ HA** · ④ **защита CSHA** (синхронизация данных).

**Failover (всё автоматически)**: 1) переключается **сетевой выход**, **EIP тот же**; 2) **компоненты управления** уходят в DR-центр; 3) CSHA переключает ECS **вручную или автоматически**, **приватные IP и EIP не меняются**.

> [!example]- Слайд 11
> ![DR and Backup Reference Architecture-1797225001822.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225001822.webp)

---

### 2.3 Intra-city cloud-native application active-active
###### Слайды 12–14

| Вариант | Архитектура | Failover при отказе DC 1 |
|---|---|---|
| **(1) Приложения на ECS** (12) | 2 DC в городе (2 AZ, Layer 2) + quorum DC. Приложения **кластером между AZ** (кластеры ServiceStage на ECS, **APIC**, **двусторонняя синхронизация экземпляров CSE**), **ELB**, middleware **DCS+MQS** с cross-AZ HA, репликация **OBS**, **RDS active/standby** между AZ с авто-синхронизацией, доступ через **EIP** | 1) выход переключается, **EIP тот же**; 2) управление уходит в DC 2; 3) слой приложений **stateless, переключать не надо**; **DCS/MQS переключаются сами**; БД — **авто или вручную**; 4) пользователи идут через EIP 1 → выход DR → ELB → приложение → БД в DR |
| **(2) Приложения в контейнерах** (13) | То же, но кластеры на **CCE**; доступ через **VPC-Peering, EIP или Direct Connect**; внешний доступ через **DNS или GSLB** | То же; **GSLB** переводит трафик на DR-площадку |
| **(3) Два региона** (14) | Production в Region 1, DR в Region 2, **Layer 3**. Полная система в каждом регионе, **ELB1/ELB2**, БД **active/standby между регионами** с **односторонней async репликацией**, **DNS/GSLB** балансирует EIP1/EIP2. ① cross-region DR управления ② балансировка между площадками ③ **cross-region DR middleware** ④ репликация БД между регионами ⑤ **active/standby DR (CSDR) для некритичных сервисов** | Управление: **вручную** поменять DNS для порталов ManageOne, **ручное переключение в один клик**. Сервисы: **ручное переключение БД** (поменять IP БД в DR-приложениях); middleware **не переключается**; GSLB → EIP; после восстановления **DRS** обратно синхронизирует инкремент |

> [!TIP]
> **Как запомнить**
>
> **Один регион (2 AZ)** → почти всё **автоматически**. **Два региона** → управление и БД переключаются **вручную**.

> [!example]- Слайды 12–14
> ![DR and Backup Reference Architecture-1797225009207.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225009207.webp)
> ![DR and Backup Reference Architecture-1797225016356.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225016356.webp)
> ![DR and Backup Reference Architecture-1797225022578.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225022578.webp)

---

### 2.4 Remote cloud host DR
###### Слайд 15

**Архитектура**: два DC в **двух регионах**, **Layer 3**. Сервисы в production под защитой **VHA+CSDR**; ELB для кластеров; **EIP 1** во внешнем DNS. ① **cross-region DR компонентов управления** (async репликация) · ② **DR хостов CSDR/VHA+CSDR** (VHA active-active локальное хранилище + канал репликации **DR Star**).

**Failover (вручную)**: 1) поменять внешний DNS для **ManageOne Operation/Maintenance Portal** на DR-центр; 2) переключить управление **в один клик**; 3) **вручную** переключить серверы под CSDR/VHA+CSDR; 4) поменять внешний DNS на **EIP 2**. Опционально: отказ **одной СХД** в production → **VHA** сохраняет работу ECS.

> [!example]- Слайд 15
> ![DR and Backup Reference Architecture-1797225030707.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225030707.webp)

---

### 2.5 Remote application DR
###### Слайд 16

**Архитектура**: два региона, Layer 3, полная система в каждом, ELB, БД **active/standby между регионами** с **односторонней async репликацией** (**DRS**), **EIP 1** в DNS. **Backup** ECS/EVS (вирусы, удаление) и **БД** (логические ошибки). ① cross-region DR управления · ② **cross-region DR middleware** (DCS async, OBS async) · ③ **репликация между регионами на уровне данных**.

**Failover (вручную)**: 1) перевести **БД в DR в режим read/write**; 2) поменять DNS, чтобы домен указывал на **EIP 2**; 3) поменять DNS для порталов ManageOne; 4) переключить управление **в один клик**.

> [!example]- Слайд 16
> ![DR and Backup Reference Architecture-1797225037186.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225037186.webp)

---

### 2.6 Cloud host DR + remote backup
###### Слайд 17

Production в **Region 1**, DR в **Region 2**, опционально **backup-центр в Region 3**. **CSDR** (sync/async) между регионами 1 и 2; **локальный backup CSBS/VBS** в Region 1 и **удалённый backup CSBS/VBS** в Region 3. Если в backup-центре разворачиваются регионы для выдачи сервисов, ими должен управлять **ManageOne** на active и standby площадках.

**Failover (вручную)**: DNS для порталов ManageOne → переключение управления в один клик → переключение серверов под CSDR → DNS на **EIP 2**.

> [!example]- Слайд 17
> ![DR and Backup Reference Architecture-1797225043140.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225043140.webp)

---

### 2.7 Cloud host N:1 DR
###### Слайд 18

Два DC в городе как **основной и резервный production** (**Region 1 и Region 2**) + **удалённый DR-центр (Region 3)**. **Async удалённая репликация CSDR** из обоих production-регионов в Region 3. В каждом production-регионе — **локальный backup**.

| Отказ | Failover |
|---|---|
| **Region 1** | DNS для порталов ManageOne → **в один клик** переключить управление в **городской DR-центр** → переключить серверы в DR-центр → DNS на **EIP1'** |
| **Region 2** | Переключить серверы в DR-центр → DNS на **EIP2'** |

> [!example]- Слайд 18
> ![DR and Backup Reference Architecture-1797225050293.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225050293.webp)

---

### 2.8 Geo-redundant DR: хосты и приложения
###### Слайды 19–20

**Geo-redundant DR облачных хостов (слайд 19)**: **три DC в городе в двух AZ** региона: **production, DR-центр 1, quorum site** (Layer 2 между AZ, выходы active/standby). **DR-центр 2** в **другом регионе**. Экземпляры **CSHA+CSDR**: **CSHA** в DR-центр 1 (HA в городе), **CSDR** в DR-центр 2 (удалённо). ① geo-redundant DR плоскости управления.

| Отказ | Failover |
|---|---|
| **Production-центр** | **Автоматически**: переключение выхода (EIP тот же), управление → DR-центр 1, серверы переключаются (вручную или авто) с **теми же приватными IP** |
| **Оба DC в городе** | **Вручную**: в один клик управление → DR-центр 2, серверы → DR-центр 2, DNS → **EIP 2** |

**Geo-redundant DR приложений (слайд 20)**: три DC в одном городе + один в другом. Задержка **< 1 мс** между DC в городе, **< 100 мс** до удалённого. Для **stateless кластера фронтенда + БД**. Сервисы в production и DR-центре 1 с **cross-AZ HA облачных сервисов**; **geo-redundant DR БД** (**DRS**) в удалённый DR-центр 2.

> [!example]- Слайды 19–20
> ![DR and Backup Reference Architecture-1797225056871.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225056871.webp)
> ![DR and Backup Reference Architecture-1797225063187.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225063187.webp)

---

## 3. Management Plane DR

### 3.1 Cross-AZ HA компонентов управления
###### Слайды 21–23

Защита в пределах города (**cross-AZ внутри региона**) для компонентов управления в зонах **Global и Region**: при катастрофе на production-площадке управление **автоматически** восстанавливается на DR-площадке.

- **Region1.manage_AZ** и **Region1.dr_manage_az**, Layer 2: ManageOne, слой облачного DR, IaaS-сервисы и общие компоненты (ECS, EVS, VPC, LVS, Nginx, NTP, DNS), DR-сервисы (**CSBS, VBS, CSHA**), продвинутые сервисы, **FusionSphere OpenStack cross-AZ HA**.
- Quorum-серверы облачной платформы 1–2 и 3–4 в AZ, **heartbeat**, рекомендовано **< 100 км, RTT < 2 мс**.
- **Третья площадка quorum** (виртуализация FusionCompute): quorum-серверы **ManageOne, облачной платформы (5), APIG, PaaS**.

**Логика арбитража CPAS**

1. **Развёртывание**: виртуализация FusionCompute; quorum-серверы облачной платформы по схеме **2+2+1**; quorum-серверы ManageOne, APIG и продвинутых сервисов разворачиваются одновременно.
2. **Логика**: статус production и DR AZ определяется по **heartbeat**. При отказе машзала или **split-brain** данные синхронизируются через кластер **etcd** quorum-серверов; затем решается, должен ли standby-компонент стать active.
3. **Переключение компонентов**: автоматическое восстановление занимает **около 15 минут**.

| Категория | Поддерживаемые сервисы |
|---|---|
| Базовые | ECS, AS, EVS, VPC, IMS, BMS, APIG, CC, SMN, Cloud DNS, OBS, SFS |
| DR и backup | **CSBS, VBS, CSHA, VHA** |
| Продвинутые | Контейнеры (CCE, SWR, MCP, ASM), PaaS (ROMA Connect, ServiceStage, AOM, LTS, APM, AppCube, BCS), БД (RDS, DRS, GaussDB, DDS, DDM), EI (MRS, DWS), безопасность (HSS, WAF, CBH, SOC, …) |
| Операционные | Заказ, аутентификация, тарификация, квоты |
| O&M | Алармы и логи |

**Режим переключения: автоматический. RTO ≥ 15 мин, RPO = 0.** Влияние: ВМ, уже работающие в другом DC, не страдают; **во время переключения нельзя заказывать сервисы и делать O&M**; после — всё работает из удалённого DC.

> [!example]- Слайды 21–23
> ![DR and Backup Reference Architecture-1797225069618.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225069618.webp)
> ![DR and Backup Reference Architecture-1797225075768.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225075768.webp)
> ![DR and Backup Reference Architecture-1797225081270.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225081270.webp)

---

### 3.2 Переход с одного AZ на два
###### Слайд 24

**Сценарий**: HCS **8.0.3 или новее** в одном машзале нужно перевести **с одного AZ на два**; сначала обновиться до **8.1.1** или новее. Manage_az → Manage_az + **Dr_manage_az** + **площадки арбитража**.

**Процесс**: предпроверка → перестройка сети (сбор информации, планирование сети между AZ) → **установка quorum-узлов** (FusionCompute на третьей площадке, quorum-ВМ) → cross-AZ HA плоскости управления через **HCSD** (OpenStack, облачные сервисы) → **cross-AZ HA ManageOne** через **HCSU** → **расширение AZ** через HCSD (DR AZ, выходы между AZ) → постобработка (удалить лишние ресурсы) → проверка.

**Ключевые ограничения**

1. Только **ManageOne, OpenStack и часть базовых IaaS**. Нельзя: продвинутые сервисы, **VHA, SFS**, безопасность, HiCloud, OCC, eSight.
2. **Нельзя перестроить в geo-redundant DR**: только «без DR → cross-AZ DR» (cross-region → geo-redundant не поддерживается).
3. **Нельзя перестраивать между сегментами сети управления**: только Layer 2 (Internal_Base, External_OM, DMZ_Service, Storage_Data, Provision в одной VLAN/подсети).
4. Только **ManageOne на 12 узлах** (не 15 узлов, не G/R decoupling, не 100 000 ВМ и не расширение 30 000 → 100 000, не отдельный IAM).
5. Во время **перестройки APIG API недоступны около 20 минут**.

> [!example]- Слайд 24
> ![DR and Backup Reference Architecture-1797225087007.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225087007.webp)

---

### 3.3 Cross-region DR компонентов управления
###### Слайды 25–26

Удалённый DR (**два региона**) для компонентов управления **Global-зоны** (не региональных вроде FusionSphere OpenStack). При катастрофе управление восстанавливается в DR-центре.

| Тип компонента | Как защищён |
|---|---|
| **Глобальные компоненты управления** (ManageOne Operation/Maintenance Portal, IAM, консоли базовых IaaS и DR-сервисов, **BCManager eReplication** опц.) | По комплекту **в каждом регионе** (active / standby), **асинхронная удалённая репликация БД**. Если активный регион упал, админ **вручную** восстанавливает и запускает их в standby-регионе. Поддерживаются: ManageOne, eReplication, Console Framework, CloudScope Lite; **CC — нет** |
| **Общие компоненты** (LVS, Nginx, internal DNS) | Разворачиваются **независимо** в каждом регионе, **без репликации** |
| **Региональные компоненты** (FusionSphere OpenStack) | Независимо в каждом регионе, **без cross-region DR**; отказ региона влияет только на него. Региональные сервисы зарегистрированы в обоих Global-узлах, поэтому доступны после переключения Global |

**Режим: ручное переключение в один клик. RTO ≥ 15 мин, RPO < 1 мин.** Поддерживаются: базовые (ECS, IMS, AS, EVS, BMS, VPC, ELB, **CSBS, VBS, CSDR, VHA**, SFS, OBS), продвинутые (контейнеры, PaaS, БД, EI, безопасность, IoT, Workspace), операционные, O&M (инспекция, алармы, логи). После переключения **обновление, развёртывание и расширение** возможны, когда standby-узел стал active.

> [!example]- Слайды 25–26
> ![DR and Backup Reference Architecture-1797225092356.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225092356.webp)
> ![DR and Backup Reference Architecture-1797225100603.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225100603.webp)

---

### 3.4 Geo-redundant DR компонентов управления
###### Слайд 27

**В пределах города** (два AZ региона, зоны Global + Region) **плюс удалённо** (два региона, только Global). Катастрофа в production → автоматическое восстановление в **городском** DR-центре; упали обе городские площадки → восстановление в **удалённом**.

- Активный регион: компоненты управления в **HA между AZ**. Standby-регион: Global-компоненты на **одной площадке**.
- Региональные компоненты (OpenStack, бэкенды региональных сервисов) — свои в каждом регионе, **без cross-region DR**.
- Поддерживаются глобальные компоненты: **ManageOne, BCManager eReplication, online console framework**.
- Ограничения: только сценарий **GR convergence** (не GR decoupling); плоскость управления первого региона между AZ **работает только со Swift, без OBS**; **нет geo-redundant DR для CloudScopeLite и OBS**; после переключения Global **нельзя обновлять, разворачивать и расширять**; остальные ограничения наследуются от cross-AZ HA и cross-region DR.

| DR плоскости управления | Охват | Переключение | RTO | RPO |
|---|---|---|---|---|
| **Cross-AZ HA** | 2 AZ, Global + Region | **Автоматически** | **≥ 15 мин** | **0** |
| **Cross-region DR** | 2 региона, только Global | **Вручную в один клик** | **≥ 15 мин** | **< 1 мин** |
| **Geo-redundant DR** | Оба | Авто в городе, вручную в удалённый | — | — |

> [!example]- Слайд 27
> ![DR and Backup Reference Architecture-1797225107216.webp](../attachments/DR%20and%20Backup%20Reference%20Architecture-1797225107216.webp)

---

## Quiz

> [!question]- 1. (Несколько ответов) Какие DR-решения поддерживает Huawei Cloud Stack? A. VM HA + VHA · B. VHA + CSDR · C. CSHA + CSDR · D. CSDR + CSBS (слайд 28)
> **A, B, C, D.** A = local HA (слайд 10), B = remote cloud host DR (15), C = geo-redundant DR (19), D = cloud host DR + remote backup (17).

> [!question]- 2. Назовите уровни DR в HCS и расстояния.
> **Local HA** (один DC), **intra-city** (**≤ 100 км**), **remote** (**> 100 км**), **multi-DC** (с публичным облаком), **geo-redundant** (active-active в городе + удалённый DR).

> [!question]- 3. В решении local HA что будет при отказе физ. сервера? А СХД?
> Сервер: его хранилище отдаётся другим серверам, **VM HA** перезапускает ВМ. СХД: **VHA** автоматически переключается на другую.

> [!question]- 4. Какие сторонние компоненты нужны для active-active stateless-приложений в городе?
> **DNS и GSLB**.

> [!question]- 5. Какие RPO и RTO даёт эталонная архитектура CSHA?
> **RPO ≈ 0, RTO — десятки минут**.

> [!question]- 6. Что происходит в intra-city cloud host DR при отказе production?
> Переключается сетевой выход (EIP тот же) → управление уходит в DR → CSHA переключает ECS (приватные IP и EIP те же). Всё **автоматически**.

> [!question]- 7. Какой первый ручной шаг в remote application DR?
> **Перевести БД в DR в режим read/write**.

> [!question]- 8. Что делает DRS в active-active решении на два региона после восстановления?
> **Обратно синхронизирует инкрементальные данные** в исходную production-БД.

> [!question]- 9. Опишите решение N:1 DR.
> Два production-региона (основной и резервный в городе) реплицируются через **CSDR async** в **один удалённый DR-регион**.

> [!question]- 10. RTO и RPO управления при cross-AZ HA и при cross-region DR?
> Cross-AZ HA: **автоматически, RTO ≥ 15 мин, RPO 0**. Cross-region: **вручную в один клик, RTO ≥ 15 мин, RPO < 1 мин**.

> [!question]- 11. Какая схема развёртывания quorum-серверов облачной платформы в CPAS?
> **2+2+1** (по 2 в каждом AZ + 1 на третьей площадке), на **FusionCompute**; синхронизация при split-brain — через **etcd**.

> [!question]- 12. Какая версия HCS нужна для перехода с одного AZ на два?
> Установлена **8.0.3 или новее**, перед перестройкой обновить до **8.1.1 или новее**.

> [!question]- 13. Защищены ли региональные компоненты (FusionSphere OpenStack) cross-region DR?
> **Нет.** Они независимы в каждом регионе; отказ региона влияет только на него.

> [!question]- 14. Сколько API недоступны при перестройке APIG?
> **Около 20 минут**.

---

## Шпаргалка перед экзаменом

> [!SUCCESS]
> **Главное**
>
> - Уровни: **Local HA** (HA ВМ/контейнеров, **VHA**, backup) → **Город ≤ 100 км** (active-active приложений, **CSHA**, DR big data) → **Удалённо > 100 км** (DR приложений, **CSDR**, удалённый backup) → **Multi-DC** (гибрид/между облаками) → **Geo-redundant** (город active-active + удалённый).
> - Выбор: **уровень приложения** (stateless + БД, метрики от приложения, DNS + **GSLB**) vs **уровень хоста** (CSHA/CSDR для приложений без DR, DNS).
> - Ограничения: город **< 100 км, RTT < 2 мс (БД < 1 мс)**, quorum внешний RTT **< 50 мс**; удалённо **< 3 000 км, < 100 мс**; мин. интервал async **5 мин**.
> - CSHA: **RPO ≈ 0, RTO десятки мин**. CSDR: **RPO минуты, RTO часы**. Geo-redundant удалённо: **RPO ≥ 10 мин**.
> - Local HA: **HyperMetro + VHA**, anti-affinity серверов, **VM HA** при отказе сервера, backup CSBS/VBS.
> - Один регион / 2 AZ → failover в основном **автоматический** (выход, управление, CSHA). Два региона → **вручную**: DNS для порталов ManageOne, переключение управления **в один клик**, переключить серверы / БД в R/W, DNS на **EIP 2**.
> - **N:1**: 2 production-региона → 1 удалённый DR (CSDR async). **CSDR + CSBS**: DR в регионе 2, удалённый backup в регионе 3.
> - Управление: **cross-AZ HA** (авто, RTO ≥ 15 мин, RPO 0, CPAS **2+2+1**, etcd) · **cross-region DR** (только Global, в один клик вручную, RTO ≥ 15 мин, RPO < 1 мин) · **geo-redundant** (оба; только GR convergence).
> - 1 AZ → 2 AZ: HCS **8.0.3+ → 8.1.1+**, инструменты **HCSD/HCSU**, только ManageOne/OpenStack/базовые IaaS, ManageOne **12 узлов**, API APIG недоступны **~20 мин**.

---

## Acronyms

| Acronym | Meaning |
|---|---|
| HA | High Availability — высокая доступность |
| DR | Disaster Recovery — аварийное восстановление |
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
| PM | Physical Machine — физический сервер |
| SAN / FC | Storage Area Network / Fibre Channel |
| CPAS | Служба арбитража облачной платформы (логика quorum для компонентов управления; на слайде не расшифрована) |
| HCSD / HCSU | Инструменты развёртывания / обновления HCS |
| GR | Geo-Redundant |
| VLAN | Virtual LAN |
