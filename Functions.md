## Functions

### Core Functions

#### `wp_sms_send($to, $msg, $is_flash = false, $from = null, $mediaUrls = [])`
Sends an SMS message using the configured gateway.

**Parameters:**
- `$to` (string|array): Recipient phone number(s)
- `$msg` (string): Message content
- `$is_flash` (bool): Whether message is flash (optional, default: false)
- `$from` (string|null): Sender number (optional, default: null)
- `$mediaUrls` (array): Media URLs to send (optional, default: [])

**Returns:** `bool` - Success status

**Example:**
```php
// Send single SMS
wp_sms_send('+1234567890', 'Hello World!');

// Send bulk SMS
wp_sms_send(['+1234567890', '+0987654321'], 'Hello Everyone!');

// Send flash SMS
wp_sms_send('+1234567890', 'Urgent message!', true);
```

#### `wp_sms_get_option($option_name, $pro = false, $setting_name = '')`
Retrieves a plugin option value.

**Parameters:**
- `$option_name` (string): Option name
- `$pro` (bool): Whether it's a pro option (optional, default: false)
- `$setting_name` (string): Setting group name (optional, default: '')

**Returns:** `string` - Option value

**Example:**
```php
$gateway_name = wp_sms_get_option('gateway_name');
$sender_id = wp_sms_get_option('gateway_sender_id');
```

#### `wp_sms_initial_gateway()`
Initializes and returns the configured gateway instance.

**Returns:** `Gateway` - Gateway instance

**Example:**
```php
$gateway = wp_sms_initial_gateway();
```

### Utility Functions

#### `wp_sms_sanitize_array($array_or_string)`
Sanitizes arrays or strings recursively.

**Parameters:**
- `$array_or_string` (mixed): Data to sanitize

**Returns:** `mixed` - Sanitized data

#### `wp_sms_get_addons()`
Retrieves list of available add-ons.

**Returns:** `array` - Array of add-ons

#### `wp_sms_get_license_key($addOnKey)`
Gets stored license key for an add-on.

**Parameters:**
- `$addOnKey` (string): Add-on key

**Returns:** `string` - License key

#### `wp_sms_check_remote_license($addOnKey, $licenseKey)`
Validates license key with remote server.

**Parameters:**
- `$addOnKey` (string): Add-on key
- `$licenseKey` (string): License key

**Returns:** `bool` - Validation result

### Form Functions

#### `wp_sms_subscriber_form($attributes = [])`
Displays SMS newsletter subscription form.

**Parameters:**
- `$attributes` (array): Form attributes

**Returns:** `string` - Form HTML

**Example:**
```php
echo wp_sms_subscriber_form(['groups' => [1, 2, 3]]);
```

#### `wp_sms_send_sms_form($attributes = [])`
Displays SMS sending form.

**Parameters:**
- `$attributes` (array): Form attributes

**Returns:** `string` - Form HTML

#### `wp_sms_render_mobile_field($args)`
Renders mobile number input field.

**Parameters:**
- `$args` (array): Field arguments

#### `wp_sms_render_quick_reply($number, $group_id = false)`
Renders quick reply interface.

**Parameters:**
- `$number` (string): Phone number
- `$group_id` (int|false): Group ID (optional)

**Returns:** `string` - Quick reply HTML

### Media Functions

#### `wp_sms_render_media_list($media)`
Renders media list from serialized data.

**Parameters:**
- `$media` (string): Serialized media data

**Returns:** `string` - Media HTML

### Country Functions

#### `wp_sms_countries()`
Returns countries component instance.

**Returns:** `Countries` - Countries component

### URL Functions

#### `wp_sms_shorturl($longUrl = '')`
Generates short URL using configured service.

**Parameters:**
- `$longUrl` (string): Long URL to shorten

**Returns:** `string` - Short URL

---