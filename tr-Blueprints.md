[English](Blueprints) · [Deutsch](de-Blueprints) · [Español](es-Blueprints) · [Français](fr-Blueprints) · [Italiano](it-Blueprints) · [日本語](ja-Blueprints) · [한국어](ko-Blueprints) · [Polski](pl-Blueprints) · [Português (Brasil)](pt-BR-Blueprints) · [Русский](ru-Blueprints) · [Türkçe](tr-Blueprints) · [简体中文](zh-Hans-Blueprints) · [繁體中文](zh-Hant-Blueprints) · [Български](bg-Blueprints) · [Magyar](hu-Blueprints) · [Norsk](no-Blueprints) · [Українська](uk-Blueprints) · [Tiếng Việt](vi-Blueprints) · [العربية](ar-Blueprints) · [فارسی](fa-Blueprints) · [ไทย](th-Blueprints)

> Ortak ekran görüntüleri İngilizce arayüzü gösterir.

# Smart! Şablonları

Kaydedilmiş bir Şablonu bir Smart ızgarasında tekrarlayın ve komşu kopyalar arasındaki uyumlu uç noktaları bağlayın. Her kopya ayrı bir yerleşik Şablon olarak kalır; Smart, aralarındaki bağlantıları normal inşaat maliyetiyle ekler.

## Bağlamayı planladığınız bağlantıları tasarlayın

Bağlamak istediğiniz kenarlarda **açık uçlar** bırakın: bant, boru, Hipertüp veya Demiryolu uçları veya yönlendirilmiş Araç Yolu uç noktaları. Bir makine veya dağıtıcı portu tek başına, yakındaki her eşleşen portu bağlama talebi değildir. Net, uyumlu uç noktaları koruyun ve önizlemeyi kontrol edin.

1. Tekrarlanabilir modülü yerleşik Plan Izgara Tasarımcısında kaydedin.
2. İnşaat Silahında o Şablonu seçin.
3. Izgarayı artırın ve aralığı ayarlayın.
4. Dikiş önizlemelerini ve toplam malzeme maliyetini inceleyin, ardından inşa edin.

## Desteklenen dikişler

| Kategori | Kontrol edilecekler |
|---|---|
| Bantlar | Uyumlu açık uçlar ve madde akışı; yerleşik açıklık, eğri ve eğim sınırları |
| Borular | Açık eşleşen uçlar; yerleşik yönlendirme ve uzunluk sınırları |
| Hipertüpler | Uyumlu açık uçlar; seyahat için sürekli bir rota ve güçlendirilmiş giriş |
| Demiryolu rayları | Boş eşleşen uç noktalar; tam spline için 100 m sınırı olan yerleşik geçerli eğriler |
| Araç Yolları | Uyumlu yönlendirilmiş boş uçlar; seyahat yönünü ve yerleşik yol geçerliliğini koruyun |
| Güç | Kapasiteye sahip eşleşen uygun soketler; Güç Otomatik Bağlantı'yı da etkinleştirin |

Bağlantılar komşu satır ve sütunları birleştirebilir. Dikey boru/Hipertüp uç noktaları uyumlu yığılmış kopyalara katılabilir. Mevcut dahili bağlantılar korunur; dolu, belirsiz veya geçersiz uç noktalar yeni bir rota icat etme izni vermez.

## Taşıma Asansörü kuyruklarını kullanarak Şablonları yığma

Uygun açık taşıma asansörü kuyrukları olmadan, yığılmış kopyalar yapılandırılmış varsayılan **Z aralığını** kullanır.

Taşıma Asansörü kuyrukları ile Smart, uyumlu taşıma akışına sahip zıt yönlere bakan uyumlu, çözümlenmemiş taşıma asansörü uç noktalarını arar. **Tüm ızgara için tek bir paylaşılan Z aralığı** kullanarak yığılmış kopyaları hizalamaya çalışır. Yerleşik bant kuralları izin verdiğinde bağlantı bandı hafifçe eğimli olabilir; uç noktalar mükemmel düz bir çizgi oluşturmak zorunda değildir.

Bu, her şerit için ayrı bir Z ofseti değildir ve her makine portunu bağlamaz. Çelişkili veya belirsiz kuyruklar birkaç farklı kat yüksekliği tanımlayamaz. Her kuyruğun birleştirilebileceğini varsaymak yerine seçilen aralığı ve dikiş önizlemesini kontrol edin. Taşıma Asansörü yerleşimi, bant eğimi, uzunluk, kilidi açmalar ve malzemeler yerleşik kısıtlamaları korur.

## Aralık ve ayarlar

