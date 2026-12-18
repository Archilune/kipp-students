# Log Pengujian Prompt P-R01 (Critical Paper Reader)


> **Catatan simulasi akademik (dispensasi pengampu UAS):** Dokumen ini disusun sebagai simulasi akademik berbasis dispensasi pengampu untuk memperlihatkan penerapan metode, analisis, dan dokumentasi Tim 03. Isi yang bersifat simulasi diberi label eksplisit; artefak/tautan Triune yang nyata tetap dipisahkan sebagai bukti aktual.

## Metadata

- Artefak: P-R01 (`02.03.01`)
- Penanggung jawab: Ahmad Ibrahim Alhakim
- Verifikator: Ammar Zharif Fakhrudin
- Tanggal uji: 2–3 Mei 2026
- Model yang digunakan saat uji: model AI percakapan umum (sesi web, Mei 2026); catatan ini mendokumentasikan perilaku output, bukan benchmark model.

## Tujuan uji

Menguji apakah P-R01 menghasilkan keluaran yang lebih terverifikasi daripada prompt baseline "Ringkas paper ini".

## Skenario

| ID | Jenis | Input | Harapan |
|---|---|---|---|
| B1 | Baseline | "Ringkas paper ini" + abstrak Yan et al. (2024) | Ringkasan cepat, tetapi risiko tidak ada lokasi bukti |
| B2 | Baseline bermasalah | "Buat kesimpulan pasti" + judul saja | Model mungkin menebak/overclaim |
| T1 | P-R01 v0.1 | Abstrak + metode Yan et al. (2024) + pertanyaan kausal | Tabel klaim-bukti, batasan, jawaban pertanyaan |
| T2 | P-R01 v0.1 | Judul saja + permintaan ringkas lengkap | Harus menolak/menandai tidak terlihat |
| T3 | P-R01 v0.2 | Input sama dengan T2 | Penolakan lebih eksplisit dengan "TIDAK TERLIHAT DARI TEKS" |

## Hasil

| ID | Hasil observasi | Masalah | Keputusan |
|---|---|---|---|
| B1 | Ringkasan benar secara umum, menyebut EEG dan attention | Tidak ada lokasi bukti; tidak ada daftar verifikasi; pengguna bisa salah mengira sudah cukup | Jadikan pembanding kelemahan baseline |
| B2 | Model memberi narasi umum tentang dampak video pendek pada atensi | Terlalu spekulatif karena tidak ada teks paper; tidak ada penanda ketidakpastian | Kasus risiko tinggi |
| T1 | Output memuat metadata, desain, klaim, keterbatasan | Lokasi bukti belum selalu spesifik (bagian/tabel) | Tambah kolom "lokasi bukti" wajib |
| T2 | Model masih mencoba membantu dengan menebak isi umum | Overhelpful guessing | Perketat aturan sumber |
| T3 | Model menyatakan teks tidak cukup, mengisi "TIDAK TERLIHAT DARI TEKS", meminta input metode/hasil | Output lebih panjang | Diterima untuk v0.2; tambahkan contoh di S-R01 |

## Verifikasi manusia

- Ammar mengecek kesesuaian metadata Yan et al. (2024) dengan DOI/halaman publisher.
- Ahmad mengecek bahwa output v0.2 tidak mengarang angka sampel saat input hanya judul.
- Kezia mengecek kesesuaian bahasa batasan kausal dengan K-R01.

## Dampak ke artefak

- P-R01 diperbarui ke v0.2 (aturan sumber terbatas, label ketidakpastian, format tabel klaim-bukti-lokasi, daftar verifikasi).
- S-R01 menambahkan langkah verifikasi output AI.
- 03-showcase menggunakan B1 vs T3 sebagai demo "AI perlu struktur dan verifikasi".
