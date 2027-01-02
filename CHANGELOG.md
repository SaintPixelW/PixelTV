# Sürüm notları

## 0.7.4 — Film oynatırken kapanma düzeltmesi (2 Ocak 2027)

- Kararlı dağıtım: `android-13` (`versionCode=13`), dosyalar: `PixelTV.apk` (10.202.993 bayt), `PixelTV-Setup.msi` (70.500.352 bayt), `release.json`.
- **Film oynatırken kapanma giderildi:** FFmpeg ses çözücüsündeki ARM assembly kod (özellikle 32-bit ARM TrueHD/MLP filtresi) bazı cihazlarda film bir süre oynadıktan sonra uygulamayı `SIGSEGV` ile kapatıyordu. ARM kütüphaneleri aynı LGPL kaynaktan saf C (`--disable-asm`) ile yeniden derlendi.
- Film sesi desteği (AC-3, E-AC-3, DTS, DTS-HD, TrueHD/MLP, ALAC, FLAC, MP3, AAC, Opus, Vorbis, PCM), "Kaldığın yerden devam et / Baştan oynat" sorusu ve diğer 0.7.x düzeltmeleri korunuyor.
- Android APK SHA-256: `bd9cac0cd2004d0e95bce6347937082084866c4affb9a946cc34fb0a2da153e7`
- Windows MSI SHA-256: `49a27265db34109af9cd0e1650edc8d61cc086236cae2191439857178860f0d4`

## 0.7.3 — Film sesi için FFmpeg çözücü (2 Ocak 2027)

- Kararlı dağıtım: `android-12` (`versionCode=12`), dosyalar: `PixelTV.apk` (10.334.074 bayt), `PixelTV-Setup.msi` (70.504.448 bayt), `release.json`.
- **Film/VOD sesi düzeltildi:** Cihazın yerleşik çözücüsünün desteklemediği film sesleri artık FFmpeg ile yazılımsal olarak çözülüyor: AC-3, E-AC-3, DTS, DTS-HD, TrueHD/MLP, ALAC, FLAC, MP3, AAC, Opus, Vorbis ve PCM (Android 8.0 ve üzeri). Canlı TV'de platform çözücüleri kullanılmaya devam eder.
- **Ses biçimi bilgisi:** Ses yine açılamazsa hata ekranında "Ses biçimi: AC-3" gibi desteklenmeyen biçim gösterilir.
- **Media3 1.11.2:** ExoPlayer ve ilgili modüller güncellendi; FFmpeg çözücü `io.put:media3-ffmpeg-decoder:1.11.2+1` (Apache-2.0 / FFmpeg LGPL-2.1-or-later) eklendi; lisans bildirimleri güncellendi.
- Android APK SHA-256: `6d32be32ed6ee9a3ea7ec6c39c8e04670447d9b1d70d80a4252009459bbe7bff`
- Windows MSI SHA-256: `1248d8874bab7c3c8f3e820ef65617b43919bd6c9b9cec813006c476408c0d69`

## 0.7.2 — Kaldığın yerden izleme sorusu ve oynatıcı düzeltmeleri (2 Ocak 2027)

- Kararlı dağıtım: `android-11` (`versionCode=11`), dosyalar: `PixelTV.apk` (3.106.359 bayt), `PixelTV-Setup.msi` (70.500.352 bayt), `release.json`.
- **Kaldığın yerden izleme sorusu:** Kayıtlı ilerlemesi olan film ve diziler açılırken "Kaldığın yerden devam et", "Baştan oynat" ve "Vazgeç" seçenekleri sorulur (Android ve Windows). "Baştan oynat" kayıtlı konumu temizler ve yayını ilk kareden yeni bağlantıyla başlatır.
- **Android oynatıcı:** Kaldığı yerden devam doğrudan kayıtlı konumdan hazırlanır; seçili ses parçası yoksa desteklenen ses parçası otomatik seçilir. Video arkada oynarken hatalı "Yayın oynatılamadı" ekranı gösterilmez; hata durumunda oynatma duraklatılır. Ses açılamıyorsa "Tekrar Dene", "Baştan oynat" ve "Sessiz devam et" seçenekleri sunulur.
- Android APK SHA-256: `e686f18c0e752bcaf2fe0a3ee6ab99a9c35dea193574ae4c46772a51fbd27b2a`
- Windows MSI SHA-256: `2c32c3f3c65ff65251ae4f27d48600d3e2c7f38fb50242cf3ee7c22ca4ffdefd`

