[English](Smart-Restore) · [Deutsch](de-Smart-Restore) · [Español](es-Smart-Restore) · [Français](fr-Smart-Restore) · [Italiano](it-Smart-Restore) · [日本語](ja-Smart-Restore) · [한국어](ko-Smart-Restore) · [Polski](pl-Smart-Restore) · [Português (Brasil)](pt-BR-Smart-Restore) · [Русский](ru-Smart-Restore) · [Türkçe](tr-Smart-Restore) · [简体中文](zh-Hans-Smart-Restore) · [繁體中文](zh-Hant-Smart-Restore) · [Български](bg-Smart-Restore) · [Magyar](hu-Smart-Restore) · [Norsk](no-Smart-Restore) · [Українська](uk-Smart-Restore) · [Tiếng Việt](vi-Smart-Restore) · [العربية](ar-Smart-Restore) · [فارسی](fa-Smart-Restore) · [ไทย](th-Smart-Restore)

> Ảnh chụp màn hình dùng chung hiển thị giao diện tiếng Anh.

# Smart Khôi phục

Smart Khôi phục lưu công việc Smart! để dùng lại, chia sẻ hoặc in lại toàn mô-đun máy theo cùng cách. Mở **K → Khôi phục** trong [Bảng Smart](vi-Smart-Panel-and-HUD) chung. Hai thẻ con là **Mẫu lưới** và **Mô-đun**.

Nó trả lời câu “Tôi mất rất lâu chỉnh bố cục này — làm sao lấy lại?”

![Tác vụ Khôi phục với thẻ Mẫu lưới và Mô-đun](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/restore.png)

## Mẫu lưới

Mẫu lưới lưu mọi thứ đặt trong Bảng Smart thành mẫu có tên, tải lại bằng một nhấp:

- Cỡ lưới (X, Y, Z).
- Khoảng cách, Bậc, Lệch, Xoay.
- Công trình và công thức sản xuất chọn.
- Cài đặt Tự động kết nối.

Dùng thẻ Mẫu lưới để:

- **Lưu từ Bảng** — đặt tên thiết lập Bảng hiện tại và lưu mẫu.
- **Tải vào Bảng** — tải mẫu để chỉnh trước xây hoặc áp dụng nguyên trạng.
- **Xuất mã / Nhập mã** — chia sẻ mẫu bằng mã hoặc tải mã người khác gửi.

Mỗi mẫu hiện tóm tắt dễ hiểu (công trình, lưới, biến đổi, công thức) để phân biệt ngay.

## Mô-đun

Mô-đun thu toàn **hệ góp Mở rộng**: cụm nối công trình với băng, ống, thang máy, bộ phân phối và điện, có thể đặt lặp.

- Sau khi bạn xem trước hoặc xây dựng một [Mở rộng](vi-Extend) Smart, nó sẽ nằm trong **bảng tạm Mở rộng** ở đầu tab. **Lưu thành Module** biến bố cục đã chụp đó thành một Module có tên, có thể tái sử dụng.
- **Tải Module** cho một Module đã lưu để xây dựng lại bố cục đó: súng xây dựng có thể tự động mở công trình nguồn của nó và hiển thị bản xem trước trực tiếp mà bạn có thể **đóng dấu** (bắn để đặt, lặp đi lặp lại) và **cuộn để thay đổi tỷ lệ** ngay lập tức.
- Vì một Module được khôi phục không bị khóa vào một phía theo cách mà một Mở rộng Tỷ lệ mới bị khóa, bạn có thể **thay đổi tỷ lệ của chuỗi theo cả hai hướng** dọc theo trục của nó trước khi đặt — cuộn theo một hướng để mở rộng theo hướng đó, cuộn theo hướng kia để mở rộng theo hướng kia.
- **Xuất Mã / Nhập Mã** chia sẻ các Module theo cách giống như các cài đặt sẵn (presets).

Mỗi mô-đun tóm tắt số băng, ống, bộ phân phối… để biết nó dựng lại gì.

![Thẻ Mô-đun hiển thị bố trí Máy Gia Công đã chụp và mục lưu tương ứng bên cạnh các công trình nguồn.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/saved-modules-constructor.png)

Thẻ Mô-đun hiển thị bố trí Máy Gia Công đã chụp và mục lưu tương ứng bên cạnh các công trình nguồn.

## Tầng và mô-đun đã lưu

Dùng **Lưới Z** lặp mô-đun trên tầng thêm, **Khoảng cách Z** chỉnh khoảng tầng. Mỗi tầng dựng lại máy và hạ tầng đã thu với vật liệu bình thường.

Lưu sau Mở rộng có co giãn thu **một mô-đun đầy đủ** để lặp trong Khôi phục. Nếu mô-đun cũ dư cột/dây hoặc không nhận diện đầu dây, thu lại từ bố cục hoạt động. Bố cục đã lưu không tự viết lại.

Lỗ ống sàn giữ chỗ gắn trên/dưới đã thu đúng tầng. Dây giữ mặt ổ cắm và cổng trống. Dây quá tầm trò chơi làm xem trước Khôi phục không hợp lệ; giảm khoảng cách hoặc chỉnh bố cục trước xây. Bố cục nguồn hoặc báo giá thay đổi cũng có thể cần chọn nguồn lại.

Mô-đun Máy Chiết Xuất Nước giữ ngang, kiểm độ sâu và địa hình từng bản con. Giá đỡ tuyến giữ vị trí đã thu. Khôi phục không cho phép sao chép tùy ý nhà máy mod khác.

**Tải vào Bảng** tải số đặt có thể sửa, không xây lưới. **Tải Mô-đun** chuẩn bị bố cục đã thu để đặt. Đọc tóm tắt mục chọn và vật liệu trước xây.

## Điều khiển Bảng và thế giới

Dùng **K → Khôi phục** lưu, chọn, tải, nhập, xuất bố cục. Sau tải, dùng Bảng Co giãn hoặc con lăn/bàn số chỉnh vị trí; HUD báo lưới kết quả và mục chỉnh. Bắn súng để xây theo chi phí hiện.

Để duyệt khôi phục mới áp dụng mà không mở Bảng, giữ `U`, nhấn `Num 9` tới mẫu gần tiếp theo hoặc `Num 3` lùi. Xem [Điều khiển](vi-Controls).

## Chia sẻ an toàn cho tiến trình

Mẫu và mô-đun chia sẻ được kiểm tra mở khóa trước khi nhập/áp dụng. Nếu cần công trình, công thức, cấp băng/ống, thang, bộ chia/kết hợp, điện hoặc phần chưa mở, Smart! từ chối thay vì cho xây thứ không đặt tay được.

Nhờ vậy thiết lập chia sẻ đúng luật: nhập không bỏ qua tiến trình.

## Nội dung băng chuyền và sự hoàn tất

Các Module đã lưu mô tả việc xây dựng và các cài đặt; chúng không nhân bản hàng hóa đang hoạt động trên băng chuyền. Hãy xem xét toàn bộ báo giá vật liệu trước khi đặt. Nếu một thao tác báo cáo thao tác chưa hoàn tất, hãy kiểm tra những gì đã được đặt trước khi thử lại; việc hủy bỏ không hứa hẹn sẽ hoàn tác việc xây dựng đã thực hiện.

## Xem thêm

- [Mở rộng](vi-Extend) — tính năng có hệ góp được thẻ Mô-đun thu.
- [Bảng Smart và HUD](vi-Smart-Panel-and-HUD) — nơi có thẻ Khôi phục.
- [Co giãn lưới](vi-Grid-Scaling) và [Biến đổi](vi-Transforms) — nội dung Mẫu lưới lưu.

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
