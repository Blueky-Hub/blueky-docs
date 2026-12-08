---
title: "Phễu nội dung: bài viết theo ba tầng Biết, Tin, Yêu"
nav_title: Phễu nội dung
description: Chia bài viết thành các phễu, mỗi phễu có ba tầng Biết, Tin, Yêu, nối bài này tới bài kia và dẫn người đọc về đúng trang bán hàng.
---

**Phễu nội dung** biến blog thành một con đường: người lạ đọc bài tầng **Biết**, tin bạn qua bài tầng **Tin**, rồi chọn bạn ở bài tầng **Yêu** và đi tới trang sản phẩm. Bạn sắp xếp mọi bài trên một màn hình, thay vì đăng bài rời rạc.

## Phễu và ba tầng

Mỗi phễu là một chuyên mục của WordPress. Mỗi phễu luôn có đúng ba tầng:

| Tầng | Vai trò |
|---|---|
| **Biết** | Người lạ biết tới bạn: gọi tên nỗi đau của họ |
| **Tin** | Người đọc tin bạn: bằng chứng, phương pháp, chuyện thật |
| **Yêu** | Người đọc chọn bạn: điểm khác biệt, dẫn về trang bán |

Tầng **Yêu** chỉ có một bài, bài chốt bán. Tầng Biết nối tới bài Tin, bài Tin nối tới bài Yêu, và việc nối được phép sang phễu khác. Bài của phễu là danh sách phẳng, không có bài con.

## Mở màn Cấu trúc

Mở màn Cấu trúc của phễu bằng địa chỉ `admin.php?page=blueky&view=posts` (thanh bên chỉ còn danh sách **Bài viết** để viết và sửa). Mỗi phễu là một tab, kèm số bài; bên trong có ba khung Biết, Tin, Yêu. Khung Yêu hiện số bài dạng "n / 1", vì chỉ nhận một bài. Nút trên thanh trên:

- **Phễu mới**: gõ tên phễu rồi xác nhận. Cần quyền quản lý chuyên mục.
- **Chuyển từ blog**: chuyển bài viết mặc định của WordPress vào phễu. Chỉ hiện khi site còn bài viết blog và bạn có quyền quản lý chuyên mục cùng quyền sửa bài của người khác.
- **Chế độ xem**: **Danh sách dạng bảng**, **Sơ đồ phễu** và **Xem bài viết** (mở trang Blog của site).
- **Đổi tên phễu**: liên kết cạnh tab của phễu đang chọn, mở màn sửa chuyên mục.

## Cách dùng

::: steps
@step Mỗi chủ đề một phễu
Bấm **Phễu mới** để tạo một khung có ba tầng: Biết, Tin, Yêu.

@step Thêm bài
Gõ tiêu đề vào ô **Tiêu đề bài mới…** ở cuối phễu, chọn tầng ở ô bên cạnh rồi bấm **Thêm**. Bài mới là bản nháp. Bấm dấu cộng cạnh tên tầng để chọn nhanh tầng đó.

@step Kéo để sắp xếp
Kéo bài sang tầng khác hoặc đổi thứ tự; **Hoàn tác** và **Làm lại** ở thanh trên. Chi tiết ở [Kéo thả để sắp xếp cây](noi-dung-sap-xep). Bài chưa xếp tầng nằm ở khung **Chưa xếp tầng**.

@step Nối đường đi
Bấm bài để mở [Sửa nhanh](noi-dung-sua-nhanh), chọn bài mà nó dẫn tới. Bài Yêu trỏ tới trang sản phẩm.

@step Xem sơ đồ
Mở [Sơ đồ phễu](noi-dung-phieu-so-do) để thấy mọi đường nối và chỗ còn thiếu.
:::

## Nối bài và gắn trang sản phẩm

Trong ngăn Sửa nhanh của một bài, các ô thêm phụ thuộc vào tầng của bài đó:

- **Bài Biết**: ô **Dẫn tới bài Tin**. Chọn được bài Tin của phễu khác; bài cùng phễu nằm đầu danh sách.
- **Bài Tin**: ô **Dẫn tới bài Yêu**. Để trống thì mặc định dẫn tới bài Yêu của chính phễu (dòng hiện "(mặc định)").
- **Bài Yêu**: ô **Trang sản phẩm**, chọn từ **Sản phẩm** (WooCommerce), **Trang** hoặc **Từ site kết nối**. Chọn **Theo cài đặt chung** thì dùng trang sản phẩm chung đặt ở Sơ đồ phễu.
- **Phễu**: ô chọn phễu hiện khi site có từ hai phễu trở lên. Chuyển bài Yêu sang phễu đã có bài Yêu sẽ báo phễu đó đã có bài Yêu.

Trên mỗi dòng, các chip cho biết tình trạng: **Chưa nối bài Tin**, "→ n bài Tin", **Chưa có bài Yêu**, hoặc tên trang sản phẩm; **Chưa gắn trang sản phẩm** khi bài Yêu chưa có đích. Nếu site có plugin ACF, bài còn có ô **Tầng phễu**, **Từ khoá chính** và **Dẫn tới (CTA)**.

## Chuyển bài blog sang phễu

Nút **Chuyển từ blog** hỏi xác nhận rồi chuyển toàn bộ bài viết WordPress sang bài của phễu, giữ nguyên ID, đường dẫn, nội dung, ảnh đại diện và bình luận. Chuyên mục cũ thành phễu; bài chỉ có "Chưa phân loại" vào **Phễu chính**. Bài chưa có tầng, bạn kéo vào Biết, Tin hoặc Yêu sau.

## Người đọc thấy gì ngoài site

- Trang **Blog** (`/blog/`) chia theo phễu: bài Yêu thành thẻ lớn, bài Tin thẻ vừa có ảnh, bài Biết là danh sách gọn. Phễu chưa có bài đã xuất bản thì ẩn. Nếu site đã có một trang thường tên "blog", Blueky giữ trang đó.
- Cuối bài có khối **Bài liên quan** nếu bạn đã chọn bài liên quan.
- Bài có **video YouTube** hiện video ở đầu bài thay cho ảnh bìa lớn.
- Bài dùng URL ngắn dạng `/tên-bài/`.

## Bước tiếp theo

Kiểm bài theo [Tiêu chuẩn bài viết SEO](noi-dung-bai-seo) trước khi xuất bản, theo dõi bài từ ý tưởng đến bản xuất bản ở [Kế hoạch nội dung](noi-dung-xuat-ban), hoặc xem [Danh sách dạng bảng](noi-dung-bang) để lọc bài theo phễu.
