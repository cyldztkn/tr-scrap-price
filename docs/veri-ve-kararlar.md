# Veri modeli ve mimari kararlar

## MongoDB ve UML sınıf görünümü

Mongoose şemaları kaynak kabul edilmiştir. `Company` ve `Price` arasında Mongoose `ref` veya foreign key yoktur; fiyat şirket adı string olarak saklanır. Aşağıdaki ilişki mantıksaldır, veritabanında zorlanmaz.

```mermaid
classDiagram
    class Company {
        +String name gerekli benzersiz
        +String url
        +Boolean active varsayilan true
    }
    class Price {
        +String company gerekli
        +Date updateDate
        +Date fetchDate
        +Object prices
        +Object exchangeRates
        +Date createdAt
        +Date updatedAt
    }
    Company .. Price : isim ile mantiksal eslesme
```

`Price` (`src/models/Price.js`) için `prices.DKP`, `Ekstra`, `Grup1`, `Grup2`, `Talas` ve `exchangeRates.USD`, `EUR` Number; tarih varsayılanları `Date.now`, `timestamps: true`. `Company` (`src/models/Company.js`) `name` için `required` ve `unique` bildirir; `url` isteğe bağlıdır, `active` varsayılan true'dur. `unique` bir index bildirimidir; tek başına Mongoose validator değildir. Price için açık bir benzersizlik veya tarih indeksi tanımı görülmemiştir. Crawler şirket koleksiyonunu doldurmaz; bu yüzden `meta/companies` ile fiyat kayıtları birbirinden farklı olabilir. Migration, yedekleme, veri saklama süresi veya geri yükleme prosedürü repoda görülmemiştir.

Crawler'ın `createPriceDocument` metodu kaynak sayfada okunan tarihi `updateDate` olarak kullanmaz; iki tarih toplama anında oluşturulur. Kardemir ek `raw` ve `description` içerebilir, fakat bunlar Price şemasında tanımlı değildir; JSON çıktısı ve Mongoose'a kaydedilen belge aynı alanları garanti etmez.

## ADR kayıtları

Geçmişte alınan kararların tarihi, alternatifleri ve gerekçeleri depoda bulunmadığından aşağıdakiler **kabul edilmiş tarihsel kararlar değildir**; gözlemlenen uygulama ve takip gerektiren kararlardır.

### ADR-G01 — MongoDB ve Mongoose kullanımı

- **Durum:** Kodda gözlemlendi; karar geçmişi bilinmiyor.
- **Bağlam ve mevcut çözüm:** Fiyat ve şirket bilgileri Mongoose modelleriyle saklanır (`src/models/`, `src/services/priceService.js`).
- **Sonuç:** Esnek belge yapısı var; şirket referansı isimle tutulduğu için veri bütünlüğü uygulama tarafından garanti edilmemiş. Alternatifler ve seçim gerekçesi bilinmiyor.

### ADR-G02 — Uygulama içi zamanlama

- **Durum:** Kodda gözlemlendi; karar geçmişi bilinmiyor.
- **Bağlam ve mevcut çözüm:** `src/server.js` açılışta ve cron ile aynı süreçten `runAll` çağırır.
- **Sonuç:** Her uygulama örneği kendi işini zamanlar; örnek sayısı ve çakışma kontrolleri repoda doğrulanamıyor. Alternatif ve gerekçe bilinmiyor.

### ADR-G03 — Kaynaklara özgü crawler'lar

- **Durum:** Kodda gözlemlendi; karar geçmişi bilinmiyor.
- **Bağlam ve mevcut çözüm:** Beş kaynak Puppeteer, bir kaynak HTTP kullanır (`src/crawler/priceCrawler.js`).
- **Sonuç:** Site yapısı değişiklikleri ayrıştırmayı etkileyebilir; canlı uyumluluk doğrulanmadı. Seçim gerekçesi bilinmiyor.
