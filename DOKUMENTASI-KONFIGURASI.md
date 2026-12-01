# Dokumentasi Konfigurasi — 5 Site (HQ, Site A, B, C, D) + GRE VPN

Lab: `sitea-hq-vpn.pkt` — Cisco Packet Tracer
Skenario: **5 site** (Head Quarter + Site A/B/C/D). Site A memakai **OSPF multi-area**. Semua site terhubung ke **Head Quarter melalui VPN (GRE tunnel)** di atas **Internet**.

## 1. Topologi

```
                                    INTERNET-SW
                                        │
                               ┌────── ISP ──────┐
                               │  (200.1.1.x) (200.1.2.x) (200.2.0.x)
                               │                  │
                            HQ-R ── GRE ── SiteA-R1 ── Area0 ── SiteA-R2
                             │                │                   │
                           HQ-SW1          SiteA-SW1          SiteA-SW2
                        PC1 PC2 SRV      PC1 PC2            PC3 PC4
                               │
                     GRE (lewat Internet / INTERNET-SW)
                 ┌─────────────┼─────────────┐
              SiteB-R        SiteC-R        SiteD-R
                 │              │              │
             SiteB-SW       SiteC-SW       SiteD-SW
            PC1 PC2        PC1 PC2        PC1 PC2
```

- **Hub-and-spoke**: HQ-R menjadi pusat VPN; Site A/B/C/D masing-masing punya GRE tunnel ke HQ-R.
- **Site A**: OSPF multi-area (Area 0 backbone, Area 1, Area 2).
- **Internet**: router `ISP` + switch `INTERNET-SW` (jalur WAN bersama Site B/C/D).
- **Routing antar-site**: melalui HQ (route statis ke tunnel), sehingga semua site saling terhubung.

## 2. Tabel GRE VPN (site-to-site)

| Tunnel | HQ-R | Site | Endpoint publik |
|---|---|---|---|
| Tunnel0 | 172.16.1.1/30 | SiteA-R1: 172.16.1.2/30 | 200.1.1.2 ↔ 200.1.2.2 |
| Tunnel1 | 172.16.2.1/30 | SiteB-R: 172.16.2.2/30 | 200.1.1.2 ↔ 200.2.0.2 |
| Tunnel2 | 172.16.3.1/30 | SiteC-R: 172.16.3.2/30 | 200.1.1.2 ↔ 200.2.0.3 |
| Tunnel3 | 172.16.4.1/30 | SiteD-R: 172.16.4.2/30 | 200.1.1.2 ↔ 200.2.0.4 |

## 3. Tabel Alamat IP

### WAN / Internet
| Perangkat | Interface | Alamat |
|---|---|---|
| ISP | G0/0 | 200.1.1.1/30 (ke HQ-R) |
| ISP | G0/1 | 200.1.2.1/30 (ke SiteA-R1) |
| ISP | G0/2 | 200.2.0.1/24 (ke INTERNET-SW) |
| ISP | Loopback0 | 8.8.8.8/32 |
| HQ-R | G0/0 | 200.1.1.2/30 |
| SiteA-R1 | G0/0 | 200.1.2.2/30 |
| SiteB-R | G0/0 | 200.2.0.2/24 |
| SiteC-R | G0/0 | 200.2.0.3/24 |
| SiteD-R | G0/0 | 200.2.0.4/24 |
| INTERNET-SW | — | L2 (VLAN 1) |

### LAN per site
| Site | Router (LAN) | Network | DHCP |
|---|---|---|---|
| HQ | HQ-R G0/1 = 10.0.0.1/24 | 10.0.0.0/24 | HQ-LAN |
| Site A – Area 1 | SiteA-R1 G0/2 = 10.1.1.1/24 | 10.1.1.0/24 | AREA1 |
| Site A – Area 2 | SiteA-R2 G0/2 = 10.1.2.1/24 | 10.1.2.0/24 | AREA2 |
| Site B | SiteB-R G0/1 = 10.2.0.1/24 | 10.2.0.0/24 | SITEB |
| Site C | SiteC-R G0/1 = 10.3.0.1/24 | 10.3.0.0/24 | SITEC |
| Site D | SiteD-R G0/1 = 10.4.0.1/24 | 10.4.0.0/24 | SITED |

