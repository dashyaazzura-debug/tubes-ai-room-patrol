# Agen Pembersih / Patroli Ruangan Otomatis (A*, BFS, Fuzzy Logic, Genetic Algorithm)

Proyek Tugas Besar Praktikum Kecerdasan Buatan berbasis simulasi grid `15x15` yang mengintegrasikan pencarian jalur berbobot (**A\***) dengan pembanding (**BFS**), sistem inferensi **Logika Fuzzy** (2 input, 3 himpunan, 9 aturan), dan **Genetic Algorithm** (optimasi urutan 8 zona tujuan, dibandingkan dengan *Brute Force*).

## Isi Repositori
- `TUBES_PRAKTIKUM_AI.ipynb` — Notebook utama (Google Colab) berisi konfigurasi, pencarian jalur, fuzzy, GA, brute force, dan rekap eksperimen.
- `config.json` — Konfigurasi grid `15x15`, rintangan, tingkat biaya (keramik `1`, karpet `3`, basah `5`), titik awal, 8 zona tujuan, dan parameter GA.
- `fuzzy_mf.png` — Grafik fungsi keanggotaan variabel input/output fuzzy.
- `rute_dan_konvergensi.png` — Visualisasi rute patroli/pembersih dan kurva konvergensi GA vs *Brute Force*.
- `ga_param_comparison.png` — Perbandingan rata-rata konvergensi GA pada 4 kombinasi parameter (5 *seed* per kombinasi).
- `Laporan Tubes AI Agen Pembersih_Dashya Azzura Albani_101102400020.docx` — Laporan tugas besar.

## Pustaka yang Dibutuhkan
- `numpy`
- `pandas`
- `matplotlib`
- `scikit-fuzzy`

## Cara Menjalankan
1. Buka `TUBES_PRAKTIKUM_AI.ipynb` di **Google Colab**.
2. Pastikan `config.json` berada di direktori kerja yang sama (sel pertama akan membuat/menyiapkannya jika belum ada).
3. Jalankan sel secara berurutan (**Runtime > Run all** atau **Jalankan semua**).
4. Untuk mengubah peta, rintangan, nilai kotor/baterai zona, atau parameter GA tanpa mengubah kode utama, edit `config.json` lalu jalankan ulang.

## Catatan & Bantuan AI
Sebagian kerangka kode dan draft laporan disusun dengan bantuan AI (Gemini), lalu diuji dan diverifikasi menggunakan hasil eksperimen di Google Colab. Video demo tidak disertakan karena bersifat opsional sesuai panduan tugas besar.
