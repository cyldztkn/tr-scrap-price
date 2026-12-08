# Dokümantasyon kapsamı ve doğrulama raporu

**Tarih:** 8 Aralık 2026  
**İncelenen Git başlığı:** `596a1ed`  
**Yöntem:** Kaynak kod ve depo dosyalarının statik incelemesi; sonuçlar canlı üretim davranışı olarak sunulmaz.

## Kapsam

| Alan | Sonuç |
| --- | --- |
| Teknik envanter ve girişler | `package.json`, `src/server.js`, `src/app.js`, yapılandırma, bağımlılıklar ve komutlar incelendi. |
| HTTP API | 12 uygulama rotası ve Swagger UI, rotalar ve ilgili controller'larla eşleştirildi. |
| Semboller ve çağrılar | Çalışan uygulama zincirindeki controller, servis, yardımcı, middleware, model ve crawler sembolleri ile test girişleri belgelendi. Anonim callback'ler işlev grubu olarak açıklandı. |
| Mimari | arc42 temaları; C4 benzeri sistem/uygulama görünümleri; Mermaid sequence, akış ve UML sınıf gösterimi hazırlandı. |
| Veri ve kararlar | Mongoose şemaları ve gözlemlenen uygulama tercihleri belgelendi; gerekçesi bilinmeyen kararlar tarihi ADR diye sunulmadı. |
| İşletim | Kurulum, ortam değişkenleri, seed etkisi, scheduler, hata/kota günlükleri ve test/dağıtım sınırları belgelendi. |
| Depo kapsamı | Kaynak, örnek JSON çıktıları, README, Swagger, örnek HTML/JS, yapılandırma ve `trash/` dosyaları envantere dahil edildi. `trash/` dosyaları aktif import zinciri dışında ayrı deneylerdir; bütün eski callback'lerinin ayrı ayrı davranış analizi yapılmadı. |

## Gerçekleştirilen kontroller

- Rotalar, controller metotları, servis çağrıları ve şemalar kaynaklarıyla karşılaştırıldı; saptanan ayrışmalar API referansında belirtildi.
- Depodaki 28 JavaScript dosyası `node --check` ile denetlendi; sözdizimi hatası görülmedi. Bu kontrol modüllerin yüklenmesini ve davranışını sınamaz.
- Markdown iç bağlantıları dosya varlığı açısından kontrol edildi.
- Paket bağımlılıkları kurulu değildi. MongoDB, ağ, Chromium veya değiştirici seed/crawler çalıştırılmadı; HTTP uçları, gerçek veri ve OpenAPI çıktısı çalışma zamanında test edilmedi. Mermaid çizimlerinin ayrıca görsel render kontrolü yapılmadı.
- Yalnızca `docs/` altında dokümantasyon oluşturuldu; kaynak kodun çalışma davranışı değiştirilmedi.

## Tespit edilen önemli eksikler ve riskler

1. Grafik ve CSV endpointleri yer tutucu, istatistikler sabit örnek veridir; Swagger/README'nin bazı yanıt şemaları kodla farklıdır.
2. Crawler kurları null saklar; TRY dışı hesaplar güvenilir değildir. Kategori analizinde kur bilgisi ara nesneden kaybolur ve kategori adında büyük/küçük harf uyuşmazlığı vardır.
3. `npm run seed` iki koleksiyonu tamamen temizler; otomatik testler ve CI tanımı bulunmamıştır.
4. Crawler kaynak tarihini fiyatın `updateDate` değeri olarak kullanmaz, yinelenen kayıt önleme yoktur; çalışma sayısı ve kaynak doğruluğu canlı ortamda sınanmamıştır.
5. Çolakoğlu HTTP agent sertifika kontrolünü kapatır; `trust proxy=true` ve Chromium `--no-sandbox` kullanılır. Güvenlik ve dağıtım ortamı ayrıca değerlendirilmelidir.
6. Geçmiş mimari karar gerekçeleri, sürüm uyumluluğu, üretim topolojisi, veri yedekleme ve kaynak sitelerin güncel uyumluluğu bilinmiyor.
7. Dahili olmayan `trash/` deneyleri için tüm fonksiyonların parametre ve dönüşleri tek tek çıkarılmadı; Swagger makine tarafından doğrulanmış ayrı bir sözleşmeye dönüştürülmedi. Bu alanlar kapsamın sınırıdır.

## Metodoloji eşlemesi

Diátaxis gezinme yapısında rehber, referans ve açıklama ayrılmıştır. arc42 proje ölçeğine uyarlanmıştır; C4 benzeri bağlam/container, UML sınıf ve sequence diyagramları Mermaid ile verilmiştir. ADR'ler çıkarım olarak işaretlenmiştir. Mevcut OpenAPI kaynağı ve bilinen uyumsuzlukları açıklanmıştır. JavaScript için sembol imzaları, parametreler, Promise dönüşleri ve yan etkiler kod referansında gösterilmiştir; kaynak dosyalara JSDoc eklenmemiştir.
