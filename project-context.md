# project-context.md — HENO Tingee Gateway for WooCommerce

> Ảnh chụp hiện trạng codebase, lập ngày 2026-12-04 từ commit `988a8e6` (nhánh `main`).
> Mục đích: giúp AI/dev mới nắm nhanh dự án trước khi thêm tính năng.
> File này chỉ MÔ TẢ những gì đang có trong code. Quy tắc làm việc nằm ở `CLAUDE.md`; yêu cầu sản phẩm ở `product-spec.md`; thứ tự task ở `implementation-plan.md`; lịch sử ở `change-log.md`.
> Khi code và file này mâu thuẫn, code là đúng — hãy cập nhật lại file này.

---

## 1. Tổng quan

- **Sản phẩm**: plugin WordPress tích hợp cổng thanh toán **Tingee (by HENO)** vào **WooCommerce**: hiển thị VietQR, nhận Webhook IPN, tự động gạch nợ đơn hàng.
- **Tên phát hành**: `HENO Tingee Gateway for WooCommerce`, phiên bản `1.0.0`, giấy phép GPL-2.0-or-later.
- **Trạng thái**: toàn bộ task trong `implementation-plan.md` (GĐ0 → GĐ9) đã đánh dấu xong, kể cả submit WordPress.org và bản dịch.
- **Repo**: `origin` = `github.com/masonnguyen1243/tingee-gateway-plugin`, nhánh chính `main`.
- **Ngôn ngữ làm việc**: comment và chuỗi giao diện gốc bằng tiếng Việt; tên hàm, biến, class bằng tiếng Anh.

---

## 2. Công nghệ

| Lớp | Công nghệ | Ghi chú |
|---|---|---|
| Nền tảng | WordPress ≥ 5.6, WooCommerce ≥ 5.0 (tested 9.0) | Khai báo trong plugin header và `readme.txt` |
| Backend | PHP ≥ 7.2, thuần thủ tục + class, không namespace | Không dùng Composer, không autoloader |
| Frontend admin & thank-you | jQuery (ES5, IIFE) | Không có bước build |
| Checkout Blocks | JS thuần dùng global `wc.*` và `wp.*`, `createElement` thay cho JSX | Không có bước build |
| CSS | Một file `checkout.css`, đặt tên kiểu BEM với tiền tố `tingee-` | |
| HTTP ra ngoài | `wp_remote_get` / `wp_remote_post` | Chỉ trong `Tingee_API` |
| i18n | gettext `.pot` / `.po` / `.mo` | Text domain `heno-tingee-gateway-for-woocommerce` |
| Log | `wc_get_logger()` | |

**Không có trong repo**: `composer.json`, `package.json`, cấu hình PHPCS, bộ test tự động, CI, `.gitignore`. Kiểm tra chất lượng đến nay làm thủ công bằng plugin **Plugin Check** (theo `change-log.md`).

---

## 3. Cấu trúc thư mục

```
Plugin/                               # gốc repo
├── CLAUDE.md                         # quy tắc cho AI/dev (đọc trước)
├── product-spec.md                   # yêu cầu sản phẩm, acceptance criteria
├── implementation-plan.md            # danh sách task theo giai đoạn (đã xong hết)
├── change-log.md                     # nhật ký triển khai theo ngày (file chính)
├── project-context.md                # file này
├── _bmad/, _bmad-output/, .claude/   # công cụ BMad, không phải mã plugin
└── tingee-gateway/                   # MÃ NGUỒN PLUGIN (thư mục được đóng gói)
    ├── tingee-gateway.php            # bootstrap: header, hằng số, hook, 3 AJAX handler
    ├── uninstall.php                 # xoá option khi gỡ plugin
    ├── readme.txt                    # readme chuẩn WordPress.org
    ├── change-log.md                 # ghi chú 2 thay đổi 1.1.0 / 1.1.1 (xem mục 10)
    ├── includes/
    │   ├── class-tingee-api.php      # Tingee_API: chữ ký, timestamp, gọi API, verify webhook
    │   ├── class-tingee-gateway.php  # Tingee_Gateway: settings, process_payment, thank-you
    │   ├── class-tingee-webhook.php  # Tingee_Webhook: REST endpoint IPN
    │   ├── class-tingee-blocks.php   # Tingee_Gateway_Blocks: tích hợp Checkout Blocks
    │   └── class-tingee-settings.php # Tingee_Settings: class RỖNG (stub)
    ├── assets/
    │   ├── js/admin.js               # trang Settings: test kết nối, chọn tài khoản VA
    │   ├── js/checkout.js            # trang thank-you: poll trạng thái, nút sao chép
    │   ├── js/blocks.js              # đăng ký payment method cho Checkout Blocks
    │   ├── css/checkout.css          # style hộp QR trên thank-you
    │   └── images/logo_heno.png      # chưa được tham chiếu trong code
    └── languages/                    # .pot + vi_VN + en_US (.po/.mo)
```

