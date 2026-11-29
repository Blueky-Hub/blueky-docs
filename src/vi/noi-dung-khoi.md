---
title: "Khối nội dung Blueky: ghi chú, bước, tab, thẻ, video"
nav_title: Khối nội dung Blueky
description: Bảng tra các khối thuộc nhóm Blueky trong trình soạn thảo, gồm ghi chú, các bước, tab, lưới thẻ, thẻ trạng thái, lời nhắc AI, video và album.
---

Blueky thêm một bộ khối vào trình soạn thảo, xếp trong nhóm **Blueky**. Bạn dùng được ở trang, bài của Phễu nội dung và mọi nội dung soạn bằng khối, kể cả site không cài Blueky Docs. Cùng bộ khối này viết được bằng [Markdown](noi-dung-markdown), nên AI soạn bài cũng tạo ra đúng các khối dưới đây.

## Danh sách khối

| Khối | Dùng để | Tuỳ chọn chính |
|---|---|---|
| **Ghi chú** | Hộp nhấn mạnh trong bài | Loại: **Lưu ý**, **Mẹo**, **Cẩn thận**, **Nguy hiểm**; tiêu đề tuỳ chọn; nội dung là các khối con |
| **Dải thông báo** | Thông báo một dòng trên cả trang | Loại như Ghi chú; một dòng chữ |
| **Các bước** | Hướng dẫn từng bước có đánh số | Mỗi **Bước** có tên bước và chứa khối con (đoạn, ảnh, code…) |
| **Tab** | Cùng nội dung ở nhiều dạng | Mỗi **Tab** có tên; **Khoá đồng bộ** để các nhóm tab cùng khoá đổi cùng lúc và nhớ lựa chọn. Tab chỉ chứa code hiện thành nhóm code gọn |
| **Lưới thẻ** | Lưới thẻ hoặc thẻ liên kết | Số cột từ 1 đến 4 (mặc định 2); mỗi **Thẻ** có icon, tiêu đề, mô tả, liên kết |
| **Cây thư mục** | Hiện cấu trúc tệp | Mỗi cấp thụt 2 dấu cách, thư mục kết thúc bằng `/`, dòng bắt đầu bằng `*` được tô sáng, `# ghi chú` sau tên |
| **Thẻ trạng thái** | Thẻ nhỏ báo tình trạng | **Nhãn nhỏ**, **Trạng thái** kèm **Màu trạng thái**, **Tiêu đề**, **Thông tin phụ** (ngăn bằng `·`) |
| **Lời nhắc AI** | Hộp lời nhắc để dán cho trợ lý AI | Nội dung lời nhắc; **Chữ trên nút** (mặc định **Sao chép lời nhắc**, sau khi bấm hiện **Đã sao chép**) |
| **Video** | Trình phát video | Link YouTube, Vimeo, TikTok, Reel Facebook hoặc Instagram, tệp `.mp4`, `.webm`, `.mov` hay luồng `.m3u8`; **Tiêu đề**, ảnh bìa, tỉ lệ (tự chọn, 16:9, 9:16, 4:3, 1:1, 21:9), chú thích, chương |
| **Danh sách phát** | Nhiều video kiểu danh sách phát | Tiêu đề; danh sách link kèm tên, hoặc một link danh sách phát YouTube |
| **Album ảnh và video** | Thư viện ảnh và video | Thêm ảnh hoặc video, thêm link video, khung, tỉ lệ khung, lấp đầy khung, mô tả ảnh, tối đa 30 mục |

Khối **Sản phẩm hệ sinh thái** xuất hiện thêm khi site dùng module Kết nối site, để chèn sản phẩm lấy từ site đã kết nối.

## Chèn một khối

::: steps
@step Mở trình soạn thảo
Mở trang hoặc bài bằng **Mở trình soạn đầy đủ** từ ngăn [Sửa nhanh](noi-dung-sua-nhanh).

@step Tìm khối Blueky
Bấm nút chèn, gõ tên khối (ví dụ "Các bước") hoặc mở nhóm **Blueky**.

@step Điền nội dung
Điền trực tiếp trên khối; các tuỳ chọn như loại, số cột, tỉ lệ nằm ở thanh bên phải. Khối **Video** có nút **Lấy chương từ YouTube**.
:::

## Chi tiết cần biết

- Video chỉ hiện ảnh bìa kèm nút phát; trình phát tải khi người xem bấm, nên trang vẫn nhẹ. Link không nhận ra thì khối báo link chưa đúng định dạng.
- Mỗi khối đều là khối động: dữ liệu nằm trong thuộc tính, HTML do Blueky dựng khi hiển thị. Nhờ vậy đổi giao diện sau này không làm khối cũ hỏng.
- Nhãn màu nhỏ trong dòng chữ (**Nhãn trong dòng**) có bốn kiểu: ok, info, warn, muted.

## Bước tiếp theo

Thử viết cả trang bằng [Markdown](noi-dung-markdown), hoặc quay lại [Cấu trúc trang](noi-dung-trang) để đặt trang vừa soạn đúng nhóm.
