---
title: Quản lý thuê bao và thu tiền định kỳ
nav_title: Thuê bao
description: Thuê bao tạo khoản mới mỗi kỳ, gửi link QR trước hạn, tạm khoá khi quá hạn. Cách theo dõi, đánh dấu đã trả, đổi hạn, huỷ gia hạn và kết thúc thuê bao.
---

Tab **Thuê bao** (Blueky → Bán hàng → Thanh toán) theo dõi các khoản thu định kỳ. Mã QR ngân hàng không tự trừ tiền được, nên mỗi kỳ là một khoản thanh toán mới mà khách quét để trả: trả đúng hạn thì thuê bao được gia hạn.

Tab chỉ hiện khi **Thu định kỳ** đang bật ở [Cài đặt Bán hàng](ban-hang-cai-dat).

## Cách dùng

::: steps
@step Tạo gói
Bấm **Gói định kỳ** trên tab này: nó mở danh sách [Sản phẩm](ban-hang-san-pham) đã lọc kiểu **Định kỳ**. Thêm một sản phẩm định kỳ và đặt giá mỗi kỳ, ví dụ 300.000 ₫ mỗi tháng.

@step Cho khách đăng ký
Đặt `[bk_subscribe plan="ID"]` vào khối Shortcode trên trang bất kỳ.

@step Hoặc thu một khách
Ở **Tạo yêu cầu**, chọn **Định kỳ**: giá và chu kỳ riêng cho khách đó.

@step Tự gia hạn
Trước mỗi hạn, khách nhận link thanh toán QR qua email.

@step Khách chưa trả?
Qua ân hạn thì tạm khoá, rồi kết thúc. Khách trả tiền mặt? Bấm **Đánh dấu kỳ này đã trả**.
:::

::: tip
Bạn có thể bấm **Tạo thuê bao** ngay trên tab này. Nó mở form **Tạo yêu cầu** ở kiểu **Định kỳ**.
:::

## Danh sách thuê bao

Có bộ lọc trạng thái, ô **Tìm nội dung**, nút **Lọc**, **Gói định kỳ** và **Tạo thuê bao**. Các cột: **Thuê bao**, **Khách hàng**, **Giá**, **Trạng thái**, **Hạn**, **Số kỳ**.

## Vòng đời của một thuê bao

| Trạng thái | Nghĩa | Khách có dùng được |
|---|---|---|
| **Chờ trả kỳ đầu** | Chưa trả kỳ đầu | Không |
| **Dùng thử** | Trong thời gian dùng thử | Có |
| **Đang hoạt động** | Còn hạn | Có |
| **Quá hạn** | Qua hạn, trong thời gian ân hạn | Có |
| **Tạm khoá** | Hết ân hạn, đã gỡ quyền truy cập; trả tiền để dùng lại | Không |
| **Đã huỷ gia hạn** | Kỳ đã trả vẫn dùng tới hết hạn rồi kết thúc | Có |
| **Đã kết thúc** | Kết thúc hẳn, gỡ quyền | Không |

Site kiểm tra thuê bao mỗi 15 phút và làm theo ba số ở [Cài đặt Bán hàng](ban-hang-cai-dat):

1. **Báo trước hạn** ngày trước hạn: tạo khoản kỳ tới và gửi email **Thanh toán gia hạn**.
2. Đến hạn: thuê bao thành **Quá hạn**, gửi email **Hôm nay đến hạn thanh toán**.
3. Hết **Ân hạn**: thành **Tạm khoá**, gỡ quyền, gửi email **Thuê bao tạm khoá**.
4. Hết **Tự kết thúc** ngày kể từ hạn: thành **Đã kết thúc**, gửi email **Thuê bao đã kết thúc**.

Thuê bao **Chờ trả kỳ đầu** quá số ngày **Tự kết thúc** kể từ lúc tạo cũng tự kết thúc. Khi khách trả, hạn mới nối tiếp hạn cũ nếu thuê bao còn quyền, và tính từ hôm nay nếu đã bị khoá. Thuê bao có số kỳ cố định kết thúc sau khi dùng hết các kỳ.

## Chi tiết một thuê bao

Bấm tên thuê bao để xem **Giá**, **Hạn**, số kỳ đã trả, **Khách hàng**, **Quyền khi còn hạn**, **Link cho khách** (khách xem trạng thái, trả tiền và huỷ gia hạn ở đây), **Tạo từ**, các khoản thanh toán và **Lịch sử**. Các nút:

| Nút | Làm gì | Hiện khi |
|---|---|---|
| **Đánh dấu kỳ này đã trả** | Ghi nhận kỳ hiện tại đã trả (tiền mặt, chuyển khoản ngoài SePay) | Chưa kết thúc và chưa hết số kỳ |
| **Tạo khoản kỳ tới ngay** | Tạo khoản thanh toán của kỳ kế tiếp ngay | Dùng thử, Đang hoạt động, Quá hạn, Tạm khoá |
| **Gửi lại link qua email** | Gửi lại email của khoản đang chờ | Có khoản đang chờ và có email |
| **Đổi hạn** | Chọn ngày hạn mới rồi bấm nút | Dùng thử, Đang hoạt động, Quá hạn, Tạm khoá. Đặt hạn ở tương lai đưa thuê bao quá hạn hoặc tạm khoá về Đang hoạt động |
| **Bật lại gia hạn** | Bật lại việc gia hạn trước khi hết hạn | Đã huỷ gia hạn |
| **Huỷ gia hạn** | Kỳ đã trả dùng tới hết hạn; chưa trả thì kết thúc ngay | Chờ trả kỳ đầu, Dùng thử, Đang hoạt động, Quá hạn, Tạm khoá |
| **Kết thúc ngay** | Kết thúc và gỡ quyền, không hoàn tác được | Chưa kết thúc |
| **Chạy kiểm tra hạn** | Chạy kiểm tra hạn ngay để thử | Thuê bao thử |

::: caution Kết thúc ngay
**Kết thúc ngay** gỡ quyền của khách và không hoàn tác được. Hộp xác nhận hỏi lại trước khi làm.
:::

## Bước tiếp theo

Khai báo giá và chu kỳ ở [Sản phẩm và mã nhúng](ban-hang-san-pham). Xem email khách nhận ở [Khách nhận gì](ban-hang-khach-nhan-gi). Muốn dùng FunnelKit gửi email thuê bao, đọc [Dùng AI và FunnelKit](ban-hang-ai-funnelkit).
