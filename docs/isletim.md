# Kurulum, çalıştırma ve işletim

## Ön koşullar

Node.js ve npm, erişilebilir MongoDB, Puppeteer'ın uyumlu Chromium kurulumu ve dış kaynaklara erişim gerekir. Depo Node motor sürümü belirlemez; bu incelemede Node `v26.13.1` ve npm `11.20.0` görüldü, uygulama bağımlılıkları kurulu olmadığından bu sürümle çalışma uyumu sınanmadı. `package.json` ES modules (`type: module`) kullanır.

Proje kökünde:

```bash
npm install
```

`.env` dosyasında `MONGODB_URI` bağlantı dizesini ve isteğe bağlı `PORT` değerini tanımlayın. `PORT` yoksa 3000 kullanılır. `NODE_ENV=production`, merkezi hata yanıtında stack bilgisini gizler. `.env` gitignore kapsamındadır. MongoDB bağlantı dizesi ve kimlik bilgilerini repoya eklemeyin.

```bash
npm start
```

Bu komut yalnızca HTTP sunucusunu açmaz: bağlantı ve dinleme sonrasında **altı dış kaynağa istek atar, `testExports` JSON dosyalarını günceller ve MongoDB'ye fiyat kayıtları ekler**. Cron da günlük 07:00 ortam saatinde aynı işi planlar. Kaynak ve veritabanı erişimini buna göre sağlayın. `npm run dev` nodemon ile aynı sunucuyu yeniden başlatır; yeniden başlatmalar yeni crawler çalışmaları tetikler.

## Komutlar

| Komut | Kodda gözlenen davranış |
| --- | --- |
| `npm start` | `node src/server.js`: sunucu, açılış crawler'ı, cron. |
| `npm run dev` | `nodemon src/server.js`; dosya değişikliklerinde yeniden başlatabilir. |
| `npm run seed` | `node src/data/dummyData.js seed`: **Company ve Price koleksiyonlarındaki bütün mevcut belgeleri siler**, ardından örnek veri ekler. Yalnızca kaybı kabul edilen ayrı bir test veritabanında kullanın. |
| `npm run swagger-gen` | `node swagger.js`: OpenAPI nesnesini oluşturur; dosya çıktısı yazmaz. |
| `npm run crawlTest` | `node src/crawler/priceCrawler.js`; dosya sonunda `runAll()` yorum satırındadır, dolayısıyla tanımları yüklemek tek başına crawl başlatmaz. |

## Veri ve arıza incelemesi

Başlangıç MongoDB hatasında ilgili `connectDB` `process.exit(1)` çağırır. Sunucu çıktılarını, `error.log` ve `rate-limit.log` dosyalarını inceleyin; kota günlüğü IP ve user-agent içerebilir. `testExports` dosyaları şirket başına en son crawler çıktısıdır, tarihsel yedek değildir. `Price.create` ekleme yapar, aynı fiyatın tekrar kaydını engelleyen kontrol görülmez. Crawler'lar hataları yakalayıp yalnızca loglayabildiğinden başarı mesajı ile veritabanındaki kaydı ayrı kontrol edin.

Dış sitelerin HTML değişikliği, Chromium çalıştırılamaması, dosya yazma izni veya MongoDB erişimi eksik veri oluşturabilir. `currency=USD/EUR` için null kur değerlerinin uygun olmadığını [API referansından](api.md) inceleyin. `trust proxy=true` ve TLS doğrulama istisnasının dağıtım ortamında etkisi incelenmelidir.

## Test ve dağıtım

`package.json` içinde `test` script'i, otomatik test runner veya CI tanımı görülmemiştir. `test.html` manuel tarayıcı denemesi, `test.js` ayrı crawler denemesidir; ikisi de güvenilir otomatik test paketi değildir. `src/crawler/testPuppeteer.js` çağrılabilir tanı fonksiyonudur, otomatik başlamaz. Bağımlılıklar kurulu olmadan `node --check` sözdizimini denetleyebilir ancak importları, ağ bağlantısını ve davranışı doğrulamaz.

Repoda Docker, süreç yöneticisi, dağıtım manifesti veya rollback prosedürü yoktur; gerçek üretim altyapısı ve uzak URL'lerin erişilebilirliği bilinmemektedir. Paket kilit dosyaları `.gitignore` içindedir; bu nedenle kurulan tam bağımlılık sürümleri zamanla değişebilir.
