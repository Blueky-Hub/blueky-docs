---
title: Trang báo giá của khách: xem, chấp nhận và thanh toán
nav_title: Trang của khách
description: Xem khách mở link báo giá hoặc hoá đơn thấy gì, chấp nhận báo giá bằng họ tên, trả cọc hay trả đủ, quản lý thuê bao, và khi nào link báo không khả dụng.
---

Mỗi phiếu có một trang riêng cho khách tại đường dẫn dạng `/?bk_quote=…` kèm một mã bí mật 32 ký tự. Khách không cần tài khoản: mở link là xem được phiếu, chấp nhận báo giá và thanh toán. Trang không được công cụ tìm kiếm lập chỉ mục.

## Link của khách lấy ở đâu

Trong [màn soạn phiếu](dat-dich-vu-bao-gia-soan), khối **Link cho khách** có ô link, nút **Sao chép** và nút **Xem như khách hàng**. Gửi link bằng email (**Lưu và gửi email cho khách hàng**) hoặc tự gửi qua Zalo, WhatsApp rồi bấm **Đánh dấu đã gửi**. Phiếu nháp chỉ nhân viên mở được: với khách, link của phiếu nháp báo **Không khả dụng**.

## Khách thấy gì

| Phần | Nội dung |
|---|---|
| Đầu trang | Số phiếu, loại, **Ngày lập**, **Hiệu lực đến** (báo giá) hoặc **Hạn thanh toán** (hoá đơn), **Dành cho** tên khách |
| **Tour** | Ngày đi, giờ đi kèm múi giờ, số khách, điểm đón |
| Bảng dòng | **Sản phẩm / dịch vụ**, **SL**, **Đơn giá**, **Giảm**, **Thành tiền** |
| Tổng | **Cộng tiền hàng**, **Giảm giá**, thuế, **Tổng cộng**, **Đã thanh toán**, **Còn lại** |
| **Lịch thanh toán (2 đợt)** | Đợt 1 (đặt cọc) và đợt 2 (phần còn lại), mỗi đợt có hạn và **Đã trả** hoặc **Chưa trả** |
| **Thanh toán định kỳ** | Kỳ đầu, mỗi kỳ tiếp theo, số kỳ và kỳ tới |
| **Ghi chú** | Ghi chú bạn viết cho khách |

Nút **In / Lưu PDF** cho khách in hoặc lưu phiếu. Nếu phiếu có giờ đi, trang ghi rõ mọi giờ trong phiếu theo múi giờ nào và khách nên theo giờ địa phương đó vào hôm đi tour.

## Chấp nhận báo giá

Báo giá đã gửi và còn hiệu lực có khối **Chấp nhận báo giá**: khách nhập họ tên và tích ô **Tôi đồng ý báo giá này, tổng cộng …** rồi bấm **Tôi đồng ý báo giá**. Chưa tích ô thì trang nhắc **Đánh dấu ô xác nhận để chấp nhận báo giá**. Sau khi chấp nhận:

- Phiếu chuyển sang **Đã chấp nhận**, tên người chấp nhận và giờ được ghi vào **Lịch sử**.
- Bạn nhận email báo, nếu bật **Báo khi khách hàng chấp nhận / thanh toán** trong [Cài đặt báo giá và hoá đơn](dat-dich-vu-bao-gia-cai-dat).
- Khách thấy **Cảm ơn bạn! Chúng tôi đã ghi nhận xác nhận của bạn.**

## Thanh toán

Khi phiếu còn khoản phải trả, trang có nút **Thanh toán online**:

| Nút | Khi nào |
|---|---|
| **Trả đợt 1 (đặt cọc)** kèm số tiền | Phiếu chia 2 đợt, chưa trả cọc |
| **Trả hết một lần** | Phiếu chia 2 đợt: trả cả hai đợt cùng lúc |
| **Trả đợt 2 (phần còn lại)** | Đã trả cọc |
| **Thanh toán** kèm số tiền | Phiếu trả một lần |
| **Trả kỳ đầu** kèm số tiền | Phiếu định kỳ |

Báo giá phải được chấp nhận trước rồi mới trả được; hoá đơn trả được ngay sau khi gửi. Có WooCommerce thì khách thanh toán qua một đơn WooCommerce; không có thì qua trang quét QR của Blueky Lite. Xem [Cách thu tiền và điều kiện](dat-dich-vu-thanh-toan). Với phiếu định kỳ, sau khi trả kỳ đầu có khối **Thuê bao của bạn** với nút **Quản lý thuê bao** để dừng gia hạn.

## Các thông báo trên trang

- **Link không hợp lệ hoặc phiếu chưa sẵn sàng. Liên hệ chúng tôi để được hỗ trợ.** Link sai, hoặc phiếu còn là nháp.
- **Báo giá đã hết hạn nên không chấp nhận được nữa.** Báo giá đã quá **Hiệu lực đến**.
- **Phiếu này đã bị huỷ.**
- **Báo giá này đã chuyển thành hoá đơn …** kèm nút **Xem hoá đơn**.
- **Đã thanh toán đủ. Cảm ơn bạn!**

Khi bạn là nhân viên đang xem, trang ghi **Bạn đang xem với tư cách nhân viên** và không tính lượt xem của khách; phiếu nháp hiện **Xem trước**.

Tiếp theo, đặt mặc định cho phiếu ở [Cài đặt báo giá và hoá đơn](dat-dich-vu-bao-gia-cai-dat).
