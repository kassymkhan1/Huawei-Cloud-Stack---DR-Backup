---
tags: [huawei, cloud, dr, ha, chapter-6, vha, hypermetro, drextend, evs, hcs]
source: "Volume High Availability"
---

# Chapter 6 — Volume High Availability (VHA)

> [!NOTE]
> **Источник**
>
> [06 Volume High Availability](../Presentations/06%20Volume%20High%20Availability.md) (27 слайдов + обложка)
> Номера ниже — номера слайдов. Под каждым разделом есть свёрнутый блок с картинкой слайда.

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Объяснить, **что такое VHA** (локальное **active-active хранилище** для EVS-дисков **ECS и BMS** в одном AZ), его **сценарии, ограничения и ключевые показатели**
> 2. Описать **логическую архитектуру** (VHA Console, **BCManager eReplication**, **DRExtend**, production storage с HyperMetro) и **поток создания экземпляра**
> 3. Выполнять **базовые операции**: подключить VHA / VHA+CSDR, сменить тип защиты, добавить/снять защиту ECS/BMS и EVS, управлять задачами
>
> Нужно знать заранее: запись/чтение HyperMetro из [Chapter 5](<Chapter 5.md#23-запись-и-чтение-в-hypermetro>). VHA + CSDR — в [Chapter 4](<Chapter 4.md#33-vha--csdr>).

## Содержание
1. [1. VHA Overview](#1-vha-overview) — слайды 2–9
   - [1.1 Что такое VHA](#11-что-такое-vha)
   - [1.2 Сценарии, ограничения, связанные сервисы](#12-сценарии-ограничения-связанные-сервисы)
   - [1.3 Ключевые показатели](#13-ключевые-показатели)
2. [2. Logical Architecture and Technical Details](#2-logical-architecture-and-technical-details) — слайды 10–13
   - [2.1 Логическая архитектура](#21-логическая-архитектура)
   - [2.2 Хранилище HyperMetro](#22-хранилище-hypermetro)
   - [2.3 Создание экземпляра VHA: поток](#23-создание-экземпляра-vha-поток)
3. [3. Basic Operations](#3-basic-operations) — слайды 14–25
   - [3.1 Процесс работы](#31-процесс-работы)
   - [3.2 Подключение VHA и VHA+CSDR](#32-подключение-vha-и-vhacsdr)
   - [3.3 Управление экземплярами и смена типа](#33-управление-экземплярами-и-смена-типа)
   - [3.4 Добавление и снятие защиты](#34-добавление-и-снятие-защиты)
4. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом) · [Acronyms](#acronyms)

---

## 1. VHA Overview

### 1.1 Что такое VHA
###### Слайды 2–5

> [!IMPORTANT]
> **Определение**
>
> **Volume High Availability (VHA)** даёт **локальную active-active защиту хранилища** для **EVS-дисков** **ECS и BMS**. При отказе **одной СХД** **данные не теряются** и **сервис не прерывается**.

Схема (один **AZ1**): ECS/BMS → EVS → **HyperMetro access** к **A-A LUN1 (Storage A)** и **A-A LUN2 (Storage B)**. Storage A ↔ Storage B: **HyperMetro без потери данных**. За обеими следит **Storage Arbitration VM**.

Свойства: **active-active хранилище · согласованность данных · прозрачность для приложений**.

> [!TIP]
> **Как запомнить**
>
> **VHA = две СХД в одном AZ.** CSHA = два AZ (только ECS). VHA = **ECS и BMS**.

> [!example]- Слайды 2–5
> ![Volume High Availability-1797224695845.webp](../attachments/Volume%20High%20Availability-1797224695845.webp)
> ![Volume High Availability-1797224703331.webp](../attachments/Volume%20High%20Availability-1797224703331.webp)
> ![Volume High Availability-1797224709649.webp](../attachments/Volume%20High%20Availability-1797224709649.webp)
> ![Volume High Availability-1797224716132.webp](../attachments/Volume%20High%20Availability-1797224716132.webp)

---

### 1.2 Сценарии, ограничения, связанные сервисы
###### Слайды 6–8

**Сценарии (слайд 6)**: защита данных **одного DC** в отраслях с высокими требованиями к надёжности: **финансы, здравоохранение, соцстрах, госсектор**. Локальный active-active для **системных и дата-дисков** ECS и BMS: при отказе СХД или части пулов — без потери данных и влияния на сервис.

**Ограничения (слайд 7)**

- Все EVS-диски ECS/BMS одного экземпляра — из **одного комплекта production storage** с локальным active-active DR.
- **Нельзя защитить часть дисков.** Чтобы снять active-active защиту с части дисков ECS, их сначала нужно **отключить (detach)**.
- **Новый подключённый** EVS-диск защищается **вручную**.
- ECS/BMS с общим **shared-диском** — в **одном экземпляре VHA**.
- При создании DR-экземпляра соответствующие **BMS должны быть запущены**.

**Связанные сервисы (слайд 8)**: VHA даёт локальную active-active защиту EVS-дисков на **ECS**, на **BMS** и для **EVS**, подключённых к ним.

> [!example]- Слайды 6–8
> ![Volume High Availability-1797224722277.webp](../attachments/Volume%20High%20Availability-1797224722277.webp)
> ![Volume High Availability-1797224729039.webp](../attachments/Volume%20High%20Availability-1797224729039.webp)
> ![Volume High Availability-1797224735926.webp](../attachments/Volume%20High%20Availability-1797224735926.webp)

---

### 1.3 Ключевые показатели
###### Слайд 9

| Показатель | Значение |
|---|---|
| **RTO** | **Около 0** (зависит от приложения) |
| **RPO** | **0** |
| Макс. **серверов в экземпляре** | **64** (макс. пар в consistency group СХД) |
| Макс. **EVS-дисков в экземпляре** | **256** |
| Макс. **экземпляров в системе** | **512** |

> [!TIP]
> **Как запомнить**
>
> Те же **64 / 256 / 512**, что у CSHA. У VHA ещё **RTO ≈ 0**, потому что переключение происходит внутри хранилища.

> [!example]- Слайд 9
> ![Volume High Availability-1797224741854.webp](../attachments/Volume%20High%20Availability-1797224741854.webp)

---

## 2. Logical Architecture and Technical Details

### 2.1 Логическая архитектура
###### Слайды 10–11

Внутри одного DC: **VHA Console** (управление) → **BCManager eReplication** (DR) → **FusionSphere OpenStack** с **DRExtend** (облачная платформа) → compute-узлы с ECS1/BMS1 на **логическом LUN** через **multipathing** и WWN → две **production storage** с **A-A LUN**, связанные **HyperMetro**: **без потери данных и с автоматическим failover**.

| Компонент | Функция | Развёртывание |
|---|---|---|
| **VHA Console** | Консоль управления VHA | **Статический сервер ManageOne** |
| **OceanStor BCManager eReplication** | **Сервер VHA**: принимает запросы от консоли | На **management-узле FusionSphere OpenStack** в режиме виртуализации на уровне **Global** |
| **DRExtend** | Создаёт **пару HyperMetro** и **consistency group** для основного и вторичного томов и добавляет пару в группу | На **controller-узле**. **Одна СХД = одно DR-правило**; для одной СХД правило дважды не создаётся. Active-active DR совместим с сервисом репликации |
| **Production storage** | Хранит данные сервисов: **OceanStor V3, V5, Dorado V3** | В **POD или AZ**. **Минимум 2 СХД на AZ** с настроенной связью active-active |

> [!example]- Слайды 10–11
> ![Volume High Availability-1797224747686.webp](../attachments/Volume%20High%20Availability-1797224747686.webp)
> ![Volume High Availability-1797224755826.webp](../attachments/Volume%20High%20Availability-1797224755826.webp)

---

### 2.2 Хранилище HyperMetro
###### Слайд 12

Та же **запись** (optimistic lock → лог → запись в оба кэша → удалить лог, или DCL + разрыв при сбое) и **чтение** (сначала локально, при сбое — удалённо), что в [Chapter 5, 2.3](<Chapter 5.md#23-запись-и-чтение-в-hypermetro>). Разница в том, что обе СХД **в одном AZ**.

> [!example]- Слайд 12
> ![Volume High Availability-1797224761710.webp](../attachments/Volume%20High%20Availability-1797224761710.webp)

---

### 2.3 Создание экземпляра VHA: поток
###### Слайд 13

1. **VDC operator** подаёт заявку на экземпляр VHA в **VHA Console**.
2. **BCManager eReplication** через **Nova API** узнаёт тома, подключённые к ECS/BMS.
3. eReplication через **Cinder API** создаёт **вторичный том HyperMetro** на целевой СХД HyperMetro.
4. eReplication через **DRExtend API** создаёт **пары HyperMetro** (основной + вторичный) и добавляет все пары экземпляра в **consistency group HyperMetro**.
5. eReplication через **Nova API** **подключает LUN HyperMetro** к ECS/BMS.

> [!TIP]
> **Как запомнить**
>
> **Nova (запрос) → Cinder (вторичный том) → DRExtend (пара + группа) → Nova (подключение).** Nova в начале и в конце.

> [!example]- Слайд 13
> ![Volume High Availability-1797224768133.webp](../attachments/Volume%20High%20Availability-1797224768133.webp)

---

## 3. Basic Operations

### 3.1 Процесс работы
###### Слайды 14–15

**Старт → Подготовка → Создание (VHA / экземпляр VHA+CSDR) → Управление (экземпляры VHA, защищённые ECS/BMS, фоновые задачи) → Конец.**

| Операция | Описание | Портал / роль |
|---|---|---|
| **Создание** | Заявка на экземпляры для непрерывности сервиса. **VHA+CSDR**: отказ одной СХД → без потерь и простоя; катастрофа production → **ручное** восстановление ECS/BMS в **удалённом** DR-центре | **ManageOne Operation Portal** (Tenant Portal в B2B): **VDC administrator, VDC operator** |
| **Управление** | Изменять, смотреть, удалять экземпляры; добавлять ECS/BMS или EVS; снимать защиту; смотреть задачи и ошибки удаления | то же |

> [!example]- Слайды 14–15
> ![Volume High Availability-1797224774389.webp](../attachments/Volume%20High%20Availability-1797224774389.webp)
> ![Volume High Availability-1797224783672.webp](../attachments/Volume%20High%20Availability-1797224783672.webp)

---

### 3.2 Подключение VHA и VHA+CSDR
###### Слайды 16–17

**VHA (слайд 16)**: облачная DR-консоль → **Volume High Availability** → **Apply for VHA**. Составить пару **production ECS/BMS** и **DR ECS/BMS**. Если у production ECS **статический IP**, у DR ECS должен быть **тот же IP**.

**VHA+CSDR (слайд 17)**, условия:

- Production и DR ECS/BMS созданы с **Same Storage = Yes**.
- EVS-диски на operation plane настроены на **автоматическое подключение/отключение** на production и DR BMS (или это делает задача по расписанию).
- **Production ECS работают или остановлены, production BMS работают, DR ECS остановлены, DR BMS работают или остановлены.**
- **DR-администратор** настроил **AZ mapping, volume type mapping и region** в **eReplication**.
- Пример volume type mapping: **csdr01 ↔ vha02 (VHA)**, оба → **csdr02 (CSDR)**.

> [!example]- Слайды 16–17
> ![Volume High Availability-1797224789957.webp](../attachments/Volume%20High%20Availability-1797224789957.webp)
> ![Volume High Availability-1797224795660.webp](../attachments/Volume%20High%20Availability-1797224795660.webp)

---

### 3.3 Управление экземплярами и смена типа
###### Слайды 18–20

На странице **Volume High Availability**: смотреть экземпляры, менять имя/описание, удалять, **обновлять защищённые объекты**.

**Статусы экземпляра (слайд 18)**: **Normal · Locked · Deleting · Deletion failed · Maintenance in progress · Failed to change the protection type** (не удалось сменить VHA+CSDR → VHA).

**Статусы репликации**: **Synchronizing · Normal · Inactivated** (приостановлена) **· Faulty** (не удалась) **· Disconnect** (прервана). Как у CSHA.

**Смена типа защиты**

| Смена | Условия |
|---|---|
| **VHA → VHA+CSDR** (19) | AZ production и DR ECS/BMS настроены в **пуле ресурсов VDC** и имеют **volume type mapping**. Выбрать политику репликации (**асинхронная**) и **период синхронизации** (минуты) |
| **VHA+CSDR → VHA** (20) | Выбрать регион, AZ и экземпляр, затем Next |

> [!IMPORTANT]
> **Главная мысль**
>
> У VHA тип **менять можно** (VHA ↔ VHA+CSDR). У **CSHA нельзя** (CSHA ↮ CSHA+CSDR, см. [Chapter 5](<Chapter 5.md#12-ограничения>)).

> [!example]- Слайды 18–20
> ![Volume High Availability-1797224801290.webp](../attachments/Volume%20High%20Availability-1797224801290.webp)
> ![Volume High Availability-1797224806829.webp](../attachments/Volume%20High%20Availability-1797224806829.webp)
> ![Volume High Availability-1797224813729.webp](../attachments/Volume%20High%20Availability-1797224813729.webp)

---

### 3.4 Добавление и снятие защиты
###### Слайды 21–25

| Операция | Правила |
|---|---|
| **Добавить ECS/BMS** (21) | Не поддерживаются: ECS/BMS **уже под DR-защитой**, ECS **с загрузкой с локальных дисков**. Добавление **занимает квоты заранее**. Макс. **64** в экземпляре. Для **ECS диски выбрать нельзя** (все защищаются по умолчанию), для **BMS — можно**. Новый BMS должен **работать**; если он делит том с другими BMS, они тоже должны работать |
| **Добавить EVS-диск** (22) | ECS/BMS уже добавлен, диск подключён. BMS (и другие BMS с этим диском) должны **работать**. Для VHA+CSDR — только на **исходной production-стороне**. Макс. **60** дисков за раз |
| **Снять защиту ECS/BMS** (23) | Статус экземпляра **Normal**; добавлено минимум **два** ECS/BMS; BMS должен **работать**; **хотя бы один** ECS/BMS должен остаться под защитой. DR дата- и системный диски удаляются |
| **Снять защиту EVS** (24) | На **ECS диски сначала отключить**; на **BMS можно снять сразу**. Статус **Normal**; BMS работает; макс. **60** за раз |
| **Фоновые задачи** (25) | **View Background Tasks**: смотреть задачи или **удалять неудачные** |

> [!example]- Слайды 21–25
> ![Volume High Availability-1797224819852.webp](../attachments/Volume%20High%20Availability-1797224819852.webp)
> ![Volume High Availability-1797224829191.webp](../attachments/Volume%20High%20Availability-1797224829191.webp)
> ![Volume High Availability-1797224835321.webp](../attachments/Volume%20High%20Availability-1797224835321.webp)
> ![Volume High Availability-1797224841320.webp](../attachments/Volume%20High%20Availability-1797224841320.webp)
> ![Volume High Availability-1797224848206.webp](../attachments/Volume%20High%20Availability-1797224848206.webp)

---

## Quiz

> [!question]- 1. (Верно или нет) При подключении экземпляра VHA нужно остановить добавляемые ECS или BMS, чтобы экземпляр был доступен. (слайд 26)
> **Неверно.** Для BMS наоборот: **BMS должны быть запущены**. Production ECS могут работать или быть остановлены.

> [!question]- 2. (Верно или нет) В один экземпляр VHA можно добавить несколько ECS или BMS, и один ECS или BMS можно добавить в несколько экземпляров VHA. (слайд 27)
> **Неверно.** В экземпляре **до 64** ECS/BMS, но ECS/BMS, **уже находящийся под DR-защитой**, в другой экземпляр не добавить.

> [!question]- 3. От чего защищает VHA и какие у него RPO и RTO?
> От отказа **одной СХД** (в одном AZ). **RPO = 0, RTO ≈ 0**.

> [!question]- 4. VHA vs CSHA?
> **VHA**: две СХД **в одном AZ**, **ECS и BMS**, защищает хранилище. **CSHA**: **два AZ** в городе, **только ECS**, защищает от отказа СХД **и AZ**.

> [!question]- 5. Что делает DRExtend?
> Создаёт **пары HyperMetro** и **consistency group** для основного и вторичного томов.

> [!question]- 6. Порядок вызовов API при создании экземпляра VHA?
> **Nova** (тома) → **Cinder** (вторичный том) → **DRExtend** (пары + группа) → **Nova** (подключить LUN).

> [!question]- 7. Какие СХД поддерживаются как production storage для VHA?
> **OceanStor V3, V5, Dorado V3**. Минимум **две** СХД на AZ.

> [!question]- 8. Как снять защиту только с части EVS-дисков ECS?
> Сначала **отключить (detach)** эти диски, потом снять защиту EVS (на BMS можно сразу).

> [!question]- 9. Можно ли сменить экземпляр VHA на VHA+CSDR?
> **Да**, если AZ есть в пуле ресурсов VDC и настроен volume type mapping. И обратно с VHA+CSDR на VHA.

> [!question]- 10. Какие ECS/BMS нельзя добавить в экземпляр VHA?
> **Уже находящиеся под DR-защитой** и ECS **с загрузкой с локальных дисков**.

> [!question]- 11. Кто настраивает AZ mapping и volume type mapping в eReplication?
> **DR-администратор**.

> [!question]- 12. Максимум EVS-дисков за одну операцию добавления/снятия?
> **60**; больше — партиями.

---

## Шпаргалка перед экзаменом

> [!SUCCESS]
> **Главное**
>
> - **VHA** = локальное **active-active хранилище** для EVS-дисков **ECS и BMS** в **одном AZ**; отказ одной СХД → **RPO 0, RTO ≈ 0**.
> - Отрасли: финансы, здравоохранение, соцстрах, госсектор.
> - Лимиты: **64 сервера / 256 EVS на экземпляр, 512 экземпляров**. Один комплект СХД, серверы с shared-диском вместе, нельзя защитить часть дисков (снять — через detach), новые диски защищаются вручную, **BMS должны работать**.
> - Компоненты: **VHA Console** (статический сервер ManageOne) · **eReplication** (management-узел FusionSphere OpenStack, Global) · **DRExtend** (controller-узел, 1 СХД = 1 DR-правило) · СХД **OceanStor V3/V5/Dorado V3**, **≥ 2 на AZ**.
> - Поток: **Nova → Cinder → DRExtend → Nova**; пары попадают в **consistency group HyperMetro**.
> - VHA+CSDR: Same Storage = Yes; prod ECS работает/остановлен, **prod BMS работает**, DR ECS **остановлен**, DR BMS работает/остановлен; mapping в eReplication.
> - Смена типа **VHA ↔ VHA+CSDR** разрешена (в отличие от CSHA).
> - Добавление: без уже защищённых серверов, без ECS с загрузкой с локальных дисков; у ECS защищаются все диски, у BMS диски выбираются. Снятие сервера: статус Normal, ≥ 2 сервера, оставить ≥ 1. Макс. **60** EVS за операцию.
> - Статусы: экземпляр (Normal, Locked, Deleting, Deletion failed, Maintenance, **Failed to change the protection type**); репликация (Synchronizing, Normal, Inactivated, Faulty, Disconnect).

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
