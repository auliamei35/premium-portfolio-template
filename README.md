# Panduan Kustomisasi Klien — Premium Portfolio Website Template
> Sebuah panduan lengkap, mendalam, dan sangat mudah dipahami dalam Bahasa Indonesia & English untuk mengadaptasi, memperbarui, dan merilis situs portofolio premium Anda secara instan.

Template portofolio ini dirancang secara khusus untuk para freelancer, kreator independen, desainer, developer, dan profesional kreatif di Indonesia. Dengan arsitektur **Clean Single-File (Pure HTML/CSS/JS)** yang dibalut tema modern **Immersive Dark & Light UI**, Anda dapat memperbarui seluruh isi portofolio tanpa memerlukan instalasi Node.js, framework yang rumit, terminal, atau langkah kompilasi yang membingungkan.

---

## 🚀 Cara Mulai Cepat (Quick Start)
1. Buka berkas `index.html` menggunakan editor kode favorit Anda (seperti **VS Code**, **Sublime Text**, **Cursor**, atau **Notepad++**).
2. Temukan blok konfigurasi javascript di bagian bawah (cari baris teks `const CONFIG = {`).
3. Ubah nilai dari setiap baris di dalam objek tersebut sesuai dengan data diri dan karya Anda.
4. Simpan berkas (`Ctrl + S` atau `Cmd + S`).
5. **Selesai!** Klik dua kali pada `index.html` untuk mempratinjau secara langsung di browser Anda, atau unggah gratis ke hosting statis (seperti *Netlify*, *Vercel*, atau *GitHub Pages*).

---

## 📸 PANDUAN DETAIL MENGGANTI FOTO (Profile & Project Photos)

Kami telah menyertakan sebuah folder bernama `assets` di dalam direktori utama template yang berisi berkas-berkas gambar placeholder berkualitas tinggi dan siap pakai.

### Struktur Folder `assets/` Anda:
*   `assets/profile.jpg` - Foto profil utama Anda (Rekomendasi rasio **1:1 / Kotak** atau **3:4 / Portrait**).
*   `assets/project1.jpg` - Gambar sampul Proyek Pertama (Rekomendasi rasio **4:3** atau **16:9**).
*   `assets/project2.jpg` - Gambar sampul Proyek Kedua (Rekomendasi rasio **4:3** atau **16:9**).
*   `assets/project3.jpg` - Gambar sampul Proyek Ketiga (Rekomendasi rasio **4:3** atau **16:9**).

---

### METODE A: Mengganti Melalui Penggantian Berkas Lokal (Sangat Direkomendasikan 📁)
Cara termudah untuk mengubah foto portofolio tanpa menyentuh kode satu baris pun:

1.  **Siapkan Gambar Anda:** Ambil foto profil baru Anda dan gambar-gambar mockup proyek Anda yang paling memukau.
2.  **Ubah Nama & Format Berkas:**
    *   Ubah nama foto profil Anda menjadi `profile.jpg` (pastikan formatnya adalah **.jpg** atau **.png**).
    *   Ubah nama gambar-gambar proyek Anda menjadi `project1.jpg`, `project2.jpg`, dan `project3.jpg`.
3.  **Lindas Berkas Lama:** Tempel (*Paste*) dan ganti berkas-berkas baru tersebut ke dalam folder `/assets/` Anda. Skrip template kami akan memuat gambar baru Anda secara otomatis dengan ukuran, resolusi, dan efek rasio yang responsif.

---

### METODE B: Mengubah Path atau Menggunakan Gambar Online (Cloud URL 🌐)
Jika Anda memiliki nama gambar khusus atau ingin memuat gambar secara langsung yang di-host di internet:

1.  **Untuk Foto Profil:**
    Temukan baris di bawah `// === FOTO PROFIL ===` di dalam objek `CONFIG` pada berkas `index.html`:
    ```javascript
    profilePhoto: "assets/profile.jpg", // Ubah dengan "assets/nama_baru_anda.png" atau link "https://link-unsplash.com/..."
    ```
2.  **Untuk Galeri Proyek:**
    Temukan array `projects` di dalam objek `CONFIG`, lalu ubah parameter `image` dari masing-masing proyek:
    ```javascript
    projects: [
      {
        number: "01",
        name: "Nama Brand Proyek Anda",
        ...
        image: "assets/project1.jpg", // Tulis letak berkas lokal Anda atau tempel link gambar online (URL) Anda di sini
        ...
      }
    ]
    ```

