## Отчёт по проекту D02_LinuxNetwork
Выполнил: LimonJohn


## Part 1. **ipcalc** tool
#### 1.1. Networks and Masks
1) `ipcalc 192.167.38.54/13` ⇒ **192.160.0.0**  
![pt1_netAddr](screenshots/Pt1_netAddr.png "network address of *192.167.38.54/13*")
2) `ipcalc 192.167.38.54/255.255.255.0` ⇒ prefix: **/24**, binary: **11111111.11111111.11111111.00000000**   
`ipcalc 192.167.38.54/15` ⇒ normal: **255.254.0.0**, binary: **11111111.11111110.00000000. 00000000**  
`ipcalc 192.167.38.54/28` ⇒ normal: **255.255.255.240**, prefix: **/28**  
![Pt1_maskConversion](screenshots/Pt1_maskConversion.png "conversion of the masks")
3) `ipcalc 12.167.38.4/8` ⇒ min: **12.0.0.1**, max: **12.255.255.254**  
`ipcalc 12.167.38.4/16` ⇒ min: **12.167.0.1**, max: **12.167.255.254**  
`ipcalc 12.167.38.4/23` ⇒ min: **12.167.38.1**, max: **12.167.39.254**  
`ipcalc 12.167.38.4/4` ⇒ min: **0.0.0.1**, max: **15.255.255.254**  
![Pt1_minMax](screenshots/Pt1_minMax.png "minimum and maximum host in 12.167.38.4 network")

#### 1.2. localhost
1) `ipcalc 194.34.23.100 | grep Hosts` ⇒ no  
`ipcalc 127.0.0.2 | grep Hosts` ⇒ yes  
`ipcalc 127.1.0.1 | grep Hosts` ⇒ yes  
`ipcalc 128.0.0.1 | grep Hosts` ⇒ no  
![Pt1_localhost](screenshots/Pt1_localhost.png "Is it possible to access an application running on localhost using the following IP addresses?")

#### 1.3. Network ranges and segments
1) `for ip in 10.0.0.45 134.43.0.2 192.168.4.2 172.20.250.4 172.0.2.1 192.172.0.1 172.68.0.2 172.16.255.255 10.10.10.10 192.169.168.1; do echo -n "$ip: "; ipcalc -b "$ip" | grep -q "Private" && echo "Private" || echo "Public"; done`  
![Pt1_privatePublic](screenshots/Pt1_privatePublic.png "Private or public IP?")
2) `ipcalc -b 10.10.0.0/18` ⇒ **10.10.0.2, 10.10.10.10, 10.10.1.255**  
![Pt1_inRange](screenshots/Pt1_inRange.png "Which of the listed gateway IP addresses are possible for *10.10.0.0/18* network?")

## Part 2. Static routing between two machines
- ws1 `ip a`  
![Pt2_ipa1](screenshots/Pt2_ipa1.png "ip a")
- ws2 `ip a`  
![Pt2_ipa2](screenshots/Pt2_ipa2.png "ip a")
- ws1 `sudo vi /etc/netplan/00-installer-config.yaml`  
![Pt2_netplan1](screenshots/Pt2_netplan1.png "netplan")
- ws2 `sudo vi /etc/netplan/00-installer-config.yaml`  
![Pt2_netplan2](screenshots/Pt2_netplan2.png "netplan")
- ws1 `sudo netplan apply`  
![Pt2_netplanApply1](screenshots/Pt2_netplanApply1.png "netplan apply")
- ws2 `sudo netplan apply`  
![Pt2_netplanApply2](screenshots/Pt2_netplanApply2.png "netplan apply")

#### 2.1. Adding a static route manually
- ws1 `sudo ip r add 172.24.116.8 dev enp0s8`  
![Pt2_ipradd1](screenshots/Pt2_ipradd1.png "add route")
- ws2 `sudo ip r add 192.168.100.10 dev enp0s8`  
![Pt2_ipradd2](screenshots/Pt2_ipradd2.png "add route")
- ws1 `ping -c 20 172.24.116.8`  
![Pt2_ping1](screenshots/Pt2_ping1.png "ping")
- ws2 `ping -c 20 192.168.100.10`  
![Pt2_ping2](screenshots/Pt2_ping2.png "ping")

