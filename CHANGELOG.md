# Sürüm Geçmişi (Changelog)

## v2.2.9 (2026-12-24)

- Bağımsız modda güncelleme sonrası ağ hatası düzeltildi: eski v10–v13 şemalarından v17'ye geçişte working_year NOT NULL migration hatası, güncelleme sonrası ortam değişkeni sızıntısı ve UNC ağ yolu/WAL uyumu giderildi
- Bağımsız modda gereksiz senkronizasyon izleyicisi kapatıldı, açılış hata diyaloğu çalışma rolüne duyarlı hale getirildi ve Windows log rollover kilidi (SafeRotatingFileHandler) koruması eklendi
- 3. Hesaplama İşlemleri alt sekmelerindeki (Ek Ders, Tazminat, Eğitim Öğretim, Rapor Kesintisi, Aile Yardımı, Toplu Sözleşme, Yasal Faiz) Kayıtlı Hesaplamalar tablolarına çoklu seçim (onay kutusu, başlık Tümünü Seç ve Ctrl/Shift) ile toplu silme eklendi (LAN RPC aux_calc.delete_many uyumlu)

- **SHA-256:** `9e541f5103d329b6c1d68c114fec01e7051c6b7c67e28e037aad42d5991a6596`

## v2.2.8 (2026-12-23)

- III. Kesintiler (Satır 61–70): Kişi borcuna dahil seçilen kesinti kalemleri artık Hak Edilen (D) yerine Hak Edilmeyen (E) sütununa yazılır (D=0, E=C); nihai hesaplanan borç tutarı (E72) kuruşu kuruşuna korunur
- 5. Borç Dosya Takip — 2 Sekmeli Yapı (Şema v17): 'Maaş Hesaplamaları' (20 sütun, EK-1/Bordro) ve 'Diğer Hesaplamalar' (17 sütun, yardımcı hesaplama aktarımları)
- Diğer Hesaplamalar sekmesinden MEBBİS E-Alacak, Kesenek İade ve Muhasebeye Yaz. (Sayı) sütunları kaldırıldı; Dekont No girildiğinde durum otomatik TAMAMLANDI olur (Excel/PDF ve LAN RPC uyumlu)
- Her çalışma yılında her iki takip sekmesi kendi içinde 1'den başlayan bağımsız ve kalıcı artan (ASC) sıra numarasına sahiptir

- **SHA-256:** `b13b42ba958cac4db62620cedfdea9b0ecc301dca7e43c6788aa1227150c4ad2`

## v2.2.7 (2026-12-22)

- Kalıcı çalışma yılı (working_year / şema v16): Farklı dönemli kayıtlar aktif çalışma yılına kaydedilir, hesaplamalar dönem yılının 1. Veri parametreleriyle yapılır
- Yıl bazlı 1'den başlayan sıra numarası: Borç Dosya Takip ve Tebligat sıra numaraları her yeni çalışma yılında 1'den başlar; silme sonrası otomatik ardışık güncellenir
- Yeni yıl manuel parametre politikası: + Yeni Yıl açıldığında vergi dilimleri, istisnalar, engellilik ve katsayılar önceki yıldan kopyalanmaz; yardımcı hesaplamalarda eksik yılda eski katsayıya sessiz fallback engellendi
- Excel/KBS aktarımda eski çalışma yılında kayıtlı bordro için büyük ve koyu harfli güncelleme/iptal onayı eklendi
- Tebligat: Tebliğ Çıkaran Birim Kurum Bilgileri'nden otomatik dolar, İl/Kaymakamlık boşsa kayıt uyarısı verir ve PDF/Excel'de noktalı resmi şablon kullanılır
- UAT düzeltmeleri: EK-1 sıfır/eksik vergi doğrulama hatası, 7 nolu raporda borç nedeni filtresi, doğrudan Takip'e Aktar working_year uyumu, aktif yıl varsayılan tarihleri, Sütunlar seçicisi ve kaydedilmemiş değişiklik koruması

- **SHA-256:** `4dc4865954a268be6861c7451cd977dd86073782ad4867a6affa38311d09bc34`

## v2.2.6 (2026-12-22)

- Bordro Kayıt İşlemleri ekranında seçili personelin tüm bordro dönemleri ve geçmişi tablosundan tekli/çoklu dönem silme (hesaplaması varsa pasifleştirme) ve sağ tık menüsü eklendi
- Program genelindeki tüm tablolarda en son eklenen kaydın en son satır ve sıra numarasını alması için artan (ASC) sıralama standardına geçildi
- Hesaplama arşivi mükerrer tespiti, sürüm iptal bağlantısı ve yardımcı hesaplama geçmiş tabloları artan sıralamaya uyumlu hale getirildi
- Artan (ASC) tablo sıralaması kuralı proje kurallarına ve regresyon test paketine kalıcı olarak işlendi

