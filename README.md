# ALP 3D Studio

Türkçe arayüzlü, tarayıcıda çalışan ücretsiz 3B sahne ve animasyon düzenleyicisi.

## Özellikler
- Küp, küre, silindir, koni, halka ve düzlem ekleme
- Nesneleri seçme, taşıma, döndürme ve boyutlandırma
- Nesne konumu, dönüşü, boyutu ve rengini düzenleme
- Kamera, ızgara, arka plan ve ışık ayarları
- Zaman çizelgesi ve ana karelerle temel animasyon
- 15 veya 20 dakikalık uzun animasyon kaydı (30 veya 40 storyboard bölümü)
- Türkçe tarayıcı seslendirmesi
- Projeyi JSON olarak kaydetme
- Sahne görüntüsünü WebM video olarak dışa aktarma

## Önemli sınırlamalar
- Film oluşturma özelliği, kullanıcının fikrinden basit ve şablon tabanlı 3B animasyon hazırlar; gerçekçi üretken yapay zekâ video üretimi değildir.
- Seslendirme tarayıcının konuşma motoruyla ayrı olarak çalınır. Mevcut WebM dışa aktarma işlemine ses eklenmez.
- Gerçekçi AI video, gelişmiş ses miksajı veya otomatik sinema kalitesi için harici bir üretim servisi ve genellikle API anahtarı gerekir.
- 15/20 dakikalık kayıt gerçek zamanlıdır; kayıt sırasında sekme açık kalmalıdır. Cihazın performansı ve tarayıcı bellek sınırları sonucu etkileyebilir.

## Çalıştırma
Proje ES modülleri ve Three.js CDN kullandığı için bir yerel web sunucusuyla açın. Örneğin VS Code Live Server veya `python -m http.server`.

Ardından `http://localhost:8000` adresini açın.

## Lisans
MIT
