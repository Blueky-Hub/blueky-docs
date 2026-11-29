---
title: Soạn một tài liệu bằng Markdown
nav_title: Soạn bài Markdown
description: Mở khung sửa nhanh để đặt tiêu đề, đường dẫn, icon, ảnh bìa, SEO và viết nội dung bằng Markdown ngay trên cây tài liệu.
---

Bấm vào một tài liệu trên cây là mở khung sửa nhanh bên cạnh, có thẻ **Cài đặt** và thẻ **Nội dung (Markdown)**. Không cần rời màn Cấu trúc tài liệu.

::: note Bật công cụ Markdown trước
Thẻ **Nội dung (Markdown)** và nút **Markdown** trên cây là công cụ nâng cao, mặc định ẩn và bật riêng cho từng người. Vào **Cài đặt** › **Hồ sơ của bạn**, mục **Công cụ nâng cao**, chọn ô **Hiện dàn ý Markdown và thẻ Nội dung (Markdown)** ở dòng **Markdown cho AI**, rồi lưu hồ sơ. Xem thêm [Soạn bài và sắp cây bằng Markdown](noi-dung-markdown).
:::

## Cách dùng

::: steps
@step Mở khung sửa nhanh
Bấm tên tài liệu (hoặc **Sửa nhanh**). **Mở trình soạn đầy đủ** đưa bạn sang trình soạn của WordPress khi cần.

@step Điền thẻ Cài đặt
Đặt **Tiêu đề**, **Đường dẫn**, **Mô tả (dưới tiêu đề)**, **Tiêu đề ở thanh bên**, ảnh bìa hoặc video, **Trạng thái**.

@step Viết ở thẻ Nội dung
Gõ Markdown. Nút **Chèn khối** thêm khối Docs (ghi chú, bước, tab…), **Hướng dẫn cú pháp** mở bảng cú pháp.

@step Lưu
Bấm **Lưu**. Mỗi lần lưu giữ một bản để khôi phục.
:::

## Các trường ở thẻ Cài đặt

| Nhãn | Ý nghĩa |
|---|---|
| **Tiêu đề** | Tên tài liệu, không được để trống |
| **Đường dẫn** | Phần cuối của `/docs/…`; trang con cũng chỉ một cấp |
| **Mô tả (dưới tiêu đề)** | Dòng ngắn dưới tiêu đề, cũng là mô tả SEO khi chưa nhập riêng |
| **Tiêu đề ở thanh bên** | Tên ngắn (tối đa 5 từ, 30 ký tự) ở thanh bên và nút Trước/Kế tiếp; để trống thì dùng tiêu đề |
| **Ảnh bìa** / **Hoặc video YouTube** | Hiện đầu bài; video thay cho ảnh bìa, ảnh vẫn dùng khi chia sẻ và trong danh sách |
| **Icon** | **Chọn icon** từ bộ Lucide, hoặc **Không icon** |
| **Trạng thái** | **Đã xuất bản**, **Nháp**, **Chờ duyệt**, **Riêng tư** |
| **Ẩn mục lục “Ý chính bài viết”** | Tắt cột mục lục của bài |
| **Bài liên quan** | Chọn tài liệu hiện ở cuối bài (tối đa 8) |
| **Công cụ tìm kiếm (SEO)** | **Tiêu đề SEO** (tối đa 60 ký tự) và **Mô tả meta** (tối đa 145 ký tự); để trống thì dùng tiêu đề và mô tả ở trên |

Các ô SEO chỉ hiện khi site có plugin SEO đang bật. Những trường tương tự (tên gọi **Mô tả phụ**, **Tiêu đề ở sidebar**, **Icon ở sidebar**, **Trang liên quan**, **Ẩn mục lục**) cũng có trong hộp bên của trình soạn WordPress.

## Thẻ Nội dung (Markdown)

Khối `---` ở đầu giữ các trường (tiêu đề, đường dẫn, trạng thái, mô tả, icon, SEO); xoá dòng nào thì trường đó giữ nguyên. Khối không có dạng Markdown (như bảng phức tạp) giữ dạng dòng `<!-- wp:… -->`: cứ để nguyên. Ngoài ra:

- **Chia đôi** phóng to khung để soạn và xem trước song song (thoát bằng Esc).
- Chèn ảnh bằng **Chọn ảnh** rồi **Chèn vào bài**, chèn video bằng **Chọn video** từ Thư viện.
- Chú thích cuối trang viết `[^1]` sau câu và dòng `[^1]: nội dung` ở bất kỳ đâu.

::: caution Sửa cùng lúc
Nếu người khác vừa sửa tài liệu, bạn thấy cảnh báo **Tài liệu vừa được sửa ở nơi khác sau khi bạn mở**. Bấm **Tải lại** rồi mới lưu.
:::

## Tiếp theo

Xem cú pháp khối ở [Khối và cú pháp Markdown](trang-tai-lieu-khoi-markdown), hoặc quay lại [Cấu trúc tài liệu](trang-tai-lieu-cau-truc) để sắp xếp.
