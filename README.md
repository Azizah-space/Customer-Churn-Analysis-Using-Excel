# Customer Churn & Retention Analysis with Excel 
*(Studi Kasus: Bank XX)*

## 📌 Ringkasan Project
Bank XX memiliki churn rate **21,1%**: dari **23.421** nasabah unik, **4.948** nasabah meninggalkan layanan. Kehilangan nasabah bernilai tinggi menimbulkan potensi kerugian yang lebih besar. Project ini mencari faktor utama churn, segmen yang paling berisiko, dan strategi retensi yang bisa dijalankan.

## 🎯 Tujuan
- Mengetahui faktor utama churn
- Mengidentifikasi segmen berisiko
- Memberikan rekomendasi strategi retensi (*retention strategy*)

## 🔍 Insight Utama
| Temuan | Angka |
|---|---|
| **Churn rate keseluruhan** | 21,1% (4.948 dari 23.421 nasabah) |
| **Negara** | Germany 37,2% vs France 16,4% dan Spain 16,9% |
| **Gender** | Perempuan 28,3% vs laki-laki 15,6% |
| **Usia** | Senior (50+) 55,5%, Paruh baya (31–49) 19,4%, Muda (≤30) 7,6% |
| **Keaktifan** | Nasabah tidak aktif 29,2% vs aktif 13,0% |
| **Jumlah produk** | 1 produk: 33,7% (sekitar 77% dari seluruh churn), 2 produk: 6,3%, 3–4 produk: 84–89% |
| **Saldo** | Saldo nol 16,3%, saldo 100K–150K 27,4% |
| **Nasabah bernilai tinggi** | 699 nasabah, churn 26,3% (di atas rata-rata) |

**Catatan:**
- Nasabah dengan 3–4 produk hanya **473 orang (2%)**, jadi temuan ini perlu dikonfirmasi lewat survei kepuasan sebelum ditindaklanjuti.
- **Credit score** (19–23%), **tenure** dan **gaji** (sekitar 20–22%) tidak menunjukkan pola churn yang kuat.

## 🚀 Rekomendasi
1. **Program reaktivasi:** prioritaskan nasabah tidak aktif, terutama yang hanya memegang 1 produk (churn 44,2% vs 21,8% pada yang aktif).
2. **Tawarkan produk kedua:** nasabah dengan 2 produk hanya churn 6,3%.
3. **Retensi nasabah bernilai tinggi:** beri flag dan *relationship manager* pribadi.
4. **Sistem peringatan dini:** skor risiko dari usia 50+, Germany, status tidak aktif, dan jumlah produk.

## 🛠 Tools
- Power Query (ETL)
- Microsoft Excel (PivotTable, Chart, Slicer)

## 🧹 Metode
1. **Data cleaning (Power Query):** memperbaiki format angka dan tipe data, menghapus kolom yang tidak diperlukan, dan menghapus `CustomerId` ganda (**175.032 baris mentah menjadi 23.421 nasabah unik**).
2. **Pembuatan kelompok** di Power Query:

| Kelompok | Definisi |
|---|---|
| Usia | Muda ≤30, Paruh baya 31–49, Senior 50+ |
| Saldo | 0, 1–100K, 100K–150K, di atas 150K |
| Credit score | Poor <580, Fair 580–669, Good 670–739, Very Good 740–799, Excellent ≥800 |
| Nasabah bernilai tinggi | Saldo di persentil ke-80 teratas (127.157 ke atas) dan credit score ≥740 |

3. **Analisis dengan PivotTable** dan **dashboard interaktif** dengan slicer (gender, negara, kelompok usia).
4. Kerangka analisis **SCAN** dengan daftar pertanyaan bisnis yang dipetakan ke tiap bagian dashboard.

## ⚠️ Keterbatasan
- Dataset publik, bukan data bank sebenarnya.
- Analisis menunjukkan **hubungan**, bukan sebab-akibat.
- Segmen kecil (misalnya 3–4 produk) perlu kehati-hatian.
- Tidak ada data pendapatan atau biaya, sehingga dampak finansial tidak dihitung.

## 📊 Dashboard
![Dashboard Preview](https://github.com/Azizah-space/excel-customer-churn-analysis/blob/main/Dashboard.png)

## 🧮 Analisis (SCAN Framework)
![Data Analysis](https://github.com/Azizah-space/excel-customer-churn-analysis/blob/main/Analysis.png)

## 📑 Pivot
![Pivot](https://github.com/Azizah-space/excel-customer-churn-analysis/blob/main/Pivot.png)

## 📁 Isi Repositori
- `Raw_Dataset.csv` – data mentah
- `Bank_Churn_Retention_Analysis.xlsx` – data, pivot, dan dashboard
- `Deck_Bank_Churn_Retensi.pptx` – presentasi hasil analisis
- `Dashboard.png`, `Analysis.png`, `Pivot.png`, `PowerQuery.png` – tangkapan layar

## 👤 Penulis
**Azizah Awal Fitrah**
[LinkedIn](https://www.linkedin.com/in/azizah-awal-fitrah1/)
