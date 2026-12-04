<!-- bmad:context -->
<!-- Verified 2026-12-04 against 988a8e6. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## HENO Tingee Gateway for WooCommerce

Plugin WordPress tích hợp cổng thanh toán Tingee (by HENO) vào WooCommerce, tương tự SePay Gateway: khách đặt hàng → hiện VietQR hoặc redirect sang Tingee → Tingee gửi Webhook IPN → plugin tự gạch nợ. PHP và jQuery, không có bước build. Mã plugin nằm trong `tingee-gateway/`; yêu cầu sản phẩm ở `product-spec.md`; ticket và tài liệu planning của BMad ở `_bmad-output/`. Chủ dự án là Cường, chưa từng làm plugin WordPress.

## Policy

- Trả lời và viết comment giải thích bằng tiếng Việt; tên hàm, biến, class bằng tiếng Anh.
- Viết code rõ ràng, có comment giải thích, không "thông minh quá mức" — Cường phải đọc hiểu được.
- Chỉ dùng endpoint và field có trong https://developers.tingee.vn. Không chắc một field tồn tại → dừng lại hỏi hoặc kiểm tra lại tài liệu, không đoán.
- Không commit secret (Client ID, Secret Token, API key); chúng chỉ nằm trong settings của plugin, lưu qua WordPress Options API.
- Không log secret; khi debug thì mask bằng `Tingee_API::mask_secret()`.
- Thay đổi không nằm trong spec hoặc ticket → xác nhận với Cường trước khi làm.
- Việc mới lấy từ ticket BMad trong `_bmad-output/`; không thêm task vào `implementation-plan.md`, file đó là lịch sử đã hoàn thành.
- Trước khi code: đọc ticket và mục liên quan trong `product-spec.md` để chắc acceptance criteria.
- Mỗi phiên làm đúng một task; không tự làm task kế tiếp khi chưa được yêu cầu.
- Xong một task → ghi vào `change-log.md` ở gốc repo (ngày, version, mô tả thay đổi), rồi đánh dấu task đó đã hoàn thành.
- Escape mọi output (`esc_html()`, `esc_attr()`, `esc_url()`, `wp_kses_post()`), sanitize mọi input (`sanitize_text_field()`, `absint()`, `sanitize_email()`, `wp_unslash()`), nonce cho mọi form và AJAX — ba lỗi này là lý do WordPress.org từ chối plugin nhiều nhất. Tự rà trước khi báo xong.
- Webhook: verify `x-signature` = `HMAC_SHA512(requestTimestamp + ':' + body, secretToken)` trước mọi xử lý; sai chữ ký → trả 401, không xử lý.
- Endpoint webhook không yêu cầu đăng nhập (Tingee gọi từ ngoài) nên càng phải verify chữ ký chặt; đăng ký qua `register_rest_route` hoặc `woocommerce_api_*` với `permission_callback` hợp lý.
- Webhook có thể bị retry tối đa 5 lần: lưu mã giao dịch đã xử lý vào order meta; đã xử lý → trả 200 và bỏ qua.
- Chữ ký request: `x-signature = HMAC_SHA512(x-request-timestamp + ":" + requestBody, secretToken)`; timestamp `yyyyMMddHHmmssSSS` múi giờ UTC+7, không cũ quá 10 phút; `requestBody` là JSON minified — format lại JSON là sai chữ ký.
- Giữ tương thích PHP 7.2+ và WordPress 5.6+; không dùng cú pháp PHP 8-only khi chưa kiểm tra.
- Hỗ trợ cả checkout shortcode cũ lẫn Cart & Checkout Blocks.
- Không chắc quy tắc WordPress.org → xem https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/

## Where things are

- Gọi API Tingee và sinh chữ ký: `tingee-gateway/includes/class-tingee-api.php`
- Settings, `process_payment()`, trang thank-you: `tingee-gateway/includes/class-tingee-gateway.php`
- Webhook IPN: `tingee-gateway/includes/class-tingee-webhook.php`
- Thêm tính năng hoặc sửa luồng thanh toán, webhook? Đọc `project-context.md` trước — luồng chế độ A/B, order meta, danh sách endpoint.
- `tingee-gateway/readme.txt` theo định dạng readme của WordPress.org; không chuyển sang `.md`.

## Running and verifying

- Repo không có test tự động, linter hay CI. Không báo "đã test"; liệt kê các bước Cường cần test thủ công trên LocalWP.
- Báo cáo sau mỗi task: đã làm gì, file nào thay đổi, cần Cường test gì.

## Conventions that differ from defaults

- Theo WordPress Coding Standards cho PHP, JS, CSS: thụt lề bằng tab, luôn `<?php`, không short tag.
- Prefix: hàm `tingee_`, class `Tingee_`, hằng số `TINGEE_`, option key `tingee_gateway_`, order meta `_tingee_`.
- Text domain là `heno-tingee-gateway-for-woocommerce`; mọi chuỗi hiển thị bọc trong `__()`, `esc_html__()`, `esc_attr__()`.
- Chuỗi gốc để dịch viết bằng tiếng Việt; thêm chuỗi mới thì cập nhật `.pot`, `.po`, `.mo` trong `tingee-gateway/languages/`.
- Đơn hàng chỉ đọc/ghi qua `wc_get_order()`, `$order->get_meta()`, `$order->update_meta_data()`; không gọi `get_post_meta()` lên order, vì plugin khai báo tương thích HPOS.
- Mọi lời gọi HTTP sang Tingee đi qua `Tingee_API`; gateway và webhook không gọi `wp_remote_*` trực tiếp. Webhook xử lý độc lập; không nhồi mọi thứ vào một file.
- Field settings khai báo trong `Tingee_Gateway::init_form_fields()`; `Tingee_Settings` là class rỗng, không thêm field vào đó.
- Version phải khớp ở ba chỗ: header `Version` và `TINGEE_PLUGIN_VERSION` trong `tingee-gateway/tingee-gateway.php`, `Stable tag` trong `tingee-gateway/readme.txt`.

## Known pitfalls

- Chế độ A đang dùng Static QR (`/v1/generate-viet-qr`), không phải QR động: tài khoản Tingee trả lỗi 1018 với `/v1/generate-dynamic-qr`. Webhook vì thế khớp đơn theo nội dung chuyển khoản, không có `billId`.

<!-- /bmad:context -->
