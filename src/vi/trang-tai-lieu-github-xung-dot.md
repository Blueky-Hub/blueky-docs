---
title: Xung đột và việc xoá khi đồng bộ GitHub
nav_title: Xung đột khi đồng bộ
description: Hiểu bên nào thắng khi cả site và GitHub cùng sửa một bài, xử lý khung Cần bạn xử lý, bản nháp được giữ và cách xoá tệp hoặc bài an toàn.
---

Đồng bộ không bao giờ xoá vĩnh viễn thứ gì. Khi cả site và GitHub cùng sửa một bài, hoặc một bên xoá, bạn quyết định bằng các cài đặt dưới đây và khung **Cần bạn xử lý** ở trang **Cài đặt Docs**.

## Khi hai bên cùng sửa

Cài đặt **Khi hai bên cùng sửa** áp dụng cho bài sửa ở cả hai phía từ lần đồng bộ trước, và cho vị trí của bài trong cây.

| Lựa chọn | Kết quả |
|---|---|
| **GitHub** (mặc định, hợp với AI agent) | Dùng bản ở kho; bản trên site giữ thành bài nháp “(bản trên site …)” cạnh bài để so |
| **Site** | Bản trên site ghi đè tệp ở GitHub; lịch sử git vẫn giữ tệp cũ |
| **Hỏi tôi** | Không bên nào bị ghi đè; bài nằm trong danh sách để bạn quyết |

Giá trị `conflict` trong `docs.config.json` được ưu tiên hơn cài đặt này. Với vị trí trong cây, mỗi bài được so với cây mà hai bên đồng ý lần trước: bên không đổi sẽ nhường, nên kéo một bài ở WordPress không bị một commit không liên quan hoàn lại.

Đang sửa một bài đã đồng bộ, bạn thấy dải thông báo “Bài này được đồng bộ với GitHub (src/….md)” kèm điều gì xảy ra nếu tệp ở GitHub cũng đổi.

## Khung Cần bạn xử lý

Khung này chỉ hiện khi có việc. Nút **Đồng bộ GitHub…** ở màn cấu trúc kèm số việc đang chờ.

| Mục | Nghĩa và cách xử lý |
|---|---|
| **Lần đồng bộ gần nhất chưa xong** | Đọc thông báo lỗi ghi kèm, sửa nguyên nhân rồi bấm **Đồng bộ ngay** |
| **%d bài bị sửa ở cả hai phía** | Chưa có gì bị ghi đè; chọn bên thắng rồi đồng bộ lại, hoặc mở bài, gộp tay và đồng bộ |
| **%d bài bị dời khác nhau ở cả hai phía** | Giữ vị trí trên site; với “GitHub” vị trí ở kho áp dụng ở lần sau |
| **%d bản trên site được giữ thành nháp** | Bài đã bị GitHub ghi đè; so sánh, chép phần cần giữ vào bài chính hoặc vào kho, rồi xoá bản nháp |
| **Đã mất khỏi GitHub, còn ở site** | Chọn bài rồi bấm **Chuyển vào thùng rác** (khôi phục được) |
| **Đã xoá ở site, tệp còn ở GitHub** | Chọn bài rồi bấm **Xoá tệp ở GitHub** (một commit, cần token; lịch sử git vẫn giữ) |

## Khi tệp bị xoá ở kho

Cài đặt **Tệp xoá ở GitHub**:

- **Hỏi tôi (nút)**: bài giữ lại và hiện trong khung ở trên.
- **Chuyển bài vào thùng rác**: bài vào thùng rác WordPress (khôi phục được). Bài đã sửa ở site sau lần đồng bộ trước được giữ. Không bài nào bị chuyển khi hơn 20% số bài (tối thiểu 3) biến mất cùng lúc, ví dụ do nhầm nhánh hay kho trống.

::: caution Xoá hẳn bài ở WordPress
Xoá hẳn một bài khỏi thùng rác khi tệp của nó còn trong kho sẽ không tạo lại bài từ tệp chưa đổi, và bài đó hiện ở danh sách **Xoá tệp ở GitHub**. Nếu GitHub thắng và tệp đổi sau lúc xoá, bài được tạo lại. An toàn nhất là chuyển vào thùng rác thay vì xoá hẳn.
:::

## Đọc kết quả sau khi chạy

Sau **Xem trước** hay **Đồng bộ ngay**, đầu trang hiện **Xem trước (chưa ghi gì):** hoặc **Đã đồng bộ:**, theo từng chiều **Từ GitHub** và **Lên GitHub**. Trạng thái có thể là **Xong**, **Xong một phần**, **Không có thay đổi**, **Đã đẩy lên** hoặc **Không có gì để làm**. Các nhóm kèm số bài: **Mới**, **Đã cập nhật**, **Đã đổi tên**, **Đã vào thùng rác**, **Bản trên site giữ thành nháp**, **Tệp**, **Ảnh**, **Xung đột**, **Lưu ý**.

## Lỗi thường gặp

Mỗi lỗi nói rõ chuyện gì xảy ra và việc cần làm tiếp. Các nhóm chính: tên kho hoặc nhánh sai, kho không có gói ZIP, GitHub từ chối hay trả mã lỗi, gói tải về không mở được, `docs.config.json` sai JSON, thiếu plugin Blueky, chưa nhập kho hoặc token, kho quá lớn, và đang có một lần đồng bộ khác chạy (đợi rồi thử lại).

## Tiếp theo

Quay lại [Thiết lập đồng bộ GitHub](trang-tai-lieu-github-cai-dat) để chỉnh cài đặt, hoặc xem [Soạn một tài liệu](trang-tai-lieu-soan-bai) nếu muốn gộp tay hai bản.
