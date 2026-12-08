---
title: Nhập khoá API cho Cài đặt AI
nav_title: Cài đặt AI
description: Dán khoá API của Anthropic, Google hoặc OpenAI một lần ở Cài đặt AI để mọi plugin dùng chung, kiểm tra khoá đã dùng được chưa và giữ khoá an toàn.
---

**Cài đặt AI** là nơi bạn dán khoá API của nhà cung cấp AI (Anthropic, Google, OpenAI…). Khoá lưu một lần và mọi plugin trên site dùng chung, nên các tính năng AI của Blueky chạy được khi có khoá ở đây.

## Trước khi bắt đầu

::: note Điều kiện
Trang này là màn hình **Connectors** của WordPress, vì vậy chỉ xuất hiện khi WordPress của bạn có màn hình đó (WordPress 7.0 trở lên). Blueky mở nó trong khung Blueky, trong mục **Nâng cao** của cột Cài đặt. Mục này chỉ hiện khi bạn bật **Markdown cho AI** ở [Hồ sơ của bạn](lam-quen-blueky-ho-so-cua-ban). Khi chưa có, mục **Thêm khoá AI** ở khung **Bắt đầu từ đây** cũng đưa bạn tới đây.
:::

Bạn cần một tài khoản và khoá API từ nhà cung cấp bạn chọn.

## Cách dùng

::: steps
@step Chọn nhà cung cấp
Mỗi thẻ là một dịch vụ AI: Anthropic, Google, OpenAI…

@step Nhập khoá API
Dán khoá lấy từ tài khoản của nhà cung cấp. Khoá được lưu một lần, mọi plugin dùng chung.

@step Xem trạng thái
Nút trên mỗi thẻ cho biết khoá đã dùng được chưa.
:::

::: caution Giữ khoá như mật khẩu
Đừng gửi khoá qua chat hay email. Khoá API nằm ngoài [xuất cài đặt](cai-dat-he-thong-cong-cu): Blueky không đưa khoá vào tệp xuất.
:::

## Cài đặt AI khác với kết nối MCP

| | Cài đặt AI | Kết nối AI (MCP) |
|---|---|---|
| Làm gì | Cho site gọi dịch vụ AI để tạo nội dung | Cho trợ lý AI như Claude làm việc trên site |
| Cần | Khoá API của nhà cung cấp | Hai plugin MCP và đăng nhập hoặc Mật khẩu ứng dụng |
| Đọc | Bài này | [Kết nối qua MCP](cai-dat-he-thong-ket-noi-mcp) |

## Bước tiếp theo

Sau khi có khoá, hoàn thiện [thông tin trang web](cai-dat-he-thong-thong-tin-trang-web) và hồ sơ thương hiệu để AI viết đúng giọng của bạn.
