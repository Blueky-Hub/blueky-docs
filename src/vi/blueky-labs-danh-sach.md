---
title: Danh sách thử nghiệm và các cách xem trong Labs
nav_title: Danh sách thử nghiệm
description: Màn Blueky Labs liệt kê mọi thử nghiệm, chọn cách xem Đang làm, Chờ gộp, Đã gộp, Đã ẩn, Báo cáo hay Thùng rác, kèm trạng thái và các nút Sửa, Tắt, Bật, Ẩn, Xoá.
---

Màn **Thử nghiệm** của Blueky Labs là một bảng: mỗi dòng một thử nghiệm. Bạn thấy ngay thử nghiệm nào đang chạy, cái nào đang chờ gộp và cái nào đã xong.

## Đầu trang và thanh công cụ

Đầu trang Labs có ba tab: **Thử nghiệm**, **Yêu cầu** (kèm số yêu cầu đang mở) và **Cài đặt**. Hai nút ngang hàng **Thử nghiệm mới** và **Yêu cầu mới** mở thẳng form trong hộp nổi.

| Mục | Làm gì |
|---|---|
| **Thử nghiệm mới** | Mở form tạo thử nghiệm ([hướng dẫn](blueky-labs-thu-nghiem-moi)) |
| **Yêu cầu mới** | Mở form gửi yêu cầu ([hướng dẫn](blueky-labs-yeu-cau)) |
| Tab **Yêu cầu** | Mở trang [Yêu cầu](blueky-labs-yeu-cau) |
| Tab **Cài đặt** | Đặt người gộp, nút Copy cho LLM và site chủ gom yêu cầu ([chi tiết](blueky-labs-gop-vao-addon)) |
| **Lọc theo addon** | Chỉ hiện khi có thử nghiệm của hơn một addon: chọn addon rồi bấm **Lọc** |
| **Xem** | Ô chọn các cách xem danh sách, xem bên dưới |
| **Copy cho LLM** | Chỉ dành cho người gộp, và chỉ hiện khi bật ở tab **Cài đặt**: copy mọi thử nghiệm chưa gộp trong danh sách để dán vào LLM |

## Các cách xem

Ô chọn **Xem** thay cho dãy tab cũ:

- **Đang làm**: thử nghiệm bạn đang thử, chưa gửi gộp.
- **Chờ gộp (n)**: đã gửi gộp, đang chờ người gộp. Ở đây ô tích có nghĩa là **Đã gộp**.
- **Đã gộp (n)**: đã đưa vào addon. Cột đầu là **Ngày gộp**.
- **Đã ẩn (n)**: chỉ hiện khi có thử nghiệm đã ẩn.
- **Báo cáo**: số liệu tổng hợp, xem [Báo cáo Labs](blueky-labs-bao-cao).
- **Thùng rác (n)**: thử nghiệm đã xoá, khôi phục được trong 30 ngày.

## Các cột và nhãn

Mỗi dòng có tên thử nghiệm (bấm để mở [trang chi tiết](blueky-labs-chi-tiet)), dòng phụ **addon · loại mã · #số**, ô **Trạng thái**, cột **Thay đổi gần nhất** (mô tả và thời gian) và các nút.

Ô trạng thái dùng các nhãn sau:

| Nhãn | Nghĩa |
|---|---|
| **Bật** / **Tắt** | Mã đang chạy hay đã dừng |
| **Đã cất** | Thử nghiệm đã được cất đi; dòng này không có nút Tắt, Bật, Xoá |
| **Chưa gửi** | Chưa gửi gộp |
| **Chờ gộp** | Đã gửi, người gộp chưa xem |
| **Đã xem** | Người gộp đã mở trang thử nghiệm |
| **Cần sửa** | Người gộp trả lại kèm lý do; sửa rồi bấm **Gửi lại** |
| **Đã gộp** | Đã đưa vào addon, mã thử nghiệm đã tắt |
| **Hết hạn đo** | Đã quá ngày **Đo đến ngày** ([đo kết quả](blueky-labs-do-ket-qua)) |

Thử nghiệm tự tắt khi gặp lỗi nặng sẽ ghi **Tự tạm dừng vì lỗi** kèm nội dung lỗi ở trang chi tiết.

## Các nút trên mỗi dòng

- **Sửa**: mở form sửa mã trong hộp nổi.
- **Gửi gộp** hoặc **Gửi lại**: gửi cho người gộp. Có thể tích nhiều dòng rồi bấm **Gửi gộp (n)** ở thanh dưới; trước khi gửi hộp **Ghi chú cho người gộp** hiện ra.
- **Tắt** / **Bật**: dừng hoặc chạy lại mã. Bật có hỏi xác nhận vì mã chạy cho mọi người.
- **Ẩn**: giấu thử nghiệm khỏi danh sách (ví dụ mã không phải thử nghiệm, từ plugin khác). Mã vẫn chạy bình thường; xem lại ở cách xem **Đã ẩn**.
- **Xoá**: mã dừng ngay; snippet bị xoá khỏi FluentSnippets và lịch sử Labs nằm trong thùng rác 30 ngày, khôi phục ở cách xem **Thùng rác**.

Chưa có thử nghiệm nào thì màn hiện **Chưa có thử nghiệm nào** kèm nút **Thử nghiệm mới**. Thử nghiệm của một addon đích "riêng site" không hiện ở Labs vì không có gì để gộp.

Tiếp theo: [mở một thử nghiệm để xem thử và sửa](blueky-labs-chi-tiet).
