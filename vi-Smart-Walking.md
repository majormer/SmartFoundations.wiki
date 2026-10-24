[English](Smart-Walking) · [Deutsch](de-Smart-Walking) · [Español](es-Smart-Walking) · [Français](fr-Smart-Walking) · [Italiano](it-Smart-Walking) · [日本語](ja-Smart-Walking) · [한국어](ko-Smart-Walking) · [Polski](pl-Smart-Walking) · [Português (Brasil)](pt-BR-Smart-Walking) · [Русский](ru-Smart-Walking) · [Türkçe](tr-Smart-Walking) · [简体中文](zh-Hans-Smart-Walking) · [繁體中文](zh-Hant-Smart-Walking) · [Български](bg-Smart-Walking) · [Magyar](hu-Smart-Walking) · [Norsk](no-Smart-Walking) · [Українська](uk-Smart-Walking) · [Tiếng Việt](vi-Smart-Walking) · [العربية](ar-Smart-Walking) · [فارسی](fa-Smart-Walking) · [ไทย](th-Smart-Walking)

> Ảnh chụp màn hình dùng chung hiển thị giao diện tiếng Anh.

# Smart Đi tuyến

Đi tuyến tạo đường nối từng đoạn. Dùng cho băng chuyền song song, ống, đường ống siêu dẫn, ray và Lộ Trình Phương Tiện. Nó xem trước tuyến rồi tính vật liệu bình thường cho phần mới.

![Tuyến ống ba làn có rẽ và nâng trên nền trống](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-bus.png)

## Bắt đầu tuyến mới

1. Trang bị **Cột Băng Chuyền Có Thể Chồng Lên**, **Hỗ Trợ Ống Dẫn Có Thể Chồng Lên** hoặc **Hỗ Trợ Đường Ống Siêu Dẫn Có Thể Xếp Chồng** cho nhóm đó. Với ray/Lộ Trình Phương Tiện chọn công trình gốc tương ứng.
2. Ngắm vị trí đầu hợp lệ, mở **K → Đi bộ**. Công trình chỉ có tuyến mở trực tiếp tác vụ.
3. Thêm và lái đoạn. Xem toàn bộ rồi bắn súng xây.

## Tiếp tục tuyến song song có sẵn

Cầm riêng ống hoặc băng không phải điểm vào. **Trang bị giá đỡ xếp chồng tương ứng**, dù muốn tiếp từ ống/băng có sẵn.

1. Đóng Bảng, trang bị giá đỡ.
2. Ngắm **đầu mở** tuyến cũ hoặc giá đỡ xếp chồng phù hợp tại đó.
3. Mở **K → Đi bộ**, không đặt giá đầu mới.
4. Kiểm tra tóm tắt **Tiếp tục**: làn, tầng, khoảng cách phải mô tả tuyến bạn muốn.
5. Tiến tuyến mới, kiểm kết nối trước xây.

Smart nhận mặt cắt đều như bốn tuyến cạnh nhau, mạng 3×3 hoặc lưới thủ công phù hợp. Điểm đầu phải ngang, đầu mở rõ ràng. Không gồm chỗ gắn tường/sàn. Đầu bị chiếm hoặc bố trí không đều không phải đích tiếp tục hợp lệ. Sau đầu ngang, phần tiếp có thể leo.

Tuyến và giá đỡ có sẵn giữ nguyên; chỉ tính phần xây mới.

## Thêm làn và đi ngược

Tăng làn/tầng của tuyến tiếp tục để thêm đường. Ví dụ từ bốn tăng sáu: bốn cũ nguyên vẹn, Smart thêm giá đầu còn thiếu và đoạn mới cho làn thêm. Không giới hạn ở hai làn thêm.

Sau xây, tiếp từ đầu mở làn thêm và đi ngược về nguồn. Giữ dòng vận chuyển từng làn, kể cả tuyến có băng chạy ngược chiều. Kiểm mũi tên; đảo hướng đi không được đảo chiều băng cũ.

## Lái và sửa

| Điều khiển | Thao tác Đi tuyến |
|---|---|
| Tiến / Co giãn X | Thêm đoạn; giảm để xóa đoạn cuối |
| Co giãn Y / Z | Chỉnh làn/tầng khi hỗ trợ |
| Khoảng cách | Khoảng tiến đoạn |
| Xoay | Rẽ |
| Bậc | Lên/xuống |
| Lệch | Dịch ngang |

Xem [Điều khiển](vi-Controls) về mặc định. Đi tuyến **theo đoạn**; co giãn theo người chơi không đổi nghĩa tuyến. Smart Camera theo đoạn đầu trong khi bạn ở đầu tuyến được.

