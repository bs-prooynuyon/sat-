# Wolvox Etiket - GitHub ile APK

1. GitHub'da yeni bir depo (repository) açın.
2. Bu klasörün içindekileri (.github klasörü dahil) depoya yükleyin.
3. Depoda Actions sekmesine girin. "APK olustur" otomatik başlar
   (başlamazsa "Run workflow" düğmesine basın). Yaklaşık 5-8 dakika sürer.
4. Bitince çalıştırmanın sayfasının altındaki Artifacts bölümünden
   "wolvox-etiket-apk" dosyasını indirin, zip içinden app-debug.apk çıkar.
5. APK'yı telefona atıp kurun (Bilinmeyen kaynaklara izin gerekir).
   Kamera düğmesine ilk basışta kamera izni sorulur.

Ürünler şimdilik örnek veridir. Wolvox bağlantısı ve yazıcı sonraki adımda eklenecek.
www/index.html dosyasını değiştirip yüklerseniz APK otomatik yeniden üretilir.

Uygulama adı: Hızlı Fiyat (capacitor.config.json içindeki appName).
İkon: assets klasöründeki PNG dosyaları. Değiştirmek için aynı adlarla (1024x1024) yenileyin.

Etiket tasarımı (58x40barkodetiket.arp dosyasından okundu):
- Ürün adı: sol üst, Tahoma 9 punto kalın (STOK_ADI)
- Fiyat: Tahoma 26 punto kalın, yanında "TL" (KSF1)
- Açıklama: Tahoma, fiyatın altında
- Barkod: EAN-13, altında rakamlar (BARKODU)
