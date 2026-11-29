---
title: Cấu trúc tài liệu và Kho sự thật
nav_title: Cấu trúc tài liệu
description: Dùng cây kéo thả để tạo bộ tài liệu, thêm bài, sắp xếp thứ tự, lồng trang con và sửa cả kho bằng dàn ý Markdown.
---

Màn **Cấu trúc tài liệu** (mở từ **Kho sự thật**) là nơi bạn tạo bộ tài liệu, thêm bài và kéo thả để đặt thứ tự. Mọi thay đổi chỉ lên site khi bạn bấm **Lưu**.

## Cách dùng

::: steps
@step Mỗi chủ đề một bộ
**Bộ tài liệu mới** tạo một khung mới; nút **Bộ tài liệu** (trong menu **Chế độ xem**) để đổi tên, đổi thứ tự bộ. Bộ chỉ gán cho tài liệu gốc, trang con đi theo bộ của trang gốc.

@step Thêm một tài liệu
Gõ tên vào ô **Thêm tài liệu vào bộ này…** ở cuối bộ rồi bấm **Thêm**. Tài liệu mới là bản nháp.

@step Kéo để sắp xếp
Kéo tay nắm lên, xuống hoặc sang ngang để lồng vào dưới tài liệu khác. **Hoàn tác** và **Làm lại** nằm phía trên cây.

@step Sửa nhanh
Bấm vào tài liệu để sửa thiết lập và nội dung Markdown ngay trên cây (xem [Soạn một tài liệu](trang-tai-lieu-soan-bai)).

@step Lưu
Bấm **Lưu** hoặc Ctrl+S. Thanh trạng thái báo **Có thay đổi chưa lưu** rồi **Đã lưu mọi thay đổi**.
:::

## Nút và thao tác trên cây

| Nhãn | Dùng để |
|---|---|
| **Bộ tài liệu mới** | Tạo bộ tài liệu mới |
| **Chế độ xem** | Mở menu: **Danh sách dạng bảng**, **Xem tài liệu**, **Bộ tài liệu** |
| **Đưa bộ lên trên** / **Đưa bộ xuống dưới** | Đổi thứ tự các bộ |
| **Lồng vào mục trên (→)** / **Ra ngoài một cấp (←)** | Biến tài liệu thành trang con hoặc đưa ra cấp trên |
| **Trang con** | Thêm trang con ngay dưới một tài liệu |
| **Nhân bản** | Tạo bản sao tài liệu |
| **Sao chép link xem trước công khai** | Cho người khác xem trang trước khi xuất bản |
| **Xuất bản** | Đưa nháp lên site |
| **Xoá (chuyển vào thùng rác)** | Chuyển tài liệu và trang con vào thùng rác, khôi phục ở danh sách dạng bảng |
| **Thu gọn** / **Mở rộng** | Gập hoặc mở nhánh con |

Với bàn phím: chọn tay nắm rồi dùng mũi tên lên, xuống để đổi chỗ, phải để lồng vào, trái để ra ngoài một cấp.

::: tip Tài liệu có trang con là một nhóm
Trang cha chỉ để gom trang con nên để thân trống: mở link của nó sẽ chuyển sang trang con đầu tiên có nội dung. Bài giới thiệu thật đặt ở trang con đầu.
:::

## Sửa cả kho bằng dàn ý Markdown

Nút **Markdown** (công cụ nâng cao, bật ở **Cài đặt** › **Hồ sơ của bạn**: xem [Soạn một tài liệu](trang-tai-lieu-soan-bai)) hiện cả kho thành một dàn ý để sao chép hoặc dán. Mỗi bộ là một dòng `# Tên bộ {set:ID}`, mỗi tài liệu là một dòng `- Tên {#ID}` thụt hai dấu cách cho mỗi cấp.

- Dòng không có `{#ID}` sẽ tạo trang nháp mới (báo **Sẽ tạo … trang nháp mới**).
- Xoá một dòng sẽ chuyển trang đó vào thùng rác sau khi bạn xác nhận.
- Bấm **Áp dụng** để lưu, **Bỏ thay đổi** để quay lại. Dòng sai được báo kèm số dòng, ví dụ ID bộ không tồn tại hay thụt quá một cấp.

## Tiếp theo

Viết nội dung ở [Soạn một tài liệu](trang-tai-lieu-soan-bai), hoặc chọn cách trang hiện ra ở [Giao diện trang tài liệu](trang-tai-lieu-giao-dien).
