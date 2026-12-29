# Analisis & Review Channel YouTube CapitalCharts (@capitalchartspro)

- Channel: CapitalCharts (Capital Charts)
- URL: https://www.youtube.com/@capitalchartspro/videos
- Snapshot: 30 Desember 2026
- Jumlah video publik di tab Videos: 4 video
- Total durasi: 39 menit 18 detik
- Total kata transkrip: 7.812 kata (auto-caption Bahasa Inggris, dibersihkan dari duplikasi rolling)
- Catatan: transkrip diambil dari subtitle otomatis YouTube. Salah dengar istilah teknis dimungkinkan; angka dan istilah penting dicek ulang terhadap konteks.

---

## 1. Ringkasan eksekutif

CapitalCharts adalah channel baru (4 video, 22–29 Desember 2026) milik pembuat platform order flow **Capital Charts** (launching spring 2027, waitlist + trial 10 hari). Format konten: edukasi order flow dan strategi trading futures (NQ/ES), dengan funnel konsisten ke waitlist, Discord, dan trial platform sendiri.

Tema utama channel:

1. **Order flow dasar** — limit vs market order, bid/ask, footprint chart, delta, big trades, absorption.
2. **Strategi range "AP/AB" ala Patrick Nill** — push kuat lalu range, 3 sentuhan, 3 cara entry (range trade, confirmed breakout, failed breakout reversal), manajemen risiko stop-first.
3. **AI trading bot** — Claude diminta menulis bot dari 3 aturan order flow di script language Capital Charts.
4. **Promosi platform** — perbandingan dengan DeepCharts, fitur footprint/big trades/volume profile/heatmap/ladder/AI builder/backtest/replay.

Kualitas edukasi: **baik untuk pemula** (analogi kuat, contoh chart nyata, angka spesifik). Kualitas bukti dan netralitas: **lemah** (anekdot, contoh kurasi, klaim performa tanpa data yang bisa diverifikasi, semua video bermuatan promosi produk sendiri).

---

## 2. Tabel video

| # | Upload | Durasi | Views (snapshot) | Likes | Komentar | Video ID | Judul |
|---|---|---|---|---|---|---|---|
| 1 | 2026-12-22 | 6:46 | 2.639 | 64 | 4 | `JulrhP0m9xk` | I Let Claude Write My Trading Bot, The Result Shocked Me... |
| 2 | 2026-12-25 | 9:00 | 20.469 | 409 | 49 | `fWefF9pUOuI` | Don't Buy DeepCharts Until You See This New Platform (For FREE) |
| 3 | 2026-12-28 | 8:35 | 35.867 | 675 | 20 | `PmU_uhwr-6o` | The Only Orderflow Video You Will Ever Need (Easily Explained) |
| 4 | 2026-12-29 | 15:57 | 8.019 | 196 | 10 | `QqqIaIvjfFw` | His Family Called Trading Gambling (Until He Dominated the World Cup 12 Times) |

Video paling banyak ditonton: **The Only Orderflow Video You Will Ever Need** (35,9 rb views, 3 hari setelah upload). Video terbaru (Patrick Nill) 8 rb views dalam 1 hari.

---

## 3. Ringkasan dan analisis per video

### 3.1 "The Only Orderflow Video You Will Ever Need (Easily Explained)" — `PmU_uhwr-6o` (2026-12-28, 8:35)

Video pertama dari seri "market fundamentals". Isi:

