---
title: Gamify và cấp độ mở khoá tính năng
nav_title: Cấp độ mở khoá
description: Đặt cấp để thành viên đăng bài, nhắn tin riêng, mở khoá học miễn phí, xem hộp nói còn thiếu bao nhiêu điểm và hạng trên Bảng xếp hạng.
---

Tab **Quy tắc cấp** của trang **Gamify** quyết định thành viên cần lên cấp nào để đăng bài, nhắn tin riêng hoặc học một khoá miễn phí, và hộp mở khoá nói gì khi họ chưa đủ điểm. Cấp độ lấy từ Bảng xếp hạng của FluentCommunity Pro.

Mở bằng **Blueky › Cộng đồng › Gamify**. Trang này chỉ đặt nội dung; bật các khối dùng nó ở [Trải nghiệm](cong-dong-trai-nghiem), tab **Người lạ & bán khoá**, cụm **Chào mừng & lên cấp**.

## Cách dùng

::: steps
@step Kiểm tra cấp độ có sẵn
Nếu trang báo "Chưa có cấp độ", site chưa bật bản Pro của cổng hoặc Bảng xếp hạng (Leaderboard) đang tắt trong Cài đặt cổng. Bật rồi tải lại trang. Bạn vẫn gõ được dạng `level_N` (ví dụ `level_7`).

@step Đặt cấp đăng bài và nhắn tin
Ở mục **Đăng bài theo cấp** chọn **Đăng bài từ cấp**; ở **Nhắn tin theo cấp** chọn **Nhắn tin riêng từ cấp**. Lựa chọn **Không giới hạn** là không đặt cấp.

@step Viết lời nhắc
Điền **Mẹo lên cấp nhanh**, **Nút trong hộp Đăng bài**, **Mẹo cho Nhắn tin**, **Cách tính điểm** (một câu, ví dụ "Mỗi lượt thích bạn nhận là 1 điểm").

@step Khai báo khoá có ổ khoá
Ở **Khoá học có ổ khoá** mỗi dòng viết `slug khoá | cấp mở miễn phí | giá`, ví dụ `khoa-a | level_7 | 9.999.000`. Để trống cấp nếu khoá chỉ bán, trống giá nếu không bán. Khoá đã có dòng ở **Sản phẩm của khoá** thì giá lấy từ sản phẩm, không lấy ở ô này.

@step Gắn khoá với sản phẩm Blueky Lite (tuỳ chọn)
Ở **Sản phẩm của khoá** mỗi dòng viết `slug khoá | ID sản phẩm Blueky Lite | cách vào`, ví dụ `khoa-a | 123 | mua`. Cách vào là `mua` (sản phẩm phải **Đang bán**), `ung-tuyen` (sản phẩm **Ngừng bán**, nút trỏ tới trang ứng tuyển ở **Màn hình khoá**), `level_N` (mở miễn phí ở cấp N) hoặc `mien-phi` (không khoá). Giá, chu kỳ và phí một lần lấy từ sản phẩm. Nếu chữ gõ tay ở các ô khác lệch sản phẩm, trang báo đỏ "Chữ gõ tay khác sản phẩm": sửa ở sản phẩm.

@step Lưu
Bấm **Lưu**.
:::

## Các mục trong tab Quy tắc cấp

| Mục | Ô | Dùng cho |
|:---|:---|:---|
| Đăng bài theo cấp | Đăng bài từ cấp, Nhóm đăng bài chính, Mẹo lên cấp nhanh, Nút trong hộp Đăng bài | Khối **Đăng bài mở theo cấp** |
| Nhắn tin theo cấp | Nhắn tin riêng từ cấp, Mẹo cho Nhắn tin | Khối **Nhắn tin mở theo cấp** |
| Hộp mở khoá | Cách tính điểm, Danh mục khoá trả phí | Khối **Hộp mở khoá theo cấp** |
| Khoá học có ổ khoá | Khoá học có ổ khoá | Hộp mở khoá, Khoá trả phí, Chào mừng, Lộ trình |

Ô **Nhóm đăng bài chính** nhận slug nhóm: ai đã đăng được ở nhóm đó thì coi như đã mở khoá. Khoá có danh mục chứa từ ở **Danh mục khoá trả phí** (ví dụ Pro) tự có ổ khoá.

::: caution Quyền thật vẫn ở FluentCommunity
Cấp ở đây chỉ làm hộp nhắc hiện ra thay vì ô soạn trống. Quyền đăng bài thật vẫn đặt trong cài đặt nhóm của cổng; nhắn tin riêng thì đặt cùng số điểm ở Cài đặt cổng › Tin nhắn.
:::

## Ba khối thành viên thấy

- **Đăng bài mở theo cấp**: chưa đủ cấp mà bấm **Đăng bài** thì hiện hộp "Đăng bài mở khoá ở Cấp N" với số điểm còn thiếu.
- **Nhắn tin mở theo cấp**: chưa đủ cấp mà nhắn người chưa từng trò chuyện thì hiện hộp mở khoá.
- **Hộp mở khoá theo cấp**: dòng Mở khoá ở Bảng xếp hạng thành link, khoá học có ổ khoá và giá, hộp báo còn bao nhiêu điểm.

## Bảng xếp hạng dễ đọc và hạng của bạn

Bật khối **Bảng xếp hạng dễ đọc** (cụm **Chào mừng & lên cấp**) để ẩn người 0 điểm, tô dòng của bạn và hiện **Hạng của bạn** kèm số điểm còn thiếu để vào top 10. Hạng tính theo điểm mọi thời gian: điểm cao hơn đứng trên, bằng điểm thì cùng hạng. Quản trị trang, quản trị cộng đồng và tài khoản Xem như không có tên trên bảng nên không tính hạng. Ô **Bài cách tăng điểm** ở Trải nghiệm là link hiện dưới Hạng của bạn.

## Bước tiếp theo

Dẫn người mới qua [Chào mừng và khoá nhập môn](cong-dong-chao-mung) và [Lộ trình](cong-dong-lo-trinh), rồi kiểm tra bằng [Hành trình](cong-dong-hanh-trinh).