### Khusus Site A (OSPF multi-area, backbone 10.1.0.0/30)
| Router | G0/1 (Area 0) | LAN |
|---|---|---|
| SiteA-R1 | 10.1.0.1/30 | Area 1: 10.1.1.0/24 |
| SiteA-R2 | 10.1.0.2/30 | Area 2: 10.1.2.0/24 |

## 4. OSPF (Site A multi-area)

| Router | Router-ID | Area 0 | Area lain |
|---|---|---|---|
| SiteA-R1 (ABR) | 1.1.1.1 | 10.1.0.0/30 | Area 1: 10.1.1.0/24 |
| SiteA-R2 (ABR) | 2.2.2.2 | 10.1.0.0/30 | Area 2: 10.1.2.0/24 |

- Adjacency Area 0: **FULL**.
- R1: `default-information originate` (memberi default ke R2).
- R2: default via OSPF ke R1.

## 5. DHCP Pools & Lease

| Pool | Router | Network | Gateway | DNS |
|---|---|---|---|---|
| HQ-LAN | HQ-R | 10.0.0.0/24 | 10.0.0.1 | 10.0.0.100 |
| AREA1 | SiteA-R1 | 10.1.1.0/24 | 10.1.1.1 | 10.0.0.100 |
| AREA2 | SiteA-R2 | 10.1.2.0/24 | 10.1.2.1 | 10.0.0.100 |
| SITEB | SiteB-R | 10.2.0.0/24 | 10.2.0.1 | 10.0.0.100 |
| SITEC | SiteC-R | 10.3.0.0/24 | 10.3.0.1 | 10.0.0.100 |
| SITED | SiteD-R | 10.4.0.0/24 | 10.4.0.1 | 10.0.0.100 |

Lease aktif:
| PC | IP |
|---|---|
| HQ-PC1 | 10.0.0.10 |
| HQ-PC2 | 10.0.0.12 |
| SiteA-PC1 | 10.1.1.10 |
| SiteA-PC2 | 10.1.1.11 |
| SiteA-PC3 | 10.1.2.10 |
| SiteA-PC4 | 10.1.2.11 |
| SiteB-PC1 | 10.2.0.10 |
| SiteB-PC2 | 10.2.0.13 |
| SiteC-PC1 | 10.3.0.11 |
| SiteC-PC2 | 10.3.0.12 |
| SiteD-PC1 | 10.4.0.10 |
| SiteD-PC2 | 10.4.0.12 |

## 6. Server HQ (HQ-SRV)

- IP statis `10.0.0.100/24`, gateway `10.0.0.1`.
- **DNS** aktif: `www.hq.lab → 10.0.0.100` (dipakai sebagai DNS di semua pool DHCP).
- **HTTP** aktif (port 80) dengan halaman kustom.
- Dapat diakses dari semua site lewat VPN.

## 7. Konfigurasi per Perangkat

### 7.1 ISP (2911)
```
hostname ISP
interface Loopback0
 ip address 8.8.8.8 255.255.255.255
interface GigabitEthernet0/0
 ip address 200.1.1.1 255.255.255.252
interface GigabitEthernet0/1
 ip address 200.1.2.1 255.255.255.252
interface GigabitEthernet0/2
 ip address 200.2.0.1 255.255.255.0
 no shutdown
```

