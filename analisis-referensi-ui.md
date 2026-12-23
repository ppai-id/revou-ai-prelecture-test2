# Analisis Referensi UI — Observ

## Ringkasan

Screenshot yang diberikan menampilkan landing page SaaS B2B bertema gelap untuk produk manajemen subscription spend. Referensi berguna untuk bahasa visual—warna, hierarchy, permukaan, dan ritme layout—tetapi struktur kontennya berorientasi sales/product demo, bukan portofolio personal.

Dokumen ini membedakan hal yang tampak dari interpretasi. Warna hex dalam `DESIGN.md` adalah pilihan token awal yang terinspirasi screenshot, bukan nilai yang diukur langsung dari file gambar.

## Observasi visual

### Arah visual

- Dark canvas hitam/charcoal dengan teks off-white.
- Aksen kuning hangat untuk CTA dan highlight; mint/teal untuk status positif; merah muted untuk risiko.
- Border tipis dan low-contrast, kartu gelap dengan radius besar.
- Banyak ruang kosong, section tinggi, pemisah horizontal tipis.
- Sans-serif modern; headline besar, berat, rapat; body tenang dan label kecil uppercase ber-letter-spacing lebar.
- Ada glow halus pada CTA, gradien blur pada visual, foto/ilustrasi yang di-crop, dan beberapa kartu bertumpuk/overlap.

### Header dan hero

- Header horizontal: logo kiri, navigasi tengah, tombol login dan CTA kanan.
- Hero dua kolom: copy utama di kiri, susunan kartu visual produk di kanan.
- Headline besar multi-baris; sebagian frasa memakai kuning pucat, sisanya off-white.
- Badge status kecil di atas headline.
- Deskripsi ringkas, dua CTA (primer dan sekunder), lalu proof/trust cues.
- Visual hero menggabungkan grafik, gambar, dan panel ringkas; komposisinya tidak sepenuhnya grid kaku.

### Bagian produk dan fitur

- Mockup dashboard lebar menjadi bukti produk utama.
- KPI berada dalam kartu sejajar; ada chart, daftar vendor/renewal, status badge, alert, dan tombol integrasi.
- Feature section berisi beberapa kartu gambar + overlay UI + judul dan deskripsi.
- Bagian hasil memakai angka agregat besar, metrik ringkas, dan CTA.
- Footer berorientasi lead generation: kontak bisnis, newsletter, sosial, dan legal.

### Komponen yang berulang

- Pill badge/status.
- Tombol primer kuning dan tombol sekunder gelap ber-border.
- Card KPI/feature dengan radius besar.
- Divider horizontal.
- List row dengan ikon/avatar, metadata, nilai, dan status.
- Dashboard/browser frame.
- Card media dengan overlay.
- CTA di beberapa titik sepanjang halaman.

## Interpretasi desain

- Kuning memberi hierarki pada aksi komersial; mint menandai state aktif/positif; merah menandai risiko.
- Dark UI mengurangi noise pada dashboard yang padat dan memberi kesan premium/enterprise.
- Whitespace, headline besar, dan urutan hero → product proof → features → results → contact mengikuti funnel SaaS.
- Radius, border, pill, dan warna status menghubungkan marketing page dengan aplikasi produk.
- Overlap pada hero memberi kesan modular dan kaya fitur, tetapi bisa menambah kompleksitas untuk portofolio jika tidak ada aset proyek yang cocok.

## Yang dapat dipindahkan ke portofolio

- Dark canvas dengan satu aksen hangat yang hemat.
- Headline editorial besar dengan fokus visual yang jelas.
- Eyebrow uppercase ber-tracking untuk metadata, bukan paragraf.
- Card charcoal, border halus, radius konsisten, dan section spacing lapang.
- Hero dua kolom hanya bila ada foto/artefak yang benar-benar mendukung cerita profesional.
- Project media sebagai bukti utama; susun konteks, peran, dan hasil dekat dengan media.
- Warna status dipakai konsisten dan tidak menjadi satu-satunya pembawa makna.
- CTA dengan kontras yang jelas serta hierarki primer/sekunder.

## Yang tidak boleh disalin mentah

- Logo/wordmark, nama Observ, tulisan, data, screenshot produk, angka penghematan, jumlah pelanggan, klaim ROI, trust badge, atau integrasi.
- Copy, struktur sales funnel, newsletter, formulir booking demo, dan istilah subscription/renewal/vendor bila tidak relevan dengan pemilik portofolio.
- KPI palsu untuk memenuhi visual. Portofolio hanya boleh menampilkan angka yang punya sumber dan disetujui.
- Dashboard palsu untuk dekorasi. Gunakan artefak proyek aktual atau representasi yang jelas dilabeli sebagai mockup.

## Adaptasi urutan konten

| Referensi SaaS | Adaptasi portofolio yang mungkin |
|---|---|
| Hero value proposition | Identitas, fokus kerja, ringkasan faktual, CTA kontak/profil |
| Dashboard product proof | Proyek unggulan / artefak kerja yang diizinkan |
| Feature cards | Proyek lain atau ringkasan proses/keahlian berbasis bukti |
| Aggregate savings / ROI | Hasil proyek terverifikasi; bila tiada, tampilkan scope atau kontribusi tanpa angka palsu |
| Sales contact/newsletter | Kontak dan tautan profesional yang disetujui |

Adaptasi ini hipotesis. Susunan final bergantung pada profil LinkedIn, proyek nyata, audiens, dan CTA yang dikonfirmasi.

## Arahan token sementara

`DESIGN.md` menerjemahkan arah yang terlihat menjadi satu set awal: background charcoal, foreground off-white, primary warm yellow, accent mint, muted gray, border charcoal, tipografi sans-serif, radius besar, dan spacing longgar. Jangan menganggap warna tersebut nilai pixel-exact. Uji kontras aktual setiap pasangan foreground/background, termasuk focus dan state tombol, sebelum implementasi.

## Batasan analisis

- Hanya screenshot landing page tersedia; tidak ada URL sumber live untuk memeriksa interaksi, breakpoint, animasi, atau state.
- Screenshot panjang menampilkan halaman desktop; perilaku mobile tidak dapat dipastikan dari gambar.
- Estimasi warna/ukuran bersifat persepsi visual, bukan sampling piksel/ukuran DOM.
- Materi profil dan proyek portofolio belum diberikan, jadi tidak ada keputusan konten final.

## Sumber untuk pendekatan implementasi

- shadcn/ui, [Theming](https://ui.shadcn.com/docs/theming) — token semantik berbasis CSS variables; komponen memakai nama seperti `background`, `foreground`, `primary`, `muted`, `border`.
- Tailwind CSS, [Theme variables](https://tailwindcss.com/docs/theme) — `@theme` mendefinisikan token yang juga menghasilkan utility classes.
- shadcn/ui, [Tailwind v4](https://ui.shadcn.com/docs/tailwind-v4) — pemetaan token CSS dengan `@theme inline`.
- W3C Design Tokens Community Group, [Format Module 2025.10](https://www.w3.org/community/reports/design-tokens/CG-FINAL-format-20251028/) — laporan Community Group final, bukan W3C Standard; status dan batasan penting untuk keputusan format token.
- Google, [DESIGN.md open spec repository](https://github.com/google-labs-code/design.md) — format spesifikasi visual yang dipakai sebagai dokumentasi agent-facing untuk token dan aturan.
