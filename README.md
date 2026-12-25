# Kozmos // Stack

Kozmos estetiğinde hazırlanmış, kurulum gerektirmeyen tek dosyalık **2.5D izometrik Stack** oyunu.

## Özellikler
- **2.5D İzometrik Bloklar & Kesim Fiziği:** X ve Z ekseninde sırayla kayan bloklar, taşan kenarların yerçekimiyle düşmesi.
- **Kusursuz Hizalama & Genişleme Bonusu:** Tam hizada altın dalga efekti; üst üste 5 kusursuz hizalamada bloğun yeniden genişlemesi.
- **Web Audio API Sentezleyici:** Harici ses dosyası olmadan her kusursuz seride yükselen pentatonik nota tepkisi.
- **Kozmos Katmanları:** *Kıvılcım → Stoa → Panteon → Gnosis → Apeiron → Kozmos (45. kat)*.
- **Kalıcı Rekor:** En yüksek skor tarayıcıda (`localStorage`) sınır doğrulamasıyla saklanır.

## Nasıl Oynanır?
`index.html` dosyasını herhangi bir modern tarayıcıda açmanız yeterlidir.

| Tuş / Aksiyon | İşlev |
| :--- | :--- |
| `Space` / `Enter` / `↓` / Tıkla | Bloğu bırak / Oyunu başlat |
| `R` | Oyun bitince hızlı yeniden başlat |
| `M` | Sesi aç / kapat |
| `T` | Renk temasını değiştir (Kozmos / Şafak / Buzul) |

## Güvenlik & Gizlilik
- Sıfır harici ağ çağrısı, sıfır takipçi ve sıfır üçüncü parti bağımlılık.
- Sıkı `Content-Security-Policy` (`default-src 'none'`, `connect-src 'none'`, `object-src 'none'`, `base-uri 'none'`, `form-action 'none'`) ve `no-referrer` politikası uygulanır.
- Tüm DOM güncellemeleri yalnızca `textContent` ile yapılır (`innerHTML` / `eval` kullanılmaz).
- `localStorage` okumaları `try/catch` ve tam sayı aralık doğrulamasıyla korunur.

## GitHub Değişim Noktaları (Checkpoint Tags)
| Etiket | Özet |
| :--- | :--- |
| `v1.0.0-kozmos-stack` | İlk 2.5D izometrik Kozmos Stack sürümü |
| `v1.0.1-desktop-icon` | Özel altın izometrik masaüstü ikonu ve SVG favicon |
| `v1.0.2-security-hardening` | Sıkı CSP, güvenli `localStorage` doğrulaması, yeni rekor düzeltmesi ve `.gitignore` sertleştirmesi |
| `v1.0.3-no-canvas-reset` | Oyun bitince kule/canvas üzerine tıklamanın oyunu sıfırlaması kapatıldı (yeniden başlatma yalnızca Tekrar Oyna butonu veya klavye ile) |
| `v1.0.4-fix-hidden-overlay-click` | Gizli başlangıç/oyun sonu kartının `pointer-events: auto` nedeniyle oyun sırasında kule üzerine tıklanınca sıfırlamaya yol açan hatası giderildi |
| `v1.1.0-modern-visuals-and-hud-fix` | Katman/kombo bildirim çakışması sıfır-çakışma flex yerleşimiyle düzeltildi; 3 canlı tema (Kozmos / Şafak / Buzul), gradyanlı 2.5D blok ışığı, temas gölgesi, iniş parlaması, yıldız tozu parçacıkları ve katman ilerleme çubuğu eklendi |
| `v1.1.1-unobstructed-gameover-tower` | Oyun sonunda büyük skor yazısı gizlenir; geniş ekranda kart sağa, dikey/mobil ekranda alta alınarak tüm kule kartın dışında %100 engelsiz çerçevelenir |
