---
title: Cổng hỗ trợ: trang để khách hàng gửi và theo dõi phiếu
nav_title: Cổng hỗ trợ
description: Cổng hỗ trợ là trang riêng của khách hàng để gửi yêu cầu và xem trả lời. Đặt đường dẫn, màu, lối vào từ cửa hàng hoặc cộng đồng.
---

Cổng hỗ trợ là một trang riêng trên site của bạn, nơi khách hàng đăng nhập, gửi yêu cầu và theo dõi trả lời. Trang không dùng header và footer của theme, nên trông giống nhau trên site WooCommerce, FluentCommunity hay chỉ có Blueky Lite.

## Cài đặt của thẻ Cổng hỗ trợ

Mở Blueky → Cài đặt → **Cài đặt hỗ trợ**, thẻ **Cổng hỗ trợ**.

| Tuỳ chọn | Mặc định | Ghi chú |
|:---|:---|:---|
| **Đường dẫn** | `support` | Địa chỉ cổng, ví dụ `tên-miền/support/`. Đổi xong, Blueky tự làm mới đường dẫn |
| **Màu** | Màu chính trong Hồ sơ thương hiệu | Nhập mã dạng `#2563eb`. Để trống là dùng màu thương hiệu |
| **Hướng dẫn đăng nhập** | Trống | Trang tài liệu cho liên kết "Không đăng nhập được? Xem hướng dẫn" ở màn đăng nhập. Có Blueky Languages thì mở bản dịch đúng ngôn ngữ đang xem. Trống là trang chủ Blueky Docs; không có Blueky Docs thì không hiện liên kết |

## Khách hàng vào cổng bằng đường nào

- **WooCommerce**: trang Tài khoản của tôi tự có mục **Hỗ trợ**, và trang chi tiết đơn có nút **Cần hỗ trợ đơn hàng này?** dẫn tới form gửi yêu cầu đã chọn sẵn đơn đó.
- **FluentCommunity**: thêm liên kết tới cổng vào menu cộng đồng.
- Mọi site: đưa liên kết `tên-miền/support/` vào menu, email hoặc nút trên trang. Nút **Xem cổng hỗ trợ** ở thanh trên trang [Phiếu hỗ trợ](ho-tro-khach-hang-xu-ly-phieu) mở cổng cho bạn xem thử.

## Khách hàng thấy gì

::: steps
@step Màn đăng nhập
Khách chưa đăng nhập thấy **Đăng nhập để được hỗ trợ**. Nút đăng nhập bằng Gmail chỉ hiện khi site có FluentAuth đã bật đăng nhập Google; luôn có ô email hoặc tên đăng nhập, mật khẩu, **Ghi nhớ đăng nhập**, **Quên mật khẩu?** và **Tạo tài khoản**.

@step Trang chủ của cổng
Lời chào **Chào …, bạn cần hỗ trợ gì?**, nút **Gửi yêu cầu hỗ trợ**, và nút **Xem tài liệu** khi site có addon Blueky Docs. Ba ô **Đang mở**, **Đã có trả lời**, **Đã hoàn thành** cũng là bộ lọc, kèm danh sách yêu cầu.

@step Thanh bên
Nhóm **Hỗ trợ** có **Yêu cầu của tôi** và **Gửi yêu cầu hỗ trợ**. Phần liên kết có **Đơn hàng** và **Tài khoản** (khi có WooCommerce), **Cộng đồng** (khi có FluentCommunity) và **Về trang chủ**, cuối thanh có nút đăng xuất.
:::

Khách hàng làm từng bước theo [hướng dẫn gửi yêu cầu](ho-tro-khach-hang-khach-gui-yeu-cau).

## Giới hạn và bảo vệ

- Người không đủ điều kiện (khi **Chỉ khách hàng** bật) thấy "Phiếu hỗ trợ dành cho khách hàng", kèm điều kiện: đã đặt hàng, đã thanh toán hoặc đã tham gia cộng đồng. Đổi ở [quy tắc phiếu](ho-tro-khach-hang-quy-tac-phieu).
- Một khách gửi tối đa 10 phiếu mỗi giờ và 20 trả lời mỗi giờ. Nhân viên không bị giới hạn trả lời.
- Đăng nhập sai 10 lần thì phải chờ 15 phút. Số lần thử quá nhiều từ một địa chỉ IP cũng bị chặn 15 phút.
- Xem cổng ở đường dẫn có mã ngôn ngữ, ví dụ `/vi/support/`, thì mọi liên kết, nút **Huỷ** và trang quay lại sau khi đăng nhập giữ đúng ngôn ngữ đó.
- Cổng không bao giờ được cache, vì nội dung đổi theo người xem.

::: note Phiếu hay yêu cầu
Nhân viên thấy "phiếu", còn cổng khách hàng dùng "yêu cầu" cho cùng một thứ: **Yêu cầu của tôi**, **Gửi yêu cầu hỗ trợ**, **Mã yêu cầu**. Trang chi tiết vẫn có tiêu đề **Phiếu #mã**.
:::

## Bước tiếp theo

Chọn email nào gửi khách hàng ở [email thông báo](ho-tro-khach-hang-email-thong-bao), hoặc cho khách chat ngay trên site bằng [Live chat](ho-tro-khach-hang-live-chat-tong-quan).
