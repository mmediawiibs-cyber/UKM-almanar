Fungsi student-data.js

File ini adalah sumber data referensi bersama (nama mahasiswa dan NIM) yang diimpor oleh index.html dan kuesioner.html.

PENTING:
- Simpan student-data.js di folder yang sama dengan index.html dan kuesioner.html.
- Jangan ubah nama file atau lokasi foldernya, karena kedua HTML memanggil ./student-data.js.
- File ini bukan database jawaban kuesioner. Jawaban mahasiswa tetap disimpan di Firebase Firestore, koleksi kuesioner_minat_media.
- Karena file dipakai di browser, isi nama dan NIM di dalamnya dapat diakses publik. Jangan taruh data rahasia di sini.
