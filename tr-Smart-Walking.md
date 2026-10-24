[English](Smart-Walking) · [Deutsch](de-Smart-Walking) · [Español](es-Smart-Walking) · [Français](fr-Smart-Walking) · [Italiano](it-Smart-Walking) · [日本語](ja-Smart-Walking) · [한국어](ko-Smart-Walking) · [Polski](pl-Smart-Walking) · [Português (Brasil)](pt-BR-Smart-Walking) · [Русский](ru-Smart-Walking) · [Türkçe](tr-Smart-Walking) · [简体中文](zh-Hans-Smart-Walking) · [繁體中文](zh-Hant-Smart-Walking) · [Български](bg-Smart-Walking) · [Magyar](hu-Smart-Walking) · [Norsk](no-Smart-Walking) · [Українська](uk-Smart-Walking) · [Tiếng Việt](vi-Smart-Walking) · [العربية](ar-Smart-Walking) · [فارسی](fa-Smart-Walking) · [ไทย](th-Smart-Walking)

> Ortak ekran görüntüleri İngilizce arayüzü gösterir.

# Smart Yürüme

Yürüme, bağlı güzergâhı segment segment kurar. Çoklu bant, boru, Hipertüp, ray ve Araç Yolları içindir. Ön izleme gösterir, yeni inşadan normal bedel alır.

![Boş platformda dönüş ve yükselişli üç hatlı boru yürüyüşü](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-bus.png)

## Yeni güzergâh

1. Aileye göre **İstiflenebilir Taşıma Bandı Desteği**, **İstiflenebilir Boru Hattı Desteği** veya **İstiflenebilir Hipertüp Desteği** alın. Ray/Araç Yolu için ilgili temel binayı seçin.
2. Geçerli başlangıca nişan alıp **K → Yürüme** açın. Yalnız rota binaları doğrudan açar.
3. Segment ekleyip yönlendirin, bütününü inceleyip ateş edin.

## Mevcut çoklu hattı sürdürme

Yalnız boru/bant tutmak başlangıç değildir. Mevcut hattı sürdürürken de **eşleşen istiflenebilir desteği alın**.

1. Paneli kapatıp desteği alın.
2. Mevcut hattın **açık ucuna** veya uçtaki uygun desteğe nişan alın.
3. Yeni başlangıç desteği koymadan **K → Yürüme** açın.
4. **Sürdür** özetinde hat, kat ve aralıkların istediğiniz hattı anlattığını doğrulayın.
5. Yeni yolu ilerletip bağlantıları denetleyin.

Smart, yan yana dört hat, 3×3 veya uyumlu elle yapılmış ızgarayı tanır. Başlangıç yatay, uçlar açık ve net olmalıdır. Duvar/zemin bağlantıları hariçtir. Dolu uç veya düzensiz yerleşim geçerli değildir. Yatay başlangıçtan sonra yükselebilir.

Mevcut hatlar ve destekler kalır; yalnızca yeni inşa ücretlenir.

## Hat ekleme ve geriye çalışma

Hat veya kat sayısını artırın. Örneğin dörtten altıya: dört eski hat kalır, Smart yeniler için eksik başlangıç desteklerini ve parçaları ekler. Ek iki hatla sınırlı değildir.

İnşadan sonra eklenen hattın açık başlangıcından kaynağa doğru geri yürüyün. Zıt bantlı çoklu hatlar dahil her hattın akışı korunur. Okları inceleyin; yürüme yönünü ters çevirmek mevcut bandın taşıma yönünü ters çevirmemelidir.

## Yönlendirme ve düzenleme

| Kontrol | Yürüme işlemi |
|---|---|
| İlerleme / Ölçek X | Segment ekler, azaltma sonuncuyu siler |
| Ölçek Y / Z | Desteklenen hat / kat sayısı |
| Aralık | Segment ilerleme mesafesi |
| Dönüş | Dönme |
| Yükseklik Adımları | Yükselme/alçalma |
| Şaşırtma | Yana kayma |

Varsayılanlar için [Kontroller](tr-Controls). Yürüme **segmente göredir**; Oyuncuya Göre anlamları değiştirmez. Smart Camera siz başta kalırken ön segmenti izleyebilir.

