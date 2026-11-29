---
title: Xem thử, sửa và quay lại bản cũ của thử nghiệm
nav_title: Xem thử và quay lại
description: Trang chi tiết một thử nghiệm: xem thử trên máy tính và điện thoại, xem từng lần lưu, quay lại bản cũ, ghi chú quan sát và đánh dấu đã gộp.
---

Bấm tên một thử nghiệm trong [danh sách](blueky-labs-danh-sach) để mở trang chi tiết. Đây là nơi bạn xem thử, sửa, quay lại bản cũ, ghi chú và quyết định số phận của thử nghiệm.

## Cách dùng

::: steps
@step Xem thử
Ở thanh **Xem thử**, điền trang có thử nghiệm (sửa rồi bấm **Mở** hoặc Enter), rồi bấm **Máy tính** để mở tab mới hoặc **Điện thoại** để xem khung 390px ngay trong trang.

@step Sửa mã
Bấm **Sửa** ở đầu trang, đổi mã, ghi **Mô tả thay đổi** rồi bấm **Lưu**. Mỗi lần lưu thành một điểm lưu mới.

@step Ghi chú
Gõ quan sát, kết quả hoặc quyết định vào ô ngay dưới đầu trang rồi bấm **Ghi chú**.

@step Quyết định
Không hiệu quả thì bấm **Tắt**. Hiệu quả thì [gửi gộp](blueky-labs-gop-vao-addon).
:::

## Đầu trang

Đầu trang có tên, nhãn trạng thái, addon (kèm phiên bản đang cài), nguồn, số thử nghiệm và số bản (ví dụ `#123 · v4`). Các nút:

- **Tắt** / **Bật**: dừng hoặc chạy lại mã.
- **Đã gộp**: mở ô **Đã gộp vào (addon, phiên bản)**; bấm **Tắt và đánh dấu đã gộp** khi mã đã nằm trong addon.
- **Gửi gộp** / **Gửi lại**, và **Cần sửa** dành cho người gộp (xem [Gửi gộp](blueky-labs-gop-vao-addon)).
- **Sửa**, và liên kết **Điều kiện ở FluentSnippets** để đặt điều kiện, vị trí chạy, ưu tiên.
- **Copy cho LLM** và **Đầy đủ**: dành cho người gộp; bản đầy đủ thêm diff và câu lệnh từng bản.

Dòng **Bàn giao** bên dưới cho biết ai gửi lúc nào, ai đã xem, đã thử ở đâu, lý do cần sửa và gộp vào đâu; nút **Copy bản đã gửi** copy đúng văn bản như lúc gửi.

## Thanh Xem thử

Ngoài **Máy tính** và **Điện thoại**, nếu site có Blueky Community, thanh có thêm **Như khách** (mở trang như khách chưa đăng nhập) và **Như thành viên**. Không có thì thanh nhắc mở trang ở cửa sổ ẩn danh để xem như khách.

## Thay đổi và quay lại bản cũ

Khung **Thay đổi (n)** liệt kê từng lần lưu: số bản `v…`, mô tả, người lưu (kèm "Claude" nếu lưu qua MCP), thời gian, số dòng thêm (+) và bỏ (−), và diff từng tệp. Ở mọi bản cũ có nút **Quay lại bản này**: Labs tạo một bản mới giống bản đó, lịch sử không mất.

## Khi gộp

Khung gấp **Khi gộp** hiện khi máy đọc mã tìm thấy chỗ nên sửa trước khi đưa vào addon, ví dụ đường dẫn trang riêng của site, tên thương hiệu, màu ghi cứng, đếm của Labs (`bkLab.track`), REST `bk-lab/v1`, `html:has(…)` làm chậm trang. Cùng nội dung này có trong **Copy cho LLM**.

## Ghi chú và trạng thái

Khung cuối trang là nhật ký: giờ, người, nội dung ghi chú và các lần đổi trạng thái, gửi gộp, cần sửa. Khung **Đo kết quả** ở giữa trang: xem [Đo kết quả](blueky-labs-do-ket-qua).

::: tip Bật lại sau khi tắt
Khi bật một thử nghiệm đã tắt, Labs hỏi xác nhận vì mã sẽ chạy cho mọi người ngay. Thử nghiệm đã gộp hoặc đã cất không còn nút Tắt/Bật.
:::