- **Order flow** = siapa membeli, siapa menjual, berapa banyak. Chart biasa menunjukkan harga ke mana; order flow menunjukkan siapa yang mendorong.
- Analogi pasar apel: penjual memasang harga (limit order ask), pembeli menunggu di harga lebih rendah (limit order bid). Pembeli yang buru-buru membayar berapa pun = market order; ia menghabiskan ask termurah lalu harga naik ke level berikutnya. Sebaliknya untuk turun.
- Poin penting: setiap trade selalu punya pembeli dan penjual; tidak pernah "lebih banyak buy dari sell". Pertanyaannya: **sisi mana yang buru-buru** dan bagaimana reaksi harga.
- **Footprint chart**: tiap baris = level harga; kiri = volume sell at market (hit bid), kanan = buy at market (lift ask).
- **Delta** = buy at market minus sell at market per candle. Candle hijau bisa saja delta negatif.
- Studi kasus NQ 17 Desember, chart 5 menit:
  - Candle hijau pertama naik ~40 poin, cetak high harian, tampak kuat. Delta **-127** (lebih banyak sell at market). Di dekat high ada **big trade: 172 kontrak dijual dalam satu order** (terbesar dalam sejam; mayoritas order lain 1–2 kontrak).
  - Lima candle berikutnya delta negatif, total sekitar **-1.600**; harga turun ~**100 poin** dalam ~25 menit.
  - Candle merah terakhir drop: delta **-400**, tetapi di sekitar **27.300** ada ~**700 kontrak sell** vs ~**460 kontrak buy** (rasio sell-buy paling ekstrem sepanjang drop). Harga hanya turun **11 poin** lagi lalu berhenti — ini **absorption** (tekanan besar, hasil nol).
  - Candle berikutnya delta **+195**, lalu **+201**. Sekitar 30 menit kemudian candle hijau kedua naik ~40 poin dengan delta **+231**. Sampai close, harga **>400 poin** di atas low tersebut.
- Tiga hal yang perlu dipantau: (1) delta vs warna candle, (2) big trades/bubbles dan reaksi harga, (3) tekanan kuat yang tidak menggerakkan harga = absorption.
- Caveat penting: order flow **bukan crystal ball**; kadang big order ditabrak harga; tidak selalu sesimpel contoh.

**Review:** Penjelasan paling matang secara pedagogis. Definisi footprint/delta/absorption akurat secara konsep. Studi kasus tunggal dipilih karena dramatis; tidak ada statistik seberapa sering setup absorption berhasil atau berapa false positive-nya. Klaim "spot it in 2 seconds" adalah hook, bukan metode. Layak jadi bahan belajar dasar, bukan bukti edge.

---

### 3.2 "Don't Buy DeepCharts Until You See This New Platform (For FREE)" — `fWefF9pUOuI` (2026-12-25, 9:00)

Demo produk Capital Charts vs DeepCharts. **Disclosure eksplisit di awal:** "It's called Capital Charts. And full disclosure, it's ours. So yeah, I'm biased." Klaim: DeepCharts $75/bulan untuk order flow plan (kadang ada sale).

Fitur yang didemokan:

- **Footprint**: kiri sell into bid, kanan buy at ask per level harga; sel imbalance di-highlight; 3+ imbalance bertumpuk = zona yang bertahan sampai harga kembali; bisa pilih tampilan angka bid/ask, delta per price, atau mini profile; atur ambang rasio imbalance; **group beberapa tick** (disebut penting di NQ karena tick tunggal berisik); simpan template.
- **Big trades**: bubble hijau/merah, ukuran = besar order; filter threshold (contoh 50 kontrak). Contoh penggunaan: harga di level, big seller terus menekan tapi harga tidak turun = minat long.
- **Volume profile**: volume per harga; bar terpanjang = **POC**; bisa per hari, minggu, sesi (London/NY), atau drag area custom.
- **VWAP**: harga rata-rata tertimbang volume; di atas = buyer pegang kendali, di bawah = seller.
- **Workflow trading**: di atas VWAP → cari long → pullback ke level (POC / edge value area kemarin) → footprint menunjukkan seller menekan (delta negatif) tapi candle tidak tutup lebih rendah (absorption) → muncul big green bubble → entry; stop di bawah level.
- **Heat map** (limit order di order book: muncul, dimakan, ditarik) dan **ladder** (tempat/ubah/batal order). Catatan: order yang ditarik bisa jadi spoofing; video menyebutnya "never wanted to get filled", tanpa membahas risiko manipulasi.
- **AI strategy builder**: hubungkan Claude/ChatGPT; tulis aturan dalam bahasa Inggris ("go long when price closes above VWAP, above the last high, big buyers ≥1,5× big sellers; stop 20 poin, target 60 poin"); AI baca manual script, tulis code, cek error, simpan ke editor; revisi lewat chat; versi lama tersimpan; **tidak bisa menaruh order di akun** (trading tetap manual). Backtest satu klik dengan **fees dan slippage**; klik trade untuk lihat chart; replay hari lampau; alerts; **risk manager** (daily loss limit mengunci trading); **trade copier**; **journal** otomatis; browser Mac/Windows/Linux/HP; layout ikut.
- Data: demo memakai **sample data**; saat live user konek data feed sendiri **ditagih terpisah**.
- Harga platform: **belum diumumkan**, diumumkan saat launch; waitlist dapat 3 hari lebih awal + **10 hari gratis** dengan tools lengkap.
- Rekomendasi jujur di akhir: yang sudah bertahun-tahun pakai DeepCharts dan suka → tetap; yang baru belajar order flow atau bayar mahal tapi hanya pakai 3–4 tools → pertimbangkan Capital Charts; kalau DeepCharts lebih enak, tetap di DeepCharts.

