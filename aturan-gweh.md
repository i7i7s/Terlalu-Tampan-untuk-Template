# Aturan Gweh (Terlalu Tampan untuk Template)

Aturan desain UI/UX pribadi. Dipakai agent (Claude Code dll.) setiap kali membuat atau merapikan website/app. Bagian bertanda *belum diisi* dilewati dulu sampai diisi.

## Cara pakai

1. Baca bagian aturan yang relevan dengan pekerjaan.
2. Terapkan aturan, lalu sebutkan singkat aturan mana yang dipakai.
3. Cek hasil dengan checklist di bawah, termasuk tampilan mobile dan desktop.
4. Kalau permintaan bertentangan dengan aturan, tanyakan dulu sebelum mengubahnya.

## Prinsip utama

- Hasil tidak boleh terlihat seperti vibecode generik ("AI slop"): spacing template, warna generik, font yang itu-itu saja.
- Setiap keputusan visual (warna, font, jarak) harus punya alasan, bukan sekadar default.
- Rapi dulu, baru dekoratif. Hierarki yang jelas lebih penting daripada efek.
- Satu halaman, satu tujuan, satu CTA yang jelas.

## Warna

*belum diisi*

## Tipografi (font, ukuran, bobot, line-height)

*belum diisi*

## Spacing dan layout

*belum diisi*

## Komponen (tombol, kartu, form, navigasi)

- Form punya validasi dan proteksi spam.
- Satu CTA utama per halaman, lainnya jelas lebih rendah hierarkinya.

## Animasi dan motion

*belum diisi*

## Yang dilarang

- Spacing, warna, dan font bawaan template yang tidak dipilih dengan sengaja.
- Secret atau API key di frontend.
- Gambar tanpa alt text dan tanpa kompresi.
- Link rusak dan halaman 404 bawaan.

## Skill pendukung (referensi)

Lempar repo ke agent, lalu suruh pakai sesuai kebutuhan. Jangan aktifkan semuanya sekaligus.

| Skill | Dipakai untuk |
|---|---|
| taste skill | Memberi taste lewat referensi gambar dan pengecekan di browser |
| impeccable | Audit dan kritik UI sebelum deploy |
| emil skills | UI dan animasi lebih halus, tidak terasa template |
| unslop | Memperbaiki spacing, warna, dan hierarki hasil vibecode |
| stitch skills | Skill MCP Stitch (Google Labs) untuk UI lebih rapi |

## Checklist sebelum selesai

Desain:

- [ ] Semua aturan di atas sudah dicek pada layar yang dibuat atau diubah.
- [ ] Tidak ada elemen yang melanggar bagian "Yang dilarang".
- [ ] Hasil dicek di lebar mobile dan desktop.
- [ ] Kontras warna lolos dan hierarki jelas.

Sebelum launch:

- [ ] Privacy policy
- [ ] Terms & conditions
- [ ] Tidak ada secret di frontend
- [ ] HTTPS dipaksa
- [ ] Cookie consent banner
- [ ] Meta title dan description
- [ ] Social preview image
- [ ] Favicon
- [ ] Sitemap dan robots.txt
- [ ] Alt text pada semua gambar
- [ ] Gambar dikompres
- [ ] Kecepatan load dicek
- [ ] Kontras warna diperbaiki
- [ ] Responsif di mobile
- [ ] Halaman 404 kustom
- [ ] Tidak ada link rusak
- [ ] Validasi form
- [ ] Proteksi spam
- [ ] Analytics terpasang
- [ ] Satu CTA yang jelas
