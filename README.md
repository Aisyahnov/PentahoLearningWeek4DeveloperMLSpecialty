# Pentaho Developer — ML Specialty

Repo ini berisi hasil belajar dan artefak praktik modul **Pentaho Developer - ML Specialty**. Alurnya mengikuti satu use case: mendeteksi fraud order dengan Pentaho Data Integration 11, Python `h2o-env`, H2O, MySQL, dan Kafka.

## Ringkasan modul

| Modul | Fokus | Hasil terverifikasi |
| --- | --- | --- |
| 03 AutoML | Pencarian model otomatis dengan H2O | GBM terpilih, AUC `0.9134`, AUCPR `0.3400` |
| 04 Credit Card | Latih GBM, skor 10.000 order, tulis ke MySQL | `validation_auc = 0.9324`, 10.000 baris `transaction_scores` |
| 05 Monitoring and Tuning | Ukur model dan bandingkan threshold | Recall `0.3981` di `0.15` vs `0.2130` di `0.5`; `retrain_needed = 0` di `0.15` |
| 06 Scoring as a Service | Satu service H2O yang terus hidup | 2.000 order di-score, 28 masuk review queue |
| 07 Real-time Scoring | Konsumsi order dari Kafka | 500 pesan, 5 alert, offset `0`–`499`, lag `0` |
| 08 Capstone | Job malam: latih dengan gate, skor, antrean review | AUC `0.8971`, 2.000 order di-score, 29 order di queue |

## Struktur folder

- `00`–`02`: persiapan lingkungan, Python, MySQL, Kafka, dan verifikasi PDI.
- `03`–`07`: workshop bertahap sesuai urutan course.
- `08-capstone-nightly-fraud-screening`: proyek akhir beserta `out/` berisi model dan CSV hasil.
- `_assets`: diagram dan screenshot pendukung materi.

## Menjalankan

Prasyarat: Pentaho Data Integration 11, environment Python `h2o-env`, H2O `3.46.0.11`, MySQL dengan database `fraud`, dan Kafka di `127.0.0.1:9092` untuk modul 07.

1. Clone repo ini.
2. Ganti `CHANGE_ME` pada elemen `<password>` di file `.ktr` dengan password MySQL lokal.
3. Buka job atau transformasi yang diinginkan dari Spoon.
4. Untuk capstone, jalankan:

   ```text
   08-capstone-nightly-fraud-screening/files/solution/jb_nightly_screening.kjb
   ```

## Catatan kredensial

Seluruh password koneksi sengaja diganti dengan placeholder `CHANGE_ME` agar kredensial tidak tersimpan di GitHub. Petunjuk pengisian ada di `02-prerequisite-tasks/guide.md`.

## Catatan

Materi dan dataset berasal dari kursus **Pentaho Developer - ML Specialty**. Repo ini dibuat untuk keperluan belajar dan dokumentasi praktik.