#### 2.2. Adding a static route with saving
- В материалах к заданию от нас требуется подключить виртуальные машины с помощью адаптера с типом подключения "Внутренняя сеть". Решения:
     1) Использовать одну подсеть для ws1 и ws2
     2) Создать третью VM-роутер
     3) Люто костылить

- Люто костылить
   - ws1 `sudo vi /etc/netplan/00-installer-config.yaml`  
   ![Pt2_cnetplan1](screenshots/Pt2_cnetplan1.png "netplan")
   - ws2 `sudo vi /etc/netplan/00-installer-config.yaml`  
   ![Pt2_cnetplan2](screenshots/Pt2_cnetplan2.png "netplan")
   - ws1 `ping -c 5 172.24.116.8`  
   ![Pt2_ping3](screenshots/Pt2_ping3.png "ping")
   - ws2 `ping -c 5 192.168.100.10`  
   ![Pt2_ping4](screenshots/Pt2_ping4.png "ping")

- Использовать одну подсеть для ws1 и ws2
   - ws1 `sudo vi /etc/netplan/00-installer-config.yaml`  
   ![Pt2_cnetplan1](screenshots/Pt2_Anetplan1.png "ws1 address: 192.168.100.10")
   - ws2 `sudo vi /etc/netplan/00-installer-config.yaml`  
   ![Pt2_cnetplan2](screenshots/Pt2_Anetplan2.png "ws2 address: 192.168.100.20")
   - ws1 `ping -c 5 192.168.100.20`  
   ![Pt2_ping3](screenshots/Pt2_pingA1.png "ping")
   - ws2 `ping -c 5 192.168.100.10`  
   ![Pt2_ping4](screenshots/Pt2_pingA2.png "ping")

- Создать третью VM-роутер
   - SSH из WSL2 не работал к ws2 с добавлением внутренней сети.
   - Пакеты доходили до машины (tcpdump показал SYN). Ответов не было...
   - ip route get показал, что система пытается использовать enp0s8 для WSL
   - Причина в том, что 172.16.0.0/12 - слишком огромная сеть и адрес WSL попадает в неё.
   - Локальный маршрут (dev enp0s8) приоритетнее default маршрута (настройки metric 100 для NAT и metric 300 для внутренней сети не помогает в данной ситуации)
   - ws1 `sudo vi /etc/netplan/00-installer-config.yaml`  
   ![Pt2_3netplan1](screenshots/Pt2_3netplan1.png "WSL в NAT")
   - ws2 `sudo vi /etc/netplan/00-installer-config.yaml`  
   ![Pt2_3netplan2](screenshots/Pt2_3netplan2.png "WSL в NAT")
   - ws3 `sudo vi /etc/netplan/00-installer-config.yaml`  
   ![Pt2_3netplan3](screenshots/Pt2_3netplan3.png "WSL в NAT")
   - Проверка ws1  
   ![Pt2_test1](screenshots/Pt2_test1.png "ip r, тест подключения к ws2, ws3 и интернету")
   - Проверка ws2  
   ![Pt2_test2](screenshots/Pt2_test2.png "ip r, тест подключения к ws1, ws3 и интернету")
   - Проверка ws3 (Роутер)  
   ![Pt2_test3](screenshots/Pt2_test3.png "ip r, тест подключения к ws1, ws2 и интернету")
## Part 3. **iperf3** utility
#### 3.1. Connection speed
- 8 Mbps = 1 MB/s; 100 MB/s = 800 000 Kbps; 1 Gbps = 1000 Mbps

#### 3.2. **iperf3** utility
- ws1 `sudo ufw allow 5201` then `iperf3 -s -f K`  
![Pt3_iperfS](screenshots/Pt3_iperfS.png "allow port & iperf3 server mode")
- ws2 `iperf3 -c 192.168.100.10 -f K`  
![Pt3_iperfC](screenshots/Pt3_iperfC.png "iperf3 client mode")
- ws2 `iperf3 -c 192.168.100.10 -f g -R`  
![Pt3_iperfR](screenshots/Pt3_iperfR.png "iperf3 client reverse mode")
- Connection speed: **2.4 Gbits/sec**