**Review:** Format iklan terselubung judul "For FREE" — sebenarnya hanya trial 10 hari; harga belum ada; data feed biaya terpisah. Disclosure bias bagus dan perbandingan fitur cukup konkret, tapi tidak ada uji independen (latensi, kualitas data, bug, kestabilan, akurasi backtest vs live), klaim harga $75 DeepCharts tidak diverifikasi di video. Bagian paling bernilai: workflow "profil = di mana, VWAP = sisi mana, footprint/big trades = kapan" dan pengakuan bahwa backtest harus memasukkan fees/slippage. Risiko: keputusan pindah platform berdasarkan demo milik penjual sendiri.

---

### 3.3 "I Let Claude Write My Trading Bot, The Result Shocked Me..." — `JulrhP0m9xk` (2026-12-22, 6:46)

Demo membangun bot di platform Capital Charts (script language proprietary) dengan Claude (klaim: AI lain sama saja). Prompt dan kode dibagikan gratis di Discord.

Tiga aturan (contoh, bukan satu-satunya strategi):

1. **Delta** per candle: buy at ask minus sell at bid; positif = buyer lebih kuat.
2. **VWAP**: harga di atas = buyer kendali; di bawah = seller.
3. **Stacked imbalances**: di footprint, rasio buy:sell 3:1 di suatu harga = imbalance; 3+ bertumpuk = tekanan kuat.

Sinyal long: delta positif + harga di atas VWAP + minimal 3 stacked buy imbalances. Short = kebalikannya. Risk: **1 kontrak, stop 20 tick, target 40 tick** (RR 1:2).

Proses:

- Prompt menyuruh Claude membaca script manual platform supaya hanya memakai fungsi yang ada, menerapkan 3 aturan + risk, cek script, backtest singkat, simpan.
- Checker menemukan nama reserved; Claude ganti nama; lolos 0 error; bot tersimpan di strategy editor.
- Bot memutuskan sendiri: entry di candle berikutnya, tidak menambah posisi terbuka.
- Dijalankan di **NQ 5 menit**; contoh long dan short "sesuai aturan"; tidak ada angka hasil backtest yang ditampilkan.
- Iterasi v2 lewat chat: hanya trading **09:45–11:30 waktu New York**, tutup posisi yang masih terbuka jam 11:30, skip trade jika harga dalam **30 tick dari VWAP**. Claude mengecek dulu apakah platform pakai waktu NY atau Chicago (antisipasi offset 1 jam). Semua parameter jadi input settings (stop, target, jam, rasio imbalance).
- Tips penutup: aturan harus spesifik (angka, stop, target); selalu minta AI cek kodenya; tes dulu sebelum live dan mulai kecil; disclaimer bukan nasihat finansial.
- Promosi: waitlist launch, 3 hari lebih awal, 10 hari gratis.

