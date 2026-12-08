---
title: Xem, lọc và tải ảnh lên trong Thư viện
nav_title: Duyệt và tải ảnh lên
description: Dùng tab Ảnh của Thư viện để tìm ảnh theo tên hoặc tháng, tải ảnh lên bằng kéo thả hoặc dán, chọn nhiều ảnh để sao chép link hay xoá.
---

Tab **Ảnh** của **Thư viện** hiện mọi ảnh của site dưới dạng lưới thẻ, mới nhất trước. Bạn tìm, lọc theo tháng, tải thêm ảnh và xử lý nhiều ảnh một lúc ngay trên màn này. Thư viện không còn là mục trên thanh bên; mở bằng địa chỉ `admin.php?page=blueky&view=media`. Màn Phương tiện của WordPress vẫn mở được khi cần.

## Cách dùng

::: steps
@step Tải ảnh lên
Bấm **Tải lên**, hoặc kéo ảnh vào màn hình (khung báo **Thả tệp để tải lên**). Bạn cũng có thể dán ảnh đã chép bằng Ctrl+V khi đang ở tab Ảnh và con trỏ không nằm trong ô nhập.

@step Tìm ảnh
Gõ vào ô **Tìm tên, mô tả, tên tệp…**: Thư viện tìm không dấu trong tên, mô tả, chú thích và tên tệp. Dùng các ô lọc bên dưới (bảng dưới đây) để thu hẹp, ví dụ chọn tháng ở **Mọi tháng** để chỉ xem ảnh của tháng đó (kèm số ảnh mỗi tháng).

@step Mở và mô tả ảnh
Bấm vào một ảnh để xem toàn màn hình rồi điền **Mô tả cho Google và người khiếm thị** ở ngăn **Thông tin**. Chi tiết ở [Chi tiết ảnh](thu-vien-hinh-anh-chi-tiet-anh).

@step Xử lý nhiều ảnh
Bấm ô chọn trên thẻ để chọn ảnh; khi đã có ảnh được chọn, bấm thêm thẻ nào cũng chọn thêm. Giữ Shift để chọn một dải, giữ Ctrl (hoặc Cmd) để thêm từng ảnh. Thanh chọn hiện **Đã chọn n** cùng các nút bên dưới.
:::

## Các nút và ô trên màn

| Nhãn | Làm gì |
|---|---|
| **Ảnh** và **Video** (kèm số) | Chuyển giữa hai tab; số là tổng ảnh hoặc video |
| **Tìm tên, mô tả, tên tệp…** | Tìm không dấu trong tên, mô tả, chú thích, tên tệp |
| **Mọi tháng** | Lọc theo tháng tải lên |
| **Mọi loại** | Lọc theo loại: **Ảnh**, **SVG**, **Tệp video** |
| **Đang dùng và chưa dùng** | **Đang dùng** hoặc **Chưa dùng**, theo lần quét gần nhất của Dọn ảnh; chỉ quản trị viên thấy. Bên cạnh có giờ quét và nút **Kiểm lại** |
| **Mọi ngôn ngữ** | Lọc ảnh theo ngôn ngữ, khi site dùng Blueky Languages |
| **Sắp xếp** | **Mới nhất** hoặc **Nặng nhất** |
| **Dọn ảnh không dùng** | Quét ảnh thừa, chỉ quản trị viên thấy: xem [Dọn ảnh không dùng](thu-vien-hinh-anh-don-anh) |
| **Tải lên** | Chọn tệp từ máy |
| **Bỏ chọn** (dấu ×) | Bỏ chọn tất cả; phím Esc cũng làm được |
| **Chép link** | Chép địa chỉ của các ảnh đã chọn |
| **Xoá** | Xoá các ảnh đã chọn, có hộp xác nhận |

## Lưu ý khi tải lên và xoá

::: caution Xoá chuyển vào thùng rác, nhưng kiểm tra chỗ dùng trước
Bấm **Xoá**, hộp **Xoá n tệp?** tìm trang và cài đặt đang dùng ảnh (**Đang tìm trang và cài đặt đang dùng…**). Ảnh không ở đâu thì hộp ghi **Không thấy dùng ở đâu trên site.**; ảnh đang dùng thì liệt kê chỗ dùng ("Đang dùng ở n chỗ. Xoá thì những chỗ này mất ảnh") và nút đổi thành **Vẫn xoá**. Tệp vào thùng rác và khôi phục được trong số ngày của thùng rác WordPress ở **Dọn ảnh không dùng** › **Thùng rác**. Chỉ khi site tắt thùng rác (`EMPTY_TRASH_DAYS` bằng 0), nút là **Xoá vĩnh viễn** và không khôi phục được. Chỉ người có quyền xoá bài mới thấy nút **Xoá**.
:::

- Thư viện nhận tệp ảnh, video, âm thanh và PDF. Tệp không phải ảnh vẫn được tải lên nhưng không hiện trong lưới: thông báo sẽ nhắc xem ở màn Phương tiện của WordPress.
- Tệp lớn hơn giới hạn của máy chủ bị từ chối với thông báo "quá lớn".
- Ảnh JPG, PNG tải lên ở đây được nén sang WebP nếu bạn đang bật [Nén ảnh](thu-vien-hinh-anh-nen-anh).
- Lưới chỉ vẽ phần đang nhìn thấy và tải thêm khi bạn cuộn, nên thư viện hàng chục nghìn ảnh vẫn mượt.

## Bước tiếp theo

Mở một ảnh để [điền mô tả và đổi tên hiển thị](thu-vien-hinh-anh-chi-tiet-anh), hoặc quét [ảnh không còn dùng](thu-vien-hinh-anh-don-anh) để giải phóng dung lượng.
