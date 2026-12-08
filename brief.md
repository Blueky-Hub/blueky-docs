# Docs brief

Last updated: 2026-12-08
Matches product version: Blueky 0.4.6 (addon: Languages 0.0.56, Docs 0.1.69, Lite 0.1.34, Support 0.0.80, Community 0.0.90, Booking 0.0.52, SSO 0.0.15, Course 0.0.4)
Last audit: never

## Product
**Name:** Blueky (gọi chung "Blueky plugin")
**What it is:** Bộ plugin WordPress: một plugin chính (quản trị tập trung, hồ sơ thương hiệu, nội dung, thư viện, giao diện, kết nối AI) cộng các addon là tính năng thêm: đa ngôn ngữ, trang tài liệu, bán hàng, hỗ trợ khách hàng, cộng đồng, đặt dịch vụ, đăng nhập SSO.
**Docs owner:** Blueky

## Readers
| Reader | Knows | Wants |
|---|---|---|
| Chủ site / người quản trị WordPress | Dùng WordPress cơ bản, không viết code | Làm được việc cụ thể trong vài phút, biết mỗi tab để làm gì |
| Người làm web cho khách | WordPress, plugin, hosting | Cài, kết nối, cấu hình nhanh, hiểu giới hạn |

**Languages:** vi (default), en
**Tone:** Xưng "bạn", câu ngắn, nói việc người đọc làm được; không thuật ngữ code; nhãn giao diện ghi đúng như trên màn hình (in đậm). Chuẩn chi tiết: `docs/ui-language.md` trong kho BluekyKit.

