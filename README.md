# Cisco Packet Tracer Labs

Kumpulan topologi jaringan hasil belajar saya menggunakan **Cisco Packet Tracer 8.2.1**. Setiap berkas `.pkt` di folder [`topologies/`](topologies/) dilengkapi penjelasan: perangkat yang dipakai, rencana pengalamatan IP, konfigurasi yang diterapkan, dan hasil pembelajaran yang didapat.

> Isi dokumen ini dibaca langsung dari berkas `.pkt` (konfigurasi perangkat, IP, dan sambungan kabel), bukan ditulis dari ingatan. Hasil uji ping dan simulasi tidak dicantumkan karena belum dijalankan ulang untuk dokumentasi ini.

## Isi repositori

```
cisco-packet-tracer-labs/
├── README.md
├── .gitattributes
├── .gitignore
└── topologies/
    ├── P4.pkt          # Static routing, 3 router
    └── sisiena.pkt     # Jaringan kantor 3 zona (Marketing, IT dan Produksi, Finance dan Manager)
```

| Berkas | Topik | Perangkat | Kabel | Versi PT | Ukuran |
|---|---|---|---|---|---|
| [`P4.pkt`](topologies/P4.pkt) | Static routing antar 3 LAN lewat link serial | 13 | 11 | 8.2.1.0118 | 52 KB |
| [`sisiena.pkt`](topologies/sisiena.pkt) | Desain jaringan kantor multi-gedung dengan Wi-Fi dan server | 41 | 36 | 8.2.1.0118 | 84 KB |

Cara membuka: pasang Cisco Packet Tracer **8.2.1 atau lebih baru**, lalu pilih `File → Open` dan arahkan ke berkas `.pkt`.

---

## Lab 1 — `P4.pkt`: Static Routing 3 Router

Tiga LAN yang masing-masing punya router sendiri, dihubungkan berantai lewat dua link serial. Router tidak memakai routing dinamis. Semua rute antar-LAN ditulis manual dengan `ip route`.

### Diagram

```mermaid
flowchart LR
    subgraph L0["LAN 192.168.0.0/24"]
        PC0
        PC1
        SW0["Switch0"]
    end
    subgraph L1["LAN 192.168.1.0/24"]
        PC2
        PC3
        SW1["Switch1"]
    end
    subgraph L2["LAN 192.168.2.0/24"]
        PC4
        PC5
        SW2["Switch2"]
    end
    PC0 --- SW0
    PC1 --- SW0
    PC2 --- SW1
    PC3 --- SW1
    PC4 --- SW2
    PC5 --- SW2
    SW0 --- R0["Router0"]
    SW1 --- R1["Router1"]
    SW2 --- R2["Router2"]
    R0 -- "10.10.10.0" --- R1
    R1 -- "20.20.20.0" --- R2
```

### Perangkat

| Jenis | Model | Jumlah | Nama |
|---|---|---|---|
| Router | Router-PT | 3 | Router0, Router1, Router2 |
| Switch | Switch-PT | 3 | Switch0, Switch1, Switch2 |
| PC | PC-PT | 6 | PC0 sampai PC5 |
| Power Distribution Device | - | 1 | Power Distribution Device0 |

### Rencana IP

| Perangkat | Antarmuka | Alamat | Terhubung ke |
|---|---|---|---|
| Router0 | Fa0/0 | 192.168.0.1 / 255.255.255.0 | Switch0 Fa0/1 |
| Router0 | Se2/0 | 10.10.10.1 / 255.0.0.0 | Router1 Se2/0 |
| Router1 | Fa0/0 | 192.168.1.1 / 255.255.255.0 | Switch1 Fa0/1 |
| Router1 | Se2/0 | 10.10.10.2 / 255.0.0.0 (clock rate 2000000) | Router0 Se2/0 |
| Router1 | Se3/0 | 20.20.20.1 / 255.0.0.0 | Router2 Se2/0 |
| Router2 | Fa0/0 | 192.168.2.1 / 255.255.255.0 | Switch2 Fa0/1 |
| Router2 | Se2/0 | 20.20.20.2 / 255.0.0.0 (clock rate 2000000) | Router1 Se3/0 |

