# Kozmos // Stack

Kozmos estetiğinde hazırlanmış, kurulum gerektirmeyen tek dosyalık **2.5D/3D izometrik Stack** oyunu.

## Özellikler
- **4 Oyun Modu:** *Klasik (1×)* · *Turbo (yüksek hız, 2× skor)* · *60s Sprint (zaman yarışı, her kusursuz +1.5s ekler)* · *Zen (sabit sakin tempo)*.
- **6 Açılabilir 3D UV Blok Dokusu (Skin):** *Obsidyen* (açık), *Cam Prizma* (Rekor 8+), *Karbon* (Rekor 12+), *Mermer* (Rekor 18+), *Yeşim* (Rekor 24+), *Altın Varak* (Rekor 30+).
- **Taktil Fizik & Akış (Flow) Durumu:** Blok inişinde yaylı esneme, mikro kamera darbesi, 3D takla atarak düşen kesik parçalar, tam hizada altın parıltı göstergesi, yüzen skor bildirimleri ve 5×+ kusursuz seride aktifleşen *Akış* modu.
- **Yaşayan İrtifa Gökyüzü & Mevsimsel Yılbaşı Teması:** Yükseldikçe geride kalan dağ silueti, süzülen yüksek irtifa bulutları, yoğunlaşan yıldız alanı, kayan yıldızlar ve 25 Aralık 2026 – 8 Ocak 2027 arası kar yağışı + kart/kule kar birikintisi.
- **8 Kalıcı Başarım:** Oyun içinde anlık bildirim ve çelesta tınısıyla açılır; *Sıralama → Başarımlar* sekmesinden takip edilir.
- **3 Canlı Renk Teması:** *Kozmos* · *Şafak* · *Buzul* (`T` tuşuyla anlık değiştirilebilir).
- **Kozmik Olaylar (Her 10 Katta 1):** *Altın Blok (+2 bonus & genişleme)* · *Kozmik Rüzgar (dalgalı hız)* · *Karanlık Madde (siluet blok)*.
- **Kıl Payı Kurtarış ("Son anda"):** İnce kenarda tutturulduğunda anlık slow-motion ve özel ses efekti.
- **Günlük Görev & Taç:** Her gün otomatik yenilenen hedef.
- **360° + Dikey Gezinme + Zoom Kule İnceleme:** Oyun bittiğinde kulenin önü tamamen açık çerçevelenir; yatay sürükleyerek 360° çevrilebilir, dikey sürükleyerek kule boyunca gezilebilir ve tekerlekle yakınlaştırılabilir.
- **Fotoğrafını Çek (1080×1920 PNG):** Kurduğun kulenin, katmanının ve skorunun dikey paylaşım fotoğrafını tek tıkla indir.
- **4 Akorlu Adaptif Kozmos Noktürn & Pentatonik Sentezleyici:** Web Audio API ile sıfır harici ses dosyası; irtifa yükseldikçe ve *Akış* moduna geçildikçe armoni ile çelesta tınıları canlanır.
- **Otomatik Kayıtlı Global & Yerel Sıralama:** Her oyun sonunda skor otomatik kaydedilir; Kozmos FastAPI backend'i ile güvenli global liderlik tablosu + çevrimdışı kişisel en iyi 10 kaydı.

## Kontroller
| Tuş / Aksiyon | İşlev |
| :--- | :--- |
| `Space` / `Enter` / `↓` / Tıkla | Bloğu bırak / Oyunu başlat |
| Sürükle / Tekerlek (Oyun Sonu) | Kuleyi 360° çevir, dikey kaydır, yakınlaştır |
| `Esc` | Ana menüye dön veya Sıralama penceresini kapat |
| `R` | Oyun bitince hızlı yeniden başlat |
| `T` | Renk temasını değiştir |
| `M` | Ses ve ambiyans müziğini aç / kapat |

## Güvenlik & Gizlilik
- Sıkı `Content-Security-Policy` (yalnızca izinli Kozmos backend kökenine `connect-src`, `object-src 'none'`, `base-uri 'none'`, `form-action 'none'`) ve `no-referrer` politikası uygulanır.
- Tüm DOM güncellemeleri (sıralama satırları dâhil) yalnızca `textContent` / `createElement` ile yapılır (`innerHTML` / `eval` yoktur).
- `localStorage` okumaları `try/catch` ve aralık doğrulamasıyla korunur; `?api=` parametresi yalnızca izinli köken listesiyle doğrulanır.

