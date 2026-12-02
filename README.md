# SOLARIS

**Solar Investment and Techno-Economic Analysis System**: aplikasi web untuk kajian awal kelayakan teknoekonomi PLTS (Pembangkit Listrik Tenaga Surya) skala utilitas.

Prototipe ini dibuat untuk mata kuliah Praktik Keinsinyuran. Modelnya transparan dan semua asumsinya bisa diubah.

## Fitur

- Perhitungan kapasitas DC/AC, kebutuhan lahan, dan CAPEX
- Proyeksi arus kas tahunan, NPV, IRR, LCOE, simple payback, dan discounted payback
- Pemeriksaan kriteria kelayakan (NPV, IRR terhadap target, payback)
- Analisis sensitivitas (diagram tornado) dan skenario pesimistis/dasar/optimistis
- Simpan dan bandingkan beberapa skenario
- Aspek K3L: biaya K3 dan pengelolaan lingkungan masuk ke arus kas, plus indikator emisi CO2 yang dihindari, kebutuhan air, limbah modul, dan lahan
- Dashboard emisi karbon: CO2 yang dihindari per tahun dan kumulatif (bruto dan neto setelah emisi siklus hidup), waktu balik karbon, dan sensitivitas faktor emisi jaringan
- Dua bahasa: tombol ID / EN di kanan atas mengganti seluruh tampilan dan laporan PDF ke bahasa Inggris (format angka ikut menyesuaikan)
- Pemilihan lokasi lewat peta, dengan data radiasi matahari (PSH) dari NASA POWER
- Ekspor proyeksi arus kas ke CSV dan laporan studi kelayakan ke PDF

## Cara menjalankan

Aplikasinya hanya satu file HTML tanpa proses build.

- **Online:** buka https://veryzaldanang.github.io/solaris/
- **Lokal:** buka `index.html` di browser modern (Chrome, Edge, Firefox).

Perhitungan tetap jalan tanpa internet. Koneksi internet dibutuhkan untuk peta detail, pencarian lokasi, dan data radiasi matahari.

## Layanan eksternal

| Layanan | Kegunaan |
|---|---|
| [NASA POWER](https://power.larc.nasa.gov/) | Data klimatologi radiasi matahari |
| [Nominatim / OpenStreetMap](https://nominatim.openstreetmap.org/) | Pencarian nama lokasi |
| [OpenFreeMap](https://openfreemap.org/) | Peta vektor online |

Tidak ada API key yang dipakai. Skenario dan asumsi hanya disimpan di `localStorage` browser pengguna dan tidak dikirim ke server mana pun.

Nominatim punya [kebijakan penggunaan](https://operations.osmfoundation.org/policies/nominatim/) (maksimal 1 permintaan per detik). Aplikasi ini cocok untuk penggunaan ringan, bukan pemakaian massal.

## Batasan

Hasil aplikasi ini adalah **kajian awal untuk penyaringan**, bukan dasar keputusan investasi. Data radiasi dari NASA POWER perlu diverifikasi dengan data lokasi. Perhitungan dilakukan sebelum pajak dan pembiayaan.

## Lisensi

Kode SOLARIS dirilis dengan lisensi MIT (lihat [LICENSE](LICENSE)). File HTML juga menyertakan library pihak ketiga dengan lisensinya masing-masing (lihat [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)).
