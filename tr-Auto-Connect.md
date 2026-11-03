[English](Auto-Connect) · [Deutsch](de-Auto-Connect) · [Español](es-Auto-Connect) · [Français](fr-Auto-Connect) · [Italiano](it-Auto-Connect) · [日本語](ja-Auto-Connect) · [한국어](ko-Auto-Connect) · [Polski](pl-Auto-Connect) · [Português (Brasil)](pt-BR-Auto-Connect) · [Русский](ru-Auto-Connect) · [Türkçe](tr-Auto-Connect) · [简体中文](zh-Hans-Auto-Connect) · [繁體中文](zh-Hant-Auto-Connect) · [Български](bg-Auto-Connect) · [Magyar](hu-Auto-Connect) · [Norsk](no-Auto-Connect) · [Українська](uk-Auto-Connect) · [Tiếng Việt](vi-Auto-Connect) · [العربية](ar-Auto-Connect) · [فارسی](fa-Auto-Connect) · [ไทย](th-Auto-Connect)

> Ortak ekran görüntüleri İngilizce arayüzü gösterir.

# Otomatik Bağlantı

Otomatik Bağlantı, bağlantı bariz olduğunda bir Smart! önizlemesi için bantlar, borular, hipertüpler ve güç hatları oluşturmayı dener.

Bilinçli olarak temkinlidir. Smart! bağlantının geçerli olduğundan emin değilse, dağınık veya bozuk bir yerleşim oluşturmak yerine onu atlar.

## Bağlantıların değiştirileceği yerler

**K → Ölçekleme**'yi açın ve seçili yapı için geçerli olan **Otomatik Bağlantı** bölümünü kullanın. Desteklenen lojistik yapılarda, `U` bağlantı ayarlarını açar. Genel varsayılanlar **Seçenekler → Mod Ayarları → Smart!** içinde bulunur; mevcut önizlemenin seçimleri Panel'dedir. Bağlantı tercihleri, **Yerleşimi hemen uygula** seçeneğinden bağımsız olarak canlı olarak güncellenir.

Izgarayı şekillendirmek için Paneli, tekerleği veya sayısal tuş takımını kullanın; inşa etmeden önce dünyada oluşturulan bağlantıları ve yön oklarını inceleyin. HUD başka bir bağlantı ayarları formu sunmak yerine yerleşim değerlerini bildirir. Varsayılan tuşlar ve Oyuncuya Göre davranışı için [Kontroller](tr-Controls) bölümüne bakın.

## Bant Otomatik Bağlantısı

Ölçekleme sırasında Bant Otomatik Bağlantısını kullanın:

- Ayırıcılar.
- Birleştiriciler.
- Taşıma Bandı Destekleri.
- Yakındaki girişleri veya çıkışları olan makine sıraları.

Smart!, uyumlu dağıtıcılar arasında ve dağıtıcılardan yakındaki makinelere bantları önizleyebilir.

Adım adım [Taşıma Asansörlü Otomatik Bağlantı](tr-Lift-Assisted-Auto-Connect) rehberine bakın.

### Ayırıcı dalları

Bir ayırıcı veya birleştirici dalı, hizmet ettiği makine bağlantısına bakmalıdır. Smart!, fabrika başına bir dala izin verir ve bir makine sırasının aynı tarafına iki dal göndermez. Karşılıklı makine sıraları, karşılıklı dallar kullanabilir. Bu kurallar Smart, Programlanabilir ve Öncelikli varyantlar için de geçerlidir. İstenen port dışarı bakıyorsa ayırıcıyı döndürün veya yeniden konumlandırın; dışarı bakan kullanılmayan bir port normaldir ve tek başına bir uyarı üretmez.

### Taşıma Asansörlü makine bağlantıları

Panelde veya genel Bant Otomatik Bağlantısı ayarlarında **Sadece Bantlar** (varsayılan), **Ayırıcıda Taşıma Asansörü** veya **Binada Taşıma Asansörü** seçeneklerini seçin. Taşıma asansörü seçenekleri, makine bağlantısındaki düz bant seviyesini korurken yükseklik farkını halleder. Bir İmalatçı hattı boyunca ayırıcıları veya birleştiricileri farklı yüksekliklere ve mesafelere yerleştirmek için kaydırma ve Z ölçeklemesini kullanın.

Smart, mevcut port seçim kurallarını yeniden kullanır, akışı korur ve yeni taşıma asansörleri ile bantlar için maliyet alır. Eşleşen yerleşik doğrudan yuvalar ek bant gerektirmez ve bunun için maliyet almaz. Bir taşıma asansörü, kilitlemeleri, yerleşik bağlanma kurallarını veya geçersiz bir rotayı atlamaz.