---

## 4. Kiến trúc

### 4.1 Khởi động (`tingee-gateway.php`)

1. Định nghĩa hằng số: `TINGEE_PLUGIN_VERSION`, `TINGEE_PLUGIN_DIR`, `TINGEE_PLUGIN_URL`, `TINGEE_PLUGIN_FILE`.
2. `before_woocommerce_init` → `tingee_declare_hpos_compatibility()` khai báo tương thích `custom_order_tables`.
3. `plugins_loaded` (priority 0) → `tingee_init()`: nếu thiếu `WC_Payment_Gateway` thì hiện admin notice và dừng; ngược lại gọi `tingee_load_classes()`.
4. `tingee_load_classes()` `require_once` theo thứ tự API → Settings → Gateway → Webhook, đăng ký filter `woocommerce_payment_gateways`, hook `woocommerce_blocks_payment_method_type_registration`, rồi `new Tingee_Webhook()`.
5. `class-tingee-blocks.php` chỉ được nạp bên trong callback của hook Blocks, sau khi kiểm tra `AbstractPaymentMethodType` tồn tại.

### 4.2 Các lớp và trách nhiệm

| Thành phần | Kiểu | Trách nhiệm |
|---|---|---|
| `Tingee_API` | class toàn phương thức `static` | Điểm duy nhất gọi HTTP sang Tingee. Sinh timestamp `yyyyMMddHHmmssSSS` (Asia/Ho_Chi_Minh), sinh chữ ký `HMAC_SHA512(timestamp + ":" + body, secret)`, chuẩn hoá response, verify chữ ký webhook bằng `hash_equals`, `mask_secret()`. |
| `Tingee_Gateway` | `extends WC_Payment_Gateway`, id `tingee_gateway` | Khai báo form settings, render các field tuỳ biến, `process_payment()` (Chế độ A và B), enqueue asset, render trang thank-you. |
| `Tingee_Webhook` | class thường, khởi tạo một lần | Đăng ký REST route, verify chữ ký, phân loại payload A/B, tìm đơn, idempotency, đối soát số tiền, `payment_complete()`. |
| `Tingee_Gateway_Blocks` | `final`, `extends AbstractPaymentMethodType` | Đăng ký script `tingee-blocks`, truyền `title` / `description` / `supports` sang JS. |
| `Tingee_Settings` | class rỗng | Không có logic. Field settings thực tế nằm trong `Tingee_Gateway::init_form_fields()`. |
| Hàm `tingee_ajax_*` | hàm toàn cục trong file chính | 3 AJAX handler (mục 6.2). |

**Quy ước tách lớp đang được giữ**: Gateway và Webhook không gọi `wp_remote_*` trực tiếp, mọi thứ đi qua `Tingee_API`.

### 4.3 Luồng thanh toán

**Chế độ A — QR + Webhook (mặc định, `integration_mode = mode_a`)**

1. `process_payment()` kiểm tra có `va_account_number`, `bank_bin`, `client_id`, `secret_token`.
2. Gọi `Tingee_API::create_static_qr()` → `POST /v1/generate-viet-qr` với `accountNumber`, `bankBin`, `amount` (int VND), `content` (= số đơn hàng WC).
3. Lưu order meta (mục 5.2), chuyển đơn sang `on-hold`, xoá giỏ, redirect tới trang thank-you.
4. `thankyou_page()` render ảnh QR (URL, data URI hoặc base64 thô), bảng thông tin chuyển khoản, nút sao chép.
5. `checkout.js` poll `tingee_check_status` mỗi 5 giây, tối đa 36 lần (3 phút); khi `paid` thì hiện thành công và chuyển tới trang xem đơn sau 3 giây.
6. Webhook về → khớp đơn → `payment_complete()`.

