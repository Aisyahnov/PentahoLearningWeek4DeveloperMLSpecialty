# Capstone: Nightly Fraud Screening

## Jalankan

Buka `jb_nightly_screening.kjb` di Spoon lalu jalankan. Job melatih model dari `../history.csv`, menghentikan alur jika validation AUC di bawah 0.85, lalu menilai `../new_orders.csv` hanya jika training lulus.

Kedua transformasi memakai `${PYTHON_EXE}`. Buka PDI dengan `Spoon.bat` dari instalasi PDI 11 yang sudah dikonfigurasi.

## Output

- `../out/model/gbm_fraud`: model H2O.
- `../out/screened_orders.csv`: semua order dengan `fraud_probability`.
- `../out/fraud_review_queue.csv`: order dengan probabilitas minimal 0.15, diurutkan dari yang tertinggi.

Model memakai split history 80/20 dengan seed 42. Gate AUC di bawah 0.85 memicu Abort dan mencegah scoring.
