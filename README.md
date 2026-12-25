1. ISP и адресация


Адреса из билета (пример справа)

```
ISP1   192.168.10.1  шлюз R1
WAN1   192.168.10.2  WAN R1
ISP2   192.168.20.1  шлюз R2
WAN2   192.168.20.2  WAN R2
GW1    192.168.3.1   LAN R1
GW2    192.168.4.1   LAN R2
LAN1   192.168.3.0/24
LAN2   192.168.4.0/24
CLI    192.168.3.2   клиент
DC     192.168.4.2   Samba
T1     172.16.0.1    туннель R1
T2     172.16.0.2    туннель R2
TNET   172.16.0.0/30
```

Везде замени обозначения реальными IP. P1/P2 — префиксы WAN, P3/P4 — LAN (например, 24). LAN1/LAN2/TNET уже включают префикс. DOM = exam.lan, REALM = EXAM.LAN, NB = EXAM. Имена портов — по факту. Клиент: GW1 и DNS DC; DC: GW2. Если маска туннеля другая, замени /30 и TNET.

Debian ISP

```
nano /etc/network/interfaces
```

```
auto lo
iface lo inet loopback

auto ens33
iface ens33 inet dhcp

auto ens34
iface ens34 inet static
    address ISP1/P1
    up ip route replace LAN1 via WAN1

auto ens35
iface ens35 inet static
    address ISP2/P2
    up ip route replace LAN2 via WAN2
```

```
systemctl restart networking
```

Временно: ip route add LAN2 via WAN2. Для сохранения — строка up в конфиге (как выше).



Форвардинг (Debian и ALT)

```
nano /etc/sysctl.d/99-router.conf
```

```
net.ipv4.ip_forward=1
```

```
sysctl --system
```

NAT только на ISP

```
apt update
apt install iptables iptables-persistent
iptables -t nat -A POSTROUTING -o ens33 -j MASQUERADE
netfilter-persistent save
```

Между офисами NAT не нужен. FORWARD должен быть разрешён.

ALT вместо маршрутизатора: IP

Если NetworkManager — nmtui. Если etcnet — файлы ниже. Пример R1: WAN ens33, LAN ens34.

```
cd /etc/net/ifaces
mkdir -p ens33 ens34
nano ens33/options
```

```
TYPE=eth
BOOTPROTO=static
CONFIG_IPV4=yes
```

```
cp ens33/options ens34/options
nano ens33/ipv4address
```

```
WAN1/P1
```

```
nano ens33/ipv4route
```

```
default via ISP1
```

```
nano ens34/ipv4address
```

```
GW1/P3
```

```
systemctl restart network
```

R2: WAN WAN2/P2, LAN GW2/P4, default via ISP2. На обоих включи forwarding (выше).

Проверка

```
ip -br a
ip route
ping WAN2
```



2. EcoRouter: интерфейсы, GRE, OSPF


R1: порты и IP

```
enable
configure terminal
hostname R1
interface wan
 ip address WAN1/P1
 exit
interface lan
 ip address GW1/P3
 exit
port ge0
 service-instance WAN
  encapsulation untagged
  connect ip interface wan
  exit
 exit
port ge1
 service-instance LAN
  encapsulation untagged
  connect ip interface lan
  exit
 exit
ip route 0.0.0.0/0 ISP1
```

R2: та же конфигурация

Меняются hostname R2, wan WAN2/P2, lan GW2/P4 и default:

```
ip route 0.0.0.0/0 ISP2
```

Необязательно при default: закрепить путь GRE до WAN соседа отдельным маршрутом:

```
R1: ip route WAN2/32 ISP1
R2: ip route WAN1/32 ISP2
```

R1:/R2: не вводить. Если две отдельные LAN — добавь интерфейс, service-instance, маршрут на ISP и network в OSPF (или AllowedIPs в WG). Для VLAN: encapsulation dot1q НОМЕР.

Сначала проверь WAN

```
do show interface
do show ip route
do ping WAN2
```

На R2 пингуй WAN1. Если не идёт — проверь ISP и forwarding.



GRE: R1

```
interface tunnel.0
 ip address T1/30
 ip tunnel WAN1 WAN2 mode gre
 ip ospf network point-to-point
 exit
```

GRE: R2

```
interface tunnel.0
 ip address T2/30
 ip tunnel WAN2 WAN1 mode gre
 ip ospf network point-to-point
 exit
```

tunnel — две n. В ip tunnel указываются WAN самих роутеров. MTU на обоих одинаковый. Без OSPF: ip route LAN2 T2 на R1; ip route LAN1 T1 на R2.

OSPF: R1

```
router ospf 1
 ospf router-id 1.1.1.1
 passive-interface default
 no passive-interface tunnel.0
 network TNET area 0
 network LAN1 area 0
 exit
```

OSPF: R2

То же самое, но router-id 2.2.2.2 и network LAN2 area 0. WAN не анонсируем.

MD5 (только если требуется)

```
interface tunnel.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 ExamKey2026
 exit
```

На обоих один ключ. GRE не шифрует трафик; MD5 защищает только обмен OSPF.

Проверка и сохранение

```
do ping T2
do show ip ospf neighbor
do show ip route ospf
end
write memory
```

На R2 пинг T1. Сосед FULL; удалённая LAN — маршрут O. Если нет: do show ip ospf interface; проверь area, passive, MTU, ключ.



3. WireGuard и SSH


WireGuard: оба ALT

Сначала настроить WAN, LAN и forwarding (стр. 1).

```
apt-get install wireguard-tools wireguard-tools-wg-quick
mkdir -p /etc/wireguard
cd /etc/wireguard
umask 077
wg genkey > private.key
wg pubkey < private.key > public.key
cat private.key
cat public.key
nano wg0.conf
```

