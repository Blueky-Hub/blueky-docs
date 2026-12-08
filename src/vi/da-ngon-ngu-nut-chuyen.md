---
title: Đặt nút chuyển ngôn ngữ trên site
nav_title: Nút chuyển ngôn ngữ
description: Đưa nút chuyển ngôn ngữ vào header Blocksy, menu hoặc bằng shortcode, chọn kiểu hiển thị và hiểu gợi ý ngôn ngữ cho khách.
---

Nút chuyển ngôn ngữ cho khách đổi sang bản dịch của đúng trang đang xem; ở những nơi không có bản dịch tương ứng (như trang lưu trữ), nút đưa về trang chủ của ngôn ngữ đó. Nút chỉ hiện khi site có ít nhất hai ngôn ngữ.

## Ba cách đặt nút

Mục **Nút chuyển ngôn ngữ** ở trang **Đa ngôn ngữ** ghi **Đã vào header** hoặc **Chưa đặt** (khi dùng Blocksy) và liệt kê các cách:

| Cách | Làm thế nào |
|---|---|
| Header Blocksy | Trong Tuỳ chỉnh › Header, kéo thành phần **Ngôn ngữ** tới chỗ muốn đặt; có link mở Tuỳ chỉnh |
| Menu | Thêm **Liên kết tự tạo** có địa chỉ `#bk-lang`; nó thành một mục cho mỗi ngôn ngữ |
| Trang hoặc widget | Dán shortcode `[blueky_lang style="codes"]` (nút **Sao chép** cạnh ô) |

Shortcode nhận `style`: `list` (tên đầy đủ, mặc định), `codes` (EN · VI) hoặc `dropdown` (danh sách thả xuống).

Thành phần **Ngôn ngữ** trong Header Builder có ba tuỳ chọn: **Kiểu hiển thị** (**EN · VI**, **Tên đầy đủ**, **Danh sách thả xuống**, mặc định danh sách thả xuống), **Kiểu nút** (**Tự động**, **Luôn là danh sách**, **Luôn là nút đổi**; áp dụng cho kiểu danh sách thả xuống) và **Hiện trên** (**Máy tính**, **Máy tính bảng**, **Điện thoại**). Site dùng Blocksy và có từ hai ngôn ngữ được tự gắn nút một lần: máy tính ở cuối hàng giữa, điện thoại ngay trước nút mở menu. Bạn dời hay gỡ đi thì addon không gắn lại; menu đã có `#bk-lang` thì không gắn để khỏi hiện hai nút.

Khi site có đúng hai ngôn ngữ, kiểu danh sách thả xuống thành một nút đổi (cờ và mã, ví dụ EN) đi thẳng sang ngôn ngữ kia. Từ ba ngôn ngữ trở lên, nút luôn là danh sách. Sau khi khách đổi, trang mới hiện một dòng báo nhỏ, ví dụ "Đã chuyển sang Tiếng Việt · Bấm EN để xem bản English". Mục menu `#bk-lang` ở menu chân trang hiện thành hàng chữ ngôn ngữ.

::: note Trang đã có ngôn ngữ riêng
Ở trang, bài, chuyên mục có ngôn ngữ riêng, ngôn ngữ chưa có bản dịch đã đăng sẽ không hiện trong nút. Ở trang chủ và trang không thuộc nội dung được dịch, mọi ngôn ngữ đều hiện.
:::

## Gợi ý và nhớ lựa chọn của khách

- Khách vào trang chủ `/` lần đầu, ngôn ngữ chính không phải tiếng Việt mà site có tiếng Việt: nếu trình duyệt khai báo tiếng Việt hoặc múi giờ Việt Nam, khách được chuyển sang `/vi/` một lần mỗi phiên. Không áp dụng khi đã đăng nhập, và không bao giờ chuyển khách đang ở địa chỉ có ngôn ngữ riêng.
- Ở các trang khác, một thanh gợi ý nhỏ "Tên ngôn ngữ →" (có nút đóng ×) mời khách sang bản dịch hợp với lựa chọn trước hoặc ngôn ngữ trình duyệt. Thanh này không hiện ở trang 404 và trang tìm kiếm. Addon không tự chuyển hướng ở đây để giữ SEO.
- Lựa chọn của khách được nhớ ở trình duyệt; khách mở trang chủ với `?lang=vi` cũng được chuyển sang `/vi/`.
- Người quản trị đã có menu ngôn ngữ **Ngôn ngữ** trong thanh quản trị nổi, nên không thấy thanh gợi ý.

## Cách dùng

::: steps
@step Chọn nơi đặt
Mở mục **Nút chuyển ngôn ngữ** ở trang **Đa ngôn ngữ** và chọn header, menu hoặc shortcode.

@step Đặt nút
Làm theo cách đã chọn ở bảng trên; với shortcode bấm **Sao chép** rồi dán.

@step Đổi kiểu hiển thị
Chọn **Kiểu hiển thị** và **Kiểu nút** trong Header Builder, hoặc đổi `style` của shortcode.

@step Thử như khách
Mở site ở cửa sổ ẩn danh và bấm đổi ngôn ngữ.
:::

## Tiếp theo

Muốn menu khác nhau theo ngôn ngữ, xem [menu riêng cho từng ngôn ngữ](da-ngon-ngu-menu). Cách địa chỉ `/mã/` và hreflang hoạt động ở [địa chỉ và SEO](da-ngon-ngu-dia-chi-seo).
