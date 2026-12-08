# Mimari ve akışlar

## 1. Amaç ve kapsam

Türkiye'deki hurda fiyatlarını dış kaynaklardan toplayıp MongoDB'ye kaydeden, fiyat sorgusu ve HTML çıktısı sunan Node.js servisidir. Gereksinimler ve kalite hedefleri depoda resmi olarak tanımlanmamıştır. Kaynak: `package.json`, `src/server.js`, `src/crawler/priceCrawler.js`, `src/routes/`.

## 2. Kısıtlar ve bağlam

Kod ES module kullanır; Express, Mongoose ve Puppeteer çalışma zamanı bağımlılıklarıdır. Kaynak sitelerin HTML yapısı ve ağ erişimi, MongoDB bağlantısı ve Chromium çalışma ortamı harici bağımlılıklardır. Node sürümü `package.json` içinde sabitlenmemiştir.

```mermaid
flowchart LR
    U["API istemcisi"] -->|"HTTP GET"| S["tr-scrap-price"]
    S -->|"okuma ve yazma"| DB[("MongoDB")]
    S -->|"HTTP ve tarayıcı"| W["Altı şirketin web kaynağı"]
    S -->|"JSON yazma"| F["Yerel testExports"]
```

## 3. Çözüm yaklaşımı ve yapı — C4 container ve bileşen görünümü

```mermaid
flowchart TB
    Client["İstemci"] --> App["Express uygulaması: app.js"]
    App --> Routes["routes ve controllers"]
    Routes --> Services["priceService ve exportService"]
    Services --> Models["Mongoose modelleri"]
    Models --> DB[("MongoDB")]
    Server["server.js: başlangıç ve cron"] --> Crawler["priceCrawler.runAll"]
    Crawler --> Sites["Şirket kaynakları"]
    Crawler --> Models
    Crawler --> Files["testExports JSON"]
```

Bu görünüm mantıksaldır; ayrı servis veya ayrı sunucu dağıtımı iddia etmez. `src/server.js` MongoDB'ye bağlanır, dinlemeyi başlatır ve callback içinde `runAll()` çağırır. Cron kaydı `0 7 * * *` ifadesiyle yapılır; açık saat dilimi verilmediği için çalışma ortamına bağlıdır. Logdaki 06:00 ifadesi cron ile tutarsızdır. `runAll` kendi `connectDB` fonksiyonunu da çağırır. `src/config/db.js` ayrı bir yardımcıdır ve sunucudaki import yorum satırıdır.

## 4. Çalışma zamanı: fiyat isteği

```mermaid
sequenceDiagram
    actor Kullanıcı
    participant R as Express ve priceRoutes
    participant C as priceController
    participant S as priceService
    participant M as MongoDB
    Kullanıcı->>R: GET /api/v1/prices/latest
    R->>C: getLatestPrices(req, res, next)
    C->>S: getLatestPrices(currency)
    S->>M: Her sabit şirket için findOne ve updateDate sırası
    M-->>S: Bulunan fiyat belgeleri
    S->>S: convertPriceCurrency
    S-->>C: Fiyat dizisi
    C-->>Kullanıcı: JSON
```

Aynı şekilde `/prices/latest/:company` önce `standardize`, ardından `priceService.getLatestPriceByCompany` çağırır. `/prices/history/:company` dönem sınırlarını hesaplar ve `getHistoricalPricesForPeriod` çağırır. HTML isteklerinde `exportController` → `exportService` → `priceService` → tablo üreticisi akışı vardır. `test.html` açıldığında tarayıcı hem yerel `/prices/latest`, hem yerel ve uzak `/export/html` isteklerini başlatır; bu dosya Express tarafından servis edilmez.

## 5. Veri toplama akışı

```mermaid
sequenceDiagram
    participant T as Başlangıç veya cron
    participant R as priceCrawler.runAll
    participant S as Kaynak siteler
    participant F as testExports
    participant M as MongoDB
    T->>R: runAll()
    R->>M: connectDB()
    loop Altı crawler sırayla
        R->>S: Puppeteer veya node-fetch ile al
        S-->>R: Sayfa veya JSON
        R->>R: map* ve createPriceDocument
        R->>F: JSON dosyasına yaz
        R->>M: Price.create
    end
```

Kardemir, İsdemir, Erdemir, Asil Çelik ve Kromancelik Puppeteer; Çolakoğlu `node-fetch` kullanır. Crawler'lar istisnaları kendi içinde de yakalayabildiğinden `runAll` başarı günlüğü her zaman gerçek başarı kanıtı değildir. Çalıştırma eşzamanlılığına karşı kilit veya tekrar kaydı önleme kodu görülmemiştir.

## 6. Kesitsel kavramlar ve riskler

- `app.js` CORS, JSON ve URL-encoded ayrıştırma, IP tabanlı limit, router ve hata işleyici kurar. `trust proxy` tüm proxy'ler için açıktır; dağıtımın proxy sınırları doğrulanmalıdır.
- Kimlik doğrulama veya yetkilendirme middleware'i görülmez. HTML üreticilerinde değerler HTML kaçışından geçirilmeden şablona eklenir; güvenilmeyen veri için risk değerlendirilmelidir.
- Çolakoğlu isteğinde kullanılan HTTPS agent sertifika doğrulamasını kapatır. Puppeteer `--no-sandbox` ile açılır. Bunlar gözlenen güvenlik ödünleşimleridir; gerekçeleri doğrulanmamıştır.
- Canlı fiyat doğruluğu, kaynak site izinleri, veri tazeliği, çalışma ortamı ve kurtarma hedefleri doğrulanmamıştır.

## 7. Dağıtım, kalite, açık noktalar

Repoda Dockerfile, CI/CD veya altyapı manifesti görülmemiştir. README ve Swagger farklı uzak adresler içerir; ikisinin de aktif olduğu doğrulanmamıştır. İşletim ve test koşulları için [işletim rehberine](isletim.md), eksikler için [rapora](dogrulama.md) bakın. arc42 kapsamındaki kalite senaryoları ve dağıtım topolojisi için yeterli kanıt yoktur.
