# DorukDayım

**[dorukdayim.netlify.app](https://dorukdayim.netlify.app)** · Fun and educational browser games
in Turkish.

DorukDayım, bir baba ile oğlunun birlikte yaptığı eğlenceli ve öğretici tarayıcı oyunlarının
sitesidir. Oyunların hepsi tarayıcıda çalışır; kurulum gerekmez, telefonda da oynanır ve site ana
ekrana uygulama olarak eklenebilir.

## Oyunlar

**Kelime oyunları**

| Oyun | Dosya |
|---|---|
| Beş Harf | [fiveletters.html](fiveletters.html) |
| Altı Harf | [sixletters.html](sixletters.html) |
| Kelime Oyunu | [oneword.html](oneword.html) |
| Bal Peteği | [spellbee.html](spellbee.html) |
| Gizli Kelimeleri Bul | [strands.html](strands.html) |
| Bağlantılı Olanları Bul | [connections.html](connections.html) |
| Adam Asmaca | [hangman.html](hangman.html) |

**Zeka ve bilgi oyunları**

| Oyun | Dosya |
|---|---|
| Sudoku | [sudoku.html](sudoku.html) |
| Mayın Tarlası | [minesweeper.html](minesweeper.html) |
| Hafıza Oyunu | [memory.html](memory.html) |
| MatematUsta (ilkokul matematiği) | [mathmaster.html](mathmaster.html) |
| Kim Milyoner Olmak İster? | [millionaire.html](millionaire.html) |
| Bayrak Bilmece | [flagquiz.html](flagquiz.html) |
| Zeka Testi | [iqtest.html](iqtest.html) |

**Beceri ve eğlence oyunları**

| Oyun | Dosya |
|---|---|
| Araba Yarışı | [carrace.html](carrace.html) |
| Basket At | [basketball.html](basketball.html) |
| Hızlı Refleks | [fastreflex.html](fastreflex.html) |
| Kırmızı Işık, Yeşil Işık | [squid.html](squid.html) |
| Dörtlü Yap | [connectfour.html](connectfour.html) |
| XOX (Tic Tac Toe) | [tictactoe.html](tictactoe.html) |
| Yazı Tura | [flipcoin.html](flipcoin.html) |
| Mistik Falcı | [fortuneteller.html](fortuneteller.html) |
| Tarot Okuyucu | [tarot.html](tarot.html) |
| Kişilik Testi | [personalitytest.html](personalitytest.html) |

Her oyun bir HTML dosyası ile aynı adlı bir JavaScript dosyasından oluşur (`sudoku.html` +
`sudoku.js`). Çerçeve ya da derleme adımı yoktur.

- `data/`: kelime listeleri, soru ve fal metinleri (JavaScript modülleri olarak).
- `assets/`: oyunların resimleri ve sesleri.

Site kendi kendine yeter: hiçbir oyun verisini başka bir siteden yüklemez.

## Nasıl çalışır

- **Statik site:** HTML, CSS ve düz JavaScript. `service-worker.js` ve `manifest.json` siteyi
  çevrimdışı da açılabilen bir uygulama (PWA) yapar; bağlantı yoksa `offline.html` gösterilir.
- **Netlify:** Site Netlify'da yayımlanır; bu depoya yapılan her gönderim siteyi yeniden
  yayımlar. `_headers` güvenlik başlıklarını (CSP vb.) ayarlar.
- **Firebase:** Google hesabıyla giriş Firebase Authentication ile yapılır. En yüksek skorlar
  tarayıcıda (`localStorage`) saklanır. Firebase ayarları koda yazılmaz;
  `functions/getFirebaseConfig.js` adlı Netlify fonksiyonu onları ortam değişkenlerinden okuyup
  sayfaya verir.

## Yerelde çalıştırma

Oyunların çoğu için bir yerel sunucu yeterlidir:

```bash
python -m http.server 8000
```

Sonra <http://localhost:8000> adresini açın. Google ile giriş
için Netlify CLI gerekir:

```bash
npm install
npx netlify dev
```

Netlify ortam değişkenleri: `FIREBASE_API_KEY`, `FIREBASE_AUTH_DOMAIN`, `FIREBASE_PROJECT_ID`,
`FIREBASE_STORAGE_BUCKET`, `FIREBASE_MESSAGING_SENDER_ID`, `FIREBASE_APP_ID`,
`FIREBASE_MEASUREMENT_ID`.

## Daha fazlası

Bu oyunların bir kısmının yeni sürümleri ve başka oyunlar, İngilizce ve Türkçe olarak
[sercankulcu.github.io/games](https://sercankulcu.github.io/games/) adresinde de var.

## Lisans

Copyright 2025 Sercan Külcü. [Apache License 2.0](LICENSE) ile yayımlanmıştır.
