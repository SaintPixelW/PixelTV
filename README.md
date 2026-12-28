<p align="center">
  <img src="assets/cover.png" alt="PixelTV — IPTV oynatıcısı" width="860">
</p>

<p align="center">
  <strong>Çok platformlu IPTV oynatıcısı.</strong> Kendi Xtream hesabınla canlı TV, film ve dizi izle.<br>
  PixelTV yalnızca bir oynatıcıdır; yayın veya abonelik sağlamaz.
</p>

<p align="center">
  <a href="https://github.com/SaintPixelW/PixelTV/releases/latest/download/PixelTV.apk"><img src="https://img.shields.io/badge/%C4%B0ndir-PixelTV.apk-5CE9D0?style=for-the-badge&logo=android&logoColor=04211D" alt="PixelTV.apk indir"></a>
  <a href="https://github.com/SaintPixelW/PixelTV/releases"><img src="https://img.shields.io/badge/S%C3%BCr%C3%BCmler-Release%20Notes-8F8CFF?style=for-the-badge" alt="Sürüm notları"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android%20TV-0.4.1-101728?style=flat-square" alt="Android TV 0.4.1">
  <img src="https://img.shields.io/badge/Telefon%20%2F%20Tablet-0.6.0%20geli%C5%9Ftirmede-101728?style=flat-square" alt="Telefon / Tablet 0.6.0 geliştirmede">
  <img src="https://img.shields.io/badge/Windows%20(MSI)-Faz%203-101728?style=flat-square" alt="Windows MSI Faz 3">
</p>

---

## İndir

