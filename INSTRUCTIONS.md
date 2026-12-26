# Petunjuk Penggunaan Kuis

Dokumen ini menjelaskan cara membuka dan mengelola kuis lomba logika matematika kelas 3 SD.

## Berkas utama

- `kuis-lomba-logika-30-soal.html`
- `soal latihan Lomba Logika.pdf`
- `kuis-logika-matematika.html`

## Membuka kuis

1. Buka folder `C:\src\Farah`.
2. Klik dua kali `kuis-lomba-logika-30-soal.html`.
3. Berkas akan terbuka di browser default.
4. Pilih **Mulai latihan**.
5. Pilih satu jawaban pada setiap soal.
6. Setelah memilih jawaban, klik **Soal berikutnya**.
7. Pada soal terakhir, pilih **Lihat hasil** untuk menampilkan skor.

Kuis dapat dijalankan secara langsung tanpa server, instalasi, atau koneksi internet.

## Fitur kuis

- Terdiri atas 30 soal pilihan ganda bergambar.
- Meliputi jam, pecahan, pola bilangan dan bentuk, gerakan robot, perulangan gerak, selisih, dan grafik.
- Jawaban dapat dipilih dengan klik atau keyboard.
- Jawaban benar ditandai hijau.
- Jawaban salah ditandai merah.
- Pembahasan ditampilkan setelah jawaban dipilih.
- Skor diperbarui secara otomatis.
- Hasil akhir dan saran ditampilkan setelah soal selesai.

## Mengubah atau menambah soal

Buka `kuis-lomba-logika-30-soal.html` menggunakan editor teks atau VS Code.

Soal berada pada bagian berjudul:

```js
const questions = [
```

Setiap soal menggunakan format:

```js
{
  category: "Nama materi",
  text: "Pertanyaan",
  visual: { type: "clock", times: [[3, 00]] },
  choices: ["Pilihan A", "Pilihan B", "Pilihan C", "Pilihan D"],
  answer: 0,
  explanation: "Penjelasan jawaban benar."
}
```

Keterangan:

- `category`: nama materi atau topik soal.
- `text`: teks pertanyaan.
- `visual`: jenis gambar pendukung.
- `choices`: empat pilihan jawaban.
- `answer`: indeks jawaban benar, dimulai dari `0`.
  - `0` berarti pilihan A.
  - `1` berarti pilihan B.
  - `2` berarti pilihan C.
  - `3` berarti pilihan D.
- `explanation`: penjelasan jawaban yang benar.

Pisahkan setiap soal dengan koma. Jangan menghapus tanda kurung kurawal atau koma pembatas.

## Jenis gambar yang tersedia

Jenis `visual.type` yang tersedia:

- `clock`: gambar jam analog.
- `fraction`: gambar pecahan.
- `pattern`: gambar urutan pola.
- `robot`: gambar papan petak robot.
- `compare`: gambar perbandingan atau selisih.
- `chart`: gambar grafik batang.

Contoh:

```js
visual: { type: "clock", times: [[4, 30]] }
```

Gambar jam `[[4, 30]]` menunjukkan pukul 4.30.

```js
visual: { type: "fraction", bars: [{ parts: 4, filled: 3, label: "Kue" }] }
```

Gambar tersebut membagi kue menjadi 4 bagian dengan 3 bagian diwarnai.

## Memeriksa jumlah soal

Periksa jumlah soal pada bagian:

```js
const questions = [
```

Pastikan:

- Jumlah soal adalah 30 untuk latihan lomba saat ini.
- Setiap soal memiliki empat pilihan.
- Indeks `answer` tidak lebih besar dari 3.
- Setiap soal memiliki penjelasan.
- Setiap soal memiliki data gambar yang sesuai.

Untuk pemeriksaan sederhana dengan Python dari folder proyek:

```powershell
python -c "import re; s=open('kuis-lomba-logika-30-soal.html', encoding='utf-8').read(); print(s.count('category:'))"
```

Angka yang ditampilkan harus `30`.

## Mencetak atau menyimpan

Kuis dapat dicetak atau disimpan sebagai PDF melalui browser:

1. Tekan `Ctrl + P`.
2. Pilih printer atau opsi **Save as PDF**.
3. Sesuaikan tata letak, ukuran kertas, dan margin jika diperlukan.
