[English](Settings-Reference) · [Deutsch](de-Settings-Reference) · [Español](es-Settings-Reference) · [Français](fr-Settings-Reference) · [Italiano](it-Settings-Reference) · [日本語](ja-Settings-Reference) · [한국어](ko-Settings-Reference) · [Polski](pl-Settings-Reference) · [Português (Brasil)](pt-BR-Settings-Reference) · [Русский](ru-Settings-Reference) · [Türkçe](tr-Settings-Reference) · [简体中文](zh-Hans-Settings-Reference) · [繁體中文](zh-Hant-Settings-Reference) · [Български](bg-Settings-Reference) · [Magyar](hu-Settings-Reference) · [Norsk](no-Settings-Reference) · [Українська](uk-Settings-Reference) · [Tiếng Việt](vi-Settings-Reference) · [العربية](ar-Settings-Reference) · [فارسی](fa-Settings-Reference) · [ไทย](th-Settings-Reference)

# Ayar Başvurusu

Bu sayfa Smart! ayarlarını açıklar. Adlar sürümler arasında biraz değişebilir.

**Ana Menü → Modlar → Smart!**. Değişiklikler **kayıtlar ve oturumlar arasında kalıcıdır**. Tuşlar ayrıdır: [Kontroller](tr-Controls).

## Bant Otomatik Bağlantısı

Bant ön izlemesini bu ayarlarla yönetin.

- Bant Otomatik Bağlantıyı aç/kapat.
- Ayırıcı/birleştirici gibi dağıtıcıları dahil et.
- Ana bant seviyesini seç.
- Makine bağlantı bant seviyesini seç.
- Varsayılan, kavisli veya düz güzergâh seç.
- Yükseklik işleme: **Sadece Bantlar**, **Ayırıcıda Taşıma Asansörü**, **Binada Taşıma Asansörü**. Varsayılan Sadece Bantlar.
- İstiflenebilir bant destek davranışını aç.

## Boru Otomatik Bağlantısı

Boru ön izlemesini bu ayarlarla yönetin.

- Boru Otomatik Bağlantıyı aç/kapat.
- Ana boru seviyesi.
- Makine bağlantı boru seviyesi.
- Otomatik, 2D otomatik, düz, eğri, serbest veya yataydan dikeye güzergâh.
- Varsa boru gösterge stili.

Bağlantı tercihleri canlıdır: seviye, stil ve rota değişince ön izleme hemen yenilenir. Yerleştirme Uygula seçeneği ızgara geometrisini ayrı yönetir.

## Hipertüp Otomatik Bağlantı

Boru Otomatik Bağlantıdan bağımsız Hipertüp ön izleme anahtarıdır.

- **Hipertüp Otomatik Bağlantı** — otomatik bağlantıyı aç/kapat. **Varsayılan açık.** 33.1.0'da eklendi.
- Hipertüp güzergâh modunu seç.

## Güç Otomatik Bağlantısı

Elektrik kablosu ön izlemesini bu ayarlarla yönetin.

- Elektrik Otomatik Bağlantıyı aç/kapat.
- Bağlantı modunu seç.
- Mesafeyi belirle.
- Smart! bütün yuvaları doldurmasın diye boş bağlantı ayır.
- **Ölçeklemede Zincir Elektrik** — Upgraded Power Connectors açılınca fabrika/jeneratörü Smart X ekseninde ölçeklemek her kopyayı ayrı direk yerine sonrakine bağlar; ek Uzatma olmadan normal dağıtım düzeni oluşturur. Smart Panel güncel inşada geçersiz kılabilir, HUD etkin seçimi bildirir. Kapasite korunur. **Varsayılan açık.** 34.2.0'da eklendi.

## Plan Otomatik Bağlantı

**Kendi** planlarınızın ölçekli kopyaları arasındaki birleşimler için ayrı anahtardır; normal bant/boru bağlantısı kapalıyken de çalışır.

- **Plan Birleşimi Otomatik Bağlantısı** — kopyalar arasındaki bant, boru, Hipertüp, ray, yönlü Araç Yolu ve uygun elektrik bağlantıları. **Varsayılan açık.** 34.2.0'da eklendi.

Elektrik birleşimleri ayrıca **Elektrik Otomatik Bağlantı** ister. Her kablo uygun, boş kapasiteli yuvayı kullanır; iç teller ve priz yüzleri ayrı sayılır.

## Plan Yerleştirme Güvenlik Sınırı