Sekme her segmentin **İlerleme, Dönüş, Yükseliş, Kayma** ve **Ön izleme çıkış** yönünü listeler. Önceki segmenti düzenlemek devamını şekillendirir. **Segment değişikliklerini hemen uygula** kapalıysa değerler Uygulaya kadar bekler. Seviye, rota ve desteklenen akış/stil canlı, ayrı etiketlidir.

![Yürüme segment tablosu, çıkış yönü ve canlı bağlantı ayarları](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-segments.png)

## Aile kuralları

- Bantlar normal akış, uzunluk ve eğim sınırlarını korur; çıkamadıkları yerde ayrı taşıma asansörü kullanın.
- Boru ve Hipertüpler kendi rota kurallarına uyar, bant gibi öğe akış yönleri yoktur.
- Rayların **100 m sınırı tüm eğri içindir**, uçlar arası düz uzaklık değil. Dönüşü kısaltın veya bölün. Ayrı hatlar ayrı son tamponları korur.
- Araç Yolları yönlüdür; uygun açık ucu ve seyir yönünü kullanın. Araçla testte normal istasyon, yakıt, elektrik ve takvim gerekir; görünür yol tek başına çalışan taşıma hizmeti değildir.

## İnşa veya iptal

Yeni güzergâhı kurmak için ateş edin. Eksik malzeme, değişmiş uç veya temel kurallara aykırı segment inşayı engeller; ön izlemeyi düzeltin. İptal veya silahı kaldırma kurulmamış yolu atar. Görev geçişi yolu kaybedecekse uyarır.

Yürüme yerelde ön izlenir, çok oyunculuda yetkili oyun inşayı denetler. Mevcut parçalar normal Satisfactory binaları kalır. [Uyumluluk ve Çok Oyunculu](tr-Compatibility-and-Multiplayer).

## Taşıma ön izleme örnekleri

![Boş platformda Demiryolu Yürüme eğrisi ve yaklaşımı.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/rail-walking.png)

Boş platformda Demiryolu Yürüme eğrisi ve yaklaşımı.

![Yüksek yan görünüm, düz Araç Yolu segmentini kavisli devamından ayırır.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vehicle-walking.png)

Yüksek yan görünüm, düz Araç Yolu segmentini kavisli devamından ayırır.

---

_Son güncelleme: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (sürüm taslağı)_

---

<!-- localized-navigation -->

**Smart!**

[Ana Sayfa](tr-Home) · [Hızlı Başlangıç](tr-Quick-Start) · [Videolar ve Öğreticiler](tr-Videos-and-Tutorials) · [Kontroller](tr-Controls) · [Kumanda ve Steam Deck](tr-Controller-and-Steam-Deck) · [Smart Paneli ve HUD](tr-Smart-Panel-and-HUD) · [SSS](tr-FAQ) · [Özellik Galerisi](tr-Feature-Gallery) · [Yapı Galerisi](tr-Buildable-Gallery)

**Özellikler**

[Smart Yardımı](tr-Smart-Assistance) · [Izgara Ölçekleme](tr-Grid-Scaling) · [Dönüşümler](tr-Transforms) · [Otomatik Bağlantı](tr-Auto-Connect) · [Taşıma Asansörlü Otomatik Bağlantı](tr-Lift-Assisted-Auto-Connect) · [Taşıma Asansörü Izgaraları](tr-Conveyor-Lift-Grids) · [Su Çıkarıcılar](tr-Water-Extractors) · [Şablonlar](tr-Blueprints) · [Uzatma](tr-Extend) · [Smart Yürüme](tr-Smart-Walking) · [Smart Geri Yükleme](tr-Smart-Restore) · [Smart Yükseltme](tr-Smart-Upgrade) · [Smart Sökme](tr-Smart-Dismantle) · [Smart Camera](tr-Smart-Camera) · [Mod Geliştiricileri için Kamera Entegrasyonu](tr-Smart-Camera-Integration)

**Referans**

[Sözlük](tr-Glossary) · [Desteklenen Yapılar](tr-Supported-Buildings) · [Ayarlar Referansı](tr-Settings-Reference) · [Uyumluluk ve Çok Oyunculu](tr-Compatibility-and-Multiplayer) · [SSS](tr-FAQ) · [Tarihçe ve Teşekkürler](tr-History-and-Credits) · [Geliştirmeye Destek](tr-Support-Development) · [Sorun Giderme](tr-Troubleshooting) · [Ekran Görüntüsü Kontrol Listesi](tr-Screenshot-Checklist)
