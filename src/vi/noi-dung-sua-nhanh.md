---
title: Sửa nhanh một trang hoặc bài ngay trong cây
nav_title: Sửa nhanh
description: Mở ngăn Sửa nhanh để đổi tiêu đề, đường dẫn, ảnh bìa, trạng thái và SEO, rồi xuất bản, nhân bản, chia sẻ link xem trước hoặc xoá mục.
---

**Sửa nhanh** là ngăn trượt ra từ bên phải khi bạn bấm tiêu đề (hoặc nút bút chì) của một dòng trong cây. Nó gom các thiết lập hay đổi nhất của trang hoặc bài, nên bạn không phải mở trình soạn thảo đầy đủ chỉ để sửa một chữ trong tiêu đề.

Ở danh sách **Bài viết**, **Trang** hay **Tài liệu**, cùng các trường này nằm sau nút bánh răng (chú giải **Đường dẫn, SEO, ảnh đại diện**) trên thanh trên của cột bên phải. Xem [Viết và sửa ngay trong cột chi tiết](noi-dung-trinh-soan).

## Các thẻ trong ngăn

- **Cài đặt**: các trường bên dưới.
- **Nội dung (Markdown)**: soạn nội dung bằng Markdown. Thẻ này chỉ hiện khi bạn đã bật công cụ Markdown, xem [Soạn bằng Markdown](noi-dung-markdown).

Trong ngăn có **Lưu** (Ctrl+S), **Đóng** (Esc) và **Mở trình soạn đầy đủ**. Ở thẻ Markdown còn có nút **Chia đôi**: phóng to ngăn để soạn song song với bản xem trước. Có thay đổi chưa lưu mà đóng hoặc chuyển mục, Blueky sẽ hỏi lại.

## Các trường ở thẻ Cài đặt

Trường nào hiện phụ thuộc vào loại mục: trang chỉ có một phần, bài của Phễu nội dung có thêm vài ô.

| Trường | Có ở | Việc làm |
|---|---|---|
| **Tiêu đề** | Trang, bài | Tên hiển thị của mục |
| **Đường dẫn** | Trang, bài | Phần cuối của URL |
| **Mô tả (tóm tắt)** | Bài | Đoạn tóm tắt của bài |
| **Ảnh bìa** | Khi loại mục có ảnh đại diện | **Chọn ảnh bìa**, **Dùng làm ảnh bìa**, **Đổi ảnh**, **Gỡ ảnh** |
| **Hoặc video YouTube** | Bài | Video hiện ở đầu bài thay cho ảnh bìa; ảnh bìa vẫn dùng khi chia sẻ và trong danh sách bài |
| **Trạng thái** | Trang, bài | **Đã xuất bản**, **Nháp**, **Chờ duyệt**, **Riêng tư** |
| **Công cụ tìm kiếm (SEO)** | Khi site có plugin SEO | **Tiêu đề SEO** và **Mô tả meta**; để trống thì dùng tiêu đề và mô tả ở trên |
| **Bài liên quan** | Bài | Chọn các bài khác của Phễu nội dung; hiện ở cuối bài |
| **Phễu**, **Dẫn tới…**, **Trang sản phẩm** | Bài của phễu | Xem [Phễu nội dung](noi-dung-phieu-bai) |

Nếu chưa bật plugin SEO, ngăn báo "Chưa bật plugin SEO nên không có ô SEO". Dán link không phải YouTube vào ô video sẽ báo "Không phải link YouTube."

## Các nút trên dòng

Mỗi dòng có cụm nút thao tác. Nút nào hiện phụ thuộc vào trạng thái và quyền của bạn.

- **Sửa nhanh** (bút chì) và **Sửa bằng Markdown**.
- **Xem** (mục đã xuất bản) hoặc **Xem trước** (mục nháp), mở ở tab mới.
- **Nhân bản**: tạo bản nháp có tên kèm "(bản sao)", rồi mở ngay màn sửa của bản sao. Nút này chỉ có khi công tắc **Nhân bản trang, bài** đang bật trong **Cài đặt** › **Nâng cao** › **Dọn WordPress**.
- **Sao chép link xem trước công khai**: cho mục chưa xuất bản (nháp, chờ duyệt, hẹn giờ).
- **Xuất bản**: xuất bản mục nháp ngay trên dòng.
- **⋯ Thao tác khác**: **Lồng vào mục trên**, **Ra ngoài một cấp**, **Trang con** và **Xoá (chuyển vào thùng rác)**.

### Link xem trước công khai

Ai có link đều xem được mục trước khi xuất bản, không cần đăng nhập. Link hết hạn sau số ngày đặt ở công tắc **Link xem trước bản nháp** (**Cài đặt** › **Nâng cao** › **Dọn WordPress**, mặc định 30 ngày) và tự hết hạn ngay khi mục được xuất bản. Link không được công cụ tìm kiếm lập chỉ mục và không lưu trong bộ nhớ đệm. Mục riêng tư không bao giờ có link công khai. Bạn cần quyền sửa và quyền xuất bản mục đó mới tạo được link.

### Xoá một mục

Blueky hỏi "Chuyển … vào thùng rác?" và nói rõ khi mục có trang con đi cùng. Nếu trang đang giữ việc riêng (trang chủ, giỏ hàng…), câu hỏi kèm cảnh báo. Mục không bị xoá hẳn: khôi phục trong thùng rác ở [Danh sách dạng bảng](noi-dung-bang). Thông báo sau khi chuyển có liên kết **Mở thùng rác** dẫn thẳng tới tab thùng rác của bảng.

::: tip Hai người cùng sửa
Nếu người khác vừa sửa mục sau khi bạn mở ngăn, Blueky báo "Mục này vừa được sửa ở nơi khác" và đưa nút **Tải lại**. Tải lại rồi mới lưu để không ghi đè thay đổi của họ.
:::

## Bước tiếp theo

Nếu cần đổi nhiều mục, thử [kéo thả để sắp xếp cây](noi-dung-sap-xep) hoặc sửa cả dàn ý bằng [Markdown](noi-dung-markdown).
