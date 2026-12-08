---
title: "Kế hoạch nội dung: bảng Ý, Viết, Sửa"
nav_title: Kế hoạch nội dung
slug: write-and-publish-blog-posts
description: Theo dõi mỗi bài qua ba cột Ý, Viết, Sửa trên bảng kéo thả, lấy link xem trước cho người duyệt và xuất bản khi bài đã đủ ảnh và nội dung.
---

**Kế hoạch nội dung** là bảng Kanban ba cột cho bài của Phễu nội dung: **Ý**, **Viết** và **Sửa**. Bài đi từ trái sang phải, và khi đã xuất bản thì tự rời khỏi bảng.

## Mở bảng

**Kế hoạch nội dung** là tên mới của màn Quy trình xuất bản. Nó không còn là mục riêng trên thanh bên Blueky; mở bằng địa chỉ `admin.php?page=blueky&view=publishing`. Màn nằm trong module **Kế hoạch nội dung** của Blueky, nên cần module này đang bật. Nếu site có Blueky Languages, phía trên bảng có thanh **Tất cả · EN · VI**: chọn một ngôn ngữ để chỉ xem ý và bài nháp của ngôn ngữ đó; ý thêm ở đó thành bài nháp đúng ngôn ngữ.

Người không sửa được bài của người khác chỉ thấy ý và bài nháp của chính mình.

## Ba cột

| Cột | Là gì |
|---|---|
| **Ý** | Dự định viết, chưa thành bài nháp |
| **Viết** | Bài nháp có tiêu đề và mô tả |
| **Sửa** | Bài nháp đã có ảnh, đang chỉnh sửa |

## Cách dùng

::: steps
@step Ghi ý tưởng
Gõ tên vào ô **Ý mới…** ở cột **Ý**, thêm **Mô tả ngắn (không bắt buộc)** rồi bấm **Thêm ý**.

@step Chuyển sang Viết
Bấm **Bắt đầu viết** trên thẻ hoặc kéo thẻ sang cột kế bên. Ý trở thành bài nháp có tiêu đề, còn mô tả ngắn thành phần tóm tắt của bài.

@step Thêm ảnh rồi sang Sửa
Bài nháp cần có ảnh đại diện hoặc ảnh trong nội dung mới sang được cột **Sửa**. Chưa có ảnh, thẻ hiện nhắc **Thêm ảnh để sang Sửa** và nút **Sang Sửa** bị khoá. Bấm **Viết bài** (hoặc **Sửa bài** ở cột Sửa) để mở bài.

@step Xuất bản
Xuất bản ở trình soạn thảo hoặc ngay trong [Cấu trúc của phễu](noi-dung-phieu-bai). Bài đã xuất bản tự rời khỏi bảng.
:::

Ở cột **Sửa**, mũi tên **Chuyển về cột trước** trên thẻ đưa bài về **Viết**. Kéo thẻ giữa các cột đều được lưu lại.

## Các nút trên thẻ

- **Viết bài** hoặc **Sửa bài**: bài của Phễu nội dung mở thẳng ngăn Markdown trong màn Cấu trúc; bài Blog thường mở trình soạn thảo.
- **Lấy link xem trước**: sao chép link công khai để người khác xem bản nháp trước khi xuất bản; thông báo cho biết link dùng được tới ngày nào. **Tắt link** vô hiệu hoá link cũ ngay.
- **Xoá**: chỉ có ở thẻ **Ý**; hỏi "Xoá ý này?" trước khi xoá.
- Bài ở trạng thái chờ duyệt được đánh dấu **Chờ duyệt** trên thẻ.

::: caution Những chuyển cột không được phép
Ý chỉ đi sang **Viết**, không nhảy thẳng sang **Sửa**. Bài nháp không quay về **Ý**. Bảng chỉ chuyển cột, không xuất bản bài. Bảng hiện tối đa 200 ý và 200 bài nháp.
:::

## Cho AI làm cùng

Ba ability MCP cho phép trợ lý AI đọc và cập nhật bảng: `get-publishing-board`, `add-publishing-idea` và `move-publishing-item`. Trợ lý chỉ làm được những việc người dùng kết nối được phép làm.

## Bước tiếp theo

Nối bài vừa xuất bản vào đường đi của người đọc ở [Phễu nội dung](noi-dung-phieu-bai), rồi kiểm tra trên [Sơ đồ phễu](noi-dung-phieu-so-do).
