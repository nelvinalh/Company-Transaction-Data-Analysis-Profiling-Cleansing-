# Company-Transaction-Data-Analysis-Profiling-Cleansing-

Notebook ini berisi simulasi dan analisis data transaksi, mulai dari pembuatan data sintetis hingga pembersihan dan penyimpanan dataset yang sudah bersih.  

## 📌 Tujuan
- Membuat dataset transaksi sintetis untuk keperluan analisis.
- Melakukan **data cleansing** pada nilai yang hilang dan outlier.
- Melakukan **profiling data** untuk memahami struktur dan distribusi.
- Menyimpan hasil akhir ke dalam file CSV.

## 📂 Struktur Data
Dataset transaksi memiliki kolom:
- **Date**: Tanggal transaksi (tahun 2022).
- **Company ID**: Identitas perusahaan (integer acak).
- **Amount**: Nilai transaksi dalam satuan moneter.
- **Product/Service**: Jenis produk atau layanan (Software License, Consulting Service, Hardware Purchase, Maintenance Fee, Support Contract).

## 🔧 Tahapan Analisis
1. **Generate Data**  
   Membuat data sintetis dengan `numpy` dan `pandas`, serta menambahkan missing values dan outlier untuk latihan cleansing.
2. **Data Cleansing**  
   - Missing values pada `Amount` diisi dengan nilai median.  
   - Missing values pada `Product/Service` diisi dengan `"Unknown"`.  
3. **Data Profiling**  
   - Mengecek tipe data, missing values, statistik deskriptif, dan distribusi kategori.  
4. **Outlier Handling**  
   - Menggunakan metode **IQR (Interquartile Range)** dan capping nilai di luar batas.  
5. **Export Data**  
   Menyimpan dataset bersih ke file `transaction_data.csv`.

## 📦 Dependensi
Pastikan sudah menginstal library berikut:
```bash
pip install pandas numpy jupyter