Yapı Davranışı altındaki **Plan Yerleştirme Güvenlik Sınırı** varsayılan olarak etkindir. Uzaktaki bir çok oyunculu istemci için, orijinali ve tüm kopyaları sayarak tahmini 2.000 binanın üzerindeki bir Şablon ızgarasını engeller. Daha büyük bir yerleştirmeyi denemek için donma, bağlantı kesilmesi ve başarısızlık riskinin artması pahasına bu ayarı canlı olarak devre dışı bırakabilirsiniz. Normal malzeme, yerleştirme ve inşaat yükü kontrolleri uygulanmaya devam eder. Bir yerleştirme reddedilirse daha küçük bölümler halinde inşa edin. Dünya yeniden yükleme gerekmez.

## Varsayılan Plan Aralıkları

**Bina Davranışı → Plan Varsayılan X/Y/Z Aralığı (m)** yeni plan oturumunun başlangıç boşluğudur. Her biri **1 m**, aralık **0-100 m**. Sıfır bitişik dizilim sağlar; çok kısa aralık bağlantılara yer bırakmayabilir.

Panel aralık değişiklikleri tekrarlı yerleşimler dahil oturum boyunca sürer. Farklı plan veya silahı kaldırmak varsayılanlarla yeni oturum başlatır. Uygun açık asansör uçları ortak Z aralığı ve geçerli bant eğimleriyle üst üste kopyaları hizalar. Yoksa varsayılan Z kullanılır. [Planlar](tr-Blueprints). Ayarlar canlıdır, dünyayı yüklemek gerekmez.

## Otomatik Bağlantı davranışı

- **Yakın Lojistik Mesafesi** — ayırıcı, birleştirici, kavşak ve boru zemin deliklerinin fabrika portlarına erişimi. Komşu fabrikalara uzanmasın diye azaltın. **Varsayılan 25 m**, eski sabit davranış. 34.2.0'da eklendi.

## Uzatma

- Uzatmayı aç/kapat.
- Desteklenen yerlerde elektrik kopyalamayı aç/kapat.
- Upgraded Power Connectors açılınca hat boyunca binaları zincirle.
- Yeni dağıtım hattında direksiz kaynakları zincirle.

## Ölçekleme

- Izgara değişiminde Otomatik Tutma hologramı kilitler, büyük ön izleme kaymaz. 32.1.2'den beri **varsayılan açık**. Serbest hareket için kapatın; normal Tut tuşu tek kilidi bırakır.
- **Oyuncuya Göre Kontroller** — pusula yerine bakış yönünü izler; tekerlek bakışa büyütür, sayısal tuşlar uzak/yakın, sağ/sol, yukarı/aşağı olur. Ölçekleme, aralık, yükseklik, şaşırtma ve dönüşte geçerlidir. **Varsayılan kapalı**, klasik kontroller değişmez; Smart Panel X/Y/Z kalır. [Kontroller](tr-Controls). 34.1.0'da eklendi.
- **Dönüşüm Modlarını Dokunarak Değiştir** — moda dokunarak açın, tekrar kapatın, farklı tuşla değiştirin. Kontrolcü, Steam Deck ve erişilebilirlik için; Steam Input menüleri kısa basar, tutamaz. Silahı kaldırmak, bina değiştirmek veya panel açmak bırakır. **Varsayılan kapalı**; kapatınca klasik tutma hemen döner. [Kontrolcü ve Steam Deck](tr-Controller-and-Steam-Deck). 34.2.0'da eklendi.

## Tekerlek artımları

**Bina Davranışı** altındadır; tekerleğin bir adımında dönüşümün ne kadar değişeceğini belirler. Dört artım ızgara, Uzatma, Geri Yükleme ve Smart Yürümede ortaktır. 33.5.3'te eklendi.

- **Aralık Artımı** (m) — adım başına metre; Uzatma aralığı ve Yürüme ilerlemesi de dahil.
- **Yükseklik Adımı Artımı** (m) — adım başına yükseklik; Yürüme yükselişi de dahil.
- **Şaşırtma Artımı** (m) — adım başına kayma; Yürüme yan kayması da dahil.
- **Dönüş Artımı** (deg) — adım başına derece; Yürüme dönüşü de dahil.

Varsayılan 0.5 m ve 5°. Mesafe 0.1–8 m, dönüş 0.5–90° kabul eder.

## Smart Panel

