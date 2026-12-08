---
title: Xuất và nhập cài đặt Blueky
nav_title: Xuất và nhập cài đặt
description: Tải cài đặt Blueky và addon ra một tệp JSON, xem trước nội dung rồi nhập sang trang web khác, hoàn tác lần nhập gần nhất và biết những gì không đi theo tệp.
---

Trang **Công cụ** chép cài đặt của Blueky và các addon sang trang web khác bằng một tệp, để bạn dựng site mới nhanh mà không cấu hình lại từng chỗ. Mục này nằm cuối cột bên trái của trang Cài đặt và trong nhóm **Hệ thống & nâng cao**.

## Xuất cài đặt

::: steps
@step Mở Công cụ
Vào **Cài đặt → Nâng cao → Công cụ**, thẻ **Xuất cài đặt**.

@step Chọn plugin
Mỗi plugin Blueky và addon đang cài là một ô chọn, kèm phiên bản. Dòng **Blueky Master (Hồ sơ thương hiệu, WebP, kênh video)** gồm cả hồ sơ thương hiệu. Mặc định chọn hết.

@step Tải tệp
Bấm **Tải tệp JSON**.
:::

::: caution Không kèm trong tệp
Tệp không có mã bản quyền, khoá API, tài khoản ngân hàng, nhật ký, và những ID chỉ có ở site này (trang, người dùng, space). Mã bản quyền của site mới cần [nhập riêng](cai-dat-he-thong-ma-ban-quyen), khoá AI thêm ở [Cài đặt AI](cai-dat-he-thong-cai-dat-ai).
:::

## Nhập cài đặt

::: steps
@step Tải tệp lên
Ở thẻ **Nhập cài đặt**, chọn **Tệp cài đặt (.json)** xuất từ site Blueky khác rồi bấm **Đọc tệp**. Tệp tối đa 4 MB.

@step Xem trước khi nhập
Blueky hiện nguồn ("Từ … xuất lúc …") và từng plugin trong tệp. Plugin chưa cài ở site này có nhãn **Site này chưa cài**; plugin không có gì để nhập có nhãn **Không có gì để nhập**. Cài addon thiếu ở [Kho addon](cai-dat-he-thong-addon) trước, rồi tải lại tệp để nhập luôn cài đặt của chúng.

@step Nhập mục đã chọn
Chọn ít nhất một plugin, bấm **Nhập mục đã chọn** và xác nhận thay cài đặt. Bấm **Huỷ** để bỏ.
:::

## Hoàn tác

Sau một lần nhập, trang hiện dòng "Lần nhập gần nhất: …" cùng nút **Hoàn tác**. Bấm để trả cài đặt như trước lần nhập gần nhất. Hoàn tác chỉ được một lần.

## Gặp lỗi

| Bạn thấy | Làm gì |
|---|---|
| "Đây không phải tệp cài đặt Blueky." | Dùng tệp xuất từ **Công cụ**. |
| "Tệp lớn hơn 4 MB." | Xuất ít plugin hơn. |
| "Tệp không phải JSON hợp lệ." | Đừng sửa tay tệp; xuất lại. |
| "Chọn tệp .json trước." | Chọn tệp rồi bấm **Đọc tệp**. |
| "Chọn ít nhất một plugin." | Đánh dấu một plugin trước khi nhập. |
| "Tệp tải lên đã hết hạn. Tải lại tệp." | Tải tệp lại từ đầu. |

Thành công sẽ hiện "Đã nhập cài đặt của n plugin."

## Bước tiếp theo

::: cards 2
- [](cai-dat-he-thong-thiet-yeu-truoc-seo) {list-checks} — Kiểm tra thông tin site sau khi nhập
- [](cai-dat-he-thong-tong-quan) {settings} — Quay lại trang Cài đặt
:::
