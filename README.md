# Misi SITL Cepat

Tugasnya: bikin satu misi otomatis di simulator (Mission Planner + SITL, model Plane): takeoff, terbang ke titik 200 m dari titik lepas landas, muter minimal satu lap, lalu balik dan landing di titik lepas landas. Yang dinilai total waktu misi, dengan syarat misinya sah.

Patokannya sengaja lambat: loiter 480 detik, radius 80 m, kecepatan 10,5 m/s. Di repo ini aku bikin versi yang lebih cepat dan nulis alasannya, termasuk kesalahan yang ketemu waktu dites.

## Isi folder

```
.
├── README.md
├── cepat.waypoints   # misinya
└── cepat.param       # parameternya
```

## Isi misi

| # | Perintah | Keterangan |
|---|----------|------------|
| 0 | Home | -7.5892958, 110.8660817, alt 97,54 m |
| 1 | `TAKEOFF` | pitch 15°, naik ke 20 m |
| 2 | `DO_CHANGE_SPEED` | airspeed 16 m/s |
| 3 | `LOITER_TURNS` | 1 putaran, radius 70 m, di titik 200 m ke utara home |
| 4 | `LAND` | di koordinat home |

Parameter yang beda dari patokan: `AIRSPEED_CRUISE` 16 m/s, `WP_LOITER_RAD` 70 m, dan `TKOFF_THR_MAX` 60. Sisanya (fence, `ROLL_LIMIT_DEG`, `WP_RADIUS`, dll) sama persis.

## Kenapa lebih cepat

1. **Loiter-nya kebanyakan.** Satu lap di 10,5 m/s dan radius 80 m cuma sekitar 48 detik, tapi patokan muter 480 detik, sekitar 10 lap, padahal syaratnya minimal satu. `LOITER_TIME` aku ganti `LOITER_TURNS` dengan 1 putaran. Ini penghematan terbesar, kira-kira 430 detik.
2. **Terbang lebih cepat.** 16 m/s dibanding 10,5 m/s, jadi pergi-pulang 2 × 200 m turun dari sekitar 38 detik ke sekitar 25 detik.
3. **Sudut bank dipakai.** Patokan hanya miring sekitar 8° padahal batasnya 30°. Radius belok untuk kecepatan `v` dan bank `φ` kira-kira `v² / (g · tan φ)`, jadi pesawat bisa dibelokkan jauh lebih rapat dan lebih cepat.
4. **Ada titik optimum kecepatan.** Waktu lap = `2πR / v`. Kalau bank dijaga tetap, `R` naik dengan `v²`, jadi waktu lap naik kalau kecepatan naik, sementara waktu terbang lurus `400 / v` turun. Jumlahnya paling kecil di kecepatan menengah, bukan yang paling tinggi.

## Percobaan sebelumnya

**Percobaan 1 (18 m/s, radius 70, tanpa `DO_CHANGE_SPEED`): gagal.**
- Airspeed setelah takeoff sampai 22–27 m/s, bukan 18. Takeoff memakai throttle penuh, dan kecepatan target baru berlaku setelah takeoff selesai.
- Di kecepatan segitu radius belok pesawat jauh lebih besar dari 70 m, jadi pesawat melebar sampai sekitar 360 m dari home dan kena fence (`FENCE_RADIUS` 350). Log: "Circle fence breached", mode pindah ke RTL, misi berhenti.

**Percobaan 2 (ditambah `DO_CHANGE_SPEED` 18): jalan sampai landing, tapi tidak sah.**
- `DO_CHANGE_SPEED` dieksekusi, loiter selesai ("Loiter orbits complete"), landing berjalan, tidak ada fence breach. Takeoff sampai touchdown sekitar 88 detik.
- Tapi home SITL ternyata di -7.5892958, 110.8660817, sedangkan titik LAND di berkas misi berjarak 91 m dari situ. Pesawat mendarat sekitar 110 m dari tempat lepas landas, dan titik loiter hanya 140 m dari home, bukan 200 m. Jadi waktu 88 detik tadi tidak bisa dipakai.
- Pesawat tetap sempat melesat sampai 343 m dari home (7 m dari fence), karena airspeed baru turun mendekati target sekitar 14 detik setelah takeoff. Dengan titik loiter yang benar-benar 200 m, kemungkinan besar kena fence lagi.
- Radius loiter yang terukur dari trek GPS sekitar 80 m dengan roll menempel di batas 30°, bukan 70 m dengan bank 25° seperti hitunganku. Asumsi margin bank-ku salah.

**Yang aku ubah**
- Home dan titik LAND disamakan dengan posisi asli SITL, dan titik loiter dihitung ulang 200 m dari situ.
- Kecepatan diturunkan ke 16 m/s. Radius belok naik dengan kuadrat kecepatan, jadi turun dari 18 ke 16 m/s memperkecil radius belok sekitar 20%, dan pesawat lebih mudah menangkap lingkaran 70 m.
- `TKOFF_THR_MAX` 60 supaya throttle saat takeoff tidak penuh dan pesawat tidak melesat ke 27 m/s. Awalnya ini hipotesis (aku menduga 27 m/s itu kecepatan maksimum model pada throttle penuh), dan di run berikutnya terbukti: airspeed puncak saat takeoff turun dari sekitar 27 m/s jadi 20,6 m/s.
- Ketinggian turun ke 20 m supaya fase takeoff berthrottle tinggi lebih pendek.
- Versi 16 m/s mungkin sedikit lebih lambat dari 18 m/s, tapi misinya sah, dan itu syarat penilaiannya.