- **Yerleşimi hemen uygula** ızgara/dönüşüm geometrisidir. Kapalıysa Uygula ön izlemeyi yeniler, kapatmak uygulanmayanı atar.
- **Segment değişikliklerini hemen uygula** Yürümenin karşılığıdır.
- Bağlantı, tarif ve uygun normal bina kontrolleri ayrı etiketli canlı ayarlardır.
- Elle taşınan Panel kayıtlar arasında yerini hatırlar; konum sıfırlamayla geri alın.

## Smart Yükseltme

- **Söküm gruplarını koru** varsayılan açıktır. Desteklenen değişimler grubu korur; kapatmak normal üyeliği silmeden Smart aktarımını atlar.

## HUD

- HUD göster/gizle.
- HUD ölçeği.
- HUD konumu.
- Altı HUD temasından biri.
- **Devamdan sonra HUD düzenini düzenle**, ardından taşı/boyutlandır, ön izle, kaydet/iptal.
- **HUD Görünümünü Sıfırla** varsayılanları döndürür. HUD ve Panel konumu tüm yerel kayıtlar içindir; Kamera kapsamı değiştirmez.

## Smart Camera 2.0 kapsamları

**Modlar → Smart! Camera** içinde görünümler sağlayıcı mod ve kamera adıyla, etkin olmasa da otomatik görünür. Dahili inşa silahı görünümü ayrı açılır. Konum 0–1, çözünürlük eksen başına 64–2048 piksel, ölçek 0.1–2, hız 5–60/sn, parlaklık −3 ile +3 EV. Bina kameraları 5–50 m. Ayarlar hemen geçerli, menüde gizli olanlar Devamda yenilenir. **Tüm kayıtlar**, yalnızca değişen alanı genel ve bu kameranın mevcut kayıt profillerinde, mevcut dünya dahil, günceller. **Bu kayıt** yalnızca güncel profil; diğer alanlar ve kameralar korunur.

Tüm kayıtlarda **Mod önerilerini kullan** kamerayı her yerde sıfırlar. Bu kayıtta **Genel ayarları kullan** yalnızca güncel geçersiz kılmayı kaldırır. Kadraj/mesafe sıfırlaması yalnızca o iki alanı değiştirir. Düzenler **Bitti / Kilitle** ile kaydolur; İptal bekleyen düzen/HUD değişikliklerini atar. [Smart Camera](tr-Smart-Camera).

## Oklar

- Yön oklarını göster/gizle.
- Yörünge animasyonu.
- X/Y/Z etiketlerini göster/gizle.

---

_Son güncelleme: 2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[Ana Sayfa](tr-Home) · [Hızlı Başlangıç](tr-Quick-Start) · [Videolar ve Öğreticiler](tr-Videos-and-Tutorials) · [Kontroller](tr-Controls) · [Kumanda ve Steam Deck](tr-Controller-and-Steam-Deck) · [Smart Paneli ve HUD](tr-Smart-Panel-and-HUD) · [SSS](tr-FAQ) · [Özellik Galerisi](tr-Feature-Gallery) · [Yapı Galerisi](tr-Buildable-Gallery)

**Özellikler**

[Smart Yardımı](tr-Smart-Assistance) · [Izgara Ölçekleme](tr-Grid-Scaling) · [Dönüşümler](tr-Transforms) · [Otomatik Bağlantı](tr-Auto-Connect) · [Taşıma Asansörlü Otomatik Bağlantı](tr-Lift-Assisted-Auto-Connect) · [Taşıma Asansörü Izgaraları](tr-Conveyor-Lift-Grids) · [Su Çıkarıcılar](tr-Water-Extractors) · [Şablonlar](tr-Blueprints) · [Uzatma](tr-Extend) · [Smart Yürüme](tr-Smart-Walking) · [Smart Geri Yükleme](tr-Smart-Restore) · [Smart Yükseltme](tr-Smart-Upgrade) · [Smart Sökme](tr-Smart-Dismantle) · [Smart Camera](tr-Smart-Camera) · [Mod Geliştiricileri için Kamera Entegrasyonu](tr-Smart-Camera-Integration)

**Referans**

[Sözlük](tr-Glossary) · [Desteklenen Yapılar](tr-Supported-Buildings) · [Ayarlar Referansı](tr-Settings-Reference) · [Uyumluluk ve Çok Oyunculu](tr-Compatibility-and-Multiplayer) · [SSS](tr-FAQ) · [Tarihçe ve Teşekkürler](tr-History-and-Credits) · [Geliştirmeye Destek](tr-Support-Development) · [Sorun Giderme](tr-Troubleshooting) · [Ekran Görüntüsü Kontrol Listesi](tr-Screenshot-Checklist)
