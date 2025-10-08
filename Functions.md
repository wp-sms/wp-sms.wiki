# 📱 WP SMS – Core & Utility Functions

This page documents all major **WP SMS** functions available for developers to integrate SMS, forms, and gateway operations into custom code or themes.

---

## ⚙️ Core Functions

### `wp_sms_send( $to, $msg, $is_flash = false, $from = null, $mediaUrls = [] )`
Sends one or more SMS messages using the currently configured gateway.

**Parameters**

| Name | Type | Description |
|------|------|--------------|
| `$to` | `string|array` | Recipient phone number(s). Can be a single number or an array. |
| `$msg` | `string` | Message text. |
| `$is_flash` | `bool` | Whether to send as a Flash SMS (optional, default: `false`). |
| `$from` | `string|null` | Sender ID or number (optional). |
| `$mediaUrls` | `array` | Optional list of media URLs (for gateways supporting MMS). |

**Returns:** `bool` – `true` on success, `false` on failure.

**Examples**
```php
// Send single SMS
wp_sms_send('+1234567890', 'Hello World!');

// Send bulk SMS
wp_sms_send(['+1234567890', '+0987654321'], 'Hello Everyone!');

// Send flash SMS
wp_sms_send('+1234567890', 'Urgent message!', true);
```

---

### `wp_sms_get_option( $option_name, $pro = false, $setting_name = '' )`
Retrieves a plugin option value (from WP SMS settings).

**Parameters**

| Name | Type | Description |
|------|------|--------------|
| `$option_name` | `string` | Option key to retrieve. |
| `$pro` | `bool` | Whether it belongs to a Pro setting (default: `false`). |
| `$setting_name` | `string` | Setting group name (optional). |

**Returns:** `string` – Option value or empty string if not found.

**Examples**
```php
$gateway_name = wp_sms_get_option('gateway_name');
$sender_id    = wp_sms_get_option('gateway_sender_id');
```

---

### `wp_sms_initial_gateway()`
Initializes and returns the **active SMS gateway instance**.

**Returns:** `Gateway` – Gateway class instance ready to send messages.

**Example**
```php
$gateway = wp_sms_initial_gateway();
```

---

## 🧰 Utility Functions

### `wp_sms_sanitize_array( $array_or_string )`
Recursively sanitizes strings or arrays for safe database or output use.

**Returns:** `mixed` – Sanitized version of the input.

---

### `wp_sms_get_addons()`
Retrieves all available add-ons with metadata.

**Returns:** `array` – List of add-ons (slug, name, description, etc.).

---

### `wp_sms_get_license_key( $addOnKey )`
Fetches the stored license key for a specific add-on.

**Returns:** `string` – License key value.

---

### `wp_sms_check_remote_license( $addOnKey, $licenseKey )`
Validates an add-on license key with the remote WP SMS server.

**Returns:** `bool` – `true` if valid, otherwise `false`.

---

## 🧾 Form Functions

### `wp_sms_subscriber_form( $attributes = [] )`
Displays an **SMS newsletter subscription form**.

**Parameters**

| Name | Type | Description |
|------|------|--------------|
| `$attributes` | `array` | Optional form configuration (e.g., `groups`, `class`, `button_label`). |

**Returns:** `string` – Form HTML output.

**Example**
```php
echo wp_sms_subscriber_form([
    'groups' => [1, 2, 3],
    'class'  => 'my-custom-form'
]);
```

---

### `wp_sms_send_sms_form( $attributes = [] )`
Displays a **public SMS sending form**.

**Returns:** `string` – Form HTML output (useful for front-end pages or shortcodes).

---

### `wp_sms_render_mobile_field( $args )`
Renders a mobile number input field with proper validation and country support.

---

### `wp_sms_render_quick_reply( $number, $group_id = false )`
Displays the **Quick Reply interface** for a given number (optionally tied to a group).

**Returns:** `string` – Quick reply HTML content.

---

## 🖼 Media Functions

### `wp_sms_render_media_list( $media )`
Displays a media attachment list from serialized data (used in MMS logs).

**Returns:** `string` – HTML markup of attached media.

---

## 🌍 Country Functions

### `wp_sms_countries()`
Returns the **Countries component instance**, which handles country lists and formatting.

**Returns:** `Countries` – Countries helper instance.

---

## 🔗 URL Functions

### `wp_sms_shorturl( $longUrl = '' )`
Shortens a long URL using the configured **URL shortener service** (if enabled).

**Returns:** `string` – Shortened URL.

**Example**
```php
$short_link = wp_sms_shorturl('https://example.com/very/long/url');
```

---

## 🧩 Developer Notes

* All functions are safe to use within WordPress hooks, shortcodes, or templates.  
* Always check if a function exists before calling it:
  ```php
  if ( function_exists('wp_sms_send') ) {
      wp_sms_send('+1234567890', 'Testing WP SMS!');
  }
  ```
* Gateway instances typically extend the `WP_SMS_Gateway` base class.  
* To explore more, review the `/includes/gateways/` and `/includes/functions/` directories in the plugin source.

---