## Hasil run versi ini

Satu run di SITL, home di -7.589296, 110.8660818 (cocok dengan berkas misi), tanpa angin (`SIM_WIND_SPD` 0).

| Fase | Waktu |
|---|---|
| Takeoff (mulai bergerak sampai 20 m) | ± 7,5 s |
| Menuju titik loiter dan masuk lingkaran | ± 24 s |
| Satu lap di lingkaran | ± 30 s |
| Approach, flare, dan touchdown | ± 14 s |
| **Total, takeoff mulai sampai touchdown** | **± 76 s** |

Hal yang terukur dari log:
- Misi sah: mode tetap AUTO, tidak ada fence breach, "Loiter orbits complete" muncul, dan pesawat mendarat 16,3 m dari titik LAND.
- `TKOFF_THR_MAX` 60 terbaca (nilainya 60 di log), airspeed puncak saat takeoff 20,6 m/s.
- Radius loiter yang terbang sekitar 78 m, bukan 70 m, dengan roll sekitar 24–26° dan airspeed sekitar 16 m/s.
- Pesawat masih melebar saat masuk lingkaran: jarak maksimum dari home 313,5 m, jadi **sisa margin ke fence cuma sekitar 36 m**. Itu bagian paling rawan kalau parameter diubah lagi.
- Fase masuk lingkaran (± 24 s) hampir sama lamanya dengan satu lap itu sendiri, jadi bagian ini yang paling layak dioptimalkan nanti.

## Cara menjalankan

1. **Pastikan home sama dengan berkas misi.** Jalankan SITL model Plane, lalu bandingkan posisi pesawat sebelum arm dengan baris 0 di `cepat.waypoints` (-7.5892958, 110.8660817). Cara gampangnya: di Mission Planner, **Flight Data**, lihat lat/lon pesawat di HUD atau panel status.
   - Kalau beda, ganti koordinat di berkas misi (lihat [Kalau home berubah](#kalau-home-berubah)) sebelum lanjut.
2. **Config → Full Parameter List → Load from file** → `cepat.param` → **Write Params**. Kalau Mission Planner bilang ada parameter yang tidak ditemukan (misalnya `TKOFF_THR_MAX`), catat, jangan abaikan.
3. **Plan → Load WP File** → `cepat.waypoints` → **Write WPs**.
4. Arm, mode **AUTO**. Jangan mengunduh log atau menyentuh pesawat saat terbang.
5. Setelah mendarat dan disarm, unduh log **sekali saja**. Run sebelumnya terpotong jadi tiga berkas bolong karena log diunduh waktu pesawat masih terbang.

## Cek hasilnya di log

Misi dianggap sah kalau semuanya terpenuhi:

- Tidak ada pesan "Circle fence breached", mode tetap AUTO sampai selesai.
- Ada "Loiter orbits complete".
- Pesawat mendarat dekat titik lepas landas (log menulis "Distance from LAND point").
- Jarak maksimum dari home tidak jauh di atas 270 m (tepi lingkaran).
- Airspeed saat masuk loiter sudah mendekati 16 m/s.

Waktu misi = dari takeoff mulai ("Holding course ..." di log) sampai touchdown.

## Kalau home berubah

Titik loiter harus tepat 200 m dari titik lepas landas, jadi koordinatnya perlu dihitung ulang kalau home SITL berbeda. Di `cepat.waypoints` (atau lewat tabel di tab Plan):

- **Baris 0 (home) dan baris 4 (`LAND`):** isi dengan lat/lon home yang baru.
- **Baris 3 (`LOITER_TURNS`):** lat = lat home + 0,0017966 (sekitar 200 m ke utara), lon sama dengan home. Pesawat SITL lepas landas ke arah utara, jadi titiknya ditaruh di utara.
- Pastikan area 130–270 m di utara home bebas halangan dan masih di dalam `FENCE_RADIUS` (350 m).

Setelah diubah, **Write WPs** lagi di Mission Planner.

## Kalau masih gagal

- **Fence kena lagi:** turunkan `TKOFF_THR_MAX` ke 50, atau kecilkan kecepatan ke 14 m/s dan radius ke 55 m. Ubah `AIRSPEED_CRUISE` dan `WP_LOITER_RAD` di `cepat.param`, kecepatan di baris `DO_CHANGE_SPEED` (kolom kedua), dan radius di baris `LOITER_TURNS` (Radius).
- **Pesawat tidak naik atau terlalu lambat setelah takeoff:** naikkan `TKOFF_THR_MAX` ke 80.
- **Lap terhitung kurang dari satu putaran:** naikkan p1 di baris 3 (`LOITER_TURNS`) jadi 2.
- **Landing keras atau overshoot:** naikkan ketinggian ke 25–30 m supaya sudut turunnya lebih landai.

## Hasil uji

| Percobaan | Waktu total | Jumlah lap | Sah? | Catatan |
|---|---|---|---|---|
| Patokan | | | | belum diukur |
| Percobaan 1 (18 m/s) | – | – | Tidak | Fence breach, RTL |
| Percobaan 2 (18 m/s + `DO_CHANGE_SPEED`) | ± 88 s | 1 | Tidak | Home ≠ titik LAND (jarak 110 m) |
| Versi ini (16 m/s) | ± 76 s | 1 | Ya | Jarak maks dari home 313,5 m, mendarat 16,3 m dari titik LAND |
