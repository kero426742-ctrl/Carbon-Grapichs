# CARBON GRAPHICS — Faz 1 (iskelet + ölçüm)

**Carbon Engine + Carbon Renderer** · RedfalconMC · Tema: siyah + neon mor
Hedef: Android ARM64 (Galaxy Tab A9), Minecraft Java 26.2, AmberLauncher (Zalith 2 soyundan).

## Dürüst durum tablosu

| Parça | Durum |
|---|---|
| Çekirdek (config, telemetri, sayaçlar, state cache, tanı) | Yazıldı. **x86_64 host'ta sahte sağlayıcıyla 52 kontrol geçti, ASan/UBSan temiz.** |
| EGL ön yüzü (sağlayıcıya iletme, yeniden giriş koruması) | Yazıldı, sahte sağlayıcıyla test edildi. **Gerçek MobileGlues ile test edilmedi.** |
| Android derlemesi (NDK / Gradle / CI) | Yazıldı. **Hiç derlenmedi** (üretildiği ortamda NDK yoktu). İlk CI çalışması gerçek test. |
| Java ayar uygulaması | Yazıldı, sözdizimi kontrol edildi. **Android API'ye karşı derlenmedi.** |
| Tab A9'da çalışma / FPS kazancı | **Test edilmedi. Hiçbir FPS iddiası yok.** |

## Mimari

```
Minecraft (LWJGL) → GLFW/pojavexec → libcarbon_gl.so   ← Carbon Renderer (EGL ön yüzü + GL sarmalayıcıları)
                                        │                 Carbon Engine (config, telemetri, state cache, sayaçlar, tanı)
                                        ▼
                                 libmobileglues.so          ← sağlayıcı (GL→GLES çeviri), APK'ya CI'da gömülür
                                        ▼
                                 Android EGL / GLES (Mali-G57)
```

Launcher `libcarbon_gl.so`'yu EGL/GL sağlayıcısı olarak yükler. Carbon asıl sağlayıcıyı `dlopen`ler,
EGL çağrılarını iletir; `eglSwapBuffers`'ta ölçüm yapar, `eglGetProcAddress`'te (ayara göre) GL sarmalayıcılarını döndürür.

### Presetler (`CARBON_DEFAULT_PRESET` derleme zamanında gömülür; conf/env ezer)

| Preset | Ne yapar |
|---|---|
| `passthrough` | Hiçbir GL çağrısını sarmalamaz (sağlayıcının kendi işaretçisi döner). Yalnızca kare süresi telemetrisi. **Taban ölçüm bu.** |
| `profile` | Çağrı sayaçları + "kaç çağrı gereksiz" analizi + süre ölçümü. Davranış değişmez. |
| `safe` | Tekrar eden `glBindTexture/glActiveTexture/glUseProgram/glBindVertexArray/glBindFramebuffer/glBindBuffer` çağrılarını eler. |
| `performance` | `safe` + tekrar eden `glEnable/Disable/Blend*/Depth*/ColorMask/Viewport/Scissor/PolygonOffset` çağrılarını eler. |

Güvenlik önlemleri: cache thread-local; `eglMakeCurrent/Create/Destroy` olaylarında sıfırlanır; `glDelete*`, DSA bind
(`glBindTextureUnit`) ve indexed varyantlar cache'i geçersiz kılar; ELEMENT_ARRAY_BUFFER ve UBO asla cache'lenmez;
ARB/EXT takma adı istenirse cache otomatik kapanır.

### Bu katmanda **yapılmayanlar** (bilerek)
Frustum/occlusion/entity culling, chunk/particle azaltma: bunlara oyunun Java kodu karar verir, renderer katmanı
yalnızca GL çağrılarını görür. Ayar uygulamasında bunlar kapalı ve "yok" olarak işaretli.

## Derleme (GitHub)

