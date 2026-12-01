# Modul 5 Jaringan Komputer

## Daftar Isi

- [0. MikroTik Routerboard](#0-mikrotik-routerboard)
  - [0.1 Cara Akses](#01-cara-akses)
  - [0.2 Konfigurasi Default MikroTik Routerboard](#02-konfigurasi-default-mikrotik-routerboard)
  - [0.3 Cara Reset dan Backup](#03-cara-reset-dan-backup)
    - [0.3.1 Backup Konfigurasi](#031-backup-konfigurasi)
    - [0.3.2 Reset dan Restore Konfigurasi](#032-reset-dan-restore-konfigurasi)
  - [0.4 Tips dan Trik](#04-tips-dan-trik)
  - [0.5 Tutorial Pakai](#05-tutorial-pakai)
- [1. Firewall](#1-firewall)
  - [1.1 Definisi dan Fungsi](#11-definisi-dan-fungsi)
  - [1.2 Cara Kerja dan Jenis](#12-cara-kerja-dan-jenis)
    - [1.2.1 Cara Kerja Firewall](#121-cara-kerja-firewall)
    - [1.2.2 Jenis-jenis Firewall](#122-jenis-jenis-firewall)
  - [1.3 iptables dan MikroTik firewall](#13-iptables-dan-mikrotik-firewall)
    - [1.3.1 Macam-macam chain table](#131-macam-macam-chain-table)
    - [1.3.2 Tables dan Chains](#132-tables-dan-chains)
    - [1.3.3 Rules](#133-rules)
    - [1.3.4 Logging Rule](#134-logging-rule)
  - [1.4 Implementasi di MikroTik-CHR](#14-implementasi-di-mikrotik-chr)
- [2. Network Address Translation (NAT)](#2-network-address-translation-nat)
  - [2.1 Definisi (+ NAT64)](#21-definisi--nat64)
  - [2.2 Static NAT dan Dynamic NAT](#22-static-nat-dan-dynamic-nat)
  - [2.3 PAT / NAT Overload](#23-pat--nat-overload)
  - [2.4 CGNAT](#24-cgnat)
  - [2.5 Implementasi](#25-implementasi)

## 0. MikroTik Routerboard

### 0.1 Cara Akses

Ada beberapa cara untuk mengakses dan mengelola konfigurasi dari perangkat MikroTik Routerboard:

1. **WinBox**

    **a.** Download WinBox versi terbaru [disini](https://mikrotik.com/download/winbox)

    **b.** Kemudian tinggal extract file zip yang didownload dan jalankan Winbox

    ![tampilan winbox dengan 1 routerboard terkoneksi](./images/routerboard-winbox-1.png)

    **c.** Untuk melakukan koneksi ke routerboard, koneksikan **ethernet cable dari routerboard bebas dari ether2 - ether5**, seharusnya akan muncul seperti gambar di atas, kemudian klik pada mac address dari routerboard tersebut:
    ![klik mac address](./images/routerboard-winbox-2.png)

    **d.** Seharusnya username defaultnya adalah `admin` dan `` (blank) untuk password, kemudian klik tombol `Connect`
    ![connect](./images/routerboard-winbox-3.png)

    **e.** Setelah masuk ke interface, jika di prompt untuk reset password, klik `Cancel sajah` dan jika membuka terminal di winbox disuruh reset password lagi, `Ctrl+C` aja
    ![dont click the change now pw](./images/routerboard-winbox-4.png)
    ![control c on terminal](./images/routerboard-winbox-5.png)

2. **WebFig**

Untuk webfig, secara default mikrotik memiliki konfigurasi default untuk ether2-ether5 dipasang di satu interface bridge dan memiliki dhcp-server dengan subnet `192.168.88.0/24`, sehingga di browser cukup membuka halaman dengan IP `192.168.88.1`

Untuk login, sama seperti WinBox, usernamenya `admin` dan pw nya `` (blank)

![webfig login](./images/routerboard-webfig-1.png)
![webfig terminal tampilan](./images/routerboard-webfig-2.png)

3. **SSH**

Untuk koneksi routerboard lewat SSH, dapat menggunkaan command berikut:
```
ssh \
  -o HostKeyAlgorithms=ssh-rsa \
  -o PubkeyAcceptedAlgorithms=+ssh-rsa \
  admin@192.168.88.1
```

atau jika tidak bisa

```
ssh -m hmac-sha1 admin@192.168.88.1
```

Jika ada error yang mirip seperti gambar dibawah, reset SSH untuk IP `192.168.88.1` menggunakan `ssh-keygen -R 192.168.88.1`
![ssh login](./images/routerboard-ssh-1.png)

![ssh connect again](./images/routerboard-ssh-2.png)

![routerboard ssh first look](./images/routerboard-ssh-3.png)

4. **Telnet**

5. **Console Port / Serial**

> [!TIP]
>
> Best practice sebenarnya adalah menggunakan console port/serial untuk konfigurasi routerboard, namun karena sebagian besar routerboard tidak memiliki console port, untuk praktikum final bisa menggunakan kombinasi switch + winbox

### 0.2 Konfigurasi Default MikroTik Routerboard

Secara default, perangkat MikroTik Routerboard memiliki konfigurasi sebagai berikut:
 
- **Username**: `admin`, **password**: kosong (pada RouterOS versi lama) atau diminta diisi saat setup pertama (versi baru).

- IP address default pada interface ether1/ether2 biasanya `192.168.88.1/24`, dengan DHCP server aktif yang membagikan IP ke client di rentang `192.168.88.10–192.168.88.254`.

![IP address default](./images/routerboard-configuration-def-2.png)

terlihat untuk interface bridge (ether2-ether5) mempunyai IP `192.168.88.1`

- Interface list bawaan: port `ether1` biasanya difungsikan sebagai WAN (ke internet), sedangkan port lainnya digabung dalam bridge sebagai LAN.

![Interface bridge default dan WAN](./images/routerboard-configuration-def-1.png)

terlihat bahwa ether2-ether5 berada di satu interface bridge yang sama (bernama `bridge`)

- Firewall default: sudah ada rule dasar (misalnya NAT masquerade untuk akses internet dan filter rule untuk memblokir akses tidak sah dari WAN ke router).

![ip firewall di Routerboard](./images/routerboard-configuration-def-3.png)

dan dibawah ini adalah konfigurasi nat default di routerboard yang di-assign ke ether1

![NAT masquerade di routerboard](./images/routerboard-configuration-def-4.png)

- Pada beberapa seri RouterBOARD/CHR yang masih bare, bisa jadi **belum ada konfigurasi apa pun** (`/system reset-configuration no-defaults=yes`) sehingga semua interface tanpa IP dan firewall kosong.

### 0.3 Cara Reset dan Backup

#### 0.3.1 Backup Konfigurasi

Untuk backup/export file ada beberapa cara dan metode, silahkan bisa melihat di modul 4 bagian 0. [disini](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/blob/master/Modul-4/README.md)

#### 0.3.2 Reset dan Restore Konfigurasi

**Reset Konfigurasi**
 
- Soft reset lewat Winbox/terminal: 
    `/system reset-configuration` untuk mengembalikan ke konfigurasi default pabrik.
- Reset tanpa default (benar-benar kosong): 
    `/system reset-configuration no-defaults=yes`. Routerboard akan di reset penuh dan tidak akan menggunakan konfigurasi bawaan pabrik, sehingga aksesnya hanya bisa lewat WinBox.

- Hard reset lewat tombol fisik reset pada perangkat (ditekan sesuai durasi tertentu saat boot)
    berguna jika perangkat tidak bisa diakses sama sekali lewat jaringan, menggunakan clipper atau sejenis untuk menekan lobang dengan label `RES` sampai lampu indikator berlabel `ACT` atau `USR` berkedip saat Routerboard melakukan booting.

### 0.4 Tips dan Trik

**a.** Sebelum mengkonfigurasi lebih lanjut mikrotik, ada baiknya mematikan seluruh `dhcp-client` di semua ethernet port

```
/ip dhcp-client remove [find]
```

**b.** Secara default, mikrotik memiliki bridge yang membawahi port ether2-ether5, assign IP temporary menggunakan subnet bebas di sembarang port (ether1-ether5) untuk dapat melakukan akses dari winbox, webfig atau ssh

contoh:
```
/ip address add address=10.254.50.2/30 interface=ether4 disabled=no
```

Kemudian tambahkan rule firewall untuk melakukan allow port konfigurasi TCP untuk SSH dan MikroTik Default Management Port
```
/ip firewall filter add chain=input action=accept protocol=tcp src-address=10.254.50.1 dst-port=22,8291 place-before=0 comment="Temporary Management
```

Pastikan IP temporary yang terpasang di contoh atas dapat di ping dari laptop yang akan melakukan konfigurasi menggunakan ping

**c.** Hapus semua interface bridge default, `dhcp-server`, dan ip address yang terpasang ke bridge

```
/ip dhcp-server remove [find]
/ip dhcp-server network remove [find]
/ip dhcp-client remove [find]
/interface bridge port remove [find]
/ip address remove [find interface=bridge]
/interface bridge remove [find]
```

Setelah melakukan step ini, akses ke mikrotik akan terputus, dan untuk reconnect, gunakan IP address temporary tadi

**d.** Routerboard secara default tidak mengizinkan port yang digunakan untuk Protokol RIP dan OSPF, sehingga harus di allow secara manual menggunakan `/ip firewall`

Untuk RIP
```
/ip firewall filter add chain=input action=accept protocol=udp dst-port=520 in-interface=<port ethernet yang digunakan untuk routing RIP> place-before=6
```

Untuk OSPF
```
/ip firewall filter add chain=input action=accept protocol=ospf in-interface=<port ethernet yang digunakan untuk routing OSPF> place-before=6
```

**e.** Untuk dapat mengakses halaman konfigurasi lewat WinBox, pastikan interface ethernet pada lokal laptopmu tidak sedang dalam state `DOWN`.

**f.** satu interface ethernet dapat mempunyai lebih dari 1 IPv4 address.

#### 0.5 Tutorial Pakai

Bisa mengikuti tutorial ini jika dapat akses menggunakan mikrotik dari lab : [disini](./Routerboard-Tambahan/README.md)

## 1 Firewall 

### 1.1 Definisi dan Fungsi

Firewall adalah sebuah sistem keamanan pada jaringan komputer yang digunakan untuk melindungi suatu komputer dari beberapa jenis serangan dari komputer luar berdasarkan aturan keamanan (security rules) yang telah ditentukan.

Menurut Wikipedia, Firewall adalah tembok api, tembok pelindung, atau dinding api yang merupakan suatu sistem yang dirancang untuk mencegah akses yang tidak diinginkan dari atau kedalam suatu jaringan internal.

Firewall diperlukan karena keamanan, diantara pertimbangan adanya firewall adalah:

- Pencurian data pada jaringan internal
- Pengaksesan data oleh orang yang tidak berhak
- Denial of Service

### 1.2 Cara Kerja dan Jenis

#### 1.2.1 Cara Kerja Firewall

![firewall-wikipedia](https://upload.wikimedia.org/wikipedia/id/d/d6/Ilustrasi-Firewall.png?utm_source=id.wikipedia.org&utm_campaign=index&utm_content=thumbnail_unscaled&_=20070320110650)
(sumber gambar dari wikipedia)

Firewall adalah suatu mekanisme untuk melindungi keamanan jaringan komputer dengan mengizinkan lalu lintas jaringan yang dianggap aman untuk melaluinya dan mencegah lalu lintas jaringan yang tidak aman. Pengaturan lalu lintas paket tersebut berupa menyaring paket data yang keluar dan masuk di jaringan.

Paket data yang ’baik’ diperbolehkan untuk melewati jaringan dan paket yang dianggap ’jahat’ tidak diperbolehkan melewati jaringan. Firewall dapat berupa perangkat lunak atau perangkat keras yang ditanam perangkat lunak untuk memfilter paket data. Umumnya, sebuah firewall diimplementasikan dalam sebuah mesin terdedikasi, yang berjalan pada pintu gerbang (gateway) antara jaringan lokal (suatu subnet) dan jaringan (subnet) lainnya. Firewall umumnya juga digunakan untuk mengontrol akses terhadap siapa saja yang memiliki akses terhadap jaringan pribadi dari pihak luar.

Cara-cara firewall dalam melindungi jaringan komputer internal, antara lain :

- Menolak dan memblokir paket data yang datang berdasarkan sumber dan tujuan yang tidak diinginkan.
- Menolak dan menyaring paket data yang berasal dari jaringan internal ke internet. Misal, ketika ada pengguna jaringan internet akan mengakses situs yang tidak baik.
- Menolak dan menyaring paket data berdasakan konten yang tidak diinginkan. Misal, firewall yang terintegrasi pada suatu antivirus akan menyaring dan mencegah file yang sudah terjangkit virus memasuki jaringan internal.
- Melaporkan semua aktivitas jaringan dan kegiatan firewall (log).

#### 1.2.2 Jenis-jenis Firewall

![firewall types](http://acw1-nt.wikidot.com/local--files/types-of-firewalls/firewallpix.jpg)

1. **Packet-Filtering Firewall**

    tipe firewall yang memeriksa dan membandingkan alamat sumber dari paket lewat dengan aturan atau kebijakan yang telah terdaftar pada filtering firewall. Pada firewall tipe ini akan diatur apakah paket data tersebut akan diperbolehkan lewat atau menolaknya. Pada OSI layer, firewall ini bekerja pada network layer.

    Pada Linux, packet filtering firewall ditanamkan pada kernel (sebagai modul kernel, atau digabungkan ke dalam kernel) dan dapat diatur menggunakan IPTables atau firewalld yang merupakan paket aplikasi built-in pada Linux. Aturan atau kebijakan pemeriksaan paket data berdasarkan informasi yang dapat ditangkap dari packet header, antara lain :

    - IP address sumber dan tujuan.
    - Nomor port TCP/UDP sumber dan tujuan.
    - Tipe ICMP message.

    Sedangkan pada MikroTik, packet filtering firewall juga ditanamkan pada RouterOS dan dapat dikonfigurasi menggunakan command `/ip firewall <>`.

2. **Application Filter Firewall**

    Firewall ini bekerja pada application layer OSI sehingga dapat menyaring aplikasi-aplikasi yang dipakai untuk akses ke Internet. Tipe firewall ini umumnya agak mahal harganya karena lebih kompleks.

3. **Proxy Firewall**

    Fasilitas proxy server menggunakan perantara (proxy) sebagai jembatan hubungan antara LAN dan WAN/Inernet. Proxy server umumnya berfungsi pada lapisan aplikasi, oleh sebab itu sering juga disebut application firewall.

    Jika packet filter hanya berfungsi menyaring paket-paket yang diterima tanpa mengubah paket-paket tersebut, proxy server menerima dan mengubah alamat paket dengan memberikan alamat proxy server, dengan demikian, menyembunyikan alamat pengirim yang sebenarnya.

    Untuk itu, proxy server umumnya mempergunakan metode yang dinamakan Network Address Translation (NAT), yang berfungsi untuk menyembunyikan IP address pribadi yang dipakai oleh LAN. Selain memeriksa alamat paket, proxy server juga memeriksa isi paket.

4. **Stateful Inspection Firewall**

    Firewall dengan metode stateful inspection ini bekerja di antara lapisan data link dan network referensi model OSI. Jika suatu paket data diterima, langkah pertama yang dilakukan oleh stateful inspection ini adalah memeriksa informasi header paket data dengan tabel state untuk melihat apakah sudah ada jalur yang tersedia untuk paket tersebut. Jika jalur sudah tersedia, maka stateful inspection membuat asumsi bahwa paket boleh diterima dan diteruskan ke tujuannya. Jika jalur belum tersedia, maka stateful inspection mencocokkan paket data dengan peraturan keamanan (security policy) yang telah dibuat untuk menentukan apakah paket mendapat izin untuk diteruskan. Stateful inspection terus-menerus mengawasi setiap koneksi yang terjadi dan membuat catatan pada tabel status yang dimilikinya.

Untuk modul 5 ini, kita akan menggunakan `firewall` bawaan dari MikroTik dan `iptables` disertakan sebagai bahan ajar tambahan, namun tidak masuk dalam materi pra-praktikum maupun praktikum.

### 1.3 iptables dan MikroTik firewall

#### 1.3.1 Macam-macam chain table

![chain tables types](./images/tables-types-1.png)

Chain adalah titik dalam alur paket data tempat aturan firewall diperiksa. Baik iptables maupun MikroTik firewall memiliki chain bawaan berikut:
 
1. **INPUT**
    memeriksa paket yang ditujukan **masuk ke router itu sendiri** (misalnya akses Winbox/SSH ke router).

2. **OUTPUT** 
    memeriksa paket yang **dihasilkan oleh router itu sendiri** dan akan keluar (misalnya router melakukan ping ke luar) firewall sebelum routing.

3. **FORWARD** 
    memeriksa paket yang **melewati/diteruskan** router dari satu jaringan ke jaringan lain (misalnya trafik dari client LAN menuju internet). 

    Chain ini yang paling sering diatur untuk firewall antar-jaringan. Juga untuk menyaring paket yang menuju ke NIC lain dalam sever atau host lain (hanya diteruskan/melewati firewall).

4. **PREROUTING**
    memeriksa paket **sebelum** proses routing dilakukan; umumnya dipakai untuk NAT (DNAT) atau mangle sebelum router memutuskan ke mana paket diteruskan. 

    Inilah titik dimana kita bisa memanipulasi paket network sebelum dia memasuki keputusan routing, apakah ia akan masuk ke dalam Linux kita atau cuma sekedar ‘lewat’.

    Digunakan untuk mentranslasi address sebelum proses routing terjadi. Dilakukan dengan mengubah Destination IP dari paket data.

5. **POSTROUTING**
    memeriksa paket **setelah** proses routing selesai, sebelum paket benar-benar keluar dari interface. 
    Umumnya dipakai untuk NAT (SNAT/masquerade) dengan merubah source IP address dari paket data.

Pada MikroTik, chain `input`, `output`, dan `forward` dipakai langsung di `/ip firewall filter`, sedangkan fungsi *PREROUTING/POSTROUTING* untuk NAT dipetakan ke chain `dstnat` (di prerouting) dan `srcnat` (di postrouting) pada `/ip firewall nat`.

#### 1.3.2 Tables dan Chains

Baik iptables maupun MikroTik mengelompokkan rule ke dalam beberapa *table* berdasarkan fungsinya, dan tiap table hanya memakai sebagian chain yang relevan:
 
| Table | Fungsi | Chain yang dipakai |
|---|---|---|
| **filter** | Menyaring paket (accept/drop/reject) - fungsi utama firewall | INPUT, OUTPUT, FORWARD |
| **nat** | Network Address Translation - mengubah alamat IP/port sumber atau tujuan | PREROUTING, POSTROUTING (+ OUTPUT) |
| **mangle** | Memodifikasi header paket (TTL, TOS, marking paket/koneksi untuk keperluan routing/QoS) | PREROUTING, POSTROUTING, INPUT, OUTPUT, FORWARD |
| **raw** | Dijalankan paling awal, sebelum connection tracking - biasanya untuk mengecualikan paket tertentu dari tracking | PREROUTING, OUTPUT |

![tables and chains](https://help.mikrotik.com/docs/download/attachments/48660574/Pfd1.png?version=1&modificationDate=1608285888724&api=v2)

> iptables mengelompokkan rule ke dalam beberapa table berdasarkan fungsinya, dan tiap table hanya memakai sebagian chain yang relevan.
 
**a. Filter table**

Filter table merupakan table default iptables (dipakai otomatis bila table tidak disebutkan), bertanggung jawab untuk pemfilteran paket (accept/drop). 

Tabel ini memiliki beberapa built-in chain, yakni **INPUT**, **OUTPUT**, dan **FORWARD**.

Contoh::
 
```bash
# Menolak (DROP) semua paket masuk dari subnet 10.151.36.0/24
iptables -A INPUT -s 10.151.36.0/24 -j DROP
 
# Menolak (DROP) paket keluar yang menuju 10.151.36.5
iptables -A OUTPUT -d 10.151.36.5 -j DROP
 
# Mengizinkan (ACCEPT) paket forward yang berasal dari subnet 10.151.36.0/24
iptables -A FORWARD -s 10.151.36.0/24 -j ACCEPT
```
 
Implementasi setara pada MikroTik lewat `/ip firewall filter` (chain `input`/`output`/`forward` menggantikan chain filter table iptables):
 
```
# Menolak (drop) semua paket masuk dari subnet 10.151.36.0/24
/ip firewall filter add chain=input src-address=10.151.36.0/24 action=drop
 
# Menolak (drop) paket keluar yang menuju 10.151.36.5
/ip firewall filter add chain=output dst-address=10.151.36.5 action=drop
 
# Mengizinkan (accept) paket forward yang berasal dari subnet 10.151.36.0/24
/ip firewall filter add chain=forward src-address=10.151.36.0/24 action=accept
```

**b. NAT table**

Fungsi dari NAT table adalah menerjemahkan alamat jaringan lokal saat melewati firewall menuju jaringan luar, lewat chain PREROUTING (DNAT) dan POSTROUTING (SNAT/masquerade), penjelasan lebih detail tentang NAT ada di bagian 2.
 
Contoh DNAT untuk mengarahkan trafik HTTP dari internet (eth0) ke server internal `10.151.73.98`:
 
```bash
iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j DNAT --to-destination 10.151.73.98:80
```
 
Implementasi setara pada MikroTik lewat `/ip firewall nat` dengan `chain=dstnat` (menggantikan chain PREROUTING pada NAT table iptables):
 
```
/ip firewall nat add chain=dstnat in-interface=eth0 protocol=tcp dst-port=80 action=dst-nat to-addresses=10.151.73.98 to-ports=80
```
 
Contoh SNAT/masquerade agar semua paket keluar lewat eth0 memakai IP eth0 sebagai sumbernya:
 
```bash
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```
 
Implementasi setara pada MikroTik lewat `/ip firewall nat` dengan `chain=srcnat` dan `action=masquerade` (menggantikan chain POSTROUTING + target MASQUERADE pada iptables):
 
```
/ip firewall nat add chain=srcnat out-interface=eth0 action=masquerade
```

Pada MikroTik, table ini diakses lewat command terpisah: `/ip firewall filter`, `/ip firewall nat`, `/ip firewall mangle`, dan `/ip firewall raw`.

**c. Mangle table**

Mangle table berperan dalam memodifikasi isi header paket (misalnya TTL, TOS) untuk keperluan QoS (Quality of Service), dan bisa dipasang di kelima chain (PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING).
 
Pada MikroTik, ketiga table ini (plus raw) diakses lewat command terpisah: `/ip firewall filter`, `/ip firewall nat`, `/ip firewall mangle`, dan `/ip firewall raw`.

#### 1.3.3 Rules

Setiap rule mempunyai kriteria (match) dan target (action). Jika paket cocok dengan kriteria, firewall mengeksekusi target yang ditentukan; jika tidak cocok, firewall lanjut memeriksa rule berikutnya, berurutan dari atas ke bawah.
 
Target yang umum dipakai pada iptables:
 
| Target (iptables) | Action setara (MikroTik) | Keterangan |
|---|---|---|
| ACCEPT | `action=accept` | Mengizinkan paket data. |
| DROP | `action=drop` | Menolak paket data tanpa pemberitahuan ke pengirim. |
| RETURN | `action=return` | Berhenti mengeksekusi rule pada chain saat ini untuk paket tersebut; kontrol dikembalikan ke chain pemanggil. |
| REJECT | `action=reject` | Menolak paket dan mengirim pesan error ke pengirim (misalnya ICMP unreachable). |
| MASQUERADE | `action=masquerade` | Khusus NAT table; menyembunyikan sumber paket di balik IP dinamis interface keluar. |
| REDIRECT | `action=redirect` | Khusus NAT table; mengarahkan paket ke IP lokal (localhost) mesin itu sendiri. |
| *(tidak ada target langsung, biasanya lewat modul nftables atau chain LOG)* | `action=log` | Mencatat paket yang match ke log, tanpa menghentikan pemeriksaan rule berikutnya. |
| *(tidak ada target langsung)* | `action=jump jump-target=<chain>` | Melompat ke chain custom buatan sendiri untuk diperiksa lebih lanjut. |
 
Target lengkap lainnya bisa dilihat di `man iptables-extensions`.
 
Sintaks umum iptables:
 
```
iptables [-t table] command chain rules
```

Jika table tidak disebutkan, maka default yang dipakai adalah `filter`. Rule-specification sendiri terdiri dari `[matches...] [target]`, dengan match ditulis `-m matchname [opsi]` dan target ditulis `-j targetname [opsi]`.
 
Command yang paling sering dipakai:
 
| Command (iptables) | Perintah setara (MikroTik) | Fungsi |
|---|---|---|
| `-A`, `--append` | `/ip firewall filter add` | Menambahkan rule ke akhir chain |
| `-I`, `--insert` | `/ip firewall filter add place-before=<number>` | Menyisipkan rule pada urutan tertentu |
| `-D`, `--delete` | `/ip firewall filter remove <number>` | Menghapus rule dari chain |
| `-R`, `--replace` | `/ip firewall filter set <number> ...` | Mengganti/mengubah rule pada urutan tertentu |
| `-L`, `--list` | `/ip firewall filter print` | Menampilkan daftar rule pada chain |
| `-F`, `--flush` | `/ip firewall filter remove [find]` (hapus semua, tidak ada perintah flush langsung) | Menghapus semua rule pada chain (atau semua chain jika tidak disebutkan) |
| `-C`, `--check` | `/ip firewall filter print where ...` | Mengecek apakah suatu rule sudah ada pada chain |
 
Parameter yang sering dipakai pada rule: `-p`/`--protocol` (protokol), `-s`/`--source` (IP asal), `-d`/`--destination` (IP tujuan), `-i`/`--in-interface` dan `-o`/`--out-interface` (interface masuk/keluar), `-m`/`--match` (modul kecocokan tambahan), `-j`/`--jump` (target). Tiap parameter bisa dinegasikan dengan `!` di depannya.
 
Contoh praktik singkat (tambahan, opsional):
 
```bash
iptables -L | grep policy                      # melihat default policy tiap chain
iptables --policy FORWARD ACCEPT                # mengubah default policy suatu chain
iptables -A INPUT -s 10.151.36.201 -j ACCEPT    # ACCEPT koneksi dari satu IP tertentu
iptables -A INPUT -s 10.151.36.0/24 -j DROP     # DROP koneksi dari satu subnet
iptables -A INPUT -p tcp --dport 80 -j DROP     # DROP trafik HTTP (port 80)
iptables -F                                     # menghapus semua rule
iptables -L                                     # melihat semua rule yang berlaku
sudo /sbin/iptables-save                        # menyimpan rule agar persisten
```
 
Implementasi yang sama dari contoh-contoh di atas pada MikroTik (`/ip firewall filter`):
 
```
/ip firewall filter print                                                      # melihat semua rule beserta chain dan action-nya (termasuk default policy per chain tidak ada konsep terpisah seperti iptables)
/ip firewall filter set [find chain=forward] action=accept                     # mengubah action default suatu rule pada chain forward
/ip firewall filter add chain=input src-address=10.151.36.201 action=accept    # ACCEPT koneksi dari satu IP tertentu
/ip firewall filter add chain=input src-address=10.151.36.0/24 action=drop     # DROP koneksi dari satu subnet
/ip firewall filter add chain=input protocol=tcp dst-port=80 action=drop       # DROP trafik HTTP (port 80)
/ip firewall filter remove [find]                                              # menghapus semua rule (setara flush)
/ip firewall filter print                                                      # melihat semua rule yang berlaku
/export file=config1                                                           # menyimpan konfigurasi (termasuk rule firewall) agar persisten, setara iptables-save
```
 
Pengujian rule berbasis port bisa dilakukan dengan netcat (`apk add netcat-openbsd` apabila tidak terinstall), kemudian jalankan `nc -l -p [PORT]` di sisi receiver, lalu `nc [IP Penerima] [PORT]` di node sender untuk melakukan testing apakah koneksi diteruskan atau diblokir sesuai rule yang dipasang.

#### 1.3.4 Logging Rule

Untuk mengetahui apakah sebuah rule firewall benar-benar mengenai paket, kita bisa mencatat paket yang match ke log. Ada dua cara pada MikroTik:

1. `log=yes` pada rule firewal, paket dicatat lalu diproses sesuai action rule tersebut (misalnya `drop`).

2. `action=log` sebagai rule terpisah, rule ini hanya mencatat dan tetap lanjut ke rule berikutnya, sehingga harus diletakkan **sebelum** rule `drop`/`accept` yang kriterianya sama.

Gunakan `log-prefix` agar log mudah difilter.

| iptables | MikroTik |
|---|---|
| `-j LOG --log-prefix "BLOCK: "` | `action=log log-prefix="BLOCK: "` |
| (tidak ada, harus 2 rule: LOG lalu DROP) | `action=drop log=yes log-prefix="BLOCK: "` |

Contoh:

```bash
# iptables: log dulu, baru drop
iptables -A INPUT -p tcp --dport 80 -j LOG --log-prefix "BLOCK-HTTP: "
iptables -A INPUT -p tcp --dport 80 -j DROP
```

```
# MikroTik: cukup satu rule
/ip firewall filter add chain=input protocol=tcp dst-port=80 action=drop log=yes log-prefix="BLOCK-HTTP: "
```

Melihat log di MikroTik:

```
/log print                                # semua log
/log print where message~"BLOCK-HTTP"     # filter berdasarkan prefix
/log print where topics~"firewall"        # semua log dari firewall
/log print follow                         # live view (Ctrl+C untuk berhenti)
/system logging print                     # cek topic apa saja yang dicatat
```

Cek juga apakah rule terkena paket lewat counter:

```
/ip firewall filter print stats
```

> [!NOTE]
> Di iptables, log tersimpan di kernel log (`dmesg` atau `/var/log/kern.log`).

### 1.4 Implementasi di MikroTik-CHR

Kita akan menggunakan topologi berikut untuk implementasi Firewall dan NAT, untuk materi NAT tidak akan dikeluarkan di praktikum final.

![topologi firewall](./images/firewall-packet-filter-2.png)

1. Setup Node non-Router

```
# Aegir
auto eth0
iface eth0 inet static
            address 10.254.1.2
            netmask 255.255.255.192
            gateway 10.254.1.1

# Yan
auto eth0
iface eth0 inet static
            address 10.254.1.3
            netmask 255.255.255.192
            gateway 10.254.1.1

# Iberia
auto eth0
iface eth0 inet static
            address 10.254.1.66
            netmask 255.255.255.192
            gateway 10.254.1.65

# Ursus
auto eth0
iface eth0 inet static
            address 10.254.1.67
            netmask 255.255.255.192
            gateway 10.254.1.65

# Kjerag

auto eth0
iface eth0 inet static
            address 10.254.1.130
            netmask 255.255.255.240
            gateway 10.254.1.129
```

2. Setup Node Router
```
# Kazdel

/system identity set name=Kazdel
/ip address add address=10.254.1.1/26 interface=ether2 disabled=no
/ip address add address=10.254.0.1/30 interface=ether3 disabled=no
/ip dhcp-client add interface=ether1 add-default-route=yes use-peer-dns=yes disabled=no

/routing rip instance add name=rip-instance afi=ip redistribute=connected,rip,dhcp originate-default=if-installed
/routing rip interface-template add interfaces=ether2,ether3 instance=rip-instance

# Lungmen
/system identity set name=Lungmen
/ip address add address=10.254.0.2/30 interface=ether1 disabled=no
/ip address add address=10.254.1.65/26 interface=ether2 disabled=no
/ip address add address=10.254.0.5/30 interface=ether3 disabled=no

/routing rip instance add name=rip-instance afi=ip redistribute=connected,rip,dhcp
/routing rip interface-template add interfaces=ether1,ether2,ether3 instance=rip-instance

# Columbia
/system identity set name=Columbia
/ip address add address=10.254.0.6/30 interface=ether1 disabled=no
/ip address add address=10.254.1.129/28 interface=ether2 disabled=no

/routing rip instance add name=rip-instance afi=ip redistribute=connected,rip,dhcp
/routing rip interface-template add interfaces=ether1,ether2 instance=rip-instance
```

3. Install nginx di Aegir

Untuk kebutuhan demonstransi firewall bekerja, kita akan menginstall web server sederhana menggunakan nginx

```
echo "nameserver 8.8.8.8" > /etc/resolv.conf
apk update

mkdir -p /root/myweb
touch /root/myweb/index.html

cat > /root/myweb/index.html <<'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aegir Web Server</title>
    <style>
        body {
            font-family: sans-serif;
            background: #101820;
            color: #f2f2f2;
            display: grid;
            place-items: center;
            min-height: 90vh;
        }
        main {
            text-align: center;
            padding: 2rem;
            border: 1px solid #52616b;
            border-radius: 12px;
        }
        h1 { color: #66d9ef; }
    </style>
</head>
<body>
    <main>
        <h1>Aegir Web Server</h1>
        <p>HTTP service is running successfully.</p>
        <p>Server: Aegir</p>
        <p>Address: 10.254.1.2</p>
    </main>
</body>
</html>
EOF

touch /root/myweb/nginx.conf
cat > /root/myweb/nginx.conf <<'EOF'
server {
    listen 80;
    server_name aegir;

    root /root/myweb;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

nginx -c /root/myweb/nginx.conf
```

4. Setup firewall di Kazdel

Disini kazdel akan memblokir subnet `10.254.1.128/28` yang ada di columbia untuk mengakses halaman/web server yang ada di aegir (port TCP 80)

```
/ip firewall filter add chain=forward src-address=10.254.1.128/28 dst-address=10.254.1.2 protocol=tcp dst-port=80 action=drop
```

atau disini juga bisa ditambahkan opsi `log=yes` untuk dapat melakukan logging pada paket yang masuk ke node Kazdel (forward)

```
/ip firewall filter set numbers=0 log=yes log-prefix="BLOCK-HTTP: "
```

![kazdel firewall](./images/firewall-packet-filter-3.png)

![kazdel firewall log](./images/firewall-packet-filter-3b.png)

5. Setup firewall di Columbia

Disini service SSH (port 22) yang ada di Kjerag hanya boleh diakses dari subnet LAN Lungmen (subnet `10.254.1.64/26`) dan subnet lain akan diblokir (di-drop),

```
/ip firewall filter add chain=forward src-address=!10.254.1.64/26 dst-address=10.254.1.130 protocol=tcp dst-port=22 action=drop
```

```
/ip firewall filter set numbers=0 log=yes log-prefix="BLOCK-SSH: "
```

![columbia firewall](./images/firewall-packet-filter-4.png)

![columbia firewall](./images/firewall-packet-filter-4b.png)

6. Setup firewall di Lungmen
Kemudian kita juga akan memblokir (drop) request atau koneksi dengan protokol ICMP dari subnet selain LAN Lungmen.

```
/ip firewall filter add chain=forward src-address=!10.254.1.64/26 dst-address=10.254.1.130 protocol=icmp action=drop
```

```
/ip firewall filter set numbers=0 log=yes log-prefix="BLOCK-ICMP: "
```

![lungmen firewall](./images/firewall-packet-filter-5.png)

![lungmen firewall](./images/firewall-packet-filter-5b.png)

7. Kemudian untuk melakukan testing firewall di Kazdel, kita akan memakai node Kjerag untuk melakukan curl ke Aegir
```
curl -L 10.254.1.2
```

![test curl](./images/firewall-packet-filter-7.png)

seharusnya akan nge-hang dan akan timeout jika dibiarkan

Untuk rule yang ICMP, bisa dilakukan dengan ping dari Aegir atau Yan dan melakukan ping ke `10.254.1.130`
```
# Aegir or Yan
ping 10.254.1.130
```

![test ping ICMP](./images/firewall-packet-filter-6.png)

Dan untuk SSH, kita hanya akan melakukan uji menggunakan NC (netcat), disini nc akan menggantikan peran sementara dari server SSH asli (hanya membuka port 22/tcp dan listen)
```
# Kjerag
nc -lvnp 22

# Iberia
nc -vz 10.254.1.130 22

# Yan
nc -vz 10.254.1.130 22
```

![test SSH or port 22](./images/firewall-packet-filter-8.png)
![test SSH or port 22](./images/firewall-packet-filter-9.png)

8. Verifikasi lewat log

```
/log print where message~"BLOCK"
```

Contoh di router Lungmen
![drop icmp](./images/firewall-packet-filter-10.png)

## 2. Network Address Translation (NAT)

### 2.1 Definisi (+ NAT64)

Dari wikipedia, **Network Address Translation** (NAT) adalah metode untuk pemetaan suatu ruang alamat IP ke ruang alamat IP lainnya dengan cara mengubah informasi alamat jaringan pada header IP paket saat paket tersebut melewati perangkat perutean lalu lintas.

Teknik ini awalnya digunakan untuk menghindari keharusan menetapkan alamat baru bagi setiap host ketika suatu jaringan dipindahkan, atau ketika penyedia layanan Internet (ISP) hulu diganti namun tidak dapat merutekan ruang alamat jaringan tersebut. 

NAT merupakan perangkat yang populer dan penting untuk menghemat ruang alamat global di tengah kondisi kehabisan alamat IPv4 *(IPv4 hanya memiliki 4 miliar IP address)*. Satu alamat IP yang dapat dirutekan di Internet pada gateway NAT dapat digunakan untuk seluruh jaringan privat.

Dengan ini, NAT memungkinkan banyak perangkat di jaringan lokal berbagi satu (atau sedikit) alamat IP publik, sekaligus menyembunyikan struktur alamat internal dari jaringan luar.

Pada MikroTik, NAT dikonfigurasi lewat `/ip firewall nat` dan memakai dua chain utama:
 
- **srcnat**

    mengubah alamat/port sumber paket, dipakai saat trafik keluar dari LAN menuju internet (chain ini berada di postrouting).

- **dstnat**
    mengubah alamat/port tujuan paket, dipakai untuk mengarahkan trafik dari luar menuju perangkat tertentu di LAN (chain ini berada di prerouting), misalnya port forwarding.

**NAT64** adalah mekanisme translasi khusus yang menjembatani jaringan IPv6 dengan jaringan IPv4, memungkinkan client yang hanya memiliki alamat IPv6 untuk tetap mengakses layanan yang hanya tersedia di IPv4. 

NAT64 biasanya dipasangkan dengan DNS64, yang membuat seolah-olah server IPv4 punya alamat IPv6 sehingga client IPv6-only bisa terhubung tanpa konfigurasi tambahan.

### 2.2 Static NAT dan Dynamic NAT

- **Static NAT**

    Static NAT memiliki sifat pemetaan satu-ke-satu (1:1) yang tetap antara satu alamat IP privat dengan satu alamat IP publik tertentu, dikonfigurasi secara **manual** dan **tidak** berubah. Umumnya dipakai untuk server yang harus selalu bisa diakses dari luar dengan alamat yang konsisten, misalnya web server atau mail server internal.

- **Dynamic NAT**
    Dynamic NAT memetakan IP privat ke salah satu dari sekumpulan (pool) IP publik yang tersedia, dipilih secara **dinamis** saat dibutuhkan dan dilepas kembali saat koneksi selesai. Berbeda dengan static NAT, pemetaannya tidak tetap dan bergantung pada ketersediaan IP di pool tersebut.


### 2.3 PAT / NAT Overload

**PAT** atau **Port Address Translation**, sering juga disebut **NAT Overload**, adalah bentuk NAT yang memungkinkan banyak perangkat di jaringan lokal berbagi satu alamat IP publik secara bersamaan, dengan cara membedakan tiap koneksi melalui nomor port yang berbeda-beda. 

Inilah jenis NAT yang paling umum dipakai di rumah maupun kantor kecil, pada MikroTik diimplementasikan lewat rule `action=masquerade` pada chain `srcnat`.

### 2.4 CGNAT

**CGNAT (Carrier-Grade NAT)** adalah penerapan NAT dalam skala besar yang dilakukan oleh penyedia layanan internet (ISP), di mana banyak pelanggan dengan IP privat masing-masing dibuat berbagi sejumlah kecil alamat IP publik di sisi ISP

Kemudian ISP menambahkan satu lapis NAT lagi di luar NAT yang sudah dilakukan router pelanggan sendiri. CGNAT dipakai ISP untuk menghemat alokasi alamat IPv4 publik yang semakin terbatas, namun memiliki kekurangan seperti kesulitan hosting server dari sisi pelanggan, masalah pada aplikasi yang butuh koneksi langsung (P2P, game online), dan menyulitkan pelacakan sumber trafik karena satu IP publik dipakai banyak pelanggan sekaligus.

### 2.5 Implementasi

| Command | Keterangan |
|---|---|
| `/interface list add <>` | Membuat interface list baru (misalnya LAN atau WAN) agar rule NAT bisa merujuk ke grup interface, bukan ke satu interface fisik saja. |
| `/interface list member <>` | Menambahkan sebuah interface (misalnya ether1 untuk WAN) sebagai anggota dari interface list yang sudah dibuat. |
| `/interface list print` | Menampilkan daftar interface list beserta anggotanya, untuk memastikan interface WAN/LAN sudah dikelompokkan dengan benar sebelum dipakai di rule NAT. |
| `/ip firewall nat add chain=<>` | Menambahkan rule baru pada table nat, dengan `chain=srcnat` untuk translasi alamat sumber (misalnya `action=masquerade` agar LAN bisa akses internet) atau `chain=dstnat` untuk translasi alamat tujuan (misalnya port forwarding ke server di LAN). |
| `/ip firewall nat print` | Menampilkan seluruh rule NAT yang sudah terdaftar beserta nomor urutnya, untuk memeriksa urutan dan konfigurasi rule srcnat/dstnat yang sudah dibuat. |
| `/ip firewall nat remove` | Menghapus satu atau beberapa rule NAT berdasarkan nomor urutnya (misalnya `/ip firewall nat remove 0`). |
| `/ip firewall nat disable` | Menonaktifkan sementara sebuah rule NAT tanpa menghapusnya, berguna untuk menguji efek suatu rule (misalnya mematikan sementara masquerade) tanpa kehilangan konfigurasinya. |

<!-- -> /interface list add <> -->
<!-- -> /interface list member <> -->
<!-- -> /interface list print -->
<!-- -> /ip firewall filter add chain=<> -->
<!-- -> /ip firewall filter print -->
<!-- -> /ip firewall filter remove -->
<!-- -> /ip firewall filter disable -->

Kita akan menggunakan topologi yang sama seperti pada bagian Firewall (1.3) untuk implementasi NAT. Kazdel bertindak sebagai gateway/edge router, dengan `ether1` terhubung ke "internet" (WAN) lewat DHCP, dan `ether2`/`ether3` menghadap ke jaringan LAN (Aegir, Yan, dan jaringan di belakang Lungmen/Columbia).

**1.** Buat interface list untuk WAN dan LAN di Kazdel

Sebelum membuat rule NAT, kelompokkan interface ke dalam list agar rule lebih mudah dibaca dan tidak bergantung pada nama interface fisik secara langsung.

```
# Kazdel
/interface list add name=WAN
/interface list add name=LAN

/interface list member add list=WAN interface=ether1
/interface list member add list=LAN interface=ether2
/interface list member add list=LAN interface=ether3

/interface list print
/interface list member print where name=WAN
/interface list member print where name=LAN
```

![interface adding member](./images/nat-configuration-1.png)

![interface list](./images/nat-configuration-2a.png)

![interface list member](./images/nat-configuration-2b.png)

2. Setup Source NAT (Masquerade) di Kazdel

Agar seluruh host di LAN (Aegir, Yan, dan subnet di belakang Lungmen/Columbia lewat RIP) bisa mengakses "internet" melalui `ether1` Kazdel menggunakan satu IP publik/WAN yang sama:

```
# Kazdel
/ip firewall nat add chain=srcnat out-interface-list=WAN action=masquerade 
```

![srcnat masquerade kazdel](./images/nat-configuration-3.png)

3. Pengujian Source NAT

Lakukan ping/curl dari Aegir atau Yan menuju alamat di luar jaringan (misalnya DNS publik atau host yang mensimulasikan internet di belakang `ether1`), kemudian periksa koneksi tersebut tercatat sebagai ter-translasi di Kazdel:

```
# Aegir or Yan
ping 8.8.8.8
curl -I https://example.com
```

```
# Kazdel
/ip firewall connection print where nat-src-address!=""
```

![ping from aegir](./images/nat-configuration-4a.png)

![test masquerade](./images/nat-configuration-4b.png)

4. Setup Destination NAT (Port Forwarding) di Kazdel

Selanjutnya kita akan mempublikasikan web server nginx yang berjalan di Aegir (`10.254.1.2:80`) agar dapat diakses dari luar (WAN) melalui IP/port Kazdel, misalnya port `8080`:

```
# Kazdel
/ip firewall nat add chain=dstnat in-interface-list=WAN protocol=tcp dst-port=8080 \
    action=dst-nat to-addresses=10.254.1.2 to-ports=80 comment="Port forward to Aegir web server"
```

![dstnat kazdel](./images/nat-configuration-5a.png)
![dstnat kazdel](./images/nat-configuration-5b.png)

> [!TIP]
> Pastikan rule `forward` pada firewall filter (bagian 1) tidak memblokir trafik baru ini. Jika ada rule `drop` yang terlalu umum di chain `forward`, tambahkan rule `accept` untuk trafik port `8080` sebelum rule drop tersebut, atau gunakan `place-before`.

5. Pengujian Destination NAT

Dari node di luar jaringan Kazdel (simulasikan sebagai "client internet", misalnya dari Kjerag atau host lain yang hanya terhubung lewat `ether1`), lakukan curl menuju IP WAN Kazdel pada port `8080`:

```
# Kjerag (atau node yang mensimulasikan client WAN)
curl -L http://<IP-WAN-Kazdel>:8080
```

![test dstnat](./images/nat-configuration-5c.png)

Seharusnya response yang diterima adalah halaman index.html milik Aegir ("Aegir Web Server"), meskipun request dikirim ke IP dan port milik Kazdel — ini membuktikan request berhasil di-dst-nat menuju `10.254.1.2:80`.

![test from local browser](./images/nat-configuration-6.png)

6. Verifikasi Rule NAT

```
# Kazdel
/ip firewall nat print
```

![nat print kazdel](./images/nat-configuration-7.png)

Perhatikan urutan rule: rule `dstnat` akan dieksekusi terlebih dahulu (karena berada di *prerouting*, sebelum keputusan routing), baru kemudian rule `srcnat` (di *postrouting*, setelah routing selesai) akan memproses paket balasan yang keluar kembali ke WAN.
