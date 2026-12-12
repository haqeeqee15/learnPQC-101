# 1.1 Post-Quantum Cryptography 101 Crash Course

> **Bab 1. Presentation & Video** · SOCRadar University · 1 CPE · deck 30 slide + 5 video (~35 menit) · pemateri: Harun Şeker (Technical Account Manager / Academic Director, SOCRadar University) & Michael Pattison (Sr. Solution Engineer, SOCRadar)

> ⚠️ **Status sumber:** catatan ini masih dibangun dari **deck slide** (30 halaman). Narasi video belum ditonton; poin yang cuma dijelaskan lisan di video akan ditambahkan per lesson.

## Daftar Lesson
| # | Lesson | Durasi | Slide | Inti |
|---|---|---|---|---|
| 1 | [Introduction and Agenda](#lesson-1) | 2:24 | 1–4 | 5 objective, 3 pertanyaan: what / affect / do |
| 2 | [Part 1 – What Is It](#lesson-2) | 6:57 | 5–8 | Shor matiin RSA/ECC, AES aman; ML-KEM/ML-DSA/SLH-DSA; hybrid X25519MLKEM768 |
| 3 | [Part 2 – How Does It Affect Us](#lesson-3) | 11:37 | 9–17 | Harvest now decrypt later, Mosca X+Y>Z, data SOCRadar, deadline regulasi |
| 4 | [Part 3 – What Should We Do](#lesson-4) | 10:43 | 18–25 | KEX dulu baru sertifikat, 3 bucket MED/LOW/INFO, exposure score, rencana 30/90/365 |
| 5 | [Knowledge Check and Wrap-Up](#lesson-5) | 3:12 | 26–29 | 5 soal latihan + 5 takeaways |

## Ringkasan Satu Kalimat
> Quantum computer belum bisa ngebobol apa-apa hari ini, tapi trafik yang **direkam sekarang** bisa dibuka nanti lewat key exchange klasiknya, jadi **key exchange pindah ke hybrid (X25519MLKEM768) duluan**, sertifikat menyusul, dan kelemahan "biasa" (TLS 1.0/1.1, SHA-1, RSA-1024, sertifikat expired) dibereskan sekarang juga.

---

<a id="lesson-1"></a>

## Lesson 1 — Introduction and Agenda
> **Sumber:** SOCRadar University → PQC 101 → Section 1 → Introduction and Agenda
> **Tipe:** Video 2:24 (sumber catatan: slide 1–4)

### Learning Objectives
| # | Setelah course, lo bisa… |
|---|---|
| 1 | Jelasin *harvest now, decrypt later* dan kenapa PQC urgent **sebelum** quantum computer ada |
| 2 | Sebut standar baru: **ML-KEM, ML-DSA, SLH-DSA**, dan hybrid group **X25519MLKEM768** |
| 3 | Pisahin **"fix now"** (kelemahan hari ini) vs **"plan"** (kerja transisi) |
| 4 | Baca readiness assessment, termasuk **exposure score 0–100** dan apa yang diukur tiap komponennya |
| 5 | Susun rencana **30/90/365 hari** yang dipetakan ke deadline AS, EU, UK, dan NIST |

Kredit: **1 CPE** (dihitung 50 menit), ditutup knowledge check 5 soal.

### Agenda
| Part | Pertanyaan | Topik | Pemateri | Menit |
|---|---|---|---|---|
| 1 | What is it? | Istilah, apa yang dibobol quantum, standar baru, hybrid KEX | Harun | 10 |
| 2 | How does it affect us? | Harvest now decrypt later, deadline, Desember 2026 | Harun, Michael | 13 |
| 3 | What should we do? | Ukur, live demo, perbaiki, rencana 30/90/365 | Michael | 17 |
| – | Penutup | Knowledge check, takeaways, referensi | Berdua | 4 |

### Seluruh course dalam 3 jawaban
![Course in three answers](img/slide04_course-in-three-answers.jpg)

| Pertanyaan | Jawaban singkat |
|---|---|
| Apa itu? | **Matematika baru untuk tugas yang sama.** Algoritma public-key baru yang jalan di komputer biasa tapi tahan serangan quantum. |
| Dampaknya? | **Gembok hari ini punya tanggal kedaluwarsa.** RSA dan ECC ngelindungin hampir semua login, API, dan email. Trafik yang direkam sekarang sudah berisiko. |
| Harus ngapain? | **Inventory, fix, switch.** Temukan kripto lo, perbaiki titik lemah hari ini, aktifkan hybrid KEX di channel penting, rencanakan sisanya sebelum 2030. |

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Part 1: What Is It
> **Sumber:** SOCRadar University → PQC 101 → Section 1 → Part 1 – What Is It
> **Tipe:** Video 6:57 (sumber catatan: slide 5–8)

### Enam istilah kunci
![Six key terms](img/slide05_six-key-terms.jpg)

| Istilah | Artinya |
|---|---|
| **Public-key cryptography** | Sepasang kunci (publik + privat). Dipakai buat **menyepakati kunci** dan **menandatangani**. Contoh: RSA, ECC. |
| **Symmetric encryption** | Satu kunci rahasia bersama buat enkripsi/dekripsi datanya. Standarnya AES. |
| **Key exchange** | Cara dua pihak sepakat kunci bersama di awal koneksi TLS/SSH. **Tahap paling penting di course ini.** |
| **Quantum computer** | Mesin berbasis qubit. Kalau skalanya cukup, matematika di balik RSA/ECC bisa dipecahkan dalam hitungan jam. |
| **CRQC / Q-Day** | *Cryptographically Relevant Quantum Computer*: quantum computer yang cukup besar buat ngebobol public-key crypto. Q-Day = hari mesin itu ada. |
| **Post-quantum cryptography** | Algoritma baru yang jalan di **komputer biasa** dan tahan serangan quantum. **Bukan hardware quantum.** |

> 🎯 *Jebakan klasik:* PQC ≠ quantum cryptography/QKD. PQC itu **software** di komputer biasa.

### Apa yang dibobol quantum computer
![What quantum breaks](img/slide06_what-quantum-breaks.jpg)

| Algoritma | Fungsinya | Dampak quantum | Tindakan |
|---|---|---|---|
| RSA (ukuran berapa pun) | KEX, signature, sertifikat | **Bobol** (Shor) | Ganti |
| ECDH, X25519 | KEX TLS & SSH | **Bobol** (Shor) | **Hybrid sekarang** |
| ECDSA, Ed25519 | Signature, sertifikat | **Bobol** (Shor) | Ganti nanti |
| AES-256 | Enkripsi data | Grover: paling banter percepatan akar kuadrat | Tetap |
| SHA-256/384 | Hashing, integritas | Dampak kecil | Tetap |

**Inti slide ("public keys fall, symmetric bends"):** AES-256 sendiri aman. Masalahnya, **kunci AES biasanya dikirim lewat public-key exchange**. Kalau kunci itu bisa direcover, AES sekuat apa pun nggak nolong.

### Standar baru NIST (Agustus 2024)
![NIST FIPS 203/204/205](img/slide07_nist-standards-fips-203-204-205.jpg)

| FIPS | Nama | Basis | Fungsi | Catatan |
|---|---|---|---|---|
| **203** | **ML-KEM** | CRYSTALS-Kyber | **Key encapsulation** → ngelindungin key exchange | **Ini yang pindah duluan** |
| **204** | **ML-DSA** | CRYSTALS-Dilithium | **Digital signature** | Pengganti utama RSA/ECDSA signature |
| **205** | **SLH-DSA** | SPHINCS+ | Signature **berbasis hash** | Lebih lambat & besar, cadangan konservatif |

- **ML = Module Lattice**, masalah matematika yang jadi fondasi skemanya.
- Lagi disiapin: **HQC** (KEM cadangan) dan **FN-DSA** (signature ringkas, basis Falcon).

> 🎯 *Pasangan yang gampang ketuker:* **KEM** = tukar kunci (203). **DSA** = tanda tangan (204, 205). Cuma ada **satu** standar KEM di trio ini.

### Hybrid key exchange: "belt and suspenders"
![Hybrid X25519MLKEM768](img/slide08_hybrid-x25519mlkem768.jpg)

`X25519` (klasik, ECC, sudah terbukti) **+** `ML-KEM-768` (PQ, FIPS 203) **=** group TLS 1.3 **`X25519MLKEM768`**. Penyerang harus ngebobol **keduanya** buat baca sesi.

| Komponen | Status dukungan |
|---|---|
| Browser | Sudah menawarkan secara default |
| OpenSSL 3.5+ | Default, nginx & Apache ikut kebawa |
| OpenSSH 10+ | Prefer `mlkem768x25519` untuk SSH |

### Catatan Senior Engineer (di luar materi video)
- **Kenapa hybrid, bukan langsung PQ murni?** ML-KEM masih "muda". Kalau besok ditemukan celah di lattice, X25519 masih jadi pengaman. Kalau quantum datang, ML-KEM yang jadi pengaman. Ini manajemen risiko, bukan sekadar latah teknologi.
- **Harga yang dibayar:** key share ML-KEM-768 ~1,1 KB vs 32 byte X25519, jadi ClientHello jauh lebih gede dan bisa lewat batas satu paket. Middlebox/IPS/WAF lama yang parsing TLS secara naif bisa **drop atau reset handshake**. Di bank, ini skenario nyata yang harus dites sebelum PQ diaktifkan di depan perimeter.
- **Dari sisi SOC:** TLS inspection/SSL decryption di proxy atau NGFW yang belum support ML-KEM bakal maksa downgrade ke klasik, atau malah bikin koneksi gagal. Kalau lo lihat lonjakan *TLS handshake failure* setelah browser update, ini salah satu tersangkanya.
- **Grover vs AES-128:** slide bilang AES "Keep". Konsensus praktisnya AES-128 juga belum perlu panik, tapi kebijakan banyak lembaga (mis. CNSA 2.0 NSA) sudah minta AES-256. Untuk lingkungan teregulasi, default-kan AES-256.

### Cek Pemahaman
1. Kenapa AES-256 dibilang "aman" tapi data terenkripsi AES-256 masih bisa kebongkar oleh quantum computer?
2. Standar mana yang ngelindungin *key exchange*, dan dua standar lainnya ngelindungin apa?
3. Dalam `X25519MLKEM768`, apa yang terjadi kalau ML-KEM ternyata punya celah matematis?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-3"></a>

## Lesson 3 — Part 2: How Does It Affect Us
> **Sumber:** SOCRadar University → PQC 101 → Section 1 → Part 2 – How Does It Affect Us
> **Tipe:** Video 11:37 (sumber catatan: slide 9–17)

### Harvest now, decrypt later (HNDL)
![Harvest now, decrypt later](img/slide10_harvest-now-decrypt-later.jpg)

**"Pembobolannya di masa depan, perekamannya terjadi sekarang."**

| Tahap | Apa yang terjadi |
|---|---|
| **Hari ini** | User konek: login, API, email, VPN lewat TLS/SSH |
| **Direkam** | Siapa pun di jalur jaringan menyimpan sesi terenkripsi (storage murah) |
| **Nanti** | Quantum computer merecover session key dari **key exchange yang terekam** |

**Kuncinya ada di key exchange.** Handshake klasik → sesi bisa dibuka nanti. Handshake **hybrid PQ** → nggak bisa.

### Mosca's inequality: X + Y > Z = sudah telat
![Mosca's inequality](img/slide11_mosca-inequality.jpg)

| Variabel | Arti |
|---|---|
| **X** – Shelf life | Berapa tahun data harus tetap rahasia |
| **Y** – Migration time | Berapa tahun waktu migrasi ke PQC |
| **Z** – Time to threat | Berapa tahun sampai CRQC ada |

Contoh slide: data rahasia 10 tahun + migrasi 5 tahun → butuh Z > 15 tahun. **Nggak ada pihak kredibel yang berani menjamin itu.**

### Empat salah kaprah
![Four misconceptions](img/slide12_four-misconceptions.jpg)

| Yang sering didengar | Faktanya |
|---|---|
| "Quantum computer sudah bisa baca trafik kita." | **Tidak.** Pernyataan bersama ONCD/NSA/CISA (2 Des 2026): bukan ancaman langsung & meluas. Risikonya trafik yang direkam lalu dibaca nanti. |
| "Rotasi semua key RSA-2048 sekarang." | Belum ada serangan publik yang menuntut itu. **Pensiunkan RSA-1024** dan key lemah lain, sisanya direncanakan. |
| "Kita pakai AES-256, aman." | Hanya seaman key exchange yang mengantarkan kunci AES-nya. |
| "Kita butuh sertifikat PQ." | CA publik **belum menerbitkannya**. Key exchange pindah duluan. |

### Celahnya: client sudah pindah, server belum
![Client vs server gap](img/slide13_client-vs-server-gap.jpg)

- **73%** trafik manusia ke Cloudflare sudah PQ (Cloudflare, Des 2026). Browser sudah beres.
- **<15%** server di cloud pakai OpenSSL ≥3.5 (Wiz, Mei 2026).
- Koneksi baru jadi PQ kalau **kedua ujung** mendukung. Sisa pekerjaan ada di sisi kita: server, load balancer, appliance.

### Data pengukuran SOCRadar
![SOCRadar measured stats](img/slide14_socradar-measured-stats.jpg)

Sampel: **120.020 layanan di 821 organisasi**, 4–6 Des 2026 (assessment eksternal SOCRadar).

| Angka | Arti |
|---|---|
| 34% | KEX yang sudah PQ, kebanyakan di **edge CDN** |
| 68% | Organisasi masih menerima **TLS 1.0/1.1** di ≥1 layanan |
| 48% | Organisasi punya ≥1 **sertifikat expired** |
| 96% | Temuan paling umum: **static RSA key exchange** masih diterima |

![Findings by prevalence](img/slide15_findings-by-prevalence.jpg)

| Temuan | Severity | % organisasi |
|---|---|---|
| Static RSA key exchange diterima | LOW | 96% |
| TLS 1.3 tidak didukung | LOW | 86% |
| Channel penting tanpa PQ KEX | INFO | 70% |
| TLS 1.0/1.1 diterima | **MED** | 68% |
| Sertifikat tidak cocok dengan nama host | LOW | 65% |
| Sertifikat expired | **MED** | 48% |
| Key DNSSEC/DKIM RSA-1024 | LOW | 7% |
| Sertifikat ditandatangani SHA-1 | **MED** | 6% |
| Group PQ draft yang usang | LOW | 3% |
| Key RSA ≤1024 | **MED** | 3% |

> 🎯 Pola severity-nya: **MED = lemah hari ini** (tanpa bawa-bawa quantum). **LOW = penghalang migrasi**. **INFO = kerja transisi PQ**. Ini dipakai lagi di Part 3.

### Timeline regulasi
![Regulatory timeline](img/slide16_regulatory-timeline.jpg)

| Kapan | Siapa | Apa |
|---|---|---|
| Agu 2024 | NIST | FIPS 203/204/205 terbit |
| Jun 2026 | AS | **EO 14412**: sistem federal bernilai tinggi pakai PQ key establishment paling lambat akhir 2030, autentikasi akhir 2031 |
| Akhir 2026 | EU | Roadmap terkoordinasi: semua negara anggota mulai transisi |
| 2028 | UK | NCSC: discovery selesai + rencana migrasi siap |
| 2030 | EU & NIST | Use case high-risk EU pakai PQC. NIST IR 8547 (draft): algoritma rentan quantum **deprecated** |
| 2031 | UK | NCSC: migrasi prioritas tertinggi selesai |
| 2035 | NIST, UK, EU | Algoritma public-key rentan quantum **disallowed**, migrasi tuntas |

> 🎯 Bedakan **deprecated (2030)** vs **disallowed (2035)** di NIST IR 8547.

### Apa yang berubah di Desember 2026
![December 2026 events](img/slide17_december-2026-events.jpg)

| Tanggal | Kejadian |
|---|---|
| Akhir Nov | Klaim di medsos "RSA-2048 sudah dibobol", **tanpa bukti** |
| 1 Des | Cloudflare & UK NCSC: riset lattice baru **tidak mengancam** standar PQ yang sudah dipakai |
| 2 Des | NSA mendorong migrasi lebih cepat. ONCD/NSA/CISA: **bukan ancaman langsung & meluas** |
| 3 Des | Cloudflare memajukan target full-PQ dari 2029 ke **2027** |

Pesannya: **urgensi naik, matematikanya belum bobol. Bergerak lebih cepat, jangan panik.**

### Catatan Senior Engineer (di luar materi video)
- **Mosca untuk bank di Indonesia:** retensi dokumen perusahaan di UU 8/1997 itu 10 tahun, dan data nasabah (KYC, rekening, kredit) sering harus rahasia jauh lebih lama. Ditambah migrasi core banking/HSM/vendor yang realistisnya 5–7 tahun, X+Y gampang tembus 15+. Pakai argumen ini kalau harus meyakinkan manajemen.
- **Data SOCRadar = data vendor.** Sampelnya 821 organisasi, dan slide nggak menjelaskan cara memilihnya (pelanggan? scan acak?). Angkanya bagus buat gambaran arah, tapi **jangan dikutip di laporan ke regulator seolah-olah statistik industri yang netral**.
- **Static RSA key exchange (96%)** artinya server masih menerima cipher suite `TLS_RSA_WITH_*`, yang **nggak punya forward secrecy**. Ini sudah jadi masalah sejak dulu, nggak perlu nunggu quantum: kalau private key server bocor, semua trafik lama yang terekam bisa dibuka. Severity LOW di sini menurut gw terlalu lunak untuk lingkungan bank.
- **Regulasi lokal:** slide cuma bahas AS/EU/UK. Setahu gw belum ada deadline PQC spesifik dari OJK atau BSSN (perlu dicek ulang). Tapi POJK manajemen risiko TI bank sudah mewajibkan kriptografi yang memadai, dan auditor mulai merujuk NIST. Bank yang punya korespondensi atau vendor dari AS/EU bakal kena efek rantai pasok dari EO 14412.
- **Sudut SOC:** klaim "RSA-2048 sudah dibobol" di medsos adalah pola disinformasi yang bakal makin sering. Di advisory CTI, pisahkan **klaim** vs **bukti terverifikasi**, seperti yang dilakukan slide 17.

### Cek Pemahaman
1. Data kredit nasabah wajib rahasia 15 tahun, migrasi diperkirakan 6 tahun. Pakai Mosca: berapa tahun Z minimal supaya kita "nggak telat"? Realistis nggak?
2. Kenapa 73% trafik ke Cloudflare sudah PQ, tapi koneksi ke server origin perusahaan kebanyakan masih klasik?
3. "Static RSA key exchange" masuk severity apa di data SOCRadar, dan kenapa itu masalah bahkan tanpa quantum?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-4"></a>

## Lesson 4 — Part 3: What Should We Do
> **Sumber:** SOCRadar University → PQC 101 → Section 1 → Part 3 – What Should We Do
> **Tipe:** Video 10:43 (sumber catatan: slide 18–25)

### Key exchange sekarang, sertifikat menyusul
![Key exchange first](img/slide18_key-exchange-first.jpg)

| | **Pindah sekarang: Key exchange** | **Pindah berikutnya: Sertifikat & signature** |
|---|---|---|
| Kenapa | Trafik terekam cuma berisiko **lewat KEX** → ini fix untuk HNDL | Signature cuma perlu tahan pemalsuan **selama masih dipakai**, nggak bisa "dipanen lalu dibobol nanti" dengan cara yang sama |
| Caranya | Aktifkan TLS 1.3, lalu X25519MLKEM768 (biasanya upgrade software/setting) | CA publik belum menerbitkan sertifikat PQ. Cloudflare merencanakannya mulai **Q1 2027** |

**Siapkan dari sekarang:** semua sertifikat publik pakai **perpanjangan otomatis** (ACME dsb.), supaya nanti pindah ke sertifikat PQ cukup ganti setting, bukan jadi proyek.

### Mengukur kesiapan: mulai dari yang terlihat dari luar
![Outside check visibility](img/slide19_outside-check-visibility.jpg)

| ✅ Terlihat dari luar | ❌ Tidak terlihat |
|---|---|
| Versi TLS & cipher suite yang diterima | Trafik internal & VPN site-to-site |
| Group KEX yang dipilih server | Leg CDN → origin di balik edge |
| Key, signature, expiry sertifikat | IKEv2, OpenVPN, HTTP/3 (QUIC) |
| KEX SSH & STARTTLS mail | PKI internal, code signing, firmware, HSM |
| Ukuran key DNSSEC & DKIM | Kripto di dalam aplikasi & data at rest |
| Edge CDN (dipisah dari origin) | Yang tidak merespons → **unknown, bukan clean** |

Caranya: koneksi biasa seperti browser/mail server. Tawarkan PQ dulu, lalu opsi yang lebih lama satu per satu, catat pilihan server. **Tanpa exploit, tanpa login.**

### Tiga ember, tiga timeline
![Three buckets](img/slide20_three-buckets.jpg)

| Ember | Isi | Timeline |
|---|---|---|
| **MED – Fix now, quantum aside** | TLS 1.0/1.1, sertifikat expired, sertifikat SHA-1, RSA ≤1024 | **Minggu.** Auditor sudah menandai ini hari ini |
| **LOW – Tidy up, clear the path** | Static RSA KEX, tanpa TLS 1.3, sertifikat salah nama, key DNSSEC/DKIM lemah | **Kuartal depan.** Ini menghambat/melemahkan migrasi |
| **INFO – Plan the migration** | Channel bernilai tinggi dulu (login, API, mail, portal) → produksi lain → test/dev | **12 bulan.** KEX klasik bukan cacat hari ini |

### Exposure score 0–100 (makin rendah makin bagus)
![Exposure score weights](img/slide21_exposure-score-weights.jpg)

| Komponen | Mengukur | Bobot |
|---|---|---|
| Harvest-now exposure | Channel penting tanpa PQ KEX | **30%** |
| Current crypto hygiene | Temuan MED dihitung penuh, LOW setengah | 25% |
| Trust-anchor readiness | Sertifikat yang masih diperpanjang manual | 15% |
| Crypto agility | Layanan yang harus dapat TLS 1.3 dulu | 15% |
| Third-party & CDN | Layanan yang diterminasi provider tapi masih klasik | 15% |

### Live demo: SOCRadar Post-Quantum Readiness Checker
1. Buka checker (gratis, tanpa akun/instal): `socradar.io/free-tools/post-quantum-readiness-checker`
2. Masukkan domain **milik sendiri**
3. Checker menemukan layanan web, mail, VPN, SSH lewat DNS, **Certificate Transparency log**, dan data scan
4. Baca ringkasan: skor, temuan, edge CDN dipisah dari origin
5. Laporan PDF lengkap dikirim ke email **di domain yang discan**

Status: **Beta**. RSA/ECC diperlakukan sebagai *transition risk*, bukan vulnerability.

### Cek sendiri pakai OpenSSL 3.5
![OpenSSL check commands](img/slide23_openssl-check-commands.jpg)

```bash
# Sudah post-quantum?
openssl s_client -connect host:443 -groups X25519MLKEM768:X25519
# Dukung TLS 1.3?
openssl s_client -connect host:443 -tls1_3
# TLS 1.1 masih nyala?
openssl s_client -connect host:443 -tls1_1 -cipher 'DEFAULT:@SECLEVEL=0'
# SSH hybrid?
ssh -vv host 2>&1 | grep 'kex: algorithm'
```
- `Negotiated TLS1.3 group: X25519MLKEM768` → **PQ**. Group lain → klasik.
- SSH: cari `mlkem768x25519` atau `sntrup761x25519`.
- Tambah `-servername host` untuk virtual host, `-starttls smtp|imap|pop3|ftp` untuk mail/file transfer.

### Mengaktifkan: perbaiki di titik TLS berakhir
![Enable hybrid config](img/slide24_enable-hybrid-config.jpg)

```nginx
# nginx + OpenSSL 3.5+ (hanya perlu kalau lo set daftar sendiri)
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1;
```
```apache
# Apache
SSLOpenSSLConfCmd Groups X25519MLKEM768:X25519:prime256v1
```
- **OpenSSH 10+:** default aktif. Hapus baris `KexAlgorithms` yang tidak menyertakannya.

| Titik terminasi | Tindakan |
|---|---|
| CDN / cloud LB | Biasanya cukup setting: aktifkan PQ TLS atau pilih security policy PQ |
| LB / WAF appliance | Butuh rilis terbaru, sering **off by default** |
| SaaS (CNAME ke vendor) | Kripto mereka → minta **PQ roadmap** vendor |

### Rencana 30 / 90 / 365 hari
![Plan 30/90/365](img/slide25_plan-30-90-365.jpg)

| Hari | Tema | Aksi |
|---|---|---|
| **30** | Lihat & tambal celah hari ini | Inventaris kripto internet-facing · matikan TLS 1.0/1.1 · ganti key RSA-1024 & sertifikat SHA-1, perpanjang yang expired · tunjuk **satu migration owner** |
| **90** | Lindungi yang paling penting | Ranking sistem berdasarkan lama data harus rahasia · aktifkan X25519MLKEM768 di channel bernilai tinggi · buang cipher static RSA · minta PQ roadmap CDN/cloud/vendor |
| **365** | Jadikan default | TLS 1.3 di mana-mana lalu hybrid di seluruh produksi · wajibkan ML-KEM & ML-DSA di pengadaan baru · otomasi perpanjangan sertifikat · perluas inventaris ke dalam: VPN, code signing, firmware, HSM |

### Catatan Senior Engineer (di luar materi video)
- **Slide 19 adalah slide paling jujur di deck ini.** Scan eksternal cuma lihat "kulit". Di bank, kripto yang paling kritis justru yang **nggak kelihatan dari luar**: HSM untuk PIN/kartu (yang masih banyak 3DES/RSA), link H2H ke switching/BI-FAST/SKN, VPN ke kantor cabang, message signing core banking. Skor 0–100 yang bagus **bukan** bukti siap PQ.
- **Exposure score itu metodologi SOCRadar sendiri**, bukan standar industri. Bobot 30/25/15/15/15 itu pilihan vendor. Kalau mau, pakai sebagai alat bantu, tapi jangan dilaporkan sebagai KPI resmi.
- **Free checker = lead-gen.** Laporan PDF-nya dikirim ke email di domain yang discan, itu kontrol supaya nggak dipakai scan domain orang, sekaligus jalur sales. Satu hal penting: **jangan scan domain kantor tanpa izin tertulis**, meskipun "cuma koneksi biasa". Di bank, aktivitas scanning tanpa change request bisa jadi temuan audit, bahkan insiden.
- **Use case deteksi untuk SOC:** di ArcSight/Splunk, bikin report/rule dari log proxy/NGFW/LB:
  - Koneksi yang masih negosiasi **TLS 1.0/1.1** atau cipher `TLS_RSA_*`, ke aset internal dan ke pihak ketiga (ini MED versi lo)
  - **Distribusi group TLS** (kalau field-nya ada), supaya bisa lihat progres adopsi X25519MLKEM768 dari waktu ke waktu
  - Sertifikat expired atau yang akan expired dalam 30 hari di aset publik
- **Crypto agility > algoritma.** Pelajaran terbesar dari SHA-1 dan TLS 1.0: yang bikin lambat bukan algoritmanya, tapi hardcode di aplikasi dan appliance yang nggak bisa diupdate. Masukkan klausul **CBOM (Cryptographic Bill of Materials)** dan PQ roadmap ke kontrak vendor dari sekarang.

### Cek Pemahaman
1. Kenapa sertifikat/signature boleh pindah **setelah** key exchange? Apa bedanya ancaman ke signature vs ke KEX?
2. Kategorikan ke ember MED/LOW/INFO: sertifikat SHA-1 · server tanpa TLS 1.3 · portal internet banking dengan KEX X25519 saja.
3. Kenapa domain dengan exposure score rendah belum tentu bank-nya siap PQ? Sebutkan 3 area yang tidak terlihat.

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-5"></a>

## Lesson 5 — Knowledge Check and Wrap-Up
> **Sumber:** SOCRadar University → PQC 101 → Section 1 → Knowledge Check and Wrap-Up
> **Tipe:** Video 3:12 (sumber catatan: slide 26–29)

### Knowledge check (slide 26)
5 soal pilihan ganda tentang: (1) arti *harvest now, decrypt later*, (2) standar NIST yang ngelindungin key exchange, (3) group TLS 1.3 yang bikin handshake jadi hybrid PQ, (4) temuan mana yang masuk "fix now", (5) kenapa sertifikat pindah setelah key exchange.

> Kunci jawabannya ada di slide 27, tapi **sengaja tidak disalin ke repo ini**. Kerjakan dulu dari ingatan, baru cocokkan dengan slide.

### Lima takeaways
![Takeaways](img/slide28_takeaways.jpg)

1. Pembobolannya di masa depan, **perekamannya terjadi sekarang**.
2. Belum ada yang bobol hari ini. **Bergerak lebih cepat, jangan panik.**
3. Key exchange dulu: **TLS 1.3, lalu X25519MLKEM768**.
4. Perbaiki kelemahan hari ini: **TLS 1.0/1.1, SHA-1, RSA-1024, sertifikat expired**.
5. Mulai dari yang terlihat: **jalankan checker gratis minggu ini**.

### Referensi (slide 29)
- NIST FIPS 203, 204, 205 (Agustus 2024)
- NIST IR 8547 (draft): *Transition to Post-Quantum Cryptography Standards*
- Executive Order 14412, *Securing the Nation Against Advanced Cryptographic Attacks* (22 Juni 2026)
- Pernyataan bersama ONCD, NSA, CISA (2 Des 2026)
- SOCRadar blog: NSA Post-Quantum Cryptography Warning (3 Des 2026)
- Cloudflare: Project Quantum Leap (3 Des 2026)
- Wiz: State of Post-Quantum Cryptography (Mei 2026)
- UK NCSC: Timelines for migration to PQC · EU PQC roadmap
- RFC 8996: Deprecating TLS 1.0 and TLS 1.1

[⬆ Kembali ke daftar lesson](#daftar-lesson)
