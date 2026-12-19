# Nguber Omset — Pivot Pencapaian

Web pivot (drag & drop) dari Excel: baris, kolom, nilai, filter, plus % pencapaian dan status ACHIEVE/NOT berdasarkan MTD vs target.
Static site: cuma `index.html`, tanpa build step. Data Excel diproses di browser, nggak diupload ke server.

## Deploy
1. Buat repo GitHub baru, upload `index.html`, `README.md`, `.gitignore`.
2. Di vercel.com: Add New > Project > import repo itu > Deploy. Framework preset: Other, tanpa build command.
3. Selesai. Buka URL-nya, klik Upload Excel.

## Pakai
- Upload Excel (atau drag file ke halaman). Kalau banyak sheet, pilih sheet lewat dropdown.
- Drag field ke Baris / Kolom / Nilai / Filter (atau klik field lalu pilih zona).
- Pilih kolom TARGET dan MTD di pengaturan. Batas ACHIEVE default 100%.
- Kolom baru di Excel otomatis kebaca (tanda BARU). Layout tersimpan di browser.
- Export Excel dari tombol di atas.

## Catatan
- Header tabel harus di satu baris, tanpa sel header kosong.
- Kolom formula harus sudah ke-save dengan nilainya di Excel.
- Library Excel (SheetJS) dan font dimuat dari CDN, jadi butuh internet.
