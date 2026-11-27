---
title: "Implementasi ISO/IEC 27001 (Bagian 1): Peta Jalan Persiapan, Dependensi, Output, dan Otomasi ISMS"
date: 2026-11-26
author: "Wisnu"
tags: ["ISO 27001", "ISMS", "Information Security", "GRC", "Eramba"]
description: "Pembahasan mengenai fase persiapan implementasi ISO/IEC 27001:2022, mencakup timeline, dependensi antarklausul, informasi terdokumentasi wajib, dokumen pendukung, outcome, serta otomasi tata kelola menggunakan Eramba Community."
---

# Implementasi ISO/IEC 27001 (Bagian 1): Peta Jalan Persiapan, Dependensi, Output, dan Otomasi ISMS

## Abstrak

Implementasi Sistem Manajemen Keamanan Informasi atau *Information Security Management System* (ISMS) berbasis standar **ISO/IEC 27001:2022** mencakup aktivitas pada Klausul 4–10 dan memerlukan urutan kerja yang jelas. Fase persiapan menetapkan ruang lingkup, konteks, dan dasar penilaian risiko sebelum tahap berikutnya. Artikel ini merupakan bagian pertama dari seri Implementasi ISO/IEC 27001 dan dibatasi pada fase persiapan (*Plan*). Pembahasan mengurutkan empat topik: *timeline* kegiatan, keterkaitan (*dependensi*) antaraktivitas, klasifikasi keluaran (*output*) berupa informasi terdokumentasi wajib dan dokumen pendukung, serta hasil akhir (*outcome*) yang diharapkan. Bagian akhir menjelaskan penggunaan **Eramba Community Edition** untuk mengelola data risiko, kontrol, dan bukti terkait.

**Kata Kunci:** *ISO/IEC 27001:2022, ISMS, Tata Kelola Keamanan Informasi, Manajemen Risiko, Eramba Community.*

---

## 1. Pendahuluan

Organisasi yang mengelola aset informasi memerlukan pendekatan terstruktur untuk melindungi aset tersebut. **ISO/IEC 27001:2022** menetapkan persyaratan untuk membangun, menerapkan, memelihara, dan meningkatkan ISMS secara berkelanjutan (ISO/IEC, 2022a).

Beberapa hambatan dapat muncul pada fase awal implementasi. Sumber praktik mengaitkan hambatan tersebut dengan ruang lingkup (*scope*) yang terlalu luas, urutan ketergantungan antarklausul yang belum jelas, serta dokumen yang tidak sesuai kebutuhan bisnis (Calder & Watkins, 2024). Panduan **ISO/IEC 27003:2017**—yang masih menjelaskan ISO/IEC 27001:2013—juga menjelaskan perlunya memahami konteks dan persyaratan sebelum menyusun dokumentasi; draf edisi ketiga untuk ISO/IEC 27001:2022 belum diterbitkan pada saat artikel ini ditulis (ISO/IEC, 2017).

Artikel ini disusun sebagai catatan metodologis dan panduan praktis bagi praktisi, akademisi, maupun tim internal yang akan memulai implementasi ISO/IEC 27001.

---

## 2. Kerangka Kerja Fase Persiapan Implementasi

Secara konseptual, implementasi ISO/IEC 27001 mengadopsi siklus **PDCA (*Plan-Do-Check-Act*)** yang diterjemahkan ke dalam Klausul 4 hingga Klausul 10. Fase persiapan berada pada tahap **Plan** (Klausul 4, 5, dan 6); Klausul 7 dibahas sejauh terkait dokumentasi dan kompetensi. Fase persiapan dibagi menjadi **lima tahapan berurutan**. Empat topik pada Abstrak merujuk pada cakupan artikel, sedangkan lima tahapan berikut adalah kerangka untuk mengurutkan aktivitas. Annex A memuat 93 kontrol yang dikelompokkan ke dalam empat tema dan menjadi rujukan pada tahap perlakuan risiko (ISO/IEC, 2022b). Amendment 1:2024 menambahkan pertimbangan perubahan iklim pada Klausul 4.1 dan 4.2, sehingga analisis konteks perlu menilai apakah isu tersebut relevan bagi organisasi (ISO/IEC, 2022a).

