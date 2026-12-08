---
title: Tài liệu nhiều ngôn ngữ
nav_title: Tài liệu đa ngôn ngữ
description: Khai báo ngôn ngữ, tạo bản dịch nháp từng bài hoặc cả cây, đặt tên bộ theo ngôn ngữ và bật tắt đa ngôn ngữ cho Trang tài liệu.
---

Docs tự có đa ngôn ngữ, không cần Polylang hay WPML. Mỗi bài có thể có một bản cho từng ngôn ngữ; ngôn ngữ chính dùng địa chỉ `/docs/tên-bài/`. Ngôn ngữ khác dùng `/docs/<mã>/tên-bài/`, hoặc `/<mã>/docs/tên-bài/` khi site dùng Blueky Languages và để mặc định **Trước /docs**.

## Cách dùng

::: steps
@step Khai báo ngôn ngữ
Ở màn **Cấu trúc tài liệu**, bấm **Cài đặt Docs…** và mở mục **Ngôn ngữ**. Ô **Danh sách ngôn ngữ**: mỗi dòng là một ngôn ngữ gồm mã và tên, ví dụ `en English`. Dòng đầu là ngôn ngữ chính. Bấm **Lưu**; thông báo **Đã lưu ngôn ngữ.** hiện ra.

@step Chuyển tab ngôn ngữ
Cây chỉ hiện bài của ngôn ngữ đang chọn. Ngôn ngữ chính có nhãn **chính**.

@step Tạo bản dịch
Ở dòng của bài, chọn **Dịch sang …** (tạo bản nháp từ trang này). Với cả cây, mở tab ngôn ngữ đích rồi bấm **Sao chép cây từ …**.

@step Dịch rồi xuất bản
Mở từng bản nháp, dịch nội dung rồi **Xuất bản**.
:::

## Điều cần biết

- Bản dịch nháp chép tiêu đề, đường dẫn, nội dung, mô tả, icon, tiêu đề thanh bên và công tắc ẩn mục lục; đặt dưới bản dịch của trang cha nếu có. Bài đã có bản dịch được giữ nguyên.
- **Mở bản …** nhảy sang bản ngôn ngữ khác của cùng bài.
- Tên bộ tài liệu đặt riêng cho từng ngôn ngữ (ô **Tên bằng …**); để trống thì dùng tên gốc.
- Site có addon Blueky Languages thì danh sách ngôn ngữ quản lý ở Cài đặt › Đa ngôn ngữ; mục **Ngôn ngữ** trong Cài đặt Docs chỉ còn nút **Mở** tới đó, và công tắc **Đa ngôn ngữ** nhường chỗ cho **Địa chỉ theo ngôn ngữ** (xem [Giao diện trang tài liệu](trang-tai-lieu-giao-dien)).
- Tắt **Đa ngôn ngữ** trong mục **Giao diện** của Cài đặt Docs (site không dùng Blueky Languages): chỉ chạy ngôn ngữ chính, ẩn tab, nút đổi ngôn ngữ và bản dịch (khỏi cây, tìm kiếm, llms.txt). Bản dịch và danh sách vẫn giữ, bật lại là có lại. Địa chỉ bản dịch lúc đó chuyển về bản chính hoặc báo 404. Khi tắt, màn cấu trúc hiện thông báo nhắc bật lại ở Cài đặt Docs.
- Khi chạy nhiều ngôn ngữ, thanh trên có nút chọn ngôn ngữ và trang có thẻ hreflang.

::: tip Viết sẵn ở kho GitHub
Cùng tên tệp ở `src/vi/` và `src/en/` là hai bản dịch của một bài; xem [Thiết lập đồng bộ GitHub](trang-tai-lieu-github-cai-dat).
:::

## Tiếp theo

Chỉnh giao diện chung ở [Giao diện trang tài liệu](trang-tai-lieu-giao-dien) hoặc xem trang khách thấy ở [Khách đọc tài liệu](trang-tai-lieu-doc-tren-web).