> 💡 **Tips Kualitas Gambar Profesional:** Pastikan ukuran resolusi gambar profil Anda minimal adalah **500px x 500px** dan gambar proyek berukuran minimal **1000px x 650px** agar terlihat sangat tajam dan mewah di layar retina pengunjung Anda.

---

## 🛠️ PANDUAN DETAILED KUSTOMISASI INFORMASI (Blok CONFIG)

Buka `index.html` dan modifikasi kunci-kunci di dalam blok `CONFIG` sesuai panduan di bawah ini:

### 1. Mengubah Nama Logo & Deskripsi Diri (Job Description)
*   **Logo Utama Navigasi & Footer:** Diatur otomatis secara real-time berdasarkan isi kunci `name`.
*   **Job Description / Tagline Pekerjaan:** Ganti baris `tagline` di dalam `CONFIG` untuk menampilkan profesi spesifik Anda.
*   **Deskripsi Panjang (Bio):** Ganti baris `bio` untuk memperkenalkan spesialisasi dan visi desain Anda.

```javascript
name: "Nama Lengkap Anda",                             // Akan muncul sebagai Teks Logo Header & Footer
tagline: "Profesi Utama Anda (Contoh: Web Developer)", // Label branding di bawah nama anda pada beranda
bio: "Tuliskan 2-3 kalimat mengenai keahlian Anda...", // Teks pengenalan esensial tentang fokus pekerjaan Anda
```

---

### 2. Mengubah Kontak, Nomor Telepon, WhatsApp, & Media Sosial
Portofolio Anda dilengkapi penanganan icon link cerdas. **Penting:** Jika Anda ingin menyembunyikan media sosial tertentu (misalnya Anda tidak memiliki akun Dribbble atau Twitter), cukup kosongkan nilainya menjadi `""`. Ikon sosial tersebut akan otomatis menghilang dari web tanpa merusak tata letak visual!

*   **WhatsApp Ringkas:** Tulis nomor WhatsApp Anda **tanpa** karakter `+`, spasi, atau angka `0` di awal. Mulai langsung dengan kode negara (contoh Indonesia: **62**).
*   **Email Pintar:** Cukup ketik email aktif Anda. Tombol hubungi akan otomatis memicu klien email seperti Outlook/Gmail.

```javascript
email: "emailanda@domain.com",               // Alamat email aktif
whatsapp: "6281234567890",                   // Masukkan nomor WA lengkap berawalan kode negara (62). TANPA TANDA + atau SPASI!
instagram: "username_instagram",             // Cukup ketik username Instagram Anda (tanpa tanda @)
linkedin: "username_linkedin",               // Bagian akhir URL profil LinkedIn Anda (misal: linkedin.com/in/username)
twitter: "username_twitter",                 // Username Twitter/X (tanpa tanda @)
dribbble: "",                                // Kosongkan seperti ini jika ingin menyembunyikannya dari web!
behance: "username_behance",                 // Username Behance Anda
```

---

### 3. Panduan Kustomisasi Proyek, Link & Studi Kasus (Pernik Dua Tombol Terpisah 🔗)
Setiap item proyek di dalam portofolio Anda kini memiliki **dua tombol aksi terpisah** yang dapat diklik secara independen:

1.  **BUKA PROYEK (`projectLink`):** Digunakan untuk mengarahkan pengunjung langsung ke demo fungsional, website langsung, presentasi desain Figma, repositori GitHub, atau aplikasi yang sudah berjalan.
2.  **LIHAT STUDI KASUS (`caseStudyLink`):** Digunakan untuk memperlihatkan pemikiran mendalam, pemecahan masalah, atau dokumentasi lengkap dari proyek tersebut.

```javascript
projects: [
  {
    number: "01",
    name: "Warung Kopi Nusantara",
    category: "Brand Identity",
    year: "2024",
    description: "Rebranding lengkap...",
    tags: ["Branding", "Packaging"],
    image: "assets/project1.jpg",
    
    // === KUSTOMISASI DUA LINK BERIKUT ===
    projectLink: "https://example.com/demo-karya-kamu", // Ganti dengan link demo web atau figma kamu
    caseStudyLink: "assets/case-study-template.html"   // Ganti dengan file lokal atau blog eksternal kamu
  },
  ...
]
```

