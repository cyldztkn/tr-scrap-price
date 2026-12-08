# Kod ve sembol referansı

Bu sayfadaki türler JavaScript dinamik davranışından çıkarılmıştır; ayrı TypeScript tanımı veya çalışma zamanı şema doğrulaması değildir. `async` metotlar belirtilen değeri `Promise` içinde döndürür. HTTP controller metotları `req` (Express Request), `res` (Response), `next` (hata devri fonksiyonu) alır; yanıtı `res` ile gönderir, yakalanan hatayı `next(error)` ile iletir. Her endpoint-metot eşleşmesi [API referansındadır](api.md).

## Giriş ve altyapı

| Dosya / sembol | Parametre → dönüş ve davranış |
| --- | --- |
| `src/server.js` `connectDB()` | Parametresiz → `Promise<void>`; `config.mongodbUri` ile bağlanır, hata durumunda `process.exit(1)`. |
| `src/server.js` `startServer()` | Parametresiz → `Promise<void>`; bağlantı sonrası `app.listen`, callback'te `runAll`; dinleyici hataları burada bütünüyle garanti edilmez. |
| `src/config/db.js` `connectDB()` | Parametresiz → `Promise<void>`; ayrı bağlantı yardımcısı, mevcut sunucu akışında import edilmez. |
| `src/config/config.js` `config` | `PORT`, `MONGODB_URI` ve dotenv üzerinden konfigürasyon nesnesi. |
| `src/app.js` `app` | Express uygulaması; middleware, rotalar, Swagger, 404 ve `errorHandler` kurar. 404 anonim handler `(req,res,next)` hata oluşturup iletir. |
| `src/middlewares/errorHandler.js` `errorHandler(err,req,res,_next)` | Yanıt ve yan etki; status seçimi, `logToFile`, `logToConsole`, JSON hata. |
| Aynı dosya `logToFile(data)`, `logToConsole(data)` | Hata nesnesi → `undefined`; sırasıyla asenkron dosya ekleme ve konsol çıktısı. |
| `src/middlewares/rateLimit.js` `globalLimiter`, `heavyLimiter` | Express middleware; limit ve `handler(req,res)` ile 429. `skip(req)` Swagger'ı atlar, `keyGenerator(req)` IP anahtarı üretir; yerel `logToFile(data)` kota günlüğü ekler. |
| `swagger.js` `swaggerSpec` | `swaggerJsdoc(options)` çıktısı; OpenAPI tanım nesnesi. |

## Fiyat servisi

Kaynak: `src/services/priceService.js`, varsayılan export `priceService`. Fiyat belgeleri `Price` Mongoose modelinden gelir. Çoğu metod `this.convertPriceCurrency` kullanır; nesneden koparılarak çağrılırsa `this` bağlamı kaybolabilir.

| Metot ve parametreler | Dönüş ve işlem |
| --- | --- |
| `getLatestPrices(currency = "TRY")` | `Promise<object[]>`; altı sabit şirket için en son kaydı sorgular, `null` kayıtları eler ve dönüştürür. |
| `getLatestPriceByCompany(companyName, currency = "TRY")` | `Promise<object|null>`; tam şirket adıyla en son kayıt. |
| `getHistoricalPricesByCompany(companyName, currency = "TRY")` | `Promise<object[]>`; bütün geçmiş azalan sırayla; mevcut rotalarca doğrudan çağrılmaz. |
| `getHistoricalPricesForPeriod(companies, startDate, endDate, currency = "TRY")` | `Promise<object>`; şirket adı → kayıt dizisi eşlemesi; `updateDate >= start` ve `< end`. |
| `getCategoryPriceAnalysis(category, currency = "TRY")` | `Promise<object[]>`; her kayıttan `{company,date,price,currency}`. Kur ve büyük harf kusurları için [API](api.md). |
| `getCompanies()` | `Promise<Company[]>`; `active: true` belgeleri. |
| `convertPriceCurrency(priceDoc, targetCurrency)` | `Promise<object|null>`; kur nesnesi yoksa belgeyi değiştirmeden, varsa her kategori dönüşümünden sonra kopyayı döndürür. |

## Dışa aktarma ve yardımcılar

