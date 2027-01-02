# Üçüncü taraf bildirimleri

PixelTV, aşağıdaki açık kaynak bileşenleri ve yazı tiplerini uygulama içinde paketlenmiş olarak kullanır. Lisans metinleri `licenses/` klasöründedir.

## Space Grotesk

- Kullanım: başlıklar, marka yazısı ve vurgular.
- Kaynak: https://github.com/google/fonts/tree/main/ofl/spacegrotesk
- Telif: Copyright 2018 The Space Grotesk Project Authors (https://github.com/floriankarsten/space-grotesk)
- Lisans: SIL Open Font License, Version 1.1 — [`licenses/OFL-SpaceGrotesk.txt`](licenses/OFL-SpaceGrotesk.txt)

## Manrope

- Kullanım: gövde metni, etiketler ve düğmeler.
- Kaynak: https://github.com/google/fonts/tree/main/ofl/manrope
- Telif: Copyright 2018 The Manrope Project Authors (https://github.com/sharanda/manrope)
- Lisans: SIL Open Font License, Version 1.1 — [`licenses/OFL-Manrope.txt`](licenses/OFL-Manrope.txt)

## FFmpeg ses kod çözücü (Media3 FFmpeg decoder)

- Kullanım: Android'de AC-3, E-AC-3, DTS, DTS-HD, TrueHD/MLP, ALAC, FLAC, MP3, AAC, Opus, Vorbis ve PCM ses biçimlerinin yazılımsal olarak çözülmesi.
- Bileşen: `io.put:media3-ffmpeg-decoder:1.11.2+1` kaynağından PixelTV derlemesi (Apache-2.0 lisanslı Media3 FFmpeg sarmalayıcısı; statik bağlı FFmpeg kütüphaneleri LGPL-2.1-or-later). `arm64-v8a` ve `armeabi-v7a` için `libffmpegJNI.so`, aynı kaynaktan `--disable-asm` (saf C) ile yeniden derlenmiştir; `x86`/`x86_64` orijinaldir.
- Kaynak: https://github.com/putdotio/media3-ffmpeg-decoder ve eşleşen FFmpeg kaynak arşivi `media3-ffmpeg-decoder-1.11.2+1-ffmpeg-source.tar.xz` (Maven Central).
- Lisans: GNU Lesser General Public License v2.1 or later — [`licenses/FFmpeg-LGPL-2.1.txt`](licenses/FFmpeg-LGPL-2.1.txt)
- Kaynak teklifi ve değişiklikler: [`licenses/FFmpeg-source-offer.md`](licenses/FFmpeg-source-offer.md)

## Diğer bileşenler

Uygulama ikilisinde AndroidX, Jetpack Compose, Media3/ExoPlayer, OkHttp ve Coil gibi açık kaynak kütüphaneler kullanılır; bu kütüphaneler kendi lisanslarına (Apache License 2.0 vb.) tabidir ve ilgili lisans metinleri dağıtılan paket içinde yer alır.
