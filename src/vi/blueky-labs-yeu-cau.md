---
title: Gửi yêu cầu và ghi chú cho người gộp
nav_title: Yêu cầu và ghi chú
description: Nhờ người gộp làm một tính năng hoặc sửa lỗi ngay trong Blueky Labs, theo dõi qua tab Đang chờ, Đang xử lý, Đã xong và lưu ghi chú Markdown.
---

Trang **Yêu cầu** thay cho tài liệu dài hay tin nhắn rời rạc: bạn ghi việc cần làm, người gộp nhận email, nhận làm và đánh dấu xong ngay tại đây, bạn lại nhận email báo xong. Mở trang bằng nút **Yêu cầu** trên thanh trên của Labs.

## Cách dùng

::: steps
@step Tạo yêu cầu
Bấm **Yêu cầu mới**. Điền **Cần làm gì** (bắt buộc), chọn **Plugin liên quan** (mặc định **Chưa rõ**), thêm **Chi tiết**, **Link trang** và **Ảnh** (tối đa 6 ảnh chụp màn hình).

@step Gửi
Bấm **Gửi** kèm tên người gộp. Người gộp nhận email; chưa đặt email thì Labs báo đã lưu nhưng chưa có ai nhận mail. Email có tiêu đề bắt đầu bằng **[Blueky]**. Nếu site không gửi được email, yêu cầu vẫn được lưu và Labs báo lỗi kèm lời nhắc kiểm tra cài đặt gửi mail (SMTP) của site.

@step Theo dõi
Yêu cầu nằm ở tab **Đang chờ**. Khi người gộp bấm **Nhận làm** nó sang **Đang xử lý**, khi bấm **Xong** nó sang **Đã xong** và bạn nhận email.
:::

Ô **Chi tiết** có sẵn khung gợi ý (hiện tượng, cách gặp lỗi, nguyên nhân, gợi ý sửa) để bạn điền nhanh.

## Các tab

| Tab | Nội dung |
|---|---|
| **Đang chờ (n)** | Yêu cầu chưa ai nhận |
| **Đang xử lý (n)** | Yêu cầu đã có người nhận làm |
| **Đã xong (n)** | Yêu cầu xong, kèm **Đã sửa ở** phiên bản nếu có |
| **Ghi chú (n)** | Ghi chú Markdown chung, xem bên dưới |

## Nút trên từng yêu cầu

- **Nhận làm**: chuyển sang **Đang xử lý** để người khác khỏi làm đè (chỉ với yêu cầu của người khác).
- **Về chờ**: trả yêu cầu về **Đang chờ**.
- **Xong**: đánh dấu xong và gửi email cho người gửi. Ở tab **Đang xử lý**, hộp xác nhận cho nhập ghi chú và chọn **Đã sửa ở phiên bản**, hoặc **Xong, không ghi phiên bản**.
- **Mở lại**: đưa yêu cầu đã xong về hàng chờ.
- **Đã gửi** (mờ): yêu cầu của chính bạn, bạn không tự đánh dấu xong được.
- **Copy**: copy yêu cầu để dán vào LLM; trên thanh trên có nút copy cả tab đang xem.

Có thể tích nhiều dòng rồi bấm **Nhận làm các mục đã chọn**, **Về chờ** hoặc **Xong**; yêu cầu của chính bạn được bỏ qua. Khi đánh dấu xong cả đợt ở tab **Đang xử lý**, hộp **Ghi chú cho đợt này** lưu một ghi chú ở tab **Ghi chú** kèm mã các yêu cầu đã chọn.

## Ghi chú

Tab **Ghi chú** là nơi lưu việc cần nhớ: ô **Ghi chú mới** nhận Markdown (tối đa 20000 ký tự), bấm **Lưu ghi chú**. Mọi quản trị viên Blueky đều thấy và không có email nào được gửi. Mỗi ghi chú có **Copy**, **Gán yêu cầu** (chọn yêu cầu liên quan rồi **Lưu liên kết**), **Sửa** và **Xoá** (xoá không hoàn tác được, yêu cầu đã gán vẫn giữ).

Yêu cầu thường là việc ngoài [thử nghiệm](blueky-labs-tong-quan): tính năng mới, lỗi cần sửa. Với thay đổi bạn đã thử xong, dùng [Gửi gộp](blueky-labs-gop-vao-addon).