> Hiện Chế độ A dùng **Static QR**, không phải Dynamic QR. Lý do ghi ở GĐ 7B của `implementation-plan.md`: tài khoản Tingee trả lỗi `1018` khi gọi `/v1/generate-dynamic-qr`. `Tingee_API::create_dynamic_qr()` vẫn còn nhưng không nơi nào gọi.

**Chế độ B — Redirect (`integration_mode = mode_b`)**

1. `process_payment_mode_b()` sinh `requestId` (UUID v4) và `orderId` = `WC-<số đơn đã lọc ký tự>`.
2. Gọi `Tingee_API::create_payment_link()` → `POST /v1/payment-gateway/create-link` với `requestId`, `orderId`, `amount`, `description`, `returnUrl`, `expireInMinute` (30), `customerEmail`.
3. Lưu `_tingee_order_id_ext`, `_tingee_amount`; đơn `on-hold`; redirect sang Checkout URL.
4. Khách quay về `returnUrl` (trang thank-you) → hiện màn hình chờ, JS poll như Chế độ A.

### 4.4 Luồng webhook (`Tingee_Webhook::handle`)

1. Thiếu Secret Token → 500. Thiếu header `x-request-timestamp` hoặc `x-signature` → 401. Sai chữ ký → 401.
2. Body không phải JSON object → 400.
3. Payload có `orderId` và `status` → `handle_mode_b()`; còn lại xử lý như Chế độ A.
4. **Khớp đơn Chế độ A**:
   - Có `additionalData[].billId` → tìm theo meta `_tingee_bill_id`.
   - Không có `billId` → bước 1 khớp `content` với `_tingee_purpose` (đơn `on-hold`, phương thức Tingee); bước 2 fallback theo `_tingee_amount`, chỉ nhận khi có **đúng một** đơn `on-hold` cùng số tiền.
5. **Khớp đơn Chế độ B**: theo meta `_tingee_order_id_ext`. Chỉ gạch nợ khi `status = success` và `statusCode = 00`.
6. **Idempotency**: Chế độ A dùng `transactionCode`, Chế độ B dùng `requestId` của webhook; cả hai lưu thành mảng trong order meta.
7. **Đối soát**: số tiền nhận ≥ số tiền kỳ vọng (`_tingee_amount` > 0) → ghi order note + `payment_complete()`; thiếu → ghi note cảnh báo, giữ `on-hold`.
8. Mọi trường hợp đã qua bước verify (kể cả không tìm thấy đơn) trả HTTP 200 với `{ "code": "00", ... }` để Tingee ngừng retry.

---

## 5. Dữ liệu

Plugin **không tạo bảng riêng**. Toàn bộ dữ liệu nằm trong cơ chế có sẵn của WordPress/WooCommerce.

### 5.1 Settings — `wp_options`

Một option duy nhất: `woocommerce_tingee_gateway_settings` (do WooCommerce Settings API quản lý).

| Khoá | Ý nghĩa |
|---|---|
| `enabled` | `yes` / `no` |
| `title`, `description` | Hiển thị ở checkout |
| `environment` | `production` (mặc định) hoặc `sandbox` → chọn base URL |
| `client_id`, `secret_token` | Thông tin xác thực Tingee |
| `va_account_number`, `bank_bin`, `bank_name_full`, `bank_name_short` | Điền tự động qua bộ chọn tài khoản VA (hidden input) |
| `integration_mode` | `mode_a` (mặc định) hoặc `mode_b` |

Các field `test_connection`, `va_account_selector`, `webhook_url`, `connection_section`, `webhook_section` chỉ để hiển thị.

### 5.2 Order meta (đọc/ghi qua API HPOS-safe)

| Meta key | Ghi ở đâu | Ý nghĩa |
|---|---|---|
| `_tingee_qr_code` | `process_payment` (A) | Ảnh QR (`qrCodeImage`) |
| `_tingee_qr_account` | `process_payment` (A) | Số VA hiển thị cho khách |
| `_tingee_amount` | A và B | Số tiền kỳ vọng (int VND) |
| `_tingee_purpose` | A | Nội dung chuyển khoản = số đơn hàng |
| `_tingee_qr_type` | A | Luôn là `static` |
| `_tingee_order_id_ext` | B | `orderId` đã gửi cho Tingee |
| `_tingee_processed_transactions` | Webhook A | Mảng `transactionCode` đã xử lý |
| `_tingee_processed_webhooks_b` | Webhook B | Mảng `requestId` webhook đã xử lý |
| `_tingee_bill_id` | *không nơi nào ghi* | Webhook vẫn tra cứu theo khoá này (di sản Dynamic QR) |

