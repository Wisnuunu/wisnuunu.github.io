---
title: "Implementasi ISO/IEC 27001 (Bagian 1): Peta Jalan Persiapan, Dependensi, Output, dan Otomasi ISMS"
date: 2026-11-26
author: "Wisnu"
tags: ["ISO 27001", "ISMS", "Information Security", "GRC", "eramba"]
description: "Pembahasan mengenai fase persiapan implementasi ISO/IEC 27001:2022, mencakup timeline, dependensi antarklausul, output wajib maupun opsional, outcome, serta otomasi tata kelola menggunakan Eramba Community."
---

# Seri Implementasi ISO/IEC 27001 (Bagian 1): Peta Jalan Persiapan, Dependensi, Output, dan Otomasi ISMS

## Abstrak

Implementasi Sistem Manajemen Keamanan Informasi atau *Information Security Management System* (ISMS) berbasis standar **ISO/IEC 27001:2022** sering kali dianggap sebagai proyek yang kompleks, birokratis, dan memakan waktu lama. Padahal, keberhasilan sertifikasi maupun efektivitas keamanan informasi sangat ditentukan oleh ketepatan pada fase persiapan awal. Berdasarkan pengalaman dalam menerapkan standar ini, akan dibuat beberapa pembahasan. Artikel pertama dalam seri jurnal implementasi ini membahas *framework* persiapan implementasi ISO/IEC 27001 secara sistematis namun sederhana. Pembahasan difokuskan pada empat pilar utama manajemen proyek ISMS: *timeline* kegiatan, keterkaitan (*dependensi*) antaraktivitas, klasifikasi keluaran (*output* wajib dan opsional), serta hasil akhir (*outcome*) yang diharapkan. Pada bagian akhir, artikel ini juga menguraikan bagaimana proses tata kelola ISMS yang cenderung administratif dapat diotomasi secara terstruktur menggunakan perangkat lunak *Governance, Risk, and Compliance* (GRC) sumber terbuka, yaitu **Eramba Community Edition**.

**Kata Kunci:** *ISO/IEC 27001:2022, ISMS, Tata Kelola Keamanan Informasi, Manajemen Risiko, Eramba Community.*

---

## 1. Pendahuluan

Di tengah meningkatnya ancaman siber dan tuntutan kepatuhan regulasi perlindungan data, organisasi membutuhkan pendekatan yang terstruktur untuk melindungi aset informasinya. **ISO/IEC 27001:2022** hadir sebagai standar internasional yang menetapkan persyaratan dalam membangun, menerapkan, memelihara, dan meningkatkan ISMS secara berkelanjutan (ISO/IEC, 2022a).

Namun, dalam praktiknya, banyak inisiatif implementasi ISO 27001 mengalami hambatan di tengah jalan. Berdasarkan panduan implementasi **ISO/IEC 27003:2017**, kegagalan tersebut umumnya bukan disebabkan oleh kurangnya teknologi keamanan, melainkan lemahnya perencanaan di fase awal—seperti ruang lingkup (*scope*) yang terlalu luas, tidak dipahaminya urutan ketergantungan antarklausul, hingga menumpuknya dokumen yang tidak relevan dengan kebutuhan bisnis (Calder & Watkins, 2023).

Artikel ini disusun sebagai catatan metodologis sekaligus panduan praktis bagi praktisi, akademisi, maupun tim internal yang hendak memulai perjalanan implementasi ISO/IEC 27001.

---

## 2. Kerangka Kerja Fase Persiapan Implementasi

Secara konseptual, implementasi ISO/IEC 27001 mengadopsi siklus **PDCA (*Plan-Do-Check-Act*)** yang diterjemahkan ke dalam Klausul 4 hingga Klausul 10. Fase persiapan berada pada tahap **Plan** (Klausul 4, 5, 6, dan fondasi Klausul 7). Agar mudah dipahami dan dieksekusi, fase persiapan ini dibagi menjadi **lima tahapan berurutan**:

1. **Tahap 1: Inisiasi dan Komitmen Manajemen (Klausul 5)**
2. **Tahap 2: Penetapan Konteks dan Ruang Lingkup (Klausul 4)**
3. **Tahap 3: Tata Kelola Dokumen dan Kompetensi Dasar (Klausul 7)**
4. **Tahap 4: Penilaian dan Perlakuan Risiko (Klausul 6 & Annex A)**
5. **Tahap 5: Perancangan Sasaran Keamanan dan Rencana Eksekusi (Klausul 6.2)**

---

## 3. Lini Masa (*Timeline*) Kegiatan Persiapan

