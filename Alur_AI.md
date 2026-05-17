# Alur Pengerjaan AI Engineer — Pulsevera
**CC26-PRU439 | Coding Camp 2026 powered by DBS Foundation**
**Role:** Fathan Rasyidi Mustafa & Shafira Kurnia Fasya

---

## Skill yang Digunakan

| Skill | Kapan Dipakai |
|---|---|
| `everything-claude-code:feature-dev` | Generate kode dari nol (notebook, fungsi, API) |
| `everything-claude-code:python-review` | Review kode Python setelah setiap step selesai |
| `everything-claude-code:api-design` | Desain dan implementasi FastAPI endpoint |
| `everything-claude-code:security-review` | Audit keamanan endpoint sebelum deployment |
| `everything-claude-code:tdd` | Tulis dan jalankan test untuk inference & API |
| `everything-claude-code:pytorch-build-resolver` | Debug error TensorFlow/dependency saat training |

---

## Gambaran Umum

```
Data CSV (dari DS)
      ↓
[Step 1] Buat Notebook (3 file)
         Skill: feature-dev
      ↓
[Step 2] Load & Siapkan Data          → 05_ml_baseline.ipynb
         Skill: feature-dev → python-review
      ↓
[Step 3] Training ML Baseline         → 05_ml_baseline.ipynb
         Skill: feature-dev → python-review
      ↓
[Step 4] Deep Learning                → 06_deep_learning.ipynb
         Skill: feature-dev → pytorch-build-resolver → python-review
      ↓
[Step 5] Evaluasi Final               → 07_evaluation.ipynb
         Skill: python-review → tdd
      ↓
[Step 6] Implementasi FastAPI         → ml-api/main.py
         Skill: feature-dev → api-design → security-review
      ↓
[Step 7] Test API → Selesai ✅
         Skill: tdd
```

---

## Step 1 — Buat Notebook
> **Skill:** `feature-dev`

**3 file yang dibuat:**

| File | Isi |
|---|---|
| `notebooks/05_ml_baseline.ipynb` | Load data, preprocessing, training 3 model ML |
| `notebooks/06_deep_learning.ipynb` | Arsitektur DL, Focal Loss, TensorBoard, simpan model |
| `notebooks/07_evaluation.ipynb` | Evaluasi final kedua model, tabel perbandingan |

Isi awal setiap notebook:
- Import library yang dibutuhkan
- Setup path ke folder `data/final/`
- Setup path ke folder output `ml-api/models/`
- Setup path ke folder log `ml-api/logs/`

---

## Step 2 — Load & Siapkan Data
> **Skill:** `feature-dev` → selesai → `python-review`

### 2a. Load Data
- Baca `X_train.csv`, `X_test.csv`, `y_train.csv`, `y_test.csv` dari `data/final/`
- Cek shape masing-masing file
- Pastikan tidak ada missing value

**Yang diharapkan:**
- X_train: 356.105 baris × 46 kolom
- X_test: 89.027 baris × 46 kolom
- y_train: 356.105 baris × 1 kolom
- y_test: 89.027 baris × 1 kolom

### 2b. Perbaiki Tipe Data
- 5 kolom bertipe `bool` harus dikonversi ke `float32`
- Kolom bool: `Race_Black only, Non-Hispanic`, `Race_Hispanic`, `Race_Multiracial, Non-Hispanic`, `Race_Other race only, Non-Hispanic`, `Race_White only, Non-Hispanic`
- Tanpa konversi ini, TensorFlow akan error saat training

### 2c. Normalisasi Data (StandardScaler)
- Pakai `StandardScaler` dari scikit-learn
- `fit_transform` pada X_train
- `transform` saja pada X_test (jangan fit ulang)
- **Simpan scaler** ke `ml-api/models/scaler.pkl` — wajib disimpan karena dipakai saat inference

> Kenapa perlu scaling? Fitur seperti `WeightInKilograms` (22–292) dan `BMI` (14–41) punya range jauh lebih besar dari fitur biner (0–1). Tanpa scaling, fitur dengan angka besar akan mendominasi dan model DL tidak akan belajar dengan baik.

### 2d. Tangani Class Imbalance (SMOTE)
- Terapkan SMOTE **hanya pada X_train**
- X_test **jangan disentuh** — harus tetap mencerminkan data asli
- Hasil: jumlah kelas 0 dan kelas 1 di training set menjadi lebih seimbang

