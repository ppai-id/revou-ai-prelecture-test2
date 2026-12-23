# Hasil Riset — Website Portofolio Personal

## Ringkasan

Riset ini menyusun dasar UX dan kriteria mutu umum untuk portofolio personal profesional. Belum ada URL LinkedIn atau referensi tema/design system dari pemilik. Karena itu, riset tidak menetapkan persona, isi biografi, pilihan teknologi, maupun visual direction. URL sumber dicantumkan untuk verifikasi dan pendalaman.

## UX dan struktur informasi

- **Tujuan pembaca:** menilai kecocokan profesional, melihat bukti pekerjaan, lalu memilih langkah berikutnya. Konten dan deliverable perlu mudah dipindai; dekorasi tidak boleh mengaburkan bukti.
- **Alur utama:** memahami identitas dan bidang → melihat proyek terpilih → membuka studi kasus untuk memahami peran, proses, serta dampak → menghubungi atau membuka profil profesional.
- **Isi studi kasus yang disarankan:** konteks/masalah, tujuan, peran dan kontribusi pribadi, kolaborator, proses dan alternatif penting, hasil atau batas pengukuran, serta pembelajaran. Klaim harus punya dasar; jangan mengarang angka atau mengklaim kerja tim sebagai kerja individu.
- **Navigasi:** sederhana, dengan jalur jelas ke profil/tentang, proyek, dan kontak. Tautan dan CTA harus mengungkap tujuan.
- **Kredibilitas:** gunakan fakta terverifikasi, sumber atau bukti bila relevan, serta izin untuk materi yang dipublikasikan.
- **Anti-pattern:** galeri gambar tanpa konteks, klaim dampak tanpa bukti, navigasi ambigu, efek visual yang menutupi konten, tautan rusak, dan kontribusi yang tidak dibedakan dari kerja tim.

### Rekomendasi scope MVP

1. Ringkasan profesional berbasis fakta yang disetujui pemilik.
2. Proyek terpilih dengan konteks, peran, dan tautan ke studi kasus.
3. Template studi kasus yang membedakan kontribusi, proses, hasil, batasan, dan pembelajaran.
4. Navigasi dasar, tautan profil yang diberikan pemilik, dan CTA kontak yang jelas.
5. Verifikasi klaim, metrik, hak publikasi, dan tautan sebelum tayang.

## Aksesibilitas dan responsivitas

**Target proyek:** WCAG 2.2 Level AA. WCAG adalah standar; target kesesuaian ini menjadi kriteria proyek, bukan klaim bahwa situs sudah conformant. Otomasi saja tidak cukup untuk menyatakan kesesuaian; perlu pemeriksaan manual.

Kriteria penerimaan yang disarankan:

- Seluruh fungsi dapat dijalankan dengan keyboard; urutan fokus logis dan fokus terlihat; tidak ada keyboard trap.
- Kontras teks normal minimal 4.5:1 dan teks besar minimal 3:1 untuk pasangan warna yang digunakan, termasuk state interaktif yang relevan.
- Reflow pada lebar 320 CSS px tanpa scroll dua arah yang tidak diperlukan; uji pembesaran 400% pada viewport setara 1280 CSS px.
- Target pointer minimal 24 × 24 CSS px atau memenuhi pengecualian WCAG yang berlaku.
- Struktur heading dan landmark semantik; teks alternatif mengikuti tujuan gambar (alt informatif atau dekoratif dikosongkan).
- Uji ukuran 320, 375, 768, dan 1280 CSS px serta orientasi potret/lanskap. Ini matriks pengujian proyek, bukan ambang standar universal.
- Jangan membuat fungsi penting hanya tersedia saat hover.

## SEO dasar

- Beri halaman `title` unik, ringkas, dan akurat, serta meta description yang merangkum konten aktual.
- Pastikan informasi penting tersedia sebagai teks HTML dan tautan navigasi penting memakai `href` valid.
- Sitemap bersifat opsional; membantu penemuan URL, tetapi bukan prasyarat indeksasi atau jaminan crawling.
- Panduan SEO Google adalah rekomendasi, bukan jaminan peringkat.

## Performa

Target Core Web Vitals kategori “baik” pada persentil ke-75, dibedakan antara mobile dan desktop:

- LCP ≤ 2.5 detik
- INP ≤ 200 ms
- CLS ≤ 0.1

Nilai lapangan dipakai bila data mencukupi; hasil lab berguna untuk diagnosis, bukan pengganti data lapangan. Tetapkan dimensi atau rasio aspek media untuk mengurangi pergeseran layout. Target ini rekomendasi kualitas web, bukan jaminan ranking.

## Privasi dan ketahanan teknis

- Inventaris formulir, analitik, embed, font, penyimpanan browser, dan permintaan pihak ketiga; catat data yang dikirim, tujuan, penerima, dan masa simpan.
- Minimalkan data yang dikumpulkan. Form kontak tidak meminta informasi sensitif yang tidak dibutuhkan; jangan menaruh data pribadi di URL.
- Jangan menganggap banner cookie selalu wajib; kebutuhan bergantung pada teknologi dan hukum yang berlaku. Riset ini belum menentukan yurisdiksi hukum khusus dan bukan nasihat hukum.
- Gunakan HTTPS untuk situs publik dan alur yang mengirim data; hindari mixed content.
- Uji seluruh tautan dan alur kontak, termasuk keadaan sukses/gagal yang dapat dipahami.
- Sebisa mungkin, konten inti tetap dapat ditemukan saat JavaScript tidak aktif atau gagal.

## Batasan riset

Subagent melaporkan ekstraksi isi beberapa laman sumber gagal. URL dan ringkasan sumber berasal dari hasil penelusuran resmi yang tersedia, sehingga sebelum implementasi, verifikasi kembali isi dan versi sumber. Riset privasi belum memeriksa hukum yurisdiksi tertentu.

## Sumber

### UX dan konten

- Nielsen Norman Group, [5 Steps to Creating a UX-Design Portfolio](https://www.nngroup.com/articles/ux-design-portfolios?lm=what-makes-effective-ux-leader&pt=youtubevideo) — tanggal publikasi tidak tampil dalam penelusuran.
- Google Search Central, [Creating Helpful, Reliable, People-First Content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) — panduan konten, bukan standar hukum.

### Aksesibilitas

- W3C, [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/).
- W3C, [Understanding Success Criterion 1.4.3: Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).
- W3C, [Understanding Success Criterion 1.4.10: Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html).
- W3C, [Understanding Success Criterion 2.1.1: Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html).
- W3C, [Understanding Success Criterion 2.5.8: Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html).

### SEO dan performa

- Google Search Central, [SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide).
- Google Search Central, [Get started with Google Search](https://developers.google.com/search/docs/fundamentals/get-started-developers).
- Google Search Central, [Build and submit a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).
- Google Search Central, [Understanding Core Web Vitals and Google search results](https://developers.google.com/search/docs/appearance/core-web-vitals).
- web.dev, [Web Vitals](https://web.dev/articles/vitals).
