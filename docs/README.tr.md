[English](../README.md) | [Türkçe](README.tr.md) | [Deutsch](README.de.md)

# ErsinPro

*Az bellekli cihazlarda kumanda ile kullanım için tasarlanmış yerel Android TV başlatıcısı.*

ErsinPro, kumandayla kullanılan televizyon ve projektörler için Java ile geliştirilmiş bir Android başlatıcısıdır. Android 9 (API 28) ve 1 GB RAM'e sahip Yasomi Optive X5 üzerinde geliştirildi ve test edildi.

## Projenin çıkış noktası

ErsinPro, kendi Android projektörümün yavaş çalışan ve reklam içeren arayüzüne alternatif oluşturmak amacıyla başlattığım kişisel bir projedir.

Düşük donanım kapasitesine sahip cihazlarda da rahat kullanılabilecek, sade, hafif ve reklamsız bir ana ekran uygulaması oluşturmak istedim.

Proje; kumandayla kolay kullanım, düşük kaynak tüketimi, kişiselleştirme ve gereksiz dikkat dağıtıcı unsurlardan uzak bir arayüz üzerine odaklanıyor. Yapay zekâ destekli geliştirme araçlarından yararlanarak uygulamanın gereksinimlerini belirledim, tasarım kararlarını aldım ve fiziksel cihaz üzerinde test ve iyileştirme çalışmaları gerçekleştirdim.

## Modern Clean ekran görüntüleri

![ErsinPro Modern Clean ana ekranı, 1080p, eğlence satırı odakta](media/home-v0.2.7-1080p.png)

*Projenin test uygulamalarıyla Odak Modu. İngilizce arayüz, Android 13 emülatörü, 1920 × 1080.* [Aynı emülatörde 1280 × 720 görünümü](media/home-v0.2.7-720p.png)

Ekran görüntülerinde yer alan üçüncü taraf uygulama adları, logoları ve simgeleri ilgili hak sahiplerine aittir. Yalnızca başlatıcının işlevlerini göstermek için kullanılır ve iş birliği ya da onay anlamına gelmez.

## Özellikler ve kumandayla kullanım

- Eğlence ve Uygulamalar ve Araçlar için bağımsız yatay kaydırma satırları, kurulu uygulama simgeleri.
- Otomatik ve elle kategorileştirme, favoriler, özel sıralama, ana ekranda görünürlük ve Odak Modu.
- İngilizce, Türkçe ve Almanca menüler, tarih biçimleri ve karşılama mesajları.
- Yerel ayarlar ve okunamayan yapılandırmadan kurtarma. Uygulama İnternet izni istemez ve sürekli çalışan bir servis kullanmaz.

Yukarı ve Aşağı ile başlık ve satırlar arasında, Sol ve Sağ ile satır içinde gezinin. OK ile bir uygulamayı veya Ayarlar'ı açın. Kart üzerinde OK tuşunu basılı tutarak veya **Ayarlar → Uygulamaları yönet** üzerinden seçeneklere ulaşın. Karttayken Geri odağı Ayarlar'a taşır. Harici bir uygulamadan dönüşte önceki kart görünür durumdaysa odak yeniden o karta gelir.

Kodi için ana ekranda gösterme veya gizleme seçimi uygulama paketi üzerinden korunur. Tanınan Optive X5 cihazlarında bir defaya mahsus gizleme varsayılanı uygulanır. Genel model adı bildiren ürün yazılımlarında bu seçim elle yapılabilir. Fabrika başlatıcısı ve yayın uygulamaları kendi görünürlük ayarlarını korur.

## Fiziksel cihaz doğrulaması

Referans cihaz, Android 9 (API 28), ARMv7, 1 GB RAM ve yön tuşlu kumandaya sahip Yasomi Optive X5'tir. Cihaz testlerinde HOME seçimi ve ActivityManager olayları ADB (TCP/IP) ve Logcat ile izlendi. Ürün yazılımı, ErsinPro tercih edilen Android HOME olarak kalsa bile fabrika başlatıcısını doğrudan açabilir.

v0.2.6-alpha, `BOOT_COMPLETED` ile tek seferlik başlatmayı ekledi. v0.2.7-alpha, kullanıcı depolaması erişilebilir olduğunda `LOCKED_BOOT_COMPLETED` olayını da işliyor, normal açılış tamamlanması ise yedek yol. Cihaz üzerinde 120,3 saniye ön planda kalma, Ayarlar, FileManager ve Geri ile odağı geri yükleme kontrol edildi. Aynı anahtarla imzalanmış önceki APK geri dönüş seçeneğidir. [Cihaz testi ve geri dönüş](compatibility.md)

## Performans ölçümleri

| X5 ölçümü | Sonuç |
| --- | --- |
| Fabrika başlatıcısının ilk görüntüsünden ErsinPro'nun ilk görüntüsüne, v0.2.6-alpha | Yaklaşık 91,9 sn |
| Aynı aralık, v0.2.7-alpha | 3,627 sn |
| Bu aralıktaki azalma | Yaklaşık %96,1 |
| Fiziksel cihazda bellek örneği, v0.2.6-alpha | Toplam PSS 36.858 KiB (yaklaşık 36 MiB) |

