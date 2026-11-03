[English](Smart-Upgrade) · [Deutsch](de-Smart-Upgrade) · [Español](es-Smart-Upgrade) · [Français](fr-Smart-Upgrade) · [Italiano](it-Smart-Upgrade) · [日本語](ja-Smart-Upgrade) · [한국어](ko-Smart-Upgrade) · [Polski](pl-Smart-Upgrade) · [Português (Brasil)](pt-BR-Smart-Upgrade) · [Русский](ru-Smart-Upgrade) · [Türkçe](tr-Smart-Upgrade) · [简体中文](zh-Hans-Smart-Upgrade) · [繁體中文](zh-Hant-Smart-Upgrade) · [Български](bg-Smart-Upgrade) · [Magyar](hu-Smart-Upgrade) · [Norsk](no-Smart-Upgrade) · [Українська](uk-Smart-Upgrade) · [Tiếng Việt](vi-Smart-Upgrade) · [العربية](ar-Smart-Upgrade) · [فارسی](fa-Smart-Upgrade) · [ไทย](th-Smart-Upgrade)

> Ortak ekran görüntüleri İngilizce arayüzü gösterir.

# Smart Yükseltme

Smart Yükseltme, daha iyi seviyeler açınca eski altyapıyı değiştirir.

Çok sayıda bant, asansör, boru veya elektrik direğini tek tek değiştirmeden yükseltin.

## Neleri yükseltir?

| Tür | Destek |
|------|-----------|
| Taşıma bantları | Evet, Mk1-Mk6 |
| Taşıma asansörleri | Evet, Mk1-Mk6 |
| Borular | Evet, Mk1-Mk2 |
| Elektrik direkleri | Evet, Mk1-Mk3 |
| Duvar prizleri | Evet, Mk1-Mk3 |
| Madenciler | Yalnız yükseltme, kaynak noktası korunur |
| Elektrik kuleleri | Yalnız tarama/dolaşma bağlamı |

## Temel akış

1. Desteklenen binayla **K → Yükselt**. Bant, boru ve elektrik hattı doğrudan açabilir.
2. Tarama modu seçin.
3. Çevreyi veya bağlı ağı tarayın.
4. Aileyi ve hedef seviyeyi, ağda isterseniz tek kaynak seviyesini seçin.
5. Malzeme bedelini inceleyin.
6. Yükseltin.

Elektrik direği/priz eldeyken ölçeklemek için normal Smart Panel açılır. Bunlar için Smart Yükseltmeyi tel/elektrik hattından veya tarama modlarından açın.

## Tarama modları

Smart Yükseltme şunları tarar:

- Çevrenizde yarıçap.
- Yarıçap `0` ile bütün harita.
- Çapa binadan başlayan bağlı ağ.

Ağ, ilgisiz yakın parçaları değiştirmeden tek bant/boru/elektrik hattını yükseltir. **Ağ → Hedef Seç** ve Panel dışında binaya tıklayın; panel tıklamaları geçirmez. Tek hedef seçimi bitirir, Escape iptal eder; geçersiz hedef eskisini korur. Yeni hedef eski tarama/bedeli siler, tekrar tarayın. Elde tutulan seviye hedef ağı belirlemez. Boru çapraz/T kavşakları izlenir, yükseltme sonrası yenilenir.

## Seviyeden seviyeye hedefleme

Ağ taraması bulunan seviyeleri listeler ve seçmenizi sağlar:

- Örneğin **Mk.2** seçin; **yalnızca** onu hedefe değiştirin. Mk.2'yi Mk.3 yaparken Mk.4 kalır.
- **Tüm seviyeler** farklı bant/asansör/boruları hedef yapar; aynı işlemde bazıları yükselip bazıları düşebilir.

Yarıçap taramasının seviye kontrolüyle aynıdır.

## Lojistik seviyesini düşürme

Açılmış daha düşük hedef bant, asansör veya boruyu düşürür. Tek kaynak satırı yalnız o seviyeyi, **Tüm seviyeler** ağdaki farklı lojistik seviyelerini değiştirir.

Direk ve prizler Tüm seviyelerde de yalnız yükselir. Düşürme aşağıdaki maliyet/iade hesabını kullanır.

## Maliyet ve iadeler

Smart Yükseltme yeni öğenin maliyetinden eskisinin iadesini çıkarır. Normal tercihlerle envanter ve merkezi depoyu kullanır.

İade taşarsa Smart! yanınızda söküm sandığı oluşturabilir.

## Söküm gruplarını koruyun

**Söküm gruplarını koru** varsayılan açıktır. Desteklenen değişimler tek üyeli dahil özgün Smart grubunu korur. Tasarımcı içinde sahiplik korunur. Kapatmak Smart aktarımını atlar, normal değişimin koruduğu üyeliği silmez.

Madenci ve elektrik/kapasite ailesi yalnız yükselir. Bant, asansör ve boru düşürülebilir. Reddedilen değişim veya malzeme eksikliği orijinali yerinde bırakır.

## Konveyör uyarısı

Smart!, bant ve taşıma asansörü değiştirmeyi, yerleşik taşıma bandı sahipliği ve öğe transferi ile koordine eder. Mevcut yük, değiştirme işlemine aittir; çoğaltılmamalı veya atılmamalıdır. Başarısız bir ön kontrol, orijinali dokunulmamış bırakır. İnşaat başladıktan sonra, tamamlanmamış veya iptal edilen bir işlem, tam bir geri alma sözü değildir. Smart! tamamlanmamış bir işlem bildirirse, sonucu inceleyin ve tekrar denemeden önce oyun günlüğünü saklayın. Kaydetme/yeniden yükleme, garanti edilen bir onarım değildir.

## Oyun içi örnekler

![Seçili Yarıçap sonucu yükseltmeden önce hedef seviyeyi ve malzeme hesabını gösterir.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-materials.png)

Seçili Yarıçap sonucu yükseltmeden önce hedef seviyeyi ve malzeme hesabını gösterir.

![Ağ Yükseltmede mevcut bant seçilmiş ve tarama sonuçları doludur. Tarama malzeme harcamaz.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-network.png)

Ağ Yükseltmede mevcut bant seçilmiş ve tarama sonuçları doludur. Tarama malzeme harcamaz.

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