`uninstall.php` chỉ xoá option settings, cố ý giữ lại order meta.

---

## 6. Giao diện tích hợp

### 6.1 API Tingee đang dùng

Base URL: production `https://open-api.tingee.vn`, sandbox `https://uat-open-api.tingee.vn`.
Header mọi request: `Content-Type: application/json`, `x-client-id`, `x-request-timestamp`, `x-signature`.

| Phương thức `Tingee_API` | Endpoint | Dùng ở |
|---|---|---|
| `get_banks()` | `GET /v1/get-banks` | Test kết nối, tra tên ngân hàng theo BIN |
| `get_va_accounts()` | `POST /v1/get-va-paging` | Bộ chọn tài khoản VA |
| `create_static_qr()` | `POST /v1/generate-viet-qr` | Chế độ A |
| `create_payment_link()` | `POST /v1/payment-gateway/create-link` | Chế độ B |
| `create_dynamic_qr()` | `POST /v1/generate-dynamic-qr` | Chưa dùng |

`Tingee_API::request()` luôn trả mảng chuẩn hoá `{ success, data, tingee_code, message, http_code }`; `http_code = 0` nghĩa là lỗi cục bộ (thiếu cấu hình, lỗi mạng). Nó xử lý 3 dạng response: mảng thẳng, object có `code`, object không có `code`. Request GET vẫn ký với body `"{}"`.

### 6.2 Endpoint do plugin cung cấp

| Loại | Tên | Quyền | Nonce |
|---|---|---|---|
| REST | `POST /wp-json/tingee-gateway/v1/webhook` | công khai (`__return_true`), xác thực bằng chữ ký HMAC | — |
| AJAX | `tingee_test_connection` | đăng nhập + `manage_woocommerce` | `tingee_test_connection_nonce` |
| AJAX | `tingee_fetch_accounts` | đăng nhập + `manage_woocommerce` | dùng chung `tingee_test_connection_nonce` |
| AJAX | `tingee_check_status` | cả khách vãng lai (`nopriv`) | `tingee_check_status_{order_id}` |

### 6.3 Hook WordPress/WooCommerce đang gắn

`before_woocommerce_init`, `plugins_loaded`, `admin_notices`, `woocommerce_payment_gateways`, `woocommerce_blocks_payment_method_type_registration`, `rest_api_init`, `wp_ajax_*`, `woocommerce_update_options_payment_gateways_tingee_gateway`, `admin_enqueue_scripts`, `wp_enqueue_scripts`, `woocommerce_thankyou_tingee_gateway`.

### 6.4 Asset và biến JS

| Handle | File | Nạp khi | Dữ liệu PHP → JS |
|---|---|---|---|
| `tingee-admin` | `assets/js/admin.js` | WC Settings → tab `checkout`, section `tingee_gateway` | `tingeeAdmin` { `ajaxUrl`, `nonce`, `i18n` } |
| `tingee-checkout` (JS + CSS) | `checkout.js`, `checkout.css` | trang order-received của đơn dùng Tingee | `tingeeCheckout` { `ajaxUrl`, `i18n` } |
| `tingee-blocks` | `assets/js/blocks.js` | Checkout Blocks | `getSetting('tingee_gateway_data')` |

---

## 7. Coding conventions quan sát được

**Đặt tên**
- Hàm toàn cục `tingee_*`; class `Tingee_*`; hằng số `TINGEE_*`; order meta `_tingee_*`; handle script `tingee-*`; class CSS `tingee-*` (BEM: `tingee-payment-box__title`).
- File class theo mẫu `class-tingee-<tên>.php`, mỗi file một class.

**PHP**
- Chuẩn WPCS: thụt lề bằng tab, `array()` thay cho `[]`, điều kiện Yoda (`'mode_b' === $x`), khoảng trắng trong ngoặc.
- Mọi file mở đầu bằng guard `if ( ! defined( 'ABSPATH' ) ) { exit; }` (`uninstall.php` dùng `WP_UNINSTALL_PLUGIN`).
- DocBlock đầy đủ `@param` / `@return`, comment giải thích bằng tiếng Việt, chia khối bằng dòng kẻ `// -----`.
- Comment tham chiếu mã task (`T4.3`, `T5.2`...) tại chỗ triển khai.
- Cú pháp giữ mức PHP 7.2: không typed property, không arrow function, không `match`.

