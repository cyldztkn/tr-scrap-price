# Teknik dokümantasyon

Bu dokümantasyon 8 Aralık 2026 tarihinde çalışma ağacının statik incelemesine dayanır. Kodda görülen davranış anlatılır; canlı servis, dış siteler ve veri tabanı ile çalıştırma doğrulaması yapılmamıştır. Kod sembolleri JavaScript adlarıyla korunmuştur.

## Okuma yolları — Diátaxis

- **Başlarken ve işlemler:** [Kurulum ve işletim](isletim.md)
- **Referans:** [HTTP API](api.md), [Kod ve sembol envanteri](kod-referansi.md)
- **Açıklama:** [Mimari ve veri akışları](mimari.md), [Veri modeli ve karar kayıtları](veri-ve-kararlar.md)
- **Durum ve eksikler:** [Kapsam ve doğrulama raporu](dogrulama.md)

Mimari sayfası arc42 bölümlerini proje ölçeğine göre özetler; Mermaid ile C4 benzeri bağlam ve container, UML sequence ve veri modeli gösterimleri kullanır. Geçmiş kararların gerekçeleri bilinmediğinden karar kayıtları çıkarım olarak işaretlenmiştir. `swagger.js` OpenAPI 3 tanımı üretir; uygulanan davranışın kaynağı rotalar ve kontrolcülerdir.
