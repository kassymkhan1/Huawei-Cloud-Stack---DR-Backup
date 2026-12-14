---
tags: [huawei, cloud, dr, backup, chapter-3, vbs, evs, karbor, ebackup, hcs]
source: "Volume Backup Service"
---

# Chapter 3 — Volume Backup Service (VBS)

> [!NOTE]
> **Источник**
>
> [03 Volume Backup Service](../Presentations/03%20Volume%20Backup%20Service.md) (28 слайдов + обложка)
> Номера ниже — номера слайдов. Под каждым разделом есть свёрнутый блок с картинкой слайда.

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Объяснить, **что такое VBS** (backup **EVS-дисков**), и ключевые понятия: **full, incremental, replication, copies**
> 2. Перечислить **функции, сценарии и выгоды** VBS
> 3. Пошагово описать потоки **backup, восстановления и репликации внутри региона** (со **snapshot**)
> 4. Описать **физическую и логическую архитектуру** и **правила развёртывания** компонентов (Console, Karbor, eBackup, хранилища, задержки)
> 5. Выполнить **базовые операции**: запросить место, создать политику, сделать backup, запустить вручную, восстановить, управлять
>
> Нужно знать заранее: архитектуру CSBS из [Chapter 2](<Chapter 2.md#21-логическая-архитектура>). VBS использует **те же** Console, Karbor и eBackup.

## Содержание
1. [1. Functions and Applicable Scenarios](#1-functions-and-applicable-scenarios) — слайды 2–9
   - [1.1 Что такое VBS](#11-что-такое-vbs)
   - [1.2 Ключевые понятия](#12-ключевые-понятия)
   - [1.3 Функции, сценарии и выгоды](#13-функции-сценарии-и-выгоды)
2. [2. Logical Architecture and Technical Details](#2-logical-architecture-and-technical-details) — слайды 10–17
   - [2.1 Поток backup](#21-поток-backup)
   - [2.2 Архитектура сервиса backup](#22-архитектура-сервиса-backup)
   - [2.3 Логическая архитектура и компоненты](#23-логическая-архитектура-и-компоненты)
   - [2.4 Восстановление и репликация внутри региона](#24-восстановление-и-репликация-внутри-региона)
   - [2.5 Связанные сервисы](#25-связанные-сервисы)
3. [3. Basic Operations](#3-basic-operations) — слайды 18–27
   - [3.1 Процесс и роли](#31-процесс-и-роли)
   - [3.2 Операции в консоли](#32-операции-в-консоли)
4. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом) · [Acronyms](#acronyms)

---

## 1. Functions and Applicable Scenarios

### 1.1 Что такое VBS
###### Слайды 2–5

> [!IMPORTANT]
> **Определение**
>
> **Volume Backup Service (VBS)** создаёт резервные копии **дисков Elastic Volume Service (EVS)** и **восстанавливает EVS-диски** из них, обеспечивая сохранность и корректность данных и сервисов.

Что можно сделать с backup (схема: Region 1, AZ1 и AZ2):

| Откуда | Действие |
|---|---|
| **Backup** (AZ1) | **Создать EVS-диск**, восстановить на **исходный или другой диск** (тот же AZ) |
| **Backup** (AZ1) | **Восстановление в другой AZ** на другой диск / создать EVS-диск в AZ2 |
| **Реплика** (AZ2, после репликации) | Восстановить на исходный/другой диск в AZ1, создать EVS-диск; **восстановить на другой диск** в AZ2 |

> [!TIP]
> **Как запомнить**
>
> **CSBS = сервер целиком, VBS = один диск.** Оба работают через одну CSBS-VBS Console.

> [!example]- Слайды 2–5
> ![Volume Backup Service-1797223764998.webp](../attachments/Volume%20Backup%20Service-1797223764998.webp)
> ![Volume Backup Service-1797223772165.webp](../attachments/Volume%20Backup%20Service-1797223772165.webp)
> ![Volume Backup Service-1797223779894.webp](../attachments/Volume%20Backup%20Service-1797223779894.webp)
> ![Volume Backup Service-1797223787019.webp](../attachments/Volume%20Backup%20Service-1797223787019.webp)

---

### 1.2 Ключевые понятия
###### Слайд 6

| Понятие | Описание |
|---|---|
| **Backup** | Копирование всех или части данных приложения с дисков хоста или СХД на **другой носитель**, чтобы восстановить их при потере (ошибка оператора, сбой системы) |
| **Full backup** | Копирует **все** целевые данные |
| **Incremental backup** | Копирует только данные, **изменённые с последнего full или incremental** |
| **Replication** | Сохраняет ещё не реплицированный backup на **удалённой СХД в этом или другом регионе** для надёжности |
| **Copies** | Все наборы данных: **backup** (от full и incremental) **и реплики** (от репликации) |

> [!example]- Слайд 6
> ![Volume Backup Service-1797223794132.webp](../attachments/Volume%20Backup%20Service-1797223794132.webp)

---

### 1.3 Функции, сценарии и выгоды
###### Слайды 7–9

**Функции (слайд 7)**: backup EVS-дисков · backup по политикам · управление данными backup · **репликация и хранение** backup · **восстановление** EVS из backup или реплик · **создание** EVS из backup или реплик · управление задачами.

**Сценарии (слайд 8)**

| Сценарий | Что делает VBS |
|---|---|
| Атака / вирус | Восстанавливает EVS на **последний backup до атаки** |
| Ошибочное удаление | На последний backup **до удаления** |
| Ошибка обновления приложения | На backup **до обновления** |
| Падение сервера | Восстанавливает диски на **тот же или другой сервер** |
| **Создание сервера** | Из backup **регистрируется образ** для создания серверов |
| **Долгое хранение на удалённой площадке** | Backup реплицируются и долго хранятся удалённо; если локальный backup **истёк или испорчен**, берём удалённую реплику |
| Отказ локального AZ | Восстановление **в других AZ** из удалённых реплик |

**Выгоды (слайд 9)**: **full и incremental** backup, **репликация** backup, backup и восстановление **в один клик** → **просто · гибко и эффективно · экономично**.

> [!TIP]
> **Как запомнить**
>
> По сравнению с CSBS у VBS есть два дополнительных сценария: **создание сервера из образа** и **долгое удалённое хранение**. Строки **отказ региона** у VBS **нет** (у CSBS есть).

> [!example]- Слайды 7–9
> ![Volume Backup Service-1797223807852.webp](../attachments/Volume%20Backup%20Service-1797223807852.webp)
> ![Volume Backup Service-1797223856212.webp](../attachments/Volume%20Backup%20Service-1797223856212.webp)
> ![Volume Backup Service-1797223862647.webp](../attachments/Volume%20Backup%20Service-1797223862647.webp)

---

## 2. Logical Architecture and Technical Details

### 2.1 Поток backup
###### Слайды 10–11

1. Пользователь заходит в **CSBS-VBS Console**.
2. Консоль передаёт задачу в **Karbor**.
3. Karbor отправляет в **Cinder** команду **создать snapshot** и команду **backup**.
4. Cinder передаёт команду snapshot в **Cinder Driver**.
5. Cinder Driver создаёт **snapshot на production storage**.
6. Cinder передаёт команду backup в **eBackup Driver**.
7. eBackup Driver передаёт её выбранному **eBackup Server&Proxy**.
8. eBackup Server&Proxy **монтирует snapshot тома** из production storage и получает **full или incremental** данные.
9. eBackup Server&Proxy **пишет** данные в **backup storage**.
10. После успеха Karbor через Cinder API **удаляет snapshot предыдущего backup** (если он есть).

> [!IMPORTANT]
> **Главная мысль**
>
> Backup делается со **snapshot**, поэтому диск остаётся онлайн. **Последний snapshot хранится** до следующего backup: по нему находятся изменения для следующего **incremental**.

> [!example]- Слайды 10–11
> ![Volume Backup Service-1797223868783.webp](../attachments/Volume%20Backup%20Service-1797223868783.webp)
> ![Volume Backup Service-1797223874713.webp](../attachments/Volume%20Backup%20Service-1797223874713.webp)

---

### 2.2 Архитектура сервиса backup
###### Слайд 12

Два региона, в каждом **FusionSphere** и узлы управления (виртуализированные):

- **ManageOne** (включая **CSBS-VBS Console**), общие компоненты и базовые сервисы
- **CSBS-VBS Karbor**
- **eBackup Manager & Workflow**

В каждом DC (Region 1: DC1 и DC2; Region 2: DC1) — **eBackup Server&Proxy**, **production storage** и **backup storage**.

| Сеть | Назначение |
|---|---|
| **Выделенная сеть репликации** | Репликация между DC/регионами |
| **IP-сеть DR и backup** | eBackup ↔ хранилища по IP |
| **FC SAN** | Сеть хранения внутри DC |

> [!example]- Слайд 12
> ![Volume Backup Service-1797223880532.webp](../attachments/Volume%20Backup%20Service-1797223880532.webp)

---

### 2.3 Логическая архитектура и компоненты
###### Слайды 13–14

**Слои облачного DC (слайд 13)**

| Слой | Компонент |
|---|---|
| Сеть доступа | Внешняя сеть доступа к облаку |
| Слой управления облаком | **ManageOne** (с **CSBS-VBS Console**) |
| Слой управления backup | **Karbor** |
| Слой облачной платформы | **FusionSphere OpenStack** |
| Слой виртуализации | Диски **EVS** |
| Слой хранения и backup | **Production storage · eBackup Server&Proxy · backup storage** |

**Компоненты и правила развёртывания (слайд 14)**

| Компонент | Функция | Типовое развёртывание |
|---|---|---|
| **CSBS-VBS Console** | Подключение VBS, backup и восстановление EVS | **2 tenant-узла ManageOne** на уровне **Global** |
| **Karbor** | Хранит и планирует **политики backup**, даёт API облачной платформе | **3 ВМ** на уровне **Region** |
| **eBackup Driver** | Связь с Cinder driver, eBackup Server&Proxy и FusionSphere OpenStack | На **compute- и controller-узлах** с доступом к backend storage |
| **eBackup Server&Proxy** | Работает с production и backup storage, выполняет backup/restore | **Минимум 2 физ. сервера на AZ**, с **HA**. При **FusionStorage** в production — **один комплект на каждую FusionStorage**. **VBS и CSBS на одной площадке могут делить** eBackup Server&Proxy |
| **Production storage** | Хранит рабочие данные: **OceanStor V3, V5, Dorado V3, Dorado V6, FusionStorage** | **В том же DC**, что Server&Proxy, задержка **< 2 мс** |
| **Backup storage** | Хранит backup: OceanStor V3/V5 NAS, OceanStor 9000 NAS/S3, FusionStorage File/Object, FusionStorage OBS, HCS OBS, Huawei Cloud OBS | В том же или другом DC. **Level-1**: NAS **≤ 2 мс**, OBS **≤ 20 мс**. **Level-2**: NAS **≤ 2 мс**, OBS **≤ 20 мс** без ускорения протокола (с ускорением выше; на слайде цифра перекрыта логотипом, вероятно ≤ 200 мс) |

> [!TIP]
> **Как запомнить**
>
> **Console 2 · Karbor 3 · eBackup ≥ 2 физ. сервера на AZ.** Задержки: **2 мс** для production и NAS, **20 мс** для OBS.

> [!example]- Слайды 13–14
> ![Volume Backup Service-1797223886779.webp](../attachments/Volume%20Backup%20Service-1797223886779.webp)
> ![Volume Backup Service-1797223892614.webp](../attachments/Volume%20Backup%20Service-1797223892614.webp)

---

### 2.4 Восстановление и репликация внутри региона
###### Слайды 15–16

**Восстановление (слайд 15)**

1. Пользователь выбирает backup и **целевой том**: **исходный, другой или новый**.
2. Console → задача восстановления в **Karbor**.
3. Karbor вызывает **Cinder restoration API** и **eBackup Driver**.
4. eBackup Driver → **eBackup Server&Proxy**.
5. eBackup **читает** данные из **backup storage**.
6. eBackup **пишет** их в физическое хранилище **целевого тома**.

**Репликация внутри региона (слайд 16)**: те же 6 шагов, что у CSBS ([Chapter 2, 2.4](<Chapter 2.md#24-репликация-внутри-региона>)): политика репликации → Karbor → **Cinder import API** (новые записи backup) → eBackup → **чтение локального backup storage (AZ1)** → **запись в удалённый (AZ2)**.

> [!example]- Слайды 15–16
> ![Volume Backup Service-1797223899197.webp](../attachments/Volume%20Backup%20Service-1797223899197.webp)
> ![Volume Backup Service-1797223907442.webp](../attachments/Volume%20Backup%20Service-1797223907442.webp)

---

### 2.5 Связанные сервисы
###### Слайд 17

| Сервис | Связь с VBS |
|---|---|
| **EVS** | VBS **зависит от EVS** и копирует EVS-диски. Восстановление на **исходный диск**, на **другой существующий** или **создание нового EVS** из backup/реплики |
| **OBS** | VBS использует OBS как **backup storage**: backup и реплики лежат в **бакетах OBS** |

> [!example]- Слайд 17
> ![Volume Backup Service-1797223916951.webp](../attachments/Volume%20Backup%20Service-1797223916951.webp)

---

## 3. Basic Operations

### 3.1 Процесс и роли
###### Слайды 18–19

| Этап | Задачи | Кто |
|---|---|---|
| **Подготовка** | Подготовить окружение | Operation admin, O&M admin, VDC admin, agent admin |
| **Настройка** | Настроить **репликацию внутри региона** и **восстановление в другой AZ** | **O&M administrator** |
| **Создание** | **Запросить место**, создать **периодическую задачу backup**, вручную запустить политику backup, вручную запустить политику репликации | VDC admin, VDC operator |
| **Использование** | **Создать диск** из backup, восстановить на **исходный** диск, на **другой** диск | VDC admin, VDC operator |
| **Управление** | Управлять **backup и репликами**, **политиками**, **задачами** | VDC admin, VDC operator, O&M admin |

> [!TIP]
> **Как запомнить**
>
> **Подготовка → Настройка → Создание → Использование → Управление.**

> [!example]- Слайды 18–19
> ![Volume Backup Service-1797223925141.webp](../attachments/Volume%20Backup%20Service-1797223925141.webp)
> ![Volume Backup Service-1797223931479.webp](../attachments/Volume%20Backup%20Service-1797223931479.webp)

---

### 3.2 Операции в консоли
###### Слайды 20–27

Всё в **Cloud Backup Console → Volume Backup Service**, вкладки **Backups · Policies · Tasks**.

| Операция | Где | Детали |
|---|---|---|
| **Запросить место** (20) | Backups → **Apply for Space** | При первом использовании или нехватке места. Место — для **backup и реплик**. Можно и **освободить** лишнее место для других. 1 / 2 / 5 ТБ или своё |
| **Создать политику** (21) | Policies → **Create** | Имя, **AZ**, срок действия. **Incremental-политика**: время (интервал **≥ 1 часа**), период (день/неделя/месяц/год), **хранение** (по времени / **по количеству** 30, 90, 180, 365 / бессрочно). **Full-политика**: позже / сейчас |
| **Создать VBS backup** (22) | Backups → **Create VBS Backup** | Выбрать диски. **К одной политике — до 64 EVS-дисков**; диск, привязанный к другой политике, переносится в новую. **Auto backup** (привязка к политике) и/или **Back up now** (incremental или full) |
| **Запустить политику вручную** (23) | Policies → **Execute** | **Incremental Backup, Full Backup или Replication** (вне расписания) |
| **Восстановить** (24) | Backups → **Create Disk** или **Restore** | Create Disk: новый диск с данными на момент backup. Restore: на **исходный** или **другой** диск |
| **Смотреть backup/реплики** (25) | Backups → ▸ | Детали backup (имя, ID, статус, AZ, статус репликации) и диска |
| **Управлять политиками** (26) | Policies → ▸ / **More** | Смотреть, **изменить, удалить**, менять **статус и срок действия** |
| **Управлять задачами** (27) | **Tasks** | Статус задач **backup, репликации, восстановления и удаления** за **последние 30 дней** |

> [!example]- Слайды 20–27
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

> [!question]- 1. (Несколько ответов) Как в VBS восстановить диск из backup или реплики? A. Создать диск из backup или реплики · B. Восстановить данные на другой диск · C. Реплицировать данные на новый диск · D. Восстановить данные на исходный диск (слайд 28)
> **A, B, D.** «Реплицировать на новый диск» — не способ восстановления: репликация копирует **backup** на удалённое хранилище, а не на диски.

> [!question]- 2. Что копирует VBS и чем он отличается от CSBS?
> VBS копирует **отдельные EVS-диски**. CSBS — **сервер целиком** (все диски и конфигурацию) согласованно.

> [!question]- 3. Full vs incremental backup?
> Full копирует **все** данные. Incremental — только изменённые **с последнего full или incremental**.

> [!question]- 4. Что такое «copies» в VBS?
> **Backup** (от full и incremental) **плюс реплики** (от репликации).

> [!question]- 5. Зачем Karbor удаляет предыдущий snapshot после успешного backup?
> Нужен только **последний snapshot** как база для следующего incremental; старый удаляется, чтобы не занимать место.

> [!question]- 6. Как eBackup получает данные при backup?
> **Монтирует snapshot тома** из production storage и читает full или incremental данные.

> [!question]- 7. Где развёрнуты Karbor и CSBS-VBS Console?
> Console: **2 tenant-узла ManageOne на уровне Global**. Karbor: **3 ВМ на уровне Region**.

> [!question]- 8. Правило развёртывания eBackup Server&Proxy?
> **Минимум 2 физ. сервера на AZ** с HA; **один комплект на FusionStorage**; **VBS и CSBS могут делить** его на одной площадке.

> [!question]- 9. Задержка между production storage и Server&Proxy?
> **Меньше 2 мс**, и они должны быть **в одном DC**.

> [!question]- 10. Требования к задержке для backup storage level-1?
> **NAS ≤ 2 мс**, **OBS ≤ 20 мс**.

> [!question]- 11. Куда можно восстановить VBS backup?
> На **исходный, другой или новый** том.

> [!question]- 12. Максимум EVS-дисков в одной политике?
> **64**.

> [!question]- 13. Минимальный интервал между backup по расписанию?
> **1 час**.

> [!question]- 14. Что можно запустить в политике вручную?
> **Incremental backup, full backup, replication**.

> [!question]- 15. За сколько дней вкладка Tasks хранит историю?
> **30 дней** (backup, репликация, восстановление, удаление).

> [!question]- 16. Кто настраивает репликацию внутри региона и восстановление в другой AZ?
> **O&M administrator**.

---

## Шпаргалка перед экзаменом

> [!SUCCESS]
> **Главное**
>
> - **VBS** = backup **EVS-дисков**; восстановление на исходный/другой/новый диск; из backup — диски или **образы**.
> - Понятия: **full**, **incremental** (с последнего full или incremental), **replication** (на удалённое хранилище в этом или другом регионе), **copies** = backup + реплики.
> - Сценарии: атака, удаление, неудачное обновление, падение сервера, **создание сервера (образ)**, **долгое удалённое хранение**, **отказ AZ**.
> - Выгоды: **просто · гибко и эффективно · экономично**; backup и восстановление в один клик.
> - Backup: Console → Karbor → Cinder → **Cinder Driver делает snapshot** → **eBackup Driver** → **eBackup монтирует snapshot** → пишет в backup storage → Karbor **удаляет прошлый snapshot**.
> - Восстановление: backup storage → eBackup → целевой том. Репликация: backup storage AZ1 → AZ2.
> - Слои: ManageOne (Console) → **Karbor** → **FusionSphere OpenStack** → EVS → production / eBackup / backup storage.
> - Развёртывание: Console **2 узла Global** · Karbor **3 ВМ Region** · eBackup **≥ 2 физ. сервера на AZ** (HA, общий для VBS и CSBS).
> - Задержки: production ↔ eBackup **< 2 мс, один DC** · NAS **≤ 2 мс** · OBS **≤ 20 мс**.
> - Консоль: **Место → Политика (интервал ≥ 1 ч, хранение 30/90/180/365) → Backup (≤ 64 диска на политику) → Запуск вручную → Restore / Create disk → Tasks (30 дней)**.
> - Процесс: **Подготовка → Настройка (O&M admin) → Создание → Использование → Управление**.

---

## Acronyms

| Acronym | Meaning |
|---|---|
| VBS | Volume Backup Service — backup дисков |
| EVS | Elastic Volume Service — облачные диски |
| CSBS | Cloud Server Backup Service |
| OBS | Object Storage Service |
| NAS | Network Attached Storage |
| S3 | Simple Storage Service (протокол объектного хранилища) |
| FC SAN | Fibre Channel Storage Area Network |
| PM | Physical Machine — физический сервер |
| VM | Virtual Machine — виртуальная машина |
| HA | High Availability |
| AZ | Availability Zone |
| DC | Data Center |
| VDC | Virtual Data Center |
| O&M | Operations and Maintenance — эксплуатация |
| HCS | Huawei Cloud Stack |
