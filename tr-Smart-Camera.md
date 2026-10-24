[English](Smart-Camera) · [Deutsch](de-Smart-Camera) · [Español](es-Smart-Camera) · [Français](fr-Smart-Camera) · [Italiano](it-Smart-Camera) · [日本語](ja-Smart-Camera) · [한국어](ko-Smart-Camera) · [Polski](pl-Smart-Camera) · [Português (Brasil)](pt-BR-Smart-Camera) · [Русский](ru-Smart-Camera) · [Türkçe](tr-Smart-Camera) · [简体中文](zh-Hans-Smart-Camera) · [繁體中文](zh-Hant-Smart-Camera) · [Български](bg-Smart-Camera) · [Magyar](hu-Smart-Camera) · [Norsk](no-Smart-Camera) · [Українська](uk-Smart-Camera) · [Tiếng Việt](vi-Smart-Camera) · [العربية](ar-Smart-Camera) · [فارسی](fa-Smart-Camera) · [ไทย](th-Smart-Camera)

> Ortak ekran görüntüleri İngilizce arayüzü gösterir.

# Smart Camera 2.0 oyuncu rehberi

> **Yayımlanmamış taslak.** Smart! 35.0.0 ortak sürümü için hazırlandı. SMR'deki güncel Smart! paketiyle uyumlu değil. Smart Camera tek başına çalışır; uyumlu Smart! sürümü 35.0.0'dır.

Smart Camera inşa sırasında ek görünümler sağlar. Smart! olmadan normal hologramı izler; uyumlu Smart! etkinken Smart ızgara/sınır kadrajını alır ve diğer modlardan bağımsız kamera kabul eder. Yerleşim izni, maliyet veya dünya bina verisini değiştirmez.

## Başlangıç

1. Oyunu yükleyip normal bina seçin. Dahili görünüm hologramı izler, taşıma asansörleri uç görünümünü kullanır.
2. Uyumlu Smart! etkinken Smart build-preview görünümünü sağlar; eşdeğer varsayılan/Smart görünümü iki kez çıkmaz.
3. **Modlar → Smart! Camera** ile dahili ve kayıtlı kameraları ayarlayın. Diğer mod adları yüklenen dünyada kayıt sonrası otomatik görünür; kimlik veya profil yazılmaz.
4. Yalnızca diğer modları istiyorsanız **Dahili inşa silahı görünümü** kapalı olsun. Kayıtlı görünümlerin ayrı Etkin anahtarı vardır.

### Smart! yardımı kapalıyken yerleşik görünüm

![Smart! yapı yardımı kapalıyken Smart Camera yerleşik görünümü tek bir Large Fan hologramını takip eder.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-built-in.png)

Smart! yapı yardımı kapalıyken Smart Camera yerleşik görünümü tek bir Large Fan hologramını takip eder.

Bu örnekte Smart! yüklüdür ancak oturumluk yardımı devre dışıdır. Küçük görüntüyü Smart! ızgara kamerası değil, Smart Camera sağlar. Yardımı kapattıktan sonra yapıyı yeniden seçin.

## Kontroller

| Varsayılan | Eylem |
|---|---|
| `[` | Etkin bina kamerasının açısı, Kapalı dahil |
| `]` tut + tekerlek | Kamera mesafesi; yukarı yakın, aşağı uzak |
| `F8` | Canlı Düzenleme Modu |
| Başlık çubuğunu sürükle | O kayıtlı görünümü taşı |
| L biçimli köşeyi sürükle | O görünümü boyutlandır |
| **Bitti / Kilitle** | Bekleyen düzeni kaydet ve inşaya dön |

Üç Camera eylemini **Seçenekler → Tuşlar → Smart! Camera Kontrolleri** altında değiştirin. Sayısal tuş gerekmez. Düzenleme dışında normal inşa tıklamaları engellenmez. Mutlak poz sağlayan mod kendi nişan kontrollerini yönetir; Camera açı/yakınlaştırma tuşları onların yerini tutmaz.

## Açılar ve taşıma asansörleri

Modlar **Sol45, Ön45, Sağ45, Arka45, Üstten, İleriDüz** ve yalnızca taşıma asansörüne **Periskop**; **Kapalı** görünümü gizler. Periskop seçili uçtan dışarı bakar; yükseklik ayarlarken yön ve hizayı denetletir. Normal binalarda atlanır. Mesafe 5–50m'dir.

Açık açı seçimi otomatik asansör kadrajını geçersiz kılabilir. Düzeni kaybetmeden döndürmek için tüm kayıtlarda **Mod kadrajını ve mesafesini kullan**, bu kayıtta **Genel kadraj ve mesafeyi kullan**. Yalnızca düzen değişimi devralınan kadraj/mesafeyi korur.