## Part 4. Network firewall
#### 4.1. **iptables** utility
- ws1 /etc/firewall.sh:  
![firewall1](screenshots/Pt4_firewall1.png "ws1 firewall.sh contents")
- ws2 /etc/firewall.sh:  
![firewall2](screenshots/Pt4_firewall2.png "ws2 firewall.sh contents")
- ws1 `sudo chmod +x /etc/firewall.sh` and `sudo /etc/firewall.sh`  
![launch1](screenshots/Pt4_launch1.png "ws1 firewall.sh is running")
- ws2 `sudo chmod +x /etc/firewall.sh` and `sudo /etc/firewall.sh`  
![launch2](screenshots/Pt4_launch2.png "ws2 firewall.sh is running")
- Firewall strategy description  
**ws1:**  
Правила применяются последовательно. Первое ICMP-правило REJECT будет блокировать ответы ping.  
Второе ICMP-правило ACCEPT никогда не сработает, так как пакеты уже обработаны первым правилом.  
**ws2:**  
Правила применяются последовательно. Первое ICMP-правило ACCEPT будет пропускать ответы ping.  
Второе ICMP-правило REJECT никогда не сработает, так как пакеты уже обработаны первым правилом.

#### 4.2. **nmap** utility
- ws1. ping **ws2** `ping -c 3 172.24.116.8` and **ws3 router** `ping -c 3 172.24.116.1`  
![Pt4_ping1](screenshots/Pt4_ping1.png "ping")
- ws2. ping **ws1** `ping -c 3 192.168.100.10` and **ws3 router** `ping -c 3 192.168.100.1`  
![Pt4_ping2](screenshots/Pt4_ping2.png "ping")
- ws2 `nmap 192.168.100.10`  
![Pt4_nmap](screenshots/Pt4_nmap.png "nmap output")

## Part 5. Static network routing
Сеть:  
![part5_network](screenshots/Pt5_network.png)
- Настройки Virtualbox:
  1) ws11:  
    Адаптер 1 - NAT  
    Адаптер 2 - Внутренняя сеть (intnet0)
  2) ws21:  
    Адаптер 1 - NAT  
    Адаптер 2 - Внутренняя сеть (intnet1)
  3) ws22:  
    Адаптер 1 - NAT  
    Адаптер 2 - Внутренняя сеть (intnet1)
  4) r1:  
    Адаптер1 - NAT  
    Адаптер 2 - Внутренняя сеть (intnet0)  
    Адаптер 3 - Внутренняя сеть (intnetC)
  5) r2:  
    Адаптер1 - NAT  
    Адаптер 2 - Внутренняя сеть (intnetC)  
    Адаптер 3 - Внутренняя сеть (intnet1)

#### 5.1. Configuration of machine addresses
- Для того, чтобы переименовать интерфейс в netplan узнаем его MAC-адрес с помощью `sudo lshw -C network`
- Настройка конфигурации машин в *etc/netplan/00-installer-config.yaml* согласно сети на рисунке:  
![Pt5.1_ws11-netplan](screenshots/Pt5.1_ws11-netplan.png "netplan ws11")  
![Pt5.1_ws21-netplan](screenshots/Pt5.1_ws21-netplan.png "netplan ws21")  
![Pt5.1_ws22-netplan](screenshots/Pt5.1_ws22-netplan.png "netplan ws22")  
![Pt5.1_r1-netplan](screenshots/Pt5.1_r1-netplan.png "netplan r1")  
![Pt5.1_r2-netplan](screenshots/Pt5.1_r2-netplan.png "netplan r2")  

- `sudo netplan apply` затем `ip -4 a`  
![Pt5.1_ws11-restart](screenshots/Pt5.1_ws11-restart.png "check ws11")  
![Pt5.1_ws21-restart](screenshots/Pt5.1_ws21-restart.png "check ws21")  
![Pt5.1_ws22-restart](screenshots/Pt5.1_ws22-restart.png "check ws22")  
![Pt5.1_r1-restart](screenshots/Pt5.1_r1-restart.png "check r1")  
![Pt5.1_r2-restart](screenshots/Pt5.1_r2-restart.png "check r2")  

