# Laporan Teknis: Pembangunan Infrastruktur Jaringan 5 Site
## Implementasi OSPF Multi-Area dan GRE VPN pada Cisco Packet Tracer

Dokumen ini menyajikan laporan komprehensif mengenai perancangan, konfigurasi, verifikasi, serta finalisasi topologi jaringan berskala menengah yang menghubungkan lima lokasi (Headquarters dan empat kantor cabang) menggunakan perangkat simulasi Cisco Packet Tracer.

| Parameter Proyek | Keterangan |
|---|---|
| Berkas Lab | `sitea-hq-vpn.pkt` |
| Perangkat Lunak | Cisco Packet Tracer v9.x |
| Jumlah Lokasi (Site) | 5 Site (HQ, Site A, Site B, Site C, Site D) |
| Total Perangkat | 27 Perangkat (7 Router, 7 Switch, 13 Host) |
| Protokol Routing (Site A) | OSPF Multi-Area (Area 0, Area 1, Area 2) |
| Inter-Koneksi Cabang | GRE VPN Topologi Hub-and-Spoke |
| Layanan Jaringan | DHCP Server (6 Pool), DNS, HTTP Server |

---

## 1. Pendahuluan dan Kebutuhan Sistem

Proyek ini dirancang untuk mensimulasikan jaringan korporat terdistribusi dengan spesifikasi teknis sebagai berikut:

1. **Segmentasi Area Routing**: Site A wajib menerapkan protokol **OSPF Multi-Area** (mencakup Area 0 sebagai backbone dan minimal dua area tambahan).
2. **Konektivitas Antar-Cabang**: Seluruh kantor cabang (Site A, B, C, D) harus terhubung ke Kantor Pusat (HQ) melalui jalur terowongan privat di atas jaringan publik (Internet).
3. **Distribusi Alamat IP Otomatis**: Setiap subnet LAN pada masing-masing site dikonfigurasi menggunakan layanan **DHCP Server**.
4. **Layanan Pusat (HQ Services)**: Kantor pusat harus menyediakan server yang bertindak sebagai **DNS Server** dan **HTTP Web Server** yang dapat diakses oleh seluruh klien dari site manapun.
5. **Manajemen Dokumentasi**: Setiap tahapan rancangan dan konfigurasi perangkat harus tercatat dengan baik untuk keperluan audit dan pemeliharaan.

Dalam implementasinya, skala jaringan diperluas dari rancangan awal 2 site menjadi **5 site**. Hal ini menuntut penyesuaian arsitektur WAN menjadi topologi **Hub-and-Spoke** dengan HQ sebagai titik pusat (*hub*).

---

## 2. Metodologi dan Alat Kerja

- **Platform Simulasi**: Cisco Packet Tracer.
- **Otomasi & Manajemen**: Menggunakan ekstensi dan modul otomatisasi skrip untuk mempercepat penyebaran topologi, konfigurasi CLI secara sekuensial, serta pengujian konektivitas secara empiris.

### Kendala Teknis dan Solusi

| Kendala Teknis | Akar Masalah | Solusi Penanganan |
|---|---|---|
| `Request timed out` pada CLI | Pengiriman perintah secara paralel membebani *bridge* | Mengirimkan perintah secara **sekuensial** (*satu per satu*) |
| Perintah `crypto isakmp` ditolak (`% Invalid input`) | Keterbatasan dukungan fitur IPsec CLI pada versi Packet Tracer | Migrasi konfigurasi keamanan ke **GRE Tunnel** |
| Perintah `show ... | include ...` gagal | Keterbatasan parser CLI Packet Tracer terhadap simbol pipa (`\|`) | Menjalankan perintah `show` secara penuh tanpa filter pipa |

---

## 3. Perencanaan Topologi dan Pengkabelan

### 3.1 Evolusi Desain Topologi
1. **Tahap Awal (2 Site)**: Menghubungkan HQ dan Site A menggunakan link serial dedicated (2 Mbps) dengan modul HWIC-2T. OSPF Multi-Area diterapkan pada Site A (R1 dan R2 sebagai ABR).
2. **Integrasi WAN**: Mengganti link serial dengan terowongan GRE di atas jaringan internet yang dimediasi oleh router ISP.
3. **Ekspansi 5 Site**: Penambahan Site B, Site C, dan Site D yang dihubungkan melalui switch internet bersama (`INTERNET-SW`) menuju HQ.