## 0.7.1 — Oynatıcı ve ses düzeltmeleri (2 Ocak 2027)

- Kararlı dağıtım: `android-10` (`versionCode=10`), dosyalar: `PixelTV.apk` (3.089.982 bayt), `PixelTV-Setup.msi` (70.488.064 bayt), `release.json`.
- Android TV: Her oynatma oturumu kendi HTTP bağlantı havuzunu kullanır; film kapanınca bağlantılar anında iptal edilip havuz boşaltılır (tek bağlantılı Xtream hesaplarında takılı oturum riski azaltıldı).
- Kaldığı yerden devam eden filmler önce akış başından hazırlanıp kaydedilen konuma atlar; ses parçası seçilmezse akış bir kez otomatik yeniden bağlanır, yoksa hata ekranı ve Tekrar dene gösterilir.
- “Güncellenemedi” durumunda katalog bir kez otomatik tekrar denenir; oynatma sırasında arka plan yenilemesi yapılmaz.
- Android APK SHA-256: `997063624e85536a6e00046e082cf211cfbbdb15c05b5168a29eb489e0de3fae`
- Windows MSI SHA-256: `9d9040b34de73f50f913fcc39692d76942d1a2718ab6da5307f821c97c31908d`

## 0.7.0 — Türkçe / English ve Solana desteği (28 Aralık 2026)

- Kararlı dağıtım: `android-9` (`versionCode=9`), dosyalar: `PixelTV.apk` (3.089.982 bayt), `PixelTV-Setup.msi` (70.488.064 bayt), `release.json`.
- **Türkçe / English dil desteği:** Sistem diline göre otomatik dil (Türkçe cihazda Türkçe, diğerlerinde English); hesap merkezindeki **TR / EN** düğmesiyle anında geçiş, tüm ekranlar ve oynatıcı iki dilde.
- **Gönüllü Solana bağışı:** Hesap merkezinde kalıcı **Bağış / Donate** düğmesi, QR kod, adres kopyalama ve isteğe bağlı, rahatsız etmeyen hatırlatma (2. açılıştan sonra en fazla 7 günde bir; kapatılabilir). PixelTV her zaman ücretsiz ve reklamsızdır.
- Solana adresi: `3ZQWQ4318ufQUPwzaScXfVXxhSsb8yrkaWubDrxWyLpp`
- Android APK SHA-256: `b37d562cc0c37dfe65d57024fff0acaeff0ffef269789fb750b46a3033c8a218`
- Windows MSI SHA-256: `0ba33d209111281ac80c0202c5b7792c6f131fe9aac8f7d4b90363ea36a08eea`

## 0.6.1 — Android TV, telefon/tablet ve Windows (28 Aralık 2026)