## Product sources
| Source | Where | How to see what changed |
|---|---|---|
| Code | `E:\Antigravity\BluekyKit\plugins\<slug>\` | `git log -- plugins/<slug>` |
| Changelog | `plugins/<slug>/CHANGELOG.md` | đầu tệp |
| Nhãn giao diện | `BluekyKit/docs/ui-inventory/*.md` | mục (a) của từng báo cáo |
| Widget Hướng dẫn mỗi tab | `plugins/blueky/includes/guides.php`, khoá `guide` của từng addon | tìm `'guide'` / `blueky_guide` |

## Features
Danh sách đầy đủ tab/tính năng theo nhóm nằm ở bảng Inventory (mỗi trang một dòng) và ở mỗi bài Tổng quan.

| Feature | One line | Status | Where in product | Section |
|---|---|---|---|---|
| Blueky plugin | Quản trị tập trung, thương hiệu, nội dung, thư viện, giao diện, MCP | live | Blueky (menu quản trị) | blueky-* |
| Đa ngôn ngữ | Site nhiều ngôn ngữ không cần WPML/Polylang | live | Blueky Languages | da-ngon-ngu |
| Trang tài liệu | Tài liệu có mục lục, tìm kiếm, đồng bộ GitHub | live | Blueky Docs | trang-tai-lieu |
| Bán hàng | Thanh toán chuyển khoản QR tự xác nhận, gói đăng ký | live | Blueky Lite | ban-hang |
| Hỗ trợ khách hàng | Phiếu hỗ trợ, cổng khách, live chat | live | Blueky Support | ho-tro-khach-hang |
| Cộng đồng | Mở rộng FluentCommunity: khối, điểm, hành trình, gói trả phí | live | Blueky Community | cong-dong |
| Đặt dịch vụ | Đặt tour, bàn, lịch hẹn, báo giá | live | Blueky Booking | dat-dich-vu |
| Đăng nhập SSO | Một tài khoản cho nhiều ứng dụng | live | Blueky SSO | dang-nhap-sso |
| Khoá học | Bán và dạy khoá online: học phần, bài, kiểm tra, tiến độ | live | Blueky Course | khoa-hoc |

## Sections
Một set `blueky`. Mỗi nhóm là trang cha rỗng, trang con đầu là bài Tổng quan. Quy tắc: `.agent/skills/blueky-write-docs/references/blueky-docs-structure.md`.

| Slug | Title | Purpose | Main reader | Pages (key: type) |
|---|---|---|---|---|
| gioi-thieu | Giới thiệu | Blueky là gì | mọi người | gioi-thieu: concept |
| cai-dat | Cài đặt | Cài, License Key, bật addon, kết nối AI | mọi người | cai-dat: how-to |

(Các nhóm còn lại: xem `docs.config.json`.)

## Scope
**In:** mọi màn hình, tab, cài đặt, khối, shortcode, ability MCP có thật trong code của 8 plugin Blueky.

**Out:**
- Cách dùng WordPress, WooCommerce, FluentCommunity, Blocksy ngoài phần Blueky thêm vào. Ngoại lệ: nhóm Gửi email nói về gửi thư (SMTP, SPF/DKIM/DMARC, FunnelKit) vì thư của Blueky phụ thuộc chúng.
- Tính năng chưa có trong code (không viết "sắp có").

**Claims we never make:**
- Không hứa số liệu, giá, thời gian xử lý không có trong code.
- Không nhắc công cụ nội bộ hay tên đối thủ trong nội dung.

## Terms
| Term | vi | en | Note |
|---|---|---|---|
| Blueky plugin | Blueky plugin | Blueky plugin | Gọi chung master + addon |
| Addon | Addon | Addon | Không viết "Add-on" |
| License Key | Mã bản quyền (License Key) | License Key | Giữ cặp tên ở lần đầu mỗi bài |
| Brand profile | Hồ sơ thương hiệu | Brand profile | |
| MCP | MCP (kết nối AI) | MCP (AI connection) | |
| Site | trang web | site | |

## Search intent
| Section | What readers type |
|---|---|
| Cài đặt | cài blueky, license key blueky, kích hoạt addon |
| Nhóm addon | tên tính năng + "WordPress": đa ngôn ngữ, đặt tour, thanh toán QR, live chat |

## Inventory
Cập nhật khi thêm trang: key, title, set, type, languages, status. (Điền bởi bước đối chiếu cuối.)

| Key | Title | Set | Type | Languages | Status |
|---|---|---|---|---|---|
| gioi-thieu | Giới thiệu Blueky plugin và các addon | blueky | page | vi, en | written |
| cai-dat | Cài đặt và kích hoạt Blueky | blueky | page | vi, en | written |
| lam-quen-blueky | Làm quen Blueky | blueky | group | vi, en | written |
| lam-quen-blueky-tong-quan | Làm quen với giao diện quản trị Blueky | blueky | page | vi, en | written |
| lam-quen-blueky-man-tong-quan | Màn Tổng quan của Blueky: việc cần làm và số liệu | blueky | page | vi, en | written |
| lam-quen-blueky-thanh-ben | Thanh bên Blueky: các nhóm, menu logo và khối người dùng | blueky | page | vi, en | written |
| lam-quen-blueky-thanh-tren | Thanh trên Blueky và thanh nổi khi xem trang web | blueky | page | vi, en | written |
| lam-quen-blueky-huong-dan-nhanh | Hướng dẫn nhanh: đọc hướng dẫn ngay trên từng trang | blueky | page | vi, en | written |
| lam-quen-blueky-trang-cai-dat | Trang Cài đặt: Bắt đầu từ đây và cột cài đặt | blueky | page | vi, en | written |
| lam-quen-blueky-ho-so-cua-ban | Hồ sơ của bạn: tên, mật khẩu và ngôn ngữ quản trị | blueky | page | vi, en | written |
| lam-quen-blueky-thanh-vien | Thành viên: mời người mới, đổi vai trò, gỡ quyền | blueky | page | vi, en | written |
| lam-quen-blueky-ho-tro | Hỗ trợ Blueky: gửi yêu cầu và xem trả lời | blueky | page | vi, en | written |
| thuong-hieu | Hồ sơ thương hiệu | blueky | group | vi, en | written |
| thuong-hieu-tong-quan | Hồ sơ thương hiệu: điền một lần, dùng mãi | blueky | page | vi, en | written |
| thuong-hieu-ban-la-ai | Bước 1: Thương hiệu, ngành và giới thiệu | blueky | page | vi, en | written |
| thuong-hieu-nguoi-tao-site | Người tạo site và người cùng làm | blueky | page | vi, en | written |
| thuong-hieu-ban-gi-cho-ai | Bước 2: Sản phẩm, khách hàng và điểm khác biệt | blueky | page | vi, en | written |
| thuong-hieu-thiet-ke | Bước 3: Logo, favicon và màu thương hiệu | blueky | page | vi, en | written |
| thuong-hieu-website-lien-he | Bước 4: Trang bán hàng, Kho sự thật và liên hệ | blueky | page | vi, en | written |
| thuong-hieu-dien-nhanh-ai | Điền nhanh hồ sơ bằng AI từ văn bản hoặc link | blueky | page | vi, en | written |
| thuong-hieu-mau-nhap-xuat | Mẫu hồ sơ, Copy Markdown, xuất và nhập JSON | blueky | page | vi, en | written |
| thuong-hieu-theo-ngon-ngu | Hồ sơ thương hiệu theo từng ngôn ngữ | blueky | page | vi, en | written |
| thuong-hieu-giong-van | Giọng văn: tông giọng, từ nên dùng và xưng hô | blueky | page | vi, en | written |
| thuong-hieu-mcp | Đọc và ghi hồ sơ thương hiệu qua MCP | blueky | page | vi, en | written |
| thuong-hieu-tien-do-huong-dan | Tiến độ, Hướng dẫn nhanh và video của hồ sơ | blueky | page | vi, en | written |
| noi-dung | Nội dung | blueky | group | vi, en | written |
| noi-dung-tong-quan | Tổng quan nhóm Nội dung của Blueky | blueky | page | vi, en | written |
| noi-dung-trinh-soan | Viết và sửa ngay trong cột chi tiết | blueky | page | vi, en | written |
| noi-dung-cay | Trang và cấu trúc | blueky | group | vi, en | written |
| noi-dung-trang | Cấu trúc trang: sắp xếp trang theo vai trò | blueky | page | vi, en | written |
| noi-dung-sap-xep | Kéo thả để sắp xếp và lồng trang trong cây | blueky | page | vi, en | written |
| noi-dung-sua-nhanh | Sửa nhanh một trang hoặc bài ngay trong cây | blueky | page | vi, en | written |
| noi-dung-markdown | Soạn bài và sắp cây bằng Markdown | blueky | page | vi, en | written |
| noi-dung-bang | Danh sách dạng bảng: lọc và xử lý hàng loạt | blueky | page | vi, en | written |
| noi-dung-phieu | Phễu và xuất bản | blueky | group | vi, en | written |
| noi-dung-phieu-bai | Phễu nội dung: bài viết theo ba tầng Biết, Tin, Yêu | blueky | page | vi, en | written |
| noi-dung-phieu-so-do | Sơ đồ phễu: xem đường đi của người đọc | blueky | page | vi, en | written |
| noi-dung-xuat-ban | Quy trình xuất bản: bảng Ý, Viết, Sửa | blueky | page | vi, en | written |
| noi-dung-bai-seo | Tiêu chuẩn bài viết SEO ưu tiên khách hàng | blueky | page | vi, en | written |
| noi-dung-menu | Menu: tạo menu và chọn chỗ hiện trên site | blueky | page | vi, en | written |
| noi-dung-menu-muc | Sửa mục menu, thêm liên kết và Mega menu | blueky | page | vi, en | written |
| noi-dung-khoi | Khối nội dung Blueky: ghi chú, bước, tab, thẻ, video | blueky | page | vi, en | written |
| thu-vien-hinh-anh | Thư viện và hình ảnh | blueky | group | vi, en | written |
| thu-vien-hinh-anh-tong-quan | Tổng quan Thư viện và hình ảnh | blueky | page | vi, en | written |
| thu-vien-hinh-anh-anh | Xem, lọc và tải ảnh lên trong Thư viện | blueky | page | vi, en | written |
| thu-vien-hinh-anh-chi-tiet-anh | Chi tiết ảnh, mô tả alt và thay tệp | blueky | page | vi, en | written |
| thu-vien-hinh-anh-don-anh | Dọn ảnh không dùng khỏi Thư viện | blueky | page | vi, en | written |
| thu-vien-hinh-anh-video | Thêm link, kênh và playlist vào Thư viện video | blueky | page | vi, en | written |
| thu-vien-hinh-anh-ket-noi-mang | Kết nối TikTok, Facebook, Instagram vào Thư viện | blueky | page | vi, en | written |
| thu-vien-hinh-anh-nen-anh | Tối ưu hoá và tải lên hình ảnh | blueky | page | vi, en | written |
| thu-vien-hinh-anh-album | Album ảnh và video trong trang | blueky | page | vi, en | written |
| giao-dien-blocksy | Giao diện Blocksy | blueky | group | vi, en | written |
| giao-dien-blocksy-tong-quan | Tổng quan giao diện Blocksy | blueky | page | vi, en | written |
| giao-dien-blocksy-dong-bo-mau | Đồng bộ màu và font với Blocksy | blueky | page | vi, en | written |
| giao-dien-blocksy-header | Sửa header Blocksy bằng AI | blueky | page | vi, en | written |
| giao-dien-blocksy-footer | Sửa footer Blocksy bằng AI | blueky | page | vi, en | written |
| giao-dien-blocksy-tuy-chon | Đổi font, màu và nút toàn site Blocksy | blueky | page | vi, en | written |
| giao-dien-blocksy-tuy-chinh | Danh mục tuỳ chọn, CSS và extension Blocksy | blueky | page | vi, en | written |
| giao-dien-blocksy-sao-luu | Sao lưu và khôi phục giao diện Blocksy | blueky | page | vi, en | written |
| cong-cu-trang-web | Công cụ trang web | blueky | group | vi, en | written |
| cong-cu-trang-web-tong-quan | Tổng quan công cụ trang web của Blueky | blueky | page | vi, en | written |
| cong-cu-trang-web-don-wordpress | Dọn WordPress | blueky | group | vi, en | written |
| cong-cu-trang-web-don-wordpress-tong-quan | Dọn WordPress: các công tắc và cách hoạt động | blueky | page | vi, en | written |
| cong-cu-trang-web-an-toan-quan-tri | Mặc định an toàn và quản trị gọn | blueky | page | vi, en | written |
| cong-cu-trang-web-thuong-hieu-quan-tri | Thương hiệu trong khu quản trị WordPress | blueky | page | vi, en | written |
| cong-cu-trang-web-cong-cu-noi-dung | Nhân bản trang, bài và thay tệp trong Thư viện | blueky | page | vi, en | written |
| cong-cu-trang-web-xuat-ban | Link xem trước bản nháp và tự đăng bài lỡ lịch | blueky | page | vi, en | written |
| cong-cu-trang-web-link-ra-ngoai | Link ra ngoài mở tab mới và thêm nofollow | blueky | page | vi, en | written |
| cong-cu-trang-web-cua-so-link-ngoai | Cửa sổ giới thiệu trước khi mở link ra ngoài | blueky | page | vi, en | written |
| cong-cu-trang-web-xem-nhu | Xem trang như khách chưa đăng nhập | blueky | page | vi, en | written |
| cong-cu-trang-web-thanh-blueky | Thanh Blueky ngoài trang web | blueky | page | vi, en | written |
| cong-cu-trang-web-bao-ve-superadmin | Bảo vệ superadmin và plugin Blueky | blueky | page | vi, en | written |
| cong-cu-trang-web-chay-ngam | Việc Blueky tự làm ngầm cho site chạy nhanh | blueky | page | vi, en | written |
| blueky-labs | Blueky Labs | blueky | group | vi, en | written |
| blueky-labs-tong-quan | Blueky Labs: thử ý tưởng trên site thật | blueky | page | vi, en | written |
| blueky-labs-thu-nghiem-moi | Tạo thử nghiệm mới trong Blueky Labs | blueky | page | vi, en | written |
| blueky-labs-danh-sach | Danh sách thử nghiệm và các tab của Labs | blueky | page | vi, en | written |
| blueky-labs-chi-tiet | Xem thử, sửa và quay lại bản cũ của thử nghiệm | blueky | page | vi, en | written |
| blueky-labs-do-ket-qua | Đo kết quả của một thử nghiệm trong Labs | blueky | page | vi, en | written |
| blueky-labs-gop-vao-addon | Gửi gộp thử nghiệm vào addon | blueky | page | vi, en | written |
| blueky-labs-yeu-cau | Gửi yêu cầu và ghi chú cho người gộp | blueky | page | vi, en | written |
| blueky-labs-bao-cao | Báo cáo Labs về tốc độ và số đo | blueky | page | vi, en | written |
| blueky-labs-claude | Dùng Claude với Blueky Labs | blueky | page | vi, en | written |
| cai-dat-he-thong | Cài đặt và hệ thống | blueky | group | vi, en | written |
| cai-dat-he-thong-tong-quan | Tổng quan trang Cài đặt Blueky | blueky | page | vi, en | written |
| cai-dat-he-thong-ban-quyen | Bản quyền, addon và cập nhật | blueky | group | vi, en | written |
| cai-dat-he-thong-ma-ban-quyen | Nhập và quản lý Mã bản quyền | blueky | page | vi, en | written |
| cai-dat-he-thong-addon | Cài và quản lý addon trong Kho addon | blueky | page | vi, en | written |
| cai-dat-he-thong-cap-nhat | Cập nhật Blueky và addon an toàn | blueky | page | vi, en | written |
| cai-dat-he-thong-thay-doi | Xem nhật ký thay đổi từng phiên bản | blueky | page | vi, en | written |
| cai-dat-he-thong-ket-noi | Kết nối AI và site khác | blueky | group | vi, en | written |
| cai-dat-he-thong-ket-noi-mcp | Kết nối Claude và AI với site qua MCP | blueky | page | vi, en | written |
| cai-dat-he-thong-cai-dat-ai | Nhập khoá API cho Cài đặt AI | blueky | page | vi, en | written |
| cai-dat-he-thong-ket-noi-site | Kết nối hai site Blueky bằng mã | blueky | page | vi, en | written |
| cai-dat-he-thong-trang-web | Thông tin trang web và đường dẫn | blueky | group | vi, en | written |
| cai-dat-he-thong-thong-tin-trang-web | Cài đặt chung: thông tin và trang chủ | blueky | page | vi, en | written |
| cai-dat-he-thong-duong-dan | Chọn cấu trúc đường dẫn cho trang web | blueky | page | vi, en | written |
| cai-dat-he-thong-thiet-yeu-truoc-seo | Việc cần làm trước khi bật SEO | blueky | page | vi, en | written |
| cai-dat-he-thong-cong-cu | Xuất và nhập cài đặt Blueky | blueky | page | vi, en | written |
| da-ngon-ngu | Đa ngôn ngữ | blueky | group | vi, en | written |
| da-ngon-ngu-tong-quan | Tổng quan Đa ngôn ngữ cho site WordPress | blueky | page | vi, en | written |
| da-ngon-ngu-bat-dau | Mở cửa cho tiếng thứ hai trong 10 phút | blueky | page | vi, en | written |
| da-ngon-ngu-ngon-ngu | Thêm, gỡ và đổi ngôn ngữ chính của site | blueky | page | vi, en | written |
| da-ngon-ngu-noi-dung | Chọn nội dung có bản dịch riêng từng tiếng | blueky | page | vi, en | written |
| da-ngon-ngu-ban-dich | Tạo và quản lý bản dịch của từng trang | blueky | page | vi, en | written |
| da-ngon-ngu-dich-ai | Dịch trang bằng AI thành bản nháp | blueky | page | vi, en | written |
| da-ngon-ngu-nut-chuyen | Đặt nút chuyển ngôn ngữ trên site | blueky | page | vi, en | written |
| da-ngon-ngu-menu | Menu riêng cho từng ngôn ngữ | blueky | page | vi, en | written |
| da-ngon-ngu-dia-chi-seo | Địa chỉ /mã/, hreflang và SEO nhiều ngôn ngữ | blueky | page | vi, en | written |
| da-ngon-ngu-nang-cao | Nâng cao | blueky | group | vi, en | written |
| da-ngon-ngu-field-acf | Field ACF: dịch riêng hay dùng chung | blueky | page | vi, en | written |
| da-ngon-ngu-ten-site-seo | Tên site, khẩu hiệu và tiêu đề SEO theo tiếng | blueky | page | vi, en | written |
| da-ngon-ngu-chuyen-tu-wpml | Chuyển từ WPML hoặc Polylang sang Blueky | blueky | page | vi, en | written |
| trang-tai-lieu | Trang tài liệu | blueky | group | vi, en | written |
| trang-tai-lieu-tong-quan | Tổng quan Trang tài liệu | blueky | page | vi, en | written |
| trang-tai-lieu-cau-truc | Cấu trúc tài liệu và Kho sự thật | blueky | page | vi, en | written |
| trang-tai-lieu-soan-bai | Soạn một tài liệu bằng Markdown | blueky | page | vi, en | written |
| trang-tai-lieu-khoi-markdown | Khối và cú pháp Markdown của Docs | blueky | page | vi, en | written |
| trang-tai-lieu-giao-dien | Giao diện trang tài liệu | blueky | page | vi, en | written |
| trang-tai-lieu-da-ngon-ngu | Tài liệu nhiều ngôn ngữ | blueky | page | vi, en | written |
| trang-tai-lieu-doc-tren-web | Khách đọc tài liệu ngoài site | blueky | page | vi, en | written |
| trang-tai-lieu-github | Đồng bộ tài liệu với GitHub | blueky | group | vi, en | written |
| trang-tai-lieu-github-cai-dat | Thiết lập đồng bộ tài liệu với GitHub | blueky | page | vi, en | written |
| trang-tai-lieu-github-xung-dot | Xung đột và việc xoá khi đồng bộ GitHub | blueky | page | vi, en | written |
| trang-tai-lieu-ai | SEO, llms.txt và kết nối AI | blueky | group | vi, en | written |
| trang-tai-lieu-seo-llms | SEO và llms.txt cho trang tài liệu | blueky | page | vi, en | written |
| trang-tai-lieu-mcp | Ability MCP của Trang tài liệu | blueky | page | vi, en | written |
| ban-hang | Bán hàng | blueky | group | vi, en | written |
| ban-hang-tong-quan | Tổng quan Bán hàng: thu tiền bằng QR ngân hàng | blueky | page | vi, en | written |
| ban-hang-nhom-thu-tien | Thu tiền | blueky | group | vi, en | written |
| ban-hang-thanh-toan | Quản lý khoản thanh toán | blueky | page | vi, en | written |
| ban-hang-tao-yeu-cau | Tạo yêu cầu thanh toán | blueky | page | vi, en | written |
| ban-hang-giao-dich | Xem giao dịch chuyển khoản | blueky | page | vi, en | written |
| ban-hang-khach-nhan-gi | Khách thấy và nhận gì khi thanh toán | blueky | page | vi, en | written |
| ban-hang-nhom-san-pham | Sản phẩm và thuê bao | blueky | group | vi, en | written |
| ban-hang-san-pham | Sản phẩm và mã nhúng để khách tự mua | blueky | page | vi, en | written |
| ban-hang-thue-bao | Quản lý thuê bao và thu tiền định kỳ | blueky | page | vi, en | written |
| ban-hang-khach-hang | Khách hàng: ai đã mua và còn nợ | blueky | page | vi, en | written |
| ban-hang-nhom-cai-dat | Kết nối và cài đặt | blueky | group | vi, en | written |
| ban-hang-ket-noi-sepay | Kết nối SePay để nhận tiền | blueky | page | vi, en | written |
| ban-hang-cai-dat | Cài đặt chung và thuê bao của Bán hàng | blueky | page | vi, en | written |
| ban-hang-ai-funnelkit | Dùng AI và FunnelKit với Bán hàng | blueky | page | vi, en | written |
| ho-tro-khach-hang | Hỗ trợ khách hàng | blueky | group | vi, en | written |
| ho-tro-khach-hang-tong-quan | Tổng quan Blueky Support: phiếu hỗ trợ và live chat | blueky | page | vi, en | written |
| ho-tro-khach-hang-xu-ly-phieu | Xử lý phiếu hỗ trợ: xem, trả lời và giao phiếu | blueky | page | vi, en | written |
| ho-tro-khach-hang-trang-thai-uu-tien | Trạng thái và mức ưu tiên của phiếu hỗ trợ | blueky | page | vi, en | written |
| ho-tro-khach-hang-phong-ban-nhan-vien | Phòng ban và nhân viên hỗ trợ: chia phiếu tự động | blueky | page | vi, en | written |
| ho-tro-khach-hang-quy-tac-phieu | Quy tắc phiếu, tệp đính kèm và che email | blueky | page | vi, en | written |
| ho-tro-khach-hang-cong-ho-tro | Cổng hỗ trợ: trang để khách hàng gửi và theo dõi phiếu | blueky | page | vi, en | written |
| ho-tro-khach-hang-khach-gui-yeu-cau | Gửi yêu cầu hỗ trợ trên cổng dành cho khách hàng | blueky | page | vi, en | written |
| ho-tro-khach-hang-email-thong-bao | Email thông báo của phiếu hỗ trợ cho khách và nhân viên | blueky | page | vi, en | written |
| ho-tro-khach-hang-ai-mcp | Quản lý phiếu hỗ trợ bằng trợ lý AI qua MCP | blueky | page | vi, en | written |
| ho-tro-khach-hang-live-chat | Live chat | blueky | group | vi, en | written |
| ho-tro-khach-hang-live-chat-tong-quan | Live chat là gì và cách bật nút chat trên site | blueky | page | vi, en | written |
| ho-tro-khach-hang-live-chat-kenh | Kênh Live chat: WhatsApp, Messenger, Zalo và các kênh khác | blueky | page | vi, en | written |
| ho-tro-khach-hang-live-chat-nut | Nút Live chat: biểu tượng, màu, vị trí và liên kết mở chat | blueky | page | vi, en | written |
| ho-tro-khach-hang-live-chat-khung-chat | Khung chat của Live chat: lời chào, thẻ nhắn tin và lời nhắn | blueky | page | vi, en | written |
| ho-tro-khach-hang-live-chat-tro-ly-ai | Trợ lý AI trong Live chat trả lời từ tài liệu của bạn | blueky | page | vi, en | written |
| ho-tro-khach-hang-live-chat-tin-nhan | Tin nhắn từ Live chat đi đâu: phiếu, email và FluentCRM | blueky | page | vi, en | written |
| ho-tro-khach-hang-live-chat-loi-moi | Lời mời Live chat: thẻ nhận quà, bong bóng mời và cộng đồng | blueky | page | vi, en | written |
| ho-tro-khach-hang-live-chat-hien-thi | Hiển thị Live chat: chọn trang hiện nút và người được thấy | blueky | page | vi, en | written |
| ho-tro-khach-hang-live-chat-so-lieu | Số liệu Live chat: lượt mở, bấm quà, liên hệ và đơn hàng | blueky | page | vi, en | written |
| ho-tro-khach-hang-live-chat-ngon-ngu | Live chat đa ngôn ngữ: cài đặt riêng cho mỗi ngôn ngữ | blueky | page | vi, en | written |
| cong-dong | Cộng đồng | blueky | group | vi, en | written |
| cong-dong-tong-quan | Tổng quan Cộng đồng: mở rộng cổng FluentCommunity | blueky | page | vi, en | written |
| cong-dong-bat-dau | Bắt đầu với Blueky Community | blueky | page | vi, en | written |
| cong-dong-giao-dien | Giao diện cổng cộng đồng | blueky | group | vi, en | written |
| cong-dong-trai-nghiem | Trải nghiệm: bật tắt khối giao diện cổng | blueky | page | vi, en | written |
| cong-dong-bang-tin | Bảng tin gọn, nút Đăng bài và bình luận | blueky | page | vi, en | written |
| cong-dong-soan-bai | Soạn bài bằng Markdown trong cổng cộng đồng | blueky | page | vi, en | written |
| cong-dong-hoc-su-kien | Bài học dễ đọc, hộp sự kiện và trang Lịch gọn | blueky | page | vi, en | written |
| cong-dong-dien-thoai | Điện thoại kiểu ứng dụng và Tin nhắn ở đầu trang | blueky | page | vi, en | written |
| cong-dong-toc-do | Tốc độ và sửa lỗi cho cổng cộng đồng | blueky | page | vi, en | written |
| cong-dong-so-lieu | Số liệu cộng đồng và chấm xanh trực tuyến | blueky | page | vi, en | written |
| cong-dong-cho-gop-y | Chờ góp ý, theo dõi bài cần người hướng dẫn | blueky | page | vi, en | written |
| cong-dong-diem-cap | Điểm, cấp và hành trình | blueky | group | vi, en | written |
| cong-dong-cap-do | Gamify và cấp độ mở khoá tính năng | blueky | page | vi, en | written |
| cong-dong-chao-mung | Chào mừng người mới và khoá nhập môn | blueky | page | vi, en | written |
| cong-dong-lo-trinh | Trang Lộ trình bằng shortcode bkc_roadmap | blueky | page | vi, en | written |
| cong-dong-nguoi-la | Mời người lạ tham gia và đăng ký tài khoản | blueky | page | vi, en | written |
| cong-dong-hanh-trinh | Hành trình, đi thử như người mới và đếm lượt bấm | blueky | page | vi, en | written |
| cong-dong-ban-khoa | Thẻ, gói và khoá trả phí | blueky | group | vi, en | written |
| cong-dong-khoa-tra-phi | Bán khoá học trả phí bằng Mua ngay và QR | blueky | page | vi, en | written |
| cong-dong-the-thanh-vien | Thẻ thành viên, gắn thẻ và mở space theo thẻ | blueky | page | vi, en | written |
| cong-dong-goi-thue-bao | Gói thuê bao mở space và khoá học tự động | blueky | page | vi, en | written |
| cong-dong-xem-nhu | Xem như thành viên hoặc người lạ | blueky | page | vi, en | written |
| cong-dong-shortcode | Shortcode số liệu cộng đồng và khoá học | blueky | page | vi, en | written |
| dat-dich-vu | Đặt dịch vụ | blueky | group | vi, en | written |
| dat-dich-vu-tong-quan | Blueky Booking là gì và bắt đầu từ đâu | blueky | page | vi, en | written |
| dat-dich-vu-loai-dat-cho | Bật loại đặt chỗ trong Cài đặt đặt chỗ | blueky | page | vi, en | written |
| dat-dich-vu-tour | Đặt tour | blueky | group | vi, en | written |
| dat-dich-vu-tour-bai-tour | Bài tour và nội dung trang tour | blueky | page | vi, en | written |
| dat-dich-vu-tour-gia | Giá, ngày, điểm đón và dịch vụ thêm của tour | blueky | page | vi, en | written |
| dat-dich-vu-tour-thanh-toan-them | Tuỳ chọn thanh toán thêm cho tour | blueky | page | vi, en | written |
| dat-dich-vu-tour-truong-nhap | Sửa trường nhập của Tour trong ACF | blueky | page | vi, en | written |
| dat-dich-vu-tour-form | Form đặt tour của khách và shortcode bk_booking | blueky | page | vi, en | written |
| dat-dich-vu-tour-lich | Lịch đặt tour: xem đơn theo ngày đi | blueky | page | vi, en | written |
| dat-dich-vu-ban-lich | Đặt bàn và lịch hẹn | blueky | group | vi, en | written |
| dat-dich-vu-nha-hang | Nhà hàng: giờ mở cửa, sức chứa và đặt bàn | blueky | page | vi, en | written |
| dat-dich-vu-tu-van | Dịch vụ tư vấn: lịch làm việc và khung giờ hẹn | blueky | page | vi, en | written |
| dat-dich-vu-form-ban-lich | Form đặt bàn và lịch hẹn của khách | blueky | page | vi, en | written |
| dat-dich-vu-don-ban-lich | Đơn đặt bàn, lịch hẹn và cách xác nhận đơn | blueky | page | vi, en | written |
| dat-dich-vu-goi-mon | Gọi món: thực đơn có giỏ hàng cho nhà hàng | blueky | page | vi, en | written |
| dat-dich-vu-don-goi-mon | Đơn gọi món: theo dõi và chuyển trạng thái | blueky | page | vi, en | written |
| dat-dich-vu-bao-gia | Báo giá và hoá đơn | blueky | group | vi, en | written |
| dat-dich-vu-bao-gia-danh-sach | Báo giá và hoá đơn: danh sách và theo dõi trạng thái | blueky | page | vi, en | written |
| dat-dich-vu-bao-gia-soan | Soạn báo giá và hoá đơn từng bước | blueky | page | vi, en | written |
| dat-dich-vu-bao-gia-trang-khach | Trang báo giá của khách: xem, chấp nhận và thanh toán | blueky | page | vi, en | written |
| dat-dich-vu-bao-gia-cai-dat | Cài đặt báo giá và hoá đơn: thuế, cọc, số phiếu | blueky | page | vi, en | written |
| dat-dich-vu-thanh-toan | Cách thu tiền, giữ chỗ và điều kiện WooCommerce | blueky | page | vi, en | written |
| dat-dich-vu-email | Email Blueky Booking gửi đi khi nào và tới ai | blueky | page | vi, en | written |
| dat-dich-vu-mcp | Ability MCP của Blueky Booking cho trợ lý AI | blueky | page | vi, en | written |
| dat-dich-vu-su-co | Xử lý lỗi đặt chỗ thường gặp | blueky | page | vi, en | written |
| dang-nhap-sso | Đăng nhập SSO | blueky | group | vi, en | written |
| dang-nhap-sso-tong-quan | Đăng nhập SSO là gì và bắt đầu từ đâu | blueky | page | vi, en | written |
| dang-nhap-sso-bat-dau | Cho app đăng nhập được bằng tài khoản site | blueky | page | vi, en | written |
| dang-nhap-sso-ung-dung | Thêm và quản lý app được đăng nhập | blueky | page | vi, en | written |
| dang-nhap-sso-thiet-lap | Chọn trang đăng nhập và dữ liệu gửi cho app | blueky | page | vi, en | written |
| dang-nhap-sso-ket-noi | Địa chỉ kết nối và khoá ký cho lập trình viên | blueky | page | vi, en | written |
| dang-nhap-sso-du-lieu-app | Dữ liệu app nhận được khi người dùng đăng nhập | blueky | page | vi, en | written |
| dang-nhap-sso-webhook | Báo cho app khi thành viên thay đổi bằng webhook | blueky | page | vi, en | written |
| dang-nhap-sso-su-co | Sửa lỗi khi đăng nhập SSO không chạy | blueky | page | vi, en | written |
| email | Gửi email | blueky | group | vi, en | written |
| email-tong-quan | Tổng quan Email: ai gửi thư gì và cách chặn spam | blueky | page | vi, en | written |
| email-khong-toi-khach | Email không tới khách hoặc vào thư rác | blueky | page | vi, en | written |
| email-chan-spam-gio-bo-do | Chặn bot spam làm email giỏ hàng bỏ rơi gửi tràn lan | blueky | page | vi, en | written |
| khoa-hoc | Khoá học | blueky | group | vi, en | written |
| khoa-hoc-tong-quan | Tổng quan Khoá học: bán và dạy khoá online | blueky | page | vi, en | written |
| khoa-hoc-tao-khoa | Tạo khoá học, học phần và bài đầu tiên | blueky | page | vi, en | written |
| khoa-hoc-cac-o-bai-hoc | Các ô của bài học và cách ghi câu hỏi | blueky | page | vi, en | written |
| khoa-hoc-tien-do-cap-do | Tiến độ, cấp độ và bài kiểm tra vượt chặng | blueky | page | vi, en | written |
| khoa-hoc-ve-dich-ban-tin | Cài vạch đích, link sản phẩm và bản tin | blueky | page | vi, en | written |
| khoa-hoc-tai-nguyen | Tạo trang Tài nguyên cho khoá học | blueky | page | vi, en | written |
| khoa-hoc-tham-chieu | Tham chiếu Khoá học: shortcode, dữ liệu Google, bảo mật | blueky | page | vi, en | written |