**Review:** Judul "The Result Shocked Me" dan klaim "trades on its own" overclaim — yang ditunjukkan adalah strategy engine di platform (bukan eksekusi broker live). Sisi baik: prompt yang menyuruh AI membaca manual + self-check kode + entry next candle (menghindari repaint/lookahead dalam candle) + parameter terekspos. Kelemahan: tidak ada statistik backtest (jumlah trade, win rate, PF, drawdown), tidak jelas fees/slippage/komisi dihitung, contoh trade hanya sedikit dan kurasi visual, "1 kontrak" ambigu (NQ vs MNQ; nilai tick beda $5 vs $0,50), aturan delta/VWAP/stacked imbalance saling berkorelasi (bisa dihitung ganda sebagai "3 konfirmasi"). Klaim "AI writes bot way faster" wajar; klaim profitabilitas tidak dibuktikan.

---

### 3.4 "His Family Called Trading Gambling (Until He Dominated the World Cup 12 Times)" — `QqqIaIvjfFw` (2026-12-29, 15:57)

Video kompilasi strategi trader **Patrick Nill** dari wawancara-wawancaranya. Narasi biografi:

- 30 tahun membuat buku, menjalankan bisnis keluarga di kota kecil Jerman, 16 jam/hari; jual bisnis 2018 untuk full-time trading; keluarga menyebutnya kasino/judi.
- Klaim: **12 kali finis top 5 World Cup of Trading**, akun kompetisi November **+~300% YTD**, cukup **1 jam pagi**, 1–2 trade/hari, kadang dari HP.
- Win rate diklaim **50–60%**; menang dengan RR 3–7×.

**Tiga aturan dasar:**

1. **Pasar mayoritas sideways** (~70%; hanya 20–30% benar-benar bergerak). Analogi bus: berhenti (range = big player isi order), lalu jalan ke halte berikutnya (move). Tugas trader: tahu bus di mana dan halte berikutnya.
2. **Jangan pernah geser stop loss menjauh** untuk memberi ruang. Contoh COVID oil 2020: beli di $12–13, tambah di $10, $8, $5 (melanggar aturan sendiri); sadar risiko lalu tutup semua di hari yang sama; malamnya oil jatuh ke sekitar **-$40**; risiko riil ~10× rencana. Sejak itu stop tidak digeser.
3. **Stop dulu, baru size.** Tentukan level invalidasi di chart → stop; baru hitung kontrak. Contoh: risiko $400, MNQ $2/poin; stop 50 poin = $100/kontrak → 4 kontrak; stop 100 poin = $200/kontrak → 2 kontrak. Risiko sama, size menyesuaikan.

**Pola chart AP / AB:**

- **AP**: move naik kuat lalu sideways di atas (bentuk huruf P). **AB**: mirror di bawah (move turun kuat lalu range).
- Timeframe: **4 jam = peta**, **15 menit = tempat keputusan** (selalu), 5/3 menit hanya untuk presisi entry.
- Range valid setelah **3 sentuhan** (uji es danau 3×); range bagus di 15m butuh minimal setengah hari, sering sehari penuh → 1–2 trade berkualitas, bukan 20 trade/hari.
- **Volume profile mingguan**: perhatikan **VAH dan VAL** (~70% trading seminggu di antaranya). AP/AB yang terbentuk tepat di VAH/VAL = setup lebih kuat (dua alasan di titik sama).

**Tiga cara trading range:**

1. **Range trade (ping pong)**: limit buy di dasar → target puncak, atau sell di puncak → target dasar; tanpa partial; lebih suka dua range di level sama; tidak trading jika P baru selesai sore (tidur 8 jam).
2. **Breakout dengan konfirmasi**: bukan beli saat tembus pertama. Syarat: (a) candle **close** di luar zona, (b) harga **kembali tes** tepi zona, (c) candle berikutnya **close lebih tinggi** dari candle breakout. Entry biasanya limit order. Versi short mirror.
3. **Failed breakout reversal (favorit)**: harga tembus bawah range, seller gagal, candle **close kembali ke dalam range** → **long**; stop di bawah low fake breakout (kecil); tahan melewati puncak range. Ke atas lebih sering dari pada ke bawah (kekuatan upside lebih besar).