#### Cara Menyesuaikan Tombol "LIHAT STUDI KASUS":
Pembeli template dapat mengganti nilai `caseStudyLink` dengan 3 opsi fleksibel berikut:
*   **Opsi A (Menggunakan Berkas PDF):**
    Simpan resume/PDF studi kasus Anda di dalam folder `assets/` (misalnya `assets/studi-kasus-kopi.pdf`), lalu ubah link di CONFIG menjadi:
    `caseStudyLink: "assets/studi-kasus-kopi.pdf"`
*   **Opsi B (Menghubungkan Blog/Artikel Eksternal):**
    Jika Anda telah mempublikasikan tulisan studi kasus di platform eksternal seperti Medium, Behance, Notion, atau situs pribadi Anda, cukup tempel link tersebut langsung:
    `caseStudyLink: "https://medium.com/@username/rebranding-kopi-nusantara-12345"`
*   **Opsi C (Mengedit File HTML Template Bawaan):**
    Kami menyertakan file cetak biru studi kasus siap pakai yang elegan di lokasi `assets/case-study-template.html`. Anda dapat menduplikasi file tersebut, mengubah isinya secara visual menggunakan teks Anda sendiri, dan menautkannya langsung!

---

### 3.5. Panduan Lampiran Dokumen CV (Unduh Berkas Langsung 📄)
Pembeli template dapat melampirkan berkas Curriculum Vitae (CV) profesional mereka ke dalam tombol **Unduh CV Profesional** pada bagian "Tentang Saya". Ketika calon klien mengeklik tombol ini, sistem akan mengunduh file secara instan dan menamainya sesuai nama Anda secara otomatis (misal: `CV-Budi-Santoso.pdf`).

#### Cara Menyisipkan CV Anda:
1.  **Siapkan file CV Anda:** Berkas Anda bisa berformat `.pdf`, `.docx`, `.png`, atau tipe dokumen lainnya.
2.  **Opsi Tercepat (Melindas File Placeholder):**
    Kami menyiapkan sebuah berkas placeholder bernama `cv-template.pdf` di dalam folder `assets/`. Anda cukup menindih/mengganti file tersebut dengan file CV Anda yang asli dan ubah namanya menjadi `cv-template.pdf`. Selesai!
3.  **Opsi Kustom nama dan format berkas:**
    Jika nama file Anda berbeda (misalnya: `my_resume_2026.docx`), simpan file tersebut ke dalam folder `assets/`, kemudian buka berkas `index.html` dan ganti parameter `cvLink` di dalam `CONFIG`:
    ```javascript
    cvLink: "assets/my_resume_2026.docx", // Ganti dengan nama berkas baru Anda
    ```

---

### 4. Mengubah Layanan Kreatif (Services)
Anda dapat menawarkan jasa kompetensi terbaik Anda. Anda bisa menambah atau mengurangi jumlah objek layanan di dalam list `services`.
*   Gunakan dekorasi simbol artistik bawaan pada parameter `icon` seperti: `✦`, `◈`, `⬡`, `◎`, `⟡`, `◇`, `⚡`, `⚙️`.

```javascript
services: [
  {
    icon: "✦",
    name: "Tulis Jenis Jasa Anda",
    description: "Tulis deskripsi ringkas berdurasi satu baris mengenai solusi apa yang Anda tawarkan untuk bisnis klien."
  },
  ...
]
```

---

### 5. Mengubah Ulasan Kolega, Klien & Rekan Kerja (Reviews / Testimonials)
Menampilkan ulasan asli menambah kepercayaan calon klien Anda secara instan.
*   Ubah bagian `testimonials` di dalam objek `CONFIG`.
*   Anda dapat menggunakan gambar avatar online apa pun untuk foto wajah pemberi testimoni, atau menyimpannya di folder `assets/avatar1.jpg` dan merujuknya secara lokal.

```javascript
testimonials: [
  {
    name: "Nama Pemberi Ulasan",
    role: "Jabatan & Nama Perusahaan (Contoh: CEO, Toko Kue Sederhana)",
    text: "Tuliskan kutipan ulasan jujur dan berdampak positif mengenai hasil kerja sama Anda di sini.",
    avatar: "https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=120&h=120&fit=crop&crop=face" // URL Foto Avatar
  },
  ...
]
```

