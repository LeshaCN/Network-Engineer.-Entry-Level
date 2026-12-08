# Лабораторная работа: Базовая настройка коммутатора Cisco

## Цель работы
Построить простую топологию, используя Ethernet-кабель локальной сети, и получить доступ к коммутатору Cisco, используя консольное подключение и методы удаленного доступа

## Топология и таблица адресации

* **S1 (Cisco 2960)** подключен к **PC-A** консольным кабелем (Console — RS-232) и прямым медным Ethernet-кабелем через порт **FastEthernet0/6**.

| Устройство | Интерфейс | IP-адрес / префикс | Маска подсети |
| :--- | :--- | :--- | :--- |
| **S1** | VLAN 1 | 192.168.1.2 /24 | 255.255.255.0 |
| **PC-A** | FastEthernet0 | 192.168.1.10 /24 | 255.255.255.0 |

## Ход выполнения работы

### Часть 1. Проверка конфигурации коммутатора по умолчанию
1. Выполнено консольное подключение к коммутатору `S1`.
2. С помощью команд `show running-config`, `show startup-config`, `show ip interface vlan 1` и `show flash` проверены заводские настройки:

   **Проверка текущей конфигурации в оперативной памяти:**
   ```text
   Switch> enable
   Switch# show running-config
   Building configuration...

   Current configuration : 1080 bytes
   !
   version 15.0
   no service timestamps log datetime msec
   no service timestamps debug datetime msec
   no service password-encryption
   !
   hostname Switch
   !
   !
   !
   !
   !
   !
   spanning-tree mode pvst
   spanning-tree extend system-id
   !
   interface FastEthernet0/1
   !
   interface FastEthernet0/2
   !
   interface FastEthernet0/3
   !
   interface FastEthernet0/4
   !
   interface FastEthernet0/5
   !
   interface FastEthernet0/6
   !
   interface FastEthernet0/7
   !
   interface FastEthernet0/8
   !
   interface FastEthernet0/9
   !
   interface FastEthernet0/10
   !
   interface FastEthernet0/11
   !
   interface FastEthernet0/12
   !
   interface FastEthernet0/13
   !
   interface FastEthernet0/14
   !
   interface FastEthernet0/15
   !
   interface FastEthernet0/16
   !
   interface FastEthernet0/17
   !
   interface FastEthernet0/18
   !
   interface FastEthernet0/19
   !
   interface FastEthernet0/20
   !
   interface FastEthernet0/21
   !
   interface FastEthernet0/22
   !
   interface FastEthernet0/23
   !
   interface FastEthernet0/24
   !
   interface GigabitEthernet0/1
   !
   interface GigabitEthernet0/2
   !
   interface Vlan1
    no ip address
    shutdown
   !
   !
   !
   !
   line con 0
   !
   line vty 0 4
    login
   line vty 5 15
    login
   !
   !
   !
   !
   end
   ```

   **Проверка загрузочной конфигурации в NVRAM:**
   ```text
   Switch> enable
   Switch# show startup-config
   startup-config is not present
   ```
   
   **Проверка состояния интерфейса управления VLAN 1:**
   ```text
   Switch# show ip interface vlan 1
   Vlan1 is administratively down, line protocol is down
     Internet protocol processing disabled
   ```
   
   **Проверка содержимого флеш-памяти и версии IOS:**
   ```text
   Switch# show flash
   Directory of flash:/

       1  -rw-     4414921          <no date>  c2960-lanbasek9-mz.150-2.SE4.bin

   64016384 bytes total (59601463 bytes free)
   ```