- `ping -c 3 10.20.0.20`  
![Pt5.1_ping1](screenshots/Pt5.1_ping1.png "ping ws22")

- `ping -c 3 10.10.0.1`  
![Pt5.1_ping2](screenshots/Pt5.1_ping2.png "ping r1")

#### 5.2. Enabling IP forwarding
- `sudo sysctl -w net.ipv4.ip_forward=1`  
![Pt5.2_forwdA1](screenshots/Pt5.2_forwdA1.png "temporary IP forwarding r1")  
![Pt5.2_forwdA2](screenshots/Pt5.2_forwdA2.png "temporary IP forwarding r2")  

- `sudo vi /etc/sysctl.conf`  
![Pt5.2_forwdB1](screenshots/Pt5.2_forwdB1.png "permanent IP forwarding r1")  
![Pt5.2_forwdB2](screenshots/Pt5.2_forwdB2.png "permanent IP forwarding r2")  

#### 5.3. Default route configuration
- Маршрут по умолчанию (шлюз) для рабочих станций  
![Pt5.3_gw1](screenshots/Pt5.3_gw1.png "default gw ws11")  
![Pt5.3_gw2](screenshots/Pt5.3_gw2.png "default gw ws21")  
![Pt5.3_gw3](screenshots/Pt5.3_gw3.png "default gw ws22")  

- `ip r | grep eth0`  
![Pt5.3_ipR1](screenshots/Pt5.3_ipR1.png "ip R ws11")  
![Pt5.3_ipR2](screenshots/Pt5.3_ipR2.png "ip R ws21")  
![Pt5.3_ipR3](screenshots/Pt5.3_ipR3.png "ip R ws22")

- Пропинговать роутер r2 `ping -c 4 10.100.0.12` ☹  
![Pt5.3_ping](screenshots/Pt5.3_ping.png "ping r2")
- Как видно из результата выполнения команды `sudo tcpdump -tn -i eth0`, пинг доходит ^^  
![Pt5.3_tcpdump](screenshots/Pt5.3_tcpdump.png "tcpdump r2")
- Но не возращается обратно, что мы и исправим в следующем пункте!

#### 5.4. Adding static routes
- Добавить в роутеры r1 и r2 статические маршруты:  
![Pt5.4_r1-netplan](screenshots/Pt5.4_r1-netplan.png "netplan r1")  
![Pt5.4_r2-netplan](screenshots/Pt5.4_r2-netplan.png "netplan r2")

- `ip r | grep eth` - показать таблицы с маршрутами на обоих роутерах  
![Pt5.4_ipR1](screenshots/Pt5.4_ipR1.png "ip r r1")  
![Pt5.4_ipR2](screenshots/Pt5.4_ipR2.png "ip r r2")

- `ip r list 10.10.0.0/[маска сети]` и `ip r list 0.0.0.0/0`  
![Pt5.4_ipR3](screenshots/Pt5.4_ipR3.png "ip r list 10.10.0.0/18` и `ip r list 0.0.0.0/0")
- Для адреса 10.10.0.0/\[маска сети\] был выбран маршрут, отличный от 0.0.0.0/0 потому,  
что маршрутизатор использует алгоритм Longest Prefix Match и всегда выбирает маршрут с самой длинной маской подсети (наибольшим префиксом)  
 из всех подходящих вариантов.

#### 5.5. Making a router list
- ws11 `traceroute 10.20.0.10  --icmp`  
![Pt5.5_traceroute](screenshots/Pt5.5_traceroute.png "traceroute") 
- r1 `sudo tcpdump -tnv -i eth0 | grep -i icmp`  
![Pt5.5_tcpdump](screenshots/Pt5.5_tcpdump.png "вызов и вывод команды tcpdump -tnv -i eth0 с фильтром только по нужным сообщениям")
- Утилита traceroute определяет маршрут до узла, последовательно увеличивая значение TTL в IP-пакетах. Каждый маршрутизатор уменьшает TTL на 1. Когда TTL достигает нуля, маршрутизатор отбрасывает пакет и отправляет ICMP-сообщение Time Exceeded. Traceroute фиксирует адрес отправителя ICMP-ответа как очередной узел маршрута. Процесс продолжается до тех пор, пока пакет не достигнет конечного узла, который отвечает ICMP-сообщением о достижении цели.

