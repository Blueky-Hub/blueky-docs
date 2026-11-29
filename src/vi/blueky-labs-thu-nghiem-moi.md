---
title: Tạo thử nghiệm mới trong Blueky Labs
nav_title: Tạo thử nghiệm mới
description: "Tạo một thử nghiệm CSS, JS, PHP hoặc HTML: chọn loại mã và addon, dán mã, ghi một dòng mô tả thay đổi rồi bấm Lưu và bật để chạy trên site thật."
---

Một thử nghiệm là một đoạn mã chạy trên site thật kèm một dòng mô tả. Bạn tạo nó ngay trong Labs, trong một hộp nổi, không cần mở FluentSnippets.

## Cách dùng

::: steps
@step Mở form
Vào **Blueky Labs** (nút ở chân thanh bên) và bấm **Thử nghiệm mới**.

@step Chọn loại mã và addon
Chọn **Loại mã** (CSS, JS, PHP hoặc HTML). Để **Addon** là **Tự nhận theo mã** nếu chưa chắc: Labs đoán addon từ dấu hiệu trong mã, không đoán được thì dùng addon bạn chọn lần trước.

@step Ghi mô tả thay đổi
Điền **Mô tả thay đổi** bằng một dòng: đổi gì, vì sao. Ô này bắt buộc ở mỗi lần lưu.

@step Dán mã
Dán mã vào ô **Mã**. Không cần thẻ `<style>`, `<script>` hay `<?php`.

@step Chọn nơi chạy (nếu cần)
Ở dòng **Chạy ở**, giữ **Tự chọn** hoặc chọn **Đầu trang**, **Thân trang**, **Chân trang**, cùng với **Trang khách** và/hoặc **Trang quản trị**.

@step Lưu và bật
Bấm **Lưu và bật**. Mã chạy ngay trên site thật.
:::

## Các ô trong form

| Ô | Dùng để |
|---|---|
| **Loại mã** | CSS, JS, PHP hoặc HTML. Chọn khi tạo, sau đó không đổi được |
| **Addon** | Addon sẽ nhận mã khi thử nghiệm thành công. **Tự nhận theo mã** để Labs đoán |
| **Mô tả thay đổi** | Một dòng "đổi gì, vì sao". Cũng được ghi vào mô tả của snippet ở FluentSnippets |
| **Mã** | Nội dung chạy. Ô có tô màu cú pháp |
| **Chạy ở** | **Tự chọn** (CSS và HTML ở đầu trang, JS ở chân trang), **Đầu trang**, **Thân trang**, **Chân trang**; kèm **Trang khách**, **Trang quản trị**. PHP luôn chạy mọi nơi nên ô này ẩn |
| **Tuỳ chọn thêm › Tên thử nghiệm** | Để trống thì tên lấy từ mô tả đầu tiên |
| **Tuỳ chọn thêm › Câu lệnh gốc** | Nguyên văn câu lệnh bạn đã giao cho Claude |
| **Tuỳ chọn thêm › Cần thử nghiệm** | Số các thử nghiệm khác phải chạy cùng, cách nhau dấu phẩy |

## Gợi ý theo từng loại mã

- **CSS** chạy ở trang khách, trong đầu trang. Không cần thẻ `<style>`.
- **JS** chạy ở trang khách, cuối trang. Không cần thẻ `<script>`.
- **PHP** chạy mọi nơi và được kiểm lỗi cú pháp trước khi lưu. Không viết `<?php`.
- **HTML** được in vào đầu trang.

::: caution Mã chạy thật ngay khi lưu
Thử nghiệm đang **Bật** chạy cho mọi khách của site ngay khi bạn lưu. Thử trước trên một trang ít người xem, và nhớ cách tắt: nút **Tắt** ở dòng thử nghiệm trong [danh sách](blueky-labs-danh-sach).
:::

Điều kiện chạy chi tiết và thứ tự ưu tiên nằm ở FluentSnippets: ở form có liên kết **Điều kiện, ưu tiên: mở ở FluentSnippets**. Mỗi thử nghiệm chỉ nên đổi một thứ; chạm hai addon thì làm hai thử nghiệm.

Sau khi lưu, xem tiếp [Xem thử, sửa và quay lại bản cũ](blueky-labs-chi-tiet), hoặc nhờ Claude viết mã bằng [câu lệnh mẫu](blueky-labs-claude).
