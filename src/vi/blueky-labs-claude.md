---
title: Dùng Claude với Blueky Labs
nav_title: Dùng Claude với Labs
description: Dùng câu lệnh mẫu trong Labs để nhờ Claude viết, sửa, tắt thử nghiệm và xem các ability MCP mà Claude dùng để làm việc với Labs.
---

Bạn không cần tự viết mã: nhờ Claude làm thử nghiệm cho bạn, rồi bạn xem và đo. Labs có sẵn câu lệnh mẫu và một bộ ability MCP để Claude đọc, tạo và sửa thử nghiệm.

## Cách dùng

::: steps
@step Mở hướng dẫn
Ở màn Labs, bấm **Xem hướng dẫn** (khung hướng dẫn của Blueky). Cuối khung có bài **Câu lệnh mẫu cho Claude**.

@step Copy một mẫu
Bấm **Copy** cạnh mẫu phù hợp, điền các chỗ trong `[ngoặc vuông]` (đổi gì, trang nào, tên thử nghiệm).

@step Gửi cho Claude
Dán vào Claude đã [kết nối với site](cai-dat). Claude tạo thử nghiệm, và bạn kiểm tra kết quả ở [trang chi tiết](blueky-labs-chi-tiet).
:::

## Các mẫu có sẵn

| Mẫu | Dùng khi |
|---|---|
| **Đổi giao diện (CSS)** | Đổi hình thức một phần tử: cỡ nút, màu, bố cục trên điện thoại |
| **Đổi hành vi (JS)** | Muốn trang làm gì đó khi khách bấm, cuộn, mở. Mẫu đã nhắc Claude thêm lệnh đo |
| **Đổi chức năng (PHP)** | Đổi điều xảy ra ở phía máy chủ, ví dụ ẩn thanh quản trị với một nhóm người |
| **Sửa thử nghiệm** | Đổi một dòng ở thử nghiệm đã có, giữ nguyên phần còn lại |
| **Tắt hoặc bật lại** | Dừng hoặc chạy lại một thử nghiệm mà không xoá |
| **Site lỗi sau thử nghiệm** | Tắt ngay thử nghiệm gây lỗi và gửi lại ảnh lỗi |

Mẹo viết câu lệnh: gọi thử nghiệm đúng một tên mọi lần, ghi link trang và class CSS nếu biết, và mỗi thử nghiệm chỉ một thay đổi.

## Ability MCP của Labs

Claude làm việc với Labs qua các ability sau (tên đầy đủ bắt đầu bằng `blueky-site/`):

| Ability | Làm gì |
|---|---|
| `list-labs` | Liệt kê thử nghiệm với trạng thái, phiên bản, số liệu |
| `get-lab` | Đọc đầy đủ một thử nghiệm: ý đồ, mã, nhật ký, các phiên bản |
| `save-lab` | Tạo hoặc sửa như một lần lưu (có mô tả và câu lệnh gốc), hoặc đặt cách đo |
| `set-lab-status` | Bật, tắt hoặc cất một thử nghiệm |
| `rollback-lab` | Đưa mã về một phiên bản cũ, không mất lịch sử |
| `note-lab` | Ghi quan sát, kết quả, quyết định vào nhật ký |
| `export-lab` | Xuất bản đầy đủ hoặc bản gọn như nút **Copy cho LLM** |

::: caution Mã Claude viết cũng chạy thật
Thử nghiệm Claude tạo qua MCP chạy trên site thật như thử nghiệm bạn tự tạo. Luôn xem lại kết quả ở [trang chi tiết](blueky-labs-chi-tiet) và biết cách **Tắt** nếu có lỗi.
:::

Nếu bạn là người gộp, nút **Copy cho LLM** là cách nhanh nhất đưa toàn bộ thử nghiệm cho Claude trước khi gộp. Xem thêm [tổng quan Labs](blueky-labs-tong-quan).