- **SHA-256:** `f59024f1b7992911814109af72f69a99075e96332c9d9a0a7361df7a6e0087d2`

## v2.2.5 (2026-12-21)

- Maaş Hesabı sekmesinde Personel/Bordro Kaydı açılır listesine Türkçe karakter duyarsız canlı yazarak filtreleme ve T.C.K.N. araması eklendi
- Bordro Kayıt, Veri ve Tebligat tablolarında checkbox işaretlemeden tek/çoklu satır seçip silme, donmuş sütun algılama ve kaydedilmemiş yeni satır kaldırma desteği eklendi
- Excel/KBS veri aktarımında silinen kaydın yeniden aktarımı, mevcut aktif kaydın mükerrer açmadan güncellenmesi ve ön izleme/aktarım aşamasında çalışma yılı farkı uyarısı eklendi
- Yardımcı hesaplama sekmelerinde 0,00 TL Takip'e Aktar koruması, Kayıtlı Geçmiş düğmesi standardizasyonu, Tazminat etiket düzenlemesi ve uygulama genelinde tutarlı uyarı/hata mesajları sağlandı
- Borç Dosya Takip listesi artan sıra numarası (1, 2, 3...) düzenine geçirildi
- Uygulama genelinde arayüz ve arka katmanda (ApplicationController) merkezi rol/yetki güvenlik kalkanı tamamlanarak İzleyici (salt okunur) kullanıcıların veritabanına yazması engellendi

- **SHA-256:** `a3e564ff5609ef7071b2c8de692ceaf95396cbe8005c22545b96c3dfcc5ddd86`

## v2.2.4 (2026-12-16)

- Hesaplama sekmelerinden 'Takip'e Aktar' tekrar tıklandığında aynı kişi, dönem ve tutar/borç nedeni için Borç Dosya Takip'te mükerrer satır açılması önlendi; mevcut takip kaydı süreç ve evrak bilgileri korunarak güncellenir
- Borç Dosya Takip sayfasında silinen dosyalardan kaynaklanan sıra numarası atlamaları düzeltildi: silme sonrasında ve açılışta sıra numaraları otomatik 1'den başlayarak ardışık güncellenir, ayrıca araç çubuğuna manuel 'Sıra No Güncelle' butonu eklendi
- PySide6/Qt tablo başlık ve filtre bileşenlerindeki kapanış referans döngüleri giderilerek uygulama ve test kapanış kararlılığı iyileştirildi

- **SHA-256:** `77a5a7cb15b887adf56bedf55b40a36e764d5bc6cc1cf9e1393eba72ce7655ec`

## v2.2.3 (2026-12-14)

- Aile Yardımı Hesabı ve diğer yardımcı hesaplama sekmelerinden geçmiş yıl başlangıçlı dönemler 'Takip'e Aktar' edildiğinde kaydın aktif çalışma yılı filtresi nedeniyle gizlenmesi düzeltildi; aktarılan kayıtlar Borç Dosya Takip sayfasında anında görünür
- Borç Dosya Takip sayfasında fare/klavye ile seçilen (checkbox işaretsiz veya çoklu seçili) satırlar ile henüz kaydedilmemiş yeni satırların 'Seçilileri Sil' butonunda algılanmaması düzeltildi; üst seçim sayacı anlık güncellenir

- **SHA-256:** `7900034e45fdbd1233ffaafdd6f2e15142b2182e00e6d76dcd01cf2accfbbf17`

## v2.2.2 (2026-12-11)

- Ek Ders ve Tazminat hesaplamalarına ay bazlı Gelir Vergisi (GV) dilimi (%0–%40) seçimi eklendi; her ay kendi vergi dilimiyle hesaplanır, kaydedilir, geri yüklenir ve Excel/PDF raporlarında 'GV %' sütunu olarak yer alır
- PDF raporlarında üstteki personel, birim ve dönem kimlik bilgileri Excel raporunda olduğu gibi sola yaslı düzenli tablo bloğu hâline getirildi
- Excel raporlarında Personel Adı Soyadı ve Harcama / Görev Birimi hücreleri sola yaslı ve metni kaydır (wrap_text) ile birden çok sütunda birleştirildi; uzun birim adları için satır yüksekliği dinamik ayarlandı ve sağdaki T.C. Kimlik No / Dönem bloklarıyla arasına en az 2 boş hücre bırakıldı
- Uygulamadaki tüm tablo sütun başlıklarına sütun genişliği değiştikçe kelimeler arası boşluklardan canlı metin kaydırma (WordWrap) ve otomatik başlık yüksekliği eklendi

