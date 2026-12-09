# Maaş İade ve Borç Hesaplama Programı — Güncelleme Kanalı

Bu depo yalnızca uygulamanın **herkese açık sürüm bildirimlerini (`version.json`)** ve derlenmiş Windows kurulum paketlerini (**GitHub Releases**) barındırır.

> Uygulamanın kaynak kodları gizli (Private) depoda tutulmaktadır.

## Güncel Sürüm: `v2.1.10` (2026-12-09)

- **İndirme:** [Son Sürümü İndir (v2.1.10)](https://github.com/burhannecare57-dev/maas-iade-programi-updates/releases/tag/v2.1.10)
- **Dosya Adı:** `Maas_Iade_Programi.exe`
- **Dosya Boyutu:** `62.86 MB`
- **SHA-256:** `e2eeeb7297d1133d1aa8a40eb640f09abc2bac9f488a8ee893b6cd539a4aafc3`

## Değişiklik Notları

- Hesaplama İşlemleri altındaki tüm yardımcı hesaplama sekmelerinde (Ek Ders, Tazminat, Eğitim Öğretime Hazırlık, Rapor Kesintisi, Aile Yardımı, Toplu Sözleşme, Faiz) yeni kişi girişi için satırlar, sütunlar ve personel bilgilerini tek tıkla silen Temizle butonu eklendi
- Veri sayfasına 8. sekme olarak Çalışma Tipleri sekmesi eklendi (Şema v15): 22 Ek Ders çalışma tipi ve öğrenim durumuna göre oranları (Veri Tipi Kodu, Veri Tipi, Lisans Oran, Yüksek Lisans Oran, Doktora Oran) başlangıç verisi, Excel yükleme/şablon ve LAN senkronizasyonu ile entegre edildi
- Ek Ders Hesabı sekmesi öğrenim durumuna göre hesaplama oranlarını doğrudan Veri → Çalışma Tipleri sekmesinden dinamik alacak şekilde güncellendi (oran düzenlemeleri ve yeni çalışma tipleri hesaplamaya anında yansır)