## GitHub Değişim Noktaları (Checkpoint Tags)
| Etiket | Özet |
| :--- | :--- |
| `v3.0.2-outfit-geometric-font` | Tüm oyun arayüzü, başlıklar, büyük skor ve fotoğraf çıktısı tek aile modern geometrik oyun fontu **Outfit**'e geçirildi (serif kaldırıldı) |
| `v3.0.1-editorial-game-typography` | Tipografi güncellemesi: başlıklar, büyük skor ve fotoğraf çıktısı için mimari serif `Cormorant Garamond` (çevrimdışı `Times New Roman` yedekli), arayüz ve oyun metinleri için geometrik `Outfit` yazı tipine geçildi; CSP yalnızca `fonts.googleapis.com` ve `fonts.gstatic.com` için güvenli biçimde güncellendi |
| `v3.0.0-apex-edition` | Üst seviye v3.0 güncellemesi: `60s` Sprint modu (+1.5s kusursuz bonusu), yaylı iniş fiziği & 3D takla atan kesik parçalar, 5×+ Akış (Flow) modu, Karbon & Yeşim 3D UV dokuları (toplam 6), 8 kalıcı Başarım, yaşayan irtifa gökyüzü (dağ silueti, bulutlar, kayan yıldızlar), 4 akorlu adaptif Kozmos Noktürn, isabet (%) göstergesi ve dikey gezinme + tekerlek zoom destekli 360° inceleme |
| `v2.0.0-full-cosmic-edition` | 3 oyun modu, 4 açılabilir doku, her 10 katta Kozmik Olaylar, Son Anda slow-mo, Günlük Görev, 360° kule döndürme, 1080×1920 Story PNG, Kozmos Noktürn ambiyans müziği ve Global/Yerel Sıralama Tablosu |
| `v2.0.1-procedural-luxury-materials` | Üstteki 360° sürükleme ipucu bandı kaldırıldı; tüm 4 blok dokusu (Calacatta Altın Mermer, iç derinlikli Cam Prizma, fırçalanmış Altın Varak külçe çerçevesi ve saten Obsidyen taş dokusu + önizleme şeritleri) prosedürel dokularla yenilendi |
| `v2.0.2-main-menu-navigation` | Üst HUD, oyun sonu kartı ve `Esc` tuşundan tek tıkla Ana Menüye dönüş (`goToMainMenu`) ve ana menüde seçilen blok dokusunun canlı dönen 3 katlı 3D önizlemesi eklendi |
| `v2.1.0-unslop-redesign` | Tam 9 adımlı Unslop tasarım temizliği: nebula/glow/gradyan buton & metinler kaldırıldı, tek sıcak-obsidyen nötr skalaya ve 16px 1.5px çizgi ikon setine geçildi, tüm etiketler sade cümle düzenine alındı, "Story PNG" → "Fotoğrafını çek" olarak yenilendi |
| `v2.1.1-perspective-3d-materials` | 2D piksel desenleri kaldırılarak tüm 4 blok dokusu (Kintsugi altın damarlı oymalı Mermer, 4 yüzeyli mücevher kesimli Cam Prizma, içe oyuk külçe Altın ve temiz mat Obsidyen) gerçek 3D izometrik UV perspektifinde yeniden tasarlandı |
| `v2.1.2-fix-nickname-input-and-offline-save` | Evrensel `* { user-select: none }` kuralının mahlas yazımını engellemesi giderildi; `file://` masaüstü kullanımında `Failed to fetch` hatası kaldırılarak çevrimdışı yerel mahlas kaydı ve 6 sn zaman aşımı koruması eklendi |
| `v2.1.3-compact-left-start-card` | Ana menü kartı küçültülerek geniş ekranda sol tarafa alındı; dönen 3D önizleme kulesi sağ açık alana (dar/mobil ekranda kartın üstüne) çakışmasız çerçevelendi |
| `v2.1.4-auto-save-and-christmas-season` | Her oyun bitiminde sormadan otomatik yerel + global skor kaydı (mahlas girişi ana menüye alındı) ve 25 Aralık 2026 – 8 Ocak 2027 arasında 2 hafta aktif kalan kar yağışlı Yılbaşı (Christmas) teması eklendi |
| `v2.1.5-crystal-snowflakes-and-tower-snow` | 3 farklı 6 kollu kristal kar tanesi sprite'ı (ön/arka derinlikli ve dönerek yağan) ile kulenin çatısında ve basamak kenarlarında zamanla biriken, kenarlardan sarkan 3D kar örtüsü ve iniş kar tozları eklendi |
| `v2.1.6-cozy-snowdrift-cards-and-tower` | Yılbaşı kar yağışı sade çok derinlikli kış tanelerine geçirildi; başlangıç & oyun sonu kartlarının üst kenarına ve kule çatısına yumuşak organik dalgalı kar birikintisi eklendi |
| `v1.1.1-unobstructed-gameover-tower` | Oyun sonunda büyük skor gizlenir; kule kartın dışında %100 engelsiz çerçevelenir |
| `v1.1.0-modern-visuals-and-hud-fix` | HUD çakışma düzeltmesi, 3 canlı tema, gradyanlı 2.5D bloklar, temas gölgesi ve parçacıklar |
| `v1.0.4-fix-hidden-overlay-click` | Gizli kart tıklama hatası düzeltmesi |
| `v1.0.3-no-canvas-reset` | Oyun sonu kule tıklamasının sıfırlamaması |
| `v1.0.2-security-hardening` | Sıkı CSP ve güvenli `localStorage` doğrulaması |
| `v1.0.1-desktop-icon` | Özel altın izometrik masaüstü ikonu ve SVG favicon |
| `v1.0.0-kozmos-stack` | İlk 2.5D izometrik Kozmos Stack sürümü |
