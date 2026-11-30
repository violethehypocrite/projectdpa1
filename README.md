TETRIS GAME

STRUKTUR FILE
- piece.cpp : balok (7 bentuk berbeda, rotasi, sistem 7-bag)
- board.cpp : papan 10x20, cek tabrakan, kunci balok, hapus baris
- game.cpp  : game loop, input, skor, level, tampilan
- main.cpp  : titik awal, opsi main lagi

COMPILE DAN JALANKAN
Compile hanya main.cpp (file lain include otomatis):
g++ -std=c++17 -O2 -Wall main.cpp -o tetris -lncurses
./tetris

Terminal minimal berukuran 60x25.

KONTROL
- A / panah kiri  : geser kiri
- D / panah kanan : geser kanan
- W / panah atas  : putar
- S / panah bawah : turun
- Spasi           : hard drop
- P               : jeda
- Q               : keluar
