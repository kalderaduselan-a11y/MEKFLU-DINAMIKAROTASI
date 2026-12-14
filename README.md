# MEKFLU – Dinamika Rotasi

Kumpulan dua program simulasi numerik berbasis Python untuk tugas **Mekanika Fluida** dan **Dinamika Rotasi**:

| # | Berkas | Topik | Metode utama |
|---|--------|-------|--------------|
| 1 | `tandon_air_python` | Titik operasi pompa sentrifugal pada sistem pengisian tandon air | Colebrook-White (Newton-Raphson), Haaland, akar Brent |
| 2 | `gyroscope.python` | Efek giroskopik rotor tak seimbang pada quadrotor/drone | Kuaternion, integrator RK4, pembanding DOP853 |

---

## Daftar Isi

- [Struktur Repositori](#struktur-repositori)
- [Persyaratan](#persyaratan)
- [Instalasi](#instalasi)
- [Program 1: Simulasi Tandon Air](#program-1-simulasi-tandon-air)
- [Program 2: Simulasi Giroskopik Drone](#program-2-simulasi-giroskopik-drone)
- [Catatan Penting](#catatan-penting)
- [Referensi](#referensi)

---

## Struktur Repositori

```
MEKFLU-DINAMIKAROTASI-main/
├── tandon_air_python      # Program 1: pompa, pipa PVC, dan tandon air
├── gyroscope.python       # Program 2: dinamika giroskopik rotor drone
└── README.md
```

## Persyaratan

- **Python 3.10 atau lebih baru** (memakai sintaks `float | None` dan `tuple[float, int]`)
- Pustaka:
  - `numpy`
  - `scipy`
  - `matplotlib`

## Instalasi

```bash
# (opsional) buat virtual environment
python -m venv venv
source venv/bin/activate        # Linux/macOS
venv\Scripts\activate           # Windows

# pasang dependensi
pip install numpy scipy matplotlib
```

---

## Program 1: Simulasi Tandon Air

**Berkas:** `tandon_air_python`

### Deskripsi

Program ini mencari **titik operasi** (debit `Q_op` dan head `H_op`) pompa sentrifugal GP-129JXK (125 W) yang mengisi tandon atas 1000 L melalui pipa PVC. Titik operasi diperoleh dari perpotongan kurva pompa dan kurva sistem:

```
H_pump(Q) = H0 - a·Q²
H_sys(Q)  = Δz + ( f·L/D + ΣK ) · 8Q² / (π²·g·D⁴)
F(Q)      = H_pump(Q) - H_sys(Q) = 0
```

Faktor gesekan Darcy `f` dihitung dengan **Hagen-Poiseuille** (laminar, Re < 2300) atau **Colebrook-White** (Re ≥ 2300) yang diselesaikan dengan Newton-Raphson, dengan tebakan awal dari persamaan **Haaland**. Akar `F(Q) = 0` dicari dengan metode **Brent** (`scipy.optimize.brentq`).

### Fitur

- Parameter fisika dan geometri terpusat pada dictionary `CONFIG` (mudah dimodifikasi).
- **Verifikasi analitik**:
  1. Batas ideal tanpa gesekan (dibandingkan dengan solusi tertutup).
  2. Perbandingan Colebrook-White vs Haaland.
  3. Pemeriksaan residual pada titik kontrol manual `Q = 30 L/menit`.
- **Eksperimen 1**: variasi diameter dalam pipa (1/2", 3/4", 1").
- **Eksperimen 2**: variasi jumlah elbow 90° (2, 6, 10 buah).
- Keluaran: debit, head, kecepatan, Reynolds, faktor gesekan, waktu pengisian, daya hidrolik, efisiensi total, dan energi listrik.

### Cara Menjalankan

```bash
python tandon_air_python
```

### Parameter Utama (`CONFIG`)

| Parameter | Nilai bawaan | Keterangan |
|-----------|--------------|------------|
| `rho` | 996,5 kg/m³ | Massa jenis air (27 °C) |
| `mu` | 8,52×10⁻⁴ Pa·s | Viskositas dinamik |
| `epsilon` | 1,5×10⁻⁶ m | Kekasaran pipa PVC |
| `L` | 18 m | Panjang total pipa |
| `delta_z` | 8 m | Beda elevasi (head statis) |
| `V_tandon` | 1,0 m³ | Volume tandon atas |
| `H0`, `a` | 24 m, 1,45×10⁷ s²/m⁵ | Koefisien kurva pompa |
| `P_listrik` | 125 W | Daya listrik nominal pompa |
| `D_variasi` | 16, 21, 27 mm | Variasi diameter dalam pipa |
| `N_elbow_variasi` | 2, 6, 10 | Variasi jumlah elbow |

### Keluaran

Semua berkas disimpan di folder `output/` (dibuat otomatis):

| Berkas | Isi |
|--------|-----|
| `hasil_eksperimen_diameter.csv` | Hasil variasi diameter |
| `hasil_eksperimen_elbow.csv` | Hasil variasi jumlah elbow |
| `grafik_1_kurva_titik_operasi.png` | Kurva pompa vs kurva sistem dan titik operasi |
| `grafik_2_variasi_diameter.png` | Pengaruh diameter terhadap debit, waktu isi, efisiensi |
| `grafik_3_variasi_elbow.png` | Pengaruh jumlah elbow terhadap debit, efisiensi, energi |

### Contoh Hasil

**Eksperimen 1 – Variasi diameter (N_elbow = 6)**

| Ukuran pipa | Q_op (L/menit) | H_op (m) | Re | t_isi (menit) | η (%) |
|-------------|---------------:|---------:|---:|--------------:|------:|
| 1/2 inci (16 mm) | 32,31 | 19,80 | 50.117 | 30,95 | 83,36 |
| 3/4 inci (21 mm) | 47,45 | 14,93 | 56.079 | 21,08 | 92,35 |
| 1 inci (27 mm) | 56,61 | 11,09 | 52.039 | 17,66 | 81,85 |

**Eksperimen 2 – Variasi elbow (D = 1/2 inci)**

| Jumlah elbow | Q_op (L/menit) | H_op (m) | t_isi (menit) | E (kWh) | η (%) |
|-------------:|---------------:|---------:|--------------:|--------:|------:|
| 2 | 33,82 | 19,39 | 29,57 | 0,0616 | 85,49 |
| 6 | 32,31 | 19,80 | 30,95 | 0,0645 | 83,36 |
| 10 | 30,99 | 20,13 | 32,27 | 0,0672 | 81,31 |

**Verifikasi:** galat batas ideal tanpa gesekan ≈ 0 %, dan selisih Colebrook-White vs Haaland pada baseline hanya sekitar 0,34 %.

---

## Program 2: Simulasi Giroskopik Drone

**Berkas:** `gyroscope.python`

### Deskripsi

Program ini mensimulasikan **kopling giroskopik** pada quadrotor (parameter MicroCART) ketika rotor memiliki momentum sudut bersih akibat ketidakseimbangan kecepatan putar (`dΩ`). Saat torsi **pitch** diberikan, momentum rotor menimbulkan gerak **roll** yang tidak diinginkan. Persamaan gerak Euler untuk benda tegar dengan rotor dikombinasikan dengan kinematika **kuaternion**:

```
I·ω̇ = τ − ω × (I·ω + h)        ,   h = [0, 0, I_r·dΩ]
q̇   = ½ · q ⊗ [0, ω]
```

Integrasi memakai **RK4** (langkah 0,1 ms) dengan normalisasi kuaternion tiap langkah. Hasilnya dibandingkan dengan prediksi analitik tertutup dan solver `solve_ivp` (DOP853).

### Fitur

- **Verifikasi internal**:
  - (a) Kekekalan momentum sudut tanpa torsi eksternal
  - (b) Norma kuaternion tetap 1
  - (c) Orde konvergensi RK4 (rasio galat ≈ 16)
  - (d) Tanpa rotor tidak muncul roll
- **Eksperimen numerik** 9 kombinasi: `dΩ` ∈ {0, 200, 400} rpm × `τ` ∈ {0,02; 0,04; 0,06} N·m.
- **Prediksi analitik** `|p|max` dan rasio torsi giroskopik terhadap torsi kontrol.
- **Analisis sensor virtual IMU** ICM-42688-P (SNR dan lebar pita maksimum agar terdeteksi).
- **Informasi lingkungan** (versi Python, numpy, scipy, matplotlib) untuk reproduktibilitas.

### Cara Menjalankan

```bash
python gyroscope.python            # dengan grafik
python gyroscope.python --no-plot  # tanpa grafik
```

### Parameter Utama

| Parameter | Nilai | Keterangan |
|-----------|-------|------------|
| `I_XX, I_YY, I_ZZ` | 0,0218; 0,0277; 0,0332 kg·m² | Momen inersia badan quadrotor |
| `I_ROTOR` | 4,2012×10⁻⁵ kg·m² | Inersia rotor + motor |
| `DELTA_RPM_LIST` | 0, 200, 400 rpm | Ketidakseimbangan rotor |
| `TORQUE_AMP_LIST` | 0,02; 0,04; 0,06 N·m | Amplitudo torsi pitch |
| `T_PULSE`, `T_END`, `DT` | 0,10 s; 0,50 s; 1×10⁻⁴ s | Durasi pulsa, simulasi, dan langkah RK4 |
| `ND_IMU`, `BW_IMU`, `K_DETECT` | 0,0028 °/s/√Hz; 50 Hz; 3 | Noise density, lebar pita, ambang SNR |

### Keluaran

Semua berkas disimpan di **direktori kerja saat ini** (tempat perintah dijalankan):

| Berkas | Isi |
|--------|-----|
| `hasil_eksperimen.csv` | Hasil simulasi 9 kombinasi |
| `prediksi_vs_simulasi.csv` | Perbandingan prediksi analitik dan simulasi |
| `pembanding_dop853.csv` | Perbandingan RK4 vs DOP853 |
| `snr_sensor.csv` | Analisis SNR sensor IMU |
| `grafik_giroskopik.png` | Roll vs waktu, pengaruh `dΩ` dan `τ`, prediksi vs simulasi |

### Contoh Hasil

| dΩ (rpm) | τ (N·m) | \|p\|max sim (rad/s) | Selisih vs prediksi (%) | SNR | Terdeteksi |
|---------:|--------:|---------------------:|------------------------:|----:|:----------:|
| 200 | 0,02 | 0,000656 | −0,0042 | 1,90 | Tidak |
| 200 | 0,04 | 0,001311 | −0,0036 | 3,79 | Ya |
| 400 | 0,04 | 0,002622 | −0,0166 | 7,59 | Ya |
| 400 | 0,06 | 0,003934 | −0,0156 | 11,38 | Ya |

Simulasi sesuai dengan prediksi analitik (selisih < 0,02 %) dan dengan DOP853 (selisih relatif ≤ 10⁻⁸). Lebar pita maksimum agar kasus terkecil masih terdeteksi sekitar **20 Hz**.

---

## Catatan Penting

- Kedua berkas **tidak berekstensi `.py`** (`tandon_air_python` dan `gyroscope.python`). Program tetap dapat dijalankan dengan `python <nama_berkas>`, namun disarankan mengganti nama menjadi `tandon_air.py` dan `gyroscope.py` agar dikenali editor/IDE dan dapat diimpor sebagai modul.
- Hasil di atas diperoleh dengan Python 3.12, numpy 2.5, scipy 1.18, dan matplotlib 3.11. Angka dapat berbeda sangat tipis pada versi lain.
- Program 1 menulis ke folder `output/`, sedangkan Program 2 menulis ke direktori kerja. Jalankan dari folder yang sesuai agar berkas hasil tidak berserakan.

## Referensi

- Munson, B. R., Okiishi, T. H., Huebsch, W. W., & Rothmayer, A. P. (2013). *Fundamentals of Fluid Mechanics*. Wiley.
- Abdalla, A. & Al-Khateeb, A. (2021). Koefisien kerugian minor pada sistem perpipaan.
- TDK InvenSense. *ICM-42688-P Datasheet* (DS-000347).
- Proyek MicroCART, Iowa State University (parameter quadrotor).

## Lisensi

Tambahkan lisensi sesuai kebutuhan (misalnya MIT) atau hapus bagian ini.
