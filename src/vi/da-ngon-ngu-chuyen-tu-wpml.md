---
title: Chuyển từ WPML hoặc Polylang sang Blueky
nav_title: Chuyển từ WPML
description: Chạy thử, chuyển ngôn ngữ, bản dịch, menu và tên site từ WPML hoặc Polylang sang Blueky Languages, rồi tắt plugin cũ mà không mất địa chỉ.
---

Nếu site đang dùng WPML hoặc Polylang, mục **Chuyển từ WPML** (hoặc **Chuyển từ Polylang**) trong **Nâng cao** chuyển trọn gói dữ liệu sang Blueky Languages theo ba bước. Addon đọc thẳng dữ liệu của plugin cũ nên chạy được cả khi plugin đó đã tắt, và không ghi gì vào dữ liệu của chúng.

## Trước khi làm

Khi plugin cũ còn bật, trang **Đa ngôn ngữ** hiện thẻ việc "WPML vẫn đang chạy": lúc này addon chỉ chuyển dữ liệu, chưa đổi địa chỉ hay nội dung trang khách. Nên sao lưu site trước bước 2 vì nó ghi dữ liệu. Mục chỉ hiện khi tìm thấy dữ liệu của WPML hoặc Polylang.

## Ba bước

| Bước | Nút | Việc làm |
|---|---|---|
| 1 | **1. Chạy thử** | Chỉ đọc, chưa ghi gì: báo sẽ chuyển những gì |
| 2 | **2. Chuyển** (sau lần đầu là **2. Chuyển lại**) | Ghi ngôn ngữ, ngôn ngữ từng trang và bài, nhóm bản dịch, chuyên mục, menu, tên site, địa chỉ cũ |
| 3 | **3. Tắt WPML** | Tắt plugin cũ; Blueky Languages chạy địa chỉ và bản dịch từ lúc đó |

Chuyển lại bao nhiêu lần cũng được. Nút **Chuyển** chỉ thành nút chính sau khi bạn chạy thử. Bước 2 và bước 3 đều hỏi xác nhận bằng nút **Xác nhận** hoặc **Huỷ**; bước 3 cần quyền tắt plugin.

### Kết quả chạy thử

Khung **Kết quả chạy thử** (có nút **Sao chép** để dán cho người hỗ trợ) liệt kê:

- Các ngôn ngữ và bảng **Nội dung** theo loại và ngôn ngữ, kèm cột **Thiếu bản dịch**.
- Số chuyên mục, thẻ có ngôn ngữ.
- Bảng **Menu**: menu nào dùng ở vị trí nào, menu nào có bản riêng, mục nút chuyển ngôn ngữ cũ.
- **Tên site** đã dịch.
- Cách xử lý địa chỉ cũ: cùng kiểu `/en/…` thì không cần chuyển hướng; địa chỉ `?lang=en`, tên miền ngôn ngữ riêng hoặc địa chỉ không có mã ngôn ngữ được chuyển hướng sang địa chỉ `/mã/…` mới. Với tên miền cũ, giữ chúng trỏ về site này.
- Các plugin mà bước 3 sẽ tắt.

Ô **Nút chuyển ngôn ngữ vào menu** cho bạn chọn menu gắn nút (**Không thêm**, hoặc một menu; menu đã có nút ghi "đã có"). Nút chuyển ngôn ngữ cũ trong menu được đổi thành nút của Blueky.

Sau khi chuyển, hiện "Lần chuyển trước: … trước · số trang và bài · số chuyên mục · số menu · tên site ở số ngôn ngữ", và thông báo "Đã chuyển. Xem lại vài trang và menu, rồi làm bước 3." Sau bước 3, trạng thái **Xong** ghi plugin cũ đã tắt.

::: note Cùng làm trong hướng dẫn
Trong [hướng dẫn 5 màn](da-ngon-ngu-bat-dau), chọn thẻ "Đang dùng WPML" sẽ gói chạy thử, chuyển và tắt plugin cũ vào một nút **Chuyển ngay và tắt WPML** (hoặc tên plugin cũ của bạn).
:::

## Cách dùng

::: steps
@step Sao lưu và chạy thử
Mở **Nâng cao**, bấm **1. Chạy thử** và đọc kết quả.

@step Chuyển
Bấm **2. Chuyển** và xác nhận. Chọn menu cho nút chuyển ngôn ngữ nếu cần.

@step Xem lại
Mở vài trang, bản dịch và menu ở cả hai ngôn ngữ.

@step Tắt plugin cũ
Bấm **3. Tắt WPML** và xác nhận. Có thể bật lại ở Plugins nếu cần.
:::

## Tiếp theo

Kiểm tra [địa chỉ, hreflang và chuyển hướng](da-ngon-ngu-dia-chi-seo) sau khi tắt plugin cũ, rồi [chọn nội dung có bản dịch](da-ngon-ngu-noi-dung) để chắc loại nào cũng được dịch.
