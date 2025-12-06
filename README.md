# 🧠 Prediksi Kategori Sertifikasi Pendidik SD  
### **Applied Machine Learning – Professional Project Repository**

---

## 📌 Ringkasan Proyek
Repositori ini berisi implementasi lengkap sistem Machine Learning untuk memprediksi **kategori sertifikasi pendidik SD (Rendah, Sedang, Tinggi)** menggunakan algoritma **Random Forest Classification**. Proyek mengikuti standar profesional data science dengan alur CRISP-DM, dokumentasi komprehensif, deployment interaktif, serta struktur repositori terorganisir.

---

## 🚀 Fitur Utama
- ✔ Pemrosesan dataset pendidikan resmi Kemendikdasmen RI  
- ✔ Transformasi target menjadi 3 kelas dengan distribusi seimbang  
- ✔ Model ML berbasis Random Forest dengan evaluasi lengkap  
- ✔ Deployment Gradio siap pakai  
- ✔ Struktur repository profesional  
- ✔ Dokumentasi lengkap untuk replikasi & pengembangan

---

## 📂 Dataset
Dataset digunakan dari data terbuka Kemendikdasmen:

**`jumlah-pendidik-sd-yang-memiliki-sertifikat-pendidik-2024.xlsx`**

Fitur utama:
- `Provinsi`
- `Negeri`
- `Swasta`
- `Total`

Target:
- `Total_Class` → {Rendah, Sedang, Tinggi}

---

## 🧠 Metodologi
Proyek mengikuti tahapan **CRISP-DM**:

1. **Business Understanding**  
   Menentukan kebutuhan prediksi kategori sertifikasi guru untuk pemerataan kebijakan.

2. **Data Understanding**  
   Eksplorasi struktur dataset, sebaran fitur, dan perbedaan antarprovinsi.

3. **Data Preparation**  
   - Cleaning header  
   - Handling missing values  
   - Label Encoding  
   - Target binning  

4. **Modeling**  
   Menggunakan Random Forest Classifier dengan hyperparameter stabil untuk multikelas.

5. **Evaluation**  
   - Accuracy  
   - Precision, Recall, F1  
   - Confusion Matrix  

6. **Deployment**  
   Aplikasi Gradio untuk prediksi berbasis input pengguna.

---

## 📊 Evaluasi Model
Model menunjukkan performa tinggi pada dataset ini:

**Metrik yang digunakan:**  
- Accuracy  
- Precision  
- Recall  
- F1-score  
- Confusion Matrix  

Model terbukti stabil dalam memprediksi tiga kategori target.

---

## 🧬 Feature Importance
Model menilai fitur berikut sebagai yang paling berpengaruh:

1. Jumlah pendidik **Negeri**
2. Jumlah pendidik **Swasta**
3. Kode provinsi (Provinsi_Enc)

---

## 📁 Struktur Repository

```
📦 Tugas-Besar-ML
├── dataset/
│   └── jumlah-pendidik-sd-yang-memiliki-sertifikat-pendidik-2024.xlsx
├── models/
│   ├── model_rf_classification.pkl
│   ├── labelencoder_provinsi.pkl
│   └── labelencoder_target.pkl
├── notebooks/
│   └── tugas_besar_applied_machine_learning.ipynb
├── deployment/
│   └── app.py (opsional jika dibuat versi python)
├── docs/
│   └── laporan_tugas_besar.pdf / docx
└── README.md
```

---

## 🛠 Instalasi & Menjalankan Proyek

### 1️⃣ Clone Repository
```bash
git clone https://github.com/USERNAME/REPO.git
cd REPO
```

### 2️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 3️⃣ Jalankan Notebook
Menggunakan Jupyter Notebook / VSCode.

### 4️⃣ Jalankan Aplikasi Gradio
Jika aplikasi dipisah dalam file `app.py`:
```bash
python app.py
```

---

## 🎛 Deployment (Gradio)
Aplikasi web interaktif:

- Input: Provinsi, Jumlah Guru Negeri, Jumlah Guru Swasta  
- Output: Kategori Sertifikasi  
- Teknologi: **Gradio Blocks**

---

## 👨‍🎓 Author
**Fatahillah**  
NIM: 10584111623  
Kelas: 5A – AL  
Program Studi Informatika  
Universitas Muhammadiyah Makassar  

---

## 📜 Lisensi
Proyek ini dibuat untuk keperluan akademik dan dapat digunakan kembali untuk penelitian selanjutnya.

---

## ⭐ Dukungan
Jika proyek ini bermanfaat, silakan berikan ★ di repository GitHub Anda!
"# muhwardiman_105841114923" 
"# muhwardiman_105841114923" 