| PC | IP | Gateway | Switch |
|---|---|---|---|
| PC0 | 192.168.0.2 | 192.168.2.1 (lihat catatan) | Switch0 Fa1/1 |
| PC1 | 192.168.0.3 | 192.168.0.1 | Switch0 Fa2/1 |
| PC2 | 192.168.1.2 | 192.168.1.1 | Switch1 Fa1/1 |
| PC3 | 192.168.1.3 | 192.168.1.1 | Switch1 Fa2/1 |
| PC4 | 192.168.2.2 | 192.168.2.1 | Switch2 Fa1/1 |
| PC5 | 192.168.2.3 | 192.168.2.1 | Switch2 Fa2/1 |

Semua PC memakai subnet mask 255.255.255.0.

### Tabel routing statis

| Router | Tujuan | Next hop |
|---|---|---|
| Router0 | 192.168.1.0/24 | 10.10.10.2 |
| Router0 | 192.168.2.0/24 | 10.10.10.2 |
| Router1 | 192.168.0.0/24 | 10.10.10.1 |
| Router1 | 192.168.2.0/24 | 20.20.20.2 |
| Router2 | 192.168.0.0/24 | 10.10.10.1 |
| Router2 | 192.168.1.0/24 | 10.10.10.1 |
| Router2 | 10.10.10.0/24 | 20.20.20.1 |

Router2 tidak terhubung langsung ke 10.10.10.0. Dua rute ke LAN 0 dan LAN 1 memakai next hop 10.10.10.1 yang diselesaikan secara rekursif lewat rute `10.10.10.0/24 via 20.20.20.1`. Cara yang lebih langsung adalah menulis next hop `20.20.20.1` pada kedua rute itu.

### Hasil pembelajaran

- Membangun topologi 3 LAN dengan 3 router dan menyambungkannya memakai kabel serial (DCE/DTE). Sisi DCE diberi `clock rate 2000000`.
- Merancang rencana IP yang terpisah untuk tiap segmen: tiga LAN `192.168.x.0/24` dan dua link point-to-point `10.10.10.0` dan `20.20.20.0`.
- Menulis rute statis di setiap router agar jaringan yang tidak terhubung langsung tetap dapat dijangkau, serta memahami bahwa rute harus ada di **dua arah** (tujuan dan jalur pulang).
- Memahami peran default gateway pada PC, dan menghubungkan switch ke router lewat kabel straight-through.
- Memahami next hop rekursif pada Router2 (rute ke 10.10.10.0/24 dipakai untuk menjangkau next hop 10.10.10.1).

### Catatan teknis

- **Default gateway PC0 tampak keliru.** PC0 berada di LAN 192.168.0.0/24 tetapi gateway-nya 192.168.2.1 (milik Router2). Seharusnya 192.168.0.1 seperti PC1. Dengan setelan sekarang PC0 diperkirakan hanya bisa berkomunikasi di LAN-nya sendiri. Berkas `.pkt` sengaja tidak diubah.
- Hostname semua router dan switch masih bawaan (`Router` dan `Switch`), sehingga sulit dibedakan saat membaca CLI. Pengembangan lanjutan: beri hostname unik.
- Tidak ada password console, VTY, maupun enable pada perangkat.

### Saran pengujian

```
PC1> ping 192.168.2.2      # LAN 0 ke LAN 2, melewati 3 router
PC5> ping 192.168.0.3      # arah sebaliknya
Router0# show ip route
Router2# show ip route
Router1# show interfaces serial 2/0
```

---

## Lab 2 — `sisiena.pkt`: Jaringan Kantor 3 Zona

Rancangan jaringan kantor dengan tiga zona kerja, masing-masing punya switch akses, access point, dan printer. Switch akses dikumpulkan ke satu **multilayer switch** (Cisco 3560-24PS) yang juga menjadi tempat server. Dua router terhubung ke switch akses.

Anotasi di workspace menandai zonanya: **Gedung B lt.1 (Marketing)**, **Gedung A lt.2 (IT dan Produksi)**, dan **Gedung B lt.3 (Finance dan Manager)**.

### Diagram

