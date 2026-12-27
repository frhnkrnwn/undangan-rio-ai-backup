# Backup Undangan Rio & Ai

Backup statis halaman undangan Rio & Ai (nama tamu: M Farhan Kurniawan), dibuat 27 Des 2026 dari https://wekita.co/rio-ai/?to=M+Farhan+Kurniawan atas izin Rio & Ai untuk publikasi online.

## Buka offline
Ekstrak ZIP, lalu buka `index.html` di browser. Folder `assets/` harus tetap di samping `index.html`.

## Host di STB Armbian (menyusul, sesudah backup eMMC beres)
Salin folder ini ke STB, sajikan sebagai file statis, misalnya:
- `python3 -m http.server 8090 --directory /srv/share/undangan-rio-ai`
- Akses lokal: `http://192.168.100.80:8090/` (Wi-Fi rumah) atau via Tailscale `http://100.77.72.79:8090/` dari luar.
- Jangan port-forward publik tanpa izin Farhan.

## GitHub
Repo publik + GitHub Pages = siapa pun bisa lihat foto/nama/info undangan (sudah diizinkan Rio & Ai).
Repo privat = aman, tapi tidak online publik.

## Yang tidak ikut ter-backup
RSVP, guestbook/ucapan, dan database Wekita tidak ikut. Form di backup ini dinonaktifkan (mode offline); isi RSVP tetap lewat undangan asli Wekita. Link Maps/Instagram/WhatsApp tetap butuh internet.
