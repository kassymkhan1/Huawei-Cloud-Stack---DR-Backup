---
tags: [huawei, cloud, dr, chapter-4, csdr, ereplication, remote-replication, hcs]
source: "Cloud Server Disaster Recovery"
---

# Chapter 4 — Cloud Server Disaster Recovery (CSDR)

> [!NOTE]
> **Источник**
>
> [04 Cloud Server Disaster Recovery](../Presentations/04%20Cloud%20Server%20Disaster%20Recovery.md) (27 слайдов + обложка; слайда 9 нет в выгрузке)
> Номера ниже — номера слайдов. Под каждым разделом есть свёрнутый блок с картинкой слайда.

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Объяснить, **что защищает CSDR** (ECS, BMS, SFS) и чем он отличается от **классического DR серверов**
> 2. Перечислить **функции и выгоды** CSDR (sync/async репликация СХД, согласованность, прозрачность, DR-тесты)
> 3. Описать **логическую архитектуру** (ManageOne + CSDR Console, **BCManager eReplication**, FusionSphere OpenStack, репликация СХД) и потоки **защиты и failover**
> 4. Знать **ограничения по расстоянию, RTT и RPO** для синхронной и асинхронной репликации
> 5. Сравнить три решения: **только CSDR**, **VHA + CSDR**, **CSHA + CSDR (geo-redundant)**
>
> Нужно знать заранее: RPO/RTO и сравнение сервисов из [Chapter 1](<Chapter 1.md#51-сравнение-сервисов>).

## Содержание
1. [1. Functions and Features](#1-functions-and-features) — слайды 2–8
   - [1.1 Что такое CSDR](#11-что-такое-csdr)
   - [1.2 CSDR vs классический DR серверов](#12-csdr-vs-классический-dr-серверов)
   - [1.3 Функции и выгоды](#13-функции-и-выгоды)
2. [2. Logical Architecture and Technical Details](#2-logical-architecture-and-technical-details) — слайды 10–14
   - [2.1 Логическая архитектура](#21-логическая-архитектура)
   - [2.2 Потоки защиты и восстановления](#22-потоки-защиты-и-восстановления)
3. [3. CSDR Solutions](#3-csdr-solutions) — слайды 15–26
   - [3.1 Сценарии и ограничения](#31-сценарии-и-ограничения)
   - [3.2 Только CSDR: удалённая репликация](#32-только-csdr-удалённая-репликация)
   - [3.3 VHA + CSDR](#33-vha--csdr)
   - [3.4 CSHA + CSDR: geo-redundant DR](#34-csha--csdr-geo-redundant-dr)
   - [3.5 Сравнение трёх решений](#35-сравнение-трёх-решений)
4. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом) · [Acronyms](#acronyms)

---

## 1. Functions and Features

### 1.1 Что такое CSDR
###### Слайды 2–5

> [!IMPORTANT]
> **Определение**
>
> **Cloud Server Disaster Recovery (CSDR)** даёт **удалённую DR-защиту** для **ECS, BMS и SFS** (Scalable File Service). Если production-центр выходит из строя, защищённые серверы и файловые системы **восстанавливаются в удалённом DR-центре**.

CSDR работает один или вместе с HA-сервисами:

| Комбинация | Защищает | Что происходит |
|---|---|---|
| **CSDR** | ECS, BMS, SFS | Отказ production → восстановление в **удалённом DR-центре** |
| **CSHA + CSDR** | **ECS** | Отказ production → **автоматическое или ручное** переключение в **DR-центр в городе** **без потери данных**. Если упали и production, и городской центр → восстановление в **удалённом** |
| **VHA + CSDR** | **ECS и BMS** | Локальное active-active хранилище + удалённая репликация |

> [!example]- Слайды 2–5
> ![Cloud Server Disaster Recovery-1797224061614.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224061614.webp)
> ![Cloud Server Disaster Recovery-1797224068040.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224068040.webp)
> ![Cloud Server Disaster Recovery-1797224073978.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224073978.webp)
> ![Cloud Server Disaster Recovery-1797224082708.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224082708.webp)

---

### 1.2 CSDR vs классический DR серверов
###### Слайд 6

| Признак | **CSDR** | Классический DR |
|---|---|---|
| **Настройка** | Подключение и настройка DR **в GUI**: **полчаса вместо недели** | Много настроек на многих устройствах и системах, **несколько дней** |
| **Безопасность** | **Репликация на уровне СХД**, **без агентов**, **не тратит ресурсы** ECS/BMS; **синхронизация в реальном времени**, без потери данных | **Агенты** на физических серверах снижают производительность |
| **Стоимость** | Ресурсы **по требованию**, эластичное расширение, низкие стартовые вложения | **Разовая покупка** отдельной DR-СХД, большие вложения |

> [!TIP]
> **Как запомнить**
>
> CSDR = **GUI, без агентов, плати по факту**. Классика = **дни, агенты, большие вложения сразу**.

> [!example]- Слайд 6
> ![Cloud Server Disaster Recovery-1797224089051.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224089051.webp)

---

### 1.3 Функции и выгоды
###### Слайды 7–8

**Функции (слайд 7)**

| Функция | Детали |
|---|---|
| **DR между регионами для ECS/BMS/SFS** | Тенант добавляет **несколько ECS или BMS** в один **экземпляр CSDR** для **согласованной** удалённой репликации, **sync или async** |
| **DR-тесты** для ECS/BMS | Проверка, что данные в DR-центре рабочие; **тесты не влияют на production** |
| **Удалённое восстановление при отказе DC** | При отключении питания, пожаре и т.п. **DR-администратор** восстанавливает и запускает ECS/BMS в DR-центре |
| **DR между AZ/регионами для SFS** | На базе **NAS active-active Dorado V6**: файловые системы на active-active Dorado переключаются **автоматически или вручную**; **внешний IP не меняется**; **RPO = 0, RTO = минуты** |

**Выгоды (слайд 8)**

- **Репликация на уровне СХД**: **синхронная (RPO = 0)** и **асинхронная** (минимальный период **5 минут**). Репликация **не влияет на вычислительную производительность** ECS/BMS.
- **Согласованность данных**: согласованная репликация **всех томов одного или нескольких** ECS/BMS.
- **Прозрачность для приложений**: репликация на уровне СХД (IaaS), **приложения в ВМ ничего не знают**.

> [!example]- Слайды 7–8
> ![Cloud Server Disaster Recovery-1797224095243.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224095243.webp)
> ![Cloud Server Disaster Recovery-1797224101528.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224101528.webp)

---

## 2. Logical Architecture and Technical Details

### 2.1 Логическая архитектура
###### Слайды 10–11

| Площадка | Компоненты |
|---|---|
| **Site 1** (production) | **ManageOne (active) + CSDR Console**, **BCManager eReplication (active)**, общие сервисы (**LVS, Nginx, DNS**), FusionSphere OpenStack, VM1, Storage1 |
| **Site 2** (DR) | **ManageOne (standby) + CSDR Console**, **BCManager eReplication (standby)**, общие сервисы, FusionSphere OpenStack, **VM1' (DR-копия VM1)**, VM2', Storage1', Storage2' |
| **Site 3…N** (опционально) | DNS, FusionSphere OpenStack, VM2, Storage2 |

Потоки:
- **Управление**: eReplication управляет FusionSphere OpenStack **всех площадок**.
- **Backup/репликация системы управления**: ManageOne и eReplication площадки 1 реплицируются в **standby**-копии на площадке 2.
- **Репликация данных сервисов**: **СХД → СХД** (Storage1 → Storage1', Storage2 → Storage2').

> [!IMPORTANT]
> **Главная мысль**
>
> **BCManager eReplication** — «мозг» CSDR (как Karbor для backup). Данные копируют **массивы СХД**, а не серверы.

> [!example]- Слайды 10–11
> ![Cloud Server Disaster Recovery-1797224110626.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224110626.webp)
> ![Cloud Server Disaster Recovery-1797224116611.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224116611.webp)

---

### 2.2 Потоки защиты и восстановления
###### Слайды 12–14

В каждом пуле ресурсов (**production** и **DR**) есть **Nova** (пул ВМ), **Cinder** и **DRExtend** (пул блочного хранилища). Управление идёт **CSDR Console → eReplication → оба пула**; данные — **пул блочного хранилища → пул блочного хранилища**.

| Поток | Шаги (прочтение схемы) |
|---|---|
| **Защита** (12) | Console → **eReplication** → production Nova/Cinder/**DRExtend** получают ВМ и тома → DR Cinder/DRExtend готовят целевые тома → **репликация СХД** production → DR |
| **Восстановление после отказа** (13) | Console → **eReplication** → **только DR-пул**: DRExtend/Cinder забирают реплицированные тома, **Nova создаёт/запускает ВМ** в DR-пуле → потом репликацию можно развернуть обратно |

**Связанные сервисы (слайд 14)**: CSDR защищает **ECS, BMS и SFS**.

> [!NOTE]
> На слайдах только пронумерованные стрелки. Текст выше — прочтение схем.

> [!example]- Слайды 12–14
> ![Cloud Server Disaster Recovery-1797224122495.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224122495.webp)
> ![Cloud Server Disaster Recovery-1797224127974.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224127974.webp)
> ![Cloud Server Disaster Recovery-1797224140556.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224140556.webp)

---

## 3. CSDR Solutions

### 3.1 Сценарии и ограничения
###### Слайды 15–17

CSDR нужен для **active/standby DR между двумя DC**: если падает **весь DC**, облачные серверы переключаются.

| Репликация | RPO | Рекомендуемое расстояние | RTT |
|---|---|---|---|
| **Синхронная** | **≈ 0** | **< 100 км** | **< 2 мс** (**< 1 мс**, если важна производительность БД) |
| **Асинхронная** | Enterprise-СХД **≥ 10 мин**; **FusionStorage ≥ 1 час** | **< 3 000 км** | **< 100 мс** |

- Для систем, где **веб, приложение и БД — всё на ECS**, а у приложения **нет своего DR**: его даёт облачная платформа.
- Покрывает **отказы устройств, отказы DC, региональные катастрофы, плановые остановки** (плановое отключение питания, регламентные работы).
- **RTO — часы**. RPO асинхронной — **минуты**.

**Сценарии (слайд 17)**: катастрофа в production (отключение питания, пожар, региональная катастрофа) · **предсказуемые риски** (тайфуны, наводнения) · **плановые остановки**. Схема: Internet → **GSLB** → EIP1 (active, Region1.AZ1) / EIP2 (standby, Region2.AZ1) → ELB → WEB/APP/DB, **CSDR DR protection** в standby-регион.

> [!TIP]
> **Как запомнить**
>
> **Sync: 100 км / 2 мс / RPO 0.** **Async: 3 000 км / 100 мс / RPO ≥ 10 мин** (FusionStorage ≥ 1 ч). Минимальный период async: **5 мин**.

> [!example]- Слайды 15–17
> ![Cloud Server Disaster Recovery-1797224147274.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224147274.webp)
> ![Cloud Server Disaster Recovery-1797224153218.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224153218.webp)
> ![Cloud Server Disaster Recovery-1797224161885.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224161885.webp)

---

### 3.2 Только CSDR: удалённая репликация
###### Слайды 18–19

| Слой | Region 1 → Region 2 |
|---|---|
| **DR плоскости управления** | ManageOne (active) + CSDR Console, BCManager eReplication (active) → **standby**-копии: DR компонентов управления в **Global-зоне** |
| **Слой виртуализации** | **CSDR**: VM1 → VM1'. Опционально **Region 3–N** тоже реплицируются в Region 2 (VM3 → VM3') |
| **Слой хранения** | **Удалённая репликация СХД**: **Master LUN → Slave LUN** |

**Ключевые технологии и характеристики (слайд 19)**

- **Репликация СХД**: sync (**RPO = 0**) и async (минимальный период enterprise SAN **5 мин**); на вычисления не влияет.
- **Согласованность** всех томов одного или нескольких серверов.
- **Прозрачность** для приложений (уровень IaaS).
- **DR-тесты**: проверка, что DR-серверы поднимаются, **без влияния на production ВМ**.
- **Управление DR**: DR-админ делает **fault recovery, reprotection и planned migration**.
- **Взаимный DR**: серверы **любого DC можно защитить в другом DC**. Но CSDR **между независимыми Huawei Cloud Stack не поддерживается**.
- **N:1 DR**: **1:1 или N:1** для двух и более регионов; но **один сервер защищается только 1:1**.

> [!example]- Слайды 18–19
> ![Cloud Server Disaster Recovery-1797224168580.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224168580.webp)
> ![Cloud Server Disaster Recovery-1797224178768.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224178768.webp)

---

### 3.3 VHA + CSDR
###### Слайды 20–23

**Локальное active-active хранилище + удалённая репликация.** Вместе с **VHA** защищает **ECS и BMS** (на слайдах 20–21 одна и та же схема, слайд 20 озаглавлен «SFS Cross-AZ DR»).

| Слой | Region 1 (production) | Region 2 (DR) |
|---|---|---|
| Управление | ManageOne + eReplication (active) | Standby-копии |
| Вычисления | VM1, VM2', **BMS1** | **VM1'**, VM2, **BMS1'** (DR серверов между DC) |
| Хранение | **A-A LUN ↔ A-A LUN** (**active-active**, VHA) | **Slave LUN** (удалённая репликация) |

**Ключевые технологии (слайд 23)**

- На базе **storage DR Star**: **active-active хранилище внутри DC** → нет потерь и простоя при **отказе одной СХД**; **асинхронная** репликация между DC (минимальный период **5 мин**).
- Согласованность, прозрачность, DR-тесты, управление DR — как у CSDR.

> [!TIP]
> **Как запомнить**
>
> **VHA защищает хранилище локально, CSDR защищает регион удалённо.**

> [!example]- Слайды 20–23
> ![Cloud Server Disaster Recovery-1797224188348.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224188348.webp)
> ![Cloud Server Disaster Recovery-1797224195625.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224195625.webp)
> ![Cloud Server Disaster Recovery-1797224201981.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224201981.webp)
> ![Cloud Server Disaster Recovery-1797224208866.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224208866.webp)

---

### 3.4 CSHA + CSDR: geo-redundant DR
###### Слайды 24–26

**Active-active хранилище в городе + удалённая репликация.** Вместе с **CSHA** защищает **ECS** (три площадки: AZ1 и AZ2 в Region 1 плюс Region 2).

| Слой | AZ1 ↔ AZ2 (Region 1) | → Region 2 |
|---|---|---|
| **Quorum site** | **Арбитраж СХД** + **cross-AZ HA арбитраж компонентов управления** (слои хранения, облачной платформы и облачного DR) | — |
| Сеть | Внешний трафик **переключается между площадками**, связь по **Layer 2** | — |
| Управление | **ManageOne, CSHA/CSDR Console, eReplication** с **cross-AZ HA** (Global и Region) | **DR компонентов управления Global-зоны** |
| Облачная платформа | **FusionSphere OpenStack cross-AZ HA** | Свой FusionSphere OpenStack |
| Вычисления | **Переключение ECS между площадками** | VM1', VM2' |
| Хранение | **HyperMetro** A-A LUN, **без потери данных** | **Slave LUN**, **удалённая репликация** |

**Ключевые технологии (слайд 26)**

- **HyperMetro** = **active-active хранилище в городе**: отказ одной СХД → **без потерь и простоя**.
- **HyperReplication** = **асинхронная репликация между регионами** (**RPO > 0**), не влияет на ВМ.
- **Плоскость управления**: катастрофа в AZ → управление **автоматически** уходит во второй AZ города. Упали оба DC активного региона → узлы Global-зоны **вручную** переключаются в другой регион.
- Согласованность, прозрачность, DR-тесты, управление DR (fault recovery, reprotection, planned migration).

> [!TIP]
> **Как запомнить**
>
> **HyperMetro = Metro = город (sync, active-active). HyperReplication = далеко (async).** Geo-redundant = **3 DC** (2 в городе + 1 удалённый).

> [!example]- Слайды 24–26
> ![Cloud Server Disaster Recovery-1797224214940.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224214940.webp)
> ![Cloud Server Disaster Recovery-1797224221227.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224221227.webp)
> ![Cloud Server Disaster Recovery-1797224227320.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224227320.webp)

---

### 3.5 Сравнение трёх решений

| | **Только CSDR** | **VHA + CSDR** | **CSHA + CSDR** |
|---|---|---|---|
| Защищает | ECS, BMS (и SFS) | ECS, BMS | **ECS** |
| Локальная / городская часть | — | Active-active хранилище **в одном DC** | **HyperMetro** между **2 AZ** города + переключение серверов |
| Удалённая часть | Sync или async | **Async** | **Async** (HyperReplication) |
| Отказ одной СХД | Переключение в удалённый | **Без потерь и простоя** | **Без потерь и простоя** |
| Отказ production DC | **Ручное** восстановление в удалённом DC | Восстановление в удалённом DC | **Авто или вручную** в городской DC, **без потери данных** |
| Отказ production + городского | — | — | Восстановление в **удалённом** DC |

> [!example]- Слайды 27–28
> ![Cloud Server Disaster Recovery-1797224233858.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224233858.webp)
> ![Cloud Server Disaster Recovery-1797224240271.webp](../attachments/Cloud%20Server%20Disaster%20Recovery-1797224240271.webp)

---

## Quiz

> [!question]- 1. Какие типы защиты поддерживает CSDR? A. Только CSDR: удалённый DR для ECS и BMS, ручное восстановление в удалённом центре · B. VHA + CSDR: без потерь при отказе одной СХД; восстановление в удалённом центре при отказе production · C. CSHA + CSDR: авто/ручное переключение в городской центр без потерь; удалённое восстановление, если упали оба (слайд 27)
> **A, B и C.** Все три типа поддерживаются.

> [!question]- 2. Какие ресурсы защищает CSDR?
> **ECS, BMS и SFS**.

> [!question]- 3. Почему CSDR не влияет на производительность серверов?
> Репликацию делают **массивы СХД** (без агентов), ресурсы серверов **не тратятся**.

> [!question]- 4. Какой компонент управляет CSDR?
> **BCManager eReplication** (active на production, standby на DR), через **CSDR Console** в ManageOne.

> [!question]- 5. Ограничения синхронной репликации?
> **RPO ≈ 0**, расстояние **< 100 км**, RTT **< 2 мс** (< 1 мс для БД).

> [!question]- 6. Ограничения асинхронной репликации?
> Расстояние **< 3 000 км**, RTT **< 100 мс**, RPO **≥ 10 мин** (enterprise-СХД) или **≥ 1 час** (FusionStorage); минимальный период **5 мин**.

> [!question]- 7. Типичный RTO у CSDR?
> **Часы** (ручное переключение DR-админом).

> [!question]- 8. Можно ли защищать серверы между двумя независимыми Huawei Cloud Stack?
> **Нет.** Взаимный DR работает между DC одного HCS, а не между независимыми.

> [!question]- 9. Поддерживается ли N:1 DR?
> **Да, 1:1 или N:1** между регионами, но **один сервер — только 1:1**.

> [!question]- 10. Что делают HyperMetro и HyperReplication в CSHA + CSDR?
> **HyperMetro**: active-active хранилище в городе (без потерь). **HyperReplication**: асинхронная репликация между регионами (RPO > 0).

> [!question]- 11. Что делает quorum site?
> **Арбитраж СХД** и **cross-AZ HA арбитраж** компонентов управления: решает, какая сторона остаётся, если AZ потеряли связь.

> [!question]- 12. Какие операции выполняет DR-администратор?
> **Fault recovery, reprotection, planned migration** (и DR-тесты).

> [!question]- 13. Как работает DR между AZ/регионами для SFS?
> На базе **NAS active-active Dorado V6**: авто или ручное переключение, внешний IP не меняется, **RPO 0, RTO минуты**.

> [!question]- 14. Три преимущества CSDR перед классическим DR?
> **Настройка в GUI за полчаса** (вместо дней), **без агентов** (репликация СХД), оплата **по требованию** вместо разовой покупки.

---

## Шпаргалка перед экзаменом

> [!SUCCESS]
> **Главное**
>
> - **CSDR** = удалённый DR для **ECS, BMS, SFS** на уровне **региона**; failover **вручную** DR-админом; **RTO — часы**.
> - Комбинации: **только CSDR**, **VHA + CSDR** (локальное A-A + удалённо, ECS/BMS), **CSHA + CSDR** (geo-redundant, только ECS).
> - vs классика: **GUI, ½ часа вместо недели**, **без агентов**, оплата **по требованию**.
> - Выгоды: репликация СХД **sync (RPO 0) / async (мин. период 5 мин)**, согласованность всех томов, **прозрачно для приложений**, **DR-тесты** без влияния на production.
> - Архитектура: **ManageOne + CSDR Console**, **BCManager eReplication** (active/standby), FusionSphere OpenStack, **Nova / Cinder / DRExtend**, репликация СХД → СХД. DR управления — в **Global-зоне**.
> - Ограничения: **sync < 100 км, RTT < 2 мс (БД < 1 мс)**; **async < 3 000 км, RTT < 100 мс, RPO ≥ 10 мин (FusionStorage ≥ 1 ч)**.
> - Хранилище: **Master LUN → Slave LUN**. **Взаимный DR** — да, между независимыми HCS — **нет**. **N:1** — да, но 1 сервер = 1:1.
> - VHA + CSDR: **DR Star**, A-A внутри DC + async в удалённый.
> - CSHA + CSDR: **HyperMetro** (город, без потерь) + **HyperReplication** (удалённо, async), **quorum site**, управление авто между AZ, вручную между регионами.
> - DR-админ: **fault recovery, reprotection, planned migration**.

---

## Acronyms

| Acronym | Meaning |
|---|---|
| CSDR | Cloud Server Disaster Recovery |
| CSHA | Cloud Server High Availability |
| VHA | Volume High Availability |
| ECS | Elastic Cloud Server |
| BMS | Bare Metal Server |
| SFS | Scalable File Service — файловое хранилище |
| NAS | Network Attached Storage |
| LUN | Logical Unit Number — логический том СХД |
| A-A | Active-Active |
| SAN | Storage Area Network |
| IaaS | Infrastructure as a Service |
| LVS | Linux Virtual Server (балансировщик) |
| DNS | Domain Name System |
| GSLB | Global Server Load Balancing |
| ELB | Elastic Load Balance |
| EIP | Elastic IP |
| RTT | Round-Trip Time |
| PM | Physical Machine |
| O&M | Operations and Maintenance |
