# Maaş İade ve Borç Hesaplama Programı — Güncelleme Kanalı

Bu depo yalnızca uygulamanın **herkese açık sürüm bildirimlerini (`version.json`)** ve derlenmiş Windows kurulum paketlerini (**GitHub Releases**) barındırır.

> Uygulamanın kaynak kodları gizli (Private) depoda tutulmaktadır.

## Güncel Sürüm: `v2.2.4` (2026-12-16)

- **İndirme:** [Son Sürümü İndir (v2.2.4)](https://github.com/burhannecare57-dev/maas-iade-programi-updates/releases/tag/v2.2.4)
- **Dosya Adı:** `Maas_Iade_Programi.exe`
- **Dosya Boyutu:** `62.89 MB`
- **SHA-256:** `77a5a7cb15b887adf56bedf55b40a36e764d5bc6cc1cf9e1393eba72ce7655ec`

## Değişiklik Notları

- Hesaplama sekmelerinden 'Takip'e Aktar' tekrar tıklandığında aynı kişi, dönem ve tutar/borç nedeni için Borç Dosya Takip'te mükerrer satır açılması önlendi; mevcut takip kaydı süreç ve evrak bilgileri korunarak güncellenir
- Borç Dosya Takip sayfasında silinen dosyalardan kaynaklanan sıra numarası atlamaları düzeltildi: silme sonrasında ve açılışta sıra numaraları otomatik 1'den başlayarak ardışık güncellenir, ayrıca araç çubuğuna manuel 'Sıra No Güncelle' butonu eklendi
- PySide6/Qt tablo başlık ve filtre bileşenlerindeki kapanış referans döngüleri giderilerek uygulama ve test kapanış kararlılığı iyileştirildi