### Часть 2. Настройка базовых параметров устройств
1. **Настройка коммутатора S1:**
   ```text
   Switch# configure terminal
   Switch(config)# no ip domain-lookup
   Switch(config)# hostname S1
   S1(config)# service password-encryption
   S1(config)# enable secret class
   S1(config)# banner motd #
   Unauthorized access is strictly prohibited. #
   S1(config)#
   S1(config)#
   S1(config)# interface vlan 1
   S1(config-if)# ip address 192.168.1.2 255.255.255.0
   S1(config-if)# no shutdown
   S1(config-if)# exit
   S1(config)#
   S1(config)#
   S1(config)# line con 0
   S1(config-line)# password cisco
   S1(config-line)# logging synchronous
   S1(config-line)# login
   S1(config-line)# exit
   S1(config)#
   S1(config)#
   S1(config)# line vty 0 15
   S1(config-line)# password cisco
   S1(config-line)# login
   S1(config-line)# exit
   S1(config)#
   S1(config)#
   S1(config)# end
   S1# copy running-config startup-config
   Destination filename [startup-config]? 
   Building configuration...
   [OK]
   ```
2. **Настройка PC-A:**
   - Сетевому адаптеру назначен статический IP-адрес `192.168.1.10` с маской `255.255.255.0`.
     
    ```text
   C:\>ipconfig

    FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..: 
   Link-local IPv6 Address.........: FE80::2D0:FFFF:FE8C:C997
   IPv6 Address....................: ::
   IPv4 Address....................: 192.168.1.10
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
   ```

### Часть 3. Проверка сетевых подключений и удаленного доступа
1. **Проверка соединения с помощью команды `ping` (с PC-A на S1):**
    ```text
   C:\>ping 192.168.1.2

   Pinging 192.168.1.2 with 32 bytes of data:

   Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
   Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
   Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
   Reply from 192.168.1.2: bytes=32 time<1ms TTL=255

   Ping statistics for 192.168.1.2:
       Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
   Approximate round trip times in milli-seconds:
       Minimum = 0ms, Maximum = 0ms, Average = 0ms
   ```
2. Выполнено удаленное подключение с `PC-A` на `S1` по протоколу **Telnet** (`telnet 192.168.1.2`).
   
   ```text
   C:\>telnet 192.168.1.2
   Trying 192.168.1.2 ...Open
   Unauthorized access is strictly prohibited.


   User Access Verification

   Password:
   S1>enable
   Password:
   S1#show ip interface brief
   Interface              IP-Address      OK? Method Status                Protocol
   FastEthernet0/1        unassigned      YES manual down                  down
   FastEthernet0/2        unassigned      YES manual down                  down
   FastEthernet0/3        unassigned      YES manual down                  down
   FastEthernet0/4        unassigned      YES manual down                  down
   FastEthernet0/5        unassigned      YES manual down                  down
   FastEthernet0/6        unassigned      YES manual up                    up
   FastEthernet0/7        unassigned      YES manual down                  down
   FastEthernet0/8        unassigned      YES manual down                  down
   FastEthernet0/9        unassigned      YES manual down                  down
   FastEthernet0/10       unassigned      YES manual down                  down
   FastEthernet0/11       unassigned      YES manual down                  down
   FastEthernet0/12       unassigned      YES manual down                  down
   FastEthernet0/13       unassigned      YES manual down                  down
   FastEthernet0/14       unassigned      YES manual down                  down
   FastEthernet0/15       unassigned      YES manual down                  down
   FastEthernet0/16       unassigned      YES manual down                  down
   FastEthernet0/17       unassigned      YES manual down                  down
   FastEthernet0/18       unassigned      YES manual down                  down
   FastEthernet0/19       unassigned      YES manual down                  down
   FastEthernet0/20       unassigned      YES manual down                  down
   FastEthernet0/21       unassigned      YES manual down                  down
   FastEthernet0/22       unassigned      YES manual down                  down
   FastEthernet0/23       unassigned      YES manual down                  down
   FastEthernet0/24       unassigned      YES manual down                  down
   GigabitEthernet0/1     unassigned      YES manual down                  down
   GigabitEthernet0/2     unassigned      YES manual down                  down
   Vlan1                  192.168.1.2     YES manual up                    up
   S1# exit
   [Connection to 192.168.1.2 closed by foreign host]
   ```
