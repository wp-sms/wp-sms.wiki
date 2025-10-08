This page documents all major **WP SMS** functions available for developers to integrate SMS, forms, and gateway operations into custom code or themes.

# Core Functions

## `wp_sms_send()`
`wp_sms_send( $to, $msg, $is_flash = false, $from = null, $mediaUrls = [] )`

Sends one or more SMS messages using the currently configured gateway.

**Parameters**

| Name | Type | Description |
|------|------|--------------|
| `$to` | `string`| `array` | Recipient phone number(s). Can be a single number or an array. |
| `$msg` | `string` | Message text. |
| `$is_flash` | `bool` | Whether to send as a Flash SMS (optional, default: `false`). |
| `$from` | `string` | `null` | Sender ID or number (optional). |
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
## `wp_sms_get_option()`
`wp_sms_get_option( $option_name, $pro = false, $setting_name = '' )`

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

## `wp_sms_initial_gateway()`
Initializes and returns the **active SMS gateway instance**.

**Returns:** `Gateway` – Gateway class instance ready to send messages.

**Example**
```php
$gateway = wp_sms_initial_gateway();
```

---
