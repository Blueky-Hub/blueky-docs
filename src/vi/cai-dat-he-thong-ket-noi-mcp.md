---
title: Kết nối Claude và AI với site qua MCP
nav_title: Kết nối MCP
description: Cài MCP Adapter và Enable Abilities for MCP, bật đăng nhập Claude hoặc dùng Mật khẩu ứng dụng cho Claude Desktop, Claude Code, Cursor, rồi xem ability.
---

MCP là cách để một trợ lý AI như Claude đọc và sửa trang web của bạn qua Blueky, với đúng quyền của tài khoản WordPress bạn dùng để kết nối. Blueky cần hai plugin miễn phí trên WordPress.org để mở cửa này, và gom các bước kết nối vào màn [Tổng quan](lam-quen-blueky-man-tong-quan).

## Cài hai plugin MCP

Khi còn thiếu plugin, **Tổng quan** hiện việc **Kết nối AI với site (MCP)** trong khung **Việc cần làm** và khung **Kết nối AI (MCP)** liệt kê từng plugin cùng trạng thái. Nhắc tương tự cũng xuất hiện ở Bảng tin và trang Plugins của WordPress; bạn tắt được nhắc này cho riêng mình.

::: steps
@step Bấm Cài và kích hoạt
Nút này cài lần lượt **MCP Adapter** rồi **Enable Abilities for MCP**. Cần WordPress 6.9 trở lên (không đủ thì nút đổi thành nhãn "Cần WordPress 6.9+") và tài khoản có quyền cài plugin (nếu không, nhãn ghi "Nhờ quản trị viên cài").

@step Đọc kết quả
"MCP đã sẵn sàng, AI kết nối được rồi." nghĩa là xong. Mỗi plugin có nhãn **Đang chạy**, **Đã cài, chưa bật**, **Chưa cài**, hoặc **Có sẵn trong plugin khác** khi một plugin khác đã mang sẵn thư viện MCP Adapter (khi đó Blueky không bật thêm bản riêng để tránh lỗi).

@step Xử lý khi plugin gây lỗi
Nếu một plugin làm sập trang khi bật, Blueky để nó tắt và hiện thông báo kèm chi tiết lỗi; thường do plugin khác xung đột hoặc PHP của máy chủ quá cũ. Gửi thông báo này cho Blueky qua [Hỗ trợ Blueky](lam-quen-blueky-ho-tro).
:::

## Kết nối Claude (khuyên dùng)

Khung **Kết nối Agent (MCP)** có dòng **Claude**, kết nối bằng đăng nhập WordPress, không cần mật khẩu.

::: steps
@step Bật đăng nhập Claude
Nếu dòng báo "Đăng nhập cho Claude đang tắt", bấm **Bật đăng nhập Claude** rồi xác nhận. Site phải chạy HTTPS; nếu không, dòng này ghi "Claude cần site chạy HTTPS."

@step Sao chép địa chỉ connector
Bấm **Sao chép** cạnh **Địa chỉ connector Claude**.

@step Thêm connector trên claude.ai
Dấu hỏi cạnh chữ Claude mở hướng dẫn **Cách kết nối Claude**: mở claude.ai (hoặc ứng dụng Claude) → Customize → Connectors, bấm + → Add custom connector, đặt tên, dán địa chỉ vào ô Remote MCP server URL rồi bấm Add. Bấm Connect, đăng nhập tài khoản WordPress và cho phép.

@step Dùng trong chat
Bật connector ở menu công cụ của khung chat rồi nhờ Claude làm việc với site.
:::

## Agent khác: Claude Desktop, Claude Code, Cursor

Mở mục **Agent khác (Claude Desktop, Claude Code, Cursor…)**. Mục này đăng nhập bằng Mật khẩu ứng dụng (Application Password) của tài khoản, không dùng mật khẩu thật.

| Dòng | Việc làm |
|---|---|
| **Địa chỉ MCP (mật khẩu)** | **Sao chép** địa chỉ máy chủ MCP của site. |
| **Cài đặt Agent** | **Copy cài đặt** để lấy mẫu cấu hình MCP, dán vào tệp cài đặt của agent rồi thay `<DÁN-MẬT-KHẨU-ỨNG-DỤNG>` bằng một **Mật khẩu ứng dụng** tạo ở trang [Hồ sơ của bạn](lam-quen-blueky-ho-so-cua-ban). |

Mẫu cấu hình chạy gói `@automattic/mcp-wordpress-remote` bằng `npx`, nên máy của bạn cần Node.js.

## Ability của Blueky

Ability là việc cụ thể AI được phép làm (đọc danh sách, đồng bộ, sửa cài đặt…). Khung **Kết nối AI (MCP)** có dòng "n ability Blueky sẵn sàng cho AI qua MCP" với liên kết **Xem danh sách**; bảng module ở [Addon Blueky](cai-dat-he-thong-addon) có cột **Ability MCP** cho từng module. Ví dụ của module Kết nối site: `blueky-site/list-connected-items` và `blueky-site/sync-connected-sites`.

## Gặp lỗi

- Nhãn "MCP chưa sẵn sàng": còn thiếu một trong hai plugin; bấm **Cài và kích hoạt**.
- "Chưa cài được plugin MCP." Thử lại, kèm chi tiết lỗi nếu có thì gửi Blueky.
- Dòng Claude ghi "Claude cần site chạy HTTPS.": chuyển site sang HTTPS rồi bật đăng nhập Claude.

## Bước tiếp theo

::: cards 2
- [](cai-dat-he-thong-cai-dat-ai) {sparkles} — Thêm khoá API cho AI viết nội dung
- [](cai-dat) {rocket} — Các bước cài Blueky từ đầu
:::
