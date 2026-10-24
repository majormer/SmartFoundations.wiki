[English](Controller-and-Steam-Deck) · [Deutsch](de-Controller-and-Steam-Deck) · [Español](es-Controller-and-Steam-Deck) · [Français](fr-Controller-and-Steam-Deck) · [Italiano](it-Controller-and-Steam-Deck) · [日本語](ja-Controller-and-Steam-Deck) · [한국어](ko-Controller-and-Steam-Deck) · [Polski](pl-Controller-and-Steam-Deck) · [Português (Brasil)](pt-BR-Controller-and-Steam-Deck) · [Русский](ru-Controller-and-Steam-Deck) · [Türkçe](tr-Controller-and-Steam-Deck) · [简体中文](zh-Hans-Controller-and-Steam-Deck) · [繁體中文](zh-Hant-Controller-and-Steam-Deck) · [Български](bg-Controller-and-Steam-Deck) · [Magyar](hu-Controller-and-Steam-Deck) · [Norsk](no-Controller-and-Steam-Deck) · [Українська](uk-Controller-and-Steam-Deck) · [Tiếng Việt](vi-Controller-and-Steam-Deck) · [العربية](ar-Controller-and-Steam-Deck) · [فارسی](fa-Controller-and-Steam-Deck) · [ไทย](th-Controller-and-Steam-Deck)

# Kontrolcü ve Steam Deck (Deneysel)

