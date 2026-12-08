---
title: Soạn bài và sắp cây bằng Markdown
nav_title: Soạn bằng Markdown
description: Bật công cụ Markdown, sửa nội dung từng mục trong thẻ Nội dung (Markdown) và sắp cả cây bằng Dàn ý Markdown, kể cả khi nhờ AI viết giúp.
---

Markdown là cách viết nhanh bằng chữ thường, rất hợp khi bạn nhờ AI soạn bài hoặc muốn sắp lại hàng chục trang trong một lần. Blueky chuyển qua lại giữa Markdown và khối của WordPress, nên nội dung lưu xong vẫn mở được trong trình soạn thảo bình thường.

## Bật chế độ nâng cao

Markdown nằm trong **Chế độ nâng cao** (cùng nhóm với AI), mặc định tắt để người mới không bị rối. Mỗi người bật cho riêng mình:

::: steps
@step Mở Cài đặt nội dung
Vào `admin.php?page=blueky&view=content-settings`. Trang có tên **Cài đặt nội dung**.

@step Bật Markdown và AI
Ở **Chế độ nâng cao**, dòng **Markdown và AI**, chọn ô **Bật cho người viết với AI bằng Markdown**.

@step Lưu
Bấm **Lưu**. Từ giờ cây có nút Markdown và ngăn Sửa nhanh có thẻ **Nội dung (Markdown)**. Chế độ này cũng hiện **Cài đặt AI** và nút **Điền nhanh bằng AI** ở Hồ sơ thương hiệu.
:::

Site mới mặc định tắt. Site đã có bài khi nâng lên bản có công cụ này thì quản trị viên đang có sẵn được bật một lần. Tắt chỉ ẩn giao diện, các ability MCP viết Markdown vẫn chạy bình thường. Nút **Soạn bằng Markdown** trong [trình soạn tại chỗ](noi-dung-trinh-soan) không phụ thuộc chế độ này.

## Sửa nội dung một mục

Mở [Sửa nhanh](noi-dung-sua-nhanh) rồi chọn thẻ **Nội dung (Markdown)**. Phần đầu là khối `---` chứa các trường của mục (tiêu đề, đường dẫn, trạng thái, mô tả, SEO, trường tuỳ chỉnh); phần sau là nội dung.

```text
---
title: Giới thiệu
slug: gioi-thieu
status: draft
description: Câu chuyện của chúng tôi
---

## Chúng tôi là ai
Đoạn mở đầu.
```

- Xoá một dòng trong khối `---` thì trường đó giữ nguyên, không bị xoá.
- Khối không có dạng Markdown (bảng phức tạp, nhóm…) giữ dạng dòng `<!-- wp:… -->`: cứ để nguyên.
- Mỗi lần lưu có một bản lưu để khôi phục.
- Thanh công cụ có nút **Chèn khối** cho tiêu đề mục, danh sách, trích dẫn, ảnh, video, danh sách phát, album, hỏi đáp thu gọn, khối code, đường kẻ, ghi chú, dải thông báo, các bước, tab, nhóm code (tab đồng bộ), lưới thẻ, cây thư mục, thẻ trạng thái, lời nhắc AI, nhãn trong dòng và chú thích cuối trang. **Hướng dẫn cú pháp** mở phần giải thích cú pháp.
- Nút **Ảnh** mở hộp **Chọn ảnh** của WordPress (chọn ảnh có sẵn hoặc tải lên, chọn được nhiều) rồi bấm **Chèn vào bài**: mỗi ảnh thành một dòng `![mô tả](link)` tại con trỏ, mô tả lấy từ alt của ảnh.
- Nút **Video** mở hộp **Chọn video** liệt kê video trong tab Video của [Thư viện](thu-vien-hinh-anh-video): gõ vào ô **Tìm video** rồi bấm một video để chèn. Dưới hộp có **Thêm video ở Thư viện**, **Tệp video đã tải lên** (chọn tệp video của site) và **Dán link khác** (chèn mẫu để dán link). Thư viện chưa có video thì hộp báo **Thư viện chưa có video.**

::: tip Chú thích cuối trang
Viết `[^1]` ngay sau câu cần chú thích và thêm một dòng `[^1]: nội dung` ở bất kỳ đâu. Số tự đánh lại theo thứ tự; trên trang, rê chuột vào số sẽ hiện chú thích.
:::

## Sắp cả cây bằng Dàn ý Markdown

Nút **Hiện / ẩn dàn ý Markdown** trên thanh công cụ của cây mở khung **Dàn ý Markdown**: toàn bộ cây dưới dạng danh sách chữ.

```text
# Trang lõi {set:1}
- Trang chủ {#12}
- Giới thiệu {#15}
  - Đội ngũ {#18}
```

Cắt dán dòng để đổi thứ tự, thụt 2 dấu cách để lồng trang (Tab và Shift+Tab; Alt+↑ ↓ chuyển dòng kèm trang con). Rồi bấm **Áp dụng** (Ctrl+Enter), hoặc **Bỏ thay đổi** (Esc) để quay lại.

| Bạn làm | Kết quả |
|---|---|
| Thêm dòng `- Tên trang` không có `{#ID}` | Khi áp dụng, tạo trang nháp mới và tự gắn ID. Blueky báo trước "Sẽ tạo n trang nháp mới" |
| Xoá một dòng | Trang đó chuyển vào thùng rác sau khi bạn xác nhận |
| Đổi tên trong dàn ý | Không có tác dụng, vì `{#ID}` nối dòng với trang; đổi tên ở Sửa nhanh |
| Bỏ sót một mục | Mục giữ ở cuối nhóm cũ, Blueky báo tên mục |

Dàn ý báo lỗi theo số dòng, ví dụ nhóm không tồn tại, `{#ID}` bị lặp hoặc dòng không đúng dạng `- Tên {#ID}`. Với phễu, tiêu đề nhóm có dạng `# Phễu · Tầng {set:ID}`.

## Bước tiếp theo

Xem các khối bạn có thể chèn ở [Khối nội dung Blueky](noi-dung-khoi), hoặc quay lại [Cấu trúc trang](noi-dung-trang) để dùng dàn ý trên trang thật.