> Kenapa perlu SMOTE? Data asli hanya 5.64% positif (pernah serangan jantung). Tanpa SMOTE, model akan "malas" memprediksi kelas positif karena lebih aman selalu bilang "tidak berisiko".

---

## Step 3 — Training ML Baseline
> **Skill:** `feature-dev` → selesai → `python-review`

### 3a. Definisikan 3 Model
Latih ketiga model berikut dengan setting default:

| Model | Catatan |
|---|---|
| Logistic Regression | `class_weight='balanced'`, `max_iter=1000` |
| Decision Tree | `class_weight='balanced'`, `random_state=42` |
| Random Forest | `class_weight='balanced'`, `random_state=42` |

### 3b. Training & Evaluasi Awal
Untuk setiap model, catat metrik berikut:

| Metrik | Cara Hitung |
|---|---|
| Accuracy | `accuracy_score` |
| Precision | `classification_report` |
| Recall | `classification_report` — **prioritas utama** |
| F1-Score | `classification_report` |
| ROC-AUC | `roc_auc_score` |
| MAE | `mean_absolute_error(y_test, y_proba)` |

Tampilkan semua hasil dalam satu tabel perbandingan.

### 3c. Pilih Model Terbaik
- Prioritas utama: **Recall tertinggi pada kelas positif**
- Alasan: lebih baik salah prediksi orang sehat sebagai berisiko, daripada melewatkan orang yang benar-benar berisiko
- Kemungkinan besar Random Forest yang menang

---

## Step 4 — Deep Learning
> **Skill:** `feature-dev` → error? `pytorch-build-resolver` → selesai → `python-review`

### 4a. Persiapan Data untuk TensorFlow
- Pastikan semua kolom bertipe `float32`
- Pakai data yang sudah di-scale dari Step 2c
- Hitung `class_weight` dari distribusi label:
  - Kelas 0 (tidak berisiko): bobot kecil
  - Kelas 1 (berisiko): bobot besar (karena jumlahnya sedikit)

### 4b. Arsitektur Model (Functional API — Wajib)

```
Input(shape=46)
    ↓
Dense(256, activation='relu')
    ↓
BatchNormalization
    ↓
Dropout(0.3)
    ↓
Dense(128, activation='relu')
    ↓
BatchNormalization
    ↓
Dropout(0.3)
    ↓
Dense(64, activation='relu')
    ↓
Dropout(0.15)
    ↓
Dense(1, activation='sigmoid')  ← output probabilitas 0.0–1.0
```

> Wajib pakai Functional API (`keras.Input` + `keras.Model`), bukan Sequential.

### 4c. Custom Component — Focal Loss (Wajib)

**Pilihan yang digunakan: Custom Loss Function (Focal Loss)**

Alasan pemilihan Focal Loss:
- Dirancang khusus untuk menangani class imbalance
- Memberi "hukuman" lebih besar pada kasus yang sulit diprediksi (kasus positif)
- Lebih efektif dari binary crossentropy biasa untuk data tidak seimbang

Parameter:
- `gamma=2.0` — seberapa kuat fokus ke kasus sulit
- `alpha=0.25` — bobot untuk kelas positif

### 4d. Setup TensorBoard
- Buat folder `ml-api/logs/fit/`
- Tambahkan `TensorBoard callback` saat training
- Log metrik yang dipantau: `loss`, `accuracy`, `recall`, `auc`
- Cara lihat hasil: `tensorboard --logdir ml-api/logs/`

### 4e. Training Model

Konfigurasi training:
| Setting | Nilai |
|---|---|
| Optimizer | Adam (learning_rate=0.001) |
| Loss | Focal Loss (custom) |
| Epochs | 50 |
| Batch size | 512 |
| Validation split | 20% dari training data |

Callbacks yang dipakai:
- `EarlyStopping` — stop jika val_recall tidak naik selama 5 epoch
- `TensorBoard` — log metrik ke `ml-api/logs/`
- `ModelCheckpoint` — simpan bobot terbaik otomatis

### 4f. Simpan Model
```
ml-api/models/pulsevera_dl_model.keras
```
Format `.keras` adalah format produksi resmi TensorFlow — wajib sesuai ketentuan.

