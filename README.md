# Maaş İade ve Borç Hesaplama Programı — Güncelleme Kanalı

Bu depo yalnızca uygulamanın **herkese açık sürüm bildirimlerini (`version.json`)** ve derlenmiş Windows kurulum paketlerini (**GitHub Releases**) barındırır.

> Uygulamanın kaynak kodları gizli (Private) depoda tutulmaktadır.

## Güncel Sürüm: `v2.2.7` (2026-12-22)

- **İndirme:** [Son Sürümü İndir (v2.2.7)](https://github.com/burhannecare57-dev/maas-iade-programi-updates/releases/tag/v2.2.7)
- **Dosya Adı:** `Maas_Iade_Programi.exe`
- **Dosya Boyutu:** `62.93 MB`
- **SHA-256:** `4dc4865954a268be6861c7451cd977dd86073782ad4867a6affa38311d09bc34`

## Değişiklik Notları

- Kalıcı çalışma yılı (working_year / şema v16): Farklı dönemli kayıtlar aktif çalışma yılına kaydedilir, hesaplamalar dönem yılının 1. Veri parametreleriyle yapılır
- Yıl bazlı 1'den başlayan sıra numarası: Borç Dosya Takip ve Tebligat sıra numaraları her yeni çalışma yılında 1'den başlar; silme sonrası otomatik ardışık güncellenir
- Yeni yıl manuel parametre politikası: + Yeni Yıl açıldığında vergi dilimleri, istisnalar, engellilik ve katsayılar önceki yıldan kopyalanmaz; yardımcı hesaplamalarda eksik yılda eski katsayıya sessiz fallback engellendi
- Excel/KBS aktarımda eski çalışma yılında kayıtlı bordro için büyük ve koyu harfli güncelleme/iptal onayı eklendi
- Tebligat: Tebliğ Çıkaran Birim Kurum Bilgileri'nden otomatik dolar, İl/Kaymakamlık boşsa kayıt uyarısı verir ve PDF/Excel'de noktalı resmi şablon kullanılır
- UAT düzeltmeleri: EK-1 sıfır/eksik vergi doğrulama hatası, 7 nolu raporda borç nedeni filtresi, doğrudan Takip'e Aktar working_year uyumu, aktif yıl varsayılan tarihleri, Sütunlar seçicisi ve kaydedilmemiş değişiklik koruması
