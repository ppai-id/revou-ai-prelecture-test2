# PRD — Website Portofolio Personal

- **Status:** Build-ready implementation contract; content review still required before publication
- **Repo:** `ppai-id/revou-ai-prelecture-test2`
- **Riset pendukung:** [`hasil-riset.md`](hasil-riset.md)

## 1. Ringkasan produk

Website publik yang memperkenalkan seorang profesional, menunjukkan bukti pekerjaannya melalui proyek/studi kasus, dan memudahkan pengunjung mengambil langkah lanjutan seperti menghubungi pemilik atau membuka profil profesional.

Identitas orang, bidang/target peran, pengalaman, proyek, dan klaim belum ditetapkan. Pemilik akan memberi URL LinkedIn serta URL tema/design system kemudian. Semua konten personal dan keputusan visual menunggu verifikasi dari sumber dan persetujuan pemilik.

## 2. Masalah dan peluang

Pengunjung portofolio perlu cepat memahami siapa pemilik situs, hal apa yang dapat ia kerjakan, dan bukti apa yang mendukung klaim tersebut. Informasi yang tercecer, proyek tanpa konteks, kontribusi yang kabur, atau kontak yang sulit ditemukan menghambat penilaian dan tindak lanjut.

## 3. Goals

1. Membantu audiens memahami identitas dan proposisi profesional pemilik dengan cepat.
2. Menyediakan bukti kerja yang dapat dipindai dan ditelusuri lebih dalam.
3. Menjelaskan kontribusi pribadi secara jujur, terpisah dari kontribusi tim.
4. Memberi jalur jelas menuju kontak atau profil profesional yang disetujui.
5. Menjaga konten dapat digunakan di mobile, keyboard, dan teknologi bantu.
6. Menjadi fondasi yang mudah diperbarui setelah profil dan referensi desain tersedia.

### Bukan goals MVP

- Menentukan profesi, audiens, niche, atau tone tanpa sumber dari pemilik.
- Membuat akun/login, CMS khusus, dashboard, blog, atau fitur interaktif kompleks.
- Menambahkan formulir/backend jika tautan kontak sederhana sudah mencukupi.
- Mengoptimalkan ranking atau menjanjikan hasil rekrutmen/konversi tertentu.
- Menetapkan palet warna, tipografi, layout, animasi, atau design system sebelum referensi visual diberikan.

## 4. Pengguna dan jobs-to-be-done

### Audiens awal (hipotesis untuk divalidasi)

- Recruiter atau hiring manager yang menilai kandidat.
- Klien/kolaborator potensial yang ingin menilai kecocokan keahlian.
- Pengunjung yang datang melalui profil LinkedIn atau tautan langsung.

### Kebutuhan utama

> Saat membuka portofolio, saya ingin cepat memahami keahlian pemilik, melihat bukti proyek yang relevan, mengetahui kontribusi dan hasilnya, lalu dapat menghubunginya tanpa menebak-nebak.

Audiens dan prioritas final harus dikonfirmasi setelah profil LinkedIn serta tujuan pemilik diperiksa.

## 5. Struktur informasi yang diusulkan

Struktur konten ini tidak menetapkan tampilan atau layout visual.

1. **Identitas / ringkasan** — nama, label profesional yang tervalidasi, ringkasan singkat, dan satu aksi utama.
2. **Tentang / pengalaman** — latar relevan yang telah diverifikasi; tidak wajib jika tidak membantu tujuan.
3. **Proyek terpilih** — kartu/ringkasan berisi konteks, kontribusi, dan tautan studi kasus.
4. **Studi kasus proyek** — halaman atau bagian detail dengan struktur konsisten (lihat §6).
5. **Keahlian** — hanya kemampuan yang memiliki bukti dari sumber atau konfirmasi pemilik.
6. **Kontak / tautan profesional** — cara kontak dan URL yang disetujui.
7. **Footer** — identitas seperlunya, tautan penting, dan tahun bila relevan.

Jumlah proyek dan apakah studi kasus berupa halaman terpisah atau bagian di satu halaman belum diputuskan. Pilih berdasarkan jumlah/kedalaman materi setelah sumber diterima.