**Exit & target:**

- Stop di bawah low jelas / bawah zona / level volume profile; jika tidak ada, hitung dari target; **minimal RR 3×**.
- Saat profit, stop naik ke bawah **setiap P baru** (naik boleh, turun tidak pernah).
- Target = **fair price area / range berikutnya** (bus stop berikutnya).
- Di all-time high: proyeksi **1:1** sebesar push pertama.
- Range kecil setelah push besar = ideal untuk breakout (stop dekat, target jauh, bisa 8× risk). Range besar = bagus untuk ping pong, buruk untuk breakout.
- Size 3 / 6 / 9 kontrak (kelipatan 3): part 1 di edge zona berikutnya, part 2 diskresi saat itu, part 3 dibiarkan sampai origin move. Contoh trade: partial di dasar range lalu stop dipindah ke breakeven.
- Bagian tersulit: **menggambar range**; aturan persisnya menurut video tidak dibagikan Patrick → perlu latihan banyak di chart lama.
- Disiplin: konsistensi; setelah **3–4 loss dalam sehari**, tutup semua dan mulai segar besok.

**Contoh trade di video (dipilih yang menang):**

- NQ Agustus: 4h turun >800 poin lalu naik; 15m push >400 poin lalu sideways (P); 3 sentuhan; harga tembus bawah lalu close kembali dalam range; buy limit **29.500**, stop **29.450** (risk 50 poin), target **29.750** (area fair price 2 hari lalu) → +250 poin = **5× risk**; entry ~00:30 NY / 06:30 Jerman.
- NQ September: short: sell limit **31.060**, stop **31.100** (risk 40 poin); target origin push; partial di dasar range + stop BE; sisa posisi +280 poin = **7× risk**.
- Pengakuan: dua contoh dipilih supaya jelas; "not always like that"; win rate 50–60%.
- Penutup: promosi waitlist Capital Charts (launch spring 2027; 3 hari lebih awal + 10 hari gratis).

**Review:** Kerangka strategi paling lengkap dan actionable di channel ini: definisi setup, timeframe, entry, stop, target, sizing, batas harian. Sebagian besar prinsip risiko sehat (stop tidak digeser, stop-first sizing, RR minimal 3, berhenti setelah loss beruntun) dan sejalan dengan praktik manajemen risiko standar. Namun:

- Semua klaim performa (12 top-5, +300%, win rate 50–60%) **tidak diverifikasi**; tidak ada track record/audited statement di video. Judul "Dominated the World Cup 12 Times" lebih kuat dari isi (finis top 5 12 kali).
- Contoh trade **cherry-picked** dan hanya 2, keduanya menang besar (5R dan 7R).
- Aturan menggambar range **tidak dibagikan lengkap** → strategi tidak sepenuhnya mekanis/reproducible; 3-touch diakui membuat sering ketinggalan move awal.
- Tidak ada data statistik: jumlah sampel, drawdown, ekspektansi setelah fees/slippage, kondisi pasar (trend vs chop), performa di produk selain NQ.
- Klaim "pasar 70% sideways" adalah rule of thumb tanpa sumber.
- Sumber adalah wawancara pihak ketiga, bukan verifikasi langsung ke Patrick Nill.

---

## 4. Konsep inti yang bisa diambil (sintesis)

