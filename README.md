# Joy_Boy

Membangun alat sendiri dari nol. Proyek utama saat ini: **Peek Future**, sistem trading Bitcoin berbasis aturan.

## Peek Future

Tiga repo, satu alur. Mesin dan sinyal tertutup; hasilnya tercatat terbuka dan bisa diverifikasi.

```
 Peek-Future-Engine  ──>  peek-future-signal  ──>  peek-future
   mesin + riset           sinyal harian            log publik
   (private)               (private)                (public)
```

| Repo | Isi | Akses |
| --- | --- | --- |
| **Peek-Future-Engine** | Mesin aturan, riset 2018-2026, pengambil data Binance, reka ulang tiap versi | 🔒 Private |
| **peek-future-signal** | Output tiap pagi: perintah hari itu + kunci untuk membuka angka di log publik | 🔒 Private |
| [**peek-future**](https://github.com/fadilaharif86-lgtm/peek-future) | Log forward-test harian dengan hash berantai, perjalanan versi v3 ke v5, hasil trade yang sudah selesai | 🌐 Public |

**Perjalanan versi (reka ulang BTC/USDT, Feb 2018 - Nov 2026):** v3 +230% → v4 +233% → **v5 +273%**, trade terburuk ditekan dari -14,4% ke -13,8%.

**Status:** mesin sinyal berjalan setiap pagi dan diuji maju. Berikutnya: eksekusi otomatis ke Binance.

## Alat

Python · pandas · Binance API · JSON Schema · SHA-256 hash chain · Excel/openpyxl
