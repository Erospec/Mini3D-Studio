# Mini3D Studio Android MVP 0.1

Bu paket, Mini3D Studio'nun Android Studio ile APK'ya dönüştürülebilen yerel Android kabuğunu ve web tabanlı editör/önizleme MVP'sini içerir.

## Bu sürümde
- Android APK kabuğu (Kotlin + Android WebView)
- Telefona uygun Python kod editörü
- Pyodide üzerinden tarayıcı içinde Python çalıştırma
- Three.js ile canlı 3D önizleme
- Temel nesne fonksiyonları: box, sphere, cylinder, move, color, rotate
- Blender Python betiği indirme
- Ücretsiz Google Colab üzerinden manuel bulut render akışı

## APK oluşturma
1. ZIP'i aç.
2. Android Studio'da `Mini3D_Android_MVP` klasörünü aç.
3. Gradle senkronizasyonunu tamamla (Android SDK 35 ve JDK 17 gerekir).
4. Build > Build Bundle(s) / APK(s) > Build APK(s) seç.
5. APK genellikle `app/build/outputs/apk/debug/app-debug.apk` konumunda oluşur.

## Telefona yükleme
APK'yı Android cihaza gönderip aç. Gerekirse Android ayarlarından bu kaynağa uygulama yükleme izni ver.

## Render
1. Uygulamada kodu çalıştır.
2. `Blender .py indir` düğmesine bas. Dosya İndirilenler klasörüne kaydedilir.
3. `Mini3D_Studio_Render.ipynb` dosyasını Google Colab'da aç.
4. Hücreleri sırayla çalıştır; dosya yükleme adımında `mini3d_scene.py` dosyasını seç.
5. Render çıktısı MP4 olarak indirilir.

Colab ücretsiz GPU/CPU kaynaklarını, oturum süresini veya her zaman erişilebilirliği garanti etmez. Render hücresinin süresi sahneye göre değişir.

## Bilinen MVP sınırları
- Bu paket derlenmiş APK değil, APK üreten Android Studio kaynak projesidir.
- İnternet gerekir: Pyodide ve Three.js CDN'den yüklenir.
- Web editörünün Python API'si sınırlıdır; doğrudan `bpy` komutlarını çalıştırmaz.
- Blender'a aktarma temel geometriler içindir; gelişmiş materyaller, rigging, fizik ve tüm animasyon özellikleri henüz aktarılmaz.
- Bulut render şimdilik kullanıcı tarafından Colab'da başlatılır; uygulama içinden otomatik render kuyruğu/hesap bağlantısı henüz yoktur.

## Bilgisayar olmadan APK derleme (GitHub Actions)
1. ZIP'i çıkarıp proje içeriğini bir GitHub deposuna yükle (telefon tarayıcısından GitHub'a dosya yükleyebilirsin).
2. Depoda Actions sekmesini aç ve `Build Android APK` iş akışını seç.
3. `Run workflow` düğmesine bas.
4. İşlem tamamlanınca ilgili çalışmanın sayfasındaki Artifacts bölümünden `Mini3D-Studio-debug-APK` dosyasını indir.
5. ZIP içindeki `app-debug.apk` dosyasını Android telefona kur.

Bu, imzasız geliştirme/debug APK üretir; Play Store dağıtımı için ayrıca release imzalama gerekir.
