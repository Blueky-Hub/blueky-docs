---
title: Cài và quản lý addon trong Kho addon
nav_title: Kho addon
description: Cài, kích hoạt và cập nhật addon Blueky từ Kho addon, xem addon và module đang chạy ở trang Addon Blueky, hiểu từng trạng thái và điều kiện.
---

Addon là plugin riêng thêm tính năng cho Blueky; module đi kèm sẵn trong Blueky nên không cần cài. Hai trang giúp bạn quản lý chúng: **Kho addon** để cài mới và **Addon Blueky** để xem cái đang chạy.

## Kho addon: cài addon mới

Mở **Cài đặt**, bấm **Addon Blueky** ở cuối cột, rồi chọn **Kho addon** ở ô chọn **Xem** (hoặc bấm nút **Thêm addon** ở bảng **Trên site này** của màn [Tổng quan](lam-quen-blueky-man-tong-quan)). Kho không có mục riêng trên thanh bên. Mã bản quyền quyết định bạn cài được addon nào, vì vậy hãy [nhập mã trước](cai-dat-he-thong-ma-ban-quyen); chưa có mã thì đầu trang hiện khung **Nhập mã bản quyền để cài addon**.

::: steps
@step Xem kho
Mỗi dòng ghi tên addon, mô tả ngắn và nhãn trạng thái. Bấm một dòng để xem addon làm gì, cần gì và nút để cài, ở cột bên phải.

@step Cài một chạm
Bấm **Cài và kích hoạt**. Cần Mã bản quyền có gồm addon đó.

@step Kích hoạt
Addon hiện ngay ở tab **Đã cài**; màn riêng của nó mở từ **Addon → Ứng dụng khác**. Thông báo "Đã cài và kích hoạt …" xác nhận.

@step Cài đặt addon
Cài đặt của nó nằm ở **Cài đặt → Nâng cao** (ô chọn đầu trang).
:::

Các addon trong kho và điều kiện của chúng:

| Addon | Làm gì | Điều kiện |
|---|---|---|
| **Blueky Booking** | Đặt tour, bàn nhà hàng, lịch tư vấn online | Cần plugin WooCommerce |
| **Blueky Docs** | Trang tài liệu có mục lục và tìm kiếm | Không |
| **Blueky Lite** | Nhận thanh toán chuyển khoản QR không cần WooCommerce, tự xác nhận khi tiền về | Không dùng cho site có WooCommerce |
| **Blueky Support** | Cổng phiếu hỗ trợ để khách mở và theo dõi yêu cầu | Cần một trong WooCommerce, FluentCommunity, Blueky Lite |
| **Blueky Community** | Mở rộng cổng cộng đồng: khối trải nghiệm, điểm và cấp độ, hành trình thành viên, thẻ, gói trả phí | Cần FluentCommunity |
| **Blueky SSO** | Một tài khoản cho nhiều app riêng của bạn | Không |
| **Blueky Languages** | Site nhiều ngôn ngữ không cần WPML hay Polylang | Không |
| **Blueky Course** | Khoá học online theo chặng và bài: ô bài học cố định sửa trong Block Editor, lưu tiến độ người học, cấp độ mở chặng, về đích mời sản phẩm trả phí | Không |

### Trạng thái và nút trên mỗi thẻ

| Bạn thấy | Nghĩa là |
|---|---|
| **Đã cài**, nút **Mở** | Addon đang chạy; **Đã có (nạp từ repo)** là bản nạp từ mã nguồn của nhà phát triển. |
| **Cài và kích hoạt** | Chưa cài. Bấm để cài và bật. |
| **Kích hoạt** hoặc **Cập nhật lên … & kích hoạt** | Đã có thư mục nhưng chưa bật. |
| **Đã cài …: bản cũ** + **Cập nhật lên …** hoặc **Kiểm tra bản mới** | Bản đang cài cũ hơn bản mới nhất. |
| **Cần plugin …** hoặc **Cài plugin bắt buộc trước** | Cài plugin bắt buộc trước. |
| **Không dùng cho site có WooCommerce** | Blueky Lite chỉ cho site không có WooCommerce. |
| **Mã bản quyền chưa gồm addon này** | Nhờ Blueky thêm addon vào mã. |
| **Sắp có** | Addon chưa có bản phát hành. |
| **Nhập mã bản quyền để cài** | Site chưa có mã. |
| **Không kết nối được update server** | Blueky chưa hỏi được máy chủ về addon này; thử lại sau. |

## Addon Blueky: addon và module đang chạy

Trang **Addon** có danh sách bên trái và chi tiết bên phải. Ô chọn **Xem** ở đầu danh sách có ba mục: **Đã cài**, **Kho addon** và **Ứng dụng khác** (kèm số đếm); người không phải Superadmin chỉ thấy **Ứng dụng khác**. Ở tab **Đã cài**, danh sách có nhóm **Addon** và nhóm **Module có sẵn** (thu gọn, kèm số đếm), mỗi dòng có nhãn trạng thái. Bấm một dòng để xem bên phải: với addon là **Phiên bản**, **Bản mới nhất**, **Cài dạng** (**Plugin (cập nhật được)** hoặc **Nạp từ repo**) và **Trạng thái**; với module là **Loại**, **Trạng thái** (**Đang bật**, hoặc **Tắt (filter blueky_modules)** khi lập trình viên đã tắt), **Ability MCP** (số ability AI gọi được, xem [MCP](cai-dat-he-thong-ket-noi-mcp)) và **Tệp**. **Ứng dụng khác** liệt kê các màn riêng của addon, công cụ tiếp thị và mục ít dùng đã rời thanh bên.

Module đi kèm Blueky: Phễu nội dung, Quy trình xuất bản, Thư viện, Nén ảnh, Ảnh trong nội dung, Dọn WordPress, Kết nối site, Blueky Labs và các module Blocksy. Riêng [Kết nối site](cai-dat-he-thong-ket-noi-site) có bài riêng.

## Gặp lỗi

- "Chưa cài được. Thử lại sau ít phút." Thử lại; nếu vẫn lỗi, [gửi yêu cầu](lam-quen-blueky-ho-tro).
- "Đã cài nhưng chưa kích hoạt được (thiếu plugin bắt buộc?)." Cài plugin bắt buộc rồi bấm **Kích hoạt**.
- "Thư mục đã có. Kích hoạt ở trang Plugins." Addon đã nằm trong thư mục plugin; bật nó ở trang **Plugins** của WordPress.
- "Bạn chưa có quyền cài plugin." Dùng tài khoản Quản trị viên.

## Bước tiếp theo

::: cards 2
- [](cai-dat-he-thong-cap-nhat) {download} — Giữ Blueky và addon luôn mới
- [](cai-dat-he-thong-tong-quan) {settings} — Quay lại trang Cài đặt
:::