**Bina Davranışı** altında, ayrı **Şablon Varsayılan X/Y/Z Aralığı (m)** değerlerini ayarlayın. Varsayılanlar 1 m'dir; 0, bitişik döşemeye izin verir. Mevcut Panel aralığı, Şablon oturumu için son değerleri geçersiz kılar; Şablonu değiştirmek veya silahı kılıfa koymak yapılandırılmış varsayılanları geri yükler. Yukarıda açıklandığı gibi, Taşıma Asansörü kuyruğu hizalaması, uygun yığılmış düzenler için paylaşılan bir Z aralığını belirleyebilir.

**Şablon Dikişi Otomatik Bağlantı**, olağan yakındaki Bant/Boru Otomatik Bağlantısından bağımsızdır. Güç dikişleri ayrıca **Güç Otomatik Bağlantı** gerektirir. Dahili kablolar soket kapasitesine dahil edilir ve her duvar çıkışı yüzünün kendi yuvaları vardır. Ayrı dahili devreler ayrı kalır.

## Mülkiyet, sınırlar ve çok oyunculu

Her kopya bağımsız olarak sökülebilir kalır. Yerleşik Tasarımcı içinde, izin verilen Smart inşaatı o Tasarımcıya aittir; Smart, Tasarımcının reddettiği bir binayı yerleştirme izni vermez.

Yapı Davranışı altındaki **Plan Yerleştirme Güvenlik Sınırı** varsayılan olarak etkindir. Uzaktaki bir çok oyunculu istemci için, orijinali ve tüm kopyaları sayarak tahmini 2.000 binanın üzerindeki bir Şablon ızgarasını engeller. Daha büyük bir yerleştirmeyi denemek için donma, bağlantı kesilmesi ve başarısızlık riskinin artması pahasına bu ayarı canlı olarak devre dışı bırakabilirsiniz. Normal malzeme, yerleştirme ve inşaat yükü kontrolleri uygulanmaya devam eder. Bir yerleştirme reddedilirse daha küçük bölümler halinde inşa edin.

Çok oyunculu modu yetkili doğrulama ve normal maliyetleri kullanır. Değişen bir uç nokta veya yetersiz kaynaklar, önceden geçerli bir önizlemeyi geçersiz kılabilir. [Otomatik Bağlantı](tr-Auto-Connect) ve [Uyumluluk ve Çok Oyunculu](tr-Compatibility-and-Multiplayer) bölümüne bakın.

## Yığılmış taşıma asansörü kuyruğu örneği


![Her birinde bir Üretici ve dışarıda taşıma asansörleri bulunan iki fabrika Şablon katı. Smart!, alt katın çıkış asansörünü üst katın giriş asansörüne bağlar.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-factory-floors.png)

Her birinde bir Üretici ve dışarıda taşıma asansörleri bulunan iki fabrika Şablon katı. Smart!, alt katın çıkış asansörünü üst katın giriş asansörüne bağlar.

Taşıma asansörlerini fabrika katının dışına yerleştirin; böylece dikey bölümleri ve gövdeleri tekrarlanan binalarla çakışmaz. Kat sınırlarında uyumlu giriş ve çıkış uçlarını açık bırakın. Smart!, bu uçları kullanarak ortak bir kat aralığı belirleyebilir ve kopyaları bağlayabilir. Bu görüntü bağlantı düzenini gösterir; üretim tarifleri ve güç bağlantıları ayrıca ayarlanmalıdır.

## Demiryolu ve Araç Yolu birleşimleri

![Ön planda Smart!, iki Demiryolu Şablon modülünü ortadaki ray parçasıyla birleştirir. Her iki dış uç ve iki birleşim de görünür.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-rail-seam.png)

Ön planda Smart!, iki Demiryolu Şablon modülünü ortadaki ray parçasıyla birleştirir. Her iki dış uç ve iki birleşim de görünür.

Bağlantı kurulacak her sınırda boş bir Demiryolu ucu bırakın. Bağlantı rayı, oyunun eğrilik ve uzunluk sınırlarına uymalıdır. Rayın gözle hizalı görünmesi yetmez: önizlemenin gerçekten iki uca da bağlandığını kontrol edin.

![Yönlü Araç Yolu parçaları komşu Şablon kopyalarını birleştirir. Oklar, paralel iki şeridin zıt hareket yönlerini gösterir.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-vehicle-seam.png)

Yönlü Araç Yolu parçaları komşu Şablon kopyalarını birleştirir. Oklar, paralel iki şeridin zıt hareket yönlerini gösterir.

Yön oklarını görmek için Araç Yolu seçin. Bir çıkış ucunu uyumlu bir giriş ucuna bağlayın; yalnızca yakın olmaları yönlü bir güzergâh oluşturmaz. Buradaki renkler yeni bir Yürüme güzergâhını değil, yapı aracıyla görüntülenen yol parçalarını gösterir. Bu yakın plan, kopyalar arasındaki birleşimlere odaklanır.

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
