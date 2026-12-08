---
title: Báo cáo Labs về tốc độ và số đo
nav_title: Báo cáo Labs
description: Tab Báo cáo của Blueky Labs tổng hợp số thử nghiệm đang làm, chờ gộp, đã gộp, thời gian một vòng, tỉ lệ đo được và thư Labs; tải CSV hoặc copy cho AI.
---

Mục **Báo cáo** trả lời câu hỏi "Labs của chúng ta đang chạy tốt không": bao nhiêu thử nghiệm đã xong, mất bao lâu và bao nhiêu thử nghiệm có số đo thật. Mở nó ở ô chọn **Xem** của [danh sách](blueky-labs-danh-sach).

## Cách dùng

::: steps
@step Chọn khoảng thời gian
Bấm **7 ngày**, **30 ngày** hoặc **Tất cả**. Có thử nghiệm của nhiều addon thì chọn thêm addon ở ô lọc (mặc định **Tất cả addon**).

@step Đọc các ô số
Đọc ba nhóm bên dưới, từ trên xuống.

@step Xuất ra ngoài (nếu cần)
Bấm **Tải CSV** để lấy bảng số liệu, hoặc **Copy báo cáo cho AI** để dán số liệu và từng thử nghiệm dạng chữ cho AI và hỏi nên đổi gì.
:::

## Các phần của báo cáo

**Trạng thái**

- **Đang làm**: số thử nghiệm, kèm bao nhiêu đang bật và đã tắt.
- **Chờ gộp**: số đề nghị đang chờ và thời gian chờ của cái cũ nhất.
- **Đã gộp**: số đã gộp, chia theo addon.

**Tốc độ và số đo**

- **Một vòng · trung vị**: từ điểm lưu đầu tới **Đã gộp**, kèm vòng nhanh nhất và chậm nhất.
- **Chờ duyệt · trung vị**: từ **Gửi gộp** tới **Đã gộp**.
- **Có tỉ lệ đo được**: bao nhiêu thử nghiệm có tỉ lệ trên lượt xem, bao nhiêu chỉ đếm sự kiện, bao nhiêu chưa đo. Ô chuyển màu cảnh báo khi dưới một nửa có tỉ lệ.
- **Thư Labs đã gửi**: số thư đề nghị gộp và báo **Đã gộp**; cảnh báo khi nhiều thông báo dồn vào cùng một phút.

**Bảng và biểu đồ**

- **Đã gộp và kết quả**: mỗi dòng gồm **Thử nghiệm**, **Addon · loại**, **Một vòng**, **Điểm lưu**, **Kết quả đo**. Hiện 6 dòng vòng dài nhất; bấm **Xem đủ n thử nghiệm** để xem hết.
- **Thư Labs**: mỗi loại thư một thanh dài theo số thông báo.
- **Đang chờ duyệt**: thử nghiệm đang chờ, đã chờ bao lâu, gửi mấy lần, đã xem chưa.
- **Một vòng của từng thử nghiệm**: biểu đồ thanh có vạch trung vị.

Phần **Kết quả đo** chỉ có khi bạn đã [khai báo sự kiện chính](blueky-labs-do-ket-qua). Báo cáo cũng có thể dùng làm đề bài cho [Claude](blueky-labs-claude).
