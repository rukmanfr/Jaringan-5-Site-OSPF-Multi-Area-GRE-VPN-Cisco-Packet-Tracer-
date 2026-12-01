# Jaringan 5 Site — OSPF Multi-Area & GRE VPN (Cisco Packet Tracer)

Lab simulasi jaringan **5 lokasi** (Head Quarter + Site A/B/C/D) yang saling terhubung
melalui **Internet**. Site A memakai **OSPF multi-area**, sementara semua site terhubung
ke Head Quarter lewat **VPN GRE (hub-and-spoke)**. Dilengkapi **DHCP** terpusat dan
**server HQ** (DNS + HTTP).

> Dibuat dengan Cisco Packet Tracer. File lab: `sitea-hq-vpn.pkt`.

---

## Daftar Isi

- [Ringkasan](#ringkasan)
- [Fitur](#fitur)
- [Topologi](#topologi)
- [Pengalamatan IP](#pengalamatan-ip)
- [GRE VPN](#gre-vpn)
- [OSPF Multi-Area](#ospf-multi-area)
- [DHCP](#dhcp)
- [Server HQ](#server-hq)
- [Hasil Pengujian](#hasil-pengujian)
- [Struktur Repositori](#struktur-repositori)
- [Cara Menjalankan](#cara-menjalankan)
- [Dokumentasi Tambahan](#dokumentasi-tambahan)
- [Catatan](#catatan)
- [Lisensi](#lisensi)

---

## Ringkasan

| Item | Keterangan |
|---|---|
| Platform | Cisco Packet Tracer |
| Jumlah site | 5 (HQ, Site A, Site B, Site C, Site D) |
| Total perangkat | 27 — 7 router, 7 switch, 13 host (PC + server) |
| Routing Site A | OSPF multi-area (Area 0 / 1 / 2) |
| Inter-site | GRE tunnel hub-and-spoke ke HQ |
| Layanan | DHCP (6 pool), DNS, HTTP |
| WAN | Router ISP + switch `INTERNET-SW` |

---

## Fitur

- **OSPF multi-area** di Site A (backbone Area 0, Area 1, Area 2) dengan dua ABR.
- **GRE VPN** site-to-site: Site A/B/C/D masing-masing bertunnel ke HQ (hub-and-spoke).
- **Routing antar-site** melalui HQ (route statis ke tiap tunnel).
- **DHCP terpusat** per LAN (router sebagai DHCP server) dengan DNS dari server HQ.
- **DNS + HTTP** di server HQ (`www.hq.lab`).
- **Internet transit**: router `ISP` dengan tiga link WAN + loopback `8.8.8.8`.

---

## Topologi

![Topologi Jaringan 5 Site](images/topology.png)

```mermaid
graph TB
    subgraph Internet
        ISP["ISP (2911)"]
        ISW["INTERNET-SW"]
        ISP --- ISW
    end

    ISP -->|"200.1.1.0/30"| HQ["HQ-R<br/>10.0.0.0/24"]
    ISP -->|"200.1.2.0/30"| A1["SiteA-R1<br/>OSPF ABR"]
    ISW -->|"200.2.0.0/24"| B["SiteB-R<br/>10.2.0.0/24"]
    ISW --> C["SiteC-R<br/>10.3.0.0/24"]
    ISW --> D["SiteD-R<br/>10.4.0.0/24"]

    HQ -.->|"Tunnel0"| A1
    HQ -.->|"Tunnel1"| B
    HQ -.->|"Tunnel2"| C
    HQ -.->|"Tunnel3"| D

    A1 ---|"Area 0: 10.1.0.0/30"| A2["SiteA-R2<br/>10.1.2.0/24"]
    A1 ---|"Area 1: 10.1.1.0/24"| LA1["LAN Site A-1"]
    A2 ---|"Area 2: 10.1.2.0/24"| LA2["LAN Site A-2"]

    HQ --- HQSRV["HQ-SRV<br/>10.0.0.100<br/>DNS + HTTP"]
```

- **HQ-R** = hub VPN: 1 uplink Internet + 4 tunnel.
- **Site A** = satu-satunya site dengan OSPF multi-area.
- **Site B/C/D** = site remote yang bertunnel ke HQ, WAN-nya berbagi switch `INTERNET-SW`.

---

## Pengalamatan IP

### WAN / Internet

| Perangkat | Interface | Alamat |
|---|---|---|
| ISP | G0/0 | 200.1.1.1/30 |
| ISP | G0/1 | 200.1.2.1/30 |
| ISP | G0/2 | 200.2.0.1/24 |
| ISP | Loopback0 | 8.8.8.8/32 |
| HQ-R | G0/0 | 200.1.1.2/30 |
| SiteA-R1 | G0/0 | 200.1.2.2/30 |
| SiteB-R | G0/0 | 200.2.0.2/24 |
| SiteC-R | G0/0 | 200.2.0.3/24 |
| SiteD-R | G0/0 | 200.2.0.4/24 |

### LAN per Site

| Site | Router | Network | Gateway | DHCP Pool |
|---|---|---|---|---|
| HQ | HQ-R | 10.0.0.0/24 | 10.0.0.1 | HQ-LAN |
| Site A (Area 1) | SiteA-R1 | 10.1.1.0/24 | 10.1.1.1 | AREA1 |
| Site A (Area 2) | SiteA-R2 | 10.1.2.0/24 | 10.1.2.1 | AREA2 |
| Site B | SiteB-R | 10.2.0.0/24 | 10.2.0.1 | SITEB |
| Site C | SiteC-R | 10.3.0.0/24 | 10.3.0.1 | SITEC |
| Site D | SiteD-R | 10.4.0.0/24 | 10.4.0.1 | SITED |

### Link OSPF (Site A)

| Interface | Alamat | Area |
|---|---|---|
| SiteA-R1 G0/1 ↔ SiteA-R2 G0/1 | 10.1.0.1/30 ↔ 10.1.0.2/30 | Area 0 (backbone) |

---

## GRE VPN

Tunnel dibuat dari HQ ke tiap site (source = G0/0 HQ, destination = IP publik site).

| Tunnel | HQ-R | Site | Subnet Tunnel | Endpoint Publik |
|---|---|---|---|---|
| Tunnel0 | 172.16.1.1/30 | SiteA-R1 172.16.1.2 | 172.16.1.0/30 | 200.1.1.2 ↔ 200.1.2.2 |
| Tunnel1 | 172.16.2.1/30 | SiteB-R 172.16.2.2 | 172.16.2.0/30 | 200.1.1.2 ↔ 200.2.0.2 |
| Tunnel2 | 172.16.3.1/30 | SiteC-R 172.16.3.2 | 172.16.3.0/30 | 200.1.1.2 ↔ 200.2.0.3 |
| Tunnel3 | 172.16.4.1/30 | SiteD-R 172.16.4.2 | 172.16.4.0/30 | 200.1.1.2 ↔ 200.2.0.4 |

Contoh konfigurasi (HQ-R):

```
interface Tunnel1
 ip address 172.16.2.1 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 200.2.0.2
```

Routing hub-and-spoke:

```
! HQ-R — rute ke LAN tiap site lewat tunnel
ip route 10.1.0.0 255.255.252.0 172.16.1.2
ip route 10.2.0.0 255.255.255.0 172.16.2.2
ip route 10.3.0.0 255.255.255.0 172.16.3.2
ip route 10.4.0.0 255.255.255.0 172.16.4.2
ip route 0.0.0.0 0.0.0.0 200.1.1.1
```

```
! SiteB-R — default ke Internet + rute ke site lain lewat HQ
ip route 0.0.0.0 0.0.0.0 200.2.0.1
ip route 10.0.0.0 255.255.255.0 172.16.2.1
ip route 10.1.0.0 255.255.252.0 172.16.2.1
ip route 10.3.0.0 255.255.255.0 172.16.2.1
ip route 10.4.0.0 255.255.255.0 172.16.2.1
```

---

## OSPF Multi-Area

| Router | Router-ID | Area 0 | Area lain |
|---|---|---|---|
| SiteA-R1 (ABR) | 1.1.1.1 | 10.1.0.0/30 | Area 1: 10.1.1.0/24 |
| SiteA-R2 (ABR) | 2.2.2.2 | 10.1.0.0/30 | Area 2: 10.1.2.0/24 |

```
! SiteA-R1
router ospf 1
 router-id 1.1.1.1
 network 10.1.0.0 0.0.0.3 area 0
 network 10.1.1.0 0.0.0.255 area 1
 default-information originate
```

- Adjacency Area 0 terverifikasi **FULL**.
- R1 meng-originate default route; R2 menerima default via OSPF.
- Link R1–R2 diset `ip ospf network point-to-point` (subnet /30).

---

## DHCP

Tiap router menjadi DHCP server untuk LAN-nya. DNS diarahkan ke server HQ.

| Pool | Router | Network | Gateway | DNS |
|---|---|---|---|---|
| HQ-LAN | HQ-R | 10.0.0.0/24 | 10.0.0.1 | 10.0.0.100 |
| AREA1 | SiteA-R1 | 10.1.1.0/24 | 10.1.1.1 | 10.0.0.100 |
| AREA2 | SiteA-R2 | 10.1.2.0/24 | 10.1.2.1 | 10.0.0.100 |
| SITEB | SiteB-R | 10.2.0.0/24 | 10.2.0.1 | 10.0.0.100 |
| SITEC | SiteC-R | 10.3.0.0/24 | 10.3.0.1 | 10.0.0.100 |
| SITED | SiteD-R | 10.4.0.0/24 | 10.4.0.1 | 10.0.0.100 |

---

## Server HQ

`HQ-SRV` — `10.0.0.100/24`, gateway `10.0.0.1`:

- **DNS**: record `www.hq.lab → 10.0.0.100`
- **HTTP**: halaman kustom aktif di port 80
- Dapat diakses dari seluruh site melalui VPN

---

## Hasil Pengujian

| Uji | Hasil |
|---|---|
| HQ-PC1 → SiteB-PC1 (10.2.0.10) | ✅ 4/4 |
| HQ-PC1 → SiteC-PC1 (10.3.0.11) | ✅ 4/4 |
| HQ-PC1 → SiteD-PC1 (10.4.0.10) | ✅ 4/4 |
| SiteB-PC1 → SiteD-PC1 (antar-site via HQ) | ✅ 4/4 |
| SiteA-PC1 → SiteB-PC1 | ✅ 4/4 |
| SiteC-PC1 → `http://www.hq.lab` (DNS + HTTP via VPN) | ✅ Berhasil |
| OSPF adjacency Area 0 | ✅ FULL |
| Health check topologi | ✅ Healthy (tanpa link down / IP duplikat) |

---

## Struktur Repositori

```
packet-tracer/
├── README.md                       # Ringkasan proyek (halaman GitHub)
├── sitea-hq-vpn.pkt                # File lab Packet Tracer (siap dibuka)
├── sitea-hq-vpn.json               # Plan topologi (JSON)
├── DOKUMENTASI-KONFIGURASI.md      # Dokumentasi lengkap + config tiap perangkat
├── CATATAN-PROSES-PEMBANGUNAN.md   # Catatan seluruh proses: perencanaan → verifikasi
└── images/
    └── topology.png                # Diagram topologi (sudah diberi label)
```

---

## Cara Menjalankan

1. Install **Cisco Packet Tracer** (8.x / 9.x).
2. Buka file `sitea-hq-vpn.pkt`.
3. Tunggu hingga indikator link hijau dan STP konvergen (±30 detik), atau gunakan
   **Fast Forward Time**.
4. Uji konektivitas, misalnya dari `HQ-PC1`:
   - Command Prompt → `ping 10.2.0.10`
   - Web Browser → `http://www.hq.lab`
5. Bila seluruh topologi belum tampil, lakukan **zoom out** atau maksimalkan jendela PT.

---

## Dokumentasi Tambahan

- [**DOKUMENTASI-KONFIGURASI.md**](DOKUMENTASI-KONFIGURASI.md) — konfigurasi lengkap
  setiap perangkat (ISP, HQ-R, Site A/B/C/D, switch), tabel IP, DHCP, dan hasil uji.
- [**CATATAN-PROSES-PEMBANGUNAN.md**](CATATAN-PROSES-PEMBANGUNAN.md) — catatan seluruh
  proses: perencanaan topologi, perencanaan IP/VLSM, perancangan, konfigurasi,
  verifikasi, kendala beserta solusinya, hingga finalisasi.

---

## Catatan

- **VPN memakai GRE, bukan IPsec.** Versi Packet Tracer yang dipakai menolak perintah
  `crypto isakmp` (`% Invalid input`), sehingga IPsec site-to-site tidak dapat
  dikonfigurasi lewat CLI.
- Desain **hub-and-spoke**: seluruh trafik antar-site melewati `HQ-R`.
- Ping pertama antar-site bisa gagal/parsial karena ARP dan warm-up tunnel; ulangi 2–3 kali.
- CLI Packet Tracer tidak mendukung pipe `|` pada perintah `show`.

---

## Lisensi

Proyek ini dibuat untuk tujuan **pembelajaran**. Bebas digunakan dan dimodifikasi.

---

> Dibuat dengan ❤️ untuk latihan jaringan 
