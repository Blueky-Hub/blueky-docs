---
title: Nhập và quản lý Mã bản quyền
nav_title: Mã bản quyền
description: Dán Mã bản quyền (License Key) để nhận cập nhật và cài addon, kiểm tra trạng thái kết nối, xoá mã khi chuyển tên miền và sửa lỗi mã bị từ chối.
---

Mã bản quyền (License Key) là chìa khoá để site nhận cập nhật có chữ ký và cài addon từ Kho addon. Blueky cấp một mã cho mỗi địa chỉ web; một mã dùng cho Blueky và mọi addon có trong mã đó.

## Nhập mã lần đầu

Mở **Cài đặt → Nâng cao → Mã bản quyền** (chọn ở ô chọn đầu trang). Nếu chưa có mã, dấu "!" hiện cạnh **Cài đặt** trên thanh bên, và khung **Việc cần làm** ở màn [Tổng quan](lam-quen-blueky-man-tong-quan) cũng có nút **Nhập mã bản quyền**.

::: steps
@step Nhận mã
Blueky cấp mã cho địa chỉ web của bạn. Chưa có thì liên hệ Blueky.

@step Dán và lưu
Dán mã vào ô **Mã bản quyền** (có nút **Hiện** để xem thử khi gõ), bấm **Lưu mã bản quyền**.

@step Sang bước tiếp theo
Blueky báo "Đã lưu mã. Bước tiếp theo: cài các addon có trong mã của bạn." kèm nút **Mở Kho addon**.
:::

## Các dòng trên trang

| Dòng | Ý nghĩa |
|---|---|
| **Mã bản quyền** | Ô nhập. Khi đã có mã, ô chỉ hiện 4 ký tự cuối; để trống để giữ mã hiện tại. |
| **Bảo vệ** | **Đã mã hoá trong database**: mã lưu mã hoá, chỉ dùng được trên tên miền này. **Chưa mã hoá**: sẽ mã hoá ở lần tải trang quản trị kế tiếp (nếu máy chủ thiếu PHP sodium, nhờ hosting bật). **Không giải mã được**: salt trong wp-config.php đã đổi, dán lại mã. **Lưu trong wp-config.php**: mã đặt bằng hằng `BLUEKY_SITE_KEY`, ô nhập không hiện. |
| **Kết nối** | Trạng thái với máy chủ cập nhật: **Đã kết nối.**, **Đang kiểm tra…**, hoặc lý do bị từ chối. |

## Xoá mã khi chuyển site

Bấm **Xoá mã bản quyền** (hiện khi site đã có mã) và xác nhận: cập nhật sẽ dừng. Trang báo "Đã xoá mã bản quyền khỏi site này." Chuyển sang tên miền mới thì xoá mã ở đây rồi nhờ Blueky cấp mã cho địa chỉ mới.

::: caution Addon dừng khi mã có vấn đề
Addon chỉ chạy khi máy chủ Blueky xác nhận mã của site cho addon đó. Khi bị từ chối, addon tạm dừng và quản trị viên thấy thông báo "… đang tạm dừng". Mất mạng tới máy chủ thì addon chạy tiếp tối đa 14 ngày kể từ lần mã được nhận gần nhất; vừa cập nhật lên bản có kiểm tra mà chưa có kết quả thì chạy tối đa 3 ngày trong lúc Blueky hỏi máy chủ.
:::

## Gặp lỗi

| Bạn thấy | Nguyên nhân và cách xử lý |
|---|---|
| "Mã không hợp lệ hoặc đã bị thu hồi" | Dán lại mã từ email bạn nhận, hoặc liên hệ Blueky. |
| "Mã này thuộc tên miền khác" | Mã cấp cho tên miền khác; nhờ Blueky thêm tên miền của site. |
| "Mã bản quyền này không gồm plugin này" | Mã không có plugin đó. |
| "… đang tạm dừng: nhập mã bản quyền ở Blueky → Mã bản quyền" | Site chưa có mã; nhập mã. |
| "… đang tạm dừng: plugin Blueky Master chưa được bật" | Bật plugin Blueky trước. |
| "chưa xác minh được mã bản quyền với máy chủ Blueky" | Kiểm tra dòng **Kết nối** ở đây và trang [Cập nhật](cai-dat-he-thong-cap-nhat). |

Mã lỗi khác thì [gửi yêu cầu cho Blueky](lam-quen-blueky-ho-tro).

## Bước tiếp theo

::: cards 2
- [](cai-dat-he-thong-addon) {puzzle} — Cài addon có trong mã của bạn
- [](cai-dat) {rocket} — Các bước cài Blueky từ đầu
:::