### Order flow
- Harga bergerak karena **market order menghabiskan limit order**; bukan karena "lebih banyak buyer daripada seller".
- **Footprint**: bid (sell at market) vs ask (buy at market) per level harga.
- **Delta**: buy at market − sell at market; cek divergensi delta vs warna candle.
- **Imbalance**: dominasi satu sisi di suatu harga (contoh 3:1); **stacked imbalance** = 3+ level berturut-turut.
- **Big trades**: order besar di satu harga; lihat apakah harga merespons atau diserap.
- **Absorption**: tekanan besar (delta ekstrem/big trade) tapi harga tidak bergerak = pihak lain menyerap; bisa jadi titik balik.
- **Volume profile**: POC, VAH/VAL (area ~70% volume); **VWAP** sebagai bias harian.
- **Heat map/order book**: limit order terlihat, bisa dimakan atau ditarik; hati-hati spoofing.

### Strategi AP/AB (Patrick Nill)
- Push kuat → range (AP di atas / AB di bawah); validasi 3 sentuhan; konteks 4h + eksekusi 15m; konfluensi VAH/VAL.
- Entry: range ping pong, breakout terkonfirmasi (close luar → retest → close lanjut), atau failed breakout reversal (close kembali ke range).
- Risk: stop struktural, tidak pernah digeser menjauh, size dari stop, minimal 3R, trail di bawah P baru, skala keluar 3 bagian, stop harian setelah 3–4 loss.

### Bot AI (contoh Capital Charts)
- Long: delta > 0 + price > VWAP + ≥3 stacked buy imbalance; short mirror.
- Entry next candle, no pyramiding, 1 kontrak, 20 tick SL / 40 tick TP; filter sesi 09:45–11:30 NY dan skip dekat VWAP (30 tick).
- Prompt engineering: manual script → kode → self-check → backtest → simpan; parameter jadi input.

---

## 5. Review kritis lintas channel

### Kekuatan
- Penjelasan untuk pemula sangat jelas; analogi (pasar apel, bus, uji es, bola pantai) efektif.
- Konsep order flow yang disampaikan umumnya benar secara definisi (limit/market order, bid/ask, footprint, delta, absorption, volume profile).
- Dua video awal/akhir memakai chart nyata dengan angka konkret dan walkthrough langkah demi langkah.
- Menekankan disiplin risiko: stop tidak digeser, sizing dari stop, RR minimal, berhenti setelah loss beruntun, test sebelum live.
- Disclosure bias di video DeepCharts dan caveat "order flow bukan crystal ball" di video order flow.
- Backtest platform menyebut fees & slippage; AI builder tidak bisa menaruh order; ada risk manager daily loss lock.
- Memberi materi gratis (prompt, kode, ringkasan strategi) lewat Discord.

### Kelemahan & risiko
1. **Konflik kepentingan**: keempat video mempromosikan Capital Charts/Discord/waitlist. Channel adalah konten pemasaran, bukan media independen. Disclosure kuat hanya di video DeepCharts; video lain promosi menyatu dengan edukasi.
2. **Klaim performa tanpa bukti**: 12× top 5, +300% YTD, win rate 50–60%, RR 3–8×, "70% sideways" — tidak ada track record terverifikasi, sampel, atau data out-of-sample.
3. **Cherry-picking & survivorship bias**: video order flow memakai satu hari NQ; video Patrick memakai dua trade menang; tidak ada contoh loss atau distribusi hasil.
4. **Backtest tidak transparan**: video bot tidak menampilkan jumlah trade, win rate, PF, max drawdown, komisi, slippage; "1 kontrak" ambigu NQ vs MNQ.
5. **Aturan tidak lengkap**: cara menggambar range Patrick Nill tidak dibagikan; garis antara valid/invalid range bergantung penilaian subjektif.
6. **Clickbait/overclaim**: "The Only Orderflow Video You Will Ever Need", "For FREE" (padahal trial 10 hari, harga belum diumumkan, data feed terpisah), "The Result Shocked Me", "Dominated the World Cup 12 Times" (isi: finis top 5 12 kali).
7. **Perbandingan kompetitor tidak netral**: klaim harga $75 DeepCharts tidak diverifikasi; tidak ada benchmark independen latensi/data/backtest.
8. **Topik terlewat**: komisi futures, slippage nyata, pajak, risiko prop firm, berita/event risk, korelasi ES/NQ, kualitas data footprint (CME vs broker feed), spoofing/liquidity fabrication di heatmap, batas hukum nasihat finansial (disclaimer hanya di video bot).
9. **Istilah/rumor**: nama "Cindicator" di transkrip kemungkinan salah dengar auto-caption (kemungkinan "Claude"/"an indicator" — cek konteks kalimat; transkrip ditandai apa adanya).

