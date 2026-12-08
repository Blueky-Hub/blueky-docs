---
title: Email thông báo của phiếu hỗ trợ cho khách và nhân viên
nav_title: Email thông báo
description: Bật hoặc tắt từng email gửi khách hàng và nhân viên khi có phiếu mới, trả lời, đổi trạng thái hay giao phiếu, và xem tiêu đề từng email.
---

Thẻ **Email thông báo** trong Cài đặt hỗ trợ có sáu công tắc, chia hai cột: gửi khách hàng và gửi nhân viên. Cả sáu đều bật sẵn. Nếu site có WooCommerce, email dùng khung email của cửa hàng; không có thì gửi dạng HTML thường.

## Công tắc

| Cột | Công tắc | Gửi khi |
|:---|:---|:---|
| **Gửi khách hàng** | **Đã nhận phiếu** | Khách hàng vừa gửi phiếu |
| | **Có trả lời mới** | Nhân viên trả lời phiếu |
| | **Đổi trạng thái, hoàn thành** | Phiếu sang **Đang xử lý**, **Tạm hoãn** hoặc **Đã hoàn thành**, và khi phiếu tự đóng |
| **Gửi nhân viên** | **Phiếu mới** | Có phiếu mới, gửi người phụ trách và email chung của phòng ban |
| | **Khách hàng trả lời, đóng phiếu** | Khách hàng trả lời hoặc tự đóng phiếu |
| | **Được giao phiếu** | Phiếu được giao cho người đó (không gửi khi bạn tự giao cho mình) |

Các trạng thái **Mới**, **Đã trả lời** và **Khách hàng đã trả lời** không gửi thêm email trạng thái, vì đã có email trả lời riêng.

## Chữ ký dưới trả lời

Ô **Chữ ký** của thẻ này thêm một đoạn chữ dưới mỗi trả lời của nhân viên, trong email trả lời và trên cổng hỗ trợ. Viết chữ thường, tối đa 1000 ký tự, liên kết tự bấm được. Nhân viên có chữ ký riêng ở **Hồ sơ của bạn** (ô **Chữ ký của bạn**) thì dùng chữ ký đó thay chữ ký chung.

## Tiêu đề email

| Gửi cho | Tiêu đề (số trong ngoặc vuông là mã phiếu) |
|:---|:---|
| Khách hàng | [#mã] Đã nhận yêu cầu hỗ trợ · [#mã] Có phản hồi mới · [#mã] Phiếu hỗ trợ đã hoàn thành · [#mã] Trạng thái: … · [#mã] Phiếu đã tự đóng |
| Nhân viên | [#mã] Phiếu mới (mức ưu tiên) · [#mã] Khách hàng đã trả lời · [#mã] Khách hàng đã đóng phiếu · [#mã] Phiếu giao cho bạn |
| Chủ site (Live chat) | Tin nhắn mới từ … (tên site) |

Nút trong email gồm **Xem phiếu hỗ trợ**, **Xem và trả lời**, **Mở và trả lời**, **Mở phiếu** và **Mở lại phiếu**. Email nhân viên dẫn vào màn phiếu trong quản trị, email khách hàng dẫn vào [cổng hỗ trợ](ho-tro-khach-hang-cong-ho-tro).

::: note Thời gian trả lời
Email **Đã nhận phiếu** chỉ nói bạn sẽ trả lời sớm nhất có thể, không hứa thời gian cụ thể. Blueky Support không có ô đặt thời gian trả lời dự kiến.
:::

## Email từ Live chat

Khách truy cập chưa mở được phiếu mà gửi tin từ [khung chat](ho-tro-khach-hang-live-chat-tin-nhan) thì bạn nhận email **Tin nhắn mới từ Live chat**. Trả lời thẳng email đó là khách truy cập nhận được câu trả lời, vì địa chỉ khách được đặt làm người nhận trả lời. Email này không có công tắc riêng.

## Bước tiếp theo

Xem trạng thái nào kích hoạt email nào ở [trạng thái và mức ưu tiên](ho-tro-khach-hang-trang-thai-uu-tien), hoặc đặt email chung của phòng ban ở [phòng ban và nhân viên](ho-tro-khach-hang-phong-ban-nhan-vien).
