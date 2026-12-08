---
title: Link ra ngoài mở tab mới và thêm nofollow
nav_title: Link ra ngoài
description: Tự cho link sang tên miền khác mở tab mới, thêm noopener và nofollow, miễn một số tên miền, và đánh dấu từng mục menu mở tab mới.
---

Khung **Link ra ngoài** của [Dọn WordPress](cong-cu-trang-web-don-wordpress-tong-quan) xử lý mọi link trỏ sang tên miền khác trong nội dung: mở ở tab mới và báo công cụ tìm kiếm không đi theo, mà bạn không phải sửa từng link.

## Cách dùng

::: steps
@step Bật Mở tab mới
Vào **Cài đặt → Nâng cao → Dọn WordPress**, khung **Link ra ngoài**, chọn **Mở tab mới**.

@step Chọn Thêm nofollow
**Thêm nofollow** báo công cụ tìm kiếm không đi theo các link này. Bật sẵn khi bạn chưa chọn gì, nhưng chỉ có tác dụng khi **Mở tab mới** đang bật, vì nó áp dụng cho chính các link đó.

@step Miễn một số tên miền
Gõ vào ô **Không thêm nofollow cho** mỗi dòng một tên miền (ví dụ `example.com`). Tên miền phụ cũng được miễn. Dán cả địa chỉ có `https://` hoặc `www.` cũng được, Blueky tự lấy phần tên miền.

@step Bấm Lưu
Mở một trang có link ngoài để kiểm tra.
:::

## Các tuỳ chọn

| Nhãn | Kết quả |
|---|---|
| **Mở tab mới** | Link sang tên miền khác trong nội dung mở ở tab mới, kèm noopener. |
| **Thêm nofollow** | Thêm nofollow cho các link đó, trừ tên miền ở ô bên dưới. |
| **Không thêm nofollow cho** | Danh sách tên miền được miễn, mỗi dòng một tên. |
| **Mục menu mở tab mới** | Thêm công tắc **Tab mới** cho từng mục trong **Blueky → Menu**. |

## Lưu ý

- Chỉ link có địa chỉ đầy đủ sang tên miền khác mới bị đổi. Link nội bộ, `#`, `mailto:` và `tel:` giữ nguyên.
- Blueky chỉ đổi lúc hiện trang, không sửa nội dung đã lưu. Tắt công tắc là mọi link về như cũ.
- Áp dụng cho nội dung bài, trang và widget văn bản; không áp dụng cho nguồn cấp (feed).
- Mục menu ASE từng đánh dấu mở tab mới được chuyển sang tự động lần đầu.

## Tiếp theo

Muốn hiện cửa sổ giới thiệu trước khi khách sang một tên miền, xem [Cửa sổ giới thiệu trước khi mở link ra ngoài](cong-cu-trang-web-cua-so-link-ngoai). Xem các khung khác ở [Dọn WordPress: các công tắc](cong-cu-trang-web-don-wordpress-tong-quan), hoặc đọc [Link xem trước bản nháp](cong-cu-trang-web-xuat-ban) nếu bạn hay gửi bản nháp cho khách.
