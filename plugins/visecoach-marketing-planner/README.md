# Visecoach Marketing Planner

Plugin untuk membantu coach yang sudah memiliki produk di Visecoach (coaching, e-learning, ebook) memasarkan produknya.

## Alur
1. **Product** — coach menjelaskan produk dan membagikan link landing page Visecoach; Claude menganalisis.
2. **Profile** — coach membagikan link profil Visecoach; Claude menilai kecocokan profil dengan produk.
3. **Price** — coach menyebutkan harga; Claude menilai kesesuaiannya dengan profil dan produk.
4. **Promotion** — Claude menanyakan rencana penjualan dan memberi alternatif promosi.
5. **30-Day Marketing Plan** — rencana aksi harian, ide konten, dan KPI.

## Cara memakai
Ketik `/visecoach-marketing-planner:marketing-plan`, atau cukup katakan "bantu buat marketing plan untuk produk saya di Visecoach".

## Catatan
- Percakapan dalam Bahasa Indonesia, satu pertanyaan per giliran.
- Claude membaca halaman Visecoach lewat web fetch. Jika halaman tidak terbaca, Claude akan meminta isi halaman disalin-tempel.
- Tidak membutuhkan connector tambahan.