| Platform | Durum | Dosya |
| --- | --- | --- |
| **Android TV** | 0.4.1 kararlı sürüm (`android-5`) | [**PixelTV.apk indir**](https://github.com/SaintPixelW/PixelTV/releases/latest/download/PixelTV.apk) |
| Android telefon / tablet | 0.6.0 geliştirmede — aynı APK | Henüz yayınlanmadı |
| Windows masaüstü | Faz 3 planlı | `PixelTV-Setup.msi` hazır olduğunda Releases'a eklenecek |

**Doğrudan indirme:** [https://github.com/SaintPixelW/PixelTV/releases/latest/download/PixelTV.apk](https://github.com/SaintPixelW/PixelTV/releases/latest/download/PixelTV.apk)

Tüm sürümler ve varlıklar [Releases](https://github.com/SaintPixelW/PixelTV/releases) sayfasındadır. Yayınlanan APK üretim imza anahtarıyla imzalanır; aynı anahtar sonraki sürümlerde de kullanılır, böylece uygulama kaldırılmadan güncellenebilir.

---

## Öne çıkanlar

- **Kendi hesabınla çalışır:** Xtream hesabını ekle; canlı TV, film ve dizilerini kategori öncelikli katalogda gör.
- **Android TV için kumanda odağı:** Her öğede belirgin odak çerçevesi; kumandayla hızlı gezinme.
- **Canlı yayında CH+ / CH−:** Aynı kategorideki kanallar arasında kumandayla geç.
- **İzlemeye devam et:** Film ve dizilere kaldığın yerden dön.
- **Birden çok hesap:** Hesap başına ayrı katalog ve izleme geçmişi.
- **Uygulama içi güncelleme:** Yeni sürüm çıktığında APK'yı USB'ye kopyalamadan, imza ve SHA-256 doğrulamasıyla güncelle.
- **Yalnızca oynatıcı:** Yayın, kanal veya abonelik sağlamaz; hiçbir yayın sağlayıcısıyla bağlantılı değildir.

### Yolda: 0.6.0

- Telefon ve tablet desteği: Android TV ile **aynı APK**; uyarlanabilir ikon, dokunmatik dostu düzen ve döndürmeye dayanıklı tam ekran oynatıcı.
- Yenilenen PixelTV kimliği ve arayüzü: hesap merkezi, iki sütunlu giriş, öne çıkanlar kartı, “İzlemeye devam et” şeridi, tüm katalogda anlık arama ve dizi bölüm ekranı.
- Yeni marka görselleri ve yazı tipleri (Space Grotesk + Manrope).
- Bu sürüm henüz yayınlanmadı; imzalanıp cihazlarda doğrulandıktan sonra Releases'a `android-7` etiketiyle eklenecek.

---

## Kurulum (Android TV)

1. [**PixelTV.apk**](https://github.com/SaintPixelW/PixelTV/releases/latest/download/PixelTV.apk) dosyasını indir ve bir USB belleğe kopyala.
2. USB belleği TV'ye tak; dosya yöneticinden APK'yı aç ve kurulumu onayla.
3. PixelTV'yi aç, **Hesap Ekle** ekranında Xtream sunucu bilgilerini gir.
4. Kaynak HTTP kullanıyorsa uygulamanın uyarısını onayla; HTTPS önerilir.

Android telefon ve tablet desteği 0.6.0 ile gelecek; aynı APK kullanılacak.

---

## Güncellemeler

Yeni sürüm yayınlandığında PixelTV'yi açman yeterlidir. Güncelleme yalnızca bu depodaki ([`SaintPixelW/PixelTV`](https://github.com/SaintPixelW/PixelTV)) imzalı Releases kanalından gelir; boyut, SHA-256, paket adı, sürüm ve imza uyumu doğrulanır.

- **0.4.1 kullanıcıları:** Uygulamayı aç; **Kim izliyor?** ekranındaki **Güncellemeyi indir ve kur** seçeneğini kullan, TV'nin kurulum onayını ver. Mevcut hesap ve izleme geçmişin korunur.
- **0.5.0+ kullanıcıları:** Güncelleme seçeneği **Hesap Merkezi / Hesaplar** ekranında görünür.
- TV, PixelTV'ye yükleme izni vermeni isterse izni aç, uygulamaya dön ve tekrar dene. Eski bir test sürümünden geçerken TV kuruluma izin vermeyebilir; eski uygulamayı kaldırman gerekirse önce hesap bilgilerini not et (kaldırma yerel izleme geçmişini siler).

**Yayın sözleşmesi:** En güncel kararlı sürüm her zaman `android-<versionCode>` etiketiyle ve tam olarak `PixelTV.apk` adlı varlıkla yayımlanır. Windows MSI'ı ve varsa `release.json` aynı sürüme ek varlık olarak eklenir.

**0.4.1 uyumluluk aynası:** Kurulu 0.4.1 istemcileri sabit `SaintPixelW/PixelTV-Update` güncelleme adresini kullanır ve HTTP yönlendirmelerini takip etmez. Bu nedenle her kararlı sürüm aynı `android-<versionCode>` etiketi ve `PixelTV.apk` dosyasıyla [uyumluluk aynasına](https://github.com/SaintPixelW/PixelTV-Update) da kopyalanır; bu ayna depo silinmemelidir.

---

## Güvenlik ve kaynak kodu

- Dağıtılan APK'lar **üretim imza anahtarıyla imzalanır**; GitHub Releases her varlık için SHA-256 özeti gösterir. Doğrulanmamış üçüncü taraf APK'ları kurmayın.
- Kaynak kod özel [**SaintPixelW/PixelTV-Kaynak-Kod**](https://github.com/SaintPixelW/PixelTV-Kaynak-Kod) deposunda tutulur. Bu açık depoda yalnızca tanıtım/yasal metinler, görseller, sürüm notları ve imzalı dağıtım dosyaları bulunur; **kaynak kod yoktur**.
- Xtream hesap bilgileri Android Keystore ile şifrelenerek yalnızca cihazda saklanır; PixelTV sunucusuna kullanıcı verisi gönderilmez.
- Güvenlik açığı bildirimi için lütfen [Issues](https://github.com/SaintPixelW/PixelTV/issues) üzerinden özel bilgi paylaşmadan kısa bir bildirim bırakın.

---

## Sıkça sorulan sorular

<details>
<summary><strong>PixelTV yayın veya abonelik sağlıyor mu?</strong></summary>

Hayır. PixelTV yalnızca bir oynatıcıdır. İzlemek için kendi Xtream hesabın gerekir; yayın içeriğinden ve kullanım haklarından kullanıcı sorumludur.
</details>

<details>
<summary><strong>Neden “bilinmeyen kaynaklardan yükleme” uyarısı görüyorum?</strong></summary>

PixelTV Play Store dışından imzalı APK olarak dağıtılır. TV'de ilk kurulumda dosya yöneticisinden APK'ya izin vermen gerekebilir. Güncellemelerde aynı izin bir kez daha istenebilir.
</details>

<details>
<summary><strong>Güncellediğimde hesaplarım ve geçmişim silinir mi?</strong></summary>

Hayır. Uygulamayı kaldırmadan güncellediğinde hesaplar ve izleme geçmişi korunur. Yalnızca eski debug imzalı test sürümünden geçişte bir kerelik yeniden kurulum gerekir.
</details>

<details>
<summary><strong>Hangi cihazlar destekleniyor?</strong></summary>

Kararlı 0.4.1 Android TV içindir. 0.6.0 ile Android telefon ve tabletlerde aynı APK kullanılabilir. Windows masaüstü sürümü ve MSI paketi Faz 3'te planlanıyor.
</details>

---

## Yasal uyarı

PixelTV yalnızca bir oynatıcıdır. Herhangi bir yayın, içerik veya abonelik sağlamaz; hiçbir yayın sağlayıcısıyla bağlantılı veya onlar tarafından destekleniyor değildir. Uygulamayı yalnızca kullanma hakkına sahip olduğunuz hesaplar ve içeriklerle kullanın; içeriğin telif ve yayın haklarından kullanıcı sorumludur.

Ayrıntılar: [Yasal uyarı](LEGAL.md) · [Lisans](LICENSE.md) · [Üçüncü taraf bildirimleri](THIRD_PARTY_NOTICES.md)

---

## Bağlantılar

| | |
| --- | --- |
| Sürümler ve doğrudan indirme | [Releases](https://github.com/SaintPixelW/PixelTV/releases) |
| Sürüm geçmişi | [CHANGELOG.md](CHANGELOG.md) |
| Yasal uyarı | [LEGAL.md](LEGAL.md) |
| Lisans | [LICENSE.md](LICENSE.md) |
| Üçüncü taraf yazı tipleri | [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) |
| Geri bildirim | [Issues](https://github.com/SaintPixelW/PixelTV/issues) |

<p align="center"><sub>© 2026 PixelTV · Tüm hakları saklıdır.</sub></p>