```mermaid
flowchart TB
    SRV["Server1"] --- MLS["Multilayer Switch6"]
    MLS --- S0["Switch0"]
    MLS --- S1["Switch1"]
    MLS --- S2["Switch2"]
    MLS --- S3["Switch3"]
    R5["Router5"] --- S0
    R5 --- S1
    R6["Router6"] --- S2
    R6 --- S3
    subgraph ITP["Gedung A lt.2 - IT dan Produksi"]
        S0 --- PCA["PC2, PC3, PC4, PC5, PC6, PC7"]
        S1 --- PCB["PC8 sampai PC13"]
        S1 --- AP8["Access Point8"]
    end
    subgraph MKT["Gedung B lt.1 - Marketing"]
        S2 --- PCM["PC Mark1 sampai PC Mark6"]
        S2 --- AP9["Access Point9"]
    end
    subgraph FM["Gedung B lt.3 - Finance dan Manager"]
        S3 --- PCF["PC F1 sampai F3, PC M4 sampai M6"]
        S3 --- AP6["Access Point6"]
    end
```

Pemetaan switch ke zona di atas **disimpulkan dari nama perangkat**: `PC Mark1-6` dan `Printer Marketing` untuk Marketing, `PC F1-3`, `PC M4-6` dan `Printer F&M` untuk Finance dan Manager, `Printer IT&Pr` untuk IT dan Produksi. Switch0 dan Switch1 diasumsikan melayani zona IT dan Produksi karena tidak ada zona lain yang tersisa. Silakan koreksi bila berbeda.

### Perangkat (41)

| Jenis | Model | Jumlah | Nama |
|---|---|---|---|
| PC | PC-PT | 24 | PC2 sampai PC13, PC Mark1 sampai PC Mark6, PC F1 sampai F3, PC M4 sampai M6 |
| Switch | Switch-PT | 4 | Switch0, Switch1, Switch2, Switch3 |
| Multilayer Switch | 3560-24PS | 1 | Multilayer Switch6 |
| Router | Router-PT | 2 | Router5, Router6 |
| Access Point | AccessPoint-PT | 3 | Access Point6, Access Point8, Access Point9 |
| Printer | Printer-PT | 3 | Printer IT&Pr, Printer Marketing, Printer F&M |
| Laptop | Laptop-PT | 2 | Laptop2, Laptop4 |
| Server | Server-PT | 1 | Server1 |
| Power Distribution Device | - | 1 | - |

Kabel: 36 sambungan, terdiri dari 32 straight-through dan 4 crossover. Keempat crossover adalah sambungan switch ke multilayer switch.

### Sambungan antar-perangkat inti

| Dari | Ke | Kabel |
|---|---|---|
| Multilayer Switch6 Fa0/1 | Server1 | straight-through |
| Multilayer Switch6 Fa0/2 | Switch3 Fa5/1 | crossover |
| Multilayer Switch6 Fa0/3 | Switch2 Fa5/1 | crossover |
| Multilayer Switch6 Fa0/6 | Switch0 Eth6/1 | crossover |
| Multilayer Switch6 Gig0/1 | Switch1 Gig6/1 | crossover |
| Router5 Fa0/0 | Switch1 Fa0/1 | straight-through |
| Router5 Fa1/0 | Switch0 Fa0/1 | straight-through |
| Router6 Fa0/0 | Switch2 Fa0/1 | straight-through |
| Router6 Fa1/0 | Switch3 Fa0/1 | straight-through |

### Pengalamatan

- **PC**: 24 PC memakai IP statis `192.168.16.2` sampai `192.168.16.25`, mask 255.255.255.0, gateway `192.168.16.1`. DHCP pada PC dimatikan.
  - PC2 sampai PC13: `.2` sampai `.13`
  - PC F1 sampai F3 dan M4 sampai M6: `.14` sampai `.19`
  - PC Mark1 sampai Mark6: `.20` sampai `.25`
- **Router5**: Fa0/0 = 192.168.16.2/24, Fa1/0 belum diberi IP. Tidak ada protokol routing.
- **Router6**: Fa0/0 = 192.168.16.2/24, Fa1/0 = 192.168.1.1/24. **RIP** aktif untuk network `192.168.1.0` dan `192.168.16.0`.
- **Multilayer Switch6**: konfigurasi bawaan. Tidak ada VLAN, trunk, atau `ip routing`, jadi berfungsi sebagai switch Layer 2.
- **Server1**: belum diberi alamat IP pada berkas ini.
- **Laptop dan printer**: bertipe alamat 169.254.x.x (APIPA), artinya belum mendapat IP dari DHCP maupun diatur manual.

### Wi-Fi

Tiga access point (di Switch1, Switch2, dan Switch3) dan dua laptop memakai SSID `Default` dan tampak belum memakai autentikasi maupun enkripsi (nilai 0 pada berkas). SSID broadcast aktif.

