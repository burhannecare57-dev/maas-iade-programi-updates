# Maaş İade ve Borç Hesaplama Programı — Güncelleme Kanalı

Bu depo yalnızca uygulamanın **herkese açık sürüm bildirimlerini (`version.json`)** ve derlenmiş Windows kurulum paketlerini (**GitHub Releases**) barındırır.

> Uygulamanın kaynak kodları gizli (Private) depoda tutulmaktadır.

## Güncel Sürüm: `v2.2.9` (2026-12-24)

- **İndirme:** [Son Sürümü İndir (v2.2.9)](https://github.com/burhannecare57-dev/maas-iade-programi-updates/releases/tag/v2.2.9)
- **Dosya Adı:** `Maas_Iade_Programi.exe`
- **Dosya Boyutu:** `62.95 MB`
- **SHA-256:** `9e541f5103d329b6c1d68c114fec01e7051c6b7c67e28e037aad42d5991a6596`

## Değişiklik Notları

- Bağımsız modda güncelleme sonrası ağ hatası düzeltildi: eski v10–v13 şemalarından v17'ye geçişte working_year NOT NULL migration hatası, güncelleme sonrası ortam değişkeni sızıntısı ve UNC ağ yolu/WAL uyumu giderildi
- Bağımsız modda gereksiz senkronizasyon izleyicisi kapatıldı, açılış hata diyaloğu çalışma rolüne duyarlı hale getirildi ve Windows log rollover kilidi (SafeRotatingFileHandler) koruması eklendi
- 3. Hesaplama İşlemleri alt sekmelerindeki (Ek Ders, Tazminat, Eğitim Öğretim, Rapor Kesintisi, Aile Yardımı, Toplu Sözleşme, Yasal Faiz) Kayıtlı Hesaplamalar tablolarına çoklu seçim (onay kutusu, başlık Tümünü Seç ve Ctrl/Shift) ile toplu silme eklendi (LAN RPC aux_calc.delete_many uyumlu)
