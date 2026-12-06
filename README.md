# hospital-network-architecture-cisco-iot
# Infrastruktur Jaringan Rumah Sakit Terintegrasi & Smart IoT (RS Tekaje Cyber)

Implementasi arsitektur jaringan hierarkis **Core–Distribution–Access** berbasis **Cisco Packet Tracer** yang dirancang untuk operasional rumah sakit dengan ketersediaan tinggi (*high availability*), segmentasi keamanan antar-departemen, serta integrasi otomatisasi perangkat **IoT (Smart Ceiling Fan)**.

![Topologi Jaringan RS Tekaje Cyber](images/topologi-akhir.png)

## 1. Arsitektur & Fitur Utama
* **Switching & Segmentasi VLAN:** Pembagian 11 segmen VLAN aktif (VLAN 10–110) dan VLAN 999 (*Native VLAN*), enkapsulasi trunk IEEE 802.1Q, mitigasi *VLAN Hopping* (`nonegotiate`), *Voice VLAN* untuk IP Phone, *PortFast*, *BPDU Guard*, serta *Sticky Port Security*.
* **Redundansi & High Availability:** Agregasi link antar-Core Switch menggunakan **EtherChannel (LACP)**, pencegahan *loop* cepat menggunakan **Rapid-PVST+**, serta redundansi gateway menggunakan **HSRP v2** (*Active/Standby*).
* **Routing & Layanan IP:** *Inter-VLAN Routing* via SVI pada Multilayer Switch, *DHCP Server* terpusat, *NAT Overload (PAT)* untuk akses internet, serta *Device Hardening* dengan enkripsi **SSH v2 (RSA 2048-bit)**.
* **Keamanan Akses (Extended ACL):** Isolasi ketat pada segmen sensitif **CCTV (VLAN 80)** dan pembatasan akses **Guest (VLAN 90)** agar tidak dapat menjangkau jaringan internal maupun Data Center.
* **Integrasi Smart IoT:** Pengendalian jarak jauh perangkat *Smart Ceiling Fan (IoT0)* melalui jaringan Wi-Fi Access Point (VLAN 110) yang terhubung ke *IoT Registration Server* pada Data Center (VLAN 100).

## 2. Tabel Segmentasi VLAN & Pengalamatan IP

| VLAN ID | Nama Segmen | Subnet | Gateway Virtual (HSRP) | Perangkat Terhubung |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | ADMINISTRASI | `172.16.10.0/24` | `172.16.10.1` | PC0 (Admin), IP Phone0 |
| **VLAN 20** | RAWAT_INAP | `172.16.20.0/24` | `172.16.20.1` | PC1 (Staff), IP Phone1 |
| **VLAN 30** | RAWAT_JALAN | `172.16.30.0/24` | `172.16.30.1` | PC2 (Layanan Umum) |
| **VLAN 40** | RUANG_OPERASI | `172.16.40.0/24` | `172.16.40.1` | PC3 (Peralatan Medis) |
| **VLAN 50** | LABORATORIUM | `172.16.50.0/24` | `172.16.50.1` | PC4, Printer0 |
| **VLAN 60** | FARMASI | `172.16.60.0/24` | `172.16.60.1` | PC5 (Farmasi) |
| **VLAN 70** | RADIOLOGI | `172.16.70.0/24` | `172.16.70.1` | PC6 (Radiologi) |
| **VLAN 80** | CCTV | `172.16.80.0/24` | `172.16.80.1` | PC7 (Monitor & Server Rekam CCTV) |
| **VLAN 90** | GUEST_MOBILE | `172.16.90.0/24` | `172.16.90.1` | PC8 (Tamu/Partner) |
| **VLAN 100** | DATA_CENTER | `172.16.100.0/24` | `172.16.100.1` | Server0 (Aplikasi/IoT Server), PC9 |
| **VLAN 110** | WIRELESS_MGMT | `172.16.110.0/24` | `172.16.110.1` | AP0–AP2, Smartphone0, Fan (IoT0) |
| **VLAN 999** | NATIVE_UNUSED | - | - | Native VLAN khusus jalur Trunk 802.1Q |

## 3. Hasil Pengujian & Verifikasi
* **Konektivitas & DHCP:** Seluruh klien kabel, IP Phone, Smartphone, dan perangkat IoT berhasil mendapatkan IP otomatis sesuai subnet VLAN masing-masing.
* **Failover Redundansi:** Status EtherChannel LACP aktif (`SU`) dan HSRP berjalan normal sesuai prioritas *Active/Standby*.
* **Keamanan ACL & SSH:** Remote manajemen SSH v2 berhasil dijalankan, serta trafik tidak sah menuju segmen CCTV maupun Data Center berhasil diblokir oleh Extended ACL.
* **Kontrol Smart IoT:** Perangkat *Fan (IoT0)* berhasil terdaftar di `Server0` dan dapat dikendalikan (*Off / Low / High*) dari jarak jauh melalui browser `Smartphone0` maupun PC admin.

## 4. Struktur File Repositori
* `Topologi_RS_Tekaje_Cyber_IoT.pkt` — File proyek simulasi Cisco Packet Tracer.
* `Dokumentasi_Lab_Jaringan_RS_dan_IoT.docx` — Dokumen laporan teknis lengkap dan matriks hasil uji.
* `images/` — Tangkapan layar topologi jaringan dan hasil pengujian.
