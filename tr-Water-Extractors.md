[English](Water-Extractors) · [Deutsch](de-Water-Extractors) · [Español](es-Water-Extractors) · [Français](fr-Water-Extractors) · [Italiano](it-Water-Extractors) · [日本語](ja-Water-Extractors) · [한국어](ko-Water-Extractors) · [Polski](pl-Water-Extractors) · [Português (Brasil)](pt-BR-Water-Extractors) · [Русский](ru-Water-Extractors) · [Türkçe](tr-Water-Extractors) · [简体中文](zh-Hans-Water-Extractors) · [繁體中文](zh-Hant-Water-Extractors) · [Български](bg-Water-Extractors) · [Magyar](hu-Water-Extractors) · [Norsk](no-Water-Extractors) · [Українська](uk-Water-Extractors) · [Tiếng Việt](vi-Water-Extractors) · [العربية](ar-Water-Extractors) · [فارسی](fa-Water-Extractors) · [ไทย](th-Water-Extractors)

> Ortak ekran görüntüleri İngilizce arayüzü gösterir.

# Su Çıkarıcılar

Su Çıkarıcılar yatay Smart ızgarası, Uzatma ve Geri Yüklemeyi destekler. Hedefler geçerli su yerleşimi olmalıdır.

## Bir sırayı ölçekle veya uzat

Su Çıkarıcı seçip X/Y sayıları ve aralıklarıyla yatay düzen kurun. Uzatmada eşleşen çıkarıcıyı tutup mevcut olana nişan alın; kopya ve boruları denetleyin. Yön ve modül kontrolleri: [Uzatma](tr-Extend).

Her kopya Smart ölçeklemenin derinlik/arazi denetimini kullanır. İlk geçerliyse diğerleri zorunlu geçerli değildir. Sırayı sığ suya veya araziye taşımak geçersiz yapabilir.

![Ölçekleme kontrollerinin yanında, dikey tekrarlama devre dışı bırakılmış yatay iki çıkarıcılı Smart önizlemesi.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

Bu **2×1×1** önizleme, gerçek su içinde iki Su Çıkarıcısını yatay olarak tekrarlar. Her iki hedef de yerleştirme doğrulamasını geçti; **Izgara Z** ve **Aralık Z** devre dışı bırakıldı. Mavi önizlemeler henüz inşa edilmemiş ve boru manifoldu gösterilmiyor. Bu örnekte güç zincirleme bağlantısı etkin.

## Çıkışları bağlayın

Yatay çıkarıcı ızgarasını yerleştirdikten sonra çıkışlarıyla eşleşen bir Boru Hattı Bağlantı Noktası sırasını hizalayın. Boru Otomatik Bağlantısı açıkken inşa etmeden önce kısa kolları ve ortak boru hattını inceleyin. Güzergâhın tamamını kıyıdan ve kayalardan uzak tutun. Normal yerleştirme kuralları ve malzeme maliyetleri geçerlidir.

![Yatayda tekrarlanan iki Su Çıkarıcı, kısa Otomatik Bağlantı kollarıyla ortak bir boru hattına bağlanır.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

Yatayda tekrarlanan iki Su Çıkarıcı, kısa Otomatik Bağlantı kollarıyla ortak bir boru hattına bağlanır.

Bu örnek bağlantılı düzeni gösterir. Çıkarıcıların çalışması için güç sağlayın.

## Kontrolleri seçin

Yatay ızgara için **K → Ölçekleme**, **Izgara X/Y**, **Aralık X/Y** veya [tekerlek/sayısal kontroller](tr-Controls). HUD ızgara ve aralığı, dünya her çıkarıcının yerini gösterir. Dikey kontrol yeni su katmanı açmaz.

Uzatmada eşleşen tarifle mevcut uyumlu çıkarıcıya nişan alın, yakalanan sırayı Panel/dünya kontrolleriyle düzenleyin. Modül için aşağıdaki Geri Yükleme. Her durumda hedefleri ve boru güzergâhını ateşten önce kontrol edin.

## Kayıtlı düzeni geri yükle

Desteklenen Uzatmayı Modül kaydedin; **K → Geri Yükle → Modüller → Modül Yükle** ile ön izleyin. Her hedefi ve toplam bedeli tekrar denetleyin; su yerleşimleri yine doğrulanır.

Su Çıkarıcılar yatay kalır: dikey ızgara ve Uzatma/Geri Yükleme katları yoktur. Diğer çıkarıcılar serbest yerleşim kazanmaz. Madenciler kendi kaynaklarında [Smart Yükseltme](tr-Smart-Upgrade) kullanabilir.

---

_Son güncelleme: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (sürüm taslağı)_