#### 5.6. Using **ICMP** protocol in routing
- ws11 `ping -c 1 10.30.0.111`  
![Pt5.6_1](screenshots/Pt5.6_1.png "ping")
- r1 `sudo tcpdump -n -i eth0 icmp`  
![Pt5.6_2](screenshots/Pt5.6_2.png "tcpdump")

## Part 6. Dynamic IP configuration using **DHCP**
- r2 `sudo apt install isc-dhcp-server`  
- r2 `sudo vi  /etc/dhcp/dhcpd.conf`  
![Pt6_r2-dhcpd](screenshots/Pt6_r2-dhcpd.png "dhcpd.conf file for r2")  
- r2 `sudo vi /etc/resolv.conf` - в изменении этого конфига нет смысла, т.к. мы в Ubuntu 20.04 и настроили netplan, но система исправит специально сломанный по заданию конфиг автоматически  
![Pt6_r2-resolv](screenshots/Pt6_r2-resolv.png "resolv.conf file for r2")  
- r2 `sudo systemctl restart isc-dhcp-server`  
- ws21 `sudo reboot` 
- В задании не сказано, но в приведённых выше действиях нет смысла без изменения конфига netplan (dhcp-сервер: включить)  
![Pt6_ws21-netplan](screenshots/Pt6_ws21-netplan.png "ws21 netplan") 
- ws21 `sudo netplan apply`  
- ws21 `ip a`  
![Pt6_ws21-ipA](screenshots/Pt6_ws21-ipA.png "ws21 ip a output")  
- ws21 `ping -c 4 10.20.0.20`  
![Pt6_ws21-ping](screenshots/Pt6_ws21-ping.png "ping ws22")
- ws22 `ping -c 4 10.20.0.2` - пинг ws21 по динамическому ip  
![Pt6_ws22-ping](screenshots/Pt6_ws22-ping.png "ping ws21")

##### Specify MAC address at ws11 by adding to *etc/netplan/00-installer-config.yaml*:
- ws11 изменить MAC-адрес  
![Pt6_ws11-mac](screenshots/Pt6_ws11-mac.png "ws11 MAC")  
   - Примечание: если назначать новый MAC в netplan, то возникают странные баги
- ws11 `sudo vi /etc/netplan/00-installer-config.yaml`  
![Pt6_ws11-netplan](screenshots/Pt6_ws11-netplan.png "ws11 netplan")  
- ws11 `sudo reboot` 
- ws11 `ip link show eth0` - более изящный способ посмотреть MAC-адрес интерфейса, чем `sudo lshw -C network`, использовавшийся в Части 5  
![Pt6_ws11-ipLink](screenshots/Pt6_ws11-ipLink.png "ws11 ip link")

##### Сonfigure r1 the same way as r2, but make the assignment of addresses strictly linked to the MAC-address (ws11). Run the same tests
- r1 `sudo apt install isc-dhcp-server`  
- r1 `sudo vi  /etc/dhcp/dhcpd.conf`  
![Pt6_r1-dhcpd](screenshots/Pt6_r1-dhcpd.png "dhcpd.conf file for r1")  
- r1 `sudo vi /etc/resolv.conf`  
![Pt6_r1-resolv](screenshots/Pt6_r1-resolv.png "resolv.conf file for r1")  
- r1 `sudo systemctl restart isc-dhcp-server`  
- ws11 `sudo reboot`  
- ws11 `ip a`  
![Pt6_ws11-ipA](screenshots/Pt6_ws11-ipA.png "ws11 ip a output")  
- ws11 `ping -c 4 10.20.0.20`   
![Pt6_ws11-ping](screenshots/Pt6_ws11-ping.png "ping ws22")
- ws22 `ping -c 4 10.10.0.20` - пинг ws11 по динамическому ip  
![Pt6_ws22-ping2](screenshots/Pt6_ws22-ping2.png "ping ws11")

