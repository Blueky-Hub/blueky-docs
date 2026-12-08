---
title: Quy tắc phiếu, tệp đính kèm và che email
nav_title: Quy tắc phiếu
description: Đặt ai được gửi phiếu, số ngày tự hoàn thành, loại và dung lượng tệp đính kèm, và che địa chỉ email khỏi bot thu thập thư rác.
---

Ba thẻ trong Cài đặt hỗ trợ điều khiển cách phiếu vận hành: **Phiếu hỗ trợ** (quy tắc chung), **Tệp đính kèm** (loại và dung lượng) và **Che email** (chống bot thu thập thư rác). Mở ở Blueky → Cài đặt → **Cài đặt hỗ trợ**, đổi xong bấm **Lưu** một lần cho tất cả các thẻ.

## Thẻ Phiếu hỗ trợ

| Tuỳ chọn | Mặc định | Tác dụng |
|:---|:---|:---|
| **Quản trị viên mặc định** | Quản trị viên đầu tiên | Nhận phiếu khi phòng ban chưa có nhân viên |
| **Chỉ khách hàng** | Bật | Bật: chỉ người có đơn WooCommerce, khoản Blueky Lite đã trả hoặc là thành viên FluentCommunity mới gửi được phiếu. Tắt: mọi tài khoản đã đăng nhập |
| **Bắt buộc chọn phòng ban** | Bật | Khách hàng phải chọn phòng ban khi gửi yêu cầu |
| **Khách chọn mức ưu tiên** | Bật | Tắt: khách không thấy ô **Ưu tiên** và phiếu mới ở mức Trung bình. Nhân viên vẫn đổi được trong phiếu |
| **Tự hoàn thành sau** | 3 ngày | Phiếu đã trả lời mà khách hàng im lặng quá số ngày này thì tự hoàn thành. Nhập 0 để không tự đóng, tối đa 365 |

## Thẻ Tệp đính kèm

| Tuỳ chọn | Mặc định | Ghi chú |
|:---|:---|:---|
| **Loại tệp** | jpg, jpeg, png, gif, webp, pdf | Cách nhau bằng dấu phẩy. Hỗ trợ: jpg, jpeg, png, gif, webp, heic, pdf, txt, log, zip, doc, docx, xls, xlsx, csv, mp4 |
| **Tối đa mỗi tệp** | 5 MB | Từ 1 đến 100. Máy chủ của bạn vẫn có giới hạn riêng cho mỗi lần tải lên |
| **Số tệp mỗi tin** | 5 | Từ 0 đến 10. Nhập 0 là không cho đính kèm |

Ảnh JPG và PNG tự lưu dạng WebP (chất lượng 80%, cạnh dài tối đa 2560 px), được xoay đúng chiều và bỏ dữ liệu EXIF như vị trí GPS. Tệp nằm trong thư mục được bảo vệ, chỉ người có quyền xem phiếu mở được; ảnh hiện ngay trong trình duyệt, các loại khác được tải về. Tệp giữ cùng phiếu và không tự xoá.

## Thẻ Che email

| Tuỳ chọn | Mặc định | Tác dụng |
|:---|:---|:---|
| **Che email với khách truy cập** | Tắt | Email và liên kết `mailto` trong trang, bài viết, widget, bình luận được viết bằng ký tự mã hoá. Bot đọc nguồn trang không thấy email dạng chữ, trình duyệt vẫn hiện bình thường và bấm vẫn mở ứng dụng thư |
| **Chỉ với khách truy cập** | Bật | Người đã đăng nhập thấy email như cũ |

Tính năng này không đụng REST, feed, trang quản trị và email gửi đi. Nếu site đã dùng plugin ASE để che email, Blueky nghỉ và hiện thông báo **ASE đang lo việc này** kèm liên kết **Tắt bên ASE**.

::: note Khách hàng là ai
Với **Chỉ khách hàng** bật, người chưa mua gì và chưa vào cộng đồng sẽ thấy "Phiếu hỗ trợ dành cho khách hàng" ở [cổng hỗ trợ](ho-tro-khach-hang-cong-ho-tro).
:::

## Bước tiếp theo

Chia phiếu cho đúng người ở [phòng ban và nhân viên](ho-tro-khach-hang-phong-ban-nhan-vien), và quyết định email nào được gửi ở [email thông báo](ho-tro-khach-hang-email-thong-bao).
