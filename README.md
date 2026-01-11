# 🎮 Koleksi Game Arduino (LCD Keypad Shield)

Repository ini berisi kumpulan game retro yang bisa dimainkan di **Arduino Uno** menggunakan **LCD Keypad Shield**.

Karena memori Arduino terbatas, kamu hanya bisa meng-upload **satu game** dalam satu waktu. Pilih game yang ingin dimainkan, lalu upload sketch-nya!

## 🕹️ Daftar Game
Berikut adalah daftar game yang tersedia dalam koleksi ini:
* **Dinosaur Game** (Clone game Chrome Dino)
* **Snake** (Game ular klasik)
* **Pacman** & **PacmanRider**
* **Tetris** (Menyusun balok)
* **Space Invaders / Arduinoid**
* **Hangman** (Tebak kata)
* **TruckLane** & **Vroum** (Game balapan)
* **Flappy Bird / Jump**
* *Dan masih banyak lagi...*

## 🛠️ Hardware
* **Arduino Uno**
* **LCD Keypad Shield 1602**

## 🎮 Cara Main (Kontrol Umum)
Hampir semua game menggunakan tombol standar pada Keypad Shield:

| Tombol | Fungsi Umum |
| :--- | :--- |
| **UP / DOWN** | Bergerak Atas/Bawah |
| **LEFT / RIGHT** | Bergerak Kiri/Kanan |
| **SELECT** | Menu / Start Game / Tembak |
| **RESET** | Restart Game |

## 🚀 Cara Mengganti Game
1. Buka folder game yang ingin dimainkan (misal: buka folder `Snake`).
2. Buka file `.ino` di dalamnya dengan Arduino IDE.
3. Hubungkan Arduino ke Laptop.
4. Klik **Upload**.
5. Selamat bermain!

## ⚠️ Catatan
Pastikan library **LiquidCrystal** sudah terinstall di Arduino IDE kamu.