| Dosya / sembol | Parametre → dönüş ve davranış |
| --- | --- |
| `src/services/exportService.js` `getLatestPricesHTML(currency = "TRY")` | `Promise<string>`; fiyat servisi → `generateHTMLTable`. |
| Aynı dosya `getLatestPriceHTMLForCompany(companyName, currency = "TRY")` | `Promise<string>`; tek fiyat → `generateSingleCompanyHTMLTable`; kayıt yoksa bilgi tablosu. |
| Aynı dosya `getHistoricalPricesHTML(pricesByCompany)` | `Promise<string>`; şirket-dizi nesnesi → `generateHistoricalHTMLTable`. |
| Aynı dosya `formatDateDDMMYYYYOrDash(value)` | Tarih benzeri değer → `DD/MM/YYYY` veya `-`; yerel zaman bileşenleri. |
| Aynı dosya `generateHTMLTable(prices)` | Dizi → HTML string; dizi yerinde ada göre sıralanır, falsy değerler `-` olur. |
| Aynı dosya `generateHistoricalHTMLTable(pricesByCompany)` | Şirket-dizi nesnesi → HTML string; şirket ve kayıtları sıralar, nullish alanları `-` yapar. |
| Aynı dosya `generateSingleCompanyHTMLTable(priceData)` | Belge/null → HTML string; null kategoriler için sütun oluşturmaz. |
| `src/utils/currencyConverter.js` `convertCurrency(price, fromCurrency, toCurrency, exchangeRates)` | Sayı, para birimleri ve kur nesnesi → sayı; aynı birimde girdi aynen; diğer dönüşümler iki ondalığa yuvarlanır. Geçersiz/eksik kur kontrolü yoktur. |
| `src/utils/standardize.js` `standardize(val)` | Herhangi bir değer → string dışı değer aynı, `asil-celik` için özel ad, diğer string'lerde ilk karakter büyük. |

## Crawler

Kaynak: `src/crawler/priceCrawler.js`. Fonksiyonlar dosya içidir; yalnızca `runAll` varsayılan export'tur.

| Sembol | Parametre → dönüş ve davranış |
| --- | --- |
| `connectDB()` | `Promise<void>`; MongoDB bağlantısı, hata halinde süreç sonlandırma. |
| `createPriceDocument(company, pricesObj)` | Şirket string ve fiyat nesnesi → `{company,updateDate,fetchDate,prices,exchangeRates}`; iki tarih anlık, kur alanları null. |
| `mapKardemir(pricesArr)`, `mapIsdemir(pricesArr)`, `mapErdemir(pricesArr)`, `mapAsilCelik(pricesArr)`, `mapKromancelik(pricesArr)` | Kaynağa özgü malzeme/fiyat dizisi → `DKP`, `Ekstra`, `Grup1`, `Grup2`, `Talas` içeren nesne; eşleşmeyenler null, ayrıştırma başarısızsa NaN olabilir. `mapErdemir` `new_price` kullanır. |
| `mapColakoglu(pricesArr)` | `{name,price}` öğeleri → aynı kategori nesnesi; fiyat `Number` ile dönüştürülür. |
| `crawlKardemir()`, `scrapeIsdemir()`, `scrapeErdemir()`, `scrapeAsilCelik()`, `scrapeKromancelik()` | `Promise<void>`; Puppeteer ile sayfa, `page.evaluate` ile ayrıştırma, ilgili `map*`, dosyaya yazma ve `Price.create`. Başarı/hata günlükleri verir. |
| `fetchColakoglu()` | `Promise<void>`; HTTPS JSON isteği, `mapColakoglu`, dosyaya yazma ve `Price.create`. |
| `runAll()` | `Promise<void>`; `connectDB`, altı crawler'ı sıralı çalıştırır; her biri için hata yakalama. |

Tarayıcı içindeki anonim `page.evaluate` callback'leri DOM'dan kaynak-spesifik `{date, prices}` veya benzeri veri üretir; Node ortamından ayrı çalışırlar. `src/crawler/testPuppeteer.js` `TestPuppeterr()` bir tanı fonksiyonudur; Puppeteer ile example.com başlığını alıp yazdırır, modül doğrudan çağırmaz.

## Diğer kod ve modeller

`src/data/dummyData.js` `seedDummyData()` bağlantı açar, iki koleksiyonu `deleteMany({})` ile siler ve örnekleri `insertMany` ile yükler; yalnızca `process.argv[2] === "seed"` olduğunda çağrılır. `src/models/Price.js` `priceSchema` ve `Price`, `src/models/Company.js` `companySchema` ve `Company` Mongoose modelidir; kullanıcı tanımlı JavaScript sınıfı yoktur. Alanlar için [veri modeli](veri-ve-kararlar.md).

`test.html` `fetchAndDisplayPrices()` yerel JSON'u ister; `displayPricesInTable(prices)` DOM'a tablo kurar; iki ayrı anonim callback HTML endpoint'lerinden sonuç getirir. Kök `test.js`, `launchBrowser()`, `safeClose(browser)`, `createPriceDocument(company,pricesObj)`, `crawlKardemir()` ve `runAll()` ile bağımsız deneydir; `mapKardemir` tanımı/importu görünmediğinden çalışma zamanı hatası oluşabilir ve `Price.create` yorum satırıdır. `trash/trash.js` ve `trash/trash2.js` arşiv/deneme dosyalarıdır; uygulamanın import zincirinde yer almazlar, üretim davranışı olarak değerlendirilmezler.
