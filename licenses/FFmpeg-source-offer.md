# FFmpeg kaynak teklifi (LGPL-2.1-or-later)

PixelTV Android APK'sındaki `libffmpegJNI.so` (arm64-v8a ve armeabi-v7a), `io.put:media3-ffmpeg-decoder:1.11.2+1` paketindeki FFmpeg 7.1.5 ve Media3 FFmpeg JNI sarmalayıcısından türetilmiştir.

## Karşılık gelen kaynak

- Kaynak arşivi: https://repo1.maven.org/maven2/io/put/media3-ffmpeg-decoder/1.11.2+1/media3-ffmpeg-decoder-1.11.2+1-ffmpeg-source.tar.xz
- Proje: https://github.com/putdotio/media3-ffmpeg-decoder

## PixelTV değişiklikleri

- `arm64-v8a` ve `armeabi-v7a` için `libffmpegJNI.so`, aynı kaynaktan `--disable-asm` (saf C) eklenerek yeniden derlenmiştir; ARM assembly yolları (ör. 32-bit ARM TrueHD/MLP `ff_mlp_filter_channel_arm`) kaldırılmıştır. Derleme NDK 28.2.13676358, `minSdk=26` ile yapılmıştır.
- Etkin codec'ler: `vorbis opus flac alac pcm_mulaw pcm_alaw mp3 amrnb amrwb aac ac3 eac3 dca mlp truehd`.
- Statik kütüphaneler arşivdeki `jni/build_ffmpeg.sh` akışıyla (her iki ARM ABI için `--disable-asm` eklenerek) üretilmiş, ardından `jni/ffmpeg_jni.cc` NDK `clang++` ile `-O2 -fPIC -shared -fvisibility=hidden -static-libstdc++ -Wl,--no-undefined -Wl,-z,max-page-size=16384` ve `arm64-v8a` için `-Wl,-Bsymbolic` bayraklarıyla bağlanmış ve `llvm-strip --strip-unneeded` ile kırpılmıştır.
- Java sınıfları ve `x86`/`x86_64` kütüphaneleri orijinal `io.put` AAR'ındaki gibidir.

Derleme betiğinin kopyası talep üzerine GitHub üzerinden sağlanabilir.
