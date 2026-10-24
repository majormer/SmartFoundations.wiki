[English](Grid-Scaling) · [Deutsch](de-Grid-Scaling) · [Español](es-Grid-Scaling) · [Français](fr-Grid-Scaling) · [Italiano](it-Grid-Scaling) · [日本語](ja-Grid-Scaling) · [한국어](ko-Grid-Scaling) · [Polski](pl-Grid-Scaling) · [Português (Brasil)](pt-BR-Grid-Scaling) · [Русский](ru-Grid-Scaling) · [Türkçe](tr-Grid-Scaling) · [简体中文](zh-Hans-Grid-Scaling) · [繁體中文](zh-Hant-Grid-Scaling) · [Български](bg-Grid-Scaling) · [Magyar](hu-Grid-Scaling) · [Norsk](no-Grid-Scaling) · [Українська](uk-Grid-Scaling) · [Tiếng Việt](vi-Grid-Scaling) · [العربية](ar-Grid-Scaling) · [فارسی](fa-Grid-Scaling) · [ไทย](th-Grid-Scaling)

> Ảnh chụp màn hình dùng chung hiển thị giao diện tiếng Anh.

# Co giãn lưới

Co giãn lưới là tính năng chính Smart!, biến một xem trước súng xây thành nhiều công trình.

Dùng cho:

- Nền lớn.
- Hàng máy.
- Tường kho.
- Tường, dốc, rào và công trình đơn giản lặp lại.

![Số lượng lưới và xem trước nền tương ứng](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Cách dùng

1. Trang bị công trình.
2. Ngắm vị trí đặt công trình đầu tiên.
3. Tăng X, Y hoặc Z đến khi bố cục xem trước như ý.
4. Nhấp một lần xây toàn lưới.

Smart! hiện đầy đủ xem trước trước khi xác nhận. Mỗi công trình sao chép đều tốn vật liệu.

## Điều khiển Bảng, con lăn và bàn phím

- **Bảng:** mở **K → Nhân bản**, nhập số **Lưới** X/Y/Z và dùng nút hướng từng trục. Nhấn **Áp dụng** nếu tắt sửa đặt tức thì.
- **Con lăn:** giữ `X` cho X, `Z` cho Y hoặc `X + Z` cho Z rồi cuộn.
- **Bàn số:** dùng `8/5` cho X, `6/4` cho Y và `9/3` cho Z.

HUD báo lưới và mục chỉnh hiện hành. Theo người chơi đổi cách chọn hướng của điều khiển thế giới; Bảng giữ X/Y/Z lưới. Xem [Điều khiển](vi-Controls) và [Biến đổi](vi-Transforms).

## Hiểu X, Y và Z

| Trục | Nói đơn giản |
|------|-------------------|
| X | Trước/sau từ công trình đầu |
| Y | Trái/phải từ công trình đầu |
| Z | Tầng lên/xuống |

Hướng chính xác theo góc xoay công trình. Xoay ảnh ba chiều thì lưới xoay theo.

## Giá trị âm

Dùng nút hướng +/− từng trục trong Bảng hoặc điều khiển hướng tương ứng để mở rộng lưới ngược lại. Hữu ích khi điểm đầu ở phía xa bố cục và muốn lưới về phía bạn.

Xem [Lưới thang máy băng chuyền](vi-Conveyor-Lift-Grids) về quy trình đặt thang đầy đủ.

## Hình đã chọn và trục đặc biệt

Thang Máy Băng Chuyền Mk.1–Mk.6 lặp được sau khi chọn đầu đầu tiên, độ cao và hướng trên. Bản sao giữ hình dạng, chiều chạy và cần chỗ gắn gốc phù hợp riêng. Trụ gốc dùng độ nghiêng hợp lệ cho bản sao và khoảng cách. Giá đỡ tường ống/đường ống siêu dẫn theo góc cha, kể cả tuyến đứng. Mũi tên và điều khiển theo người chơi dùng cùng hệ trục; Bảng giữ X/Y/Z.

Thanh giữ chiều dài và chế độ chọn, thang giữ khoảng đoạn gốc, Bệ Nhảy giữ góc phóng. Lưới biển có giá đỡ **Tự động / Không**; dùng đẩy nhẹ thường để đặt. Quy tắc lắp và quyền đặt gốc vẫn áp dụng.

## Lưới lớn

Smart! được thiết kế co giãn lớn. Xem trước lớn dùng biểu diễn nhẹ khi hỗ trợ; tăng lưới chỉ thêm phần mới, phần đã đặt giữ nguyên thay vì vẽ lại toàn bộ. Nhảy thẳng tới lưới rất lớn sẽ điền dần trong chốc lát, không đóng băng để hiện tất cả một lúc. (Lưới cực lớn vẫn bị giới hạn bởi khả năng chứa đồng thời của bộ máy trò chơi; Smart! cảnh báo khi gần giới hạn. Nếu một lần đặt quá lớn, Smart! báo “Vị trí quá lớn” thay vì lỗi im lặng. Xem trước giữ nguyên: giảm một hai bước, đặt rồi tiếp tục lưới từ đó.)

## Công trình hỗ trợ

Smart! tốt nhất với công trình tiêu chuẩn có kích thước biết trước và hành vi đặt bình thường. Một số ảnh ba chiều đặc biệt phức tạp hơn, cần hỗ trợ Smart! riêng.

Công trình dạng cột cũng co giãn — Cột Băng Chuyền, Hỗ Trợ Ống Dẫn, Hỗ Trợ Tường Ống Dẫn — Smart! giữ độ cao (và góc đỉnh giá đỡ ống) suốt hàng. Khi co giãn giá đỡ, Smart! cũng có thể xây tuyến băng chuyền/ống giữa chúng; xem [Tự động kết nối](vi-Auto-Connect).

Ổ Cắm Tường một/hai mặt Mk.1–Mk.3 hỗ trợ lưới, khoảng mặc định 1 m. Xem trước điện tôn trọng dung lượng từng mặt.

Nếu công trình co giãn sai, thử nhỏ trước và báo tên công trình trong vấn đề.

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