## Görünümleri taşıma ve boyutlandırma

Görünüm açıkken **F8**. Her etkin görünüm mod/kamera başlığı ve dört köşe tutamacı alır. Faydalı yere sürükleyip bırakın. Dünyadaki kamera konumu ve hologramın normal yerleşimi ekrandaki dikdörtgenden bağımsızdır.

![Canlı düzen başlığı ve boyutlandırma tutamaçları](https://raw.githubusercontent.com/majormer/SmartCamera/master/docs/images/2.0/edit-mode.png)

Düzenleyici son **Tüm kayıtlar / Bu kayıt** kapsamını kullanır, başlangıç Tüm kayıtlar. Düzenleyicide veya **Devamdan sonra görünüm düzenini düzenle** öncesinde Camera ayarında seçin. Kapsam değişimi ön izlemeyi korur. Tüm kayıtlar bu dünya ve kameranın mevcut profillerini içerir; taşıma/boyutlandırma hepsini günceller, parlaklık ve Etkin gibi diğer alanlar korunur. Bu kayıt yalnızca bu dünyadır. **Bitti / Kilitle** kaydeder, **İptal** / Escape atar. Smart! ile aynı eylemler HUD ön izlemesini de tamamlar; HUD ayarları kayıtlar arasında ortaktır. Tekrar F8 kaydedip çıkar. Etkin olmayan görünüm ayarlarda durur ama düzenleyicide görünmek için etkin konu ister.

## Ayarlar ve kalıcılık

Kayıtlı kameralar **Etkin**, **Aktif/Pasif**, X/Y, genişlik/yükseklik, ölçek, hız ve parlaklık gösterir. Uygun bina görünümleri açı/mesafe de gösterir. Değerler canlı uygulanıp hemen kaydolur; dünya yeniden yüklenmez.

| Ayar | Anlam ve aralık |
|---|---|
| X / Y konumu | Sol üst köşeden itibaren 0–1 aralığında normalize ekran konumu |
| Genişlik / yükseklik | Her eksende 64–2048 piksel çizim hedefi boyutu |
| Ölçek | Görüntü ölçeği 0.1–2; etkin ekran boyutu = boyutlar × ölçek |
| Güncelleme hızı | Saniyede 5–60 yakalama; önerilen varsayılan değer 20 |
| Parlaklık | -3 ile +3 EV; pozitif değerler görüntüyü aydınlatır. Görüntü soluk görünüyorsa azaltın. |
| Bina görünüm mesafesi | Görünümü kullanan mod bina açılarını kullanıyorsa 500–5000 cm (5–50m) |

Tüketici önerilerinden başlayıp yalnızca gerektiğini değiştirin. Daha yüksek çözünürlük, hız ve çok sayıda etkin görünüm çizim maliyetini artırır.

**Tüm kayıtlar**, düzenlenen alanı genelde ve kameranın mevcut kayıt ayarlarında uygular. Örneğin kamera kapatma mevcut dünyayı da kapatır, önceden düzen kaydetmiş olsanız bile. Parlaklık konumu bozmaz; konum değişimi kapalı kamerayı açmaz. **Bu kayıt** yalnızca yüklenen normal kayıt profilidir. Diğer kayıt/genel ayarlar korunur. Sonraki değişimler seçtiğiniz kapsamı kullanır. Tercihler yerel oyuncu/kuruluma aittir, tüm sunucuya çoğaltılmaz. Kayıt adı kimlik değildir; Camera profili yönetmek için dosyaları yeniden adlandırmayın.

Tüm kayıtlarda **Mod önerilerini kullan** bu kameranın bütün profilini kayıt geçersiz kılmaları dahil sıfırlar. Bu kayıtta **Genel ayarları kullan** yalnızca bu kaydın farkını kaldırır. Diğer kameralar değişmez. Kadraj/mesafe devralımı yalnızca bu iki alanı sıfırlar, düzeni korur. Eski sayısal profiller düzenlenene/sıfırlanana dek açık değerlerini korur.

## Birden fazla mod

Her mod, ad alanlı kalıcı metin kimlikleriyle birkaç kamera kaydedebilir. Anlaşılır mod/kamera adları pasifken de görünür. Konu eksikliği, kapalı görünüm veya normal menü, ayarı kaldırmadan pasif yapabilir.

Dahil edilen **Uzay Asansörü Kamerası** örneği `SpaceElevatorCamera:player-look` kullanır. Başlangıcı Uzay Asansörünün üstünde kalır; oyuncu dönüşü 360°, yukarı/aşağı bakış eğim verir. Oyuncu yürümesi taşımaz. Asansör yoksa çizim yoktur. Ayrı tüketici örneğidir, Camera'nın dahili davranışı veya Smart! bağımlılığı değildir.

![Düzen düzenleyicisi iki bağımsız görünüm gösterir: Smart! yapı önizlemesi ve Space Elevator Camera. Başlık çubukları ve köşe tutamaçları, düzenlenen görünümleri belirtir.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-multiple-views.png)

Düzen düzenleyicisi iki bağımsız görünüm gösterir: Smart! yapı önizlemesi ve Space Elevator Camera. Başlık çubukları ve köşe tutamaçları, düzenlenen görünümleri belirtir.

Küçük yapı görünümü iki fan önizlemesini kadrajda tutarken bağımsız Uzay Asansörü görünümü dünyanın başka bir bölümünü gösterir. Düzenleme Modunda her pencereyi ayrı ayrı taşıyıp boyutlandırın; **Bitti / Kilitle** seçilen düzeni kaydeder.

## Menüler, çok oyunculu ve sorun giderme

Normal duraklama/etkileşim menüleri görüntüyü gizler ve çekimi durdurur. Devam uygun görünümleri döndürür. Düzenleme Modu canlı dikdörtgenler için kasıtlı istisnadır.

Çizim tek veya çok oyunculu her yerel istemcidedir; adanmış sunucu çizmez. Mod yöneticisinin istediği eşleşen sürümleri kullanın. Normal kayıtlar Camera veya Smart! olmadan kullanılabilir.

Görünüm yoksa dünya kayıt listesi, Etkin, dahili anahtar, aktif konu ve açıyı denetleyin; Kapalı gizler. Asansör kadrajı yanlışsa devralımı döndürün. Tüketici kamerası kaybolursa konusu kalmamış olabilir. Donanıma özel siyah başlangıç ve eski son-bina raporları ayrı izleniyor; bütün grafik/ağ sorunları çözülmüş sayılmaz.

Geliştiriciler: [tüketici API rehberi](tr-Smart-Camera-Integration) ve [tam örnek eklenti](https://github.com/majormer/SmartCamera/tree/master/docs/examples/SpaceElevatorCamera).

---

_Son güncelleme: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (sürüm taslağı)_

---

<!-- localized-navigation -->

**Smart!**

[Ana Sayfa](tr-Home) · [Hızlı Başlangıç](tr-Quick-Start) · [Videolar ve Öğreticiler](tr-Videos-and-Tutorials) · [Kontroller](tr-Controls) · [Kumanda ve Steam Deck](tr-Controller-and-Steam-Deck) · [Smart Paneli ve HUD](tr-Smart-Panel-and-HUD) · [SSS](tr-FAQ) · [Özellik Galerisi](tr-Feature-Gallery) · [Yapı Galerisi](tr-Buildable-Gallery)

**Özellikler**

[Smart Yardımı](tr-Smart-Assistance) · [Izgara Ölçekleme](tr-Grid-Scaling) · [Dönüşümler](tr-Transforms) · [Otomatik Bağlantı](tr-Auto-Connect) · [Taşıma Asansörlü Otomatik Bağlantı](tr-Lift-Assisted-Auto-Connect) · [Taşıma Asansörü Izgaraları](tr-Conveyor-Lift-Grids) · [Su Çıkarıcılar](tr-Water-Extractors) · [Şablonlar](tr-Blueprints) · [Uzatma](tr-Extend) · [Smart Yürüme](tr-Smart-Walking) · [Smart Geri Yükleme](tr-Smart-Restore) · [Smart Yükseltme](tr-Smart-Upgrade) · [Smart Sökme](tr-Smart-Dismantle) · [Smart Camera](tr-Smart-Camera) · [Mod Geliştiricileri için Kamera Entegrasyonu](tr-Smart-Camera-Integration)

**Referans**

[Sözlük](tr-Glossary) · [Desteklenen Yapılar](tr-Supported-Buildings) · [Ayarlar Referansı](tr-Settings-Reference) · [Uyumluluk ve Çok Oyunculu](tr-Compatibility-and-Multiplayer) · [SSS](tr-FAQ) · [Tarihçe ve Teşekkürler](tr-History-and-Credits) · [Geliştirmeye Destek](tr-Support-Development) · [Sorun Giderme](tr-Troubleshooting) · [Ekran Görüntüsü Kontrol Listesi](tr-Screenshot-Checklist)