1. Yeni bir GitHub reposu aç, bu klasörün **tüm içeriğini** (`.github` dahil) yükle.
2. **Actions → Build Carbon Graphics** (push'ta otomatik çalışır). Önce `host-tests`, sonra 4 preset için APK derlenir.
3. Çalışma bitince artifact'lar: `CarbonGraphics-passthrough`, `-profile`, `-safe`, `-performance`.
4. Hata olursa kırmızı adımın logunu bana yapıştır (hangi adım olduğu önemli).

CI sağlayıcıyı (`MobileGL-Dev/MobileGlues-release` son sürüm APK'sından `libmobileglues.so` + manifest `pojavEnv`) kendisi indirir.
Kendi `.so`'nu kullanmak istersen `app/src/main/jniLibs/arm64-v8a/libmobileglues.so` olarak koy; indirme atlanır.

Yerelde host testi: `make -C tests test`

## Kurulum ve test protokolü

1. Bir preset APK'sını kur. (CI her çalışmada farklı debug anahtarı kullanır: **önce eskisini kaldır**.)
2. Uygulamayı aç → "Tüm dosyalara erişim" izni (ayar dosyası için; opsiyonel).
3. AmberLauncher'da renderer listesinde **Carbon Renderer** var mı bak. Yoksa dur ve bana söyle (aşağıda madde 1).
4. Aynı dünya/sunucu/spawn noktasında ≥2 dakika oyna. Sıra: `passthrough` → `profile` → `safe` → `performance`.
5. Her koşuda oyun/launcher logundan **tüm `[Carbon]` satırlarını** kopyala (açılış satırları + 3-4 istatistik bloğu).
   Görüntü bozulması olursa ekran görüntüsü + hangi preset olduğunu not et.

Log örneği (5 sn'de bir): `fps=… | ft avg/p50/p99/max | 1%low | swap=…ms` ve (preset'e göre) `calls/f:` ve `tekrar/f:` satırları.
`swap` süresi yüksekse GPU/vsync darboğazı, düşükse CPU darboğazı ipucudur.

## Doğrulanması gereken varsayımlar (bilerek açık bırakıldı)

1. **AmberLauncher harici renderer APK'sını listeliyor mu?** Zalith 2/FCL ailesi `<meta-data>` ile keşfediyor (Ironized Zink README'si); AmberLauncher'ın bunu koruduğu doğrulanmadı.
2. `pojavEnv` ayırıcısının `:` olduğu (Ironized Zink örneğinden çıkarım).
3. Launcher'ın `POJAVEXEC_EGL`'i `renderer` meta-data'sından türettiği (MobileGlues eklentisinin log'undaki env'e dayanıyor).
4. Köprü, EGL dışı bir sembol isteyebilir. Açılış logundaki `saglayici export:` satırları bunu gösterir.
5. Launcher `/sdcard/CarbonGraphics/carbon.conf` dosyasını okuyamayabilir. Log'daki `conf=` satırı gerçeği söyler; okunamazsa derleme zamanındaki preset geçerli.
6. MobileGlues'ın launcher'dan ödünç kütüphane (ör. ANGLE) beklemesi. Eksik olursa sağlayıcı yüklenmez; log'da görünür.
7. Cache'in sağlayıcıyla uyumu: render bozulursa `passthrough`'a dön, bana bildir.

## Lisans notu
MobileGlues ikilisi (LGPL-2.1) CI'da indirilip APK'ya konur; APK'yı başkalarına dağıtacaksan lisans/kaynak yükümlülüklerine bak.
Carbon kodunun lisansını sen seç (`LICENSE` bilerek eklenmedi). Eklenti sözleşmesi yalnızca manifest meta-data'dır, launcher kodu kopyalanmadı.

## Sonraki faz (ölçüme bağlı)
Sayaçlar bir darboğazı gösterirse (ör. çok `glBufferSubData`, sık `glGetError`/sync, texture upload) o noktaya özel iyileştirme eklenir.
Ölçüm yoksa yeni optimizasyon eklenmez.

## Dizin
`app/src/main/cpp` çekirdek (C11) · `app/src/main/java` ayar uygulaması · `tests` host testleri · `tools` CI betikleri · `.github/workflows/build.yml`