### 7.2 HQ-R (2911) — hub VPN
```
hostname HQ-R
ip dhcp excluded-address 10.0.0.1 10.0.0.9
ip dhcp excluded-address 10.0.0.100
ip dhcp pool HQ-LAN
 network 10.0.0.0 255.255.255.0
 default-router 10.0.0.1
 dns-server 10.0.0.100
interface Tunnel0
 ip address 172.16.1.1 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 200.1.2.2
interface Tunnel1
 ip address 172.16.2.1 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 200.2.0.2
interface Tunnel2
 ip address 172.16.3.1 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 200.2.0.3
interface Tunnel3
 ip address 172.16.4.1 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 200.2.0.4
interface GigabitEthernet0/0
 ip address 200.1.1.2 255.255.255.252
interface GigabitEthernet0/1
 ip address 10.0.0.1 255.255.255.0
ip route 10.1.0.0 255.255.252.0 172.16.1.2
ip route 10.2.0.0 255.255.255.0 172.16.2.2
ip route 10.3.0.0 255.255.255.0 172.16.3.2
ip route 10.4.0.0 255.255.255.0 172.16.4.2
ip route 0.0.0.0 0.0.0.0 200.1.1.1
```

### 7.3 SiteA-R1 (2911) — ABR + gateway VPN
```
hostname SiteA-R1
ip dhcp excluded-address 10.1.1.1 10.1.1.9
ip dhcp pool AREA1
 network 10.1.1.0 255.255.255.0
 default-router 10.1.1.1
 dns-server 10.0.0.100
interface Tunnel0
 ip address 172.16.1.2 255.255.255.252
 mtu 1476
 tunnel source GigabitEthernet0/0
 tunnel destination 200.1.1.2
interface GigabitEthernet0/0
 ip address 200.1.2.2 255.255.255.252
interface GigabitEthernet0/1
 ip address 10.1.0.1 255.255.255.252
 ip ospf network point-to-point
interface GigabitEthernet0/2
 ip address 10.1.1.1 255.255.255.0
router ospf 1
 router-id 1.1.1.1
 network 10.1.0.0 0.0.0.3 area 0
 network 10.1.1.0 0.0.0.255 area 1
 default-information originate
ip route 10.0.0.0 255.255.255.0 172.16.1.1
ip route 10.2.0.0 255.255.255.0 172.16.1.1
ip route 10.3.0.0 255.255.255.0 172.16.1.1
ip route 10.4.0.0 255.255.255.0 172.16.1.1
ip route 0.0.0.0 0.0.0.0 200.1.2.1
```

### 7.4 SiteA-R2 (2911) — ABR
```
hostname SiteA-R2
ip dhcp excluded-address 10.1.2.1 10.1.2.9
ip dhcp pool AREA2
 network 10.1.2.0 255.255.255.0
 default-router 10.1.2.1
 dns-server 10.0.0.100
interface GigabitEthernet0/1
 ip address 10.1.0.2 255.255.255.252
 ip ospf network point-to-point
interface GigabitEthernet0/2
 ip address 10.1.2.1 255.255.255.0
router ospf 1
 router-id 2.2.2.2
 network 10.1.0.0 0.0.0.3 area 0
 network 10.1.2.0 0.0.0.255 area 2
```

### 7.5 SiteB-R (2911)
```
hostname SiteB-R
interface GigabitEthernet0/0
 ip address 200.2.0.2 255.255.255.0
interface GigabitEthernet0/1
 ip address 10.2.0.1 255.255.255.0
interface Tunnel1
 ip address 172.16.2.2 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 200.1.1.2
ip dhcp excluded-address 10.2.0.1 10.2.0.9
ip dhcp pool SITEB
 network 10.2.0.0 255.255.255.0
 default-router 10.2.0.1
 dns-server 10.0.0.100
ip route 0.0.0.0 0.0.0.0 200.2.0.1
ip route 10.0.0.0 255.255.255.0 172.16.2.1
ip route 10.1.0.0 255.255.252.0 172.16.2.1
ip route 10.3.0.0 255.255.255.0 172.16.2.1
ip route 10.4.0.0 255.255.255.0 172.16.2.1
```