**Bảo mật**
- Input: `sanitize_text_field( wp_unslash( $_POST[...] ) )`, `absint()`.
- Output: `esc_html()`, `esc_attr()`, `esc_url()`, `wp_kses_post()`; trong JS admin dùng helper `escHtml()`.
- AJAX admin: `check_ajax_referer()` + `current_user_can( 'manage_woocommerce' )`.
- So sánh chữ ký bằng `hash_equals()`; không log secret, chữ ký nhận được được mask qua `mask_secret()`.
- Chỗ cố ý bỏ qua luật PHPCS đều có `// phpcs:ignore <tên luật>` ngay tại dòng.

**WooCommerce**
- Đơn hàng: chỉ `wc_get_order()`, `wc_get_orders()`, `$order->get_meta()`, `$order->update_meta_data()`, `$order->save()`. Không dùng `get_post_meta()`.
- Field settings tuỳ biến: khai báo `type` riêng trong `init_form_fields()` rồi viết `generate_{type}_html()` trả chuỗi qua `ob_start()`.
- Lỗi ở checkout: `wc_add_notice( ..., 'error' )` rồi `return array( 'result' => 'failure' )`.
- Trạng thái đơn: `on-hold` khi chờ, `payment_complete()` khi đủ tiền; order note là ghi chú admin (tham số thứ hai `false`).

**i18n**
- Mọi chuỗi bọc `__()` / `esc_html__()` / `esc_attr__()` / `esc_html_e()` với text domain `heno-tingee-gateway-for-woocommerce`.
- Chuỗi gốc (msgid) viết bằng **tiếng Việt**; tiếng Anh là bản dịch `en_US`.
- Chuỗi có placeholder luôn kèm comment `/* translators: ... */`.
- Không gọi `load_plugin_textdomain()`.

**JavaScript**
- ES5 (`var`, function thường), bọc IIFE, `'use strict'`, khai báo `/* global ... */` ở đầu file.
- Chuỗi hiển thị lấy từ object `i18n` do PHP truyền sang, không viết cứng (trừ fallback title trong `blocks.js`).

**Design pattern**
- Facade tĩnh cho API ngoài (`Tingee_API`).
- Template method của WooCommerce (`WC_Payment_Gateway`, `AbstractPaymentMethodType`).
- Hook/filter để nối các phần; không có service container hay dependency injection.
- Kết quả gọi API trả về dạng mảng chuẩn hoá thay vì ném exception.

**Log**
- `Tingee_API` ghi vào nguồn `heno-tingee-gateway-for-woocommerce`; `Tingee_Webhook` ghi vào nguồn `tingee-webhook`. Xem tại WooCommerce → Trạng thái → Nhật ký.

---

## 8. Chức năng hiện có

- Kiểm tra phụ thuộc WooCommerce, hiện admin notice nếu thiếu.
- Khai báo tương thích HPOS.
- Trang cấu hình: bật/tắt, tiêu đề, mô tả, môi trường, Client ID, Secret Token, nút kiểm tra kết nối, bộ chọn tài khoản VA tự tải từ Tingee, URL webhook chỉ đọc, chọn chế độ A/B.
- Chế độ A: tạo Static VietQR, hiển thị QR + thông tin chuyển khoản + nút sao chép trên trang thank-you.
- Chế độ B: tạo link thanh toán và redirect sang Tingee, màn hình chờ khi quay về.
- Poll trạng thái đơn tự động ở trang thank-you.
- Webhook IPN: verify chữ ký, idempotency, đối soát số tiền, xử lý thiếu tiền, ghi order note.
- Tích hợp Checkout Blocks.
- Ghi log qua WC Logger.
- Bản dịch `vi_VN` và `en_US`.
- Dọn option khi gỡ plugin.

**Chưa có**: hoàn tiền (ngoài phạm vi v1.0 theo `product-spec.md`), Dynamic QR đang hoạt động, test tự động.

---

## 9. Quy tắc khi thêm tính năng mới

Các quy tắc bắt buộc đầy đủ nằm ở `CLAUDE.md`. Phần dưới là cách áp chúng vào cấu trúc đang có:

