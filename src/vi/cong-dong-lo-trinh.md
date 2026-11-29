---
title: Trang Lộ trình bằng shortcode bkc_roadmap
nav_title: Trang Lộ trình
description: Dựng trang Lộ trình cho thành viên với các chặng, phần thưởng theo cấp, việc tiếp theo và người đồng hành bằng shortcode bkc_roadmap.
---

Trang **Lộ trình** cho thành viên thấy mình đang ở chặng nào, mỗi cấp mở gì và việc tiếp theo là gì. Bạn viết nội dung ở tab **Lộ trình** của **Gamify**, rồi đặt shortcode `[bkc_roadmap]` vào một trang WordPress. Không cần bật khối nào ở Trải nghiệm.

## Cách dùng

::: steps
@step Tạo trang chứa shortcode
Tạo một trang WordPress, dán `[bkc_roadmap]`. Shortcode cũ `[hxn_lo_trinh]` vẫn chạy.

@step Khai báo trang
Vào **Blueky › Cộng đồng › Gamify**, tab **Lộ trình**, mục **Trang Lộ trình**: điền **Trang Lộ trình** (link của trang vừa tạo), **Tiêu đề** (mặc định "Lộ trình của bạn"), **Lời dẫn**, **Dòng cuối bản đồ** và **Lời mời người lạ** (cho người chưa đăng nhập xem trang).

@step Viết các chặng
Mục **Chặng, phần thưởng**, ô **Các chặng**: mỗi dòng `Tên | nhận được | mở khi | cấp | slug khoá học | link | nhãn phụ`. Chặng cuối là Đích.

@step Phần thưởng theo cấp và việc tiếp theo
**Mỗi cấp mở gì**: `số cấp | mở gì`. **Việc tiếp theo theo chặng**: `số chặng | tiêu đề | mô tả | chữ nút | link`.

@step Thêm người đồng hành
Mục **Người đồng hành**: **Người đồng hành** (`tên tài khoản | tên hiện`) và **Ghi chú người đồng hành** (một câu dưới danh sách). Bấm **Lưu**.
:::

## Thành viên thấy gì

Trang hiện **Lộ trình của bạn**, **Bản đồ N chặng** (N là số chặng bạn khai) kèm việc tiếp theo của chặng đầu, trong đó có **Lên cấp tiếp theo** khi bạn đã khai **Việc cuối** ở tab **Khoá nhập môn**, và khung **Cùng đi với bạn** cho người đồng hành. Chặng gắn với cấp cần có cấp độ từ FluentCommunity Pro, xem [Gamify và cấp độ](cong-dong-cap-do).

::: note Lộ trình trong bài học
Dải Lộ trình ở đầu bài học của khoá nhập môn là phần của [Chào mừng và khoá nhập môn](cong-dong-chao-mung), không cần shortcode.
:::

## Bước tiếp theo

Đi thử trang như một người mới bằng [Hành trình](cong-dong-hanh-trinh), hoặc đặt shortcode khác ở [Shortcode số liệu](cong-dong-shortcode).
