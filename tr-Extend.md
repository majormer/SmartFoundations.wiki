[English](Extend) · [Deutsch](de-Extend) · [Español](es-Extend) · [Français](fr-Extend) · [Italiano](it-Extend) · [日本語](ja-Extend) · [한국어](ko-Extend) · [Polski](pl-Extend) · [Português (Brasil)](pt-BR-Extend) · [Русский](ru-Extend) · [Türkçe](tr-Extend) · [简体中文](zh-Hans-Extend) · [繁體中文](zh-Hant-Extend) · [Български](bg-Extend) · [Magyar](hu-Extend) · [Norsk](no-Extend) · [Українська](uk-Extend) · [Tiếng Việt](vi-Extend) · [العربية](ar-Extend) · [فارسی](fa-Extend) · [ไทย](th-Extend)

> Ortak ekran görüntüleri İngilizce arayüzü gösterir.

# Uzatma

Uzatma, zaten çalışan bir şeyi kopyalamak içindir.

Yeni boş sıra kurmak yerine mevcut fabrika modülüne nişan alın; Smart! sonraki kopyanın ön izlemesini gösterir.

## Uzatma ne zaman kullanılır?

Şunlardan birini kurduğunuzda kullanın:

- Bantları ve elektriği olan bir Üretici.
- Bir Külçe Üretici hattı bölümü.
- Bir dağıtım hattı modülü.
- Borularla bağlı bir üretim bloğu.

Ardından örüntüyü Smart! sürdürsün.

## Temel kullanım

1. Çalışan modülü elle kurup aynı bina türünü inşa silahına alın.
2. **K → Uzatma** yolunu açıp **Kaynak Seç** düğmesine basın.
3. Panel dışında dünyadaki kaynak binaya tıklayın. Uyumlu kaynaklar vurgulanır. **Escape** iptal eder; panel içindeki tıklamalar arayüzde kalır.
4. Kaynak adını, yakalanan ek parçaları ve tekrar sayılarını denetleyin. **Yön Değiştir** ve yerleştirme kontrolleriyle ön izlemeyi şekillendirin.
5. Paneli kapatın, kopyaları ve malzeme bedelini inceleyip normal inşa için ateş edin.

Kaynak seçmek bir şey inşa etmez. Boşa tıklamak önceki ön izlemeyi korur. Kaynağı veya kayda değer inşa edilmemiş yerleşimi değiştirmek, onu atmadan önce onay ister. Seçili kaynak iptal, inşa veya tarif değişimine kadar inceleme için sabit kalır.

**Nişan kısayolu:** eşleşen bina elinizdeyken mevcut kaynağa doğrudan nişan almak Uzatmayı başlatır. HUD kaynağı ve **Uzatma** için geçerli Panel tuşunu gösterir. Sekmeyi açmadan bu kısayolla devam edebilirsiniz.

Sekme, uyumlu fabrika binaları ve Su Çıkarıcılar için sunulur. Yoksa önce eşleşen kaynak binayı seçin.

![Uzatma sekmesi, seçili kaynağı ve yakalanan ek parçaları ortak yerleştirme kontrollerinin yanında gösterir.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-panel.png)

**Uzatma** sekmesi seçili Külçe Üreticiyi ve ek parçalarını gösterir. **Kaynak Seç** başka eşleşen bina seçer; **Yön Değiştir** devam tarafını değiştirir. Mevcut ızgara ve dönüşüm kontrolleri kopyaları şekillendirir. Mevcut kaynak yerinde kalır.

## Normal Uzatma örneği

![Mevcut Külçe Üretici kaynağının yanında, kopya bant ve destekleriyle etkin Uzatma modülü.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-regular.png)

Mevcut Külçe Üretici mevcut kaynaktır. Camgöbeği makine, bant ve destekler önerilen kopyadır; HUD **Uzatma 1×1** gösterir. Henüz inşa edilmemiştir.

## Yön değiştirme

Uzatma etkinken başka Smart mod tuşu tutulmuyorsa fare tekerleği uzatma yönünü değiştirir.

## Panel, tekerlek ve klavye