---

## Step 5 — Evaluasi Final
> **Skill:** `python-review` → `tdd`

Jalankan kedua model terhadap **X_test asli** (tidak di-SMOTE, tidak di-augmentasi).

### Target Metrik yang Harus Dicapai

| Metrik | Target | Sumber Ketentuan |
|---|---|---|
| Accuracy | ≥ 85% | Ketentuan resmi + Project Plan |
| MAE | ≤ 0.02 | Ketentuan resmi |
| Recall (kelas positif) | ≥ 70% | Project Plan |
| ROC-AUC | ≥ 0.80 | Project Plan |

### Tabel Perbandingan Hasil

| Metrik | Target | ML Model | DL Model | Lolos? |
|---|---|---|---|---|
| Accuracy | ≥ 85% | ? | ? | ? |
| MAE | ≤ 0.02 | ? | ? | ? |
| Recall | ≥ 70% | ? | ? | ? |
| ROC-AUC | ≥ 0.80 | ? | ? | ? |

### Jika Target Belum Tercapai

**Masalah Recall rendah:**
- Turunkan threshold prediksi dari 0.5 → 0.3
- Naikkan `alpha` di Focal Loss (misal 0.5)
- Tambah epochs

**Masalah MAE tinggi:**
- Kalibrasi probabilitas dengan `CalibratedClassifierCV`
- Tuning threshold

**Pilih model untuk API:**
- Tidak harus DL — pilih model dengan metrik terbaik secara keseluruhan

---

## Step 6 — Implementasi FastAPI (`ml-api/main.py`)
> **Skill:** `feature-dev` → `api-design` → `security-review`

Skeleton sudah ada. Isi 4 fungsi yang masih kosong:

### 6a. `load_model()` — Jalankan saat server start
- Load `scaler.pkl`
- Load `pulsevera_ml_model.pkl` (ML) dan/atau `pulsevera_dl_model.keras` (DL)
- Simpan ke variabel global agar tidak load ulang setiap request

### 6b. `preprocess_user_input()` — Konversi 10 field → 46 fitur

User hanya mengisi 10 field di form web:

| Field User | Fitur Model |
|---|---|
| Jenis kelamin | `Sex` |
| Kategori usia | `AgeCategory` |
| Tinggi badan | `HeightInMeters` |
| Berat badan | `WeightInKilograms` + hitung `BMI` |
| Jam tidur | `SleepHours` |
| Aktivitas fisik | `PhysicalActivities` |
| Status merokok | `SmokerStatus` |
| Konsumsi alkohol | `AlcoholDrinkers` |
| Kesehatan umum | `GeneralHealth` |
| Riwayat diabetes | `HadDiabetes` |

36 fitur sisanya diisi dengan nilai default (median dari data training).

Setelah semua 46 fitur terbentuk:
1. Hitung 6 fitur turunan (IsObese, IsActiveSmoker, IsSleepDeprived, LifestyleRiskScore, HasChronicCondition, PoorHealthDays_Total)
2. Pastikan urutan kolom sama persis dengan X_train
3. Apply scaler yang sudah disimpan

### 6c. `get_top_risk_factors()` — SHAP Values
- Pakai `shap.TreeExplainer` untuk model ML
- Hitung SHAP values untuk input yang diberikan
- Return 3 nama fitur dengan nilai SHAP absolut tertinggi
- Ini yang akan ditampilkan ke user sebagai "faktor risiko utama kamu"

### 6d. `generate_recommendations()` — Saran Gaya Hidup
Mapping statis berdasarkan faktor risiko yang ditemukan:

| Faktor Risiko | Rekomendasi |
|---|---|
| `HadAngina` | Segera konsultasi ke dokter spesialis jantung |
| `AgeCategory` | Lakukan pemeriksaan jantung rutin setiap tahun |
| `BMI` / `IsObese` | Turunkan berat badan dengan diet seimbang |
| `SmokerStatus` / `IsActiveSmoker` | Berhenti merokok — konsultasi program berhenti merokok |
| `IsSleepDeprived` | Tingkatkan jam tidur menjadi 7–8 jam per malam |
| `PhysicalActivities` | Olahraga minimal 30 menit per hari, 5 hari seminggu |
| `AlcoholDrinkers` | Kurangi atau hentikan konsumsi alkohol |
| `HadDiabetes` | Kontrol gula darah secara rutin |
| `GeneralHealth` | Lakukan medical check-up menyeluruh |

