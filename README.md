# WebAR Tablo Demo (Ege)

Bu klasör, **A‑Frame + WebXR hit-test** kullanarak *uygulamasız* AR deneyimi sunan basit bir örnek içerir.
Kullanıcı, linki mobil tarayıcıda açar; duvara telefonu doğrultup dokunarak tabloyu gerçek boyutta (70×100 cm) yerleştirir.

## Kullanım
1. Bu klasörü bir statik sunucuya yükleyin (Vercel, Netlify, GitHub Pages, kendi Nginx/Apache).
2. Mobilde (Safari/Chrome) `https://.../index.html` adresine gidin.
3. Kameraya izin verin. Reticle göründüğünde ekrana dokunarak tabloyu duvara yerleştirin.
4. İki parmakla döndürüp ölçekleyebilirsiniz.

> Not: iOS 15+ ve Android 10+ cihazlarda en iyi sonuç alınır. Bazı cihazlarda düşey düzlem tespiti sınırlı olabilir.

## Dosyalar
- `index.html` — WebAR sahnesi
- `assets/painting.jpg` — Tablonun görseli (optimize edilmiştir)
- `README.md` — Bu yönergeler

## Gerçek Ölçek
A-Frame sahnesinde tablo **0.7m x 1.0m** bir `a-plane` olarak ayarlanmıştır (çerçevesiz).

## Özelleştirme
- Farklı tablo oranları için `a-plane width/height` değerlerini değiştirin.
- UI metinlerini `index.html` içerisindeki `#ui` ve `#hint` alanlarında güncelleyebilirsiniz.
- Çoklu eser/galeri için her eser için ayrı bir sahne ya da query parametreleriyle (örn. `?w=0.5&h=0.7&img=...`) dinamik yapı kurabilirsiniz.

## Barındırma Önerileri
- **Vercel/Netlify**: Klasörü tek tıkla deploy edin ve çıkan linki/QR'ı paylaşın.
- **Özel alan adı**: `ar.seninmarkan.com` alt alanına yönlendirin.

Keyifli denemeler!