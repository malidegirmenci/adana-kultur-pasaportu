# Adana Kültür Pasaportu — Tarihî Yapılar Keşif Rehberi

Adana'nın 1700 yıllık kültürel mirasını (Adana Garı, Taşköprü, Büyük Saat, Yağ Camii ve Ramazanoğlu Konağı) etkileşimli harita, eski-yeni zaman penceresi, arşiv dosyası ve oyunlaştırılmış kaşif görevleriyle tanıtan lise düzeyi TÜBİTAK araştırma projesi.

## Öne Çıkan Özellikler

- **CARTO Basemaps API Entegrasyonu:** `CARTO_API_KEY` (`?key=...`) ile **Voyager Sepya**, **Positron Açık**, **Dark Matter Gece** ve **Esri Uydu** harita altlıkları.
- **Kesintisiz Çevrimdışı Yedek:** İnternet erişimi olmadığında otomatik veya tek tıkla geçilebilen **Tarihî Parşömen SVG Haritası**.
- **Rota Analizi ve Rehberli Tur:** 5 yapı arası Haversine mesafe/yürüyüş süresi hesabı, adım adım **Rota Turu** ve **Konumum (GPS)** desteği.
- **Dönem Filtreleme ve 1700 Yıllık Tarih Şeridi:** Roma, Ramazanoğulları, Osmanlı dönemlerine göre filtreleme ve tüm yapıları tek ekranda gösteren kronoloji penceresi.
- **Zaman Penceresi (Before–After):** Eski/Günümüz karşılaştırma kaydırıcısı, hızlı geçiş düğmeleri ve mimari detay noktaları.
- **5 Farklı Kaşif Görevi + Canlı Sertifika Önizlemesi:** İpucu destekli görevler, mühür/konfeti geri bildirimi ve yüksek çözünürlüklü PNG sertifika üretici.

## Entegre Edilen Gerçek Arşiv Fotoğrafları (`img/`)

Word araştırma dosyasındaki **17 adet tarihî ve güncel fotoğraf** optimize edilerek `img/` klasörüne yerleştirilmiş ve uygulamaya doğrudan bağlanmıştır:

- **Adana Garı (3 fotoğraf):** `gar-eski.jpg`, `gar-kartpostal.jpg`, `gar-gunumuz.jpg`
- **Adana Taşköprü (8 fotoğraf):** `taskopru-osmanli-kartpostal.jpg`, `taskopru-19yy.jpg`, `taskopru-kapali-carsi.jpg`, `taskopru-20yy-orta.jpg`, `taskopru-cumhuriyet-kartpostal.jpg`, `taskopru-1949-trafik.jpg`, `taskopru-gunumuz.jpg`, `taskopru-restorasyon-kemer.jpg`
- **Adana Büyük Saat (2 fotoğraf):** `buyuksaat-eski.jpg`, `buyuksaat-gunumuz.jpg`
- **Adana Yağ Camii (2 fotoğraf):** `yagcamii-eski.jpg`, `yagcamii-gunumuz.jpg`
- **Ramazanoğlu Konağı (2 fotoğraf):** `ramazanoglu-eski.jpg`, `ramazanoglu-gunumuz.jpg`

> Not: Projeyi paylaşırken veya yayınlarken `index.html` ile birlikte `img/` klasörünü de aynı dizinde bulundurmanız gerekir. Görsel dosyaları bulunamazsa uygulama otomatik olarak yerleşik SVG mimari çizimlere geri döner.

## CARTO API Anahtarı Güvenlik Notu

CARTO Basemaps anahtarları istemci tarafı harita katmanları (`?key=...`) için tasarlanmıştır. Projeyi herkese açık yayınlarken (ör. GitHub Pages) CARTO panelinden veya yeni bir anahtar talep ederken kullanım limitlerini takip etmeniz önerilir.
