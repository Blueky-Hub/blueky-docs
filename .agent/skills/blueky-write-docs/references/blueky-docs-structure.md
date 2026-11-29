# Cấu trúc docs Blueky (bối cảnh cố định, đọc trước khi viết)

## Sản phẩm
- **Blueky** = một sản phẩm: plugin master `blueky` + các **addon** là tính năng của nó. Trong docs gọi chung là **Blueky plugin** (không viết "master" cho người đọc; "addon" dùng khi nói chuyện cài thêm / bật tắt).
- Plugin trong repo `BluekyKit/plugins/`: `blueky` (master), `blueky-lang`, `blueky-docs`, `blueky-lite`, `blueky-support`, `blueky-community`, `blueky-booking`, `blueky-sso`. Có addon mới thì thêm nhóm mới theo đúng quy tắc dưới.
- Người đọc: chủ site/người quản trị WordPress, không phải lập trình viên. Xưng "bạn", giọng chuẩn `docs/ui-language.md`. Nhãn giao diện lấy từ `docs/ui-inventory/<plugin>.md` và từ code, không đoán.

## Cây sidebar (một set `blueky`, mỗi nhóm là một trang cha có trang con)
```
Giới thiệu            (trang đơn: Blueky là gì, gồm những gì, đọc gì tiếp)
Cài đặt               (trang đơn hoặc nhóm nhỏ: cài plugin, License Key, bật addon, kết nối AI)
── nhóm của Blueky (không icon) ──  gom theo cụm chức năng của master (nhiều cấu hình thì gom cụm hợp nghĩa)
── nhóm addon (icon của addon) ──   Đa ngôn ngữ · Trang tài liệu · Bán hàng · Hỗ trợ khách hàng · Cộng đồng · Đặt dịch vụ · Đăng nhập SSO · …
```
- **Nhóm = trang cha rỗng** (chỉ frontmatter `title`, `icon` nếu có; thân trống; không link tới). Trang con đầu tiên của mọi nhóm là **bài Tổng quan** (nội dung thật: nhóm này làm gì, dành cho ai, bắt đầu từ đâu, danh sách trang trong nhóm dạng `cards`).
- Sau Tổng quan: **một trang cho mỗi tab/trang/tính năng** trong giao diện của nhóm (quét hết: menu sidebar, tab, trang cài đặt, mục trong trang Cài đặt, khối, shortcode, ability MCP, cột, nút chính). Tab nhỏ cùng chủ đề gộp một trang, nhưng mọi tab đều phải có chỗ được nhắc tên.
- Nhóm addon dùng **đúng icon của addon** (cùng icon ở Kho addon / sidebar Blueky): Đa ngôn ngữ `languages`, Trang tài liệu `book-open`, Bán hàng `banknote`, Hỗ trợ khách hàng `headset`, Cộng đồng `handshake`, Đặt dịch vụ `calendar-days`, Đăng nhập SSO `log-in`. Nhóm của Blueky và các trang con **không đặt icon**.
- Tên nhóm addon (vi / en): Đa ngôn ngữ / Languages (`blueky-lang`), Trang tài liệu / Docs (`blueky-docs`), Bán hàng / Sales (`blueky-lite`), Hỗ trợ khách hàng / Customer support (`blueky-support`), Cộng đồng / Community (`blueky-community`), Đặt dịch vụ / Bookings (`blueky-booking`), Đăng nhập SSO / SSO login (`blueky-sso`).
- Nhóm của Blueky: Làm quen Blueky · Hồ sơ thương hiệu · Nội dung · Thư viện và hình ảnh · Giao diện Blocksy · Công cụ trang web · Blueky Labs · Cài đặt và hệ thống (gộp lại hay tách thêm khi code cho thấy cụm hợp lý hơn; ghi quyết định vào `brief.md`).

## Khoá trang và đường dẫn
- Khoá (tên tệp) ASCII, không dấu, **tiền tố bằng khoá nhóm** để không trùng: `da-ngon-ngu` (nhóm), `da-ngon-ngu-tong-quan`, `da-ngon-ngu-ban-dich`… Giống nhau ở `src/vi` và `src/en`.
- Widget Hướng dẫn ở mỗi tab (code: `plugins/blueky/includes/guides.php`, khai báo `guide` trong `blueky_admin_pages` của addon) có mục `docs` trỏ tới bài theo **slug** (vd. `blueky-one-dashboard`). Trang nào là đích của một slug thì đặt frontmatter `slug: <slug đó>` ở cả hai ngôn ngữ. Slug nào chưa có trang thì viết trang đó hoặc báo trong báo cáo.
- Bước trong widget Hướng dẫn của tab là nguồn tốt nhất cho phần "Cách dùng" của trang tab đó: đối chiếu để không sót.

## Quy trình một nhóm
1. Quét code của plugin: `*_admin_pages`/menu, tab, trang cài đặt, `guide`, module/khối/shortcode/ability, và `docs/ui-inventory/<plugin>.md`. Lập danh sách tab/tính năng, ghi vào `brief.md` (Features) trước khi viết.
2. Viết vi trước, rồi en (cùng khoá, cùng cấu trúc). Không chụp ảnh, không chèn ảnh (chưa có); không bịa số liệu, giá, mặc định.
3. Thêm nhóm vào `docs.config.json`, chạy `node scripts/validate.mjs` trong kho docs, sửa lỗi và cảnh báo.
4. Đối chiếu cuối: mỗi tab/trang/tính năng trong danh sách có đúng một trang (hoặc một đoạn có tiêu đề) nhắc tên nhãn thật.

## Tên ở sidebar (`nav_title`)
- Sidebar và nút Trước/Kế tiếp dùng `nav_title`, không dùng `title`. **Tối đa 5 chữ** (cả vi và en), ngắn mà đủ nghĩa như tài liệu của Claude: cụm danh từ hoặc động từ + đối tượng ("Cài đặt", "Gửi yêu cầu hỗ trợ", "Link xem trước"), không dấu hai chấm, không câu phụ, không lặp tên nhóm cha.
- Mục đầu tiên: `Introduction` / `Giới thiệu`; mục kế: `Installation` / `Cài đặt`.
- Nhóm (trang cha rỗng) cũng có `nav_title`; bài Tổng quan của mọi nhóm dùng `Overview` / `Tổng quan`.
- Nếu là tên một màn hình, tab hoặc cài đặt thì dùng đúng nhãn giao diện (`docs/ui-inventory/`). `title` vẫn dài đủ cho H1 và SEO.
- `nav_title` cần Blueky Docs 0.1.56 trở lên (đồng bộ đọc và ghi khoá này).