Thẻ Đi tuyến liệt kê **Tiến, Rẽ, Nâng, Dịch** và hướng **Đầu ra xem trước** từng đoạn. Sửa đoạn trước định hình lại phần sau. Tắt **Áp dụng sửa đoạn ngay** thì giá trị hiện vẫn chờ Áp dụng. Tùy chọn cấp, định tuyến và dòng/kiểu hỗ trợ là trực tiếp, có nhãn riêng.

![Bảng đoạn Đi tuyến, hướng xem trước và tùy chọn nối trực tiếp](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-segments.png)

## Quy tắc từng nhóm

- Băng giữ giới hạn dòng, nhịp, độ dốc gốc. Dùng thang riêng khi băng không leo được.
- Ống và đường ống siêu dẫn theo giới hạn định tuyến riêng, không có hướng vật phẩm như băng.
- Cong đường ray theo kiểu gốc; **tối đa 100 m áp cho toàn ray cong**, không chỉ khoảng thẳng hai đầu. Rút ngắn rẽ hoặc chia nhiều đoạn nếu cần. Đường riêng giữ chặn cuối riêng.
- Lộ Trình Phương Tiện có hướng. Nối đúng đầu trống và chiều đi. Muốn thử tuyến hoàn tất bằng xe, cấp kết nối trạm, nhiên liệu, điện, lịch gốc cần thiết; chỉ thấy đường không có nghĩa dịch vụ vận chuyển đang chạy.

## Xây hoặc hủy

Bắn để xác nhận tuyến mới. Thiếu vật liệu, đầu nối cũ hoặc đoạn sai quy tắc gốc ngăn xây; sửa xem trước rồi thử. Hủy hoặc cất súng bỏ tuyến chưa xây. Chuyển tác vụ cảnh báo nếu mất tuyến.

Đi tuyến xem trước cục bộ, xây được phía trò chơi có thẩm quyền kiểm tra trong nhiều người. Vật tuyến cũ vẫn là công trình Satisfactory thường. Xem [Tương thích và nhiều người chơi](vi-Compatibility-and-Multiplayer).

## Ví dụ xem trước vận chuyển

![Đường cong Đi tuyến đường ray và đoạn vào trên nền trống.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/rail-walking.png)

Đường cong Đi tuyến đường ray và đoạn vào trên nền trống.

![Góc cao bên hông tách đoạn Lộ Trình Phương Tiện thẳng khỏi phần tiếp cong.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vehicle-walking.png)

Góc cao bên hông tách đoạn Lộ Trình Phương Tiện thẳng khỏi phần tiếp cong.

---

_Cập nhật: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (bản nháp phát hành)_

---

<!-- localized-navigation -->

**Smart!**

[Trang chủ](vi-Home) · [Bắt đầu nhanh](vi-Quick-Start) · [Video và hướng dẫn](vi-Videos-and-Tutorials) · [Điều khiển](vi-Controls) · [Tay cầm và Steam Deck](vi-Controller-and-Steam-Deck) · [Bảng Smart và HUD](vi-Smart-Panel-and-HUD) · [Câu hỏi thường gặp](vi-FAQ) · [Thư viện tính năng](vi-Feature-Gallery) · [Thư viện công trình](vi-Buildable-Gallery)

**Tính năng**

[Hỗ trợ Smart](vi-Smart-Assistance) · [Co giãn lưới](vi-Grid-Scaling) · [Biến đổi](vi-Transforms) · [Tự động kết nối](vi-Auto-Connect) · [Tự động kết nối bằng thang máy băng chuyền](vi-Lift-Assisted-Auto-Connect) · [Lưới thang máy băng chuyền](vi-Conveyor-Lift-Grids) · [Máy Chiết Xuất Nước](vi-Water-Extractors) · [Bản Thiết Kế](vi-Blueprints) · [Mở rộng](vi-Extend) · [Smart Đi tuyến](vi-Smart-Walking) · [Smart Khôi phục](vi-Smart-Restore) · [Smart Nâng cấp](vi-Smart-Upgrade) · [Smart Tháo dỡ](vi-Smart-Dismantle) · [Smart Camera](vi-Smart-Camera) · [Tích hợp camera cho tác giả mod](vi-Smart-Camera-Integration)

**Tham khảo**

[Thuật ngữ](vi-Glossary) · [Công trình được hỗ trợ](vi-Supported-Buildings) · [Tham khảo cài đặt](vi-Settings-Reference) · [Tương thích và nhiều người chơi](vi-Compatibility-and-Multiplayer) · [Câu hỏi thường gặp](vi-FAQ) · [Lịch sử và ghi công](vi-History-and-Credits) · [Ủng hộ phát triển](vi-Support-Development) · [Khắc phục sự cố](vi-Troubleshooting) · [Danh sách chụp ảnh](vi-Screenshot-Checklist)
