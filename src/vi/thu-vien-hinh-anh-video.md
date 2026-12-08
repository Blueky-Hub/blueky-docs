---
title: Thêm link, kênh và playlist vào Thư viện video
nav_title: Thư viện video
description: Gom video YouTube, TikTok, Reel Facebook và Instagram vào tab Video của Thư viện, theo dõi kênh hoặc playlist để tự lấy video mới, và xem ngay trên site.
---

Tab **Video** của **Thư viện** là kho video của site: bạn dán link video, kênh hoặc playlist, Blueky lấy tiêu đề, ảnh bìa, thời lượng và cho xem ngay trong quản trị. Nguồn kênh và playlist YouTube được kiểm tra video mới mỗi giờ.

## Cách dùng

::: steps
@step Mở hộp Thêm video
Mở **Thư viện** (`admin.php?page=blueky&view=media`), chuyển sang tab **Video** và bấm **Thêm link video**. Hộp mở ra có tên **Thêm link video** và nhận link YouTube, Shorts, TikTok, Facebook, Instagram, Vimeo. Nút này chỉ hiện với người có quyền sửa bài của người khác.

@step Dán link
Dán link vào ô, mỗi link một dòng (tối đa 30 link mỗi lần). Chấp nhận: video YouTube, Shorts, TikTok, Reel Facebook, Reel Instagram, Vimeo; link kênh YouTube (`youtube.com/@tên-kênh`); link playlist YouTube, kể cả playlist không công khai.

@step Bấm Thêm
Thông báo **Đã thêm n video** hiện ra. Link nào lỗi được liệt kê ngay trong hộp để bạn sửa.

@step Xem và lọc
Chuyển sang tab **Video**, bấm vào thẻ để xem. Dùng các chip lọc ở phía trên.
:::

## Kênh và playlist

Link kênh hoặc playlist lấy toàn bộ video và được theo dõi: Blueky tự kiểm video mới mỗi giờ. Kênh lớn được thêm từng lô 100 video khi trang đang mở; ngày đăng và nhãn Shorts được bổ sung dần ở nền.

Các chip lọc ở đầu tab:

| Chip | Hiện video |
|---|---|
| **Tất cả** | Mọi video |
| **YouTube**, **Shorts**, **TikTok**, **Reel**, **Vimeo** | Theo loại (chip chỉ hiện khi có video loại đó) |
| Tên từng kênh hoặc playlist | Video của nguồn đó |
| **Video lẻ** | Video YouTube, Vimeo hoặc Shorts thêm riêng lẻ, ngoài các kênh đang theo dõi |

Bấm dấu ba chấm cạnh một chip kênh để mở menu:

- **Đồng bộ ngay**: lấy video mới ngay, kèm giờ lần đồng bộ trước.
- **Mở trang gốc**: mở kênh trên nền tảng.
- **Gỡ kênh** (hoặc **Gỡ playlist**): gỡ kênh và các video của nó khỏi Thư viện. YouTube không bị ảnh hưởng.

## Xem, sửa tiêu đề và gỡ video

Bấm vào một video để xem trong trình phát nhúng. Với TikTok, Facebook và Instagram, bên dưới có thêm dòng **Không phát được? Xem trên …** vì các nền tảng này đôi khi chặn trình phát nhúng. Thanh trên của trình xem có **Mở trên YouTube** (hoặc **Mở trang gốc**), **Chép link**, **Chép để chèn vào bài**, **Sửa tiêu đề** và **Gỡ**. **Chép để chèn vào bài** chép link video: dán vào trình soạn khối sẽ thành khối Nhúng.

**Sửa tiêu đề** hữu ích nhất cho TikTok, vì tiêu đề lấy từ chú thích của video. **Gỡ** xoá video khỏi Thư viện, không xoá trên nền tảng gốc.

## Khoá YouTube API (không bắt buộc)

Chỉ quản trị viên thấy mục **Khoá YouTube API** trong hộp **Thêm link video**. Có khoá, kênh nhập đủ mọi video kèm thời lượng. Tạo khoá ở Google Cloud Console, bật YouTube Data API v3, dán vào ô rồi bấm **Lưu**; bấm **Gỡ khoá** để xoá. Khoá được lưu mã hoá. Khi đã có khoá, hộp hiện dấu **Đã có khoá**.

## Dùng với AI qua MCP

Hai ability (tiền tố `blueky-site/`) cho phép AI làm việc với tab Video:

| Ability | Làm gì | Quyền |
|---|---|---|
| `list-library-videos` | Liệt kê video mới nhất trước (nguồn, link, tiêu đề, ngày đăng, kênh, thời lượng, có phải video dọc), kèm các kênh đang theo dõi; có tham số `search` và `limit` | tải tệp lên |
| `add-library-video` | Thêm video, kênh hoặc playlist từ danh sách `urls` | sửa bài của người khác |

Tài khoản TikTok, Facebook, Instagram không thêm được qua ability: phải kết nối ở màn quản trị, xem [Kết nối TikTok, Facebook, Instagram](thu-vien-hinh-anh-ket-noi-mang).

## Bước tiếp theo

Đưa video vào trang bằng [Album ảnh và video](thu-vien-hinh-anh-album), hoặc quay lại [Thư viện ảnh](thu-vien-hinh-anh-anh).
