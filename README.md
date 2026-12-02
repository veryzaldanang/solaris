# SOLARIS

**Solar Investment and Techno-Economic Analysis System**

[Bahasa Indonesia](#bahasa-indonesia) · [English](#english)

**Aplikasi / App:** https://veryzaldanang.github.io/solaris/ · [English version](https://veryzaldanang.github.io/solaris/?lang=en)

---

## Bahasa Indonesia

Aplikasi web untuk kajian awal kelayakan teknoekonomi PLTS (Pembangkit Listrik Tenaga Surya) skala utilitas. Prototipe ini dibuat untuk mata kuliah Praktik Keinsinyuran. Modelnya transparan dan semua asumsinya bisa diubah.

### Fitur

- Perhitungan kapasitas DC/AC, kebutuhan lahan, dan CAPEX
- Proyeksi arus kas tahunan, NPV, IRR, LCOE, simple payback, dan discounted payback
- Pemeriksaan kriteria kelayakan (NPV, IRR terhadap target, payback)
- Analisis sensitivitas (diagram tornado) dan skenario pesimistis/dasar/optimistis
- Simpan dan bandingkan beberapa skenario
- Aspek K3L: biaya K3 dan pengelolaan lingkungan masuk ke arus kas, plus indikator emisi CO2 yang dihindari, kebutuhan air, limbah modul, dan lahan
- Dashboard emisi karbon: CO2 yang dihindari per tahun dan kumulatif (bruto dan neto setelah emisi siklus hidup), waktu balik karbon, dan sensitivitas faktor emisi jaringan
- Pemilihan lokasi lewat peta, dengan data radiasi matahari (PSH) dari NASA POWER
- Ekspor proyeksi arus kas ke CSV dan laporan studi kelayakan ke PDF
- Dua bahasa: tombol ID / EN di samping tombol laporan mengganti seluruh tampilan dan laporan PDF (format angka ikut menyesuaikan)

### Cara menjalankan

Aplikasinya hanya satu file HTML tanpa proses build.

- **Online:** buka https://veryzaldanang.github.io/solaris/
- **Lokal:** buka `index.html` di browser modern (Chrome, Edge, Firefox).

Perhitungan tetap jalan tanpa internet. Koneksi internet dibutuhkan untuk peta detail, pencarian lokasi, dan data radiasi matahari.

### Layanan eksternal

| Layanan | Kegunaan |
|---|---|
| [NASA POWER](https://power.larc.nasa.gov/) | Data klimatologi radiasi matahari |
| [Nominatim / OpenStreetMap](https://nominatim.openstreetmap.org/) | Pencarian nama lokasi |
| [OpenFreeMap](https://openfreemap.org/) | Peta vektor online |

Tidak ada API key yang dipakai. Skenario dan asumsi hanya disimpan di `localStorage` browser pengguna dan tidak dikirim ke server mana pun.

Nominatim punya [kebijakan penggunaan](https://operations.osmfoundation.org/policies/nominatim/) (maksimal 1 permintaan per detik). Aplikasi ini cocok untuk penggunaan ringan, bukan pemakaian massal.

### Batasan

Hasil aplikasi ini adalah **kajian awal untuk penyaringan**, bukan dasar keputusan investasi. Data radiasi dari NASA POWER perlu diverifikasi dengan data lokasi. Perhitungan dilakukan sebelum pajak dan pembiayaan.

### Lisensi

Kode SOLARIS dirilis dengan lisensi MIT (lihat [LICENSE](LICENSE)). File HTML juga menyertakan library pihak ketiga dengan lisensinya masing-masing (lihat [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)).

---

## English

A web app for preliminary techno-economic feasibility studies of utility-scale solar PV plants. This prototype was built for a Professional Engineering Practice course. The model is transparent and every assumption can be changed.

### Features

- DC/AC capacity, land requirement and CAPEX sizing
- Annual cash-flow projection, NPV, IRR, LCOE, simple payback and discounted payback
- Feasibility criteria check (NPV, IRR against target, payback)
- Sensitivity analysis (tornado chart) and pessimistic/base/optimistic scenarios
- Save and compare multiple scenarios
- Health, Safety and Environment (HSE): OHS and environmental management costs enter the cash flow, plus indicators for CO2 avoided, water demand, module waste and land use
- Carbon emissions dashboard: CO2 avoided per year and cumulatively (gross, and net of life-cycle emissions), carbon payback time, and grid emission factor sensitivity
- Location picking on a map, with solar irradiation data (PSH) from NASA POWER
- Export the cash-flow projection to CSV and a feasibility study report to PDF
- Bilingual: the ID / EN button next to the report button switches the whole interface and the PDF report (number formats follow the language)

### Running the app

The app is a single HTML file with no build step.

- **Online:** open https://veryzaldanang.github.io/solaris/?lang=en
- **Locally:** open `index.html` in a modern browser (Chrome, Edge, Firefox).

Calculations work offline. An internet connection is needed for the detailed map, location search and solar irradiation data.

### External services

| Service | Purpose |
|---|---|
| [NASA POWER](https://power.larc.nasa.gov/) | Solar irradiation climatology |
| [Nominatim / OpenStreetMap](https://nominatim.openstreetmap.org/) | Place-name search |
| [OpenFreeMap](https://openfreemap.org/) | Online vector map |

No API keys are used. Scenarios and assumptions are stored only in the user's browser `localStorage` and are never sent to a server.

Nominatim has a [usage policy](https://operations.osmfoundation.org/policies/nominatim/) (at most one request per second). The app suits light use, not heavy traffic.

### Limitations

Results are a **preliminary screening study**, not a basis for investment decisions. NASA POWER irradiation data should be verified against site data. Calculations are before tax and financing.

### License

SOLARIS code is released under the MIT License (see [LICENSE](LICENSE)). The HTML file also bundles third-party libraries under their own licenses (see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)).
