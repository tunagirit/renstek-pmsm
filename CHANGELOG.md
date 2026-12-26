# Değişiklik Günlüğü

## [0.3.4] – 2026-12-26

### Değişenler
- **Yeni uygulama simgesi biçimi:** bütün Renstek uygulamalarının simgesi aynı yuvarlak köşeli biçimde

## [0.3.3] – 2026-12-26

### Değişenler
- **Yeni sürüm numarası:** uygulama artık yeni sıradaki numarasını gösteriyor. Yeni özellik yok

## [0.3.2] – 2026-12-26

### Değişenler
- **Yeni sürüm numaralarına hazırlık:** sürümler bundan sonra 0.1.0'dan başlayan sırayla numaralanacak. Uygulama bu sürümle yeni numaraları da güncelleme olarak tanır; bu yüzden bu sürümü atlamadan kurun

## [0.3.1] – 2026-12-15

### Değişenler
- Android uygulaması artık kalıcı imza anahtarıyla imzalanır: bundan sonraki her sürüm, telefondaki uygulamanın üzerine güncelleme olarak kurulur. Daha önce kurulmuş PMSM'u bir kereliğine silip bu sürümü kurun
- Canlı demo: https://tunagirit.github.io/renstek-pmsm/

## [0.3.0] – 2026-12-15

### Eklenenler
- **Demo sürüm:** Renstek Server'da lisans yoksa uygulama demo olarak çalışır. Ekranın sol kenarında **DEMO** etiketi görünür; dokununca kalan gün ve sınırlar açılır
  - 30 günlük deneme; süre dolunca kayıtlar görüntülenebilir, yeni kayıt girilemez
  - En fazla 10 oda, 5 masa, 3 personel ve aynı anda 2 cihaz
  - Yazdırılan belgelerde "DEMO SÜRÜM — geçerli belge değildir" yazar
  - Yedek alma, dışa ve içe aktarma kapalıdır
  - Sınıra gelince "Tam sürüm için Renstek ile iletişime geçin" uyarısı çıkar
- Sunucuya lisans kodu girilince demo kısıtları kendiliğinden kalkar

## [0.2.0] – 2026-12-15

### Eklenenler
- **Yeni sürüm bildirimi her cihazda:** Renstek Server güncellenince açık ekranlarda (tarayıcı, ana ekran uygulaması, iPhone/iPad dahil) "Yeni sürüm yüklendi · **Yenile**" bildirimi çıkar; uzun süre açık kalan kasa ve telefonlar da yeni sürüme geçer
- Android uygulamasında sunucuda yeni kurulum dosyası varsa "**Güncelle**" bildirimi; uygulama kendini günceller
## [0.1.0] – 2026-12-15

### Eklenenler
- **İlk sürüm:** otel personeli için mobil uygulama; Renstek PMS ile aynı veriyi kullanır, değişiklikler resepsiyonda anında görünür
- **Giriş:** personel adına dokunup kendi 4 haneli PIN'iyle girer (sunucudaki Kurulum → Otel personeli)
- **Odalar:** oda görevlisi kendi katlarını temizlik sırasıyla görür (bugün giriş olan kirli odalar önce); temiz, kirli, temizleniyor, kontrol bekliyor, rahatsız etmeyin, bakımda
- **Temizlik:** *Temizliğe başla* / *Temizlik bitti*; kimin temizlediği ve süresi kaydedilir, oda kat şefinin kontrolüne düşer
- **Kat şefi:** kontrol bekleyen odaları onaylar ya da yeniden temizlenmeye gönderir; katları oda görevlilerine atar
- **Arıza:** odadan arıza bildirimi (konu, öncelik, açıklama); teknik servis üstlenir ve notla kapatır
- **Minibar:** tüketilenler misafirin PMS hesabına yazılır
- **Kayıp eşya:** kayıt ve teslim
- **Android uygulaması** (APK): sunucuyu Wi-Fi'da kendisi bulur, yeni sürüm gelince haber verip kendini günceller
