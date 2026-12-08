---
title: Xử lý phiếu hỗ trợ: xem, trả lời và giao phiếu
nav_title: Xử lý phiếu hỗ trợ
description: Mở danh sách phiếu, lọc phiếu cần trả lời, gửi trả lời cho khách hàng, ghi chú nội bộ cho đồng nghiệp và giao phiếu cho người khác.
---

Trang **Phiếu hỗ trợ** (Blueky → Hỗ trợ khách hàng) là nơi nhân viên đọc phiếu, trả lời khách hàng và chuyển phiếu cho đồng nghiệp. Làm theo các bước dưới đây là đủ cho một phiếu thông thường.

## Trước khi bắt đầu

- Bạn cần là quản trị viên hoặc là nhân viên được chọn trong một [phòng ban](ho-tro-khach-hang-phong-ban-nhan-vien).
- Menu hiện số phiếu đang chờ nhân viên (phiếu mới và phiếu khách hàng vừa trả lời).
- Nhân viên không phải quản trị viên vào bằng menu **Hỗ trợ khách hàng** riêng, giao diện giống hệt.

## Cách dùng

::: steps
@step Xem phiếu cần trả lời
Thẻ **Cần trả lời** gom phiếu mới và phiếu khách hàng vừa trả lời.

@step Lọc danh sách
Lọc theo phòng ban, người phụ trách hoặc ưu tiên, hoặc tìm mã phiếu, chủ đề, email.

@step Mở phiếu và trả lời
Viết trả lời, đính kèm tệp nếu cần, chọn trạng thái tiếp theo ở ô **Sau khi gửi, đặt trạng thái**, rồi bấm **Gửi**.

@step Ghi chú nội bộ
Chọn **Ghi chú nội bộ** để nhắn đồng nghiệp. Khách hàng không thấy và không nhận email.

@step Chuyển phiếu
Ở khung **Phiếu** bên phải, đổi trạng thái, ưu tiên, phòng ban hoặc người phụ trách rồi bấm **Lưu thay đổi**.
:::

::: tip
Bấm **Xem cổng hỗ trợ** ở thanh trên để thấy đúng trang khách hàng dùng để gửi phiếu. Nút **Cài đặt** bên cạnh mở [Cài đặt hỗ trợ](ho-tro-khach-hang-quy-tac-phieu).
:::

## Danh sách phiếu

Mỗi thẻ lọc có số phiếu. Thẻ trống bị ẩn cho gọn, trừ **Đang mở**, **Cần trả lời**, **Tất cả** và thẻ bạn đang xem.

| Thẻ lọc | Gồm những phiếu nào |
|:---|:---|
| **Đang mở** | Mọi phiếu chưa hoàn thành (mặc định khi mở trang) |
| **Cần trả lời** | Phiếu **Mới** và **Khách hàng đã trả lời** |
| **Đang xử lý**, **Đã trả lời**, **Tạm hoãn**, **Đã hoàn thành** | Theo từng [trạng thái](ho-tro-khach-hang-trang-thai-uu-tien) |
| **Tất cả** | Mọi phiếu |

Bộ lọc gồm **Phòng ban**, **Người phụ trách** (kèm lựa chọn **Giao cho tôi**), **Ưu tiên** và ô tìm **Tìm mã phiếu, chủ đề, email**. Bảng có các cột **Mã phiếu**, **Chủ đề**, **Phòng ban**, **Ưu tiên**, **Người phụ trách**, **Trạng thái**, **Cập nhật**, mỗi trang 25 phiếu. Chưa có phiếu nào thì bảng ghi **Chưa có phiếu nào**.

## Màn chi tiết phiếu

Cột chính hiện hội thoại theo thứ tự thời gian, mỗi tin có nhãn **Nhân viên**, **Khách hàng** hoặc **Ghi chú nội bộ**, kèm tệp đính kèm. Dưới cùng là form **Trả lời**:

- Dòng dưới ô trả lời ghi rõ khách hàng sẽ nhận email trả lời tới địa chỉ nào. Dòng này ẩn khi bạn chọn **Ghi chú nội bộ**.
- Ô tệp đính kèm chỉ hiện khi **Số tệp mỗi tin** lớn hơn 0.
- Khi chọn **Ghi chú nội bộ**, nút **Gửi** đổi thành **Lưu ghi chú**.
- Chọn **Đã hoàn thành** ở ô trạng thái (và không phải ghi chú) thì trình duyệt hỏi xác nhận, vì khách hàng sẽ nhận email.
- Nếu gửi lỗi (ví dụ tệp quá lớn), chữ bạn đã gõ được giữ lại trong 10 phút.

Cột bên phải có ba khung:

| Khung | Có gì |
|:---|:---|
| **Phiếu** | **Trạng thái**, **Ưu tiên**, **Phòng ban**, **Người phụ trách** (chọn **Tự giao theo phòng ban** để hệ thống chia), nút **Lưu thay đổi** |
| **Khách hàng** | Tên, email, liên kết **Hồ sơ**, **Sản phẩm liên quan** (đơn hàng hoặc khoản thanh toán khách chọn), **Phiếu khác của khách hàng** |
| **Lịch sử** | Ai làm gì và lúc nào (giao phiếu, đổi trạng thái, ghi chú), nút **Xoá phiếu** (chỉ quản trị viên) |

::: caution Xoá phiếu là xoá hẳn
**Xoá phiếu** xoá phiếu cùng mọi tin nhắn và tệp đính kèm, không khôi phục được. Trình duyệt luôn hỏi lại trước khi xoá.
:::

Người trả lời đầu tiên sẽ nhận phiếu nếu phiếu chưa có người phụ trách. Đổi phòng ban mà không chọn người phụ trách thì hệ thống tự giao lại trong phòng ban mới. Người được giao nhận email **Phiếu giao cho bạn** (trừ khi chính bạn tự giao cho mình), xem [email thông báo](ho-tro-khach-hang-email-thong-bao).

## Thẻ trên Tổng quan Blueky

Trang **Tổng quan** của Blueky có thẻ **Hỗ trợ khách hàng**. Thẻ báo **N phiếu cần trả lời** (hoặc **Đã trả lời hết** khi không còn phiếu nào chờ), dòng **N phiếu đang mở giao cho bạn**, và nút **Xem phiếu** mở thẳng thẻ **Cần trả lời**.

## Bước tiếp theo

Hiểu rõ từng nhãn ở [trạng thái và mức ưu tiên](ho-tro-khach-hang-trang-thai-uu-tien), hoặc chia việc tự động bằng [phòng ban và nhân viên](ho-tro-khach-hang-phong-ban-nhan-vien).
