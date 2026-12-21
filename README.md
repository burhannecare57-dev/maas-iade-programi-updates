# Maaş İade ve Borç Hesaplama Programı — Güncelleme Kanalı

Bu depo yalnızca uygulamanın **herkese açık sürüm bildirimlerini (`version.json`)** ve derlenmiş Windows kurulum paketlerini (**GitHub Releases**) barındırır.

> Uygulamanın kaynak kodları gizli (Private) depoda tutulmaktadır.

## Güncel Sürüm: `v2.2.5` (2026-12-21)

- **İndirme:** [Son Sürümü İndir (v2.2.5)](https://github.com/burhannecare57-dev/maas-iade-programi-updates/releases/tag/v2.2.5)
- **Dosya Adı:** `Maas_Iade_Programi.exe`
- **Dosya Boyutu:** `62.90 MB`
- **SHA-256:** `a3e564ff5609ef7071b2c8de692ceaf95396cbe8005c22545b96c3dfcc5ddd86`

## Değişiklik Notları

- Maaş Hesabı sekmesinde Personel/Bordro Kaydı açılır listesine Türkçe karakter duyarsız canlı yazarak filtreleme ve T.C.K.N. araması eklendi
- Bordro Kayıt, Veri ve Tebligat tablolarında checkbox işaretlemeden tek/çoklu satır seçip silme, donmuş sütun algılama ve kaydedilmemiş yeni satır kaldırma desteği eklendi
- Excel/KBS veri aktarımında silinen kaydın yeniden aktarımı, mevcut aktif kaydın mükerrer açmadan güncellenmesi ve ön izleme/aktarım aşamasında çalışma yılı farkı uyarısı eklendi
- Yardımcı hesaplama sekmelerinde 0,00 TL Takip'e Aktar koruması, Kayıtlı Geçmiş düğmesi standardizasyonu, Tazminat etiket düzenlemesi ve uygulama genelinde tutarlı uyarı/hata mesajları sağlandı
- Borç Dosya Takip listesi artan sıra numarası (1, 2, 3...) düzenine geçirildi
- Uygulama genelinde arayüz ve arka katmanda (ApplicationController) merkezi rol/yetki güvenlik kalkanı tamamlanarak İzleyici (salt okunur) kullanıcıların veritabanına yazması engellendi
