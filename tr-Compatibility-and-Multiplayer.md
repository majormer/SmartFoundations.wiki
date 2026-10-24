[English](Compatibility-and-Multiplayer) · [Deutsch](de-Compatibility-and-Multiplayer) · [Español](es-Compatibility-and-Multiplayer) · [Français](fr-Compatibility-and-Multiplayer) · [Italiano](it-Compatibility-and-Multiplayer) · [日本語](ja-Compatibility-and-Multiplayer) · [한국어](ko-Compatibility-and-Multiplayer) · [Polski](pl-Compatibility-and-Multiplayer) · [Português (Brasil)](pt-BR-Compatibility-and-Multiplayer) · [Русский](ru-Compatibility-and-Multiplayer) · [Türkçe](tr-Compatibility-and-Multiplayer) · [简体中文](zh-Hans-Compatibility-and-Multiplayer) · [繁體中文](zh-Hant-Compatibility-and-Multiplayer) · [Български](bg-Compatibility-and-Multiplayer) · [Magyar](hu-Compatibility-and-Multiplayer) · [Norsk](no-Compatibility-and-Multiplayer) · [Українська](uk-Compatibility-and-Multiplayer) · [Tiếng Việt](vi-Compatibility-and-Multiplayer) · [العربية](ar-Compatibility-and-Multiplayer) · [فارسی](fa-Compatibility-and-Multiplayer) · [ไทย](th-Compatibility-and-Multiplayer)

# Uyumluluk ve Çok Oyunculu

Smart!, kaydetme dostu olacak şekilde tasarlanmıştır. Normal Satisfactory binalarını yerleştirir ve normal malzeme maliyetlerini alır.

## Desteklenen Oyun Sürümü

Smart! 35.0.0, **Satisfactory 1.2.4 / CL 502094 veya daha yeni** ve **SML 3.12.x** sürümlerini hedefler. Kurulumdan önce oyunu ve mod yükleyicisini güncelleyin. Eski oyun derlemeleri desteklenmez.

Her ikisi de yüklendiğinde, Smart Camera 2.0 ve Smart! 35.0 uyumlu bir çift olarak güncellenmelidir. Camera tek başına da çalışır; Smart'in bina araçları Camera gerektirmez. Camera tercihleri ve HUD görünümü, sunucudaki herkesin değil, her yerel oyuncunun özelliğidir.

## Kayıt Güvenliği

Smart!'i kaldırırsanız, yerleştirdiği binalar normal Satisfactory binaları olarak kalmalıdır. Smart!'in kolaylık araçlarını kaybedersiniz, ancak fabrika yine de yüklenebilir olmalıdır.

## Diğer Modlar

Smart! şunlarla en iyi şekilde çalışır:

- Standart inşa edilebilirler.
- Normal Satisfactory inşa edilebilirleri gibi davranan modlu inşa edilebilirler.
- Standart yerleştirme ve hologram davranışı.

Bazı modlu veya alışılmadık inşa edilebilirler, Smart! onlar için açıkça destek sunana kadar doğru şekilde ölçeklenmeyebilir.

## Çok Oyunculu

Smart!, adanmış sunucularda çok oyunculu modda çalışır. Her Smart! özelliği — Izgara Ölçekleme, Otomatik Bağlantı (bantlar, borular ve güç), Smart Şablonları, Uzatma, Smart Yükseltme, Smart Geri Yükleme ve Smart Sökme — normal inşa maliyetleriyle istemci olarak oynadığınızda çalışır. Smart!'in yerleştirdiği her şey, standart, tamamen çoğaltılmış bir oyun binasıdır: Diğer oyuncular onu görür, kullanabilir ve elle inşa etmişsiniz gibi söküp takabilir.

- **Adanmış sunucular:** Hem Windows hem de Linux desteklenir.
- **Smart Şablon boyut sınırı:** Bir sunucudaki tek bir şablon-ızgara yerleştirmesi sınırlıdır (yaklaşık birkaç bin bina veya birkaç yüz bağlantı bandı/boru, hangisi önce gelirse). Bunu aştığınızda Smart! yerleştirmeyi reddeder — HUD size daha küçük bölümler halinde inşa etmenizi söyler ve ızgara, bunu yapabilmeniz için aktif kalır. Güvenli inşa yükü sınırı, tek oyunculu ve dinleyici sunucu oturumlarında da geçerlidir. Büyük bir standart şablonu normal şekilde yerleştirmek için [Smart Yardım](tr-Smart-Assistance) özelliğini devre dışı bırakın ve tarifi tekrar seçin.
- **Büyük ızgaralar aşamalı olarak inşa edilir:** Çok büyük ölçekli bir inşayı onaylamak, sunucunun yanıt verebilir kalmasını ve inşa sırasında kimsenin bağlantısının kopmamasını sağlamak için birkaç an içinde arka planda oluşturur.
- **Sunucu yöneticileri için:** Smart! sürümünü sunucuya ve her istemciye aynı şekilde kurun. Mod Yöneticisi, güncellediğinizde bunları eşleştirilmiş tutar.
- **Smart Camera** (eşlikçi mod) çok oyunculu modda da çalışır.

Çok oyunculu, tek oyunculudan daha yenidir, bu nedenle bir çok oyunculu oturumda bir şey tek oyunculu oturumdaki gibi davranmıyorsa, bu bir hatadır — lütfen GitHub veya Discord'da bildirin ve ne inşa ettiğinizi ve sunucu sahibi mi yoksa istemci mi olduğunuzu belirtin.

Her oyuncunun oturum yardım geçişi yalnızca kendi bina araçlarını etkiler. Uzaktan Uzatma/Geri Yükleme, dinleyici sunucu sahibinin önizlemesini ve ayarlarını istemcinin işleminden ayrı tutar.

## İncelenmekte Olan Bilinen Raporlar

- Aralıklı yağmur/sökme çökmeleri ([#514](https://github.com/majormer/SmartFoundations/issues/514)); koruma iyileştirildi, ancak temel neden çözümsüz kaldı.
Üçüncü taraf bina aralık profilleri genellikle bakılmıyor. Uyumlu manuel aralık, bir geçici çözümdür, başka bir modun tüm bina seti için destek sözü değildir.

Bunları bildirirken oyun/Smart!/SML sürümlerini, sunucu sahibi mi yoksa istemci mi olduğunuzu, düzeni ve ayarları, kurulu diğer modları ve sorunu yeniden üreten bir kaydı veya şablonu ekleyin.

## Plan Izgara Tasarımcısı

Desteklenen standart yerleştirmeler, Şablon kaydedildiğinde yakalanmaları için Tasarımcı sahipliğini korur. Smart, standart Tasarımcı kısıtlamalarını kaldırmaz: Standart oyunda orada geçersiz olan bir bina, Smart aracılığıyla geçerli hale gelmez. İlgili iş akışları için [Desteklenen Binalar](tr-Supported-Buildings) bölümüne bakın.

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