##### Request IP address update from ws21
- ws21 `ip a | grep eth0` - IP before update  
![Pt6_ws21-ipBefore](screenshots/Pt6_ws21-ipBefore.png "IP before")  
- ws21 `sudo dhclient -r eth0` затем `sudo dhclient -v eth0`  
![Pt6_ws21-ipAfter](screenshots/Pt6_ws21-ipAfter.png "IP after") 
- Объяснение:  
   - `sudo dhclient -r eth0` - Освободить текущий IP
   - `sudo dhclient -v eth0` - Запросить новый IP

## Part 7. **NAT**
- ws22 `sudo apt install apache2`
- ws22 `sudo vi /etc/apache2/ports.conf`  
![Pt7_ws22-apache](screenshots/Pt7_ws22-apache.png "ports.conf")
- r1 `sudo apt install apache2`
- r1 `sudo vi /etc/apache2/ports.conf`  
![Pt7_r1-apache](screenshots/Pt7_r1-apache.png "ports.conf")
- ws22 `sudo service apache2 start`  
![Pt7_ws22-start](screenshots/Pt7_ws22-start.png "service apache2 start")
- r1 `sudo service apache2 start`  
![Pt7_r1-start](screenshots/Pt7_r1-start.png "service apache2 start")
- r2 `sudo vi /etc/firewall.sh`  
![Pt7_r2-iptables](screenshots/Pt7_r2-iptables.png "iptables")  
- r2 `sudo chmod +x /etc/firewall.sh` and `sudo /etc/firewall.sh`  
![Pt7_r2-iptablesRun](screenshots/Pt7_r2-iptablesRun.png "iptables")
- r1 `ping -c 3 10.20.0.20`  
![Pt7_r1-ping](screenshots/Pt7_r1-ping.png "ping ws22") 
- ws22 `ping -c 3 10.10.0.1`  
![Pt7_ws22-ping](screenshots/Pt7_ws22-ping.png "ping r1") 
- r2 `sudo vi /etc/firewall.sh`  
![Pt7_r2-iptables2](screenshots/Pt7_r2-iptables2.png "iptables allow ICMP")
- r1 `ping -c 3 10.20.0.20`  
![Pt7_r1-ping2](screenshots/Pt7_r1-ping2.png "ping ws22") 
- ws22 `ping -c 3 10.10.0.1`  
![Pt7_ws22-ping2](screenshots/Pt7_ws22-ping2.png "ping r1") 
- r2 `sudo vi /etc/firewall.sh`  
![Pt7_r2-iptables3](screenshots/Pt7_r2-iptables3.png "iptables DNAT SNAT")
- ws22 `telnet 10.10.0.1 80`  
![Pt7_telnet1](screenshots/Pt7_telnet1.png "test SNAT telnet to the Apache server on r1")
- r1 `telnet 10.20.0.1 8080`  
![Pt7_telnet2](screenshots/Pt7_telnet2.png "test DNAT telnet to the Apache server on ws22 via r2")

## Part 8. Bonus. Introduction to **SSH Tunnels**
- r2 `sudo vi /etc/firewall.sh`  
![Pt8_r2-iptables](screenshots/Pt8_r2-iptablesRun.png "iptables")  
- r2 `sudo chmod +x /etc/firewall.sh` and `sudo /etc/firewall.sh`  
- ws22 `sudo apt install apache2` - Примечание: на время установки выставить в netplan `metric: 300` для маршрута eth0, затем удалить  
- ws22 `sudo vi /etc/apache2/ports.conf`  
![Pt8_ws22-apache](screenshots/Pt8_ws22-apache.png "ports.conf")