### Struktur repo (rekomendasi, bukan tugas implementasi saat ini)

```text
project/
├── README.md
├── AGENTS.md
├── context/
│   ├── project-brief.md
│   ├── brand-guidelines.md
│   ├── copy-style.md
│   ├── sources.md
│   ├── decisions.md
│   └── handoff.md
├── references/
├── assets/
├── output/
│   └── index.html
└── .gitignore
```

Buat folder/file tersebut hanya saat kebutuhan dan sumbernya tersedia. Catat sumber, fakta terverifikasi, keputusan, serta hal belum terjawab di file konteks terkait. Jangan commit materi privat atau berhak cipta yang tidak perlu.

## 6. Pola studi kasus

Setiap studi kasus memakai bagian yang relevan, bukan memaksakan data yang tidak ada:

- Ringkasan proyek dan konteks/tantangan.
- Tujuan atau ukuran keberhasilan yang digunakan.
- Peran, tanggung jawab, kolaborator, dan batas kontribusi pribadi.
- Proses, keputusan penting, dan alternatif yang dipertimbangkan.
- Artefak/bukti yang boleh dipublikasikan.
- Hasil/dampak dengan sumber dan konteks metrik; bila tidak terukur, jelaskan batasnya.
- Pembelajaran atau langkah berikutnya.

## 7. User journeys dan UX

### Journey A — penilaian cepat

Landing → memahami identitas/keahlian → memindai proyek → membuka tautan proyek relevan → kontak/profil.

### Journey B — validasi mendalam

Landing atau tautan langsung → membuka studi kasus → memahami masalah, kontribusi, proses, dan hasil → memeriksa bukti/tautan → menghubungi pemilik.

### Prinsip UX

- Buat identitas, proyek, dan kontak mudah ditemukan.
- Susun konten agar mudah dipindai, dengan label tautan yang menyebut tujuan.
- Sajikan konteks dan kontribusi bersama visual proyek, bukan gambar tanpa penjelasan.
- Jangan mengarang klaim, metrik, testimoni, pengalaman, atau atribusi.
- Jangan biarkan visual/animasi mengganggu pemahaman atau akses konten.
- Sediakan pengalaman yang tetap masuk akal di layar kecil, keyboard, dan teknologi bantu.

## 8. Persyaratan fungsional MVP

- **FR-01:** Menampilkan ringkasan profesional berdasarkan fakta yang disetujui pemilik.
- **FR-02:** Menampilkan proyek terpilih dengan konteks, kontribusi, dan tautan detail jika tersedia.
- **FR-03:** Menampilkan studi kasus dalam format konsisten dan membedakan kerja pribadi dari kerja tim.
- **FR-04:** Menyediakan navigasi ke bagian utama dan kontak/profil profesional.
- **FR-05:** Semua tautan eksternal dan kontak punya label serta tujuan jelas.
- **FR-06:** Konten inti tersedia sebagai teks HTML; gambar informatif memiliki alternatif teks yang sesuai.
- **FR-07:** Menampilkan title dan deskripsi halaman yang sesuai isi.
- **FR-08:** Tidak mengirim data pengunjung ke layanan pihak ketiga tanpa inventaris dan alasan yang jelas.
- **FR-09:** Menyediakan keadaan berhasil/gagal yang dipahami bila formulir kelak dipilih; formulir belum menjadi kebutuhan MVP.

## 9. Persyaratan mutu dan acceptance criteria

### Aksesibilitas

Target proyek WCAG 2.2 AA; wajib verifikasi manual dan otomatis sebelum mengklaim kesesuaian.

- Semua alur utama dapat dijalankan dengan keyboard, fokus terlihat dan logis, tanpa trap.
- Kontras minimal 4.5:1 untuk teks normal dan 3:1 untuk teks besar pada kombinasi yang dipakai.
- Reflow tanpa scroll dua arah yang tidak perlu pada lebar 320 CSS px; uji pembesaran 400% pada viewport setara 1280 CSS px.
- Target pointer minimal 24 × 24 CSS px atau pengecualian WCAG yang sah.
- Heading, landmark, tautan, dan teks alternatif diperiksa manual; nama tautan menjelaskan tujuan.

