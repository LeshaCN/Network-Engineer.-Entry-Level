# Лабораторная работа: Просмотр таблицы MAC-адресов коммутатора

## Цель работы
Построить локальную сеть из двух коммутаторов и двух ПК, выполнить их базовую настройку и изучить процесс динамического формирования таблицы MAC-адресов коммутатора и ARP-кэша узлов при передаче кадров Ethernet.

## Топология и таблица адресации

* **PC-A (`FastEthernet0`)** подключен к **S1 (`FastEthernet0/6`)**
* **S1 (`FastEthernet0/1`)** подключен к **S2 (`FastEthernet0/1`)**
* **PC-B (`FastEthernet0`)** подключен к **S2 (`FastEthernet0/18`)** 

| Устройство | Интерфейс | IP-адрес | Маска подсети | MAC-адрес (физический / bia) |
| :--- | :--- | :--- | :--- | :--- |
| **S1** | VLAN 1 / Fa0/1 | 192.168.1.11 | 255.255.255.0 |
| **S2** | VLAN 1 / Fa0/1 | 192.168.1.12 | 255.255.255.0 |
| **PC-A** | FastEthernet0 | 192.168.1.1 | 255.255.255.0 |
| **PC-B** | FastEthernet0 | 192.168.1.2 | 255.255.255.0 |

---

## Часть 1. Создание и настройка сети

1. **Настройка коммутатора S1:**
   ```text
   Switch> enable
   Switch# configure terminal
   Switch(config)# no ip domain-lookup
   Switch(config)# hostname S1
   S1(config)# service password-encryption
   S1(config)# enable secret class
   S1(config)# banner motd # Unauthorized access is strictly prohibited. #

   S1(config)# interface vlan 1
   S1(config-if)# ip address 192.168.1.11 255.255.255.0
   S1(config-if)# no shutdown
   S1(config-if)# exit

   S1(config)# line con 0
   S1(config-line)# password cisco
   S1(config-line)# logging synchronous
   S1(config-line)# login
   S1(config-line)# exit

   S1(config)# line vty 0 15
   S1(config-line)# password cisco
   S1(config-line)# login
   S1(config-line)# exit

   S1(config)# end
   S1# copy running-config startup-config
   ```

2. **Настройка коммутатора S2:**
   ```text
   Switch> enable
   Switch# configure terminal
   Switch(config)# no ip domain-lookup
   Switch(config)# hostname S2
   S2(config)# service password-encryption
   S2(config)# enable secret class
   S2(config)# banner motd # Unauthorized access is strictly prohibited. #

   S2(config)# interface vlan 1
   S2(config-if)# ip address 192.168.1.12 255.255.255.0
   S2(config-if)# no shutdown
   S2(config-if)# exit

   S2(config)# line con 0
   S2(config-line)# password cisco
   S2(config-line)# logging synchronous
   S2(config-line)# login
   S2(config-line)# exit

   S2(config)# line vty 0 15
   S2(config-line)# password cisco
   S2(config-line)# login
   S2(config-line)# exit

   S2(config)# end
   S2# copy running-config startup-config
   ```

3. **Настройка IP-адресации на узлах ПК:**
   * **PC-A:** IP-адрес `192.168.1.1`, маска подсети `255.255.255.0`
   * **PC-B:** IP-адрес `192.168.1.2`, маска подсети `255.255.255.0`
---

## Часть 2. Изучение таблицы MAC-адресов и ARP-кэша

### 1. Определение MAC-адресов сетевых устройств

**MAC-адрес компьютера PC-A (`ipconfig /all`):**
```text
C:\>ipconfig /all

FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..: 
   Physical Address................: 0002.16AD.E0B0
   Link-local IPv6 Address.........: FE80::202:16FF:FEAD:E0B0
   IPv6 Address....................: ::
   IPv4 Address....................: 192.168.1.1
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     0.0.0.0
```

**MAC-адрес компьютера PC-B (`ipconfig /all`):**
```text
C:\>ipconfig /all

FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..: 
   Physical Address................: 00D0.D33C.40B5
   Link-local IPv6 Address.........: FE80::2D0:D3FF:FE3C:40B5
   IPv6 Address....................: ::
   IPv4 Address....................: 192.168.1.2
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     0.0.0.0
```

**Зашитые MAC-адреса (bia) портов FastEthernet0/1 на S1 и S2 (`show interface f0/1`):**
```text
S1#show interface f0/1
FastEthernet0/1 is up, line protocol is up (connected)
  Hardware is Lance, address is 0030.f29c.5701 (bia 0030.f29c.5701)

S2#show interface f0/1
FastEthernet0/1 is up, line protocol is up (connected)
  Hardware is Lance, address is 00e0.b007.be01 (bia 00e0.b007.be01)
```

---

### 2. Проверка и очистка таблицы MAC-адресов на S2 (до отправки пингов)

```text
S2#show mac-address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0030.f29c.5701    DYNAMIC     Fa0/1
S2#clear mac address-table dynamic
S2#show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0030.f29c.5701    DYNAMIC     Fa0/1
```
*Примечание:* Коммутаторы регулярно обмениваются служебными BPDU-кадрами протокола STP, поэтому после очистки динамической таблицы адрес порта `Fa0/1` коммутатора `S1` (`0030.f29c.5701`) повторно регистрируется на порту `Fa0/1` коммутатора `S2`.

---

### 3. Проверка ARP-кэша и отправка эхо-запросов (ping) с PC-B

```text
C:\>arp -a
No ARP Entries Found

C:\>ping 192.168.1.1

Pinging 192.168.1.1 with 32 bytes of data:

Reply from 192.168.1.1: bytes=32 time=7ms TTL=128
Reply from 192.168.1.1: bytes=32 time=6ms TTL=128
Reply from 192.168.1.1: bytes=32 time<1ms TTL=128
Reply from 192.168.1.1: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.1.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 7ms, Average = 3ms

C:\>ping 192.168.1.11

Pinging 192.168.1.11 with 32 bytes of data:

Request timed out.
Reply from 192.168.1.11: bytes=32 time<1ms TTL=255
Reply from 192.168.1.11: bytes=32 time<1ms TTL=255
Reply from 192.168.1.11: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.11:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 192.168.1.12

Pinging 192.168.1.12 with 32 bytes of data:

Request timed out.
Reply from 192.168.1.12: bytes=32 time<1ms TTL=255
Reply from 192.168.1.12: bytes=32 time<1ms TTL=255
Reply from 192.168.1.12: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.12:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>arp -a
  Internet Address      Physical Address      Type
  192.168.1.1           0002.16ad.e0b0        dynamic
  192.168.1.11          00d0.d325.b58c        dynamic
  192.168.1.12          0060.5c14.1790        dynamic
```

---

### 4. Итоговая таблица MAC-адресов на коммутаторе S2 (после ping)

```text
S2#show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0002.16ad.e0b0    DYNAMIC     Fa0/1
   1    0030.f29c.5701    DYNAMIC     Fa0/1
   1    00d0.d325.b58c    DYNAMIC     Fa0/1
   1    00d0.d33c.40b5    DYNAMIC     Fa0/18
```
*Расшифровка записей:*
* `0002.16ad.e0b0` (`Fa0/1`) — компьютер **PC-A** (через коммутатор S1).
* `0030.f29c.5701` (`Fa0/1`) — порт `Fa0/1` коммутатора **S1**.
* `00d0.d325.b58c` (`Fa0/1`) — интерфейс управления `VLAN 1` коммутатора **S1**.
* `00d0.d33c.40b5` (`Fa0/18`) — компьютер **PC-B**.

---
