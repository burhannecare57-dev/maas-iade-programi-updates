# Maaş İade ve Borç Hesaplama Programı — Güncelleme Kanalı

Bu depo yalnızca uygulamanın **herkese açık sürüm bildirimlerini (`version.json`)** ve derlenmiş Windows kurulum paketlerini (**GitHub Releases**) barındırır.

> Uygulamanın kaynak kodları gizli (Private) depoda tutulmaktadır.

## Güncel Sürüm: `v2.1.9` (2026-12-08)

- **İndirme:** [Son Sürümü İndir (v2.1.9)](https://github.com/burhannecare57-dev/maas-iade-programi-updates/releases/tag/v2.1.9)
- **Dosya Adı:** `Maas_Iade_Programi.exe`
- **Dosya Boyutu:** `59.16 MB`
- **SHA-256:** `3e1d649f908c3e26b7948d4dbca38611714755e86f69c357e258833addbfa40d`

## Değişiklik Notları

- Hesaplama İşlemleri sayfasına 7. sekme olarak Toplu Sözleşme İkramiyesi Bordrosu (375 KHK Ek 4. Madde, Şema v14) eklendi: gösterge (353,5), otomatik DV matrahı (Gelir − SGK Devlet/Sosyal Yardım), %0,5 sendika kesintisi, %0,759 damga vergisi, Eksik/Fazla ödeme modu, Kayıtlı Geçmiş ve Excel/PDF bordro çıktısı
- Maaş Kişi Borcu Cetveli (EK-1) Bölüm IV ile Bölüm V arasına yan yana Ödenen Gelir Toplamı (I + II Devlet/İşveren), Ödenen Kesinti Toplamı (II + III) ve Ödenen Net Ödeme Toplamı alt toplamları eklendi (ekran, Excel ve PDF)
- Tazminat Hesabı sekmesine satır bazlı Gün / Kıst sütunu ile + Ay / Satır Ekle ve Satır Sil butonları eklendi: tek dönem kıst seçildikten sonra ilk ayın kıstı korunarak altına farklı aylar eklenebilir
- Rapor Kesintisi sekmesinde Derece / Kademe girildiğinde ÖHT Oranı otomatik doldurulur (1–2: 120,56 | 3–4: 115,56 | 5–15: 105,56)
- Yardımcı hesaplama sekmelerinde aynı kişi ve aynı dönem için tekrar Kaydet dediğinde mükerrer kayıt yerine mevcut kayıt güncellenir (upsert), farklı dönemlerde yeni kayıt oluşturulur
- Ek Ders ve tüm yardımcı hesaplama sekmelerinde Türkçe harf duyarsız ve içerir tabanlı birim/personel filtreleme düzeltildi; tüm sayfalardaki tablolarda sütun genişlikleri düzenlenebilir (Interactive) hale getirildi
- Üst araç çubuğuna Yedekten Geri Yükle ve Raporlama → Yedekleme sekmesine Seçili Yedeği Geri Yükle butonları eklendi; Bordro Excel Veri Aktar önizleme ve eksik alan tamamlama formlarında Adı Soyadı ve T.C. Kimlik Numarası görünür hale getirildi
