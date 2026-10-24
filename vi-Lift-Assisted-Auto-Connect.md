[English](Lift-Assisted-Auto-Connect) · [Deutsch](de-Lift-Assisted-Auto-Connect) · [Español](es-Lift-Assisted-Auto-Connect) · [Français](fr-Lift-Assisted-Auto-Connect) · [Italiano](it-Lift-Assisted-Auto-Connect) · [日本語](ja-Lift-Assisted-Auto-Connect) · [한국어](ko-Lift-Assisted-Auto-Connect) · [Polski](pl-Lift-Assisted-Auto-Connect) · [Português (Brasil)](pt-BR-Lift-Assisted-Auto-Connect) · [Русский](ru-Lift-Assisted-Auto-Connect) · [Türkçe](tr-Lift-Assisted-Auto-Connect) · [简体中文](zh-Hans-Lift-Assisted-Auto-Connect) · [繁體中文](zh-Hant-Lift-Assisted-Auto-Connect) · [Български](bg-Lift-Assisted-Auto-Connect) · [Magyar](hu-Lift-Assisted-Auto-Connect) · [Norsk](no-Lift-Assisted-Auto-Connect) · [Українська](uk-Lift-Assisted-Auto-Connect) · [Tiếng Việt](vi-Lift-Assisted-Auto-Connect) · [العربية](ar-Lift-Assisted-Auto-Connect) · [فارسی](fa-Lift-Assisted-Auto-Connect) · [ไทย](th-Lift-Assisted-Auto-Connect)

> Ảnh chụp màn hình dùng chung hiển thị giao diện tiếng Anh.

# Tự động kết nối bằng thang máy băng chuyền

Dùng thang máy khi bộ chia/kết hợp ở cao hoặc thấp hơn cổng máy. Smart xử lý chênh cao bằng thang máy, giữ băng chuyền nối máy ngang.

| Tùy chọn kết nối nhà máy | Kết quả |
|---|---|
| **Chỉ Băng Chuyền** | Định tuyến thường, mặc định |
| **Thang Máy Băng Chuyền Tại Chia/Kết Hợp** | Thang cạnh bộ chia/kết hợp, băng ngang tới máy |
| **Thang Máy Băng Chuyền tại Tòa nhà** | Thang cạnh công trình, băng ngang từ bộ phân phối |

## Ví dụ: hàng đầu vào Máy Sản Xuất

1. Đặt hàng Máy Sản Xuất, chọn bộ chia tương thích.
2. Mở **K → Nhân bản**, bật Tự động kết nối băng chuyền.
3. Trong **Kết nối nhà máy**, chọn vị trí thang máy.
4. Dùng số lưới, khoảng cách, lệch và co giãn Z bố trí bộ phân phối ở độ cao, khoảng cách mong muốn.
5. Kiểm tra từng thang, băng ngang, mũi tên dòng và tổng vật liệu trước xây.

Các lựa chọn cũng áp dụng cho bố cục bộ kết hợp/đầu ra phù hợp. Quy tắc chọn cổng vẫn quyết định cổng hợp lệ; chọn vị trí thang không yêu cầu nối mọi cổng máy gần đó.

Đầu gắn trực tiếp gốc phù hợp bỏ băng không cần và chi phí đó. Trường hợp khác trả vật liệu băng chuyền, thang mới. Mở khóa, quy tắc gắn, hình dạng gốc và tài nguyên vẫn áp dụng. Tuyến không xây an toàn được không cho phép bỏ luật.

Mặc định chung trong Tự động kết nối băng chuyền; tùy chọn lần xây hiện tại cập nhật trực tiếp trong Bảng. Xem [Tự động kết nối](vi-Auto-Connect), [Tham khảo cài đặt](vi-Settings-Reference), [Lưới thang máy băng chuyền](vi-Conveyor-Lift-Grids).

## Điều khiển và phản hồi

Vị trí thang là lựa chọn Bảng/cài đặt mod, không phải chế độ con lăn. Dùng **K → Nhân bản → Kết nối nhà máy** cho xem trước hiện tại, hoặc mục tự nối băng trong mod cho mặc định. Xếp lưới phân phối qua Bảng hoặc điều khiển [co giãn](vi-Grid-Scaling) và [biến đổi](vi-Transforms) con lăn/bàn số. `U` mở cài đặt nối trên bộ phân phối tương thích.

HUD báo lưới và biến đổi; xem trước thế giới phải hiện băng, thang và mũi tên dự kiến. Tổng chi phí hiện trước xây. Đừng suy ra tuyến thang hợp lệ chỉ từ ảnh bộ chia lơ lửng.

## So sánh vị trí thang nâng

Hai ảnh nhìn ngang có cùng góc chụp cho thấy cùng hai Máy Gia Công và lưới bộ chia đặt cao. Phần màu lục lam là kết nối dự kiến; máy đã được xây.

![Thang nâng tại công trình: thang nâng dọc cạnh đầu vào Máy Gia Công, với băng chuyền ngang từ bộ chia đặt cao.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

**Thang nâng tại công trình:** thang nâng nằm cạnh đầu vào của Máy Gia Công. Băng chuyền ngang chạy từ các bộ chia trên cao đến đỉnh thang nâng.

![Thang nâng tại bộ phân phối: thang nâng dọc dưới bộ chia, với băng chuyền ngang thấp hơn hướng đến đầu vào Máy Gia Công.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-distributor-side.png)

**Thang nâng tại bộ phân phối:** thang nâng nằm dưới các bộ chia. Các kết nối ngang đến máy chạy ở độ cao đầu vào thấp hơn. Đây là bản xem trước chưa xây; hãy kiểm tra tổng vật liệu cần dùng trước khi xây.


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
