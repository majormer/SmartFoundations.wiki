[English](Smart-Restore) · [Deutsch](de-Smart-Restore) · [Español](es-Smart-Restore) · [Français](fr-Smart-Restore) · [Italiano](it-Smart-Restore) · [日本語](ja-Smart-Restore) · [한국어](ko-Smart-Restore) · [Polski](pl-Smart-Restore) · [Português (Brasil)](pt-BR-Smart-Restore) · [Русский](ru-Smart-Restore) · [Türkçe](tr-Smart-Restore) · [简体中文](zh-Hans-Smart-Restore) · [繁體中文](zh-Hant-Smart-Restore) · [Български](bg-Smart-Restore) · [Magyar](hu-Smart-Restore) · [Norsk](no-Smart-Restore) · [Українська](uk-Smart-Restore) · [Tiếng Việt](vi-Smart-Restore) · [العربية](ar-Smart-Restore) · [فارسی](fa-Smart-Restore) · [ไทย](th-Smart-Restore)

> Ortak ekran görüntüleri İngilizce arayüzü gösterir.

# Smart Geri Yükleme

Smart Geri Yükleme, Smart! çalışmanızı tekrar kullanmak, paylaşmak veya tüm fabrika modülünü aynı şekilde kurmak için saklar. Ortak [Smart Panel](tr-Smart-Panel-and-HUD) içinde **K → Geri Yükle**. Alt sekmeler **Izgara Ön Ayarları** ve **Modüller**.

“Bu düzeni ayarlamak çok sürdü, nasıl geri getiririm?” sorusunun yanıtıdır.

![Izgara Ön Ayarları ve Modüller alt sekmeli Geri Yükle](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/restore.png)

## Izgara Ön Ayarları

Ön ayar Smart Panelde kurduğunuz her şeyi adlandırıp tek tıklamayla geri yükler:

- X, Y, Z ızgara boyutu.
- Aralık, yükseklik adımları, şaşırtma ve dönüş.
- Bina ve seçili üretim tarifi.
- Otomatik Bağlantı ayarları.

Ön Ayarlar sekmesinde:

- **Panelden Kaydet** — mevcut ayarı adlandırıp saklayın.
- **Panele Yükle** — ince ayar veya doğrudan uygulama için geri alın.
- **Kodu Dışa Aktar / İçe Aktar** — kodla paylaşın veya başkasınınkini alın.

Her ön ayar bina, ızgara, dönüşüm ve tarif özetini gösterir; kolayca ayırt edersiniz.

## Modüller

Modül tüm **Uzatma dağıtım hattını** yakalar: binalar, bantlar, borular, asansörler, dağıtıcılar ve elektrikten oluşan bağlı birim tekrar yerleştirilebilir.

- Smart [Uzatma](tr-Extend) ön izlemesi/inşası sekme üstündeki **Uzatma panosuna** gelir. **Modül Olarak Kaydet** adlandırılmış tekrar kullanılabilir modül yapar.
- **Modül Yükle**: kaynak binayı alın; düzen canlı ön izleme olur, **tekrar yerleştirip** **tekerlekle ölçekleyebilirsiniz**.
- Geri yüklenen Modül, yeni Ölçekli Uzatma gibi tek tarafa kilitli değildir; yerleştirmeden **iki yönde ölçekleyin**, her yöndeki kaydırma o yöne büyütür.
- **Kodu Dışa Aktar / İçe Aktar** modülleri de paylaşır.

Modül kaç bant, boru, dağıtıcı vb. içerdiğini özetler.

![Modüller sekmesi, yakalanmış bir Üretici düzenini ve onunla eşleşen kayıtlı girdiyi kaynak binaların yanında gösterir.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/saved-modules-constructor.png)

Modüller sekmesi, yakalanmış bir Üretici düzenini ve onunla eşleşen kayıtlı girdiyi kaynak binaların yanında gösterir.

## Katmanlar ve kayıtlı modüller

**Izgara Z** modülü ek katlarda tekrarlar, **Z aralığı** kat mesafesini ayarlar. Her kat fabrikayı ve altyapıyı normal bedelle yeniden kurar.

Ölçekli Uzatma sonrası kayıt **tek tam modül** yakalar. Eski modülde fazladan direk/kablo varsa veya uçlar belirlenemiyorsa çalışan düzeni yeniden yakalayın. Mevcut kayıtlar otomatik yeniden yazılmaz.

Boru zemin delikleri üst/alt bağlantıları doğru katta korur. Elektrik kabloları priz yüzünü ve boş yuvaları korur. Oyun mesafesini aşan kablo ön izlemeyi geçersiz yapar; aralığı azaltın veya düzeni düzeltin. Kaynak/bedel değişirse kaynağı tekrar seçmeniz gerekebilir.

Su Çıkarıcı Modülleri yataydır, her çocukta su ve arazi doğrulanır. Rota destekleri yakalanan konumu korur. Geri Yükleme başka modun binalarını keyfî klonlamayı açmaz.

**Panele Yükle** düzenlenebilir değerleri getirir, kurmaz. **Modül Yükle** yakalanan düzeni yerleşime hazırlar. İnşadan önce özet ve bedeli okuyun.

## Panel ve dünya kontrolleri

**K → Geri Yükle** ile kaydet, seç, yükle, içe/dışa aktar. Ardından Ölçekleme Paneli veya tekerlek/sayısal tuşlarla ayarlayın; HUD sonucu gösterir. Ateş etmek gösterilen bedelle kurar.

Paneli açmadan son uygulananlar için `U` tutun, `Num 9` sonraki, `Num 3` önceki. [Kontroller](tr-Controls).

## Paylaşım ilerlemeyi atlatmaz

Paylaşılan ön ayar ve Modüller içe aktarma/uygulamadan önce açtıklarınıza göre denetlenir. Bina, tarif, bant/boru seviyesi, asansör, dağıtıcı, elektrik parçası veya açılmamış başka öğe gerekiyorsa Smart! elle kuramayacağınız şeyi reddeder.

Böylece içe aktarma hiçbir zaman ilerlemeyi atlatmaz.

## Ayrıca bakın

- [Uzatma](tr-Extend) — Modülün yakaladığı dağıtım hattı.
- [Smart Panel ve HUD](tr-Smart-Panel-and-HUD) — Geri Yükle sekmesi.
- [Izgara Ölçekleme](tr-Grid-Scaling) ve [Dönüşümler](tr-Transforms) — ön ayarın kaydettiği bilgiler.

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