### 3.2 Spesifikasi Perangkat
- **Router Inti / Cabang**: Cisco **2911** (menyediakan port GigabitEthernet memadai untuk WAN, LAN, dan Tunnel).
- **Switch Akses**: Cisco **2960-24TT** (24 port FastEthernet + 1 port Gigabit uplink).
- **Host / Klien**: PC-PT dan Server-PT untuk mendukung pengujian layanan jaringan secara menyeluruh.

### 3.3 Standar Pengkabelan
- **Router ↔ Router / ISP**: Kabel *Crossover*.
- **Router ↔ Switch & Switch ↔ Klien**: Kabel *Straight-through*.

---

## 4. Perencanaan Pengalamatan IP dan VLSM

Penerapan *Variable Length Subnet Masking* (VLSM) dilakukan untuk mengoptimalkan penggunaan alamat IP pada jaringan privat `10.0.0.0/8` dan blok publik `200.1.0.0/16`.

### Rekapitulasi Alamat Subnet Utama

| Subnet Network | Prefix | Fungsi / Alokasi |
|---|---|---|
| `200.1.1.0` | /30 | Link Point-to-Point HQ-R ↔ ISP |
| `200.1.2.0` | /30 | Link Point-to-Point SiteA-R1 ↔ ISP |
| `200.2.0.0` | /24 | Segmen WAN Bersama (ISP, Site B, C, D) |
| `172.16.1.0` | /30 | GRE Tunnel 0 (HQ ↔ Site A) |
| `172.16.2.0` | /30 | GRE Tunnel 1 (HQ ↔ Site B) |
| `172.16.3.0` | /30 | GRE Tunnel 2 (HQ ↔ Site C) |
| `172.16.4.0` | /30 | GRE Tunnel 3 (HQ ↔ Site D) |
| `10.0.0.0` | /24 | LAN Kantor Pusat (HQ) |
| `10.1.0.0` | /30 | Backbone OSPF Area 0 (Site A) |
| `10.1.1.0` | /24 | LAN Site A - Area 1 |
| `10.1.2.0` | /24 | LAN Site A - Area 2 |
| `10.2.0.0` | /24 | LAN Site B |
| `10.3.0.0` | /24 | LAN Site C |
| `10.4.0.0` | /24 | LAN Site D |

---

## 5. Ringkasan Konfigurasi Inti

### 5.1 Kantor Pusat (HQ-R)
Berfungsi sebagai pusat *hub* yang mengelola routing statis menuju seluruh kantor cabang melalui interface tunnel dan menyediakan layanan DHCP untuk segmen LAN lokal (`10.0.0.0/24`).

### 5.2 Site A (OSPF Multi-Area & ABR)
- **SiteA-R1**: Bertindak sebagai ABR (Area 0 & Area 1) sekaligus gateway VPN menuju HQ, serta mendistribusikan *default route* (`default-information originate`).
- **SiteA-R2**: Bertindak sebagai ABR (Area 0 & Area 2).

### 5.3 Kantor Cabang (Site B, C, D)
Masing-masing router cabang dikonfigurasi dengan IP publik pada interface WAN, satu interface LAN dengan layanan DHCP, serta satu interface *Tunnel* yang mengarah ke IP publik Kantor Pusat.

---

## 6. Verifikasi dan Pengujian Sistem

1. **Adjacency OSPF**: Verifikasi menggunakan `show ip ospf neighbor` menunjukkan status **FULL** antara R1 dan R2 di Site A.
2. **Konektivitas Antar-Site**: Pengujian *ping* dari HQ ke seluruh subnet cabang (Site B, C, D) menunjukkan tingkat keberhasilan **4/4 (100% sukses)** setelah proses resolusi ARP dan *warm-up tunnel* selesai.
3. **Layanan Aplikasi**: Pengujian akses web dari klien di Site C menuju `http://www.hq.lab` berhasil merespons dengan baik melalui resolusi DNS dari HQ-SRV (`10.0.0.100`).
4. **Pemeriksaan Kesehatan (Health Check)**: Seluruh status interface tercatat `up/up`, tidak ditemukan duplikasi alamat IP, dan alokasi *lease* DHCP berjalan sesuai perencanaan.

---

## 7. Kesimpulan

Proyek implementasi jaringan 5 site ini telah berhasil diselesaikan sesuai dengan parameter perancangan. Penerapan arsitektur *Hub-and-Spoke* berbasis GRE VPN dikombinasikan dengan OSPF Multi-Area terbukti efektif dalam menyederhanakan kompleksitas routing dan memastikan keandalan komunikasi data antar-lokasi. Seluruh konfigurasi telah dicadangkan (*backup*) dan disimpan dalam berkas proyek `sitea-hq-vpn.pkt`.
