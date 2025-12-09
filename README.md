# Snake Game Leo

Snake game klasik dengan sistem scoreboard dan menu interaktif.

## Deskripsi

Game Snake yang dibuat dengan C. Pemain mengontrol ular untuk memakan buah dan mendapatkan skor. Game berakhir jika kepala ular menabrak tubuhnya sendiri.

## Requirements

- Windows OS
- GCC Compiler (MinGW untuk Windows)
- Libraries: stdio.h, conio.h, windows.h, time.h

## Cara Compile

```
gcc snake_game.c -o snake_game.exe
```

## Cara Menjalankan

```
snake_game.exe
```

## Fitur

- Menu navigasi dengan highlight
- Gameplay Snake klasik
- Sistem scoreboard otomatis
- Username tracking
- Wrapping borders (ular muncul di sisi berlawanan)
- Update score untuk username yang sama

## Kontrol

Menu:
- W: Navigasi atas
- S: Navigasi bawah
- Enter: Pilih menu

Game:
- W: Ular bergerak ke atas
- S: Ular bergerak ke bawah
- A: Ular bergerak ke kiri
- D: Ular bergerak ke kanan
- X: Keluar dari game

## Aturan Game

- 0 adalah kepala ular
- o adalah tubuh ular
- O adalah buah
- Setiap buah memberikan 10 poin
- Game over jika kepala menabrak tubuh
- Ular akan muncul di sisi berlawanan saat keluar dari border

## File yang Dibuat

Game akan membuat file scoreboard.txt untuk menyimpan username dan score. File ini akan di-update otomatis setiap kali bermain.

## Konfigurasi

Ukuran map bisa diubah di bagian define:
- WIDTH: Lebar map (default 40)
- HEIGHT: Tinggi map (default 20)