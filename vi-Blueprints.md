[English](Blueprints) · [Deutsch](de-Blueprints) · [Español](es-Blueprints) · [Français](fr-Blueprints) · [Italiano](it-Blueprints) · [日本語](ja-Blueprints) · [한국어](ko-Blueprints) · [Polski](pl-Blueprints) · [Português (Brasil)](pt-BR-Blueprints) · [Русский](ru-Blueprints) · [Türkçe](tr-Blueprints) · [简体中文](zh-Hans-Blueprints) · [繁體中文](zh-Hant-Blueprints) · [Български](bg-Blueprints) · [Magyar](hu-Blueprints) · [Norsk](no-Blueprints) · [Українська](uk-Blueprints) · [Tiếng Việt](vi-Blueprints) · [العربية](ar-Blueprints) · [فارسی](fa-Blueprints) · [ไทย](th-Blueprints)

> Ảnh chụp màn hình dùng chung hiển thị giao diện tiếng Anh.

# Bản Thiết Kế Smart!

Lặp Bản Thiết Kế đã lưu trong lưới Smart và nối các đầu tương thích giữa bản sao lân cận. Mỗi bản sao vẫn là Bản Thiết Kế gốc riêng; Smart thêm kết nối với chi phí xây bình thường.

## Thiết kế các kết nối mong muốn

Để **đuôi mở** tại cạnh muốn nối: đầu băng chuyền, ống, đường ống siêu dẫn, đường ray hoặc đầu Lộ Trình Phương Tiện có hướng. Chỉ một cổng máy hay bộ phân phối không có nghĩa là yêu cầu nối mọi cổng gần đó. Giữ đầu nối rõ ràng, tương thích và kiểm tra xem trước.

1. Lưu mô-đun lặp trong Trình Thiết Kế Bản Thiết Kế gốc.
2. Chọn Bản Thiết Kế đó trong súng xây dựng.
3. Tăng lưới và chỉnh khoảng cách.
4. Kiểm tra xem trước mối ghép và tổng vật liệu rồi xây.

## Mối ghép được hỗ trợ

| Nhóm | Cần kiểm tra |
|---|---|
| Băng chuyền | Đuôi mở và chiều vật phẩm tương thích; giới hạn nhịp, cong, dốc gốc |
| Ống | Đầu mở phù hợp; giới hạn định tuyến và chiều dài gốc |
| Đường ống siêu dẫn | Đầu mở tương thích; tuyến liên tục và lối vào có điện |
| Đường ray | Đầu trống phù hợp; cong hợp lệ theo trò chơi, toàn đường cong tối đa 100 m |
| Lộ trình phương tiện | Đầu trống có hướng tương thích; giữ hướng đi và tính hợp lệ gốc |
| Điện | Cổng phù hợp còn dung lượng; cũng bật tự động kết nối điện |

Kết nối có thể nối hàng và cột lân cận. Đầu ống hoặc đường ống siêu dẫn đứng có thể nối các bản sao xếp tầng tương thích. Kết nối nội bộ được giữ; đầu bị chiếm, mơ hồ hay không hợp lệ không cho phép tự tạo tuyến tùy ý.

## Xếp tầng Bản Thiết Kế bằng đuôi thang máy băng chuyền

Không có đuôi thang máy băng chuyền mở phù hợp, các bản sao xếp tầng dùng **khoảng cách Z** mặc định đã đặt.

Có đuôi thang máy, Smart tìm đầu chưa nối phù hợp, đối hướng và tương thích chiều vận chuyển. Nó thử căn các bản sao bằng **một khoảng cách Z chung cho toàn lưới**. Băng chuyền nối có thể hơi dốc nếu quy tắc gốc cho phép; các đầu không cần nằm trên một đường ngang tuyệt đối.

Đây không phải độ lệch Z riêng từng làn, cũng không nối mọi cổng máy. Đuôi xung đột hoặc mơ hồ không thể định ra nhiều độ cao tầng khác nhau. Kiểm tra khoảng cách và xem trước mối ghép thay vì cho rằng mọi đuôi đều nối được. Vị trí thang máy, độ dốc, chiều dài, mở khóa và vật liệu vẫn chịu quy tắc gốc.

## Khoảng cách và cài đặt

Trong **Hành vi công trình**, đặt riêng **Khoảng cách X/Y/Z mặc định của Bản Thiết Kế (m)**. Mặc định 1 m; 0 cho phép ghép sát. Ghi đè khoảng cách trong Bảng tồn tại trong phiên Bản Thiết Kế; đổi Bản Thiết Kế hoặc cất súng sẽ khôi phục mặc định. Căn đuôi thang máy có thể chọn khoảng Z chung cho bố cục xếp tầng phù hợp như trên.

**Tự động nối mối ghép Bản Thiết Kế** độc lập với tự động nối băng chuyền/ống gần đó. Mối ghép điện còn cần **Tự động kết nối điện**. Dây nội bộ chiếm dung lượng cổng; mỗi mặt ổ cắm tường có cổng riêng. Các mạch nội bộ tách biệt vẫn tách biệt.

## Sở hữu, giới hạn và nhiều người chơi

Mỗi bản sao tháo dỡ độc lập. Trong Trình Thiết Kế gốc, phần xây Smart được phép thuộc Trình Thiết Kế đó; Smart không cho phép đặt công trình bị Trình Thiết Kế từ chối.