### Responsivitas

- Uji lebar 320, 375, 768, dan 1280 CSS px, potret dan lanskap.
- Tidak ada overflow horizontal yang tidak perlu; konten dan aksi utama tetap tersedia.
- Fungsi tidak mensyaratkan hover.

### SEO dan performa

- Title unik dan akurat; meta description merangkum isi aktual.
- Teks proyek dan profil dapat dibaca crawler; tautan utama memiliki `href` valid.
- Target Core Web Vitals “baik” di persentil ke-75 bila data lapangan tersedia: LCP ≤ 2.5 detik, INP ≤ 200 ms, CLS ≤ 0.1, diukur terpisah untuk mobile dan desktop. Hasil lab digunakan untuk diagnosis.

### Privasi dan teknis

- Semua tautan diuji; tidak ada mixed content pada situs publik.
- Inventaris formulir, analitik, embed, font, cookie/storage, dan request pihak ketiga sebelum peluncuran.
- Tidak meminta data sensitif yang tidak diperlukan; tidak memasukkan data pribadi ke URL.
- Konten inti tetap dapat ditemukan saat JavaScript gagal bila tidak bergantung pada fitur yang memerlukannya.

Rincian sumber dan pembeda antara standar dan rekomendasi tercatat di [`hasil-riset.md`](hasil-riset.md). Acceptance di atas adalah target proyek; kewajiban hukum privasi bergantung yurisdiksi dan belum ditetapkan.

## 10. Konten, sumber, dan validasi

Sumber yang ditunggu:

- URL LinkedIn profil orang yang portofolionya akan dibuat.
- URL tema/design system untuk arahan UI (nanti; tidak menghambat PRD ini).
- Materi proyek, CV, situs/artefak, atau koreksi pemilik bila tersedia.

Untuk setiap klaim personal, simpan rujukan dan status (terverifikasi / perlu konfirmasi). Jangan menganggap LinkedIn sebagai izin untuk menyalin seluruh konten atau mengambil data yang tidak relevan. Konfirmasi teks, metrik, foto, hak publikasi, serta kontak kepada pemilik sebelum tayang.

## 11. Kontrak implementasi (disetujui)

### Sitemap dan route

- `RTE-01`: Implementasikan route multipage `/`, `/about`, `/experience`, `/work`, `/contact`; setiap route dapat dibuka langsung dan melalui navigasi bersama.
- `RTE-02`: Active navigation state, page title, heading utama unik, dan tautan lintas halaman sesuai copy di [`website-copy.md`](website-copy.md). Tidak ada route halaman studi kasus sampai konten terverifikasi tersedia.

### Stack dan motion

- Gunakan shadcn/ui dan Tailwind CSS v4, mengikuti setup/dependencies yang sudah ada di repo; jangan mengganti stack tanpa alasan teknis dan persetujuan.
- Gunakan anime.js hanya untuk motion dekoratif/subtle. Hormati `prefers-reduced-motion`: pada reduce, animasi dinonaktifkan atau dipersingkat tanpa menyembunyikan konten maupun menghambat interaksi. Hindari animasi wajib untuk memahami konten.

### Foto profil

- Sumber yang disetujui: `/Users/user/Documents/ChatGPT/Materi AI/Hanif-PP-480p.png`; salin identik ke `public/images/hanif-profile.png`.
- Gunakan gambar hanya pada konteks yang sesuai; alt informatif singkat menyebut Muhammad Hanifa K. bila foto informatif, atau alt kosong jika benar-benar dekoratif. Pastikan file berhasil dimuat, rasio tidak terdistorsi, dan dimensi/responsive sizing tidak menyebabkan layout shift besar.

### Kriteria penerimaan terukur

