---
title: Dịch trang bằng AI thành bản nháp
nav_title: Dịch bằng AI
description: Kết nối AI, đặt giọng văn và model, rồi dịch trang thành bản nháp theo từng phần; biết cách tiếp tục khi lỗi và dịch lại bản nháp.
---

Nút **Dịch bằng AI** tạo một bản nháp đã dịch của trang để bạn đọc lại rồi mới đăng. AI chỉ chạy khi bạn bấm và không bao giờ tự đăng.

## Điều kiện để dùng

AI dịch cần WordPress 7.0 trở lên (có sẵn AI Client), AI không bị tắt trên site, và có nhà cung cấp AI chạy trên site (plugin nhà cung cấp cùng khoá API, cài ở trang Connectors của WordPress). Việc nối Claude từ claude.ai để Claude sửa site là chiều khác; nó không cấp AI cho site tự dịch.

Mục **AI dịch giúp** ở trang **Đa ngôn ngữ** cho biết tình trạng: **Sẵn sàng** (kèm tên nhà cung cấp) hoặc **Chưa kết nối**, cùng link **Kết nối AI** và **Cài đặt AI**. Khi chưa sẵn sàng, mục này nói lý do cụ thể, ví dụ đã có plugin nhưng chưa nhập khoá API.

## Các tuỳ chọn

| Nhãn | Chỗ | Việc nó làm |
|---|---|---|
| **Giọng văn và tên cần giữ** | AI dịch giúp | Dặn thêm cho AI (tối đa 4000 ký tự), ví dụ "giọng ấm, thân thiện, giữ nguyên tên thương hiệu". Điền sẵn từ Hồ sơ thương hiệu; sửa rồi bấm **Lưu** |
| **Model AI dùng để dịch** | Nâng cao | Chọn một model trong danh sách, hoặc để **Tự động (mặc định của nhà cung cấp)**. Chưa kết nối AI thì gõ tên model |

Ngoài lời dặn của bạn, addon có sẵn chuẩn dịch chung: giữ đúng sự thật, tên, số, giá và link; câu ngắn, từ thông dụng; giữ nguyên cấu trúc đoạn, tiêu đề, danh sách. Phần chuẩn này không sửa trong giao diện.

## Cách dùng

::: steps
@step Kiểm tra AI
Ở trang **Đa ngôn ngữ**, mở **AI dịch giúp** và chắc là thấy **Sẵn sàng**. Chưa thì bấm **Kết nối AI**.

@step Dặn giọng văn
Sửa **Giọng văn và tên cần giữ** nếu cần, bấm **Lưu**.

@step Bấm Dịch bằng AI
Mở bài ở ngôn ngữ chính, trong hộp **Ngôn ngữ** bấm **Dịch bằng AI** cạnh ngôn ngữ cần có.

@step Đợi và đọc lại
Màn sửa hiện "Đang dịch… phần x/y" cùng thanh tiến độ. Xong trang tự tải lại; đọc bản nháp, sửa và đăng.
:::

## AI dịch những gì

Tiêu đề, tóm tắt và nội dung (giữ nguyên khối, thẻ HTML, shortcode, link), cả chữ trong `alt`, `title`, `aria-label`, `placeholder`. AI cũng dịch tiêu đề SEO, mô tả SEO, tiêu đề và mô tả mạng xã hội (SEOPress, Yoast, Rank Math) và gợi ý slug ngắn bằng ngôn ngữ đích. Link nội bộ tới bài đã có bản đã đăng ở ngôn ngữ đích được đổi sang bản đó; chưa có thì giữ nguyên.

Việc dịch chạy nền theo từng phần (tối đa khoảng 3500 ký tự mỗi phần) nên không bị host cắt giữa chừng. Rời trang khi đang dịch sẽ có cảnh báo.

Một số giới hạn để an toàn:

- Chỉ người được đọc bài gốc mới dịch được bài đó; bài riêng tư không được gửi cho AI.
- Người không phải quản trị có hạn mức 200 phần mỗi ngày; quản trị viên không bị giới hạn. Hết hạn mức, thử lại vào ngày mai hoặc nhờ quản trị viên.
- Bản dịch làm rơi shortcode, giá trị hay liên kết của bản gốc bị từ chối thay vì lưu, và các trường bí mật (mật khẩu, khoá) không được chép sang.
- Sau 6 lỗi liên tiếp, addon dừng gọi AI để khỏi tốn thêm; bấm **Tiếp tục** để chạy lại.
- Bản dịch AI dở dang được dọn khi bài được đăng.

## Khi AI gặp lỗi

| Bạn thấy | Làm gì |
|---|---|
| "AI chưa dịch xong: …" | Bấm **Tiếp tục từ phần %d** để chạy tiếp từ phần lỗi (các phần đã dịch được giữ nếu bài gốc chưa đổi), hoặc **Thử lại AI** để dịch lại từ đầu |
| "Mất kết nối. Tải lại trang để chạy tiếp." | Bấm **Tải lại** |
| "AI trả lời không đọc được. Thử lại." | Bấm **Thử lại AI** |
| "Chưa kết nối AI." | Làm theo mục **AI dịch giúp** |

Trên bản nháp có nguồn, **Dịch lại bằng AI** dịch lại từ bản gốc, nhưng sẽ ghi đè tiêu đề, tóm tắt và nội dung của bản nháp (có hỏi xác nhận). Bản đã đăng không bị ghi đè. Lỗi từ nhà cung cấp AI hiện nguyên văn tiếng Anh sau "AI chưa dịch xong:".

## Tiếp theo

Xem cách bản nháp nằm trong nhóm bản dịch ở [tạo và quản lý bản dịch](da-ngon-ngu-ban-dich). Lần đầu dùng, [hướng dẫn 5 màn](da-ngon-ngu-bat-dau) dịch sẵn trang chủ giúp bạn.