---

### 6. Mengubah Detail Footer & Copyright
Tempatkan pesan penutup penarik perhatian serta informasi hak cipta pribadi Anda di bagian bawah situs:

```javascript
footerTagline: "Mari buat sesuatu yang luar biasa bersama.", // Muncul sebagai ajakan utama di atas ikon kontak
copyright: "© 2026 Nama Anda. Dibuat dengan penuh dedikasi di Kota Anda.", // Hak cipta di ujung bawah halaman
```

---
---

## 📄 Panduan Pencetakan Ramah Kertas (Print Friendly)
Jika calon pemberi kerja ingin mencetak (*Print*) halaman portofolio Anda menjadi dokumen fisik atau menyimpannya sebagai berkas PDF (`Ctrl + P`), templat ini dilengkapi selektor CSS media `@media print` khusus yang secara otomatis menyembunyikan tombol navigasi interaktif, kursor bulatan custom, serta mengubah warna latar putih dan tulisan hitam pekat untuk efisiensi tinta cetak.

---

## English Guide Summary

### 📸 Local Photo Customization (Simplest Method with provided assets folder)
1.  **Prepare your images:** Gather your avatar profile photo and your project mockup artwork.
2.  **Rename your files:**
    *   Rename your portrait avatar to `profile.jpg`.
    *   Rename your projects to `project1.jpg`, `project2.jpg`, and `project3.jpg`.
3.  **Replace files:** Overwrite the placeholder images inside the `/assets/` directory with your newly prepared files.
4.  **Ready!** The template will automatically load your newly pasted local assets without requiring any code modifications!

### 🔗 Project & Case Study Double Action Button Guide (CONFIG.projects)
Each project card now supports **two distinct action paths**:
*   `projectLink`: Redirects users to the live URL, Figma prototyping environment, or GitHub code repository.
*   `caseStudyLink`: Deep dives into the development thinking. Users can:
    1.  *Attach a local PDF file:* Paste `studi-kasus.pdf` into `/assets/` and link it: `"assets/studi-kasus.pdf"`.
    2.  *External Blog Url:* Insert live Medium / Behance case study website link.
    3.  *Prisinte HTML template:* Edit, copy, and link the included clean web template at `"assets/case-study-template.html"`.

### 📄 Professional CV PDF/DOCX Download Attachment (CONFIG.cvLink)
The "Download Professional CV" action triggers an immediate local download of your resume document.
*   **Easy overwrite:** Replace the existing `cv-template.pdf` in the `/assets/` directory with your actual resume, and name it `cv-template.pdf`.
*   **Custom extension:** If using `.docx`, `.png`, or custom names, place it in `/assets/` and update the config key:
    `cvLink: "assets/my-special-resume.docx"`
The template core engine will automatically fetch the target file download and personalize the final downloaded filename as `CV-[Your-Name]` dynamic format for recruiters!

### 🛠️ CONFIG Object Customization Guide (index.html)
Open `index.html` and scroll down to `const CONFIG = {` (~line 710):

*   **Logoname & Title:** Synchronized dynamically using your `name` key value.
*   **Social & Contact handles:** Simply input your usernames. **CRITICAL:** If you don't use certain platforms (e.g. you don't have Dribbble/Twitter), absolutely leave the string value empty as `""` (e.g., `dribbble: ""`). The icon bubble element will dynamically dissolve from the DOM.
*   **WhatsApp Formatting:** Ensure no space, hyphens or "+" are present. Always initiate with international country codes prefix (e.g., `"6281234567..."` for Indonesia).
*   **Adding / Removing Services & Testimonials:** Feel free to expand or contract the list arrays of the `services` or `testimonials` lists inside the `CONFIG` data block. It uses standard JSON/JavaScript objects format. 

### ⚡ Publishing to Production Free & Fast
You don't need compilation scripts! Place the modified `index.html` file and your `assets/` folder in the same folder, and upload directly to **Vercel**, **Netlify**, or **GitHub Pages** for infinite free high-speed global static hosting! Use `Ctrl + P` to print or save the elegant resume page into a cleanly-styled physical ink PDF easily. Enjoy your premium adaptive portfolio tool!
