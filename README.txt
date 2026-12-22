YU-GI-OH! LIFE POINTS DUEL COUNTER — ROOM MULTIPLAYER

PENTING:
Jangan upload ZIP ini melalui menu "Upload and deploy" untuk static assets.
Proyek ini memakai Cloudflare Worker + Durable Objects + WebSocket untuk
menghubungkan dua HP dalam satu Room. Static uploader tidak menjalankan Worker.

FITUR ROOM:
- HP pertama tekan BUAT ROOM: mendapat kode room dan menjadi Player 1 (BIRU).
- Bagikan kode room kepada HP kedua.
- HP kedua masukkan kode yang sama lalu tekan GABUNG ROOM: menjadi Player 2 (MERAH).
- LP, damage, heal, pergantian giliran, efek yang mengubah LP, undo, dan reset
  dikirim melalui WebSocket ke HP lain yang berada di Room yang sama.
- State duel disimpan di Durable Object storage.

DEPLOY (perlu komputer atau layanan build yang menjalankan Node.js):
1. Ekstrak ZIP ini.
2. Buka terminal di folder hasil ekstrak.
3. Jalankan: npm install
4. Jalankan: npx wrangler login
5. Jalankan: npx wrangler deploy
6. Ikuti proses otorisasi dan tunggu URL Worker dari Cloudflare.
7. Buka URL Worker tersebut di kedua HP.

ALTERNATIF TANPA KOMPUTER:
Gunakan GitHub untuk menyimpan isi folder ini, lalu hubungkan repo ke Cloudflare
Workers Builds. Atur build command: npm install && npx wrangler deploy.
Jangan pilih static Pages direct upload.

SETELAH DEPLOY:
HP 1: tekan Buat Room, catat kode.
HP 2: ketik kode tersebut, tekan Gabung Room.
Keduanya harus membuka URL Worker yang sama dan memakai kode room yang sama.

MUSIK:
Normal: xu2pESvXcmM
Satu pemain sekarat: m8pZjRTHIa0
Dua pemain sekarat: abnFUHeXh4o
Browser dapat meminta pengguna menekan Aktifkan Musik terlebih dahulu.
