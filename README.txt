NITRO CDID — STARTER WEBSITE

Isi:
- index.html: website demo responsif, satu file.
- Menu Beranda, Toko, Forum, Chat, dan Admin.
- Filter kata kasar sederhana di demo.
- Form postingan dan chat hanya berjalan lokal di browser.
- Panel admin hanya simulasi, BUKAN sistem login/otorisasi sungguhan.

CARA MELIHAT:
1. Ekstrak ZIP.
2. Klik dua kali index.html atau buka dengan browser.

CARA PUBLIKASI GRATIS:
1. Buat akun GitHub.
2. Buat repository baru bernama nitro-cdid (Public).
3. Upload index.html ke repository.
4. Buka Settings > Pages.
5. Pada Build and deployment pilih Deploy from a branch.
6. Pilih branch main dan folder /(root), lalu Save.
7. Tunggu alamat GitHub Pages muncul.

SEBELUM DIPUBLIKASIKAN:
- Ganti identitas, deskripsi, produk, harga, dan syarat layanan.
- Di script, atur window.NITRO_OWNER_WHATSAPP ke link WhatsApp milikmu, misalnya:
  window.NITRO_OWNER_WHATSAPP = 'https://wa.me/62XXXXXXXXXXX';
  Letakkan baris itu sebelum fungsi contactOwner().
- Jangan menaruh password rahasia di file HTML.
- Untuk forum/chat online sungguhan, login, admin role, moderasi, dan penyimpanan lintas perangkat, hubungkan backend seperti Supabase. Perlu tabel, kebijakan Row Level Security, dan validasi role di server.
- Jangan meminta password atau OTP akun Roblox pelanggan. Periksa aturan Roblox/CDID terkait jual beli akun dan jasa joki.

Password panel demo: nitro-demo
Jangan gunakan password demo ini untuk website publik. Panel hanya ilustrasi.

LOGO: Website menggunakan file nitro-cdid-logo.webp dari logo yang kamu unggah.

Pembaruan logo: file logo asli dipakai di navbar, area utama beranda, dan favicon tab browser.
