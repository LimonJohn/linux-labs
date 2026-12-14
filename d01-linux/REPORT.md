# Отчёт по проекту D01_Linux

Выполнил: LimonJohn

---

## Contents
1. [Установка ОС](#part-1-установка-ос)
2. [Создание пользователя](#part-2-создание-пользователя)
3. [Настройка сети ОС](#part-3-настройка-сети-ос)
4. [Обновление ОС](#part-4-обновление-ос)
5. [Использование команды  sudo](#part-5-использование-команды-sudo)
6. [Установка и настройка службы времени](#part-6-установка-и-настройка-службы-времени)
7. [Установка и использование текстовых редакторов](#part-7-установка-и-использование-текстовых-редакторов)
8. [Установка и базовая настройка сервиса SSHD](#part-8-установка-и-базовая-настройка-сервиса-sshd)
9. [Установка и использование утилит top, htop](#part-9-установка-и-использование-утилит-top-htop)
10. [Использование утилиты fdisk](#part-10-использование-утилиты-fdisk)
11. [Использование утилиты df](#part-11-использование-утилиты-df)
12. [Использование утилиты du](#part-12-использование-утилиты-du)
13. [Установка и использование утилиты ncdu](#part-13-установка-и-использование-утилиты-ncdu)
14. [Работа с системными журналами](#part-14-работа-с-системными-журналами)
15. [Использование планировщика заданий CRON](#part-15-использование-планировщика-заданий-cron)

## Part 1. Установка ОС

- ![OS-version](screenshots/Part1_ver.png "Версия ОС")

## Part 2. Создание пользователя

- ![adduser](screenshots/Part2_adduser.png "Создание пользователя")
- ![usermod](screenshots/Part2_usermod.png "Добавление пользователя в группу 'adm'")
- ![test](screenshots/Part2_elinorco.png "Присутствие пользователя в группе 'adm'")
- ![cat-output](screenshots/Part2_users.png "Вывод команды 'cat /etc/passwd'")

## Part 3. Настройка сети ОС

- Имя сервера задано из-под пользователя `elinorco`; права на sudo предварительно выданы через `visudo`.
- ![visudo](screenshots/Part3_visudo.png "Право использовать sudo")
- ![sethostname](screenshots/Part3_sethostname.png "Изменение имени сервера")

- sudo vim /etc/hosts
- ![hosts](screenshots/Part3_hosts.png "Проверим и изменим имя сервера в 'hosts'")
- ![set-timezone](screenshots/Part3_timezone.png "Изменение временной зоны")
- ![deviceNames](screenshots/Part3_lo.png "Названия сетевых интерфейсов")

- В отчёте дай объяснение наличию интерфейса lo.  
Интерфейс lo (loopback) - это виртуальный сетевой интерфейс, который создается автоматически при установке операционной системы.  
Наличие интерфейса lo в Ubuntu Server является стандартной и обязательной особенностью операционной системы, а не следствием какой-либо специальной настройки. Его основное назначение - обеспечить сетевое соединение приложений и служб внутри самого сервера, без необходимости использования физических сетевых плат.  
Отсутствие или неработоспособность петлевого интерфейса указывает на проблемы в системе.
- Система уже автоматически получила IP адрес от DHCP сервера, встроенного в VirtualBox ([подробнее тут](https://www.virtualbox.org/manual/ch06.html#network_nat)). Однако командами `sudo dhclient -r enp0s3`, затем `sudo dhclient -v enp0s3` можно запросить IP адрес вручную.
- ![private-ip](screenshots/Part3_private_ip.png "ip устройства")

- В отчёте дай расшифровку DHCP.  
Протокол динамической конфигурации хоста (DHCP) — это протокол управления сетью, который автоматически назначает IP-адреса и другие параметры конфигурации устройствам в сети, обеспечивая их эффективное взаимодействие. Этот процесс устраняет необходимость ручной настройки IP-адресов, делая управление сетью проще и эффективнее.
- ![gwAndIp](screenshots/Part3_gwAndThings.png "Вывод внутреннего IP-адреса шлюза (Default Gateway) и внешнего IP-адрес (IP)")

- На этом моменте у меня слетела убунта, после некоторого количества мытарств я поставил её заново, но опять мучиться со стандартным терминалом не было никакого желания. Я выбрал быть счастливым и Windows Terminal.
- ![netplanSearch](screenshots/Part3_netplanSearch.png "Поиск конфига")
- ![netplan_config](screenshots/Part3_netplan.png "Ввод статического ip, gw, dns")

- Поменяем настройки VirtualBox в меню проброса портов, чтобы и дальше наслаждаться прекрасным терминалом. 
- ![portForwarding_menu](screenshots/Part3_portForwarding.png "Ввод статического ip, gw, dns")
- ![let's_verify](screenshots/Part3_PROVERKAAA.png "Проверка заданных значений после перезагрузки")
- ![ping](screenshots/Part3_ping.png "Пингуем cloudflare и yandex")

- Теперь я верну IP в стандартное для VirtualBox значение `10.0.2.15` в целях соблюдения соответствия с [документацией к VirtualBox](https://www.virtualbox.org/manual/ch06.html#network_nat) на случай, если в будущем понадобится держать сразу несколько виртуальных машин.

## Part 4. Обновление ОС

- ![ping](screenshots/Pt4_upgrade.png "Всё обновлено") 

## Part 5. Использование команды **sudo**

- Sudo (англ. substitute user do, дословно «подменить пользователя и выполнить») позволяет системному администратору делегировать полномочия, чтобы дать некоторым пользователям (или группе пользователей) возможность запускать некоторые (или все) команды c правами суперпользователя, `sudo` логирует все команды и неудачные попытки доступа для аудита безопасности.  
  * Минимизирует время работы под рутом
  * Гибкая настройка прав доступа
  * Аудит действий
  * Пользователь вводит свой пароль, а не пароль root, что удобно

- `sudo visudo`
- ![visudo](screenshots/Part3_visudo.png "Право использовать sudo")
- ![hostname](screenshots/Pt4_hostname.png "Изменённый hostname")

## Part 6. Установка и настройка службы времени

- ![ntpOn](screenshots/Pt6_ntpOn.png "NTPSynchronized=yes")
- `sudo vi /etc/systemd/timesyncd.conf`
  * ![timesyncd.conf](screenshots/Pt6_timesyncdConf.png "Меняем сервер синхронизации времени и увеличиваем Root distance")
  * ![timesync-status](screenshots/Pt6_result.png "Проверка")

## Part 7. Установка и использование текстовых редакторов

#### VIM
- ![vimSQ](screenshots/Pt7_test_VIM.png "VIM Save & Exit") 
  * Сохранить и выйти: `Shift + ZZ`
- ![vimQ](screenshots/Pt7_edit_VIM.png "VIM Exit")
  * Выйти без сохранения: `Shift + ZQ`
- ![vimS](screenshots/Pt7_search_VIM.png "VIM Search")
  * Найти: `/` + `{pattern}` -> `Enter`
- ![vimSR](screenshots/Pt7_sr_VIM.png "VIM Search & Replace")
  * Найти & Заменить: `:` + `[range]s/{pattern}/{string}/[flags]` -> `Enter`

#### NANO
- ![nanoSQ](screenshots/Pt7_test_NANO.png "NANO Save & Exit")
  * Сохранить и выйти: `Ctrl + X` -> `Y` -> `Enter`
- ![nanoQ](screenshots/Pt7_edit_NANO.png "NANO Exit")
  * Выйти без сохранения: `Ctrl + X` -> `N`
- ![nanoS](screenshots/Pt7_search_NANO.png "NANO Search")
  * Найти: `Ctrl + W` -> `{pattern}` -> `Enter`
- ![nanoSR](screenshots/Pt7_sr_NANO.png "NANO Search & Replace")
  * Найти & Заменить: `Ctrl + \` -> `Enter` -> `{pattern}` -> `Enter` ->  `{string}` -> `Enter` -> Подтверждение замены

#### MICRO
- ![microSQ](screenshots/Pt7_test_MICRO.png "MICRO Save & Exit")
  * Сохранить и выйти: `Ctrl + S` -> `Ctrl + Q`
- ![microQ](screenshots/Pt7_edit_MICRO.png "MICRO Exit")
  * Выйти без сохранения: `Ctrl + Q` -> `N`
- ![microS](screenshots/Pt7_search_MICRO.png "MICRO Search")
  * Найти: `Ctrl + F` -> `{pattern}` -> `Enter`
- ![microSR](screenshots/Pt7_sr_MICRO.png "MICRO Search & Replace")
  * Найти & Заменить: `Ctrl + E` -> `replace {pattern} {string}` -> `Enter` -> Подтверждение замены

## Part 8. Установка и базовая настройка сервиса **SSHD**

- `sudo apt install openssh-server`
- `sudo nano /etc/ssh/sshd_config`
  * Port 2022
  * PubkeyAuthentication yes
  * PasswordAuthentication no
- `sudo systemctl restart ssh `
- `sudo ufw status`
- `sudo ufw enable`
- `sudo ufw allow 2022`
- ![ufwStatus](screenshots/Pt8_UFWstatus.png "sudo ufw status")
- ![sshdStatus](screenshots/Pt8_status.png "sudo systemctl status ssh")
- ![ps](screenshots/Pt8_ps.png "ps aux | grep sshd")
  * **ps** - команда для вывода списка процессов в Linux.  
    * **u** - человекочитаемый формат (-o user,pid,pcpu,pmem,vsz,rss,tty,stat,start_time,bsdtime,args a);  
    * **x** - вывести список всех процессов, принадлежащих пользователю (с тем же EUID, что и у ps);   
    * **a** - вывести список всех процессов с терминалом (tty);  
    * **ax** вместе - вывести список всех процессов;  
    * **grep ssh** - вывести только те строчки, где есть sshd;  
    * Pipeline `|` - перенаправляет stdout одной команды на stdin следующей.

- `sudo apt install net-tools`
- ![netstat](screenshots/Pt8_netstat.png "netstat -tan")  
  * `netstat` - **устаревшая** утилита командной строки, позволявшая получать подробную информацию о сетевых соединениях, таблицах маршрутизации и состоянии сетевых интерфейсов. Была исключена из большинства дистрибутивов GNU/Linux, **не рекомендуется к использованию и не поддерживается**.  
  * **Столбцы:** 
    * Proto - протокол (TCP/UDP);
    * Recv-Q - данные, ожидающие получения;  
    * Send-Q - данные, ожидающие отправки;  
    * Local Address - локальный адрес и порт;  
    * Foreign Address - удалённый адрес и порт;  
    * State - состояние соединения.
  * **Ключи:**
    * **t** - вывести только TCP-сокеты;
    * **a** - вывести как прослушиваемые, так и непрослушиваемые (для TCP это означает - установленные соединения) сокеты;
    * **n** - не преобразовывать (do not try to resolve) имена служб.

- Различия между [::], 0.0.0.0:* и 127.0.0.1:*

  |   Адрес   | Протокол |                Значение               |                    Доступность                    |   |
  |:---------:|:--------:|:-------------------------------------:|:-------------------------------------------------:|---|
  | 0.0.0.0   | IPv4     | Все IPv4-интерфейсы                   | С любого адреса (локально, из сети, из интернета) |   |
  | [::]      | IPv6     | Все IPv6-интерфейсы                   | С любого IPv6-адреса                              |   |
  | 127.0.0.1 | IPv4     | Только loopback-интерфейс             | Только с этой машины                              |   |
  | ::1       | IPv6     | IPv6 loopback-адрес                   | Только с этой машины                              |   |

**Пример использования современной версии netstat:**
- ![ss](screenshots/Pt8_ssTAN.png "ss -tan")

## Part 9. Установка и использование утилит **top**, **htop**

- По выводу команды top определены:

  |                           Параметр                           |     Значение     |
  |:------------------------------------------------------------:|:----------------:|
  |                                                       uptime | 2h 28 min        |
  |                      количество авторизованных пользователей | 1                |
  |                                     средняя загрузка системы | 0.00, 0.00, 0.00 |
  |                                   общее количество процессов | 107              |
  |                                                 загрузка cpu | 0.0 %            |
  |                                              загрузка памяти | 161 из 1971.3    |
  |                 pid процесса занимающего больше всего памяти | 1                |
  | pid процесса, занимающего больше всего процессорного времени | 1209             |

- В отчёт вставь скрин с выводом команды htop:
  - отсортированному по PID, PERCENT_CPU, PERCENT_MEM, TIME;
    - ![PID](screenshots/Pt9_PID.png "PID")
    - ![PERCENT_CPU](screenshots/Pt9_PERCENT_CPU.png "PERCENT_CPU")
    - ![PERCENT_MEM](screenshots/Pt9_PERCENT_MEM.png "PERCENT_MEM")
    - ![TIME](screenshots/Pt9_TIME.png "TIME")
  - отфильтрованному для процесса sshd;
    - ![SSHD](screenshots/Pt9_SSHD.png "SSHD")
  - с процессом syslog, найденным, используя поиск;
    - ![syslog](screenshots/Pt9_SYSLOG.png "syslog")
  - с добавленным выводом hostname, clock и uptime.
    - ![hcu](screenshots/Pt9_added.png "hostname, clock and uptime")

## Part 10. Использование утилиты **fdisk**

- `sudo fdisk -l`
  * ![fdisk](screenshots/Pt10_fdisk.png "Запустить команду fdisk -l")
  * Disk /dev/sda: 25 GiB, 26843545600 bytes, 52428800 sectors
- `swapon -s`
  * ![swapon](screenshots/Pt10_swapon.png "Размер swap")
  * Swap: 2 GiB

## Part 11. Использование утилиты **df**

- ![df1](screenshots/Pt11_df1.png "df /")
  * Размер раздела: 11758760 1K-blocks;
  * Размер занятого пространства: 4963732 1K-blocks;
  * Размер свободного пространства: 6175920 1K-blocks;
  * Процент использования: 45 %;
    * Единица измерения: 1K-blocks, 1K-blocks - это 1024 bytes.
- ![df2](screenshots/Pt11_df2.png "df -Th /")
  * Размер раздела: 12 G;
  * Размер занятого пространства: 4.8 G;
  * Размер свободного пространства: 5.9 G;
  * Процент использования: 45 %;
    * Тип файловой системы: Ext4.

## Part 12. Использование утилиты **du**

- ![du1](screenshots/Pt12_du1.png "Вывод размера папок /home, /var, /var/log (в байтах)")
- ![du2](screenshots/Pt12_du2.png "Вывод размера папок /home, /var, /var/log (в человекочитаемом виде)")
- ![du3](screenshots/Pt12_du3.png "Вывод размера всего содержимого в /var/log (каждого вложенного элемента, используя *)")

## Part 13. Установка и использование утилиты **ncdu**

- ![install](screenshots/Pt13_install.png "Установить ncdu")
- ![ncdu_start](screenshots/Pt13_ncdu.png "sudo ncdu /")
- ![home](screenshots/Pt13_home.png "/home")
- ![var](screenshots/Pt13_var.png "/var")
- ![varLog](screenshots/Pt13_varLog.png "/var/log")

## Part 14. Работа с системными журналами

- ![dmesg](screenshots/Pt14_dmesg.png "Просмотреть /var/log/dmesg")
- ![syslog](screenshots/Pt14_syslog.png "Просмотреть /var/log/syslog")
- ![auth.log](screenshots/Pt14_auth.png "Просмотреть /var/log/auth.log")
  * Время последней успешной авторизации: 20:00:13
  * Имя пользователя: elinorco
  * Метод входа в систему: via publickey
- ![SSHd](screenshots/Pt14_sshd.png "Лог с сообщением о рестарте службы SSHd")

## Part 15. Использование планировщика заданий **CRON**

- `Запустить команду uptime через каждые 2 минуты`
- `crontab -e`
  * ![task](screenshots/Pt15_addTask.png "*/2 * * * * uptime | wall")
- ![logs](screenshots/Pt15_cronLog.png "Найти в системных журналах строчки (минимум две в заданном временном диапазоне) о выполнении")
- ![activeTasks](screenshots/Pt15_activeTasks.png "Вывести на экран список текущих заданий для CRON")
- ![final](screenshots/Pt15_final.png "Удалить все задания из планировщика заданий и вывести на экран  список текущих задач для CRON")