> ⚠️ **Deneysel / topluluk katkılı.** Smart! klavye + fare için tasarlanmıştır ve
> resmi bir kontrolcü *bağlantısı* yoktur — tuşlarını **Steam Input** (Steam'in oyun başına
> kontrolcü düzeni düzenleyicisi) ile eşleştirirsiniz. **34.2.0** itibarıyla mod, kontrolcüler için yapılmış bir
> ayar sunar: **Dönüşüm Modlarını Değiştirmek İçin Dokun** (aşağıya bakın), bu da bir
> Steam Input radyal menüsünün Smart! modlarını yerel olarak sürmesini sağlar. Geri
> bildirimler ve daha iyi düzenler [Discord](https://discord.gg/SgXY4CwXYw) #help kanalında çok memnuniyetle karşılanır.

## Bu neden çakışmasız çalışır

Temel oyun Satisfactory inşa modu yalnızca **yüz düğmelerini, tetikleri, yön tuşlarını ve çubukları**
kullanır. Steam Deck'in en kullanışlı yüzeylerini **tamamen boş** bırakır: her iki **dokunmatik yüzey**,
dört **arka kürek** (L4/L5/R4/R5) ve **jiroskop**. Her Smart! bağını bu kullanılmayan yüzeylere koyun
ve standart düğmelere dokunmayın, böylece Smart! normal inşa ve hareketle **sıfır çakışma** ekler.

> Bu kurulumdan sonra standart kontrolcü eylemlerinin "bozulduğunu" görürseniz, neredeyse her zaman bunun nedeni Steam
> Input'ta *standart* bir düğmenin yeniden eşleştirilmiş olmasıdır — mod değil. ABXY / tetikler /
> yön tuşlarını varsayılanlarında tutun ve yalnızca dokunmatik yüzeylere, küreklere ve jiroskopa Smart! bağları ekleyin.

## En önemli tek bağ: Smart Paneli

Yapabileceğiniz en etkili şey, **tek bir tuşu Smart Paneline** bağlamaktır (varsayılan tuş `K`).
Panel, kol + `A` ile gezinebileceğiniz tam ekran bir formdur ve **tüm** Smart!
özelliklerini — tüm ölçekleme eksenleri, aralıklar, adımlar, kaydırmalar, döndürmeler, tarifler, geri yükleme ve geçişler — **hiçbir tuş basılı tutma gerektirmeden** sunar.
Başka hiçbir şey yapmasanız bile, bu tek başına Smart!'yi bir kontrol cihazında kullanılabilir hale getirir.

## Smart! 35 görev navigasyonu

Aynı `K` bağlaması artık ortak Ölçekleme / Yürüme / Yükseltme / Geri Yükleme penceresini açar. Mevcut görevler, seçili yapıya bağlıdır. Görev sekmeleri, sayısal kontroller ve küçük yardım düğmeleri için bir işaretçi eşlemesi bulundurun. HUD/Kamera düzenleme aracını istiyorsanız `F8` tuşunu bağlayın. Bu eklemeler mevcut Steam Input düzeninizi değiştirmez; kontrol cihazı kullanımı deneysel olmaya devam etmektedir.

## Önerilen Steam Deck düzeni

| Yüzey | Smart! bağlaması |
|---|---|
| **R5** (arka kürek) | **Smart Paneli** — klavye `K` (tam özellik erişimi) |
| **L4** (basılı tut) | X ekseni değiştirici — klavye `X` tuşunu basılı tutun |
| **L5** (basılı tut) | Y ekseni değiştirici — klavye `Z` tuşunu basılı tutun |
| **L4 + L5** (ikisini birden basılı tut) | Z ekseni — `X`+`Z` birlikte |
| **R4** (basılı tut) | Toplu sökme — `Left Ctrl` tuşunu basılı tutun |
| **Sağ trackpad — kaydırma** | Fare tekerleği emülasyonu → seçili ekseni / aktif modu ayarlar (ve hiçbir mod aktif değilken standart döndürme) |
| **Sol trackpad — radyal** | Sayısal tuş takımı: `Num 8`/`Num 5` (X ±), `Num 6`/`Num 4` (Y ±), `Num 9`/`Num 3` (Z ±), `Num 0` (ekseni döngüle), `Num 1` (okları geçiş) |
| **Sağ trackpad — tıkla** | "Smart Modları" radyali: `;` `I` `Y` `,` `U` — **Dönüşüm Modlarını Geçiş İçin Tıkla** seçeneğini açın ve her seçim modu kilitleyecektir (aşağıya bakın) |
| **Jiroskop** *(isteğe bağlı)* | İnce inşaat silahı nişan alma için fare nişanı |

Sadece kürekler + iki trackpad ile şunları elde edersiniz: tüm ayrık ölçekleme (sol pad radyali), sürekli
ölçekleme (kürek + sağ pad tekerleği), eksen döngüsü, ok geçişi, toplu sökme ve — R5'teki Panel
üzerinden — kelimenin tam anlamıyla diğer her şey. Yerleşik hareket/inşaat kontrolleri normal düğmelerde kalır.

## Adım adım kurulum (Steam Input)

1. Steam'de Satisfactory'ı seçin → **⚙ (Kontrol Ayarları)** → **Düzeni Düzenle**.
2. Yerleşik **Gamepad** şablonundan başlayın, böylece yerleşik inşaat kontrolleri korunur.
3. İnşaat eylem seti için **Arka Kavrama Düğmelerini** açın.
4. Kürekleri atayın: **R5** → `K`; **L4** → `X` (basılı tut); **L5** → `Z` (basılı tut); **R4** → `Left Ctrl`
   (basılı tut). (L4 + L5'e birlikte basmak doğal olarak `X`+`Z` = Z eksenini gönderir.)
5. **Sol trackpad** → bir **Radyal Menü** ekleyin, 8 öğe, `Num 8`, `Num 5`, `Num 6`, `Num 4`,
   `Num 9`, `Num 3`, `Num 0`, `Num 1` tuşlarına bağlayın. Bunları X+, X−, Y+, Y−, Z+, Z−, Ekseni Döngüle, Oklar olarak etiketleyin.
6. **Sağ trackpad** → **dokunma** davranışını **Fare Tekerleği** olarak ayarlayın (bu, canlı ölçekleme ve
   değer değişikliklerini sürer). İsteğe bağlı olarak, **tıklama** davranışını modlar için ikinci bir radyal olarak ayarlayın (aşağıya bakın).
7. *(İsteğe bağlı)* İnce nişan alma için **Jiroskop**'u bir düğme veya trackpad dokunuşu arkasına kilitlenmiş şekilde "Fare Olarak" ayarlayın.
8. **Kaydedin** ve isterseniz, başkalarının alabilmesi için bunu bir topluluk düzeni olarak **Dışa Aktarın/Yayınlayın**.

## Kontrol cihazında dönüşüm modları: Geçiş İçin Tıkla

Smart!'in dönüşüm **modları** — Aralık (`;`), Adımlar (`I`), Kaydırma (`Y`), Döndürme (`,`),
Tarif (`U` bir fabrikada) — normalde **basılı tutarak etkinleştirilir**: kaydırırken tuşu basılı tutarsınız.
Bir Steam Input radyal seçimi anlık bir *tık*tır, bu nedenle bir radyal sizin için bir tuşu basılı tutamaz. Bu,
**Dönüşüm Modlarını Geçiş İçin Tıkla** ayarı içindir *(Modlar → Smart! →
Yapı Davranışı, varsayılan olarak kapalı; 34.2.0'da eklendi —
[soru #482](https://github.com/majormer/SmartFoundations/issues/482))*.

Ayar **açıkken**:

- **Bir mod tuşuna bir kez tıklayın** → mod **açılır** ve açık kalır. Ayarlamak için sağ
  trackpad'i (fare tekerleği) kaydırın; sayısal tuş takımı radyalinin `Num 0` tuşu modun eksenini/hedefini döngülemeye devam eder.
- **Aynı tuşa tekrar tıklayın** → mod **kapanır** ve hologram serbest bırakılır.
- **Farklı bir mod tuşuna tıklayın** → modlar arasında doğrudan **geçiş yapar** — tam olarak bir "Smart Modları" radyalinin
  istediği şey. `;` `I` `Y` `,` `U` içeren tek bir radyal, size tık tık tüm modal yüzeyi verir.
- HUD, aktif modu basılı bir tuş için olduğu gibi
  gösterir, böylece bir kaydırmanın neyi değiştireceğini her zaman görürsünüz.

Kilitli bir modu her zaman serbest bırakan şeyler (böylece birinde takılıp kalmazsınız): inşaat silahını
kaldırmak, inşaat modundan çıkmak, **farklı bir yapıya** geçmek veya herhangi bir Smart! panelini açmak.
Bir yapı yerleştirip *aynı* yapıyla devam etmek modu açık tutar — tıpkı yerleştirme sırasında tuşu basılı
tutmak gibi.

Bilmeniz gereken birkaç sınır:

- `U` yalnızca **fabrikalarda** (Tarif modu) kilitlenir. Ayırıcılarda/birleştiricilerde, bağlantı noktalarında, desteklerde ve
güç direklerinde, `U` Otomatik Bağlantı ayarları gezicisini açar ve basılı-tutarak-kullanılır olarak kalır — bu yüzeyi çok kullanıyorsanız
basılı tutabileceğiniz bir küreğe bağlayın (veya hepsini kapsayan Smart Panelini kullanın).
- Ayar **kapalıyken**, her şey her zamanki gibi davranır — basılı tutmalar, artı hedefi döngüleyen basılı tuşun
hızlı yeniden tıklama jesti. (Geçiş için tıkla modunda, yeniden tıklamak moddan çıkar; hedefleri döngülemek için
sol pad radyalindeki `Num 0` tuşunu kullanın.)
- **Eğer bir şey yanlış hissedilirse, ayarı kapatın yeter** — tamamen kendi içinde kapalıdır ve
klasik basılı tutma davranışı anında geri döner. Ardından lütfen #help kanalında ne olduğunu bize bildirin.

**Smart Paneli** (R5 → `K`), sıfır kurulum alternatifi olarak kalır: tek bir formda her mod ve değer,
basılı tutma yok, kilitlenme yok, bu ayardan bağımsız olarak çalışır.

## Steam Controller (orijinal) varyantı

Orijinal Steam Controller'ın yalnızca **iki** arka kavrama düğmesi, bir kolu ve iki trackpad'i (soldaki
tıklanabilir) vardır, bu nedenle Panele daha fazla yaslanır:

- **Sol kavrama** → `X` (eksen değiştirici) • **Sağ kavrama** → `K` (Smart Paneli)
- **Sol trackpad (tıklama radyali)** → sayısal tuş takımı radyali (yukarıdaki gibi)
- **Sağ trackpad** → fare tekerleği (canlı ayar) — zaten "fare" pad'idir
- Mod tuşları + `Left Ctrl` sökme için ikinci bir radyal açmak
  üzere bir **Mod Değiştirici** (sol kavramayı basılı tut) kullanın

## Bilinen tuhaflıklar

- **Girdi istemleri** kontrol cihazı ve klavye/fare simgeleri arasında **titriyor olabilir**: Smart! bağlamaları,
Steam Input tarafından gönderilen klavye tuşlarıdır, bu nedenle Satisfactory "karışık" girdi görür. Yalnızca kozmetiktir.
- **Trackpad kaydırması** Fare Tekerleği ayarlarınıza bağlı olarak **sıçrayıcı hissedebilir** (yukarı/aşağı tersine döner) —
tekerlek hassasiyetini düşürmeyi veya pad'i kaydırma yerine bir kaydırma tekerleği *bölgesi* olarak değiştirmeyi deneyin.
Yönlü kaydırma alternatifi değerlendirilmektedir.
- Başka bir şey mi buldunuz? #help kanalında bize bildirin — bu sayfa raporlarınızla gelişir.

## Teşekkürler

Bu yönteme topluluk öncülük etti — yukarıdaki eşlemeyi şekillendiren `Smart! combos` Steam düzeni ve
deneyleri için **BartekS**'e ve büyük fabrika Deck oyununu zorlayan **The teacher**'a çok teşekkürler.
Daha iyi bir düzen oluşturursanız, lütfen #help kanalında paylaşın.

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
