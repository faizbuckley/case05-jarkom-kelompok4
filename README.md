# Case 05 – University Finance and Payment Information System Network

Proyek akhir mata kuliah **Jaringan Komputer**, Kelompok 4 (C04) – Kelas C, FIK UPN "Veteran" Jakarta.
Desain jaringan greenfield untuk sistem keuangan dan pembayaran kampus, diimplementasikan di **Cisco Packet Tracer 9**.

## Tim

| Nama | NIM | Peran |
|---|---|---|
| Yassira Firly Alifia | 2510512125 | Business & Requirements Analyst |
| Zifa Evangelista Sapulate | 2510512124 | Network Architecture Designer |
| Muhammad Fawwaz Gibran | 2510512083 | Packet Tracer Implementation Engineer |
| Muhammad Faiz Rahman | 2510512109 | Security, Validation & OAM Analyst |

## Isi repositori

```
pkt/        File Packet Tracer final (.pkt)
evidence/   Tangkapan layar bukti pengujian (EV-xx, sesuai Lampiran A laporan)
  uji-ulang-2026-12-11/   Bukti uji ulang setelah perbaikan WAN (D-10)
  _cadangan/              Versi alternatif tangkapan layar
diagrams/   Topologi dan diagram UML
docs/       Laporan akhir (PDF & docx)
```

## Ringkasan desain

- Zona: Mahasiswa (VLAN 10), Keuangan (VLAN 20), Pimpinan (VLAN 30), Server (VLAN 40), Finance DB (VLAN 45), Manajemen TI (VLAN 99), DMZ 172.16.50.0/24, Eksternal.
- R-CORE (router-on-a-stick) dan R-EDGE terhubung dua link OSPF (cost 10 utama / 100 cadangan).
- ACL per zona, static NAT portal (172.16.50.10 → 198.51.100.10) + PAT, split DNS `univ.ac.id`, DHCP relay, AAA TACACS+ dengan fallback lokal, Syslog + NTP.

## Daftar bukti (evidence)

| ID | Uji | File di `evidence/` |
|---|---|---|
| EV-01a/b/c | T-01 DHCP relay | `EV-01a_PC-MAHASISWA_ipconfig`, `EV-01b_PC-FINANCE_ipconfig`, `EV-01c_PC-PIMPINAN_ipconfig` |
| EV-03a/b/c | T-04, T-05 | `EV-03a_PC-FINANCE_Finance-IS`, `EV-03b_PC-FINANCE_Laporan`, `EV-03c_PC-PIMPINAN_Laporan` |
| EV-06a/b | T-06, T-07 | `EV-06a_PC-PENGGUNA-LUAR_Portal-via-nama`, `EV-06b_R-EDGE_NAT-Translations` |
| EV-08 | T-08 | `EV-08_R-CORE_OSPF-Neighbor-Route` |
| EV-10a/b | T-10 SSH + AAA | `EV-10a_PC-ADMIN-TI_SSH-R-CORE-R-EDGE`, `EV-10b_AAA_TACACS-Clients-Users` (key & password diburamkan) |
| EV-11 | T-11 Syslog | `EV-11_AAA_Syslog-R-CORE-R-EDGE` |
| EV-12a/b/c | T-S01–T-S09 | `EV-12a_PC-MAHASISWA_FTP-FINDB-Gagal`, `EV-12b_PC-MAHASISWA_Web-Bank-Gagal`, `EV-12c_R-CORE_Show-Access-Lists` |
| EV-13 | T-13 | `EV-13_FINANCE-IS_Ping-FTP-FINDB` |
| EV-14a/b | T-A01 failover | `EV-14a_R-CORE_Route-OSPF-saat-Failover`, `EV-14b_PC-MAHASISWA_Portal-Tetap-Akses-Failover` |
| EV-15 | D-08 DNS | `EV-15_DNS-DHCP_A-Records` |
| EV-16a/b | T-DNS01, T-DNS07 | `EV-16a_PC-MAHASISWA_nslookup-internal`, `EV-16b_PC-PENGGUNA-LUAR_nslookup-eksternal` |
| EV-17a/b | T-DNS02, T-DNS08 | `EV-17a_PC-MAHASISWA_Portal-via-nama`, `EV-17b_PC-PENGGUNA-LUAR_Portal-via-nama` |
| EV-18 | T-SIM01 | `EV-18_Simulation_HTTP-Mahasiswa-ke-Portal` |
| EV-19 | T-SIM02 | `EV-19_Simulation_ICMP-Mahasiswa-ke-FINDB-Ditolak` |

Uji ulang setelah perbaikan WAN (D-10, 11 Desember 2026) ada di `evidence/uji-ulang-2026-12-11/`.
