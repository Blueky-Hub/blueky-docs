---
title: Điền nhanh hồ sơ bằng AI từ văn bản hoặc link
nav_title: Điền nhanh bằng AI
description: Dán văn bản, link trang giới thiệu hoặc quét chính site để AI điền nháp hồ sơ thương hiệu. Bạn xem lại từng ô rồi mới bấm Lưu; AI không tự ghi.
---

**Điền nhanh bằng AI** đọc nguồn bạn đưa (văn bản dán vào, link, hoặc chính site này) và điền nháp vào các ô của hồ sơ. Kết quả chỉ nằm trên form: bạn xem lại, sửa bằng lời của mình rồi bấm **Lưu Hồ sơ thương hiệu**, AI không ghi thẳng vào hồ sơ. AI chỉ lấy điều có trong nguồn; ô không có dữ liệu để trống.

## Trước khi dùng: bật chế độ nâng cao và có khoá API AI

AI là công cụ nâng cao: nút **Điền nhanh bằng AI** trong hộp hướng dẫn và mục **Cài đặt AI** chỉ hiện khi bạn bật **Chế độ nâng cao** (**Markdown và AI**). Cách bật ở [Soạn bằng Markdown](noi-dung-markdown).

Nút này dùng AI Client của WordPress, nên cần một khoá API trong **Cài đặt AI** (Anthropic, Google hoặc OpenAI); mọi plugin trên site dùng chung khoá này. Chưa có khoá thì hộp hiện **Cần khoá API AI trước** với nút **Mở Cài đặt AI** và **Để sau**. Chưa có khoá cũng được: kết nối Claude với site qua [MCP](thuong-hieu-mcp) rồi nhờ Claude điền hồ sơ.

## Cách dùng

::: steps
@step Mở hộp
Ở khung **Hướng dẫn nhanh** bên phải, hoặc trong hộp hướng dẫn khi mở hồ sơ, bấm **Điền nhanh bằng AI**.

@step Chọn phạm vi
Ở **Điền cho**, chọn **Bước đang mở** hoặc **Cả 4 bước**. Cả 4 bước gọi AI một lần cho mọi ô, đỡ tốn hạn mức.

@step Đưa nguồn
Dán nội dung vào **Dán văn bản** (hồ sơ năng lực, trang giới thiệu, ghi chú sản phẩm, bản [mẫu hồ sơ](thuong-hieu-mau-nhap-xuat) đã điền), và/hoặc dán link vào ô link (mỗi dòng một link, tối đa 3). Chọn **Quét cả site này (trang, bài, chân trang)** nếu muốn AI đọc site. Để trống cả hai thì AI tự quét site.

@step Chọn có thay chữ cũ không
Chọn **Thay cả ô đã có chữ** nếu muốn ghi đè ô đã có nội dung. Không chọn thì chỉ ô trống được điền.

@step Đọc & điền, rồi xem lại
Bấm **Đọc & điền**. Khi xong, trang báo "AI đã điền … ô từ …". Kiểm từng ô, sửa lại rồi **Lưu Hồ sơ thương hiệu**.
:::

## AI điền những ô nào

| Bước | Ô AI điền |
|---|---|
| Bạn là ai | Tên thương hiệu, slogan, mô tả site, giới thiệu nhanh, trang giới thiệu, và phần người tạo (tên, vai trò, giới thiệu, chứng nhận, liên kết, trang giới thiệu cá nhân) |
| Bán gì, cho ai | Tên sản phẩm, trạng thái, người mua nhận được gì, khách hàng mục tiêu, không dành cho, nỗi đau, điểm khác biệt, câu chuyện thật, trang bán hàng |
| Website & liên hệ | Tài liệu hướng dẫn, email, điện thoại, địa chỉ |

Bước Thiết kế (logo, màu) không do AI điền.

## Nếu AI báo lỗi

| Thông báo | Làm gì |
|---|---|
| **Khoá AI đã hết hạn mức** | Khoá miễn phí có hạn mức nhỏ: đợi một lúc, bật thanh toán cho khoá, hoặc thêm khoá nhà cung cấp khác ở Cài đặt AI |
| **Khoá AI bị từ chối** | Kiểm tra lại khoá ở Cài đặt AI |
| **Máy chủ AI đang quá tải** | Thử lại sau một phút |
| **AI trả lời quá lâu** | Điền từng bước một, hoặc bỏ chọn "Quét cả site này" |
| **Không đọc được câu trả lời của AI** | Thử lại, hoặc điền từng bước một |
| **Đã gọi AI quá nhiều trong một giờ qua. Thử lại sau.** | Mỗi người có hạn mức 60 lượt gọi AI mỗi giờ; đợi rồi thử lại, hoặc điền cả 4 bước trong một lần |
| **Link trả lỗi …** hoặc **Trang gần như không có chữ đọc được** | Facebook, LinkedIn và trang cần đăng nhập chặn việc đọc: copy nội dung rồi dán vào ô văn bản |

::: caution Đây chỉ là bản nháp
Đọc lại và viết lại bằng lời của bạn trước khi dùng. Dán bản mẫu đã điền cho AI giữ đúng thứ tự (ví dụ các điểm dừng của tour) tốt hơn văn bản tự do.
:::

Muốn có mẫu để điền sẵn, xem [mẫu hồ sơ và xuất, nhập](thuong-hieu-mau-nhap-xuat). Xem lại các ô vừa điền ở [bước 1](thuong-hieu-ban-la-ai).
