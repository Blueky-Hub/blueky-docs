---
title: Lời mời Live chat: thẻ nhận quà, bong bóng mời và cộng đồng
nav_title: Lời mời
description: Thêm thẻ nhận quà, bong bóng mời hiện đúng lúc và thẻ cộng đồng vào Live chat để biến khách chưa sẵn sàng mua thành người liên hệ.
---

Phần lớn khách truy cập chưa sẵn sàng mua. Thẻ **Lời mời** có ba công cụ kéo họ lại gần hơn: **Thẻ nhận quà**, **Lời mời đúng lúc** và **Cộng đồng**. Cả ba mặc định đều tắt.

## Cách dùng

::: steps
@step Bật thẻ nhận quà
Ở mục **Thẻ nhận quà**, tích **Thẻ nhận quà** rồi điền **Tiêu đề** và **Đường dẫn** của trang nhận quà.

@step Bật lời mời
Ở mục **Lời mời đúng lúc**, tích **Bong bóng mời**, viết **Lời mời** và chọn **Khi nào** nó hiện.

@step Thêm cộng đồng
Ở mục **Cộng đồng**, tích **Thẻ cộng đồng** nếu bạn có nhóm để mời khách vào.

@step Lưu
Bấm **Lưu**, rồi xem thử bằng ô xem trước.
:::

## Thẻ nhận quà

Một thẻ ở đầu khung chat và bảng chọn, dẫn tới trang quà (ebook, mã giảm giá, học thử…). Cả thẻ là một liên kết, một dòng, không có nút riêng. Lượt bấm đếm ở [số liệu](ho-tro-khach-hang-live-chat-so-lieu).

| Ô | Dùng để |
|:---|:---|
| **Tiêu đề** | Dòng chính của thẻ, ví dụ "Nhận hướng dẫn miễn phí" |
| **Dòng phụ** | Miễn phí, nhận được gì |
| **Đường dẫn** | Trang nhận quà: đường dẫn trong site, giữ nguyên như gõ (ví dụ `/en/free-guide/`), hoặc đường dẫn đầy đủ |
| **Trang cảm ơn** | Trang hiện sau khi đăng ký nhận quà. Thẻ quà và lời mời tự ẩn ở trang quà và trang này |
| **Ghi nguồn vào đường dẫn quà** | Mặc định `nguon=livechat`, gắn vào đường dẫn quà (`?nguon=livechat`) để form hoặc FluentCRM gắn thẻ người đến từ chat. Trống là không gắn |
| **Vị trí** | **Trên lời chào** hoặc **Dưới lời chào** |

Thẻ chưa hiện với khách truy cập cho tới khi có cả tiêu đề và đường dẫn. Ai đã bấm nhận quà hoặc tới trang cảm ơn thì 90 ngày sau mới thấy lại thẻ. Người đăng ký đến từ chat được đếm ở thẻ **Số liệu**.

## Lời mời đúng lúc

Bong bóng chữ hiện cạnh nút chat, một lần mỗi phiên; bấm vào là mở khung chat.

| Ô | Dùng để |
|:---|:---|
| **Bong bóng mời** | Bật tắt lời mời |
| **Lời mời** | Chữ trong bong bóng. Chữ có sẵn: "Bạn cần hỏi gì không? Cứ nhắn nhé." |
| **Khi nào** | Sau số giây (mặc định 20, từ 0 đến 600) **hoặc** khi cuộn tới phần trăm trang (mặc định 50, từ 0 đến 100). Điều nào tới trước thì hiện. Nhập 0 để bỏ điều kiện đó |
| **Sắp rời trang** | **Hiện khi chuột ra khỏi trang**: chỉ trên máy tính, sau 5 giây ở trang (mặc định bật) |
| **Khi bấm** | **Mở khung chat** hoặc **Mở thẳng trang quà** (bớt một bước, ai đã nhận quà thì không thấy lời mời này) |
| **Theo trang** | Mỗi dòng một trang theo dạng `đường dẫn | lời mời`. Phần đầu là đường dẫn, ID trang (`123`) hoặc loại bài (`type:lesson`). Dấu `*` là bất kỳ, kể cả trống: `/tour/*` khớp cả `/tour/`. Gõ kèm hay bỏ mã ngôn ngữ đều khớp. Dòng khớp đầu tiên thay cho lời mời chung |

Ví dụ ô **Theo trang**:

```text
/tour/* | Bạn thích tour nào? Hỏi mình giá nhé
/bang-gia/ | Chưa biết chọn gói nào? Hỏi mình nhé
```

Hiệu ứng **Nhịp thở** hoặc **Rung nhẹ** của nút chạy khi lời mời hiện, xem [nút chat](ho-tro-khach-hang-live-chat-nut). Lượt hiện và lượt bấm đếm ở thẻ **Số liệu**.

## Cộng đồng

Thẻ mời khách vào cộng đồng. Trong khung chat nó chỉ là liên kết nhỏ để không giành chỗ của quà, nhắn tin và lời nhắn; trong danh sách kênh nó là dòng cuối.

| Ô | Dùng để |
|:---|:---|
| **Thẻ cộng đồng** | Bật tắt thẻ |
| **Tiêu đề** | Chữ có sẵn: "Vào cộng đồng của chúng tôi" |
| **Dòng phụ** | Ví dụ "Miễn phí: hỏi đáp, bài học, người cùng chí hướng" |
| **Đường dẫn** | Trống là cổng FluentCommunity của site. Không có FluentCommunity thì nhập một trang trong site hoặc đường dẫn đầy đủ (nhóm Facebook, cộng đồng Zalo…) |

## Bước tiếp theo

Chọn trang nào hiện nút ở [hiển thị](ho-tro-khach-hang-live-chat-hien-thi), và xem quà, lời mời có hiệu quả không ở [số liệu](ho-tro-khach-hang-live-chat-so-lieu).