- **SHA-256:** `b341ce3fe868b928d622b118e598f3b8a4619f38042cf7e6592dfdb630cc5d1d`

## v2.2.1 (2026-12-10)

- Ek Ders, Tazminat, Eğitim Öğretime Hazırlık Ödeneği, Rapor Kesintisi ve Aile Yardımı sekmelerine 'Faiz Hesaplansın' seçim kutusu eklendi: işaretlendiğinde ana tablonun Net Borç (TL) sütununun hemen devamına (ilgili ayın 5. günü -> güncel tarih, ana para = net borç) 6 yasal faiz sütunu ve Excel/PDF çıktıları tek bütünleşik tablo olarak eklenir
- Tazminat Hesabı sekmesine yalnızca Ek Gösterge Oranı ve Yan Ödeme kalemlerinin brüt tutarı üzerinden seçili dilimde (%15–%40) kesinti yapan Gelir Vergisi (GV) seçim kutusu ve tablo/rapor sütunu eklendi
- Tazminat Hesabı araç çubuğu sadeleştirildi (+ Ay/Satır Ekle, Satır Sil, Tümüne Yay ve Sütun Sil butonları kaldırıldı)

- **SHA-256:** `f8ecc91f735a5a160842d3835fe8b38226b62c96e0f3cd723316bbaac1a23e2e`

## v2.1.10 (2026-12-09)

- Hesaplama İşlemleri altındaki tüm yardımcı hesaplama sekmelerinde (Ek Ders, Tazminat, Eğitim Öğretime Hazırlık, Rapor Kesintisi, Aile Yardımı, Toplu Sözleşme, Faiz) yeni kişi girişi için satırlar, sütunlar ve personel bilgilerini tek tıkla silen Temizle butonu eklendi
- Veri sayfasına 8. sekme olarak Çalışma Tipleri sekmesi eklendi (Şema v15): 22 Ek Ders çalışma tipi ve öğrenim durumuna göre oranları (Veri Tipi Kodu, Veri Tipi, Lisans Oran, Yüksek Lisans Oran, Doktora Oran) başlangıç verisi, Excel yükleme/şablon ve LAN senkronizasyonu ile entegre edildi
- Ek Ders Hesabı sekmesi öğrenim durumuna göre hesaplama oranlarını doğrudan Veri → Çalışma Tipleri sekmesinden dinamik alacak şekilde güncellendi (oran düzenlemeleri ve yeni çalışma tipleri hesaplamaya anında yansır)

- **SHA-256:** `e2eeeb7297d1133d1aa8a40eb640f09abc2bac9f488a8ee893b6cd539a4aafc3`

## v2.1.9 (2026-12-08)

- Hesaplama İşlemleri sayfasına 7. sekme olarak Toplu Sözleşme İkramiyesi Bordrosu (375 KHK Ek 4. Madde, Şema v14) eklendi: gösterge (353,5), otomatik DV matrahı (Gelir − SGK Devlet/Sosyal Yardım), %0,5 sendika kesintisi, %0,759 damga vergisi, Eksik/Fazla ödeme modu, Kayıtlı Geçmiş ve Excel/PDF bordro çıktısı
- Maaş Kişi Borcu Cetveli (EK-1) Bölüm IV ile Bölüm V arasına yan yana Ödenen Gelir Toplamı (I + II Devlet/İşveren), Ödenen Kesinti Toplamı (II + III) ve Ödenen Net Ödeme Toplamı alt toplamları eklendi (ekran, Excel ve PDF)
- Tazminat Hesabı sekmesine satır bazlı Gün / Kıst sütunu ile + Ay / Satır Ekle ve Satır Sil butonları eklendi: tek dönem kıst seçildikten sonra ilk ayın kıstı korunarak altına farklı aylar eklenebilir
- Rapor Kesintisi sekmesinde Derece / Kademe girildiğinde ÖHT Oranı otomatik doldurulur (1–2: 120,56 | 3–4: 115,56 | 5–15: 105,56)
- Yardımcı hesaplama sekmelerinde aynı kişi ve aynı dönem için tekrar Kaydet dediğinde mükerrer kayıt yerine mevcut kayıt güncellenir (upsert), farklı dönemlerde yeni kayıt oluşturulur
- Ek Ders ve tüm yardımcı hesaplama sekmelerinde Türkçe harf duyarsız ve içerir tabanlı birim/personel filtreleme düzeltildi; tüm sayfalardaki tablolarda sütun genişlikleri düzenlenebilir (Interactive) hale getirildi
- Üst araç çubuğuna Yedekten Geri Yükle ve Raporlama → Yedekleme sekmesine Seçili Yedeği Geri Yükle butonları eklendi; Bordro Excel Veri Aktar önizleme ve eksik alan tamamlama formlarında Adı Soyadı ve T.C. Kimlik Numarası görünür hale getirildi

