---
title: Thiết lập đồng bộ tài liệu với GitHub
nav_title: Thiết lập GitHub
description: Tạo kho GitHub từ kho mẫu, nhập kho vào Cài đặt Docs, xem trước, đồng bộ, chọn lịch chạy hoặc webhook và dán token để đẩy bài lên.
---

Bạn có thể viết tài liệu dưới dạng Markdown trong một kho GitHub công khai (người hoặc AI agent đều viết được) và để site giữ khớp với kho. WordPress vẫn là nơi quyết định bài nào được xuất bản; kho là bản sao công khai và là chỗ để viết.

## Cấu trúc của kho

```tree
docs.config.json
src/
  vi/
    ten-bai.md
  en/
    ten-bai.md
assets/
  anh.png
```

`docs.config.json` khai báo ngôn ngữ, các bộ tài liệu, cây điều hướng và chính sách xung đột. Mỗi bài là một tệp trong `src/<ngôn ngữ>/`; cùng tên tệp ở hai ngôn ngữ là hai bản dịch của một bài. Ảnh để trong `assets/` và dùng là `/assets/…`.

## Cách dùng

Mở **Blueky › Cài đặt › Cài đặt Docs** (nhóm Addon), hoặc bấm **Đồng bộ GitHub…** ở màn Cấu trúc tài liệu.

::: steps
@step Tạo kho từ kho mẫu
Mở `github.com/Blueky-Hub/blueky-docs-template`, bấm **Use this template** và để kho mới ở chế độ công khai.

@step Nhập kho
Gõ `owner/tên-kho` ở ô **Kho và nhánh**, nhập nhánh (mặc định `main`), bấm **Lưu**. Trạng thái đổi từ **Chưa cài kho** sang **Đã kết nối**.

@step Xem trước rồi đồng bộ
**Xem trước** cho thấy sẽ đổi gì mà chưa ghi gì. **Đồng bộ ngay** mới áp dụng.

@step Chọn cách chạy
Chọn **Chạy** là **Bằng tay**, **Mỗi 15 phút**, **Mỗi giờ** hoặc **Mỗi ngày**; hoặc bật **Cập nhật khi push** (webhook) để site cập nhật ngay sau mỗi lần đẩy.

@step Đẩy bài sửa lên (tuỳ chọn)
Dán fine-grained token có quyền `Contents: read and write` trên đúng kho này vào ô **Token**.
:::

## Các cài đặt

| Nhãn | Giá trị | Ghi chú |
|---|---|---|
| **Kho và nhánh** | `owner/tên-kho`, nhánh | Kho công khai có `docs.config.json`, `src/<ngôn ngữ>/*.md`, `assets/` |
| **Token** | token GitHub | Chỉ cần để đẩy lên; lưu trong cơ sở dữ liệu, không hiện lại; **Xoá token đã lưu** để bỏ. Kéo từ kho công khai không cần token |
| **Chạy** | Bằng tay, Mỗi 15 phút, Mỗi giờ, Mỗi ngày | Mặc định Bằng tay |
| **Hướng** | **Hai chiều**, **GitHub → site (bản sao)**, **Site → GitHub** | Mặc định Hai chiều |
| **Khi hai bên cùng sửa** | **GitHub**, **Site**, **Hỏi tôi** | Mặc định GitHub; xem [Xung đột và việc xoá](trang-tai-lieu-github-xung-dot) |
| **Tệp xoá ở GitHub** | **Hỏi tôi (nút)**, **Chuyển bài vào thùng rác** | Mặc định Hỏi tôi |
| **Cập nhật khi push** | bật/tắt | Khi bật, hiện **URL** và **Secret** |

## Webhook cập nhật ngay

Bật **Cập nhật khi push**, rồi ở kho GitHub vào Settings → Webhooks → Add. Dán **URL** và **Secret** hiện ở trang này, chọn content type `application/json` và “Just the push event”.

## Kho còn nội dung mẫu

Nếu kho còn các trang mẫu của kho mẫu và site đã có tài liệu riêng, site không tự kéo chúng về. Khung **Kho còn nội dung mẫu** cho bạn chọn: **Đẩy bài từ site lên trước**, **Xoá nội dung mẫu trong kho** (cả hai cần token) hoặc **Vẫn kéo trang mẫu về** (chúng vào tài liệu thành bộ "Bắt đầu").

## Điều cần biết

- Khi không có gì mới, mỗi lần chạy chỉ gửi một yêu cầu rất nhẹ tới GitHub. Có commit mới thì site tải kho một lần và chỉ ghi các bài có tệp đã đổi.
- Chiều đẩy gói mọi thay đổi (bài sửa ở site, cây điều hướng, ảnh mới) vào **một commit**. Lần đẩy đầu tiên gửi mọi bài đã xuất bản.
- Bài nháp, riêng tư hoặc có mật khẩu không bao giờ bị đẩy lên.
- Tên kho ở thanh trạng thái là liên kết công khai; bấm để mở kho. Kho sự thật có nút **Xem tài liệu** ở thanh trên.
- Đồng bộ bỏ qua ảnh quá lớn, tệp ZIP bị cắt dở và dữ liệu sai kiểu thay vì nạp bản hỏng; tài liệu trùng địa chỉ bị bỏ kèm cảnh báo.
- Giới hạn: tệp Markdown tối đa 1 MB, ảnh và video tối đa 10 MB. Site chỉ nhận ảnh `png`, `jpg`, `gif`, `webp`, `avif`, `svg` và video `mp4`, `webm` trong `assets/`, tên tệp bài là `a-z`, `0-9` và dấu `-`, và chỉ đọc tối đa 5.000 tệp mỗi lần tải kho. Kho phải đọc được trong một lần gọi GitHub (khoảng 100.000 mục).
- Chạy nền (lịch hoặc webhook) thực hiện với tư cách quản trị viên đầu tiên, để nội dung lưu giống như khi bạn bấm nút.
- Đổi tên tệp (`git mv`) được nhận ra: bài giữ ID, bản dịch và vị trí; địa chỉ cũ được chuyển hướng. Đổi tên cả hai ngôn ngữ cùng lúc.

::: tip Viết bằng AI agent?
Giữ **Khi hai bên cùng sửa** ở **GitHub**. Bài sửa trên site không bao giờ mất: bản bị ghi đè được giữ thành bài nháp.
:::

## Tiếp theo

Đọc [Xung đột và việc xoá khi đồng bộ](trang-tai-lieu-github-xung-dot) để hiểu khung **Cần bạn xử lý**, và [Ability MCP của Docs](trang-tai-lieu-mcp) nếu muốn Claude chạy đồng bộ giúp bạn.