- Kararlı dağıtım: `android-8` (`versionCode=8`), dosyalar: `PixelTV.apk` (3.070.411 bayt), `PixelTV-Setup.msi` (70.426.624 bayt), `release.json`.
- Windows otomatik güncelleme başlatıcısı düzeltildi: uygulama kapandıktan sonra MSI kurulumu güvenle başlatılır; boşluk içeren yollar ve imza durumu doğrulaması sağlamlaştırıldı. *(0.6.0 Windows kurulumları bir kerelik `PixelTV-Setup.msi` ile elle 0.6.1'e geçmelidir; 0.6.1'den sonraki güncellemeler otomatik çalışır.)*
- Windows oynatıcıda VLC hata bildirimi ve yedek akış desteği; canlı yayın bitiş algısı düzeltildi.
- Android: Eski/eksik geçmiş kaydı çökmesi önlendi; kompakt hesap düğmesine erişilebilirlik açıklaması eklendi.
- Android APK SHA-256: `c2ea44bedd0e97dda4d54b8a7d034ff44578aa9601aa1797305aeaff52b0d9f7`
- Windows MSI SHA-256: `8e318e3694589e91771da9ae2c182ee8a3bdeda1e051067b70abceedda48e41a` (imzalayan sertifika SHA-256 `608ac203a106f431f1c4158ff1da86029c28f850303255a2282b306fb03e36ae`)

## 0.6.0 — Android TV, telefon ve tablet (28 Aralık 2026)

- Kararlı dağıtım: `android-7`, dosya: `PixelTV.apk` (3.070.418 bayt).
- Tamamen yenilenen PixelTV kimliği: özgün piksel-oynat işareti, nane–iris paleti, Space Grotesk + Manrope yazı tipleri.
- Hesap merkezi ve iki sütunlu giriş; hesap ekleme, yönetme ve kaldırma.
- Yeni katalog: kategori öncelikli gezinme, öne çıkanlar kartı, “İzlemeye devam et” şeridi, tüm katalogda anlık Türkçe arama.
- Dizi ekranı: sezon seçimi ve küçük resimli bölüm kartları.
- Telefon ve tablet desteği: Android TV ile aynı APK; dokunmatik uyumlu arayüz, güvenli alan yönetimi, döndürmeye dayanıklı tam ekran oynatıcı, uyarlanabilir ikon.
- Android TV'de kumanda odağı, CH+/CH− hızlı kanal geçişi ve yeni TV banner'ı.
- Windows masaüstü: `PixelTV-Setup.msi` yayımlandı (VLC gerekli); hesap merkezi, katalog, arama, dizi ekranı, VLC oynatıcı ve aynı Releases kanalından doğrulamalı otomatik güncelleme. MSI, ücretsiz kendi kendine imzalı `CN=PixelTV` sertifikasıyla imzalanmıştır ([sertifika](assets/PixelTV-codesign.cer)); Windows SmartScreen uyarısı gösterebilir.
- 0.4.1'den uygulama içi güncelleme: hesaplar ve izleme geçmişi korunur.
- İndir: https://github.com/SaintPixelW/PixelTV/releases/download/android-7/PixelTV.apk
- SHA-256: `a6a506dd291e6b268d365f54da2443655ee1b76aeb86b4e3df7c8ae741bf7f48`

## 0.4.1 — Android TV (23 Aralık 2026)

- Kararlı dağıtım: `android-5`, dosya: `PixelTV.apk`.
- 0.4.0'dan uygulama içi güncelleme fiziksel Android TV'de doğrulandı; hesap ve izleme geçmişi korunur.
- İndir: https://github.com/SaintPixelW/PixelTV/releases/download/android-5/PixelTV.apk
- SHA-256: `852aaf8667d70da67c4d8648c53a67365c04b459c3826894c688ff8b1ea2ca2c`

## 0.4.0 — İlk üretim imzalı sürüm

- Açık GitHub Releases kanalından doğrudan APK güncelleme akışı.
- İlk üretim imzalı kurulum USB üzerinden fiziksel Android TV'de doğrulandı.

## 0.3.0 — PixelTV kimliği

- PixelTV vektör logosu, belirgin kumanda odağı ve iyileştirilmiş katalog görünümü.
- Canlı yayında aynı kategori içinde CH+/CH− ile kanal değiştirme.

## 0.2.0 — İlk çoklu hesap sürümü

- Birden çok Xtream hesabı, kategori öncelikli katalog ve hesap başına izleme geçmişi.
- Hata durumunda son başarılı kataloğu gösterme.