### Skor ringkas (penilaian subjektif)
| Aspek | Skor | Alasan |
|---|---|---|
| Kejelasan edukasi | 8/10 | Analogi dan walkthrough sangat jelas |
| Akurasi konsep dasar | 7.5/10 | Definisi order flow umumnya benar |
| Bukti & verifikasi klaim | 3/10 | Anekdot, tanpa data/statistik |
| Netralitas / independensi | 2.5/10 | Promosi produk sendiri di semua video |
| Kegunaan praktis untuk trader retail | 6/10 | Kerangka berguna sebagai hipotesis, bukan jaminan |

---

## 6. Relevansi untuk qTV (opsional, untuk konteks pemilik repo)

Ide yang bisa dijadikan **hipotesis riset** (bukan klaim siap pakai) untuk backtest lokal:

- Filter order flow: delta searah, posisi terhadap VWAP, stacked imbalance; entry next candle untuk menghindari lookahead.
- Filter sesi 09:45–11:30 NY + penghindaran harga dekat VWAP (30 tick) seperti di video bot.
- Absorption: delta sangat negatif tapi candle tidak membuat lower low / close tidak lebih rendah.
- AP/AB range: push besar → range 3 sentuhan → gagal breakout close kembali ke range (stop di luar fakeout; target origin/area berikutnya).
- Aturan risiko: stop-first position sizing, RR minimum 3, stop harian 3–4 loss, trail di bawah struktur baru.

Semua ini perlu diuji dengan data qTV/MCT sendiri: biaya, slippage, sampel cukup, out-of-sample, dan tanpa modal REAL sampai tervalidasi.

---

## 7. Prompt siap pakai untuk ChatGPT

Tempel prompt ini bersama file transkrip/analisis:

> Kamu adalah analis trading kuantitatif dan reviewer kritis. Baca `ANALISIS_REVIEW.md`, `metadata.json`, dan keempat file transkrip di folder `transcripts/`. Tugas:
> 1. Verifikasi apakah ringkasan dan review sesuai dengan transkrip; tandai klaim yang tidak didukung transkrip atau salah baca auto-caption.
> 2. Ekstrak semua aturan trading yang bisa diteskan (entry, exit, stop, target, sizing, filter, timeframe, kondisi pasar) ke tabel mesin yang jelas per video.
> 3. Identifikasi klaim performa dan sebutkan bukti yang hilang untuk memverifikasinya.
> 4. Rancang rencana backtest yang jujur untuk strategi AP/AB dan strategi bot order flow: data, periode, metrik, biaya, risiko overfitting, dan kriteria lulus/gagal.
> 5. Pisahkan fakta konsep order flow yang mapan dari opini/promosi penjual platform.
> Jawab dalam Bahasa Indonesia, gunakan kutipan timestamp dari transkrip sebagai bukti.

---

## 8. Isi paket

```
README.md                       — indeks & ringkasan singkat
ANALISIS_REVIEW.md              — dokumen ini
metadata.json                   — metadata video + snapshot metrik
transcripts/<video_id>.transcript.md   — transkrip timestamped + plain text
transcripts/<video_id>.transcript.txt  — transkrip teks polos
raw_vtt/<video_id>.en-orig.vtt         — subtitle auto asli dari YouTube
```

Semua transkrip berasal dari subtitle otomatis publik YouTube (Bahasa Inggris). Hak konten tetap milik pembuat aslinya; paket ini untuk analisis pribadi/riset.
