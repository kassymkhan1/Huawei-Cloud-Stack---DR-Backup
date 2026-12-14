---
tags: [huawei, cloud, dr, ha, chapter-5, csha, hypermetro, quorum, ereplication, hcs]
source: "Cloud Server High Availability"
---

# Chapter 5 — Cloud Server High Availability (CSHA)

> [!NOTE]
> **Источник**
>
> [05 Cloud Server High Availability](../Presentations/05%20Cloud%20Server%20High%20Availability.md) (42 слайда + обложка)
> Номера ниже — номера слайдов. Под каждым разделом есть свёрнутый блок с картинкой слайда.

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Дать определение **CSHA** (HA для **ECS** между **DC в одном городе / двумя AZ**) и перечислить его **ограничения и ключевые метрики**
> 2. Описать **логическую архитектуру**: площадка арбитража, ManageOne + CSHA Console, **BCManager eReplication**, хранилище **HyperMetro**
> 3. Объяснить **запись и чтение в HyperMetro**, **сетевое DR-переключение**, **автоматический failover** и **9 случаев арбитража quorum**
> 4. Пройти **процесс работы**: подготовка → настройка production ECS → DR ECS → экземпляр → политика → DR-операции → управление
> 5. Объяснить **planned migration, live (hot) migration, fault recovery и reprotection**, **статусы** экземпляра и репликации
>
> Нужно знать заранее: столбец CSHA из сравнения в [Chapter 1](<Chapter 1.md#51-сравнение-сервисов>) и CSHA + CSDR из [Chapter 4](<Chapter 4.md#34-csha--csdr-geo-redundant-dr>).

## Содержание
1. [1. CSHA Overview](#1-csha-overview) — слайды 2–9
   - [1.1 Определение и сценарии](#11-определение-и-сценарии)
   - [1.2 Ограничения](#12-ограничения)
   - [1.3 Связанные сервисы и метрики](#13-связанные-сервисы-и-метрики)
2. [2. Technical Details](#2-technical-details) — слайды 10–20
   - [2.1 Логическая архитектура](#21-логическая-архитектура)
   - [2.2 Хранилище HyperMetro](#22-хранилище-hypermetro)
   - [2.3 Запись и чтение в HyperMetro](#23-запись-и-чтение-в-hypermetro)
   - [2.4 Сетевое DR-переключение](#24-сетевое-dr-переключение)
   - [2.5 Автоматический failover](#25-автоматический-failover)
   - [2.6 Политики арбитража в режиме quorum server](#26-политики-арбитража-в-режиме-quorum-server)
   - [2.7 Потоки сервиса](#27-потоки-сервиса)
3. [3. Operation Process](#3-operation-process) — слайды 21–39
   - [3.1 Процесс и роли](#31-процесс-и-роли)
   - [3.2 Настройка DR для production ECS (имя NIC)](#32-настройка-dr-для-production-ecs-имя-nic)
   - [3.3 DR ECS и экземпляры сервиса](#33-dr-ecs-и-экземпляры-сервиса)
   - [3.4 Политика восстановления](#34-политика-восстановления)
   - [3.5 DR-операции](#35-dr-операции)
   - [3.6 Управление экземплярами](#36-управление-экземплярами)
4. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом) · [Acronyms](#acronyms)

---

## 1. CSHA Overview

### 1.1 Определение и сценарии
###### Слайды 2–6

> [!IMPORTANT]
> **Определение**
>
> **Cloud Server High Availability (CSHA)** даёт **HA-защиту ECS между DC в одном городе** (два AZ одного региона). При катастрофе в production-центре сервисы защищённых ECS **автоматически или вручную** переключаются в DR-центр.

Пять свойств (слайд 5): **active-active хранилище · DR управления · согласованность данных · прозрачность для приложений · автоматическое/ручное переключение**.

**Сценарии (слайд 6)**: **катастрофа в production-центре** и **плановая остановка**. Схема: Internet → GSLB → EIP1 (production, **Region 1 AZ1, active**) / EIP2 (DR-центр, **AZ2, standby**) → ELB → WEB/APP/DB ECS; **CSHA protection синхронизирует данные** на DR-серверы.

> [!TIP]
> **Как запомнить**
>
> **CSHA = один город, один регион, два AZ, только ECS, RPO 0.** (CSDR = два региона.)

> [!example]- Слайды 2–6
> ![Cloud Server High Availability-1797224286528.webp](../attachments/Cloud%20Server%20High%20Availability-1797224286528.webp)
> ![Cloud Server High Availability-1797224301249.webp](../attachments/Cloud%20Server%20High%20Availability-1797224301249.webp)
> ![Cloud Server High Availability-1797224307213.webp](../attachments/Cloud%20Server%20High%20Availability-1797224307213.webp)
> ![Cloud Server High Availability-1797224313044.webp](../attachments/Cloud%20Server%20High%20Availability-1797224313044.webp)
> ![Cloud Server High Availability-1797224318991.webp](../attachments/Cloud%20Server%20High%20Availability-1797224318991.webp)

---

### 1.2 Ограничения
###### Слайд 7

- Защищает **ECS, а не приложения** на них.
- EVS-диски ECS **одного экземпляра CSHA** должны быть с **одной СХД**.
- ECS с общим **shared-диском** должны быть в **одном экземпляре**.
- Production ECS и DR ECS должны быть в **одном проекте**.
- Для **hot migration** compute-узлы должны соответствовать ограничениям *Migrating a VM*.
- **Нельзя защитить часть дисков**: защищаются все EVS-диски ECS; **новый диск нужно защитить вручную**.
- В active-active на **распределённом блочном хранилище** Huawei: если падает узел кластера репликации, защищённый CSHA ECS **в том же AZ** недоступен.
- **Автоматический failover — только при отказе всей площадки**: controller-узел, **все** compute-узлы **и** репликация active-active хранилища. Сбой сети сервиса или **части** compute-узлов failover **не запускает** (сервис может прерваться).
- **CSHA ↛ CSHA+CSDR** и **CSHA+CSDR ↛ CSHA**: тип защиты **менять нельзя**.

> [!example]- Слайд 7
> ![Cloud Server High Availability-1797224337218.webp](../attachments/Cloud%20Server%20High%20Availability-1797224337218.webp)

---

### 1.3 Связанные сервисы и метрики
###### Слайды 8–9

| Сервис | Роль |
|---|---|
| **ECS** | Создание **production и DR ECS** |
| **EVS** | Диски для production и DR ECS (CSHA создаёт DR EVS-диски и настраивает active-active) |

| Метрика | Значение |
|---|---|
| **RPO** | **0** |
| Макс. **ECS в экземпляре** | **64** (= макс. пар в consistency group СХД) |
| Макс. **EVS-дисков в экземпляре** | **256** (по той же причине) |
| Макс. **экземпляров в системе** | **512** |

> [!TIP]
> **Как запомнить**
>
> **64 · 256 · 512**: каждое число в 4 раза или в 2 раза больше предыдущего.

> [!example]- Слайды 8–9
> ![Cloud Server High Availability-1797224344843.webp](../attachments/Cloud%20Server%20High%20Availability-1797224344843.webp)
> ![Cloud Server High Availability-1797224351088.webp](../attachments/Cloud%20Server%20High%20Availability-1797224351088.webp)

---

## 2. Technical Details

### 2.1 Логическая архитектура
###### Слайды 10–11

Слои между **Region1.AZ1** и **Region1.AZ2**: сеть (переключение трафика между площадками) · облачный DR (связь **Layer 2**, cross-AZ HA управления Global + Region) · **FusionSphere OpenStack cross-AZ** · вычисления (**переключение ECS между площадками**) · хранение (**без потерь за счёт HyperMetro**). За всем следит **площадка арбитража**.

| Компонент | Функция | Развёртывание |
|---|---|---|
| **CSHA storage arbitration service** | **Арбитраж HyperMetro** для СХД при **разрыве** | Физ. серверы или **ВМ FusionCompute** на уровне Region **и на третьей площадке** |
| **Cross-AZ HA arbitration service для управления** | Определяет отказы площадок с компонентами управления и другими cross-AZ компонентами | Физ. серверы или ВМ FusionCompute на уровне Region и третьей площадке |
| **CSHA Console** | Консоль сервиса | **Статический сервер ManageOne** |
| **OceanStor BCManager eReplication** | **Сервер CSHA**: принимает запросы от консоли | **2 ВМ на уровне Global** |
| **Storage** | Даёт **LUN HyperMetro** и монтирует их к production или DR ECS | **В AZ** |

> [!example]- Слайды 10–11
> ![Cloud Server High Availability-1797224358629.webp](../attachments/Cloud%20Server%20High%20Availability-1797224358629.webp)
> ![Cloud Server High Availability-1797224369303.webp](../attachments/Cloud%20Server%20High%20Availability-1797224369303.webp)

---

### 2.2 Хранилище HyperMetro
###### Слайд 12

- Приложения и БД работают на ВМ в основном DC (**AZ1**). I/O от БД идут **сразу на две СХД** (AZ1 и AZ2) и возвращаются в ВМ: **зеркалирование в реальном времени**.
- Защищаемые объекты (системные + дата-диски) собраны в **consistency group**.
- В норме **оба LUN (production и DR) подключены к production ECS**. У **DR ECS томов нет**, поэтому его **нельзя запустить**.

> [!example]- Слайд 12
> ![Cloud Server High Availability-1797224376259.webp](../attachments/Cloud%20Server%20High%20Availability-1797224376259.webp)

---

### 2.3 Запись и чтение в HyperMetro
###### Слайды 13–14

**Запись (слайд 13)**

1. Хост отправляет запись в **модуль обработки I/O HyperMetro**.
2. Локальная СХД берёт **локальную optimistic lock** и пишет **лог** (только адрес, без данных).
3. Модуль пишет данные в **кэши локального и удалённого** LUN **одновременно**; удалённая сторона тоже берёт свою блокировку (3.1, 3.2).
4. Оба кэша возвращают результат.
5. Итог:
   - **Обе успешно** → лог **удаляется**.
   - **Одна не смогла** → лог превращается в **DCL** (data change log — разница между локальным и удалённым LUN); **пара разрывается**, статус **To be synchronized**; I/O идут только на успешную сторону; неуспешная перестаёт обслуживать хост. В фоне по **DCL** данные досинхронизируются, и HyperMetro восстанавливается.
6. Модуль возвращает хосту **успех**.

**Чтение (слайд 14)**: хост читает через модуль с **локальной** СХД; если она не работает, модуль читает с **удалённой** и возвращает данные.

> [!TIP]
> **Как запомнить**
>
> Запись = **блокировка → лог → запись в обе → удалить лог** (или **лог → DCL → разрыв → досинхронизация**). Чтение = **сначала локально, при сбое — удалённо**.

> [!example]- Слайды 13–14
> ![Cloud Server High Availability-1797224383979.webp](../attachments/Cloud%20Server%20High%20Availability-1797224383979.webp)
> ![Cloud Server High Availability-1797224390719.webp](../attachments/Cloud%20Server%20High%20Availability-1797224390719.webp)

---

### 2.4 Сетевое DR-переключение
###### Слайд 15

- Используется решение **active/standby сетевых выходов (egress)**.
- Выходы production и DR — **active/standby** в одну внешнюю сеть. **Маршрутизация по приоритету**: высокий приоритет — в production, низкий — в DR; если production недоступен, пакеты автоматически идут в DR.
- Production и DR используют **один VPC в двух AZ** (VPC1, Subnet1).
- NIC production и DR ECS в одном VPC. При отказе площадки **NIC production ECS переносится на DR ECS**, и тот получает **тот же приватный и публичный IP**. Клиенты продолжают ходить по **тому же IP**.

> [!example]- Слайд 15
> ![Cloud Server High Availability-1797224397960.webp](../attachments/Cloud%20Server%20High%20Availability-1797224397960.webp)

---

### 2.5 Автоматический failover
###### Слайд 16

В основном и резервном DC есть **Quorum Monitor**, **BCManager eReplication** (active / standby), management-узел FusionSphere OpenStack, compute-узлы (KVM) и СХД. **Quorum Server** в **третьем DC** связан с обоими по Layer 3. Heartbeat: **Quorum Monitor heartbeat** и **HA heartbeat**.

1. eReplication в реальном времени следит за **статусом арбитража** площадок. Если **все службы арбитража площадки** отказали, проверяет площадку целиком.
2. Проверяет **канал репликации СХД** каждого экземпляра CSHA и **все compute-узлы AZ**. **Всё отказало** → отказ площадки → **автоматический failover**. Иначе → **частичный отказ**, **без автоматического failover**.

При частичном отказе ВМ можно **вручную** переключить на DR-площадку.

> [!example]- Слайд 16
> ![Cloud Server High Availability-1797224406313.webp](../attachments/Cloud%20Server%20High%20Availability-1797224406313.webp)

---

### 2.6 Политики арбитража в режиме quorum server
###### Слайды 17–18

| # | Что отказало | Статус пары | Результат |
|---|---|---|---|
| 1 | **Quorum server** | Normal | Оба LUN работают; HyperMetro переходит в **static priority mode** |
| 2 | Связь **DC A ↔ quorum** | Normal | Оба работают; переход в **static priority mode** |
| 3 | **СХД DC A** | To be synchronized | **DC A стоп**, **DC B** работает |
| 4 | **Связь HyperMetro A ↔ B** | To be synchronized | Работает **предпочтительная площадка** (например, DC A), другая стоп |
| 5 | **Quorum + DC A** одновременно | To be synchronized | **Оба стоп**; **принудительно запустить** пару на DC B |
| 6 | **Связь A ↔ quorum + связь A ↔ B** одновременно | To be synchronized | **DC A стоп**, DC B работает |
| 7 | **Связь B ↔ quorum + DC A** одновременно | To be synchronized | **Оба стоп**; принудительный запуск на DC B |
| 8 | **Quorum + связь A ↔ B** одновременно | To be synchronized | **Оба стоп**; принудительный запуск на DC A **или** B |
| 9 | **Обе связи с quorum** | Normal | Оба работают |

> [!TIP]
> **Как запомнить**
>
> **Один отказ** → сервис продолжается. **Два отказа сразу**, после которых площадка теряет и quorum, и соседа → **оба стоп**, нужен **force start**. Если quorum пропал первым, HyperMetro переходит в **static priority** (побеждает предпочтительная площадка).

> [!example]- Слайды 17–18
> ![Cloud Server High Availability-1797224413442.webp](../attachments/Cloud%20Server%20High%20Availability-1797224413442.webp)
> ![Cloud Server High Availability-1797224419858.webp](../attachments/Cloud%20Server%20High%20Availability-1797224419858.webp)

---

### 2.7 Потоки сервиса
###### Слайды 19–20

**Подключение CSHA (слайд 19)**: CSHA Console → **eReplication** (1) → пул ресурсов: **Nova** (2, пулы ВМ в AZ1 и AZ2), **Cinder** (3) и **DRExtend** (4) → пулы блочного хранилища AZ1 и AZ2, связанные **HyperMetro** (данные).

**Восстановление после отказа (слайд 20)**: ManageOne / CSHA Console → **eReplication** → **Nova, Cinder, Neutron, DRExtend** (шаги 1–7): сеть (Neutron, перенос NIC), хранилище (DRExtend/Cinder) и ВМ (Nova) переключаются в AZ2; **HyperMetro** (8) сохраняет данные.

> [!NOTE]
> На слайдах только пронумерованные стрелки. Текст выше — прочтение схем.

> [!example]- Слайды 19–20
> ![Cloud Server High Availability-1797224428626.webp](../attachments/Cloud%20Server%20High%20Availability-1797224428626.webp)
> ![Cloud Server High Availability-1797224436331.webp](../attachments/Cloud%20Server%20High%20Availability-1797224436331.webp)

---

## 3. Operation Process

### 3.1 Процесс и роли
###### Слайды 21–22

**Старт → Подготовка → Настройка DR production ECS → DR ECS → Создание (экземпляр CSHA / CSHA+CSDR) → Использование (политика восстановления, DR-операции) → Управление (экземпляры, защищённые ECS, фоновые задачи) → Конец.**

| Шаг | Описание | Портал / роль |
|---|---|---|
| **Настройка DR production ECS** | Linux ECS с одинаковым IP на production и DR: **привязать имя NIC к PCI-слоту**, чтобы IP и имя NIC не менялись после миграции | **ManageOne Operation Portal** (Tenant Portal в B2B): **VDC admin, VDC operator** |
| **DR ECS** | Создать DR ECS для CSHA | то же |
| **Экземпляр CSHA** | HA-экземпляр для выбранных ECS: быстрое восстановление в DR-центре | то же |
| **Экземпляр CSHA+CSDR** | Авто/ручное переключение в **городской** центр без потерь; если упали оба — **ручное** восстановление в **удалённом** | то же |
| **Использование** | Политика восстановления; DR-админ делает **planned migration, hot migration, fault recovery, reprotection** | **ManageOne Maintenance Portal: DR administrator** (или VDC admin/operator, если DR-админ выдал права) |
| **Управление** | Изменять, смотреть, удалять экземпляры; добавлять ECS/EVS, снимать защиту; смотреть задачи и ошибки удаления | Operation Portal: VDC admin, VDC operator |

> [!example]- Слайды 21–22
> ![Cloud Server High Availability-1797224442606.webp](../attachments/Cloud%20Server%20High%20Availability-1797224442606.webp)
> ![Cloud Server High Availability-1797224450819.webp](../attachments/Cloud%20Server%20High%20Availability-1797224450819.webp)

---

### 3.2 Настройка DR для production ECS (имя NIC)
###### Слайд 23

Проблема: после миграции или восстановления Linux может дать NIC с тем же IP **другое имя** на DR ECS, и сервисы, привязанные к имени NIC, не стартуют. Решение — **привязать имя NIC к номеру PCI-слота**.

1. Узнать PCI-слот: `udevadm info /sys/class/net/eth0 | grep ID_PATH` → `ID_PATH=pci-0000:04:03.0`
2. Отредактировать udev-правило в `/etc/udev/rules.d/` (например, `70-persistent-ipoib.rules`):
   `SUBSYSTEM=="net", ACTION=="add", DRIVERS=="virtio-pci", KERNELS=="0000:04:03.0", KERNEL=="eth*", NAME="eth0"`
3. В `/etc/sysconfig/network-scripts/ifcfg-eth0` **удалить параметр NAME**.
4. Удалить остальные файлы `ifcfg-ethX` в `network-scripts`.

> [!example]- Слайд 23
> ![Cloud Server High Availability-1797224457218.webp](../attachments/Cloud%20Server%20High%20Availability-1797224457218.webp)

---

### 3.3 DR ECS и экземпляры сервиса
###### Слайды 24–26

**Требования к DR ECS (слайд 24)**: AZ = **DR AZ** · **та же архитектура и вендор CPU** · **Same Storage = Yes** · DR ECS **остановлен** (Initial Status = Stopped) · **только один системный диск** · тот же **тип устройства диска образа** · **те же характеристики** · системный диск **загружается так же**.

**Условия для экземпляра CSHA (слайд 25)**, дополнительно:
- Production ECS **работает или остановлен**, DR ECS **остановлен**; ни тот ни другой не удалён/не истёк и не занят другим экземпляром.
- У DR ECS **один системный диск или ни одного**.
- Есть учётка **VDC administrator или VDC operator**.
- Тома всех production ECS экземпляра — с **одной СХД**.
- В **eReplication** настроены **AZ Mapping, Volume Type Mapping и Region**.
- Если **Network Adapter Switchover** выключен и ECS на **Ubuntu**, в конфиге NIC **не должно быть MAC-адреса**.

**Экземпляр CSHA+CSDR (слайд 26)**: тратит **3 квоты** (1 CSHA + 1 CSDR для production-региона + 1 CSDR для DR-региона). Production ECS работает или остановлен, **DR ECS на обеих площадках остановлены**. DR ECS на production-площадке: один системный диск или ни одного; на DR-площадке — **ровно один системный диск**. Топология: **csha01 ↔ csha02 (CSHA)**, оба → **csdr01 (CSDR)**.

> [!example]- Слайды 24–26
> ![Cloud Server High Availability-1797224464720.webp](../attachments/Cloud%20Server%20High%20Availability-1797224464720.webp)
> ![Cloud Server High Availability-1797224471407.webp](../attachments/Cloud%20Server%20High%20Availability-1797224471407.webp)
> ![Cloud Server High Availability-1797224478509.webp](../attachments/Cloud%20Server%20High%20Availability-1797224478509.webp)

---

### 3.4 Политика восстановления
###### Слайд 27

| Параметр | Диапазон | По умолчанию |
|---|---|---|
| **Приоритет запуска экземпляра** | **1–5** | **3** |
| **Приоритет запуска ECS** | **1–10** | **1** |

- **Меньше число = выше приоритет.**
- Экземпляры с одинаковым приоритетом стартуют **одновременно**; внутри партии ECS с одинаковым приоритетом стартуют вместе.
- Можно задать **время ожидания старта** ECS, чтобы он запускался после ECS, от которых зависит.

> [!example]- Слайд 27
> ![Cloud Server High Availability-1797224484321.webp](../attachments/Cloud%20Server%20High%20Availability-1797224484321.webp)

---

### 3.5 DR-операции
###### Слайды 28–32

DR-операции выполняет **DR-администратор** в **GUI eReplication**. VDC admin/operator должен **запросить у DR-админа права**, чтобы делать их из консоли. Тип EVS-дисков production/DR BMS должен совпадать с настроенным **volume type mapping**.

| Операция | Когда | Заметки |
|---|---|---|
| **Planned migration** (29) | Плановое событие (регламентные работы) | Статус **Planned migration paused** → проверить данные → **Run** → **reprotection** (данные DR перезаписывают production). После миграции **нельзя добавлять/удалять защищённые объекты** |
| **Live (hot) migration** (30) | Перенос A → B **без простоя** | На основе **копирования памяти**: делать **вне пиковых часов**. Условия: включён NIC switch, только ECS, **нет shared-тома**, **нет snapshot**, ВМ **запущены**, экземпляр в **normal protection**. Если не удалось — planned migration для остальных (нельзя, если все ВМ уже перенесены) |
| **Fault recovery** (31) | Катастрофа/отказ в production | **Автоматически** — только если на площадке ECS отказали **все management-узлы**, **все compute-узлы** и **СХД сервиса** (или её связи с СХД и quorum на другой площадке). Иначе — **вручную**. Берутся **последние данные на DR-площадке**. Не во время **начальной синхронизации**. До reprotection не отключать/подключать тома |
| **Reprotection** (32) | После fault recovery | Восстанавливает репликацию **DR → production**; бывший DR-центр становится **новым production**. Потом **удалить остаточную информацию о LUN** на хостах старого production. Свои политики **не сохраняются** |

> [!TIP]
> **Как запомнить**
>
> **Planned** — по плану, короткая остановка. **Hot** — без остановки, копирование памяти. **Fault recovery** — после аварии. **Reprotection** — потом развернуть репликацию обратно.

> [!example]- Слайды 28–32
> ![Cloud Server High Availability-1797224490261.webp](../attachments/Cloud%20Server%20High%20Availability-1797224490261.webp)
> ![Cloud Server High Availability-1797224497260.webp](../attachments/Cloud%20Server%20High%20Availability-1797224497260.webp)
> ![Cloud Server High Availability-1797224503122.webp](../attachments/Cloud%20Server%20High%20Availability-1797224503122.webp)
> ![Cloud Server High Availability-1797224509925.webp](../attachments/Cloud%20Server%20High%20Availability-1797224509925.webp)
> ![Cloud Server High Availability-1797224515799.webp](../attachments/Cloud%20Server%20High%20Availability-1797224515799.webp)

---

### 3.6 Управление экземплярами
###### Слайды 33–39

**История и обновление (33)**: смотреть записи DR-операций (reprotection, fault recovery, planned migration со временем). Если на production ECS меняются EVS-диски, связь production–DR ECS становится **из зелёной жёлтой**; нужно **обновить** экземпляр (на время обновления он **блокируется**).

**Статусы экземпляра (34)**: Normal · Locked · Deleting · Deletion failed · Planned migration in progress / failed / **paused** · Hot migration in progress / failed · Fault recovery in progress / completed / failed · Reprotection in progress / failed · Maintenance in progress.

**Статусы репликации (34)**

| Статус | Смысл |
|---|---|
| **Synchronizing** | Active-active EVS-диски синхронизируются |
| **Normal** | Синхронизация завершена |
| **Inactivated** | Синхронизация **приостановлена** |
| **Faulty** | Синхронизация **не удалась** |
| **Disconnect** | Синхронизация **прервана** |

**Изменение / удаление (35)**: можно менять имя и описание. Удаление экземпляра **не удаляет DR ECS**. В статусах Normal, Deletion failed, Maintenance, Planned/Hot migration failed, Fault recovery failed, Reprotection failed → **DR EVS-диски удаляются**. В статусе **Fault recovery completed** → удаление **не удаётся**.

**Добавление ECS и EVS (36–37)**

- Добавление ECS **заранее занимает квоты**. Макс. **64 ECS** в экземпляре. Все EVS-диски ECS защищаются по умолчанию.
- Нельзя добавить: ECS не в статусе **Normal/Stopped**, **уже защищённые**, **загружаемые с локальных дисков**, с **shared или SCSI-диском** (если эта функция не включена).
- EVS-диски добавляются, когда связь **жёлтая**, только на **исходной production-стороне**. Макс. **60 дисков за раз** (иначе партиями).

**Снятие защиты (38–39)**

- **CSHA**: снять защиту ECS или EVS можно только на **исходной production-стороне**.
- **CSHA+CSDR**: можно на исходной production-стороне, после **planned migration между регионами**, после **reprotection между регионами**. **Нельзя** после planned migration **внутри региона**, после fault recovery/reprotection **внутри региона**, после **hot migration**.
- Защиту EVS можно снять, когда связь **жёлтая и диск отключён**; макс. **60** за раз.

> [!example]- Слайды 33–39
> ![Cloud Server High Availability-1797224524245.webp](../attachments/Cloud%20Server%20High%20Availability-1797224524245.webp)
> ![Cloud Server High Availability-1797224530363.webp](../attachments/Cloud%20Server%20High%20Availability-1797224530363.webp)
> ![Cloud Server High Availability-1797224536659.webp](../attachments/Cloud%20Server%20High%20Availability-1797224536659.webp)
> ![Cloud Server High Availability-1797224547817.webp](../attachments/Cloud%20Server%20High%20Availability-1797224547817.webp)
> ![Cloud Server High Availability-1797224555093.webp](../attachments/Cloud%20Server%20High%20Availability-1797224555093.webp)
> ![Cloud Server High Availability-1797224601085.webp](../attachments/Cloud%20Server%20High%20Availability-1797224601085.webp)
> ![Cloud Server High Availability-1797224612091.webp](../attachments/Cloud%20Server%20High%20Availability-1797224612091.webp)

---

## Quiz

> [!question]- 1. (Верно или нет) CSHA обеспечивает DR для BMS в разных AZ одного региона. (слайд 40)
> **Неверно.** CSHA защищает только **ECS**. Для BMS — **VHA** (и VHA + CSDR).

> [!question]- 2. (Несколько ответов) Что верно про политику восстановления CSHA? A. Приоритет экземпляра 1–5, по умолчанию 3 · B. Приоритет ECS 1–10, по умолчанию 1 · C. Меньше число — выше приоритет · D. Экземпляры с одинаковым приоритетом стартуют одновременно (слайд 41)
> **A, B, C, D** — всё верно.

> [!question]- 3. Какой RPO и какие лимиты у экземпляра CSHA?
> **RPO = 0.** До **64 ECS** и **256 EVS** в экземпляре, **512 экземпляров** в системе.

> [!question]- 4. Когда CSHA переключается автоматически?
> Только при **отказе всей площадки**: controller/management-узлы, **все** compute-узлы **и** репликация active-active хранилища. Частичный отказ — **вручную**.

> [!question]- 5. Почему DR ECS нельзя запустить в обычном режиме?
> Оба LUN HyperMetro подключены к **production ECS**; у DR ECS **нет томов**.

> [!question]- 6. Что происходит в HyperMetro, если запись на одну СХД не удалась?
> Лог превращается в **DCL**, пара **разрывается** (статус **To be synchronized**), I/O идут на исправную сторону, потом по DCL идёт **досинхронизация**.

> [!question]- 7. Как клиент сохраняет тот же IP после переключения CSHA?
> **Один VPC в двух AZ**, **перенос NIC** с production ECS на DR ECS и **маршрутизация по приоритету** на active/standby выходах.

> [!question]- 8. Отказал quorum server, всё остальное работает. Что будет?
> Оба DC работают; HyperMetro переходит в **static priority mode**.

> [!question]- 9. Порвалась связь HyperMetro между DC A и DC B. Какая площадка работает?
> **Предпочтительная**; другая останавливается.

> [!question]- 10. Где развёрнуты BCManager eReplication и CSHA Console?
> eReplication: **2 ВМ на уровне Global**. Console: **статический сервер ManageOne**.

> [!question]- 11. Зачем привязывать имя NIC в Linux к PCI-слоту?
> Чтобы NIC с тем же IP сохранил **то же имя** на DR ECS; иначе сервисы, привязанные к имени NIC, не стартуют после миграции.

> [!question]- 12. Сколько квот тратит экземпляр CSHA+CSDR?
> **Три**: 1 CSHA + 1 CSDR (production-регион) + 1 CSDR (DR-регион).

> [!question]- 13. Planned migration vs hot migration?
> Planned: по плану, короткая остановка, заканчивается статусом **Planned migration paused**, потом reprotection. Hot: **без простоя**, на основе **копирования памяти**, лучше **вне пика**.

> [!question]- 14. Что делает reprotection?
> Восстанавливает репликацию **из DR-центра обратно в production**; бывший DR-центр становится новым production.

> [!question]- 15. Можно ли сменить экземпляр CSHA на CSHA+CSDR?
> **Нет**, и обратно тоже нельзя.

> [!question]- 16. Что значат статусы репликации Inactivated, Faulty и Disconnect?
> **Inactivated**: синхронизация приостановлена. **Faulty**: не удалась. **Disconnect**: прервана.

---

## Шпаргалка перед экзаменом

> [!SUCCESS]
> **Главное**
>
> - **CSHA** = HA **только для ECS**, **2 AZ в одном регионе** (город), **RPO 0**, переключение авто или вручную. Не для BMS (→ VHA).
> - Лимиты: **64 ECS / 256 EVS на экземпляр, 512 экземпляров**. Одна СХД, один проект, ECS с shared-диском вместе, нельзя защитить часть дисков.
> - Авто-failover только при отказе **всей площадки** (management + все compute + репликация СХД). Частичный → **вручную**.
> - Архитектура: **площадка арбитража** (арбитраж СХД + HA арбитраж управления) · **CSHA Console на ManageOne** · **eReplication 2 ВМ Global** · **LUN HyperMetro** в каждом AZ.
> - Запись HyperMetro: **optimistic lock → лог → запись в обе → удалить лог**; при сбое **DCL + разрыв («To be synchronized») + досинхронизация**. Чтение: **сначала локально**.
> - Сеть: **active/standby egress**, маршруты по приоритету, **один VPC в 2 AZ**, **перенос NIC** сохраняет IP.
> - Quorum: **1 отказ → работаем** (нет quorum → **static priority**); нет связи A↔B → побеждает **предпочтительная площадка**; двойные отказы → **оба стоп, force start**.
> - Процесс: Подготовка → **NIC ↔ PCI-слот** → DR ECS (остановлен, те же spec/CPU/СХД, 1 системный диск) → экземпляр (в eReplication **AZ/volume type mapping**) → политика → DR-операции → управление.
> - Политика: **экземпляр 1–5 (по умолч. 3)**, **ECS 1–10 (по умолч. 1)**, меньше = выше.
> - DR-операции — **DR-админ в GUI eReplication**: **planned migration**, **hot migration** (память, вне пика), **fault recovery**, **reprotection**.
> - Связь **зелёная → жёлтая** при изменении дисков. Макс. **60 EVS** за одну операцию. CSHA+CSDR = **3 квоты**.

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
| DCL | Data Change Log — журнал изменений |
| VPC | Virtual Private Cloud |
| NIC | Network Interface Card — сетевая карта |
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