##### Use *Local TCP forwarding* from ws21 to ws22 to access the web server on ws22 from ws21 & check
- ws21 `ssh-keygen` & `cat ~/.ssh/id_rsa.pub`  
![Pt8_keygen](screenshots/Pt8_cat&keygen1.png "ssh-keygen")
- ws22 `echo "public_key" >> ~/.ssh/authorized_keys`  
![Pt8_paste](screenshots/Pt8_paste.png "paste key")
- ws22 `sudo systemctl restart ssh`  
- ws21 `ssh -L 8081:localhost:80 -p 2022 elinorco@10.20.0.20`  
![Pt8_ssh1](screenshots/Pt8_ssh1.png "Local TCP forwarding SUCCESS")
- ws21 `telnet 127.0.0.1 8081`  
![Pt8_telnet1](screenshots/Pt8_telnet1.png "Check SUCCESS")

##### Use *Remote TCP forwarding* from ws11 to ws22 to access the web server on ws22 from ws11 & check
- Проблема в том, что для *Remote TCP forwarding* нужно ssh соединение ws11 -> ws22, но c текущими настройками фаервола это невозможно.  
![Pt8_nope](screenshots/Pt8_nope.png "Нет соединения")
- Я вижу 2 варианта:
   - Сделать reverse tunnel от ws22 к ws11
   - Добавить правило на r2 и установить прямой remote forward

- **Сделать reverse tunnel от ws22 к ws11** *<- правильное решение*
   - ws22 `ssh-keygen` & `cat ~/.ssh/id_rsa.pub`  
![Pt8_cat&keygen2](screenshots/Pt8_cat&keygen2.png "ssh-keygen & cat")
   - ws11 `echo "public_key" >> ~/.ssh/authorized_keys`  
![Pt8_paste2](screenshots/Pt8_paste2.png "Pt8_paste2.png")
   - ws11 `sudo systemctl restart ssh` 
   - ws22 `ssh -R 8082:localhost:80 -p 2022 elinorco@10.10.0.2`  
![Pt8_ssh2](screenshots/Pt8_ssh2.png "Reverse tunnel SUCCESS")
   - ws11 `telnet 127.0.0.1 8082`  
![Pt8_telnet2](screenshots/Pt8_telnet2.png "Check SUCCESS")

- **Добавить правило на r2 и установить прямой remote forward**
   - r2 `sudo vi /etc/firewall.sh` затем `sudo /etc/firewall.sh`  
![Pt8_rule](screenshots/Pt8_rule.png "FORWARD for SSH to ws22")  
![Pt8_apply](screenshots/Pt8_apply.png "apply")
   - ws11 `ssh-keygen` & `cat ~/.ssh/id_rsa.pub`  
![Pt8_cat&keygen3](screenshots/Pt8_cat&keygen3.png "ssh-keygen & cat")
   - ws22 `echo "public_key" >> ~/.ssh/authorized_keys`  
![Pt8_paste3](screenshots/Pt8_paste3.png "Pt8_paste3.png")
   - ws22 `sudo systemctl restart ssh`  
   - ws11 `ssh -R 8083:localhost:80 -p 2022 elinorco@10.20.0.20`  
![Pt8_ssh3](screenshots/Pt8_ssh3.png "remote forward SUCCESS")
   - ws11 `telnet 127.0.0.1 8083`  
![Pt8_telnet3](screenshots/Pt8_telnet3.png "Check FAIL")
   - ws11 `ss -tlnp | grep 8083` При этом порт не открывается  
![Pt8_ss](screenshots/Pt8_ss.png "порт не открылся!")
   - ws11 `ssh -v -R 8083:localhost:80 -p 2022 elinorco@10.20.0.20` Выдаёт что-то вроде:  
      - debug1: Remote connections from LOCALHOST:8083 forwarded to local address localhost:80
      - debug1: remote forward success for: listen 8083, connect localhost:80
      - debug1: All remote forwarding requests processed
   - ws11 `ssh -R 8083:localhost:80 -p 2022 elinorco@127.0.0.1` при подключении к 127.0.0.1...  
![Pt8_localhost-ssh](screenshots/Pt8_localhost-ssh.png "loopback")
   - ws11 `ss -tlnp | grep 8083` ...порт открывается!  
![Pt8_ss2](screenshots/Pt8_ss2.png "УЖС")
 - Таким образом, правильным решением будет reverse tunnel. Доступ осуществляется с ws11 на ws22, хотя инициатор соединения - ws22.

