---
title: Tạo và quản lý bản dịch của từng trang
nav_title: Quản lý bản dịch
description: Dùng hộp Ngôn ngữ, cột Ngôn ngữ và bộ lọc để thêm bản dịch, theo dõi trạng thái Thiếu, Nháp, Đã đăng, Cần cập nhật và tách bản khỏi nhóm.
---

Mỗi trang, bài hoặc mục có ngôn ngữ riêng thuộc một nhóm bản dịch. Bạn tạo và theo dõi các bản đó ở ba chỗ: hộp **Ngôn ngữ** khi sửa bài, cột **Ngôn ngữ** trong danh sách, và trường **Ngôn ngữ** của chuyên mục, thẻ.

## Hộp Ngôn ngữ khi sửa bài

Hộp nằm ở cột bên của màn sửa các loại đã [chọn dịch](da-ngon-ngu-noi-dung). Ô chọn ở trên cùng cho biết bài này thuộc ngôn ngữ nào. Với bài mới chưa lưu, hộp ghi "Lưu một lần để thêm bản dịch."

Bên dưới là một dòng cho mỗi ngôn ngữ khác:

| Hiện | Nghĩa |
|---|---|
| **+ Thêm bản %s** | Chưa có bản dịch: bấm để tạo bản nháp chép tiêu đề, nội dung, tóm tắt, ảnh đại diện, trường tuỳ chỉnh, chuyên mục (dùng bản dịch của chuyên mục nếu có) và slug, rồi mở màn sửa |
| **Dịch bằng AI** | Cũng tạo bản nháp nhưng nhờ AI dịch: xem [dịch trang bằng AI](da-ngon-ngu-dich-ai). Chỉ hiện khi AI đã sẵn sàng |
| Tên bài (link) | Đã có bản: bấm để mở; nhãn **bản chính** đánh dấu bản gốc của nhóm |
| **Thiếu** / **Nháp** / **Đã đăng** | Trạng thái của bản ở ngôn ngữ đó |
| **Cần cập nhật** | Bản gốc đã sửa sau lần lưu cuối của bản dịch |

Bản dịch là bản nháp tới khi bạn đăng; trước đó chỉ bạn thấy. Khi bấm một nút tạo bản, hộp hiện "Đang xử lý… trang sẽ tải lại khi bản dịch xong."

### Cờ Cần cập nhật

Khi bản gốc sửa sau, bản dịch hiện ghi chú "Bản gốc của bản này đã sửa sau lần lưu cuối. Sửa cho khớp rồi bấm Lưu." kèm hai link: **Mở bản gốc** và **Đã khớp, bỏ cờ**. Dùng **Đã khớp, bỏ cờ** khi bản gốc chỉ sửa nhỏ và bản dịch vẫn đúng. Lưu bản dịch cũng coi như đã khớp.

### Tách khỏi nhóm bản dịch

Khi nhóm có từ hai bản, cuối hộp có **Tách khỏi nhóm bản dịch** (xác nhận "Tách bản này khỏi nhóm bản dịch?"). Bản bị tách thành bài độc lập. Nếu bạn đổi ô ngôn ngữ sang một tiếng đã có bản khác trong nhóm, bài cũng tự tách để mỗi ngôn ngữ chỉ có một bản.

## Cột Ngôn ngữ trong danh sách

Danh sách của mỗi loại đã chọn có cột **Ngôn ngữ** với một chip cho mỗi ngôn ngữ:

- Chip đậm: bản bạn đang xem.
- Chip có viền: đã có bản dịch, bấm để sửa; thêm dấu `!` khi cần cập nhật.
- Chip nét đứt `+EN`: chưa có, bấm để tạo bản nháp.

Bộ lọc **Mọi ngôn ngữ** phía trên danh sách cho bạn chỉ xem bài của một ngôn ngữ. Cây Trang và Phễu nội dung của Blueky có thanh **Tất cả · EN · VI** làm việc tương tự: Tất cả hiện mỗi nhóm bản dịch một dòng.

## Chuyên mục và thẻ

Màn thêm và sửa chuyên mục, thẻ (đã [chọn dịch](da-ngon-ngu-noi-dung)) có trường **Ngôn ngữ** và cột **Ngôn ngữ**. Ở màn sửa, mỗi ngôn ngữ khác hiện link tới bản đã có, hoặc **+ Thêm bản %s**: addon tạo chuyên mục cùng tên kèm mã (ví dụ "Tin tức (EN)"), slug có hậu tố `-en`, đặt chung nhóm rồi mở màn sửa. Cần quyền sửa chuyên mục của phân loại đó.

## Cách dùng

::: steps
@step Mở bài cần dịch
Mở trang hoặc bài ở ngôn ngữ chính trong màn sửa.

@step Bấm Thêm bản
Trong hộp **Ngôn ngữ**, bấm **+ Thêm bản** (hoặc **Dịch bằng AI**) ở ngôn ngữ cần có.

@step Sửa và đăng bản nháp
Chỉnh chữ, rồi đăng khi hài lòng.

@step Theo dõi trạng thái
Khi bản gốc đổi, kiểm tra cờ **Cần cập nhật** ở hộp hoặc ở cột danh sách.
:::

## Tiếp theo

Địa chỉ của bản dịch và thẻ hreflang giữa các bản: xem [địa chỉ và SEO](da-ngon-ngu-dia-chi-seo). Bản dịch có field ACF: xem [field ACF](da-ngon-ngu-field-acf).