### 7.6 SiteC-R (2911)
```
hostname SiteC-R
interface GigabitEthernet0/0
 ip address 200.2.0.3 255.255.255.0
interface GigabitEthernet0/1
 ip address 10.3.0.1 255.255.255.0
interface Tunnel2
 ip address 172.16.3.2 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 200.1.1.2
ip dhcp excluded-address 10.3.0.1 10.3.0.9
ip dhcp pool SITEC
 network 10.3.0.0 255.255.255.0
 default-router 10.3.0.1
 dns-server 10.0.0.100
ip route 0.0.0.0 0.0.0.0 200.2.0.1
ip route 10.0.0.0 255.255.255.0 172.16.3.1
ip route 10.1.0.0 255.255.252.0 172.16.3.1
ip route 10.2.0.0 255.255.255.0 172.16.3.1
ip route 10.4.0.0 255.255.255.0 172.16.3.1
```

### 7.7 SiteD-R (2911)
```
hostname SiteD-R
interface GigabitEthernet0/0
 ip address 200.2.0.4 255.255.255.0
interface GigabitEthernet0/1
 ip address 10.4.0.1 255.255.255.0
interface Tunnel3
 ip address 172.16.4.2 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 200.1.1.2
ip dhcp excluded-address 10.4.0.1 10.4.0.9
ip dhcp pool SITED
 network 10.4.0.0 255.255.255.0
 default-router 10.4.0.1
 dns-server 10.0.0.100
ip route 0.0.0.0 0.0.0.0 200.2.0.1
ip route 10.0.0.0 255.255.255.0 172.16.4.1
ip route 10.1.0.0 255.255.252.0 172.16.4.1
ip route 10.2.0.0 255.255.255.0 172.16.4.1
ip route 10.3.0.0 255.255.255.0 172.16.4.1
```

### 7.8 Switch (HQ-SW1, SiteA-SW1, SiteA-SW2, SiteB-SW, SiteC-SW, SiteD-SW, INTERNET-SW)
2960-24TT, fungsi Layer-2 akses (VLAN default 1). Hanya set hostname:
```
hostname <nama-switch>
```

### 7.9 Host / Server
| Perangkat | Alamat | Gateway | DNS |
|---|---|---|---|
| HQ-PC1 / HQ-PC2 | DHCP (10.0.0.x) | 10.0.0.1 | 10.0.0.100 |
| HQ-SRV | 10.0.0.100 (statis) | 10.0.0.1 | 10.0.0.100 |
| SiteA-PC1..4 | DHCP (10.1.x.x) | 10.1.x.1 | 10.0.0.100 |
| SiteB-PC1..2 | DHCP (10.2.0.x) | 10.2.0.1 | 10.0.0.100 |
| SiteC-PC1..2 | DHCP (10.3.0.x) | 10.3.0.1 | 10.0.0.100 |
| SiteD-PC1..2 | DHCP (10.4.0.x) | 10.4.0.1 | 10.0.0.100 |

## 8. Konektivitas (hasil uji)

| Uji | Hasil |
|---|---|
| HQ-PC1 → SiteB-PC1 (10.2.0.10) | OK 4/4 |
| HQ-PC1 → SiteC-PC1 (10.3.0.11) | OK 4/4 |
| HQ-PC1 → SiteD-PC1 (10.4.0.10) | OK 4/4 |
| SiteB-PC1 → SiteD-PC1 (antar-site via HQ) | OK 4/4 |
| SiteA-PC1 → SiteB-PC1 | OK 4/4 |
| SiteC-PC1 buka http://www.hq.lab | Berhasil (DNS + HTTP lewat VPN) |
| Health check | Healthy (tidak ada link down / IP duplikat) |

## 9. Catatan

- **VPN = GRE tunnel** (bukan IPsec): PT versi ini menolak perintah `crypto isakmp` (`% Invalid input`), jadi IPsec site-to-site tidak bisa lewat CLI.
- Desain **hub-and-spoke**: semua lalu lintas antar-site melewati HQ-R.
- Bila seluruh topologi tidak tampil penuh, lakukan **zoom out** atau maksimalkan jendela PT (tata letak 5 site butuh area lebih luas).
- Untuk membuka kembali kanal HTTP/log MCP: **Extensions → MCP BUILDER**.