Ölçüm fabrika başlatıcısının ilk görüntüsüyle başlar. Güç düğmesinden ana ekrana geçen toplam süre ölçüm kapsamı dışındadır. Karşılaştırma, aynı X5 üzerinde sürüm başına gözlenen bir yeniden başlatmaya dayanır. PSS tek bir andaki süreç bellek ölçümüdür. [Ölçüm yöntemi ve emülatör sonuçları](performance.md)

## Mimari ve depo yapısı

| Dizin | İçerik |
| --- | --- |
| `launcher/src/org/ersinpro/launcher/` | Ana ekran, odak yönetimi, uygulama keşfi, simge önbelleği ve tercihler |
| `launcher/res/` | Temalar, uygulamaya ait görseller ve çeviriler |
| `tests/` | Model ve Android cihaz testleri, harici deneme oynatıcısı |
| `tools/` | PowerShell derleme, test ve emülatör araçları |
| `.github/workflows/` | Android derleme ve emülatör testleri |
| `docs/` | Mimari kararlar, uyumluluk ve ölçüm kayıtları |

İki yatay kaydırıcı, ekranın görünür alanına yakın simgeleri önbelleğe alır ve ekran dışında kalan görsellere ait referansları bırakır. Bitmap önbelleği sınırlıdır. Odak, kart boyutunu değiştirmeyen ince bir çizgiyle gösterilir. [Mimari kararlar](architecture.md)

## Derleme ve kurulum

Depo kökünde JDK 17, PowerShell 7, Android SDK Platform 34 ve Build Tools 34.0.0 kullanın. `ANDROID_HOME` değişkenini ayarlayın veya `-SdkRoot` parametresini verin. Windows'ta Android Studio'nun standart SDK yolu da kontrol edilir.

```powershell
./tools/test.ps1
./tools/build.ps1 -Lint
```

Derleme, `build/ersinpro-debug.apk` dosyasını oluşturur ve ilk kullanımda yerel bir hata ayıklama anahtarı üretir. Windows'ta Lint, boşluk içeren bir yol nedeniyle başlatılamazsa `-LintJar` ile SDK içindeki `lib/lint-classpath.jar` dosyasını belirtin.

APK'yı USB belleğe kopyalayıp projektörün dosya yöneticisinden açın. Android isterse bu kaynaktan kuruluma geçici olarak izin verin. Cihaz doğrulaması sırasında fabrika uygulama listesinden ErsinPro'yu açın ve mevcut HOME seçimini koruyun. Yerinde güncelleme aynı imza anahtarını gerektirir. Deneme sırasında fabrika uygulama listesi geri dönüş yolu olarak kullanılabilir.

## Testler ve CI

Yerel işlev testleri için sistem dili İngilizce olan ayrı bir emülatörde `./tools/test-ui.ps1 -Serial emulator-5554` komutunu çalıştırın. GitHub Actions derleme, model testleri, yerelleştirme kontrolleri ve Lint çalıştırır. API 28'de 720p, API 33'te 1080p kumanda testleri odak, tercihleri kurtarma ve harici test oynatıcısından dönüşü kapsar. [Android doğrulama iş akışı](https://github.com/ersin-simsek/ErsinPro-Launcher/actions/workflows/android.yml)

## Uyumluluk ve sınırlar

Erken otomatik başlatma fiziksel X5'te doğrulandı. Üretici yazılımı HOME tuşunu yakalayıp kendi başlatıcısını açabilir. Uygulamanın açılış alıcısı Android API'lerini kullanır. Root veya ürün yazılımı değişikliği gerekmez. Davranış, cihaz ve ürün yazılımı sürümüne göre değişebilir. [Uyumluluk notları](compatibility.md)

## Geliştirme yaklaşımı

Geliştirmede OpenAI Codex'ten yararlandım. Gereksinimleri, teknik kararları, donanım entegrasyonunu, hata incelemesini ve doğrulamayı yönettim. Otomatik testleri fiziksel Yasomi X5 üzerindeki uygulamalı kontrollerle birlikte kullandım.

## Sürüm ve sonraki doğrulamalar

Kaynak kodunun sürümü v0.2.7-alpha'dır. Hata ayıklama APK'sı herkese açık kaynak kodundan yerelde derlenebilir. Sonraki doğrulamalar, X5 üzerinde tekrarlı yeniden başlatmaları, kontrollü sıcak başlatma ve bellek ölçümlerini ve desteklenen çözünürlüklerde kumanda testlerini kapsıyor. Cihaz profilleri, tanılama ve uyarlanabilir performans planlanıyor. [Değişiklik geçmişi](../CHANGELOG.md) · [Sürüm süreci](release.md)

## Katkı ve lisans

Katkı yaparken cihazı veya emülatör profilini ve ilgili test sonuçlarını belirtin. ErsinPro, Apache License 2.0 ile lisanslanmıştır. [Katkı yönergeleri](../CONTRIBUTING.md) · [Lisans](../LICENSE)
