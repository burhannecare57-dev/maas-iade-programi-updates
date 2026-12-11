# Maaş İade ve Borç Hesaplama Programı — Güncelleme Kanalı

Bu depo yalnızca uygulamanın **herkese açık sürüm bildirimlerini (`version.json`)** ve derlenmiş Windows kurulum paketlerini (**GitHub Releases**) barındırır.

> Uygulamanın kaynak kodları gizli (Private) depoda tutulmaktadır.

## Güncel Sürüm: `v2.2.2` (2026-12-11)

- **İndirme:** [Son Sürümü İndir (v2.2.2)](https://github.com/burhannecare57-dev/maas-iade-programi-updates/releases/tag/v2.2.2)
- **Dosya Adı:** `Maas_Iade_Programi.exe`
- **Dosya Boyutu:** `62.89 MB`
- **SHA-256:** `b341ce3fe868b928d622b118e598f3b8a4619f38042cf7e6592dfdb630cc5d1d`

## Değişiklik Notları

- Ek Ders ve Tazminat hesaplamalarına ay bazlı Gelir Vergisi (GV) dilimi (%0–%40) seçimi eklendi; her ay kendi vergi dilimiyle hesaplanır, kaydedilir, geri yüklenir ve Excel/PDF raporlarında 'GV %' sütunu olarak yer alır
- PDF raporlarında üstteki personel, birim ve dönem kimlik bilgileri Excel raporunda olduğu gibi sola yaslı düzenli tablo bloğu hâline getirildi
- Excel raporlarında Personel Adı Soyadı ve Harcama / Görev Birimi hücreleri sola yaslı ve metni kaydır (wrap_text) ile birden çok sütunda birleştirildi; uzun birim adları için satır yüksekliği dinamik ayarlandı ve sağdaki T.C. Kimlik No / Dönem bloklarıyla arasına en az 2 boş hücre bırakıldı
- Uygulamadaki tüm tablo sütun başlıklarına sütun genişliği değiştikçe kelimeler arası boşluklardan canlı metin kaydırma (WordWrap) ve otomatik başlık yüksekliği eklendi