1. **Tahap 1: Inisiasi dan Komitmen Manajemen (Klausul 5)**
2. **Tahap 2: Penetapan Konteks dan Ruang Lingkup (Klausul 4)**
3. **Tahap 3: Tata Kelola Dokumen dan Kompetensi Dasar (Klausul 7)**
4. **Tahap 4: Penilaian dan Perlakuan Risiko (Klausul 6 & Annex A)**
5. **Tahap 5: Perancangan Sasaran Keamanan dan Rencana Eksekusi (Klausul 6.2)**

---

## 3. Lini Masa (*Timeline*) Kegiatan Persiapan

Sebagai ilustrasi, untuk organisasi menengah dengan satu lokasi utama dan program implementasi selama satu tahun, fase persiapan hingga kesiapan operasional membutuhkan waktu sekitar **12–16 minggu (3–4 bulan)** sebelum memasuki fase operasional penuh (*Do*) dan audit internal (*Check*). Durasi ini bersifat indikatif dan bergantung pada ruang lingkup, ketersediaan sumber daya, serta kompleksitas organisasi (Calder & Watkins, 2024).

| Minggu | Tahapan Kegiatan | Fokus Utama | Klausul Terkait |
| :--- | :--- | :--- | :--- |
| **Minggu 1–2** | **Inisiasi & Pembentukan Tim** | *Project charter*, penunjukan ketua tim ISMS, kesadaran awal pimpinan (*executive briefing*). | Klausul 5.1, 5.3 |
| **Minggu 3–4** | **Analisis Konteks & *Scope*** | Identifikasi isu internal/eksternal, pemangku kepentingan, dan batasan sistem/layanan yang disertifikasi. | Klausul 4.1, 4.2, 4.3, 4.4 |
| **Minggu 5–6** | **Kebijakan & Metodologi Risiko** | Penyusunan Kebijakan Keamanan Informasi (*Top-Level Policy*), prosedur kendali dokumen, dan metodologi penilaian risiko. | Klausul 5.2, 6.1.2, 7.5 |
| **Minggu 7–10** | **Inventarisasi Aset & *Risk Assessment*** | Pemetaan aset informasi, identifikasi ancaman & kerentanan, serta kalkulasi nilai risiko awal. | Klausul 6.1.2; Annex A 5.9 |
| **Minggu 11–13** | ***Risk Treatment* & *SoA*** | Pemilihan kontrol Annex A (93 kontrol), penyusunan *Statement of Applicability* (SoA), dan *Risk Treatment Plan* (RTP). | Klausul 6.1.3, Annex A |
| **Minggu 14–16** | **Sasaran Keamanan & Rencana Kerja** | Penetapan sasaran keamanan informasi beserta ukurannya, rencana pelatihan, dan sosialisasi kebijakan kepada karyawan. | Klausul 6.2, 7.1, 7.2, 7.3 |

---

## 4. Analisis Dependensi Antarkegiatan

Dalam praktiknya, urutan aktivitas perlu diperhatikan karena *output* dari satu tahap menjadi *input* bagi tahap berikutnya. Urutan ini sejalan dengan ISO/IEC 27005:2022 dan ISO 31000:2018 yang menempatkan penetapan konteks serta kriteria risiko sebelum identifikasi dan evaluasi risiko (ISO/IEC, 2022c; ISO, 2018b):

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
[Inventarisasi Aset (Annex A 5.9) & Metodologi Risiko (6.1.2)] ◄─── [Tata Kelola Dokumen (7.5)]
         │
         ▼
[Penilaian Risiko / Risk Assessment (6.1.2)]
         │
         ▼
[Rencana Pengendalian Risiko / RTP (6.1.3)] ◄─── [Pemilihan Kontrol Annex A]
         │
         ▼