1. **Không tạo lại project, không đổi kiến trúc.** Thêm vào đúng lớp đang giữ trách nhiệm đó.
2. **Endpoint Tingee mới** → thêm phương thức `static` vào `Tingee_API`, gọi qua `self::request()`. Không gọi `wp_remote_*` ở nơi khác. Chỉ dùng endpoint/field có trong tài liệu https://developers.tingee.vn.
3. **Field settings mới** → thêm vào `Tingee_Gateway::init_form_fields()`; nếu cần giao diện riêng thì viết `generate_{type}_html()`. Giá trị tự nằm trong option `woocommerce_tingee_gateway_settings`.
4. **Dữ liệu gắn với đơn hàng** → order meta với tiền tố `_tingee_`, qua `$order->update_meta_data()` + `$order->save()`.
5. **AJAX handler mới** → hàm `tingee_ajax_<tên>()` trong `tingee-gateway.php`, có nonce, kiểm tra quyền, sanitize input.
6. **Xử lý webhook mới** → trong `Tingee_Webhook`, đặt SAU bước verify chữ ký, có idempotency, trả 200 cho payload hợp lệ.
7. **File class mới** → `includes/class-tingee-<tên>.php`, có guard `ABSPATH`, `require_once` trong `tingee_load_classes()`.
8. **Chuỗi hiển thị mới** → bọc hàm dịch với text domain `heno-tingee-gateway-for-woocommerce`, viết msgid bằng tiếng Việt như phần còn lại, rồi cập nhật `.pot` / `.po` / `.mo`.
9. **JS mới** → ES5 + jQuery theo kiểu hiện có, không đưa thêm bước build.
10. **Giữ tương thích** PHP 7.2, WordPress 5.6, HPOS, cả checkout cổ điển lẫn Blocks.
11. **Xong mỗi task** → ghi `change-log.md` ở gốc repo và đánh dấu trong `implementation-plan.md` (theo `CLAUDE.md` mục 5).

---

## 10. Điểm lệch giữa tài liệu và code

Ghi nhận khi phân tích, chưa sửa gì. Nên đọc trước khi dựa vào tài liệu cũ.

| # | Quan sát | Vị trí |
|---|---|---|
| 1 | `CLAUDE.md` và `product-spec.md` ghi text domain là `tingee-gateway`; code và file dịch dùng `heno-tingee-gateway-for-woocommerce` (đổi ngày 2026-06-20 theo `change-log.md`). | `CLAUDE.md` mục 2; `product-spec.md` F8 |
| 2 | `CLAUDE.md` mô tả `class-tingee-settings.php` chứa field cấu hình; thực tế class rỗng, field nằm trong `Tingee_Gateway`. | `includes/class-tingee-settings.php` |
| 3 | `uninstall.php` đọc khoá `keep_data_on_uninstall` nhưng form settings không có field này, nên gỡ plugin luôn xoá settings. `readme.txt` (FAQ) lại nói chỉ xoá khi bật tuỳ chọn "Xóa dữ liệu khi gỡ cài đặt". | `uninstall.php:21`; `readme.txt:107` |
| 4 | `readme.txt` ghi plugin không gửi thông tin cá nhân của khách (tên, email, địa chỉ) cho Tingee; Chế độ B có gửi `customerEmail` = email thanh toán. | `readme.txt:116`; `class-tingee-gateway.php:626` |
| 5 | Chế độ A được gọi là "QR động" trong spec và nhiều comment, nhưng đang chạy Static QR; `_tingee_bill_id` không còn được ghi dù webhook vẫn tra cứu. | `class-tingee-gateway.php:524`; `class-tingee-webhook.php:179` |
| 6 | Webhook chỉ verify chữ ký, không kiểm tra `x-request-timestamp` có cũ quá 10 phút hay không. | `class-tingee-webhook.php:91-115` |
| 7 | Có hai file change-log. File trong `tingee-gateway/` ghi phiên bản `1.1.0` và `1.1.1` (2026-06-05), trong khi plugin header, hằng số và `Stable tag` vẫn là `1.0.0`. | `tingee-gateway/change-log.md` |
| 8 | Comment trong `process_payment()` chỉ nguồn log là "tingee-gateway"; nguồn thực tế là `heno-tingee-gateway-for-woocommerce` và `tingee-webhook`. | `class-tingee-gateway.php:533` |
| 9 | `readme.txt` chỉ liệt kê base URL production ở mục External Services; code có thêm `uat-open-api.tingee.vn` cho sandbox. | `readme.txt:125`; `class-tingee-api.php:41` |
| 10 | `assets/images/logo_heno.png` không được tham chiếu; `$this->icon` của gateway để trống. | `class-tingee-gateway.php:67` |