**K → Uzatma → Kaynak Seç** veya nişan kısayoluyla başlayın. Sekme ızgara sayıları, aralıklar ve desteklenen dönüşümler için yerleştirme kontrollerini kullanır. [Izgara Ölçekleme](tr-Grid-Scaling) ile aynı tekerlek/sayısal tuşlar kullanılabilir. Değiştirici tutulmuyorsa tekerlek yön seçer. HUD hat/sıra ve etkin ayarı göstererek inşadan önce sonucu denetlemenizi sağlar.

## Ölçekli Uzatma

Ölçekli Uzatma, Uzatmayı ızgara kontrolleriyle birleştirir. Aynı modülden birkaç kopya veya sıra istediğinizde kullanın.

Hat için X, ek sıralar için Y, **dikey katmanlar için Z** kullanın. Z aralığı katlar arasını belirler. Her kat yakalanan yatay fabrika ve lojistiği tekrarlar; Smart! katlar arasında bant veya boruyu otomatik bağlamaz.

Aralık, yükseklik adımları ve yatay dönüş sonucu şekillendirir. İnşadan önce her katı denetleyin.

### Ölçekli Uzatma örneği

![Aynı mevcut Külçe Üretici kaynağının yanında üç etkin Ölçekli Uzatma modülü.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-scaled.png)

Aynı kaynak bu kez bant güzergâhları ve destekleriyle üç camgöbeği modül kopyası üretir. HUD **Uzatma 3×1** gösterir, bedel kopyalarla artar. Mevcut kaynak yerinde kalır.

## Su Çıkarıcıları

[Su Çıkarıcılar](tr-Water-Extractors) yatay Uzatma ve Geri Yüklemeyi destekler. Her kopya ölçeklemedeki su derinliği ve arazi denetimlerini geçmelidir. Dikey su çıkarıcı ızgaraları veya diğer çıkarıcıları serbest yerleştirme sağlamaz.

## Uzatma neleri kopyalar?

Kaynağa ve mevcut desteğe göre:

- Binalar.
- Bantlar ve taşıma asansörleri.
- Ayırıcılar ve birleştiriciler.
- Borular ve kavşaklar.
- İlgili zemin, istiflenebilir, duvar ve tavan bant destekleri ile zemin, istiflenebilir ve duvar boru destekleri.
- Tarifler.
- Elektrik bağlantıları.

İnşadan önce ön izlemeyi mutlaka denetleyin. Yalnızca desteklenen bağlı parçalar kopyalanır; yakın nesneler kendiliğinden modüle girmez. Destek pozları ve seçili ayarlar korunur.

Kopyalanan tarifler, Güç Parçaları ve Somersloop öğeleri yerleştiren oyuncunun envanterini kullanır. Takılı öğeler korunur; parça veya Somersloop biterse kopya makineye daha az öğe takılabilir.

Oyuncunun barındırdığı sunucuda istemcinin Uzatma/Geri Yükleme ayar ve inşası, sunucunun elde tuttuğu ön izlemeden ayrıdır. İki oyuncu aynı Smart! sürümünü kullanmalıdır.

## Eğriler ve tamamlanmamış işlemler

Eğri bir Uzatma, bir modülü kaynağın veya önceki bir kopyanın üzerine yerleştiremez. HUD önceki bir kopyayla örtüşme bildirirse, sayıyı azaltın veya döndürmeyi, aralığı veya adımları değiştirin. Bu kontrol, modülün tekrar tekrar yerleştirilmesini önler; genel bir çarpışma dedektörü değildir.

Kopyalar, mevcut taşıma bantlarından yükleri çoğaltmaz. Belirtilen malzemeleri ve sonuçta oluşan bağlantıları inceleyin. Bir işlem tamamlanmamış bir işlem bildirirse, tekrarlamadan önce dünyayı kontrol edin; zaten tamamlanmış bir kısım kalabilir.

## Yakalanan düzeni denetleyin

Uzatma, yakalanan güzergâh biçimlerini korur. Tekrarlamadan önce makinenin yanı sıra bütün bağlı modülü inceleyin: tekrar aralığı dar olduğunda uzun kaynak boru veya bantları komşu kopyaları kesebilir.

Bağlı fabrika örnekleri için [Özellik Galerisine](tr-Feature-Gallery) bakın.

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
