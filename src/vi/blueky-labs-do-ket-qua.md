---
title: Đo kết quả của một thử nghiệm trong Labs
nav_title: Đo kết quả
description: Khai báo sự kiện chính, phần trăm khách thấy thử nghiệm, mốc trước khi bật và hạn đo, rồi so nhóm có thử nghiệm với nhóm đối chứng.
---

Khung **Đo kết quả** trên trang chi tiết cho bạn biết thử nghiệm có làm tăng điều bạn muốn hay không, thay vì chỉ cảm giác. Labs đếm lượt xem và số lần xảy ra một sự kiện, rồi so nhóm khách thấy thử nghiệm với nhóm đối chứng.

## Cách dùng

::: steps
@step Mở Cách đo
Ở trang chi tiết, mở mục **Cách đo** trong khung **Đo kết quả** (mục tự mở khi chưa đặt sự kiện chính).

@step Đặt các ô
Điền **Sự kiện chính** (tên sự kiện mà mã đếm), **Mốc trước khi bật** (một câu mô tả số liệu trước đó) và **Đo đến ngày**. Muốn có nhóm đối chứng, đặt **Khách thấy thử nghiệm** (%) dưới 100.

@step Lưu cách đo
Bấm **Lưu cách đo**. Đổi phần trăm thì so sánh bắt đầu lại từ đầu.

@step Đọc kết quả
Khung hiện số lượt xem của hai nhóm và từng sự kiện: số lần, tỉ lệ trên lượt xem và chênh lệch.
:::

## Các ô trong Cách đo

| Ô | Ý nghĩa |
|---|---|
| **Khách thấy thử nghiệm** | Phần trăm khách thấy thử nghiệm (1 đến 100); phần còn lại là nhóm đối chứng |
| **Sự kiện chính** | Tên sự kiện bạn muốn tăng, ví dụ `bam-tham-gia` |
| **Đo đến ngày** | Hết ngày này thử nghiệm có nhãn **Hết hạn đo** và Labs nhắc bạn quyết định giữ, sửa hay tắt |
| **Mốc trước khi bật** | Ví dụ: 2/10 bài nộp được góp ý trong 24 giờ |

## Mã phải đếm thì mới có số

Labs chỉ so được khi mã của bạn gọi các hàm đo:

- `bkLab.view(số)` khi phần thử nghiệm hiện ra, cho cả hai nhóm.
- `bkLab.track(số, 'ten-su-kien')` ở thao tác bạn muốn tăng.
- Khi có nhóm đối chứng (dưới 100%): JS bọc phần thay đổi trong `if (bkLab.on(số)) { … }`, còn CSS bắt đầu mỗi quy tắc bằng `html.bkl-on-số`.

Khung đo sẽ nhắc từng điều còn thiếu, ví dụ **Chưa đếm lượt xem nên chưa có tỉ lệ** hay **Nhóm đối chứng vẫn chạy JS**. Nhờ Claude viết mã đã có sẵn các lệnh này, xem [câu lệnh mẫu](blueky-labs-claude).

::: note Khi nào kết luận được
Labs chỉ báo kết luận khi mỗi nhóm có ít nhất 100 lượt xem; trước đó khung ghi **Chưa đủ dữ liệu**. Mỗi nhóm đếm tối đa 20 tên sự kiện khác nhau mỗi ngày, tên sự kiện dài tối đa 40 ký tự. Quản trị viên xem site không được tính vào số liệu.
:::

Khi thử nghiệm đã có số, hãy [gửi gộp](blueky-labs-gop-vao-addon) hoặc ghi quyết định vào ô ghi chú; số tổng hợp của mọi thử nghiệm nằm ở [Báo cáo](blueky-labs-bao-cao).
