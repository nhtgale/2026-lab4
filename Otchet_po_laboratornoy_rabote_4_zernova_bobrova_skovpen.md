# Отчет по лабораторной работе №4

**Тема:** Spanning Tree Protocol (STP)  
**Выполнил:** Сковпень,Зернова,Боброва, гр. 439

## Топология сети

![Конечная топология сети](![alt text](<топология л4.jpg>))

## Начальная конфигурация

На всех коммутаторах (SW1–SW5) выполнена базовая настройка:

1. Заданы имена хостов (`hostname`).
2. Отключен DNS-lookup (`no ip domain-lookup`).
3. Включена синхронизация консоли (`logging synchronous`).
4. Конфигурация сохранена (`write`).

## Вопрос 1

**Какие VLAN есть на SW2? Какие интерфейсы находятся в VLAN 10? Что показывает `show interfaces trunk` на SW1?**

При запуске STP по умолчанию все коммутаторы имеют приоритет 32768 (для VLAN 1 с учётом extended system ID — 32769). Корневым мостом становится устройство с наименьшим MAC-адресом. По выводу `show spanning-tree` корнем для VLAN 1 является коммутатор с MAC-адресом `0000.0CA1.ECC6` — это SW2.

MAC-адреса коммутаторов по выводам:

| Коммутатор | MAC-адрес |
| --- | --- |
| SW1 | `0001.C78B.47C8` |
| SW2 | `0000.0CA1.ECC6` |
| SW3 | `0060.5C69.2178` |
| SW4 | `0030.A39B.5135` |
| SW5 | `0010.11C4.6410` |

**SW1# show spanning-tree**

```text
SW1#show spanning-tree
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0000.0CA1.ECC6
             Cost        4
             Port        25(GigabitEthernet0/1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0001.C78B.47C8
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/2            Desg FWD 19        128.2    P2p
Gi0/1            Root FWD 4         128.25   P2p
Gi0/2            Desg FWD 4         128.26   P2p
Fa0/3            Desg FWD 19        128.3    P2p

**SW5#show spanning-tree**
SW5#show spanning-tree
VLAN0001
  Spanning tree enabled protocol rstp
  Root ID    Priority    16385
             Address     0001.C78B.47C8
             Cost        19
             Port        1(FastEthernet0/1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0010.11C4.6410
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Altn BLK 19        128.2    P2p
Fa0/3            Altn BLK 19        128.3    P2p
Fa0/1            Root FWD 19        128.1    P2p
```

## Вопрос 2

**Повторно приведите вывод команды `show spanning-tree summary`. В каком режиме работает протокол STP теперь?**

До изменения настройки:

```text
SW1#show spanning-tree summary
Switch is in pvst mode
Root bridge for:
Extended system ID           is enabled
Portfast Default             is disabled
PortFast BPDU Guard Default  is disabled
Portfast BPDU Filter Default is disabled
Loopguard Default            is disabled
EtherChannel misconfig guard is disabled
UplinkFast                   is disabled
BackboneFast                 is disabled
Configured Pathcost method used is short

Name                   Blocking Listening Learning Forwarding STP Active
---------------------- -------- --------- -------- ---------- ----------
VLAN0001                     0         0        0          5          5

---------------------- -------- --------- -------- ---------- ----------
1 vlans                      0         0        0          5          5
```

### Вопрос 3

