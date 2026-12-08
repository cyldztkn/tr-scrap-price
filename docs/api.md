# HTTP API referansı

Tüm yollar `/api/v1` öneki altındadır. Kaynak: `src/app.js`, `src/routes/*.js`, ilgili controller'lar. Tüm endpointler GET'tir. Kimlik doğrulama kodu yoktur. Aşağıdaki tablo çalışma zamanı kodunu esas alır.

| Yol | Controller metodu | Girdi | Gerçek yanıt / durum |
| --- | --- | --- | --- |
| `/prices/latest` | `priceController.getLatestPrices` | `currency` | Altı sabit şirketten bulunan en güncel kayıtların JSON dizisi. |
| `/prices/latest/:company` | `priceController.getLatestPriceByCompany` | `company`, `currency` | Nesne; kayıt yoksa 404 ve `{message}`. |
| `/prices/history/:company` | `priceController.getHistoricalPricesByCompany` | `company`, `period`, `currency` | Azalan tarihle JSON dizisi; boşsa 404. |
| `/prices/history/:company/export/html` | `exportController.exportCompanyHistoryHTML` | `company`, `period`, `currency` | HTML tablo; boş sonuçta boş tablo. |
| `/prices/category/:category` | `priceController.getCategoryPriceAnalysis` | `category`, `currency` | Tüm fiyat belgelerinden oluşturulan JSON dizisi; sınırlamalar aşağıda. |
| `/export/html` | `exportController.exportHTML` | `currency` | En son kayıtları içeren HTML tablo. |
| `/export/html/:company` | `exportController.exportCompanyLatestHTML` | `company`, `currency` | HTML tablo; kayıt yoksa 200 ile kayıt bulunamadı tablosu. |
| `/export/csv` | `exportController.exportCSV` | Yok | CSV yerine yakında mesajı. |
| `/meta/companies` | `metaController.getCompanies` | Yok | Aktif `Company` belgelerinin ada göre sıralı JSON dizisi. |
| `/meta/stats` | `metaController.getStats` | Yok | Sabit 6 şirket, 100 kayıt ve anlık tarih içeren örnek nesne. |
| `/charts/trend/:company` | `chartController.getTrendChartDataByCompany` | `company` | JSON yer tutucu mesaj. |
| `/charts/category/:category/comparison` | `chartController.getCategoryComparisonChartData` | `category` | JSON yer tutucu mesaj. |
| `/api-docs` | `swaggerUi.setup` | Yok | Swagger UI; OpenAPI tanımı `swagger.js` içinde. |

`currency` büyük harfe dönüştürülür, varsayılan `TRY`; değerler doğrulanmaz. `USD` ve `EUR` hesabı kayıtlı kur gerektirir; crawler kur alanlarını `null` üretir. Başka değerler reddedilmeyebilir ve değişmemiş fiyatlar istenen kodla etiketlenebilir. `period`, `parseInt` ile alınır; pozitif değilse 30 olur. Başlangıç `şimdi - (gün - 1)`; bitiş `şimdi` ve sorgu `$gte` / `$lt` kullanır. Dolayısıyla 1 günlük dönem yaklaşık sıfır genişliğindedir; takvim günü sınırlarına yuvarlama yoktur.

`standardize` yalnızca ilk karakteri büyütür; `asil-celik` özel olarak `Asil Çelik` olur. İsimler MongoDB'de tam eşleşir. `getLatestPrices` `Company` koleksiyonunu değil, altı şirketlik sabit listeyi kullanır. Kategori controller'ı parametreyi tümüyle büyük harfe çevirir; modelde `Ekstra`, `Grup1`, `Grup2`, `Talas` alanları karma harflidir. `getCategoryPriceAnalysis` ayrıca ara nesneye `exchangeRates` koymadığından TRY dışı dönüşüm hata üretebilir; kategori eksik olduğunda da veri beklenenden farklı olabilir.

Örnek kullanım:

```bash
curl "http://localhost:3000/api/v1/prices/latest?currency=TRY"
curl "http://localhost:3000/api/v1/prices/history/Kardemir?period=30"
curl "http://localhost:3000/api/v1/export/html/Kardemir"
```

## Hata ve kota

Genel limit dakika başına IP başına 1000, `/export` ve `/charts` için ayrıca 250'dir; Swagger UI genel limitten muaftır. Aşımda 429 ve `{ "error": "Too many requests on heavy endpoint" }` döner; genel limitin handler'ı da aynı metni kullanır. Eşleşmeyen rota 404 üretir; merkezi `errorHandler` mevcut status 200 ise 500 seçer ve `{message, stack}` döndürür; production ortamında `stack` null olur. Controller kaynaklı 404 yanıtları bu yapıyla aynı değildir. Hatalar `error.log`, kota aşımları `rate-limit.log` dosyasına eklenir.

## OpenAPI ile farklar

`swagger.js` OpenAPI 3.0 tanımlarını ve controller yorumlarını `swagger-jsdoc` ile derler; `npm run swagger-gen` sadece modülü çalıştırır, dosyaya yazan bir kod içermez. Belirtilen sunucu adreslerinin canlılığı doğrulanmamıştır. Swagger ve kök README'deki kimi şemalar/örnekler uygulamayla uyuşmaz: şirketler sarmalayıcı nesne değil dizidir; geçmiş de dizidir; CSV ve grafikler yer tutucudur; 400 para birimi doğrulaması uygulanmaz. Bu nedenle üretilen şema kusursuz sözleşme olarak kabul edilmemelidir.
