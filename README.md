# Harry Potter Wizarding Quiz — Smartphone Simulator

**[Bahasa Indonesia](#bahasa-indonesia)** | **[English](#english)**

---

## Bahasa Indonesia

Aplikasi web kuis interaktif **Harry Potter Wizarding Quiz** yang dikemas dalam simulasi ponsel pintar (*smartphone simulator*) dengan *Home Screen*, *Splash Screen*, kontrol navigasi lengkap, pengacakan soal dan pilihan jawaban otomatis, serta sistem pencapaian gelar sihir (*Wizarding Titles*).

### ✨ Fitur Utama
- **Simulasi Ponsel Interaktif**: Dilengkapi *bezel* ponsel, *Dynamic Island*, indikator status (waktu, sinyal/OWL, baterai), *Home Screen* beserta *widget* waktu dan gelar tertinggi, serta ikon aplikasi yang dapat diklik.
- **Splash Screen**: Menampilkan animasi kilau, lencana Hogwarts, bilah pemuatan, dan efek suara pembuka sebelum masuk ke permainan.
- **49 Pertanyaan (7 Soal per Tahun / Buku)**: Mencakup Tahun 1 (*The Philosopher's Stone*) hingga Tahun 7 (*The Deathly Hallows*).
- **Pengacakan Otomatis (Fisher-Yates Shuffle)**: Urutan pertanyaan di setiap tahun dan urutan pilihan jawaban (**A, B, C, D**) selalu diacak setiap kali memulai atau menekan tombol **Reset**.
- **Kontrol Lengkap**:
  - **Home**: Kembali ke layar utama ponsel.
  - **Reset**: Mengulang skor ke `0` dan mengacak ulang seluruh soal serta opsi jawaban.
  - **Sound**: Mengaktifkan atau mematikan efek suara sintetis (menggunakan Web Audio API, tanpa file audio eksternal).
  - **Mode Manual / Auto-Play**: Beralih antara kontrol manual atau mode *Auto-Play* dengan hitung mundur waktu per pertanyaan dan perpindahan otomatis.
- **Sistem Gelar Sihir (*Wizarding Titles*)**: Buka gelar berdasarkan jumlah jawaban benar dari 49 soal, mulai dari *Muggle (No-Maj)* hingga *Master of Death & Hogwarts Headmaster* (`49/49`).

### 🚀 Cara Menjalankan & Publikasi ke GitHub Pages
1. Simpan berkas kode kuis sebagai `index.html`.
2. Unggah `index.html` (dan `README.md` ini) ke repositori GitHub Anda.
3. Untuk menayangkannya secara langsung di peramban, buka **Settings > Pages**, pilih *branch* `main` dan folder `/ (root)`, lalu simpan.

### ⚠️ Catatan
Seluruh logika permainan, data pertanyaan, dan efek suara berada dalam satu berkas `index.html` sehingga mudah dibagikan dan dijalankan secara lokal maupun daring.

---

## English

**Harry Potter Wizarding Quiz** is an interactive web trivia application presented inside a smartphone simulator featuring a *Home Screen*, *Splash Screen*, full playback controls, automatic question and answer shuffling, and unlockable *Wizarding Titles*.

### ✨ Key Features
- **Smartphone Simulator**: Includes a phone frame, *Dynamic Island*, status bar (live clock, signal/OWL indicator, battery), *Home Screen* widgets, and clickable app icons.
- **Splash Screen**: Features twinkling sparkles, a Hogwarts crest, a loading bar, and a synthesized intro chime before entering the quiz.
- **49 Questions (7 per Year / Book)**: Covers Year 1 (*The Philosopher's Stone*) through Year 7 (*The Deathly Hallows*).
- **Automatic Shuffling (Fisher-Yates Shuffle)**: Question order within each year and answer choices (**A, B, C, D**) are randomized every time you start or press **Reset**.
- **Full Controls**:
  - **Home**: Return to the phone's home screen.
  - **Reset**: Reset the score to `0` and reshuffle all questions and answer options.
  - **Sound**: Toggle synthesized sound effects on or off (built with the Web Audio API, with no external audio files required).
  - **Manual / Auto-Play Mode**: Switch between manual progression and *Auto-Play* mode with a per-question countdown timer and automatic advancement.
- **Wizarding Titles System**: Unlock titles based on your score out of 49, ranging from *Muggle (No-Maj)* up to *Master of Death & Hogwarts Headmaster* (`49/49`).

### 🚀 How to Run & Publish on GitHub Pages
1. Save the quiz code file as `index.html`.
2. Upload `index.html` (along with this `README.md`) to your GitHub repository.
3. To host it live in the browser, go to **Settings > Pages**, select the `main` branch and `/ (root)` folder, and save.

### ⚠️ Notes
All game logic, trivia questions, and sound effects are contained in a single `index.html` file for easy local testing and web deployment.