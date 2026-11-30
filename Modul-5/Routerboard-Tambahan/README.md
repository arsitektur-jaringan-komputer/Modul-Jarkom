## Tambahan Materi Untuk Mencoba MikroTik Routerboard

## Daftar Isi

- [1. Mencoba menggunakan Routerboard](#1-mencoba-menggunakan-routerboard)
   - [1.1 Setup dan Topologi](#11-setup-dan-topologi)
   - [1.2 Koneksi ke Laptop menggunakan kabel UTP](#12-koneksi-ke-laptop-menggunakan-kabel-utp)
   - [1.3 Winbox](#13-winbox)
   - [1.4 Konfigurasi default dan setup temporary IP](#14-konfigurasi-default-dan-setup-temporary-ip)
   - [1.5 Konfigurasi interface yang lain](#15-konfigurasi-interface-yang-lain)
- [2. Tips and Trik](#2-tips-and-trik)
   - [2.1 Reset Paksa](#21-reset-paksa)
   - [2.2 Jika lampu indikator tidak hidup](#22-jika-lampu-indikator-tidak-hidup)

## 1. Mencoba menggunakan Routerboard

### 1.1 Setup dan Topologi

Kita akan menggunakan topologi seperti di bawah, kalian bisa menyiapkan 2 buah MikroTik Routerboard, 1 Switch Unmanaged dengan minimal 4 Port dan minimal 5 kabel UTP.

![topologi di gns](./../images/routerboard-real-setup-1.png)

Gambaran kalau diimplementasikan secara real akan berbentuk seperti ini
![topologi di implement di real life](./../images/routerboard-real-setup-2b.png)

### 1.2 Koneksi ke Laptop menggunakan kabel UTP

Dari switch, colokkan satu kabel ke sembarang port dan ujung port satunya ke laptopmu, kemudian pastikan WinBox sudah terinstall.

**a.** Jika menggunakan Linux, bisa membuat profile connection baru:
```
sudo nmcli connection add \
  type ethernet \
  ifname enp2s0 \
  con-name mikrotik-connection \
  ipv4.method manual \
  ipv4.addresses 192.168.88.2/24 \
  ipv4.never-default yes \
  ipv6.method disabled
```

**Note: sesuaikan ifname (enp2s0) dengan nama interface ethernet di lokal masing-masing**

Kemudian tinggal di ubah connection state nya agar menggunakan profile connection yang baru dibuat
```
sudo nmcli connection up mikrotik-connection
```

![nmcli dan print ip](./../images/routerboard-real-setup-3.png)

Untuk menambahkan IP selain 192.168.88.2, bisa menggunakan command berikut:
```
sudo nmcli connection modify mikrotik-connection \
+ipv4.addresses <IP>/<SUBNET>
```

**b.** Jika menggunakan Windows, tekan kombinasi key `Win+R` dan ketikkan `ncpa.cpl`

![step setup ip windows](./../images/windows-set-ip-1.png)

Kemudian klik yang icon dengan bertuliskan disampingnya "Ethernet"
![step setup ip windows](./../images/windows-set-ip-2.png)

Klik pada tombol `Properties`
![step setup ip windows](./../images/windows-set-ip-3.png)

Cari entry list dengan nama `Internet Protocol Version 4`, kemudian klik button `Properties` di kanan tengah
![step setup ip windows](./../images/windows-set-ip-4.png)

Kemudian pilih opsi `Use the following IP address:`, dan isikan seperti gambar dibawah:
![step setup ip windows](./../images/windows-set-ip-5.png)

![step setup ip windows](./../images/windows-set-ip-6.png)

Untuk menambahkan IP selain diatas, klik button bertuliskan `Advanced` dan di window yang muncul, klik tombol `Add`
![step setup ip windows](./../images/windows-set-ip-7.png)

![step setup ip windows](./../images/windows-set-ip-8.png)

![step setup ip windows](./../images/windows-set-ip-9.png)

Kalau sudah, tutup semua window yang ada menggunakan tombol `OK` atau `Close`
![step setup ip windows](./../images/windows-set-ip-10.png)

### 1.3 Winbox

Buka aplikasi WinBox, seharusnya akan ada 2 Routerboard yang terdeteksi dan bisa untuk dilakukan connect seperti gambar dibawah:
![buka winbox](./../images/routerboard-real-setup-4.png)

Buka konfigurasi R1, untuk mengetahui MAC address yang mana yang harus di akses, dapat melihat stiker yang tertempel dibawah MikroTik Routerboardnya, contoh:
![foto MAC R1](./../images/routerboard-real-setup-5a.jpg)

Jika terdapat 2 MAC address tertera seperti pada gambar diatas, ingat-ingat saja mac address yang atas (MAC milik ethernet), yang bawah adalah MAC untuk interface Wi-Fi

![foto MAC R1](./../images/routerboard-real-setup-5b.png)

Setelah itu, bisa langsung login berdasarkan MAC addressnya.

### 1.4 Konfigurasi default dan setup temporary IP

konfigurasi default dari routerboard umumnya adalah seperti gambar dibawah, kita akan melakukan setup temporary IP dan menghapus konfigurasi defaultnya

![konfigurasi default](./../images/routerboard-real-setup-6.png)

Pastikan kalian melakukan setup IP temporary pada interface yang terhubung dengan switch (disini ether2)

```
/ip address add address=10.254.0.2/25 interface=ether2 disabled=no
/ip firewall filter add chain=input action=accept protocol=tcp src-address=10.254.0.1 dst-port=22,8291 place-before=0 comment="Temporary Management"
/ip address print
/ip firewall filter print
```

`src-addresss` pada command firewall filter adalah address yang akan kita tambahkan ke interface ethernet laptop/lokal.

![result from previous cmds](./../images/routerboard-real-setup-7.png)

Selanjutnya adalah menambahkan IP `src-address` pada command filter, jika menggunakan linux maka:
```
sudo nmcli connection modify mikrotik-connection \
+ipv4.addresses 10.254.0.1/25
```

kemudian coba tes ping ke IP address milik routerboard
```
ping -c 4 10.254.0.2
```

![](./../images/routerboard-real-setup-8.png)

![](./../images/routerboard-real-setup-9.png)

Jika berhasil ping, maka selanjutnya adalah menghapus konfigurasi default dari routerboardnya
```
/ip address remove [find interface=bridge]
/interface bridge port remove [find interface=ether2]
/ip dhcp-client remove [find]
/ip dhcp-server remove [find]
/ip dhcp-server network remove [find]
/interface bridge port remove [find]
/interface bridge remove [find]
```

![](./../images/routerboard-real-setup-10a.png)
![](./../images/routerboard-real-setup-10b.png)

Saat menjalankan command diatas langsung semua, akan kena timeout karena interface bridge defaultnya hilang, untuk akses kembali, pakai IP yang sudah di set di ether2 tadi

![](./../images/routerboard-real-setup-10c.png)

Lakukan hal yang sama untuk Routerboard ke-2, tapi tidak perlu mengganti `src-address` di rule firewallnya

```
/ip address add address=10.254.0.3/25 interface=ether2 disabled=no
/ip firewall filter add chain=input action=accept protocol=tcp src-address=10.254.0.1 dst-port=22,8291 place-before=0 comment="Temporary Management"
/ip address remove [find interface=bridge]
/interface bridge port remove [find interface=ether2]
```

```
ping -c 10.254.0.3
```

```
/ip address remove [find interface=bridge]
/interface bridge port remove [find interface=ether2]
/ip dhcp-client remove [find]
/ip dhcp-server remove [find]
/ip dhcp-server network remove [find]
/interface bridge port remove [find]
/interface bridge remove [find]
```

### 1.5 Konfigurasi interface yang lain

```
# Di R1
/system identity set name=R1
/ip address add address=10.254.50.1/30 interface=ether4 disabled=no

/ip firewall filter add chain=input action=accept protocol=udp dst-port=520 in-interface=ether4 place-before=6
/routing rip instance add name=rip1 redistribute=connected,rip,dhcp
/routing rip interface-template add instance=rip1 interfaces=ether2,ether4

# Jika ada koneksi ke WAN

/ip dhcp-client add interface=ether1 add-default-route=yes use-peer-dns=yes disabled=no
/interface list add name=WAN

/interface list member add list=WAN interface=ether1

/ip firewall nat add chain=srcnat out-interface-list=WAN action=masquerade
```

```
# Di R2
/system identity set name=R2
/ip address add address=10.254.50.2/30 interface=ether4 disabled=no

/ip firewall filter add chain=input action=accept protocol=udp dst-port=520 in-interface=ether4 place-before=6
/routing rip instance add name=rip1 redistribute=connected,rip,dhcp
/routing rip interface-template add instance=rip1 interfaces=ether2,ether4
```

![](./../images/routerboard-real-setup-11.png)
![](./../images/routerboard-real-setup-12a.png)
![](./../images/routerboard-real-setup-12b.png)

selanjutnya bebas mau diapain, misal tes ping `8.8.8.8` dari R2

![tes ping](./../images/routerboard-real-setup-13.png)


## 2. Tips and Trik

### 2.1 Reset Paksa

bisa melihat tutorial [ini](https://youtu.be/n1yYet3ajhY?si=GUB1njs-MMX90Zkb)

### 2.2 Jika lampu indikator tidak hidup

```
/system leds add interface=ether1 leds=led1 type=interface-activity
/system leds add interface=ether2 leds=led2 type=interface-activity
/system leds add interface=ether3 leds=led3 type=interface-activity
/system leds add interface=ether4 leds=led4 type=interface-activity
/system leds add interface=ether5 leds=led5 type=interface-activity
```

jalankan command diatas untuk routerboard yang lampu indikator ethernet nya padam (selain ini masih menyala)

hanya beberapa routerboard yang terkena bug ini setelah dilakukan netinstall ke versi RouterOS terbaru
