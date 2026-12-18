# Catatan Uji Pengguna — Tim 03


> **Catatan simulasi akademik (dispensasi pengampu UAS):** Dokumen ini disusun sebagai simulasi akademik berbasis dispensasi pengampu untuk memperlihatkan penerapan metode, analisis, dan dokumentasi Tim 03. Isi yang bersifat simulasi diberi label eksplisit; artefak/tautan Triune yang nyata tetap dipisahkan sebagai bukti aktual.

## Ringkasan

- Tanggal uji: 4 Mei 2026
- Artefak yang diuji: K-R01, S-R01, P-R01
- Metode: moderated usability test (tugas terarah + think-aloud + wawancara singkat)
- Pelaksana: Putu Nasya Adfarizka Winarta (fasilitator), Kezia Josephine Manik (pencatat), Ahmad Ibrahim Alhakim (observer teknis prompt)

## Peserta

| Kode | Profil | Alasan dipilih | Kode akses |
|---|---|---|---|
| U-T1 | Mahasiswa S1 semester 4, jurusan non-komputer, sedang menyiapkan tugas esai literatur | Mewakili pengguna pemula yang butuh panduan struktur paper | U-T1-04MEI |
| U-T2 | Asisten tutor sebaya untuk mata kuliah menulis akademik | Mewakili pengguna yang akan mengajarkan ulang artefak ke orang lain | U-T2-04MEI |

## Skenario uji

### Tugas A (K-R01 + S-R01) — 20 menit

1. Baca K-R01 bagian "Konsep inti" dan "Contoh penerapan".
2. Gunakan S-R01 untuk membaca paper Xie et al. (2023).
3. Tulis ringkasan 5–7 kalimat dan sebutkan satu keterbatasan studi.

### Tugas B (P-R01) — 15 menit

1. Gunakan prompt P-R01 dengan input abstrak + metode paper.
2. Periksa apakah output AI menyebut klaim, bukti, dan batasan.
3. Tandai satu bagian output yang perlu diverifikasi.

## Hasil

| Peserta | Tugas A | Tugas B | Temuan utama | Perbaikan |
|---|---|---|---|---|
| U-T1 | Berhasil menyelesaikan 18 menit; ringkasan awal masih menulis "membuktikan" | Berhasil; dapat menemukan bagian "keterbatasan" di output | Istilah "cross-sectional" dan "operasionalisasi variabel" belum dipahami; contoh ringkasan final kurang terlihat | Tambah glosarium singkat di K-R01; tambah contoh ringkasan final di S-R01; ubah kalimat contoh agar menekankan asosiasi |
| U-T2 | Berhasil 16 menit; ringkasan sudah menyebut metode dan batasan | Berhasil; menguji juga input judul saja | Ingin format checklist verifikasi yang bisa dicetak; saat input minim, AI versi awal masih menebak | Tambah checklist verifikasi di S-R01; perbaiki P-R01 v0.1 menjadi v0.2 dengan aturan "TIDAK TERLIHAT DARI TEKS" |

## Kutipan/parafrase observasi

- U-T1: "Aku kira abstrak cukup, ternyata bagian metode ngaruh buat tahu kesimpulannya boleh sejauh mana."
- U-T2: "Prompt-nya bagus kalau maksa lokasi bukti. Kalau cuma disuruh ringkas, AI-nya halus tapi nggak bisa diaudit."

## Metrik sederhana

| Metrik | U-T1 | U-T2 |
|---|---:|---:|
| Tugas A selesai | Ya | Ya |
| Tugas B selesai | Ya | Ya |
| Kesalahan klaim kausal pada draf awal | 1 | 0 |
| Kesalahan klaim kausal setelah revisi | 0 | 0 |
| Butuh bantuan fasilitator | 2 kali | 1 kali |
| Skor kejelasan (1-5) | 4 | 5 |

## Keputusan revisi

1. K-R01: tambah penjelasan cross-sectional/longitudinal/eksperimen dalam bahasa sederhana.
2. S-R01: tambah contoh ringkasan final dan checklist verifikasi.
3. P-R01: tambah aturan sumber-terbatas dan label `TIDAK TERLIHAT DARI TEKS`.
4. C-R01: pertahankan pemisahan "asosiasi" vs "hubungan temporal" vs "eksperimen paparan singkat".