Berdasarkan praktik terbaik (*best practice*) industri untuk organisasi skala menengah hingga besar, juga tergantung pada ruang lingkup yang akan diamankan, tetap membutuhkan alokasi sumber daya yang tidak sediki. Sebagai asumsi, jika program kerja implementasi ISMS akan dilakukan selama satu tahun, fase persiapan hingga kesiapan operasional membutuhkan waktu ideal sekitar **12 hingga 16 minggu (3–4 bulan)** sebelum memasuki fase operasional penuh (*Do*) dan audit internal (*Check*).

| Minggu | Tahapan Kegiatan | Fokus Utama | Klausul Terkait |
| :--- | :--- | :--- | :--- |
| **Minggu 1–2** | **Inisiasi & Pembentukan Tim** | *Project charter*, penunjukan ketua tim ISMS, kesadaran awal pimpinan (*executive briefing*). | Klausul 5.1, 5.3 |
| **Minggu 3–4** | **Analisis Konteks & *Scope*** | Identifikasi isu internal/eksternal, pemangku kepentingan, dan batasan sistem/layanan yang disertifikasi. | Klausul 4.1, 4.2, 4.3, 4.4 |
| **Minggu 5–6** | **Kebijakan & Metodologi Risiko** | Penyusunan Kebijakan Keamanan Informasi (*Top-Level Policy*), prosedur kendali dokumen, dan metodologi penilaian risiko. | Klausul 5.2, 6.1.2, 7.5 |
| **Minggu 7–10** | **Inventarisasi Aset & *Risk Assessment*** | Pemetaan aset informasi, identifikasi ancaman & kerentanan, serta kalkulasi nilai risiko awal. | Klausul 6.1.2 |
| **Minggu 11–13** | ***Risk Treatment* & *SoA*** | Pemilihan kontrol Annex A (93 kontrol), penyusunan *Statement of Applicability* (SoA), dan *Risk Treatment Plan* (RTP). | Klausul 6.1.3, Annex A |
| **Minggu 14–16** | **Sasaran Keamanan & Rencana Kerja** | Penetapan KPI keamanan informasi, rencana pelatihan, dan sosialisasi kebijakan ke seluruh karyawan. | Klausul 6.2, 7.1, 7.2, 7.3 |

---

## 4. Analisis Dependensi Antarkegiatan

Salah satu kesulitan yang kami alami dalam proyek ISO 27001 adalah mengerjakan dokumen secara paralel tanpa memperhatikan urutan logisnya. Dalam standar ISO/IEC 27001:2022, terdapat **dependensi** proses di mana *output* dari satu tahap menjadi *input* bagi tahap berikutnya:

```
[Komitmen Manajemen (5.1)]
         │
         ▼
[Konteks Organisasi & Pihak Berkepentingan (4.1 & 4.2)]
         │
         ▼
[Penetapan Ruang Lingkup / Scope ISMS (4.3)] ──► [Kebijakan Keamanan Informasi (5.2)]
         │                                                   │
         ▼                                                   ▼
[Inventarisasi Aset & Metodologi Risiko (6.1.2)] ◄─── [Tata Kelola Dokumen (7.5)]
         │
         ▼
[Penilaian Risiko / Risk Assessment (6.1.2)]
         │
         ▼
[Rencana Pengendalian Risiko / RTP (6.1.3)] ◄─── [Pemilihan Kontrol Annex A]
         │
         ▼
[Statement of Applicability / SoA (6.1.3 d)] ──► [Sasaran Keamanan / KPI (6.2)]
```

### Penjelasan Dependensi Kritis:
1. **Ruang Lingkup (4.3) bergantung pada Konteks (4.1 & 4.2):** Batasan layanan atau departemen yang masuk ke dalam sertifikasi perlu didefinisikan agar dapat mengetahui kewajiban hukum, kontrak klien, dan ekspektasi pemangku kepentingan.
2. **Penilaian Risiko (6.1.2) bergantung pada Ruang Lingkup (4.3):** Aset yang dinilai risikonya sebaiknya aset yang berada di dalam *scope* ISMS. Jika *scope* berubah di tengah jalan, seluruh kalkulasi risiko harus diulang.
3. ***Statement of Applicability* (SoA) bergantung pada Pengendalian Risiko (6.1.3):** SoA bukan sekadar daftar centang 93 kontrol Annex A. Justifikasi mengapa suatu kontrol diterapkan (*included*) atau dikecualikan (*excluded*) berasal dari hasil mitigasi risiko dan kebutuhan kepatuhan.

---

## 5. Klasifikasi *Output*: *Mandatory* vs *Optional (Nice to Have)*

Penerapan ISO 27001 berarti memastikan bahwa penerapanan ISMS terdokumentasi. Hal ini sering memicu resistensi dari tim operasional. Untuk memudahkan dalam pengelolaanya bukti dukung, dokumen dalam ISO/IEC 27001:2022 dibagi menjadi **dokumen wajib (*Mandatory Documented Information*)** yang diperiksa langsung oleh auditor, serta **dokumen pendukung (*Optional / Nice to Have*)** yang mempermudah operasional dan pembuktian efektivitas sistem.

