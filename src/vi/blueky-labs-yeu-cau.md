---
title: Gửi yêu cầu và ghi chú cho người gộp
nav_title: Yêu cầu và ghi chú
description: Nhờ người gộp làm một tính năng hoặc sửa lỗi ngay trong Blueky Labs, theo dõi qua các mục Đang chờ, Đang xử lý, Đã xong, Từ chối và lưu ghi chú Markdown.
---

Trang **Yêu cầu** thay cho tài liệu dài hay tin nhắn rời rạc: bạn ghi việc cần làm, người gộp nhận email, nhận làm và đánh dấu xong ngay tại đây, bạn lại nhận email báo xong. Mở trang bằng tab **Yêu cầu** ở đầu trang Labs.

## Cách dùng

::: steps
@step Tạo yêu cầu
Bấm **Yêu cầu mới** (nút ở đầu trang Labs, cạnh **Thử nghiệm mới**). Điền **Cần làm gì** (bắt buộc), chọn **Plugin liên quan** (mặc định **Chưa rõ**), thêm **Chi tiết**, **Link trang** và **Ảnh** (tối đa 6 ảnh chụp màn hình).

@step Gửi
Bấm **Gửi** kèm tên người gộp. Người gộp nhận email; chưa đặt email thì Labs báo đã lưu nhưng chưa có ai nhận mail. Email có tiêu đề bắt đầu bằng **[Blueky]**. Nếu có nhiều yêu cầu cùng lúc, Labs gộp chúng thành một email tổng hợp cho mỗi người nhận, gửi chậm nhất 5 phút sau. Nếu site không gửi được email, yêu cầu vẫn được lưu và Labs báo lỗi kèm lời nhắc kiểm tra cài đặt gửi mail (SMTP) của site.

@step Theo dõi
Yêu cầu nằm ở mục **Đang chờ**. Khi người gộp bấm **Nhận làm** nó sang **Đang xử lý**, khi bấm **Xong** nó sang **Đã xong** và bạn nhận email.
:::

Ô **Chi tiết** có sẵn khung gợi ý (hiện tượng, cách gặp lỗi, nguyên nhân, gợi ý sửa) để bạn điền nhanh.

## Các mục xem

Ô chọn **Xem** ở đầu trang Yêu cầu có các mục sau.

| Mục | Nội dung |
|---|---|
| **Đang chờ (n)** | Yêu cầu chưa ai nhận |
| **Đang xử lý (n)** | Yêu cầu đã có người nhận làm |
| **Đã xong (n)** | Yêu cầu xong, kèm **Đã sửa ở** phiên bản nếu có |
| **Từ chối (n)** | Yêu cầu bị từ chối kèm lý do |
| **Ghi chú (n)** | Ghi chú Markdown chung, xem bên dưới |
| **Thùng rác (n)** | Yêu cầu đã xoá, khôi phục được trong 30 ngày |

## Nút trên từng yêu cầu

- **Nhận làm**: chuyển sang **Đang xử lý** để người khác khỏi làm đè (chỉ với yêu cầu của người khác).
- **Về chờ**: trả yêu cầu về **Đang chờ**.
- **Xong**: đánh dấu xong và gửi email cho người gửi. Ở mục **Đang xử lý**, hộp xác nhận cho nhập ghi chú và chọn **Đã sửa ở phiên bản**, hoặc **Xong, không ghi phiên bản**.
- **Từ chối**: bấm rồi nhập lý do (bắt buộc) trong hộp **Từ chối yêu cầu này**; người gửi nhận email kèm lý do và yêu cầu sang mục **Từ chối**. Yêu cầu của chính bạn thì chỉ người gộp từ chối được.
- **Sửa** (biểu tượng bút) và **Xoá**: sửa nội dung yêu cầu, hoặc chuyển nó vào thùng rác (hộp xác nhận nhắc khôi phục được trong 30 ngày).
- **Mở lại**: đưa yêu cầu đã xong về hàng chờ.
- **Đã gửi** (mờ): yêu cầu của chính bạn, bạn không tự đánh dấu xong được.
- **Copy**: copy yêu cầu để dán vào LLM; có nút copy cả mục đang xem (khi bật ở tab **Cài đặt** của Labs).

Có thể tích nhiều dòng rồi bấm **Nhận làm các mục đã chọn**, **Về chờ** hoặc **Xong**; yêu cầu của chính bạn được bỏ qua. Khi đánh dấu xong cả đợt ở mục **Đang xử lý**, hộp **Ghi chú cho đợt này** lưu một ghi chú ở mục **Ghi chú** kèm mã các yêu cầu đã chọn.

## Ghi chú

Mục **Ghi chú** là nơi lưu việc cần nhớ: ô **Ghi chú mới** nhận Markdown (tối đa 20000 ký tự), bấm **Lưu ghi chú**. Mọi quản trị viên Blueky đều thấy và không có email nào được gửi. Mỗi ghi chú có **Copy**, **Gán yêu cầu** (chọn yêu cầu liên quan rồi **Lưu liên kết**), **Sửa** và **Xoá** (xoá không hoàn tác được, yêu cầu đã gán vẫn giữ).

Yêu cầu thường là việc ngoài [thử nghiệm](blueky-labs-tong-quan): tính năng mới, lỗi cần sửa. Với thay đổi bạn đã thử xong, dùng [Gửi gộp](blueky-labs-gop-vao-addon).