Каждый роутер генерирует свою пару. Приватный ключ — свой, публичный — соседа.

R1: /etc/wireguard/wg0.conf

```
[Interface]
Address = T1/30
PrivateKey = ПРИВАТНЫЙ_R1
ListenPort = 51820

[Peer]
PublicKey = ПУБЛИЧНЫЙ_R2
Endpoint = WAN2:51820
AllowedIPs = T2/32, LAN2
```

R2: /etc/wireguard/wg0.conf

```
[Interface]
Address = T2/30
PrivateKey = ПРИВАТНЫЙ_R2
ListenPort = 51820

[Peer]
PublicKey = ПУБЛИЧНЫЙ_R1
Endpoint = WAN1:51820
AllowedIPs = T1/32, LAN1
```

Вставь настоящие ключи вместо подписей. AllowedIPs — адрес соседа и сети за ним.



Запуск WireGuard: оба

```
chmod 600 /etc/wireguard/wg0.conf
systemctl enable --now wg-quick@wg0
wg show
ping T2
```

На R2 пингуй T1. Если нет systemd-юнита: wg-quick up wg0 (временно). После правок — systemctl restart wg-quick@wg0.

Проверка: latest handshake в wg show; затем пинг удалённой LAN. Если есть файрвол — UDP 51820 и FORWARD. wg-quick сам добавляет маршруты AllowedIPs, OSPF не нужен.

Не запускай GRE и WG на одной подсети. GRE не шифрует. Для шифрования на EcoRouter — GRE over IPsec по заданию; WireGuard здесь для ALT.

SSH: сервер ALT

```
apt-get install openssh-server
systemctl enable --now sshd
```

Debian: apt install openssh-server; systemctl enable --now ssh. Используй существующего обычного пользователя. Если ALT требует группу remote: usermod -aG remote admin.

SSH: клиент, обычный пользователь

```
ssh-keygen -t ed25519
ssh-copy-id admin@DC
ssh admin@DC
```

admin — пример существующей учётки. После успешного входа по ключу на сервере:

```
nano /etc/ssh/sshd_config
```

```
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

```
sshd -t
systemctl reload sshd
```

На Debian reload ssh. Проверь Include/Match, если пароль всё ещё принимается. Не закрывай старый сеанс до проверки нового.

```
ssh admin@DC
```



4. Samba AD и групповые политики


DC: ALT Server, SRV2

IP DC/P4, шлюз GW2. До установки рабочий DNS; после создания домена DNS самого DC — 127.0.0.1 (в настройках сети).

```
hostnamectl set-hostname dc.DOM
nano /etc/hosts
```

```
DC dc.DOM dc
```

Не привязывай имя DC к 127.0.0.1 или 127.0.1.1.

```
apt-get update
apt-get install task-samba-dc
```

Если запущены smb, nmb, krb5kdc, slapd или bind — останови и отключи через ЦУС → Системные службы.

Только на новом DC: если есть шаблон smb.conf, переименуй его. Существующий домен не трогай.

```
cd /etc/samba
mv smb.conf smb.conf.bak
samba-tool domain provision --interactive
```

Realm: REALM; Domain: NB; роль: dc; DNS: SAMBA_INTERNAL; forwarder: 8.8.8.8; пароль Administrator — сложный.

```
cp /var/lib/samba/private/krb5.conf /etc/
systemctl enable --now samba
host -t SRV _ldap._tcp.DOM
kinit Administrator@REALM
klist
```

Клиент: ALT Workstation

IP CLI/P3, шлюз GW1; DNS только DC. Время должно совпадать с DC.

```
apt-get install task-auth-ad-sssd
apt-get install alterator-gpupdate
hostnamectl set-hostname cli.DOM
host -t SRV _ldap._tcp.DOM
```

ЦУС (acc) → Пользователи → Аутентификация → Active Directory / Альт Домен → SSSD. Домен DOM, рабочая группа NB, имя cli; Administrator + пароль; включить ГП.

```
reboot
```

Вход: USER@DOM (после создания пользователя) или Administrator@DOM.



ADMC и GPUI: через графику

```
apt-get install admc gpui admx-basealt
apt-get install gpupdate gpresult
```

На машине в домене под обычным пользователем получи билет администратора и открой ADMC:

```
kinit Administrator@REALM
admc
```

1. Создай OU, группу и пользователей из билета. Пользователей помести в OU и добавь в группу.

2. Объекты групповой политики → домен → нужное OU → создать и связать GPO → изменить.

Пользователи должны находиться в OU, а не просто состоять в группе. Для компьютерной политики в OU нужен компьютер. Если шаблонов нет — установи admx-basealt.

Обои на одном клиенте

Под root положи фото в общий локальный каталог (подставь реальный исходный путь):

```
mkdir -p /usr/share/backgrounds
cd /usr/share/backgrounds
cp /home/фото.jpg wallpaper.jpg
chmod 644 wallpaper.jpg
```

GPUI → Пользователь → Административные шаблоны → Система ALT → настройки своей среды → фон рабочего стола.

```
echo $XDG_CURRENT_DESKTOP
```

MATE: /usr/share/backgrounds/wallpaper.jpg. GNOME: file:///usr/share/backgrounds/wallpaper.jpg (светлая и тёмная темы).

Если ГП не включены, под root: gpupdate-setup enable.

В сеансе доменного пользователя:

```
gpupdate --force
gpresult -l
```

Выйди и войди в сеанс. Нет политики — проверь OU, DNS, время и права. Политика есть, обоев нет — проверь путь и оболочку.

Что показать

Пинг между офисами; OSPF FULL / WG handshake; SSH по ключу; вход в домен, группы в ADMC и изменённый фон.