### 6e. Aktifkan Endpoint `POST /api/v1/predict`
Urutan eksekusi di dalam endpoint:
1. Terima `UserInput` dari request
2. Panggil `preprocess_user_input()`
3. Jalankan prediksi → dapatkan probabilitas
4. Tentukan label: < 0.3 = Rendah, 0.3–0.6 = Sedang, > 0.6 = Tinggi
5. Panggil `get_top_risk_factors()`
6. Panggil `generate_recommendations()`
7. Return `PredictionResult`

---

## Step 7 — Test API
> **Skill:** `tdd`

### 7a. Install Dependencies
```bash
cd ml-api
pip install -r requirements.txt
```

### 7b. Jalankan Server
```bash
uvicorn main:app --reload
```
Server berjalan di `http://localhost:8000`

### 7c. Buka Dokumentasi Interaktif
Buka browser ke `http://localhost:8000/docs`

FastAPI otomatis generate halaman test — bisa langsung coba kirim data tanpa perlu tools tambahan.

### 7d. Contoh Request Test
```json
{
  "sex": "Male",
  "age_category": 9,
  "height_meters": 1.70,
  "weight_kg": 85.0,
  "sleep_hours": 5.0,
  "physical_activities": "No",
  "smoker_status": "Current-every",
  "alcohol": "Yes",
  "general_health": "Fair",
  "diabetes": "No"
}
```

### 7e. Contoh Response yang Diharapkan
```json
{
  "risk_score": 0.73,
  "risk_label": "Tinggi",
  "top_risk_factors": ["HadAngina", "AgeCategory", "BMI"],
  "recommendations": [
    "Segera konsultasi ke dokter spesialis jantung",
    "Lakukan pemeriksaan jantung rutin setiap tahun",
    "Turunkan berat badan dengan diet seimbang"
  ]
}
```

### 7f. Test Edge Cases
- Input semua nilai minimum (orang muda, sehat, tidak merokok) → harus label "Rendah"
- Input semua nilai maksimum (tua, obesitas, perokok berat) → harus label "Tinggi"
- Pastikan tidak ada error 500

---

## Ringkasan File yang Dihasilkan

```
notebooks/
├── 05_ml_baseline.ipynb        ← Step 2 + Step 3 (Load data, SMOTE, training 3 model ML)
├── 06_deep_learning.ipynb      ← Step 4 (Arsitektur DL, Focal Loss, TensorBoard, simpan .keras)
└── 07_evaluation.ipynb         ← Step 5 (Evaluasi final kedua model, tabel perbandingan)

ml-api/
├── models/
│   ├── scaler.pkl              ← Step 2c
│   ├── pulsevera_ml_model.pkl  ← Step 3c
│   └── pulsevera_dl_model.keras← Step 4f
├── logs/
│   └── fit/                    ← Step 4d (TensorBoard logs — di-commit ke repo)
└── main.py                     ← Step 6 (diisi penuh)
```

---

## Checklist Akhir

### Main Quest (Wajib)
- [ ] ML models dilatih — min. 3 algoritma (LR, DT, RF)
- [ ] Class imbalance ditangani (SMOTE + class_weight)
- [ ] Deep Learning — TensorFlow Functional API
- [ ] Minimal 1 custom component (Focal Loss)
- [ ] Model disimpan format `.keras`
- [ ] Scaler disimpan format `.pkl`
- [ ] Evaluasi: Accuracy ≥ 85%, MAE ≤ 0.02, Recall ≥ 70%, ROC-AUC ≥ 0.80
- [ ] FastAPI endpoint `/api/v1/predict` aktif dan return response lengkap
- [ ] Preprocessing pipeline untuk 10 input field web form

### Side Quest (Nilai Tambah)
- [ ] Custom training loop dengan `tf.GradientTape`
- [ ] TensorBoard log tersimpan di repo (`ml-api/logs/`)
- [ ] SHAP values ditampilkan di API response
- [ ] Generative AI (Gemini API) untuk rekomendasi yang lebih personal

---

*Terakhir diperbarui: 2026-05-13 | CC26-PRU439 Pulsevera*
