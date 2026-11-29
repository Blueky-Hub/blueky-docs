---
title: Thẻ thành viên, gắn thẻ và mở space theo thẻ
nav_title: Thẻ thành viên
description: Tạo thẻ có tên và màu, gắn cho thành viên, cho thẻ tự mở space hoặc khoá học và hiện nội dung trên trang chỉ cho người có thẻ.
---

**Thẻ thành viên** giúp bạn nhóm thành viên (ví dụ VIP, Thành viên mới), cho thẻ tự mở space hoặc khoá học, và hiện nội dung trên trang WordPress chỉ cho người có thẻ. Mở bằng **Blueky › Cộng đồng › Thẻ thành viên**.

## Cách dùng

::: steps
@step Tạo thẻ
Ở khung **Thẻ mới**, nhập **Tên** (tối đa 60 ký tự, ví dụ VIP hay Thành viên mới) và chọn **Màu**: Xám, Xanh dương, Xanh lá, Vàng, Đỏ, Tím hoặc Hồng. Bấm **Thêm thẻ**.

@step Mở space (tuỳ chọn)
Ở **Mở space / khoá học**, chọn các space hoặc khoá học. Thành viên có thẻ được vào (học viên với khoá học); gỡ thẻ thì ra.

@step Gắn thẻ cho thành viên
Ở bảng **Thành viên**, bấm **Gắn thẻ** trên từng dòng rồi **Lưu**, hoặc chọn nhiều người, chọn thẻ ở thanh hiện phía trên bảng và bấm **Gắn thẻ** hay **Gỡ thẻ**. Bảng có ô **Tìm** theo tên hoặc email và bộ lọc **Mọi thẻ**.

@step Xem thử như thành viên
Trong cộng đồng, bấm logo Blueky ở chân sidebar, chọn **Thành viên**, rồi chọn cấp độ và thẻ ở thanh dưới màn hình. Xem [Xem như](cong-dong-xem-nhu).
:::

## Luật mở và gỡ space

- Thành viên có thẻ được thêm vào space, khoá học đã chọn (khoá học thành học viên).
- Chỉ gỡ khỏi space mà chính thẻ đã thêm. Người vào từ trước không bị đụng.
- Không gỡ khi thuê bao Blueky Lite của họ vẫn mở space đó, xem [Gói thuê bao mở space](cong-dong-goi-thue-bao).
- Xoá thẻ: thành viên mất thẻ và ra khỏi space thẻ đã mở (có hộp xác nhận).

Thẻ nhiều người được đồng bộ nền theo từng lượt 100 người; trang báo **Đang đồng bộ thành viên…** và bạn tải lại trang để xem tiến độ. Thẻ nhỏ làm ngay.

## Nội dung chỉ cho người có thẻ

Dùng shortcode trên trang hoặc bài WordPress:

```
[bk_tag_content tag="vip"]Nội dung chỉ thẻ VIP thấy[/bk_tag_content]
```

| Thuộc tính | Ý nghĩa |
|:---|:---|
| `tag` | Slug thẻ; nhiều thẻ cách nhau bằng dấu phẩy, có một trong số đó là hiện |
| `not="1"` | Đảo lại: hiện cho người không có thẻ |

Người chưa đăng nhập được coi là không có thẻ nào.

## Bước tiếp theo

Cho thuê bao tự mở space ở [Gói thuê bao mở space](cong-dong-goi-thue-bao), hoặc tra thêm shortcode ở [Shortcode số liệu](cong-dong-shortcode).
