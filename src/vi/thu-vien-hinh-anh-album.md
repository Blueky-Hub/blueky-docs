---
title: Album ảnh và video trong trang
nav_title: Album ảnh và video
description: Chèn khối Album ảnh và video để hiện ảnh, video YouTube, TikTok, Vimeo, Loom... trong một khung lớn với hàng ảnh nhỏ bên dưới để chọn.
---

Khối **Album ảnh và video** đưa ảnh và video vào trang dưới dạng một khung lớn, kèm hàng ảnh nhỏ để người xem chọn. Mỗi album chứa tối đa 30 mục. Bạn thêm từ Thư viện hoặc dán link video, và khối tự dựng lại khi hiển thị nên đổi giao diện không làm hỏng album cũ.

## Cách dùng

::: steps
@step Chèn khối
Trong trình soạn khối, tìm **Album ảnh và video** ở nhóm khối Blueky (từ khoá: album, gallery, video, slider).

@step Thêm ảnh hoặc video
Bấm **Thêm ảnh hoặc video** để tải lên hoặc chọn từ [Thư viện](thu-vien-hinh-anh-anh). Hoặc bấm **Thêm link video**, dán link và bấm **Thêm**; Blueky kiểm tra link rồi lấy tên và ảnh bìa.

@step Sắp xếp
Với mục đang chọn dùng **Chuyển sang trái**, **Chuyển sang phải** hoặc **Gỡ khỏi album**.

@step Chỉnh khung
Ở mục **Khung**, chọn **Tỉ lệ khung** và bật hoặc tắt **Lấp đầy khung (cắt bớt ảnh)**. Tắt thì ảnh hiện trọn, có viền hai bên.
:::

## Các tuỳ chọn

| Nhãn | Ý nghĩa |
|---|---|
| **Tỉ lệ khung** | 16/9 (mặc định), 3/2, 4/3, 1/1 hoặc 4/5 |
| **Lấp đầy khung (cắt bớt ảnh)** | Mặc định bật |
| **Mô tả (cho trình đọc màn hình)** | Mô tả của một ảnh |
| **Tên video** | Tên hiển thị của một video |
| **Ảnh bìa** | **Chọn ảnh bìa**, **Đổi ảnh bìa**, **Gỡ ảnh bìa**; hiện trước khi bấm phát, nên có cho video tải lên và Bunny Stream |

## Link video được nhận

YouTube (kể cả Shorts), Vimeo, TikTok, Facebook, Instagram, Loom, Wistia, Bunny Stream hoặc link `.mp4`. Link không nhận ra cho thông báo "Link này chưa dùng được" kèm danh sách trên. Link rút gọn của TikTok và Facebook được đổi về link gốc.

Video chỉ nạp trình phát khi người xem bấm **Phát video**, nên trang tải nhanh. Loom, Wistia, Bunny Stream, Facebook và Instagram phát bằng khung nhúng chính thức của nhà cung cấp.

::: note Thông tin video được nhớ 30 ngày
Tiêu đề, thời lượng và ảnh bìa lấy từ nền tảng được lưu 30 ngày. Khi người xem mở trang, Blueky chỉ đọc bản đã lưu và hẹn lấy nền nếu thiếu, nên trang không bao giờ phải chờ YouTube. Trong trình soạn thảo, thông tin được lấy ngay để bạn xem trước đúng.
:::

## Trong trang Docs bằng Markdown

Nếu bạn viết bài Docs bằng Markdown, khối này viết là `::: album` với tỉ lệ `16/9`, `3/2`, `4/3`, `1/1` hoặc `4/5`, thêm `contain` để không cắt ảnh:

```markdown
::: album 3/2
- https://www.youtube.com/watch?v=AAAAAAAAAAA Giới thiệu
- https://www.youtube.com/watch?v=BBBBBBBBBBB Hướng dẫn
:::
```

## Bước tiếp theo

Chuẩn bị video trước ở [Thư viện video](thu-vien-hinh-anh-video), và giữ ảnh nhẹ bằng [Nén ảnh](thu-vien-hinh-anh-nen-anh).