- **AC-ROUTE-01:** Lima route sitemap merespons langsung (HTTP 200 pada server preview/deployment) dan navigasi internal mengarah tepat; uji semua route melalui browser.
- **AC-RESP-01:** Uji viewport 320, 375, 768, 1280 CSS px; tak ada overflow horizontal yang tidak perlu, konten/CTA tersedia, dan operasi tidak bergantung pada hover.
- **AC-A11Y-01:** Target WCAG 2.2 AA: semua kontrol utama keyboard-operable, fokus terlihat, landmark/heading semantik, nama tautan jelas, kontras minimal 4.5:1 teks normal/3:1 teks besar. Jalankan pemeriksaan otomatis dan audit keyboard/manual; catat temuan, jangan klaim konformitas tanpa bukti.
- **AC-MOTION-01:** Periksa mode normal dan `prefers-reduced-motion: reduce`; mode reduce tidak memutar motion dekoratif dan tidak menghilangkan informasi atau membatasi interaksi.
- **AC-IMAGE-01:** `public/images/hanif-profile.png` ada, dapat dimuat pada Home, alt sesuai konteks, tidak pecah pada ukuran uji, dan tidak terdistorsi.
- **AC-PRIV-01:** Email serta LinkedIn tampil sebagai opsi kontak yang disetujui; email `mailto:mhanifakh@gmail.com`, LinkedIn URL sesuai copy. Tanpa form/analytics/embed/cookie/storage/permintaan pihak ketiga kecuali disetujui dan didokumentasikan; verifikasi request jaringan.
- **AC-COPY-01:** Jangan menerbitkan durasi pengalaman, tanggal/title bertentangan, placeholder, TODO, atau klaim/outcome tak terverifikasi. `/work` boleh menampilkan penjelasan netral bahwa materi belum tersedia, tetapi tak boleh render kartu proyek placeholder, nama klien/proyek, atau CTA studi kasus palsu.
- **AC-SEO-01:** Tiap route punya title unik dan akurat, meta description sesuai isi, satu H1, canonical/metadata hanya jika konfigurasi hosting mendukung; robots/indexing tidak mempromosikan halaman TODO. Teks utama berupa HTML yang dapat dibaca crawler.
- **AC-TEST-01:** Jalankan lint/typecheck/test yang tersedia di repo serta production build; seluruhnya harus exit 0. Tambahkan/verifikasi pemeriksaan route utama dan tautan jika harness proyek mendukung. Laporkan perintah dan hasil faktual; jangan mengklaim tes yang tidak dijalankan.

### Keputusan tersisa (tidak memblokir build)

- Konten bahasa final, tahun hak cipta, lokasi publik, detail pekerjaan bertanggal yang tumpang-tindih, dan project evidence tetap menunggu konfirmasi. Gunakan hanya copy aman yang tidak memuat klaim tersebut.
- Hosting, domain, dan analitik tidak ditetapkan; jangan menambahkan layanan eksternal secara implisit.

## 12. Risiko dan mitigasi

- **Sumber profil tidak lengkap/terbatas:** minta konfirmasi pemilik; tandai celah, jangan mengisi dengan asumsi.
- **Klaim atau metrik tidak akurat:** kaitkan klaim dengan bukti dan minta persetujuan sebelum publikasi.
- **Materi proyek rahasia atau hak publikasi tidak jelas:** jangan publikasikan sampai izin dan batas anonimisasi dipastikan.
- **Referensi desain bertentangan dengan aksesibilitas/keterbacaan:** pertahankan tujuan visual sejauh mungkin, tetapi jangan mengorbankan persyaratan aksesibilitas.
- **Data kontak/analytics menambah risiko privasi:** minimalkan data dan layanan; dokumentasikan pemrosesan yang diperlukan.

## 13. Kriteria siap lanjut ke desain/implementasi

- URL LinkedIn dan sumber pendukung tersedia dan isi yang digunakan sudah diverifikasi.
- Pemilik menyetujui positioning, fakta, proyek, kontribusi, dan CTA.
- URL tema/design system diterima sebelum keputusan visual final.
- Daftar proyek, izin aset, serta kebutuhan halaman/satu-halaman disepakati.
- Kriteria aksesibilitas, responsivitas, dan privasi masuk checklist verifikasi.
