---
title: Sửa trường nhập của Tour trong ACF
nav_title: Trường nhập trong ACF
description: Chuyển ba nhóm ô nhập của Tour sang ACF để đổi nhãn, thứ tự và thêm bớt ô mà bản cập nhật addon không ghi đè, hoặc quay về mặc định khi cần.
---

Mặc định ba nhóm ô nhập của Tour do code của addon giữ, nên bản cập nhật addon có thể đổi chúng. Mục **Trường nhập của Tour** cho bạn chuyển các nhóm sang ACF: từ đó bạn sửa thoải mái và cập nhật addon không đè lên nữa.

## Ba nhóm ô nhập

| Nhóm | Nằm ở | Nội dung |
|---|---|---|
| **Blueky Tour Booking** | Trang sửa sản phẩm (có WooCommerce) hoặc bài tour (không có) | Giá, ngày và số khách, điểm đón, dịch vụ thêm, thanh toán thêm. Xem [Giá, ngày, điểm đón và dịch vụ thêm](dat-dich-vu-tour-gia). |
| **Blueky: booking form** | Cột phải của bài tour, chỉ có khi site có WooCommerce | Ô **Form đặt tour** chọn sản phẩm tour. |
| **Blueky: tour details** | Dưới tiêu đề bài tour | Nội dung trang tour. Xem [Bài tour và nội dung trang tour](dat-dich-vu-tour-bai-tour). |

Mục này chỉ hiện khi loại Tour đang bật và plugin ACF đã cài; thiếu ACF thì mục báo **Cần plugin ACF**.

## Cách dùng

::: steps
@step Mở Cài đặt đặt chỗ
Cuộn tới mục **Trường nhập của Tour**. Cột **Sửa ở** cho biết từng nhóm do **Code của addon** hay **ACF (mở)** giữ.

@step Bấm Sửa trong ACF
Addon chép các nhóm vào ACF của site. Bấm **ACF (mở)** để mở một nhóm trong ACF.

@step Chỉnh nhóm
Đổi nhãn, thứ tự, tab, gợi ý, mặc định và độ rộng thoải mái. Trang sửa nhóm có thanh nhắc quay lại Cài đặt đặt chỗ.

@step Xử lý ô mới của bản cập nhật
Khi addon thêm ô mới, mục hiện **Bản addon mới có thêm ô: …** kèm hai nút: **Thêm vào nhóm** hoặc **Bỏ qua**. Addon không tự chèn ô vào nhóm của bạn.
:::

## Giới hạn quan trọng

- **Ô hệ thống giữ nguyên tên và kiểu khi lưu**, vì cách tính giá đọc đúng các tên đó. Bạn đổi nhãn, thứ tự, tab, gợi ý, mặc định thoải mái.
- **Xoá một ô hệ thống là tắt tính năng đó** của tour.
- Bật hoặc tắt tuỳ chọn thanh toán trong Cài đặt đặt chỗ vẫn thêm hoặc bỏ ô tương ứng trong nhóm ACF đang giữ.
- Nếu nhóm trong ACF bị chuyển vào thùng rác, addon tự dùng lại bản code để tour không mất ô nhập.

## Quay về mặc định

Nút **Về mặc định** thay cho **Sửa trong ACF** khi có nhóm đang do ACF giữ. Bấm nút này thì hệ thống hỏi xác nhận, rồi xoá bản trong ACF và dùng lại nhóm mặc định của addon. Các thay đổi của bạn trên nhóm sẽ mất, còn số liệu đã nhập trên tour vẫn giữ.

::: note Nhãn hiển thị bằng tiếng Việt
Tên nhóm và nhãn ô nhập của Tour là chuỗi tiếng Việt cố định, chưa có bản tiếng Anh. Bạn có thể đổi nhãn sang ngôn ngữ khác ngay trong ACF.
:::

Tiếp theo, xem khách thấy gì ở [Form đặt tour của khách](dat-dich-vu-tour-form) hoặc quay lại [Bật loại đặt chỗ](dat-dich-vu-loai-dat-cho).
