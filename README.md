# Maaş İade ve Borç Hesaplama Programı — Güncelleme Kanalı

Bu depo yalnızca uygulamanın **herkese açık sürüm bildirimlerini (`version.json`)** ve derlenmiş Windows kurulum paketlerini (**GitHub Releases**) barındırır.

> Uygulamanın kaynak kodları gizli (Private) depoda tutulmaktadır.

## Güncel Sürüm: `v2.2.8` (2026-12-23)

- **İndirme:** [Son Sürümü İndir (v2.2.8)](https://github.com/burhannecare57-dev/maas-iade-programi-updates/releases/tag/v2.2.8)
- **Dosya Adı:** `Maas_Iade_Programi.exe`
- **Dosya Boyutu:** `62.94 MB`
- **SHA-256:** `b13b42ba958cac4db62620cedfdea9b0ecc301dca7e43c6788aa1227150c4ad2`

## Değişiklik Notları

- III. Kesintiler (Satır 61–70): Kişi borcuna dahil seçilen kesinti kalemleri artık Hak Edilen (D) yerine Hak Edilmeyen (E) sütununa yazılır (D=0, E=C); nihai hesaplanan borç tutarı (E72) kuruşu kuruşuna korunur
- 5. Borç Dosya Takip — 2 Sekmeli Yapı (Şema v17): 'Maaş Hesaplamaları' (20 sütun, EK-1/Bordro) ve 'Diğer Hesaplamalar' (17 sütun, yardımcı hesaplama aktarımları)
- Diğer Hesaplamalar sekmesinden MEBBİS E-Alacak, Kesenek İade ve Muhasebeye Yaz. (Sayı) sütunları kaldırıldı; Dekont No girildiğinde durum otomatik TAMAMLANDI olur (Excel/PDF ve LAN RPC uyumlu)
- Her çalışma yılında her iki takip sekmesi kendi içinde 1'den başlayan bağımsız ve kalıcı artan (ASC) sıra numarasına sahiptir
