---
title: "Blueky Labs: thử ý tưởng trên site thật"
nav_title: Tổng quan
description: Blueky Labs cho bạn thử một thay đổi CSS, JS hoặc PHP trên site thật, đo kết quả, quay lại bản cũ và gửi gộp vào addon khi có hiệu quả.
---

Blueky Labs là chỗ để thử một ý tưởng trên site đang chạy mà không phải sửa theme hay plugin. Bạn dán mã, ghi một dòng "đổi gì, để làm gì", bấm **Lưu và bật**, rồi xem và đo kết quả. Không hiệu quả thì tắt hoặc xoá; hiệu quả thì gửi cho người gộp đưa vào addon.

## Labs dành cho ai

Labs dành cho người làm marketing và quản trị viên cấp cao của Blueky (quyền superadmin). Nút **Blueky Labs** nằm ở chân thanh bên, cạnh ảnh đại diện, kèm số thử nghiệm đang chạy, và mở trang này. Người dùng khác không thấy nút này.

::: note Labs chạy mã bằng FluentSnippets
Thử nghiệm mới được lưu thành snippet của FluentSnippets và chạy bằng plugin đó. Site chưa có FluentSnippets sẽ thấy dòng **Chưa có FluentSnippets** kèm nút **Cài FluentSnippets**. Cài và kích hoạt plugin này trước khi tạo thử nghiệm.
:::

## Ba tab của Labs

Đầu trang Labs có ba tab: **Thử nghiệm**, **Yêu cầu** và **Cài đặt** (người gộp, nút Copy cho LLM, site chủ gom yêu cầu). Hai nút **Thử nghiệm mới** và **Yêu cầu mới** nằm cạnh nhau ở đầu trang.

## Bốn bước của một thử nghiệm

::: steps
@step Thử một ý tưởng
Bấm **Thử nghiệm mới** (nút ở đầu trang Labs), dán mã (hoặc nhờ Claude viết), ghi một dòng mô tả. Bấm **Lưu và bật**: mã chạy ngay trên site thật. Xem [Tạo thử nghiệm mới](blueky-labs-thu-nghiem-moi).

@step Xem và đo
Mở trang trên máy tính và điện thoại. Muốn chỉnh thì bấm **Sửa**: mỗi lần lưu đều được giữ, quay lại bản cũ lúc nào cũng được. Xem [Xem thử, sửa và quay lại bản cũ](blueky-labs-chi-tiet) và [Đo kết quả](blueky-labs-do-ket-qua).

@step Không hiệu quả thì bỏ
Bấm **Tắt** để dừng tạm, hoặc **Xoá** để bỏ hẳn. Xoá không gửi gì cho người gộp.

@step Hiệu quả thì gửi gộp
Bấm **Gửi gộp**. Người gộp nhận email, đưa mã vào addon; khi addon cập nhật, thử nghiệm tự tắt và chuyển sang cách xem **Đã gộp**. Xem [Gửi gộp thử nghiệm vào addon](blueky-labs-gop-vao-addon).
:::

## Trong nhóm này

::: cards 2
- [Tạo thử nghiệm mới](blueky-labs-thu-nghiem-moi) {lightbulb} — loại mã, nơi chạy, mô tả thay đổi
- [Danh sách và các cách xem](blueky-labs-danh-sach) {list-checks} — Đang làm, Chờ gộp, Đã gộp, Đã ẩn
- [Xem thử, sửa, quay lại](blueky-labs-chi-tiet) {eye} — trang chi tiết và lịch sử
- [Đo kết quả](blueky-labs-do-ket-qua) {chart-column} — nhóm đối chứng, sự kiện chính
- [Gửi gộp vào addon](blueky-labs-gop-vao-addon) {git-branch} — người gộp, Cần sửa, Copy cho LLM
- [Yêu cầu và ghi chú](blueky-labs-yeu-cau) {flag} — nhờ người gộp làm việc
- [Báo cáo](blueky-labs-bao-cao) {trending-up} — tốc độ và số đo
- [Dùng Claude với Labs](blueky-labs-claude) {bot} — câu lệnh mẫu và kết nối MCP
:::

::: tip Site bị lỗi sau khi bật một thử nghiệm?
Bấm **Tắt** ở thử nghiệm mới nhất. Muốn xem một trang khi không có thử nghiệm nào, thêm `?bk_labs_off=1` vào cuối địa chỉ trang (chỉ áp dụng cho thử nghiệm kiểu cũ do Labs tự chạy).
:::

Bắt đầu với [Tạo thử nghiệm mới](blueky-labs-thu-nghiem-moi).
