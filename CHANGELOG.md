# Sürüm Geçmişi (Changelog)

## v2.1.4 (2026-12-02)

- Hesaplama İşlemleri 4 alt sekmeye ayrıldı: Maaş Hesabı, Ek Ders Hesabı, Tazminat Hesabı ve Eğitim Öğretime Hazırlık Ödeneği
- Veri Yönetimi sayfasına 7. sekme olarak Katsayı Bilgileri (2026 dönem katsayıları, Excel şablon/içe aktarım ve LAN senkronizasyonu) eklendi
- Ek Ders ve Tazminat sekmelerinde çoklu kalem seçimi, Dönem (Satır) x Kalem (Ödenen / Ödenmesi Gereken / Fark Sütunları) matris yapısı, toplu oran girişi ve Excel tarzı Tab/Enter gezintisi eklendi
- Tüm yardımcı hesaplama sekmelerinde modern KPI kartları, açılır/kapanır Kayıtlı Geçmiş paneli, geçmişten doğrudan Excel/PDF raporu alma ve çift tıkla ekrana geri yükleme eklendi
- Maaş Hesabı sayfasına renkli SGK/Kesinti açılır listeleri, Resmi EK-1 Raporu butonu ve tüm raporlarda oluşturulan dosyayı otomatik açma özelliği eklendi

- **SHA-256:** `fe702f611b59d1e4db74d38a14c06f7788dac4db3f77ad33cc3961f56c3721b4`

## v2.1.3 (2026-11-28)

- LAN İstemci/Sunucu modunda Excel ve KBS Bordro ön izleme sırasında oluşan 'preview_file() unexpected keyword argument mode' hatası giderildi
- ExcelImportService, LanServer ve LanClient ön izleme parametreleri geriye dönük uyumlu hale getirildi

- **SHA-256:** `52b3a0baa14311a473c048c3fefcad322bf4785c3bc28f7fe27087803cab7972`

## v2.1.2 (2026-11-24)

- MEB ve kurumsal ağlarda yaşanan SSL sertifika doğrulama hatası giderildi (Windows CryptoAPI / truststore ve ROOT+CA sertifika deposu desteği)
- Python 3.13 katı X.509 doğrulamasının kurumsal SSL sertifikalarını reddetmesi sorunu çözüldü
- Kurumsal özel CA dosyası (MAAS_IADE_CA_BUNDLE / SSL_CERT_FILE) ve ayrıntılı SSL hata bildirimi eklendi

- **SHA-256:** `3004911cc48f5fffc48573139170729e3531d2c33d07b186b2b0d91420514c2c`

## v2.1.1 (2026-11-24)

- Kullanıcı Girişi (Şifre Kaydet, Yıl Seçimi/Yeni Yıl, Ağ Ayarları, Güncelleme) ve Kullanıcı Yetkilendirme ekranı eklendi
- Çalışma yılı izolasyonu eklendi: yalnızca seçili çalışma yılının kayıt ve raporları gösterilir
- Hesaplama ekranında III. Kesintiler (Satır 61-70) çoklu seçim listesi, canlı tutar kutucukları ve anlık otomatik hesaplama eklendi
- Veri sayfasına Onaylayanlar sekmesi ve her bilgisayara özel yerel varsayılan imza seçimi (EK-1 Excel/PDF uyumlu) eklendi
- Raporlama ekranında mükerrer hesaplama tespiti ve güvenli silme özelliği eklendi
- 300+ kayıtlı Bordro Kayıt tablosunda donmuş sütunlardaki satır kayması sorunu giderildi

- **SHA-256:** `aadc74899a62a48ff5f72f1f348838e2f2800e3fcc2266ed3f780cf2cf27a492`

## v2.1.0 (2026-11-23)

- 83 Sıra No.lu Genel Tebliğ EK-1 ve KBS bordro hesaplama motoru
- Yerleşik şifreli SQLite LAN sunucusu ve çok kullanıcılı senkronizasyon
- Üst başlık düzeni, yardım mevzuat belgeleri ve kurumsal ağ uyumlu otomatik güncelleme kontrolü

- **SHA-256:** `69261182d2e28d46df14aa867b450ec6c6d776f5dd475c736c913b68b34b178e`