[Statement of Applicability / SoA (6.1.3 d)] ──► [Sasaran Keamanan (6.2)]
```

Panah menunjukkan arah ketergantungan: keluaran tahap sebelumnya menjadi masukan bagi tahap berikutnya.

### Penjelasan Dependensi:
1. **Ruang Lingkup (4.3) bergantung pada Konteks (4.1 & 4.2):** Batasan layanan atau departemen yang masuk ke dalam sertifikasi perlu didefinisikan untuk mengidentifikasi kewajiban hukum, kontrak klien, dan ekspektasi pemangku kepentingan.
2. **Penilaian Risiko (6.1.2) bergantung pada Ruang Lingkup (4.3):** Aset yang dinilai adalah aset yang berada di dalam *scope* ISMS. Jika *scope* berubah, penilaian risiko perlu ditinjau ulang.
3. ***Statement of Applicability* (SoA) bergantung pada Pengendalian Risiko (6.1.3):** SoA memuat justifikasi penerapan (*included*) atau pengecualian (*excluded*) setiap kontrol Annex A. Justifikasi tersebut berasal dari hasil perlakuan risiko dan kebutuhan kepatuhan.

---

## 5. Klasifikasi *Output*: Wajib vs Pendukung

Penerapan ISO/IEC 27001 memerlukan informasi terdokumentasi sebagai bukti penerapan. Untuk mengelola bukti dukung, artikel ini membedakan **informasi terdokumentasi yang disyaratkan standar**—yaitu yang harus tersedia dan diperiksa auditor—dari **dokumen pendukung** yang tidak diwajibkan secara eksplisit, tetapi digunakan untuk keperluan operasional atau pembuktian efektivitas. Pembedaan ini merupakan alat praktik, bukan klasifikasi resmi di dalam ISO/IEC 27001:2022.

### Tabel Klasifikasi *Output* Fase Persiapan

| Tahap | Informasi Terdokumentasi Wajib | Dokumen Pendukung / Praktik Baik |
| :--- | :--- | :--- |
| **1. Inisiasi & Kepemimpinan** | • Kebijakan Keamanan Informasi (*Information Security Policy* - Klausul 5.2) | • Penetapan peran, tanggung jawab, dan wewenang keamanan informasi (Klausul 5.3)<br>• *ISMS Project Charter*<br>• Matriks RACI (*Responsible, Accountable, Consulted, Informed*)<br>• Notulensi rapat *kick-off* manajemen |
| **2. Konteks & Ruang Lingkup** | • Dokumen Ruang Lingkup ISMS (*Scope of the ISMS* - Klausul 4.3) | • Tabel analisis SWOT / PESTLE isu eksternal & internal (Klausul 4.1)<br>• Daftar pemangku kepentingan beserta persyaratan hukum/kontraknya (Klausul 4.2)<br>• Diagram arsitektur jaringan & alur data dalam *scope* |
| **3. Tata Kelola Dokumen** | • Prosedur atau mekanisme pengendalian informasi terdokumentasi (Klausul 7.5.3) | • *Master List of Documents* (Daftar induk dokumen)<br>• Standar penomoran dan klasifikasi kerahasiaan dokumen |
| **4. Manajemen Risiko** | • Metodologi Penilaian Risiko (*Risk Assessment Methodology* - Klausul 6.1.2)<br>• Laporan Hasil Penilaian Risiko (*Risk Assessment Results* - Klausul 6.1.2 dan 8.2)<br>• Rencana Perlakuan Risiko (*Risk Treatment Plan* - Klausul 6.1.3 e)<br>• *Statement of Applicability* (SoA - Klausul 6.1.3 d) | • *Asset Register* (Daftar inventaris aset informasi beserta pemilik aset/*asset owner*)<br>• Kamus ancaman (*Threat Catalog*) dan kerentanan (*Vulnerability Catalog*)<br>• Formulir persetujuan penerimaan risiko (*Risk Acceptance Sign-off*) oleh *Risk Owner* |
| **5. Sasaran & Kompetensi** | • Sasaran Keamanan Informasi (*Information Security Objectives* - Klausul 6.2)<br>• Bukti kompetensi personel terkait keamanan informasi (Klausul 7.2) | • Matriks kebutuhan pelatihan (*Training Needs Analysis*)<br>• Kalender kampanye kesadaran keamanan (*Security Awareness Calendar*) |

---

## 6. *Outcome* (Hasil yang Diharapkan)

Hasil yang diharapkan dari fase persiapan mencakup:

1. **Kejelasan Batasan Tanggung Jawab:** Manajemen dan pemilik proses memiliki pemahaman yang sama tentang sistem yang dilindungi, pemilik risiko (*risk owner*), dan jalur eskalasi keputusan.
2. **Keputusan Keamanan Berbasis Risiko (*Risk-Based Thinking*):** Keputusan pengadaan solusi keamanan didasarkan pada hasil penilaian risiko dan dampaknya terhadap kelangsungan bisnis.
3. **Keselarasan Bisnis dan Kepatuhan:** Kebijakan keamanan informasi selaras dengan tujuan organisasi dan memenuhi regulasi yang berlaku (seperti UU Pelindungan Data Pribadi di Indonesia, UU ITE, atau perjanjian kerahasiaan dengan klien).
4. **Kesiapan Fondasi Operasional:** Terdapat pemahaman bersama terkait klasifikasi informasi, pelaporan insiden, dan pengelolaan dokumen.

Indikator *outcome* merupakan bagian dari pengukuran kinerja ISMS dan ditinjau secara berkala (ISO/IEC, 2016).

---

## 7. Otomasi Proses ISMS Menggunakan *Eramba Community Edition*

Salah satu tantangan dalam mempertahankan ISMS setelah fase persiapan adalah **fragmentasi data**. Ketika *Asset Register*, *Risk Register*, *SoA*, dan jadwal audit dikelola dalam beberapa berkas *spreadsheet* terpisah, ketidakkonsistenan data dan beban administratif dapat meningkat.

Untuk mengatasi hal tersebut, organisasi dapat menggunakan **GRC sumber terbuka** seperti **Eramba Community Edition**. Eramba menggunakan relasi antar data sehingga risiko, kontrol, kebijakan, dan bukti dapat ditautkan (Eramba, 2026a). Catatan teknis untuk menjalankan Eramba di lingkungan sendiri tersedia di [devlog](/devlog/posts/eramba-cloudflare-tunnel).

### Pemetaan Proses ISO/IEC 27001 ke dalam Modul *Eramba Community*

Berikut adalah pemanfaatan modul Eramba untuk tahapan implementasi dan kertas kerja (Eramba, 2026a, 2026b, 2026c, 2026e):

| Proses ISMS (ISO/IEC 27001:2022) | Modul di *Eramba Community* | Fungsi dalam Tata Kelola |
| :--- | :--- | :--- |
| **Inventarisasi Aset & Konteks (Klausul 4 & Annex A 5.9)** | **Business Units**, **Assets**, dan **Third Parties** | Menghubungkan aset informasi ke unit bisnis, pemilik aset (*owner*), dan tingkat kritikalitasnya dalam satu sistem. |
| **Kebijakan & Pengendalian Dokumen (Klausul 5.2 & 7.5)** | **Policy Management** | Menyimpan kebijakan dan SOP dengan kontrol versi, pembuatan catatan peninjauan otomatis (*review records*), serta pelacakan distribusi kebijakan. |
| **Penilaian & Perlakuan Risiko (Klausul 6.1.2 & 6.1.3)** | **Risk Management** | Menghitung skor risiko bawaan (*inherent risk*) dan risiko sisa (*residual risk*) berdasarkan matriks kemungkinan dan dampak, serta menautkannya ke kontrol mitigasi. |
| **Kepatuhan Annex A & *SoA* (Klausul 6.1.3 & Annex A)** | **Compliance Management** & **Internal Controls** | Memetakan 93 kontrol ISO/IEC 27001:2022 ke kontrol internal organisasi, disertai bukti implementasi (*evidence*) dan status kepatuhan untuk menghasilkan draf *SoA*. Draf tetap memerlukan justifikasi dan persetujuan manusia. |
| **Audit Internal (9.2) & bukti Tinjauan Manajemen (9.3)** | **Internal Controls / Audits**, **Compliance Findings**, dan **Projects** | Menjadwalkan pengujian kontrol, mencatat temuan ketidaksesuaian (*non-conformity*), dan memantau tindakan korektif. Keputusan tinjauan manajemen tetap diambil manusia dengan bukti dari Eramba (ISO, 2018a). |
| **Pengecualian & Insiden (Klausul 6.1 & Annex A 5.24)** | **Exception Management** & **Incident Management** | Mencatat deviasi kebijakan yang disetujui manajemen beserta tanggal kedaluwarsanya, serta mendokumentasikan insiden keamanan yang terhubung ke *Risk Register*. |

### Manfaat Penggunaan *Eramba Community*
* **Keterlacakan (*Traceability*):** Saat auditor menanyakan alasan penerapan suatu kontrol, pengelola ISMS dapat menunjukkan relasi **Aset > Risiko > Kontrol Internal > Bukti Audit** dalam satu sistem.
* **Notifikasi dan Akuntabilitas:** Eramba dapat mengirimkan notifikasi surel untuk kejadian tertentu kepada pemilik risiko, pemilik kontrol, atau peninjau. Notifikasi berbasis *Dynamic Status* kustom, REST API, *reporting*, dan *automation* merupakan fitur Enterprise; di Community, tim menggunakan notifikasi dasar dan proses manual (Eramba, 2026d).
* **Biaya Lisensi:** *Community Edition* tidak memerlukan biaya lisensi. Biaya operasional self-hosting—server, pemeliharaan, dan peningkatan versi—tetap ada.

### Batasan *Eramba Community*

Eramba Community mencakup empat dari tujuh use case: Risk Management, Compliance Management, Data Privacy, dan Incident Management. Use case Awareness, Account Reviews, dan Online Assessments, serta fitur seperti notifikasi kustom, REST API, *reporting*, dan *automation*, tersedia di Enterprise (Eramba, 2026d). Otomasi di Community dapat difokuskan pada konsistensi data dan penautan risiko–kontrol–bukti; fitur orkestrasi lanjutan tersedia di Enterprise.

---

## 8. Penutup dan Langkah Selanjutnya

Fase persiapan implementasi ISO/IEC 27001 menetapkan dasar bagi keamanan informasi yang selaras dengan kebutuhan bisnis. Dengan menetapkan *timeline* 12–16 minggu, mengikuti urutan dependensi antarklausul, memisahkan *output* wajib dari dokumen pendukung, serta menggunakan platform seperti **Eramba Community Edition**, organisasi dapat membangun ISMS yang terdokumentasi dan dapat dievaluasi. Bagian berikutnya dari seri ini akan membahas penilaian risiko dan penyusunan SoA, termasuk contoh kriteria risiko, skenario, dan pemetaan kontrol Annex A ke risiko nyata.

Artikel ini adalah panduan praktik, bukan pengganti audit, nasihat hukum, atau penilaian risiko independen. Setiap organisasi perlu menyesuaikan pendekatan dengan konteks, regulasi, dan toleransi risikonya.

---

## Referensi

Calder, A., & Watkins, S. (2024). *IT Governance: An International Guide to Data Security and ISO 27001/ISO 27002* (8th ed.). IT Governance Publishing.

Eramba. (2026a). *Risk Management in Eramba: Implementation Guide*. https://www.eramba.org/learning/courses/79 (diakses 26 November 2026)

Eramba. (2026b). *Compliance Management*. https://www.eramba.org/learning/courses/87 (diakses 26 November 2026)

Eramba. (2026c). *Internal Controls and Audits in Eramba*. https://www.eramba.org/learning/courses/82 (diakses 26 November 2026)

Eramba. (2026d). *GRC software: editions and pricing*. https://www.eramba.org/eramba-software (diakses 26 November 2026)

Eramba. (2026e). *Policy Management and Reviews in Eramba*. https://www.eramba.org/learning/courses/104 (diakses 26 November 2026)

International Organization for Standardization [ISO/IEC]. (2016). *ISO/IEC 27004:2016 — Information technology — Security techniques — Information security management — Monitoring, measurement, analysis and evaluation*. ISO.

International Organization for Standardization [ISO/IEC]. (2017). *ISO/IEC 27003:2017 — Information technology — Security techniques — Information security management systems — Guidance*. ISO.

International Organization for Standardization [ISO]. (2018a). *ISO 19011:2018 — Guidelines for auditing management systems*. ISO.

International Organization for Standardization [ISO]. (2018b). *ISO 31000:2018 — Risk management — Guidelines*. ISO.

International Organization for Standardization [ISO/IEC]. (2022a). *ISO/IEC 27001:2022 — Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. ISO.

International Organization for Standardization [ISO/IEC]. (2022b). *ISO/IEC 27002:2022 — Information security, cybersecurity and privacy protection — Information security controls*. ISO.

International Organization for Standardization [ISO/IEC]. (2022c). *ISO/IEC 27005:2022 — Information security, cybersecurity and privacy protection — Guidance on managing information security risks*. ISO.
