---
title: Gửi gộp thử nghiệm vào addon
nav_title: Gộp vào addon
description: Khi một thử nghiệm có hiệu quả, bấm Gửi gộp để người gộp đưa mã vào addon; theo dõi Chờ gộp, Cần sửa, Đã gộp và dùng Copy cho LLM.
---

Mã thử nghiệm chỉ là chỗ tạm. Khi nó có hiệu quả, bạn gửi cho **người gộp** để đưa mã vào đúng addon, nhờ vậy tính năng nằm lại trong plugin và còn nguyên khi bạn bỏ thử nghiệm.

## Cách dùng

::: steps
@step Đặt người gộp (một lần)
Mở tab **Cài đặt** của Labs, mục **Người gộp**: điền **Tên** (hiện trên nút Gửi) và **Email nhận báo** (nhiều email thì ngăn bằng dấu phẩy), rồi bấm **Lưu**. Để trống email thì mọi quản trị viên cấp cao khác người gửi đều nhận.

@step Để thử nghiệm ở trạng thái Bật rồi bấm Gửi gộp
Bấm **Gửi gộp** ở dòng đó, hoặc tích nhiều dòng rồi bấm **Gửi gộp (n)** ở thanh dưới.

@step Điền hộp ghi chú
Tích ít nhất một nơi ở **Đã thử ở (bắt buộc)**: **máy tính**, **điện thoại**, **khách chưa đăng nhập**, **thành viên**. Thêm **Ghi chú cho người gộp** nếu cần rồi bấm **Gửi**.

@step Theo dõi
Thử nghiệm sang cách xem **Chờ gộp**. Khi người gộp mở trang, nhãn đổi thành **Đã xem**.
:::

## Các trạng thái bàn giao

| Nhãn | Nghĩa | Bạn làm gì |
|---|---|---|
| **Chưa gửi** | Chưa gửi gộp | Bấm **Gửi gộp** khi xong |
| **Chờ gộp** | Đã gửi, chờ người gộp | Chờ; sửa thêm thì bấm **Gửi lại** để người gộp có bản mới |
| **Đã xem** | Người gộp đã mở | Chờ |
| **Cần sửa** | Người gộp trả lại kèm lý do một dòng | Sửa, rồi bấm **Gửi lại** |
| **Đã gộp** | Mã đã vào addon, mã thử nghiệm đã tắt | Không cần làm gì |

Mỗi lần gửi, trả lại hoặc gộp đều gửi một email (nhiều thử nghiệm cùng lúc gom thành một thư). Email có tiêu đề bắt đầu bằng **[Blueky Labs]**.

## Dành cho người gộp

- Mở trang chi tiết thử nghiệm: Labs ghi **Đã xem** và hiện nút **Cần sửa**. Nhập **Cần sửa gì (một dòng)** rồi bấm **Gửi lại người làm**; người gửi nhận email kèm lý do.
- **Copy cho LLM** (ở thanh công cụ của danh sách, khi bật ở tab **Cài đặt** → **Copy cho LLM**, hoặc ở từng thử nghiệm) copy mã, thay đổi, ghi chú, kết quả đo và những chỗ cần sửa dưới dạng văn bản để dán cho LLM gộp vào addon. Bản **Đầy đủ** thêm diff và câu lệnh của từng bản.
- Khi addon được cập nhật lên bản có mã đó, site tự đánh dấu thử nghiệm **Đã gộp**, tắt mã thử nghiệm và báo người gửi.
- Cập nhật rồi mà chưa tự đánh dấu: ở cách xem **Chờ gộp** tích các dòng và bấm **Đã gộp (n)**, hoặc ở trang chi tiết bấm **Đã gộp**, nhập addon và phiên bản, rồi **Tắt và đánh dấu đã gộp**.

::: note Thử nghiệm riêng site
Thử nghiệm có addon đích là "riêng site" không gộp vào plugin và không hiện ở Labs. Thử nghiệm đã gộp rồi thì không gửi lại được.
:::

Trước khi gửi, mở khung **Khi gộp** ở [trang chi tiết](blueky-labs-chi-tiet) để sửa các chỗ máy đã đánh dấu. Muốn nhờ người gộp một việc không phải thử nghiệm, dùng [Yêu cầu](blueky-labs-yeu-cau).