**Повторно приведите вывод команды `show spanning-tree summary`. В каком режиме работает протокол STP теперь?**
После выполнения команды `spanning-tree mode rapid-pvst` на всех коммутаторах:
```text
SW1#show spanning-tree summary
Switch is in rapid-pvst mode
Root bridge for:
Extended system ID           is enabled
Portfast Default             is disabled
PortFast BPDU Guard Default  is disabled
Portfast BPDU Filter Default is disabled
Loopguard Default            is disabled
EtherChannel misconfig guard is disabled
UplinkFast                   is disabled
BackboneFast                 is disabled
Configured Pathcost method used is short

Name                   Blocking Listening Learning Forwarding STP Active
---------------------- -------- --------- -------- ---------- ----------
VLAN0001                     0         0        0          5          5

---------------------- -------- --------- -------- ---------- ----------
1 vlans                      0         0        0          5          5
```
## Вопрос 4
```
**VLAN 1 (Root: SW1):**

```text
SW1#show spanning-tree vlan 1
VLAN0001
  Spanning tree enabled protocol rstp
  Root ID    Priority    16385
             Address     0001.C78B.47C8
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    16385  (priority 16384 sys-id-ext 1)
             Address     0001.C78B.47C8
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/2            Desg FWD 19        128.2    P2p
Gi0/1            Desg FWD 4         128.25   P2p
Gi0/2            Desg FWD 4         128.26   P2p
Fa0/3            Desg FWD 19        128.3    P2p
```

**VLAN 10 (Root: SW2):**

```text
SW2#show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    16394
             Address     0000.0CA1.ECC6
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    16394  (priority 16384 sys-id-ext 10)
             Address     0000.0CA1.ECC6
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Gi0/2            Desg FWD 4         128.26   P2p
Gi0/1            Desg FWD 4         128.25   P2p
```

**VLAN 20 (Root: SW3):**

```text
SW3#show spanning-tree vlan 20
VLAN0020
  Spanning tree enabled protocol rstp
  Root ID    Priority    16404
             Address     0060.5C69.2178
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    16404  (priority 16384 sys-id-ext 20)
             Address     0060.5C69.2178
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Gi0/2            Desg FWD 4         128.26   P2p
Gi0/1            Desg FWD 4         128.25   P2p
```

| VLAN | Root Bridge | Root Priority | Root MAC | Bridge ID |
|---|---:|---:|---|---|
| 1 | SW1 | 16385 | `0001.C78B.47C8` | 16385 / `0001.C78B.47C8` |
| 10 | SW2 | 16394 | `0000.0CA1.ECC6` | 16394 / `0000.0CA1.ECC6` |
| 20 | SW3 | 16404 | `0060.5C69.2178` | 16404 / `0060.5C69.2178` |

### Вопрос 5

При равных BPDU корневой порт выбирается по трём критериям: минимальная стоимость пути до корня, минимальный Bridge ID соседа, минимальный Port ID соседа.

У SW5 три равнозначных канала к SW1: стоимость 19, один и тот же сосед. Поэтому выбор решает Port ID соседнего порта. По умолчанию приоритет портов 128, далее сравниваются номера: у SW1 порт Fa0/1 имеет Port ID 128.1, а Fa0/2 — 128.2. Следовательно, корневым становится Fa0/1, а Fa0/2 и Fa0/3 блокируются (`Altn BLK`).

**Изменения:**

- На SW1 для VLAN 10 на интерфейсе Fa0/2 задан `port-priority 112`. Port ID стал `112.2`, что меньше `128.1`, поэтому для VLAN 10 SW5 выбирает путь через Fa0/2.
- На SW5 для VLAN 20 на интерфейсе Fa0/3 задан `cost 10`. Теперь выигрывает первый критерий — минимальная стоимость пути до корня.

### Вопрос 6

**Приведите вывод `show spanning-tree` на SW5. Проверьте связность между PC0 → PC2 и PC1 → PC3.**

```text
SW5#show spanning-tree
VLAN0001
  Spanning tree enabled protocol rstp
  Root ID    Priority    16385
             Address     0001.C78B.47C8
             Cost        19
             Port        1(FastEthernet0/1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0010.11C4.6410
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Altn BLK 19        128.2    P2p
Fa0/3            Altn BLK 19        128.3    P2p
Fa0/1            Root FWD 19        128.1    P2p

VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    16394
             Address     0000.0CA1.ECC6
             Cost        23
             Port        2(FastEthernet0/2)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0010.11C4.6410
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

**Проверка связности:*

ping 192.168.20.102 (PC1 → PC3) — успешно:

C:\>ping 192.168.20.102

Pinging 192.168.20.102 with 32 bytes of data:

Reply from 192.168.20.102: bytes=32 time<1ms TTL=128
Reply from 192.168.20.102: bytes=32 time<1ms TTL=128
Reply from 192.168.20.102: bytes=32 time<1ms TTL=128
Reply from 192.168.20.102: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.20.102:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

    ping 192.168.10.102 (PC0 → PC2) — успешно:

    C:\>ping 192.168.10.102

Pinging 192.168.10.102 with 32 bytes of data:

Reply from 192.168.10.102: bytes=32 time<1ms TTL=128
Reply from 192.168.10.102: bytes=32 time<1ms TTL=128
Reply from 192.168.10.102: bytes=32 time<1ms TTL=128
Reply from 192.168.10.102: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.10.102:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```
  ### Вопрос 7

**Приведите вывод `show spanning-tree interface fa0/10 detail` на SW4. В каком режиме работает порт? Для чего используется команда `spanning-tree portfast trunk` и где её допустимо применять?**

```text
SW4#show spanning-tree interface fa0/10 detail
Port 10 (FastEthernet0/10) of VLAN0010 is designated forwarding
  Port path cost 19, Port priority 128, Port Identifier 128.10
  Designated root has priority 16394, address 0000.0CA1.ECC6
  Designated bridge has priority 32778, address 0030.A39B.5135
  Designated port id is 128.10, designated path cost 19
  Timers: message age 16, forward delay 0, hold 0
  Number of transitions to forwarding state: 1
  The port is in the portfast mode
  Link type is point-to-point by default
  ```
  *Статус:* `The port is in the portfast mode`.
  Ответ на теоретический вопрос:

Для включения PortFast на транковом порту используется команда:
spanning-tree portfast trunk

Применение: допустимо только на портах, подключённых к конечным устройствам, использующим несколько VLAN (например, сервер виртуализации или телефонная станция). Строго запрещено использовать на портах, соединяющих два коммутатора, так как это может привести к образованию петель до того, как STP успеет их заблокировать.

### Вопрос 8

**Приведите вывод `show interface fa0/4` на SW1. В каком состоянии находится порт и почему?**

```text
SW1#show interface fa0/4
FastEthernet0/4 is down, line protocol is down (err-disabled)
  Hardware is Lance, address is 00e0.f9a7.ed04 (bia 00e0.f9a7.ed04)
 BW 100000 Kbit, DLY 1000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s
  input flow-control is off, output flow-control is off
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input 00:00:08, output 00:00:05, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue :0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     956 packets input, 193351 bytes, 0 no buffer
     Received 956 broadcasts, 0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     0 watchdog, 0 multicast, 0 pause input
     0 input packets with dribble condition detected
     2357 packets output, 263570 bytes, 0 underruns
     0 output errors, 0 collisions, 10 interface resets
     0 babbles, 0 late collision, 0 deferred
     0 lost carrier, 0 no carrier
     0 output buffer failures, 0 output buffers swapped out
  ```
 **Состояние:** `err-disabled`.

Причина: порт получил BPDU-кадр, что запрещено политикой BPDU Guard на access-порту. Порт был административно отключён для предотвращения потенциальной петли или несанкционированного подключения коммутатора.

### Вопрос 9

**Приведите вывод `show spanning-tree inconsistentports` на SW1. Какой интерфейс находится в несовместимом состоянии и почему?**

```text
SW1#show spanning-tree inconsistentports
Name                 Interface            Inconsistency
-------------------- -------------------- ------------------
VLAN0001             FastEthernet0/5      Root Inconsistent

Number of inconsistent ports (segments) in the system : 1
```
**Интерфейс:** Fa0/5.
**Состояние:** `root-inconsistent`.

Причина: SW6 попытался стать корневым мостом, отправив BPDU с лучшим Bridge ID. Root Guard на SW1 заблокировал этот порт на уровне STP (не переводя в err-disabled), чтобы защитить текущую структуру дерева. Порт автоматически восстановится, если SW6 перестанет отправлять превосходные BPDU. 