**Giới hạn an toàn khi đặt bản thiết kế** trong mục Hành vi Xây dựng được bật theo mặc định. Đối với máy khách nhiều người chơi từ xa, nó chặn một lưới Bản Thiết Kế được ước tính có hơn 2.000 công trình, bao gồm cả bản gốc và tất cả các bản sao. Bạn có thể tắt cài đặt này trực tiếp để thử đặt một lưới lớn hơn, với rủi ro tăng về việc đóng băng, mất kết nối và thất bại. Các kiểm tra vật liệu, vị trí đặt và tải trọng xây dựng thông thường vẫn được áp dụng. Hãy xây dựng theo từng phần nhỏ hơn nếu một lần đặt bị từ chối.

Nhiều người chơi dùng xác thực có thẩm quyền và chi phí bình thường. Đầu nối đổi hoặc thiếu tài nguyên có thể làm xem trước từng hợp lệ trở nên không hợp lệ. Xem [Tự động kết nối](vi-Auto-Connect) và [Tương thích và nhiều người chơi](vi-Compatibility-and-Multiplayer).

## Ví dụ xếp tầng bằng đuôi thang máy


![Hai tầng nhà máy theo bản thiết kế, mỗi tầng có một Máy Gia Công và các thang nâng bên ngoài. Smart! nối thang nâng đầu ra tầng dưới với thang nâng đầu vào tầng trên.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-factory-floors.png)

Hai tầng nhà máy theo bản thiết kế, mỗi tầng có một Máy Gia Công và các thang nâng bên ngoài. Smart! nối thang nâng đầu ra tầng dưới với thang nâng đầu vào tầng trên.

Đặt thang nâng bên ngoài sàn nhà máy để trục và vỏ không chồng lên các công trình được lặp lại. Để hở các đầu vào và đầu ra tương thích ở ranh giới tầng. Smart! có thể dùng chúng để chọn một khoảng cách tầng chung và nối các bản sao. Hình này minh họa cách nối; bạn vẫn phải cấu hình công thức sản xuất và cấp điện.

## Mối nối Đường Ray và Vehicle Path

![Ở tiền cảnh, Smart! nối hai mô-đun bản thiết kế Đường Ray bằng đoạn ray ở giữa. Cả hai đầu ngoài và hai mối nối đều nhìn thấy rõ.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-rail-seam.png)

Ở tiền cảnh, Smart! nối hai mô-đun bản thiết kế Đường Ray bằng đoạn ray ở giữa. Cả hai đầu ngoài và hai mối nối đều nhìn thấy rõ.

Để một đầu Đường Ray chưa nối ở mỗi ranh giới dự kiến. Ray nối phải đáp ứng giới hạn độ cong và chiều dài của trò chơi gốc. Trông thẳng hàng thôi chưa đủ: hãy kiểm tra bản xem trước thực sự nối cả hai đầu.

![Các đoạn Vehicle Path có hướng nối những bản sao bản thiết kế liền kề. Mũi tên thể hiện hai làn song song đi ngược chiều nhau.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-vehicle-seam.png)

Các đoạn Vehicle Path có hướng nối những bản sao bản thiết kế liền kề. Mũi tên thể hiện hai làn song song đi ngược chiều nhau.

Trang bị Vehicle Path để thấy mũi tên hướng đi. Nối đầu đi với đầu đến tương thích; chỉ đặt gần nhau không tạo thành tuyến có hướng. Màu sắc ở đây hiển thị các đoạn đường hiện có khi dùng công cụ xây dựng, không phải một tuyến Đi tuyến mới. Ảnh cận cảnh tập trung vào mối nối giữa các bản sao.

---

_Cập nhật lần cuối: 2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[Trang chủ](vi-Home) · [Bắt đầu nhanh](vi-Quick-Start) · [Video và hướng dẫn](vi-Videos-and-Tutorials) · [Điều khiển](vi-Controls) · [Tay cầm và Steam Deck](vi-Controller-and-Steam-Deck) · [Bảng Smart và HUD](vi-Smart-Panel-and-HUD) · [Câu hỏi thường gặp](vi-FAQ) · [Thư viện tính năng](vi-Feature-Gallery) · [Thư viện công trình](vi-Buildable-Gallery)

**Tính năng**

[Hỗ trợ Smart](vi-Smart-Assistance) · [Co giãn lưới](vi-Grid-Scaling) · [Biến đổi](vi-Transforms) · [Tự động kết nối](vi-Auto-Connect) · [Tự động kết nối bằng thang máy băng chuyền](vi-Lift-Assisted-Auto-Connect) · [Lưới thang máy băng chuyền](vi-Conveyor-Lift-Grids) · [Máy Chiết Xuất Nước](vi-Water-Extractors) · [Bản Thiết Kế](vi-Blueprints) · [Mở rộng](vi-Extend) · [Smart Đi tuyến](vi-Smart-Walking) · [Smart Khôi phục](vi-Smart-Restore) · [Smart Nâng cấp](vi-Smart-Upgrade) · [Smart Tháo dỡ](vi-Smart-Dismantle) · [Smart Camera](vi-Smart-Camera) · [Tích hợp camera cho tác giả mod](vi-Smart-Camera-Integration)

**Tham khảo**

[Thuật ngữ](vi-Glossary) · [Công trình được hỗ trợ](vi-Supported-Buildings) · [Tham khảo cài đặt](vi-Settings-Reference) · [Tương thích và nhiều người chơi](vi-Compatibility-and-Multiplayer) · [Câu hỏi thường gặp](vi-FAQ) · [Lịch sử và ghi công](vi-History-and-Credits) · [Ủng hộ phát triển](vi-Support-Development) · [Khắc phục sự cố](vi-Troubleshooting) · [Danh sách chụp ảnh](vi-Screenshot-Checklist)