### Layanan Server1

Aktif: HTTP, FTP, TFTP, SMTP, POP3, NTP, Syslog. Nonaktif: DNS dan DHCP (pool DHCP masih berisi nilai 0.0.0.0).

### Hasil pembelajaran

- Merancang jaringan kantor berlapis: switch akses per zona, multilayer switch sebagai titik pengumpul, dan router sebagai jalur keluar.
- Mengelompokkan perangkat per lokasi (gedung dan lantai) dan memberi label zona di workspace agar diagram mudah dibaca. Penamaan perangkat memakai pola departemen (`PC Mark`, `PC F`, `PC M`, `Printer F&M`).
- Memilih jenis kabel yang tepat: straight-through untuk perangkat beda lapisan (PC, AP, server, router ke switch) dan crossover untuk switch ke multilayer switch.
- Menyusun rencana IP satu subnet `192.168.16.0/24` untuk 24 host dengan gateway yang sama.
- Mengaktifkan routing dinamis **RIP** pada Router6 untuk dua network.
- Menempatkan access point di tiap zona serta mengenal pengaturan SSID, autentikasi, dan enkripsi nirkabel.
- Mengenal layanan server (HTTP, FTP, SMTP/POP3, DNS, DHCP) dan menempatkan server pada multilayer switch.

### Catatan teknis dan rencana perbaikan

Berkas ini tampaknya masih dalam proses dan belum selesai dikonfigurasi. Hal-hal berikut terbaca dari konfigurasinya:

1. **Gateway `192.168.16.1` belum dimiliki perangkat mana pun.** Semua 24 PC memakainya, tetapi Router5 dan Router6 sama-sama memakai `192.168.16.2`.
2. **IP ganda `192.168.16.2`**: dipakai bersamaan oleh PC2, Router5 Fa0/0, dan Router6 Fa0/0.
3. Router6 Fa1/0 (`192.168.1.1/24`) tersambung ke Switch3, padahal PC di Switch3 memakai `192.168.16.0/24`.
4. Tanpa VLAN, seluruh switch berada dalam satu broadcast domain. Pemisahan antar-zona per VLAN belum ada, begitu pula `ip routing` pada multilayer switch untuk routing antar-VLAN.
5. Server1, laptop, dan printer belum punya IP yang valid. DHCP server belum diaktifkan.
6. Keamanan Wi-Fi masih terbuka dan SSID masih bawaan.
7. Hostname perangkat masih bawaan dan belum ada password pada konsol atau VTY.

Pengembangan lanjutan yang bisa dikerjakan: satu VLAN per zona (Marketing, IT dan Produksi, Finance dan Manager), `ip routing` dengan interface VLAN pada multilayer switch, pool DHCP di Server1, WPA2 pada access point, dan perapihan IP router.

---

## Kompetensi yang dilatih

| Area | Lab |
|---|---|
| Perancangan topologi dan pemilihan perangkat | P4, sisiena |
| Pengalamatan IPv4 dan subnetting `/24` | P4, sisiena |
| Static routing | P4 |
| Routing dinamis RIP | sisiena |
| Jenis kabel (straight-through, crossover, serial DCE/DTE) | P4, sisiena |
| Jaringan nirkabel (access point, SSID) | sisiena |
| Layanan server (HTTP, FTP, SMTP/POP3) | sisiena |
| Dokumentasi dan pelabelan topologi | sisiena |

## Keamanan

Berkas `.pkt` sudah diperiksa sebelum dipublikasikan. Tidak ada `enable secret`, `enable password`, `username`, SNMP community, maupun kunci Wi-Fi. Satu-satunya kredensial adalah akun FTP `cisco` / `cisco` pada Server1 di `sisiena.pkt`, yaitu akun bawaan simulator dan bukan sistem nyata.

## Integritas berkas

SHA-256, untuk memastikan berkas tidak berubah saat diunggah:

```
237c625d0794bdd0f4651c759699985a60f173a8c6ea27db9057ef4fb9d8dfcc  topologies/P4.pkt
6dc2e25bdd844009612c133b9b823455a220e6038e4867f6c8536dce02301a74  topologies/sisiena.pkt
```

Berkas `.pkt` ditandai `binary` di `.gitattributes` supaya Git tidak mengubah akhir baris.