![Binada Taşıma Asansörü: camgöbeği asansör ve bant önizlemeleri, yükseltilmiş ayırıcıları mevcut Üretici girişlerine bağlar.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

Binada Taşıma Asansörü: camgöbeği asansör ve bant önizlemeleri, yükseltilmiş ayırıcıları mevcut Üretici girişlerine bağlar.

## Boru Otomatik Bağlantısı

Ölçekleme sırasında Boru Otomatik Bağlantısını kullanın:

- Boru Hattı Bağlantı Noktaları.
- Boru Hattı Destekleri (zemin ve duvar).
- Sıvı makineleri.
- Sıvı Tankları.

Smart!, boru uç noktalarının uyumlu olduğu yerlerde boru bağlantılarını önizleyebilir.

**Ölçeklenen boru hattı destekleri bir boru hattı rotası oluşturur.** Bir Boru Hattı Desteği veya Boru Hattı Duvar Aparatı sırasını ölçeklendirdiğinizde, Smart! kopyalar arasında bağlı bir boru hattı rotası döşer — tıpkı ölçeklenen bir Taşıma Bandı Desteği sırasının bir bant rotası oluşturması gibi. Sıvı tüm rota boyunca akar ve her desteğin kendi yapışma noktası boş kalır, böylece ona elle bir boru bağlayabilirsiniz. Zemin desteğinin yüksekliği ve üst parçasının açısı tüm sıra boyunca korunur, böylece eğimli bir rota tutarlı kalır.

Oluşturulan borular, bağlı bir kaynak borudan boyayı devralır. Bir bağlantı parçası, yalnızca bağlı boruları aynı boyayı paylaştığında boyayı devralır; bir önizlemeyi boya kaynağı olmayan bir bağlantıya taşımak, orijinal boyasını geri yükler.

Bağlantı ayarları canlıdır: boru seviyesini, stilini veya yönlendirmesini değiştirmek önizlemeyi anında yeniler. **Yerleşimi hemen uygula**, ızgara geometrisini kontrol eder, bu tercihleri değil.

![Bağlantı borusunun önizlemesiyle birlikte döndürülmüş bir Boru Hattı Duvar Aparatı ızgarası.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

Bağlantı borusunun önizlemesiyle birlikte döndürülmüş bir Boru Hattı Duvar Aparatı ızgarası.

### Boru hattı bağlantı noktası dalları

Boru hattı bağlantı noktası dalları, aynı yön ve makine tarafı kurallarını izler. T-bağlantı noktası ve çapraz-bağlantı noktası portları, döndürüldüklerinde gerçek yönlerini korurlar. Smart!, geçerli bağlantıları korurken uygun olmayan bir dalı atlar. Rota uzunluğu ve taşıma bandı eğim kontrolleri, evrensel 25 m boru veya 30 derece bant sınırı yerine, geçerli olan yerleşik (native) inşaat sınırlarını kullanır.

## Hipertüp Otomatik Bağlantısı

Ölçekleme sırasında Hipertüp Otomatik Bağlantısını kullanın:

- İstiflenebilir Hipertüp Desteği.
- Hipertüp Duvar Desteği.

**Ölçeklenen hipertüp destekleri bir hipertüp rotası oluşturur.** Bir İstiflenebilir Hipertüp Desteği sırasını ölçeklendirdiğinizde, Smart! kopyalar arasında bağlı bir hipertüp rotası döşer — tıpkı ölçeklenen bir Taşıma Bandı Desteği sırasının bir bant rotası veya Boru Hattı Desteklerinin bir boru rotası oluşturması gibi. Rota, sıranın aralığını ve yüksekliğini takip eder ve dik bir şekilde tırmanabilir; ayrıca her desteğin kendi yapışma noktası boş kalır, böylece ona elle bir hipertüp bağlayabilirsiniz.

Hipertüp Otomatik Bağlantısının, borulardan bağımsız **kendi etkinleştirme düğmesi ve yönlendirme modu** vardır — bunları Smart Panelinden, inşa sırasındaki Otomatik Bağlantı ayarlarından (`U` tuşuna basılı tutarak) veya mod yapılandırmasından ayarlayın. [Ayarlar Referansı](tr-Settings-Reference) bölümüne bakın.

## Döndürülmüş duvar desteği rotaları

Boru Hattı ve Hipertüp duvar desteği çocukları, ebeveynin tam rotasyonunu takip eder. Paneldeki **Duvar rotasyonu**, dikey bir rota dahil olmak üzere yerleşik **45° adımlar** sunar. Bu, bir kopya dizisini büken Izgara Rotasyonundan ayrıdır.

Binaya Göre kontrollerde, Y döndürülmüş duvar rotasını takip eder. Oyuncuya Göre kontrollerde, dikey giriş en dikey desteklenen yönü takip eder: dikey bir duvar rotası için, **X+Z + tekerlek** rotayı dikey olarak büyütürken **Z + tekerlek** yan olarak büyütür. Panel X/Y/Z sütunlarını korur; bu eksenleri görmek için okları kullanın. Taşıma Bandı duvar bağlayıcıları yerleşik yön kısıtlamalarını korur ve dikey taşıma için taşıma asansörlerini kullanır.

![Hipertüp Duvar Desteği kopyaları seçilen açıyı korur; bağlantı güzergâhının önizlemesi de gösterilir.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

Hipertüp Duvar Desteği kopyaları seçilen açıyı korur; bağlantı güzergâhının önizlemesi de gösterilir.

## Güç Otomatik Bağlantısı

Ölçekleme sırasında Güç Otomatik Bağlantısını kullanın:

- Elektrik Direkleri.
- Tek ve çift taraflı Duvar Prizleri, V.1-V.3.
- Güçlü makine sıraları.

Smart!, direkleri yakındaki direklere bağlayabilir ve ayarlara ve kapasiteye bağlı olarak makineleri direklere bağlayabilir. Otomatik mod, yatay ve dikey priz ızgaraları boyunca kesintisiz bir zincir oluşturur. Çift taraflı prizler, her yüzün kullanılabilir yuvalarını ayrı ayrı sayar ve herhangi bir yüzünden yakındaki bağlı olmayan binaları besleyebilir. Yerleşik kablo menzili ve kilitlemeye bağlı soket kapasiteleri uygulanmaya devam eder.

## Bir Bağlantı Eksikse

Kontrol edin:

- Otomatik Bağlantı, Smart Panelinde etkinleştirilmiş mi?
- Bant, boru veya güç seviyesi mevcut mu?
- Mesafe makul mü?
- Bağlayıcılar uyumlu yönlere bakıyor mu?
- Elektrik Direklerinde boş bağlantı yuvası var mı?

Bazı yerleşimler sonrasında yine de elle bağlantı gerektirir. Bu normaldir.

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
