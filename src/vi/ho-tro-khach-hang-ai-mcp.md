---
title: Quản lý phiếu hỗ trợ bằng trợ lý AI qua MCP
nav_title: Trợ lý AI qua MCP
description: Năm ability MCP cho phép trợ lý AI đọc cài đặt hỗ trợ, liệt kê và đọc phiếu, soạn trả lời, ghi chú nội bộ và cập nhật phiếu.
---

Khi site đã kết nối với trợ lý AI qua MCP (kết nối AI của Blueky), addon Blueky Support đăng ký thêm năm ability để trợ lý đọc và xử lý phiếu thay bạn. Cách kết nối nằm ở trang [Cài đặt](cai-dat).

## Năm ability

| Tên ability | Làm gì | Ai dùng được |
|:---|:---|:---|
| **Get Support Settings** | Đọc cài đặt hỗ trợ: phòng ban và nhân viên, quản trị viên mặc định, ai được mở phiếu, số ngày tự hoàn thành, quy tắc tệp đính kèm, email nào đang bật, địa chỉ cổng hỗ trợ | Quản trị viên |
| **List Support Tickets** | Liệt kê phiếu, mới cập nhật trước | Nhân viên hỗ trợ |
| **Get Support Ticket** | Đọc một phiếu theo ID hoặc mã phiếu, kèm mọi tin nhắn, tên tệp đính kèm và lịch sử | Nhân viên hỗ trợ |
| **Reply to Support Ticket** | Thêm trả lời với tư cách người đang kết nối | Nhân viên hỗ trợ |
| **Update Support Ticket** | Đổi trạng thái, ưu tiên, phòng ban, người phụ trách | Nhân viên hỗ trợ |

Tên và mô tả của ability viết bằng tiếng Anh để mô hình AI hiểu, không có bản tiếng Việt.

## Tham số hay dùng

- **List Support Tickets** lọc theo `status`, `waiting` (phiếu cần nhân viên trả lời: Mới và Khách hàng đã trả lời), `active` (mọi phiếu chưa hoàn thành), `department`, `priority`, `assignee`, `customer`, `search` (mã phiếu, email hoặc chữ trong chủ đề), `page` và `per_page` (tối đa 100).
- **Reply to Support Ticket** có `message` (bắt buộc), `internal` và `status`. Với `internal` là false, khách hàng thấy trả lời và nhận email; mặc định phiếu thành **Đã trả lời** trừ khi bạn chọn `in_progress`, `on_hold` hoặc `closed`. Với `internal` là true, chỉ là ghi chú nội bộ, không gửi email.
- **Update Support Ticket** nhận `status`, `priority`, `department` và `assignee` (ID người dùng; 0 là tự giao theo phòng ban). Khi đổi `department` mà không nêu `assignee`, phiếu tự giao lại trong phòng ban mới.

::: caution Duyệt trước khi gửi
Mô tả của ability dặn trợ lý soạn trả lời cho chủ site duyệt trước khi gửi, trừ khi bạn bảo gửi luôn. Trả lời gửi đi sẽ tới khách hàng thật qua email, nên hãy xem lại.
:::

Phiếu không tìm thấy thì ability trả lỗi "Ticket not found".

## Bước tiếp theo

Hiểu các giá trị trạng thái ở [trạng thái và mức ưu tiên](ho-tro-khach-hang-trang-thai-uu-tien), hoặc làm tay các thao tác tương tự ở [xử lý phiếu hỗ trợ](ho-tro-khach-hang-xu-ly-phieu).