- **SHA-256:** `3e1d649f908c3e26b7948d4dbca38611714755e86f69c357e258833addbfa40d`

## v2.1.8 (2026-12-07)

- Veri → Katsayı Bilgileri sekmesine Aile Yardımı Göstergesi (2.273), Çocuk Yardımı Göstergesi (0-6 yaş: 500) ve Çocuk Yardımı Göstergesi (6-18 yaş: 250) sütunları ile onaylı **Seçilileri Sil** butonu eklendi (Şema v13)
- Hesaplama İşlemleri sayfasına 6. alt sekme olarak **Aile Yardımı Hesabı** (657 DMK m.202–206) eklendi (`Faiz Hesabı` 7. sekme); 2 katmanlı başlıklı, resmi açıklama + yazıyla tutar paragraflı ve 2'li imza bloklu Excel/PDF raporları eklendi
- Onaylayanlar ve Katsayı Bilgileri sekmelerindeki satır seçim hatası (`_toggle_row_check`) ile tüm tablo modellerindeki `Qt.CheckState.Unchecked` seçim kaldırma hatası giderildi

- **SHA-256:** `10da61fa4c024ca0892b9215a44f56d965348e927c3d0d08502e4b3380365131`

## v2.1.7 (2026-12-03)

- Ek Ders Hesabı, Tazminat Hesabı ve Eğitim Öğretime Hazırlık Ödeneği sekmelerine Fazla Ödeme (Kişi Borcu) / Eksik Ödeme (Fark Ödeme) seçimi eklendi; Eksik Ödeme modunda fark pozitif hesaplanır
- 657 DMK m.152/III uyarınca Rapor Kesintisi sekmesi eklendi (Şema v12): personel seçildiğinde Ad Soyad, T.C.K.N. ve Ünvan tabloya otomatik aktarılır; 12 sütunlu kurumsal Excel/PDF cetveli üretir
- Tüm modüllerdeki Excel ve PDF raporları program dizinindeki `Raporlar` klasörüne otomatik kaydedilip açılacak şekilde güncellendi
- Rapor Kesintisi (5. sekme) ve Faiz Hesabı (6. sekme) sıralaması ile tüm hesaplama sekmelerindeki üst bilgilendirme şeritleri ve form düzeni hizalandı

- **SHA-256:** `9b9728ed3b881fac6243be7557dfabb7abe45bead2f6e8517b01fcd450ae318c`

## v2.1.6 (2026-12-02)

- Faiz Hesabı (3095 Sayılı Kanuni Faiz) alt sekmesi, 1984–2026 11 resmi faiz dönemi (%9 → %24 → %31), Yasal Faiz Oranları yönetim penceresi ve 2 sekmeli Excel / A4 yatay PDF raporları eklendi (Şema v11)
- 7 ana sayfa ve 15 alt sekmenin tamamını kapsayan, F1 kısayollu aranabilir Sayfa Bazlı Yardım Merkezi eklendi

- **SHA-256:** `4efdba96a34f2eb2b6ab708b7b686d6abd3e33d0d29797e9e6410260e8762a42`

## v2.1.5 (2026-12-02)

- PyInstaller tek dosya EXE otomatik güncelleme sonrası `_MEI...\python313.dll` yükleme hatası giderildi
- Windows 11 QSpinBox yıl seçimi görünürlüğü, Ocak/Temmuz yarıyıl katsayı sadeleştirmesi (Şema v10), Çıkış onay butonu, EK-1 uzun birim adı sarmalaması ve 2'li imza bloğu iyileştirmeleri yapıldı

- **SHA-256:** `193ff3a7f067d27c5514be2909746dd4419fa1489b149396be1c383598b41994`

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