### Tabel Klasifikasi *Output* Fase Persiapan

| Tahap | *Output Mandatory* (Wajib Sesuai Standar) | *Output Optional / Nice to Have* (Praktik Terbaik) |
| :--- | :--- | :--- |
| **1. Inisiasi & Kepemimpinan** | • Kebijakan Keamanan Informasi (*Information Security Policy* - Klausul 5.2)<br>• Penetapan peran, tanggung jawab, dan wewenang keamanan informasi (Klausul 5.3) | • *ISMS Project Charter*<br>• Matriks RACI (*Responsible, Accountable, Consulted, Informed*)<br>• Notulensi rapat *kick-off* manajemen |
| **2. Konteks & Ruang Lingkup** | • Dokumen Ruang Lingkup ISMS (*Scope of the ISMS* - Klausul 4.3) | • Tabel analisis SWOT / PESTLE isu eksternal & internal (Klausul 4.1)<br>• Daftar pemangku kepentingan beserta persyaratan hukum/kontraknya (Klausul 4.2)<br>• Diagram arsitektur jaringan & alur data dalam *scope* |
| **3. Tata Kelola Dokumen** | • Prosedur atau mekanisme pengendalian informasi terdokumentasi (Klausul 7.5.3) | • *Master List of Documents* (Daftar induk dokumen)<br>• Standar penomoran dan klasifikasi kerahasiaan dokumen |
| **4. Manajemen Risiko** | • Metodologi Penilaian Risiko (*Risk Assessment Methodology* - Klausul 6.1.2)<br>• Laporan Hasil Penilaian Risiko (*Risk Assessment Results* - Klausul 8.2/6.1.2)<br>• Rencana Perlakuan Risiko (*Risk Treatment Plan* - Klausul 6.1.3)<br>• *Statement of Applicability* (SoA - Klausul 6.1.3 d) | • *Asset Register* (Daftar inventaris aset informasi beserta pemilik aset/*asset owner*)<br>• Kamus ancaman (*Threat Catalog*) dan kerentanan (*Vulnerability Catalog*)<br>• Formulir persetujuan penerimaan risiko (*Risk Acceptance Sign-off*) oleh *Risk Owner* |
| **5. Sasaran & Kompetensi** | • Sasaran Keamanan Informasi (*Information Security Objectives* - Klausul 6.2)<br>• Bukti kompetensi personil terkait keamanan informasi (Klausul 7.2) | • Matriks kebutuhan pelatihan (*Training Needs Analysis*)<br>• Kalender kampanye kesadaran keamanan (*Security Awareness Calendar*) |

---

## 6. *Outcome* (Hasil Nyata yang Diharapkan)

***Outcome*** yang diharapkan adalah perubahan perilaku, kapabilitas, dan kondisi tata kelola yang dicapai organisasi setelah menyelesaikan fase persiapan:

1. **Kejelasan Batasan Tanggung Jawab:** Manajemen puncak dan seluruh pimpinan unit memahami secara eksplisit sistem mana yang dilindungi, siapa pemilik risikonya (*risk owner*), dan bagaimana jalur eskalasi keputusannya.
2. **Keputusan Keamanan Berbasis Risiko (*Risk-Based Thinking*):** Organisasi tidak lagi membeli solusi keamanan karena tren semata, melainkan berdasarkan tingkat risiko terukur yang memengaruhi kelangsungan bisnis.
3. **Keselarasan Bisnis dan Kepatuhan:** Kebijakan keamanan informasi selaras dengan tujuan strategis organisasi serta memenuhi regulasi yang berlaku (seperti UU Pelindungan Data Pribadi di Indonesia, UU ITE, atau perjanjian kerahasiaan dengan klien).
4. **Kesiapan Fondasi Operasional:** Terbangunnya persepsi yang sama di seluruh organisasi terkait klasifikasi informasi, pelaporan insiden, dan disiplin pengelolaan dokumen.

---

## 7. Otomasi Proses ISMS Menggunakan *eramba Community Edition*

Salah satu tantangan dalam mempertahankan ISMS setelah fase persiapan adalah **fragmentasi data**. Ketika *Asset Register*, *Risk Register*, *SoA*, dan jadwal audit dikelola menggunakan puluhan lembar kerja (*spreadsheet*) yang terpisah, risiko ketidakkonsistenan data (*human error*) dan beban administratif meningkat.

Untuk mengatasi hal tersebut, organisasi dapat memanfaatkan **Open-Source GRC** seperti **Eramba Community Edition**. Secara arsitektural, eramba dirancang mengikuti prinsip relasional yang sangat selaras dengan struktur klausul ISO/IEC 27001:2022 (eramba, 2024).

### Pemetaan Proses ISO/IEC 27001 ke dalam Modul *Eramba Community*

Berikut adalah pemanfaatan antara modul yang dimiliki eramba dengan tahapan implementasi yang dapat dimanfaatkan juga sebagai kertas kerja:

| Proses ISMS (ISO/IEC 27001:2022) | Modul di *Eramba Community* | Manfaat Otomasi dan Tata Kelola |
| :--- | :--- | :--- |
| **Inventarisasi Aset & Konteks (Klausul 4 & Annex A 5.9)** | **Asset Management** & **Business Units** | Menghubungkan aset informasi langsung ke unit bisnis, pemilik aset (*owner*), dan tingkat kritikalitasnya secara terpusat. |
| **Kebijakan & Pengendalian Dokumen (Klausul 5.2 & 7.5)** | **Policy Management** | Menyimpan kebijakan dan SOP dengan kontrol versi, siklus peninjauan otomatis (*review reminder*), serta pelacakan distribusi kebijakan. |
| **Penilaian & Perlakuan Risiko (Klausul 6.1.2 & 6.1.3)** | **Risk Management** | Menghitung skor risiko bawaan (*inherent risk*) dan risiko sisa (*residual risk*) secara otomatis berdasarkan matriks kemungkinan dan dampak, serta menautkannya ke kontrol mitigasi. |
| **Kepatuhan Annex A & *SoA* (Klausul 6.1.3 & Annex A)** | **Compliance Management** & **Internal Controls** | Memetakan 93 kontrol ISO/IEC 27001:2022 ke kontrol internal organisasi, lengkap dengan bukti implementasi (*evidence*) dan status kepatuhan untuk menghasilkan draf *SoA*. |
| **Audit Internal & Tinju Manajemen (Klausul 9.2 & 9.3)** | **Compliance Audit** & **Security Operations** | Menjadwalkan pengujian kontrol berkala, mencatat temuan ketidaksesuaian (*non-conformity*), dan memantau tindakan korektif (*corrective action*). |
| **Pengecualian & Insiden (Klausul 6.1 & Annex A 5.24)** | **Exception Management** & **Incident Management** | Mencatat deviasi kebijakan yang disetujui manajemen beserta tanggal kedaluwarsanya, serta mendokumentasikan insiden keamanan yang terhubung ke *Risk Register*. |

### Keunggulan Strategis Penggunaan *Eramba Community*:
* **Keterlacakan (*Traceability*) Otomatis:** Saat auditor menanyakan mengapa kontrol tertentu diterapkan, pengelola ISMS dapat menunjukkan relasi langsung dari **Aset > Risiko > Kontrol Internal > Bukti Audit** dalam satu sistem.
* **Notifikasi dan Akuntabilitas:** Sistem secara otomatis mengirimkan pengingat melalui surel dan notifikasi di aplikasi eramba, kepada pemilik risiko maupun pemilik kontrol ketika jadwal tinjauan (*review*) atau masa berlaku mitigasi mendekati tenggat waktu.
* **Efisiensi Biaya:** Karena menggunakan lisensi *Community Edition*, organisasi dapat mengalokasikan anggaran lebih besar pada peningkatan kapabilitas teknis dan pelatihan SDM tanpa terbebani biaya lisensi perangkat lunak GRC komersial di tahap awal.

---

## 8. Penutup dan Langkah Selanjutnya

Fase persiapan implementasi ISO/IEC 27001 diperlukan untuk memastikan keamanan informasi berjalan selaras dengan kebutuhan bisnis. Dengan menetapkan *timeline* yang realistis (12–16 minggu), mematuhi urutan dependensi antarklausul, memisahkan *output* wajib dari dokumen pendukung, serta memanfaatkan platform otomasi seperti **Eramba Community Edition**, organisasi dapat membangun ISMS yang ramping, terukur, dan berkelanjutan.

---

## Referensi

1. Calder, A., & Watkins, S. (2023). *IT Governance: An International Guide to Data Security and ISO 27001/ISO 27002* (8th ed.). Kogan Page.
2. eramba. (2024). *eramba Documentation: ISO 27001 Implementation Guide and GRC Architecture*. Diakses dari [https://doc.eramba.org/](https://doc.eramba.org/)
3. International Organization for Standardization [ISO]. (2017). *ISO/IEC 27003:2017 — Information technology — Security techniques — Information security management systems — Guidance*. ISO.
4. International Organization for Standardization [ISO]. (2022a). *ISO/IEC 27001:2022 — Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. ISO.
5. International Organization for Standardization [ISO]. (2022b). *ISO/IEC 27002:2022 — Information security, cybersecurity and privacy protection — Information security controls*. ISO.
