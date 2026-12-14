---
tags: [huawei, cloud, dr, backup, chapter-2, csbs, karbor, ebackup, hcs]
source: "Cloud Server Backup Service"
---

# Chapter 2 — Cloud Server Backup Service (CSBS)

> [!NOTE]
> **Источник**
>
> [02 Cloud Server Backup Service](../Presentations/02%20Cloud%20Server%20Backup%20Service.md) (25 слайдов + обложка)
> Номера ниже — номера слайдов. Под каждым разделом есть свёрнутый блок с картинкой слайда.

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Объяснить, **что копирует CSBS** (ECS/BMS: конфигурация + системные и дата-диски), и перечислить его **функции**
> 2. Сопоставить **сценарии отказов** с восстановлением CSBS (атака, удаление, неудачное обновление, падение сервера, отказ AZ, отказ региона)
> 3. Нарисовать **логическую архитектуру**: Console → **Karbor** → Nova/Cinder → **eBackup** → backup storage
> 4. Пройти по потокам **backup, restore, репликации внутри региона и между регионами**
> 5. Описать **application backup** (файлы, БД) и шаги в консоли для backup **SQL Server**
>
> Нужно знать заранее: RPO/RTO и строку CSBS/VBS из сравнения сервисов в [Chapter 1](<Chapter 1.md#51-сравнение-сервисов>).

## Содержание
1. [1. Functions and Applicable Scenarios](#1-functions-and-applicable-scenarios) — слайды 2–7
   - [1.1 Что такое CSBS](#11-что-такое-csbs)
   - [1.2 Функции](#12-функции)
   - [1.3 Сценарии применения](#13-сценарии-применения)
2. [2. Logical Architecture and Technical Details](#2-logical-architecture-and-technical-details) — слайды 8–15
   - [2.1 Логическая архитектура](#21-логическая-архитектура)
   - [2.2 Поток backup](#22-поток-backup)
   - [2.3 Поток восстановления](#23-поток-восстановления)
   - [2.4 Репликация внутри региона](#24-репликация-внутри-региона)
   - [2.5 Репликация между регионами](#25-репликация-между-регионами)
   - [2.6 Связанные сервисы](#26-связанные-сервисы)
   - [2.7 Технологии application backup](#27-технологии-application-backup)
3. [3. Basic Operations](#3-basic-operations) — слайды 16–24
   - [3.1 Вход в CSBS и создание политики](#31-вход-в-csbs-и-создание-политики)
   - [3.2 Application backup: SQL Server по шагам](#32-application-backup-sql-server-по-шагам)
4. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом) · [Acronyms](#acronyms)

---

## 1. Functions and Applicable Scenarios

### 1.1 Что такое CSBS
###### Слайды 2–5

> [!IMPORTANT]
> **Определение**
>
> **Cloud Server Backup Service (CSBS)** создаёт резервные копии **конфигурации** и **данных системных и дата-дисков** **Elastic Cloud Server (ECS)** и **Bare Metal Server (BMS)** и восстанавливает из них данные сервисов, обеспечивая корректность и сохранность данных и сервисов.

- CSBS копирует **сервер целиком** (все диски вместе, согласованно). Для **одного диска** есть VBS ([Chapter 3](<Chapter 3.md>)).

> [!example]- Слайды 2–5
> ![Cloud Server Backup Service-1797223558708.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223558708.webp)
> ![Cloud Server Backup Service-1797223566258.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223566258.webp)
> ![Cloud Server Backup Service-1797223573688.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223573688.webp)
> ![Cloud Server Backup Service-1797223580670.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223580670.webp)

---

### 1.2 Функции
###### Слайд 6

- **Backup серверов и дисков**
- Backup **по политикам**
- **Умная привязка серверов** (сервера привязываются к политике автоматически)
- **Управление данными backup**
- **Репликация** backup **внутри региона и между регионами**
- **Восстановление в другом регионе** — в исходный или другой регион
- **Восстановление** данных сервера из backup или реплик
- **Создание ECS** из backup или реплик
- **Управление задачами**

> [!example]- Слайд 6
> ![Cloud Server Backup Service-1797223587028.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223587028.webp)

---

### 1.3 Сценарии применения
###### Слайд 7

| Сценарий | Что делает CSBS |
|---|---|
| **Атака хакеров / вирус** | Восстанавливает сервер на **последний backup до атаки** |
| **Ошибочное удаление данных** | Восстанавливает на точку **до удаления** |
| **Ошибка при обновлении приложения** | Восстанавливает на точку **до обновления** |
| **Падение сервера** | Восстанавливает данные дисков на **тот же или другой сервер** |
| **Отказ локального AZ** | Восстанавливает данные **в других AZ** из **реплик** |
| **Отказ локального региона** | Восстанавливает данные **в других регионах** из **реплик**; после восстановления исходного региона реплики можно вернуть туда |

> [!TIP]
> **Как запомнить**
>
> Первые 4 строки — **логические сбои** (помогает только backup: DR скопировал бы и ошибку). Последние 2 — **отказ площадки**, решается **репликами** (другой AZ или регион).

> [!example]- Слайд 7
> ![Cloud Server Backup Service-1797223594401.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223594401.webp)

---

## 2. Logical Architecture and Technical Details

### 2.1 Логическая архитектура
###### Слайды 8–9

```
Tenant → CSBS-VBS Console → Karbor ─┬─ Nova
                                    └─ Cinder ─┬─ Cinder Driver  → Production storage
                                               └─ eBackup Driver → eBackup Server&Proxy → Backup storage
```

| Компонент | Роль |
|---|---|
| **CSBS-VBS Console** | Одна консоль **для CSBS и VBS**: тенант создаёт политики, backup, восстановление |
| **Karbor** | Сервис OpenStack для **оркестрации защиты данных**: получает задачи от консоли и управляет Nova и Cinder |
| **Nova** | Compute в OpenStack: даёт информацию о **сервере** (ECS) |
| **Cinder** | Блочное хранилище OpenStack: управляет **дисками (томами)** |
| **Cinder Driver** | Работает с **production storage** (например, создаёт snapshot) |
| **eBackup Driver** | Backup-драйвер Cinder, передаёт задачу в eBackup |
| **eBackup Server & Proxy** | **ПО резервного копирования** Huawei: читает данные из production storage и пишет в backup storage |
| **Production storage** | Где живут диски серверов |
| **Backup storage** | Где хранятся копии (например, OBS) |

> [!TIP]
> **Как запомнить**
>
> **Console → Karbor → Cinder → eBackup → Backup storage.** Karbor — «дирижёр», eBackup — «грузчик» данных.

> [!example]- Слайды 8–9
> ![Cloud Server Backup Service-1797223603397.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223603397.webp)
> ![Cloud Server Backup Service-1797223610350.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223610350.webp)

---

### 2.2 Поток backup
###### Слайд 10

| Шаг | Управление / данные |
|---|---|
| 1 | Тенант запускает backup в **CSBS-VBS Console** |
| 2 | Консоль передаёт задачу в **Karbor** |
| 3.1 / 3.2 | Karbor вызывает **Nova** (сервер) и **Cinder** (диски) |
| 4–5 | Cinder → **Cinder Driver** → **production storage** (готовит данные диска, например snapshot) |
| 6–7 | Cinder → **eBackup Driver** → **eBackup Server&Proxy** |
| 8 | **Данные**: eBackup читает из **production storage** |
| 9 | **Данные**: eBackup пишет в **backup storage** |
| 10 | Результат возвращается через Cinder в Karbor |

> [!NOTE]
> На слайде только пронумерованные стрелки. Смысл шагов — это прочтение схемы.

> [!example]- Слайд 10
> ![Cloud Server Backup Service-1797223616173.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223616173.webp)

---

### 2.3 Поток восстановления
###### Слайд 11

| Шаг | Управление / данные |
|---|---|
| 1–2 | Тенант → **Console** → **Karbor** |
| 3.1 / 3.2 | Karbor → **Nova** и **Cinder** |
| 3.2 / 3.3 | Cinder → **eBackup Driver** → **eBackup Server&Proxy** |
| 4 | **Данные**: eBackup **читает из backup storage** |
| 5 | **Данные**: eBackup **пишет в production storage** |
| 6 | Karbor завершает задачу |

Восстановление — это **backup наоборот**: данные идут **backup storage → eBackup → production storage**.

> [!example]- Слайд 11
> ![Cloud Server Backup Service-1797223622535.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223622535.webp)

---

### 2.4 Репликация внутри региона
###### Слайд 12

Реплицирует backup из **AZ1** в **AZ2** того же региона.

1. Тенант создаёт **политику репликации** в CSBS-VBS Console.
2. Консоль передаёт задачу репликации в **Karbor** по расписанию backup.
3. Karbor вызывает **Cinder import API**: импортирует записи репликации и формирует новые записи backup.
4. Karbor через Cinder и **eBackup driver** передаёт задачу на backup server и proxy.
5. **eBackup Server&Proxy читает** данные из **локального backup storage** (AZ1).
6. **eBackup Server&Proxy пишет** их в **удалённый backup storage** (AZ2).

> [!example]- Слайд 12
> ![Cloud Server Backup Service-1797223630246.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223630246.webp)

---

### 2.5 Репликация между регионами
###### Слайд 13

Два региона, в каждом свои **Karbor, Nova, Cinder, eBackup и backup storage**.

| Шаг | Что происходит |
|---|---|
| 1–2 | Тенант → **Console**, задача уходит в **Karbor региона 1** |
| 3 | Karbor (R1) → Cinder (R1) |
| 4 | **Karbor (R1) → Karbor (R2)** |
| 5–6 | Karbor (R2) → Cinder → **eBackup Driver (R2)** → eBackup Server&Proxy (R2) |
| 7 | eBackup (R2) связывается с eBackup (R1) |
| 8 | **Данные**: backup storage (R1) → eBackup (R1) → eBackup (R2) → backup storage (R2) |

> [!TIP]
> **Как запомнить**
>
> Внутри региона: **один Karbor**, данные AZ1 → AZ2. Между регионами: **Karbor говорит с Karbor**, потом **eBackup с eBackup**.

> [!example]- Слайд 13
> ![Cloud Server Backup Service-1797223639057.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223639057.webp)

---

### 2.6 Связанные сервисы
###### Слайд 14

| Сервис | Связь с CSBS |
|---|---|
| **ECS** | Backup **EVS-дисков** ECS, восстановление на эти диски или **создание нового ECS** для возврата данных. Из backup можно **создать образ** для быстрого восстановления окружения |
| **BMS** | Backup **EVS-дисков** BMS и восстановление при потере или порче данных |
| **OBS** | **Хранит backup и реплики** |

> [!example]- Слайд 14
> ![Cloud Server Backup Service-1797223648190.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223648190.webp)

---

### 2.7 Технологии application backup
###### Слайд 15

| Технология | Описание |
|---|---|
| **Backup файловой системы** | Backup **неструктурированных файлов** в Windows и Linux (**SUSE, Red Hat, Kylin, EulerOS**) |
| **Backup БД** | **Горячий backup** и восстановление **Oracle RAC, MySQL, SQL Server, Dameng** — онлайн-защита основных БД |
| **Self-help push-установка клиентов** | Тенант ставит на хост **client assistant**; хост проходит аутентификацию в **IAM** и **обнаруживается автоматически**. Затем тенант **push-ем** ставит клиент приложения: система сама подбирает пакет, ставит и настраивает |
| **Self-service backup** | Тенант выбирает источник данных и задаёт **политику**; система выполняет её автоматически |
| **Self-service восстановление** | Тенант выбирает **точку во времени** и восстанавливает на **исходный или другой хост** **без администратора** — короче **RTO** |

> [!example]- Слайд 15
> ![Cloud Server Backup Service-1797223655030.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223655030.webp)

---

## 3. Basic Operations

### 3.1 Вход в CSBS и создание политики
###### Слайды 16–18

- **GUI**: войти в **ManageOne Operation Portal** (в B2B — **ManageOne Tenant Portal**) как тенант → **Console** → **Cloud Server Backup Service**.
- В **Cloud Backup Console** есть **Dashboard, Volume Backup Service, Cloud Server Backup Service**; на странице CSBS вкладки **Backups · Policies · Tasks**.
- **Policies → Create**: имя, **AZ**, **срок действия** (бессрочно / по дням / до даты), **умная привязка серверов** (позже / сейчас), **политика инкрементального backup** (статус, время…). Подробности — в *Cloud Server Backup Service Lab Guide*.

> [!example]- Слайды 16–18
> ![Cloud Server Backup Service-1797223662670.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223662670.webp)
> ![Cloud Server Backup Service-1797223669420.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223669420.webp)
> ![Cloud Server Backup Service-1797223675900.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223675900.webp)

---

### 3.2 Application backup: SQL Server по шагам
###### Слайды 19–24

| Шаг | Что делаем |
|---|---|
| **1. Установить client assistant** (19) | **Client Resource Management** → скачать пакет client assistant → загрузить на ECS → распаковать → **`install.bat`** (ввести IP и **activation code**) → **`start.bat`**. Когда хост обнаружен — **Install**, тип БД **SQLServer** |
| **2. Запросить место** (20) | **Database Backup → Backups → Apply for Space** (1 / 2 / 5 ТБ или своё) |
| **3. Зарегистрировать БД** (21) | **Databases/Instances → Register Database**: тип SQL Server, сервер, тип регистрации (**instance или database**), **Authenticate** → **Test** → статус **Authenticated** → выбрать БД → OK |
| **4. Создать политику** (22) | **Policies → Create**: тип SQL Server, **incremental, full и log backup**; дополнительно — **шифрование хранилища** и **ограничение трафика** |
| **5. Привязать БД** (23) | Выбрать политику → **Bind Database** → БД SQL Server → OK. Ждать расписания или сделать **backup вручную** |
| **6. Восстановить** (24) | **Backups → Restore**: БД, целевой хост, **пути data- и log-файлов**, имя восстановленной БД → Next → **перезаписать БД с тем же именем**, **свой скрипт** → Finish. Статус — на вкладке **Task** |

**Режимы аутентификации (слайд 21)**

| Режим | Параметры |
|---|---|
| **SQL Server Authentication** | **Логин и пароль** экземпляра |
| **Windows Authentication** | Без параметров, просто **OK** |

> [!TIP]
> **Как запомнить**
>
> **Установить → Место → Регистрация → Политика → Привязка → Восстановление.**

> [!example]- Слайды 19–24
> ![Cloud Server Backup Service-1797223681878.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223681878.webp)
> ![Cloud Server Backup Service-1797223688871.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223688871.webp)
> ![Cloud Server Backup Service-1797223694816.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223694816.webp)
> ![Cloud Server Backup Service-1797223701494.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223701494.webp)
> ![Cloud Server Backup Service-1797223708788.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223708788.webp)
> ![Cloud Server Backup Service-1797223716156.webp](../attachments/Cloud%20Server%20Backup%20Service-1797223716156.webp)

---

## Quiz

> [!question]- 1. (Верно или нет) CSBS не умеет делать backup BMS. (слайд 25)
> **Неверно.** CSBS делает backup и **ECS, и BMS** (EVS-диски BMS).

> [!question]- 2. Что копирует CSBS?
> **Конфигурацию** и данные **системных и дата-дисков** ECS или BMS.

> [!question]- 3. Какой компонент OpenStack оркестрирует задачи CSBS?
> **Karbor**: получает задачи от CSBS-VBS Console и вызывает Nova и Cinder.

> [!question]- 4. Какой компонент реально переносит данные backup?
> **eBackup Server & Proxy**: читает из production storage и пишет в backup storage (при восстановлении — наоборот).

> [!question]- 5. Поток данных при восстановлении?
> **Backup storage → eBackup Server&Proxy → production storage**.

> [!question]- 6. Какие компоненты общаются между регионами при cross-region репликации?
> **Karbor ↔ Karbor** (управление) и **eBackup ↔ eBackup** (данные).

> [!question]- 7. Сервер заражён вирусом. Поможет CSDR? А CSBS?
> CSDR реплицирует и заражённые данные — не поможет. **CSBS** вернёт сервер на **последний backup до атаки**.

> [!question]- 8. Отказал локальный AZ. Как CSBS восстановит данные?
> Из **реплик** в другом AZ (репликация внутри региона).

> [!question]- 9. Где хранятся backup и реплики CSBS?
> В **OBS** (backup storage).

> [!question]- 10. Какие БД поддерживает application backup CSBS?
> **Oracle RAC, MySQL, SQL Server, Dameng** (горячий backup).

> [!question]- 11. Какие Linux перечислены для backup файловой системы?
> **SUSE, Red Hat, Kylin, EulerOS** (плюс Windows).

> [!question]- 12. Как self-service восстановление сокращает RTO?
> Тенант сам восстанавливает точку во времени на исходный или другой хост **без участия администратора**.

> [!question]- 13. Где открыть CSBS в GUI?
> **ManageOne Operation Portal** (Tenant Portal в B2B) → **Console** → **Cloud Server Backup Service**.

> [!question]- 14. Какие типы backup может содержать политика для SQL Server?
> **Incremental, full и log**.

> [!question]- 15. Два режима аутентификации SQL Server?
> **SQL Server authentication** (логин + пароль) и **Windows authentication** (без параметров).

---

## Шпаргалка перед экзаменом

> [!SUCCESS]
> **Главное**
>
> - **CSBS** = backup **всего ECS/BMS** (конфиг + системный + дата-диски). Один диск → **VBS**.
> - Функции: backup серверов/дисков · **по политикам** · умная привязка серверов · **репликация внутри/между регионами** · восстановление в другом регионе · восстановление из backup или реплики · **создание ECS из backup** · задачи.
> - Сценарии: атака/вирус, удаление, неудачное обновление, падение сервера → **восстановление на точку**; отказ AZ / региона → **реплики**.
> - Архитектура: **CSBS-VBS Console → Karbor → Nova + Cinder → Cinder Driver (production storage) + eBackup Driver → eBackup Server&Proxy → backup storage**.
> - Данные backup: production → eBackup → backup storage. Восстановление — наоборот.
> - Репликация в регионе: **backup storage AZ1 → eBackup → backup storage AZ2**. Между регионами: **Karbor↔Karbor**, **eBackup↔eBackup**.
> - Связи: **ECS, BMS** (EVS-диски), **OBS** хранит backup и реплики.
> - App backup: файлы (Windows, SUSE/Red Hat/Kylin/EulerOS); горячий backup БД (**Oracle RAC, MySQL, SQL Server, Dameng**); **client assistant** + IAM; self-service backup и восстановление.
> - Вход: **ManageOne Operation Portal** → Console → CSBS (вкладки Backups / Policies / Tasks).
> - SQL Server: **клиент → место → регистрация БД → политика (incr/full/log) → привязка → восстановление**.

---

## Acronyms

| Acronym | Meaning |
|---|---|
| CSBS | Cloud Server Backup Service — backup облачных серверов |
| VBS | Volume Backup Service — backup дисков |
| ECS | Elastic Cloud Server — облачный сервер |
| BMS | Bare Metal Server — физический сервер |
| EVS | Elastic Volume Service — облачные диски |
| OBS | Object Storage Service — объектное хранилище |
| AZ | Availability Zone — зона доступности |
| IAM | Identity and Access Management |
| RAC | Real Application Clusters (Oracle) |
| B2B | Business to Business |
| RTO | Recovery Time Objective |
