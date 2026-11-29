---
title: Trạng thái và mức ưu tiên của phiếu hỗ trợ
nav_title: Trạng thái và ưu tiên
description: Bảng ý nghĩa 6 trạng thái và 4 mức ưu tiên, nhãn nhân viên và khách hàng thấy, và các lần phiếu tự đổi trạng thái.
---

Mỗi phiếu có một trạng thái và một mức ưu tiên. Nhân viên và khách hàng thấy nhãn hơi khác nhau, và một vài lần đổi trạng thái diễn ra tự động.

## Trạng thái

| Nhân viên thấy | Khách hàng thấy | Khi nào |
|:---|:---|:---|
| **Mới** | **Chờ phản hồi** | Khách hàng vừa gửi phiếu |
| **Đang xử lý** | **Đang xử lý** | Nhân viên chọn khi trả lời hoặc ở khung **Phiếu** |
| **Đã trả lời** | **Đã trả lời** | Mặc định sau khi nhân viên gửi trả lời |
| **Khách hàng đã trả lời** | **Chờ phản hồi** | Khách hàng trả lời thêm vào phiếu |
| **Tạm hoãn** | **Tạm hoãn** | Nhân viên chọn khi cần chờ thêm |
| **Đã hoàn thành** | **Đã hoàn thành** | Nhân viên đóng, khách hàng tự đóng, hoặc tự hoàn thành |

Trên thanh thẻ lọc, **Cần trả lời** gom hai trạng thái đang chờ nhân viên là **Mới** và **Khách hàng đã trả lời**. Ở cổng khách hàng, thẻ lọc cho trạng thái **Đã trả lời** tên là **Đã có trả lời**.

## Mức ưu tiên

**Thấp**, **Trung bình**, **Cao**, **Khẩn cấp**. Khách hàng chọn khi gửi yêu cầu (mặc định **Trung bình**), nhân viên đổi được ở khung **Phiếu**.

## Phiếu tự đổi trạng thái khi nào

- Khách hàng trả lời: phiếu thành **Khách hàng đã trả lời**. Nếu phiếu đang **Đã hoàn thành**, phiếu được mở lại và ghi vào **Lịch sử**.
- Nhân viên trả lời: phiếu thành trạng thái bạn chọn ở **Sau khi gửi, đặt trạng thái** (mặc định **Đã trả lời**).
- Khách hàng bấm **Đóng yêu cầu** ở cổng: phiếu thành **Đã hoàn thành** và nhân viên nhận email.
- Tự hoàn thành: phiếu **Đã trả lời** mà khách hàng im lặng quá số ngày đặt ở **Tự hoàn thành sau** (mặc định 3 ngày) được đóng, lịch sử ghi "Tự đóng: khách hàng không phản hồi sau N ngày". Việc này chạy mỗi giờ.

::: note Đóng nhầm thì sao
Khách hàng chỉ cần trả lời trên trang phiếu là phiếu mở lại, toàn bộ trao đổi trước được giữ. Email báo tự đóng cũng có nút **Mở lại phiếu**.
:::

## Bước tiếp theo

Đặt số ngày tự hoàn thành ở [quy tắc phiếu](ho-tro-khach-hang-quy-tac-phieu), hoặc xem cách đổi trạng thái khi trả lời ở [xử lý phiếu hỗ trợ](ho-tro-khach-hang-xu-ly-phieu).
