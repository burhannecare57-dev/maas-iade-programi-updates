# Maaş İade ve Borç Hesaplama Programı — Güncelleme Kanalı

Bu depo yalnızca uygulamanın **herkese açık sürüm bildirimlerini (`version.json`)** ve derlenmiş Windows kurulum paketlerini (**GitHub Releases**) barındırır.

> Uygulamanın kaynak kodları gizli (Private) depoda tutulmaktadır.

## Güncel Sürüm: `v2.1.4` (2026-12-02)

- **İndirme:** [Son Sürümü İndir (v2.1.4)](https://github.com/burhannecare57-dev/maas-iade-programi-updates/releases/tag/v2.1.4)
- **Dosya Adı:** `Maas_Iade_Programi.exe`
- **Dosya Boyutu:** `59.61 MB`
- **SHA-256:** `fe702f611b59d1e4db74d38a14c06f7788dac4db3f77ad33cc3961f56c3721b4`

## Değişiklik Notları

- Hesaplama İşlemleri 4 alt sekmeye ayrıldı: Maaş Hesabı, Ek Ders Hesabı, Tazminat Hesabı ve Eğitim Öğretime Hazırlık Ödeneği
- Veri Yönetimi sayfasına 7. sekme olarak Katsayı Bilgileri (2026 dönem katsayıları, Excel şablon/içe aktarım ve LAN senkronizasyonu) eklendi
- Ek Ders ve Tazminat sekmelerinde çoklu kalem seçimi, Dönem (Satır) x Kalem (Ödenen / Ödenmesi Gereken / Fark Sütunları) matris yapısı, toplu oran girişi ve Excel tarzı Tab/Enter gezintisi eklendi
- Tüm yardımcı hesaplama sekmelerinde modern KPI kartları, açılır/kapanır Kayıtlı Geçmiş paneli, geçmişten doğrudan Excel/PDF raporu alma ve çift tıkla ekrana geri yükleme eklendi
- Maaş Hesabı sayfasına renkli SGK/Kesinti açılır listeleri, Resmi EK-1 Raporu butonu ve tüm raporlarda oluşturulan dosyayı otomatik açma özelliği eklendi
