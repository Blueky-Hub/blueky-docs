---
title: Cập nhật Blueky và addon an toàn
nav_title: Cập nhật an toàn
description: Kiểm tra bản mới, cập nhật từng plugin Blueky hoặc tất cả, hiểu tự cập nhật 12 giờ một lần và cách Blueky khôi phục plugin khi cập nhật bị ngắt.
---

Trang **Cập nhật** liệt kê mọi plugin Blueky (Blueky và các addon) cùng phiên bản đang dùng, và cho bạn cập nhật từng cái hoặc tất cả. Bản cập nhật có chữ ký của máy chủ Blueky nên cần [Mã bản quyền](cai-dat-he-thong-ma-ban-quyen): thiếu mã thì đầu trang hiện khung **Nhập mã bản quyền để nhận cập nhật**.

## Cách dùng

Mở **Cài đặt → Nâng cao → Cập nhật** (số trên huy hiệu cạnh **Cài đặt** ở thanh bên là số plugin đang chờ).

::: steps
@step Kiểm tra cập nhật
Bấm nút xanh **Kiểm tra cập nhật** ở góc trên để hỏi máy chủ Blueky ngay, thay vì chờ.

@step Đọc thay đổi
Bấm **Xem thay đổi** để mở [nhật ký thay đổi](cai-dat-he-thong-thay-doi) và biết mỗi phiên bản có gì mới, sửa gì.

@step Cập nhật
Ở dòng có bản mới bấm **Cập nhật lên …**, hoặc bấm **Cập nhật tất cả (n)** khi có nhiều plugin chờ. Trong lúc chạy, nút đổi thành "Đang cập nhật… đừng đóng trang" và trang hiện lớp phủ "Đang cập nhật…" kèm dòng "Giữ nguyên trang này, xong sẽ tự tải lại.": chờ đến khi xong. Cập nhật tất cả xong thì trang báo "Đã cập nhật tất cả plugin Blueky."; cập nhật một plugin thì báo "Đã cập nhật … lên …".

@step Tự cập nhật
Luôn bật: bản mới tự cài, khỏi bấm. Bản mới tự hiện và tự cập nhật chạy khoảng 12 giờ một lần.
:::

## Các cột và trạng thái

Bảng có cột **Plugin**, **Phiên bản** (kèm mũi tên tới bản mới nếu có) và **Trạng thái**. Một số plugin mang nhãn **alpha** (đang dựng khung, có thể đổi nhiều) hoặc **beta** (đang thử trên site thật); bản chính thức không có nhãn. Nút **Vào cài đặt** (có biểu tượng bánh răng) ở dòng của addon có trang cài đặt sẽ mở trang đó.

| Trạng thái | Nghĩa là |
|---|---|
| **Mới nhất** | Đang dùng bản mới nhất. |
| **Có bản mới** | Bấm **Cập nhật lên …**. |
| **Cần PHP … (site đang chạy …)** | Bản mới cần PHP cao hơn; nhờ host nâng PHP rồi cập nhật. |
| **Nạp từ repo (không tự cập nhật)** | Plugin nạp từ mã nguồn của nhà phát triển. |
| **Đang kiểm tra bản mới…** | Blueky đang lấy thông tin ngầm. |

Nút phụ **Cập nhật WordPress** mở trang cập nhật của WordPress. Nếu site tắt tự cập nhật plugin (trong wp-config.php hoặc hosting), trang ghi rõ điều đó.

## Nếu cập nhật bị ngắt giữa chừng

Cập nhật plugin Blueky vẫn chạy tiếp khi bạn đóng tab hay mất mạng. Trước khi cập nhật, Blueky ghi lại plugin nào đang bật. Nếu một plugin chỉ còn nằm trong thư mục sao lưu tạm của WordPress, lần vào quản trị kế tiếp Blueky tự trả nó về chỗ cũ, bật lại và hiện thông báo "Blueky đã khôi phục plugin bị gián đoạn khi cập nhật: …. Bản cũ đang chạy lại. Bấm Cập nhật lần nữa và chờ đến khi xong."

::: caution Giới hạn
Blueky không cứu được chính plugin Blueky nếu nó bị mất, vì đoạn mã khôi phục nằm trong đó. Khi đó hãy cài lại Blueky từ đầu theo [Cài đặt và kích hoạt Blueky](cai-dat).
:::

## Gặp lỗi

- "Không có bản mới cho mã bản quyền này." Mã không gồm phiên bản đó; xem [Mã bản quyền](cai-dat-he-thong-ma-ban-quyen).
- "Chưa cập nhật được. Thử lại sau ít phút." Thử lại; nếu lặp lại thì [gửi yêu cầu](lam-quen-blueky-ho-tro).
- "Bạn chưa có quyền cập nhật plugin." Dùng tài khoản Quản trị viên.
- "Blueky không cài bản cũ hơn … đè lên bản đang dùng." Blueky chặn việc hạ phiên bản.

## Bước tiếp theo

::: cards 2
- [](cai-dat-he-thong-thay-doi) {file-text} — Đọc nhật ký thay đổi
- [](cai-dat-he-thong-addon) {puzzle} — Cài thêm addon
:::
