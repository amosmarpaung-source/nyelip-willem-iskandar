# 🏍️ Nyelip di Willem Iskandar

Game 3D berbasis web bertema *nyelip* di tengah kemacetan **Jalan Willem Iskandar, Medan** (rute sepanjang 2,5 km). Dibuat menggunakan **HTML, CSS, JavaScript, dan Three.js** sehingga bisa langsung dimainkan di browser laptop maupun HP tanpa instalasi tambahan.

🔗 **Mainkan langsung:** [https://amosmarpaung-source.github.io/nyelip-willem-iskandar/](https://amosmarpaung-source.github.io/nyelip-willem-iskandar/)

---

## ✨ Fitur Utama
- **Jalur 3D Jalan Willem Iskandar:** Lintasan 2,5 km lengkap dengan tekstur aspal, pembatas jalan, deretan ruko kota, pohon, tiang lampu jalan, langit sore berkabut, dan *minimap* rute di pojok kanan atas.
- **Motor Klasik Honda CB:** Model motor tampak belakang dengan animasi miring (*lean*) saat berbelok serta lampu rem belakang yang menyala lengkap dengan pantulannya di aspal.
- **Simulasi Lalu Lintas (IDM):** Kendaraan di sekitar otomatis menjaga jarak, mengerem saat macet, dan menciptakan efek gelombang kemacetan (*maju–berhenti–maju*) menggunakan rumus *Intelligent Driver Model*.
- **Sistem Skor & Combo:** Poin bertambah setiap kali menyalip tipis kendaraan lain di atas kecepatan tertentu, lengkap dengan *multiplier combo* hingga **x5**.
- **Kontrol Ganda:** Mendukung keyboard (laptop/PC) dan tombol sentuh di layar (HP/tablet).
- **UI & Manajemen Permainan:** Indikator kecepatan (`km/jam`), sisa jarak, skor, status combo, tombol **Jeda (P)**, **Ulang (R)**, serta layar *Game Over*.

---

## 🎮 Cara Bermain

### Kontrol Keyboard (PC / Laptop)
| Tombol | Fungsi |
| :--- | :--- |
| **`W`** / **`↑`** | Gas / Mempercepat |
| **`S`** / **`↓`** | Rem / Memperlambat |
| **`A`** / **`←`** | Belok / Nyelip ke kiri |
| **`D`** / **`→`** | Belok / Nyelip ke kanan |
| **`P`** | Jeda (*Pause*) |
| **`R`** | Ulang (*Restart*) |

### Kontrol Sentuh (HP / Tablet)
Gunakan tombol **`◀`**, **`▶`**, **`Rem`**, dan **`Gas`** yang tersedia di bagian bawah layar.

---

## 🛠️ Teknologi yang Digunakan
- **HTML5 & CSS3** — Struktur halaman dan antarmuka (HUD)
- **JavaScript (ES6)** — Logika permainan, kontrol, skor, dan simulasi lalu lintas
- **Three.js (WebGL)** — Rendering grafis 3D, pencahayaan, dan animasi di browser
- **GitHub Pages** — *Hosting* statis

---

## 🚀 Cara Menjalankan secara Lokal
1. *Clone* atau unduh repository ini:
   ```bash
   git clone [https://github.com/amosmarpaung-source/nyelip-willem-iskandar.git](https://github.com/amosmarpaung-source/nyelip-willem-iskandar.git)
