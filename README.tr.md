[English](README.md) | [Türkçe](README.tr.md) | [Deutsch](README.de.md)

# ErsinPro

Kullandığım Android projektörün arayüzü yavaş çalışıyordu ve reklam içeriyordu. Cihazın donanımı da oldukça sınırlı olduğu için daha hafif, sade ve reklamsız bir ana ekran uygulaması oluşturmak istedim.

ErsinPro bu ihtiyaçtan ortaya çıktı. Uygulamayı Android 9 işletim sistemine ve 1 GB RAM'e sahip Yasomi Optive X5 projektörüm üzerinde test ederek geliştirdim. Kumandayla kolay kullanım, uygulamaların düzenlenebilmesi ve düşük donanım kapasitesine sahip cihazlarda rahat çalışması projenin temel hedefleridir.

![Eğlence satırı odaktayken ErsinPro ana ekranı](docs/media/home-v0.2.7-1080p.png)

*İngilizce arayüz, Android 13 emülatörü, 1920 × 1080. Aynı görünümün 1280 × 720 hâli: [720p ekran görüntüsü](docs/media/home-v0.2.7-720p.png). Ekran görüntülerindeki üçüncü taraf uygulama adları ve simgeleri sahiplerine aittir; iş birliği anlamına gelmez.*

**Java · Android SDK · Android 9 (API 28) ve üzeri · v0.2.7-alpha**

## Uygulama ne yapıyor?

- Eğlence ve Uygulamalar ve Araçlar satırları; kurulu uygulama simgeleri, favoriler, özel sıralama ve dikkat dağıtıcıları gizleyen Odak Modu.
- Kumandayla kullanım: başlık ve satırlar arasında Yukarı/Aşağı, satır içinde Sol/Sağ, bir uygulamayı veya Ayarlar'ı açmak için OK. Kart üzerinde OK'u basılı tutarak ya da **Ayarlar → Uygulamaları yönet** üzerinden uygulamaları gizleyebilir/gösterebilir ve sıralayabilirsiniz.
- Tarih ve karşılama mesajları da dâhil olmak üzere İngilizce, Türkçe ve Almanca arayüz.
- Ayarlar yerelde saklanır. Uygulama İnternet izni istemez ve arka planda çalışan bir servis kullanmaz.

## Gerçek cihaz üzerinde test

ErsinPro'yu fiziksel Yasomi Optive X5 cihazımda (Android 9, ARMv7, 1 GB RAM, kumanda) test ettim; HOME seçimi ve ActivityManager olaylarını ADB ve logcat ile izledim. v0.2.7-alpha, depolama erişilebilir olduğunda `BOOT_COMPLETED` / `LOCKED_BOOT_COMPLETED` ile erken başlıyor; normal açılış tamamlanması yedek yol. Cihaz üzerinde kaydedilen denemede uygulama 120,3 saniye ön planda kaldı; Ayarlar, FileManager ve Geri ile odak davranışı kontrol edildi. Aynı anahtarla imzalanmış önceki APK, geri dönüş yoludur. Ayrıntılar: [Uyumluluk](docs/compatibility.md).

Aynı X5'te ölçülen, fabrika başlatıcısının ilk görüntüsünden ErsinPro'nun ilk görüntüsüne kadar geçen süre v0.2.6-alpha'da yaklaşık 91,9 saniyeden v0.2.7-alpha'da 3,627 saniyeye indi. Bu değer, ölçülmeyen **toplam açılış süresinin** tamamı değildir. v0.2.6-alpha'da alınan bir bellek örneğinde toplam PSS yaklaşık 36 MiB idi. Yöntem ve sınırlar: [Performans](docs/performance.md).

## Derleme ve kurulum

JDK 17, PowerShell 7, Android SDK Platform 34 ve Build Tools 34.0.0 gerekir. `ANDROID_HOME` değişkenini ayarlayın veya `-SdkRoot` parametresini verin (Windows'ta Android Studio'nun standart SDK yolu da kontrol edilir).

```powershell
./tools/test.ps1
./tools/build.ps1 -Lint
```

Bu işlem ilk kullanımda yerelde üretilen bir hata ayıklama anahtarıyla `build/ersinpro-debug.apk` dosyasını oluşturur. Windows'ta Lint, boşluk içeren bir yolda başlatılamazsa `-LintJar` ile SDK'daki `lib/lint-classpath.jar` dosyasını belirtin.

Kurulum için APK'yı bir USB belleğe kopyalayıp projektörün dosya yöneticisinden açın; Android isterse bu kaynaktan kuruluma geçici olarak izin verin. ErsinPro'yu fabrika uygulama listesinden açın ve test sırasında mevcut HOME seçimini koruyun. Yerinde güncellemeler aynı imza anahtarını gerektirir.

Yerel arayüz testleri için sistem dili İngilizce olan geçici bir emülatörde `./tools/test-ui.ps1 -Serial emulator-5554` komutunu çalıştırın. CI; derlemeyi, model testlerini, yerelleştirme kontrollerini, Lint'i ve API 28 (720p) ile API 33 (1080p) kumanda testlerini çalıştırır.

## Bilinmesi gerekenler

- Üretici yazılımı, ErsinPro tercih edilen HOME uygulaması olsa bile HOME tuşunu yakalayıp kendi başlatıcısını açabilir. Root veya ürün yazılımı değişikliği gerekmez.
- Bugün uygulananlar: ana ekran, kategoriler, favoriler, Odak Modu, gizleme/gösterme ve sıralama ile yukarıdaki erken başlatma davranışı. Sonraya planlananlar: cihaz profilleri, tanılama ve uyarlanabilir performans. Bkz. [Değişiklik geçmişi](CHANGELOG.md).

## Teknik belgeler (İngilizce)

- [Mimari](docs/architecture.md) · [Uyumluluk](docs/compatibility.md) · [Performans](docs/performance.md) · [Sürüm süreci](docs/release.md)

## Katkım

Projenin fikrini, ihtiyaçlarını ve tasarım kararlarını belirledim. Geliştirme sürecinde yapay zekâ destekli araçlardan yararlandım ve uygulamayı fiziksel projektörde test ederek gerekli iyileştirmeleri yaptım. ErsinPro, OpenAI Codex'in yardımıyla geliştirildi.

[Katkı yönergeleri](CONTRIBUTING.md) · [Apache License 2.0](LICENSE)
