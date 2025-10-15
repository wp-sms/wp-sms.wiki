This guide walks you through creating and registering a new gateway in the **WP SMS** plugin. It reflects the current architecture:

- Base class: `WP_SMS\Gateway` (file: `includes/class-wpsms-gateway.php`)
- HTTP wrapper: `WP_SMS\Components\RemoteRequest` (file: `src/Components/RemoteRequest.php`)
- Logging: `WP_SMS\Components\Logger` (logged to the Outbox table)
- Helper utilities: `WP_SMS\Helper` (file: `src/Helper.php`)

> **TL;DR:** Create `includes/gateways/class-wpsms-gateway-{slug}.php` with a class `namespace WP_SMS\Gateway; class {slug} extends \WP_SMS\Gateway`. Add your slug into the **gateways list** (for UI selection), implement `SendSMS()` (+ optional `GetCredit()`), and define `gatewayFields` if you need custom settings.

---

## 1) File & Class Naming

- **Location:** `includes/gateways/`
- **Filename:** `class-wpsms-gateway-<slug>.php`  
  Example: `class-wpsms-gateway-twilio.php`
- **Namespace:** `namespace WP_SMS\Gateway;`
- **Class name:** `<slug>` (lowercase file slug as the class name is the existing convention)  
  Example: `class twilio extends \WP_SMS\Gateway`

> Consistency matters: follow existing gateways’ patterns so the autoloader paths and `Option::getOption('gateway_name')` lookup behave as expected.

---

## 2) Register Your Gateway in the UI (Gateway Picker)

WP SMS shows the list of gateways on the settings page from arrays defined in the **base Gateway class**:  
`includes/class-wpsms-gateway.php`

Find the large `$gateways = array( ... )` map and add your gateway under the correct region (e.g., `global`, `eu`, `ir`, etc.). The **array key is your gateway slug** (your filename suffix), and the value is a human-readable vendor/domain string.

```php
$gateways = array(
  // ...
  'global' => array(
    // ... existing gateways
    'yourgateway' => 'yourgateway.com',
  ),
  // ...
);
```

> **Legacy note:** The plugin uses `Option::getOption('gateway_name')` to load the class file `includes/gateways/class-wpsms-gateway-<gateway_name>.php`. Adding your slug here ensures users can select it in **WP SMS → Settings → Gateway**.

---

## 3) Gateway Class: Required Structure

Create your file and extend the base class:

```php
<?php
namespace WP_SMS\Gateway;

use Exception;
use WP_Error;
use WP_SMS\Gateway;
use WP_SMS\Helper;

class yourgateway extends Gateway
{
    private $wsdl_link      = 'https://api.yourgateway.com';
    public  $tariff         = 'https://yourgateway.com/pricing'; // optional info link
    public  $unitrial       = false;  // true if API returns credit units
    public  $unit;                    // filled by base class (“SMS” or “Credit”)
    public  $flash          = 'disable'; // or "enable", "false", etc. (display hint)
    public  $isflash        = false;
    public  $bulk_send      = true;     // set true if API supports multi-recipient
    public  $supportMedia   = false;    // set true if MMS/WhatsApp/templates supported
    public  $supportIncoming= false;    // set true if two-way add-on can receive from this gateway
    public  $has_key        = true;     // set true if it requires API key
    public  $validateNumber = '';       // optional helper text for number formatting
    public  $help           = '';       // text shown under gateway settings
    public  $documentUrl    = 'https://docs.yourgateway.com'; // optional

    /**
     * Define custom settings fields (preferred).
     * If this array is EMPTY, WP SMS will fall back to generic fields:
     *    - username, password, gateway_key, sender_id
     */
    public $gatewayFields = [
        'api_key' => [
            'id'   => 'yourgateway_api_key',
            'name' => 'API Key',
            'desc' => 'Paste your YourGateway API key here.',
            'type' => 'text', // text|password|select|checkbox|textarea|number
        ],
        'sender'  => [
            'id'   => 'yourgateway_sender',
            'name' => 'Sender ID',
            'desc' => 'Alphanumeric or phone number per YourGateway rules.',
            'type' => 'text',
        ],
        // Example select:
        // 'route' => [
        //   'id'      => 'yourgateway_route',
        //   'name'    => 'Route',
        //   'desc'    => 'Choose routing profile.',
        //   'type'    => 'select',
        //   'options' => [ 'standard' => 'Standard', 'promo' => 'Promotional' ],
        // ],
    ];

    public function __construct()
    {
        parent::__construct();

        // Optional: set defaults or dynamic help
        $this->help = $this->help ?: esc_html__('Configure YourGateway credentials and sender.', 'wp-sms');
    }

    /**
     * REQUIRED: Send SMS
     *
     * Populate $this->from, $this->to (array of recipients), $this->msg (string).
     * Use $this->request() wrapper which returns decoded JSON (object/array) when possible,
     * or a raw string body otherwise.
     */
    public function SendSMS()
    {
        // Let WP SMS apply number cleaning / country code if enabled in settings
        $this->from = apply_filters('wp_sms_from', $this->from);
        $this->to   = apply_filters('wp_sms_to',   $this->to);
        $this->msg  = apply_filters('wp_sms_msg',  $this->msg);

        // (Optional) example: remove specific prefixes
        // $this->to = Helper::removeNumbersPrefix(['+91', '0091', '91'], $this->to);

        try {
            // Build HTTP params
            $params = [
                'headers' => [
                    'Authorization' => 'Bearer ' . trim($this->api_key),
                    'Accept'        => 'application/json',
                    'Content-Type'  => 'application/json',
                ],
                'body' => wp_json_encode([
                    'from'    => $this->from ?: trim($this->sender),
                    'to'      => $this->bulk_send ? $this->to : $this->to[0],
                    'message' => $this->msg,
                    // 'route'   => trim($this->route ?? ''), // if you defined it
                    // 'media'   => $this->supportMedia ? $this->media : [],
                ]),
                'timeout' => 15,
            ];

            // Make the request (POST/GET as per API)
            $response = $this->request('POST', $this->wsdl_link . '/v1/messages', [], $params, true);

            /**
             * Handle success/failure based on your API’s schema.
             * RemoteRequest::execute() returns:
             *  - decoded JSON (object/array) if response body is valid JSON
             *  - or the raw response body (string)
             */
            if (is_object($response) && isset($response->status)) {
                if ($response->status !== 'success') {
                    throw new Exception(isset($response->message) ? $response->message : 'Unknown gateway error.');
                }
            } elseif (is_array($response) && isset($response['status'])) {
                if ($response['status'] !== 'success') {
                    throw new Exception($response['message'] ?? 'Unknown gateway error.');
                }
            } else {
                // Fallback: HTTP 200 but unexpected body
                // Consider this success, or perform additional checks.
            }

            // Log to Outbox table
            $this->log($this->from, $this->msg, $this->to, $response);

            // Fire plugin hook
            do_action('wp_sms_send', $response);

            return $response;
        } catch (Exception $e) {
            // Log error to Outbox
            $this->log($this->from, $this->msg, $this->to, $e->getMessage(), 'error');

            return new WP_Error('send-sms', $e->getMessage());
        }
    }

    /**
     * OPTIONAL: Account credit/balance check
     * Called from the settings UI via $sms->GetCredit()
     */
    public function GetCredit()
    {
        try {
            // Read saved options (populated automatically from $gatewayFields)
            if (empty($this->api_key)) {
                return new WP_Error('account-credit', esc_html__('Please enter your API key.', 'wp-sms'));
            }

            // If your API does not support balance, return a friendly string:
            // return esc_html__('Balance not available for this gateway.', 'wp-sms');

            $params = [
                'headers' => [
                    'Authorization' => 'Bearer ' . trim($this->api_key),
                    'Accept'        => 'application/json',
                ],
                'timeout' => 10,
            ];

            $response = $this->request('GET', $this->wsdl_link . '/v1/balance', [], $params, true);

            // Parse schema according to your API
            if (is_object($response) && isset($response->balance)) {
                return $response->balance;
            }
            if (is_array($response) && isset($response['balance'])) {
                return $response['balance'];
            }

            throw new Exception(esc_html__('Unable to retrieve balance.', 'wp-sms'));
        } catch (Exception $e) {
            return new WP_Error('account-credit', $e->getMessage());
        }
    }
}
```

### About `$gatewayFields`
- If you define `$gatewayFields`, **WP SMS** will fetch the corresponding saved values and assign them as **public properties** on your gateway instance, using the **array key** as the property name.
- Example above: field key `api_key` is read from option `yourgateway_api_key` and assigned to `$this->api_key`.
- Supported field types: `text`, `password`, `select`, `checkbox`, `textarea`, `number` (follow existing gateways as references).

> If `$gatewayFields` is empty, WP SMS falls back to generic fields: `gateway_username`, `gateway_password`, `gateway_key`, `gateway_sender_id` and then assigns them to `$this->username`, `$this->password`, `$this->has_key` (gets replaced by the stored key), `$this->from`.

---

## 4) HTTP Requests (Using `RemoteRequest`)

Always call `$this->request($method, $url, $arguments, $params, $throwFailedHttpCodeResponse)`:

- It builds the request with WordPress’s `wp_remote_request`.
- If response body is valid JSON, `execute()` returns **decoded JSON** (object/array). Otherwise, it returns the **raw string** body.
- It throws on HTTP codes not in `[200, 201, 202]` if `$throwFailedHttpCodeResponse` is `true`.
- It supports a small cache layer for JSON responses.

**Common patterns for `$params`:**
```php
$params = [
  'headers' => [
    'Accept'       => 'application/json',
    'Content-Type' => 'application/json', // or 'application/x-www-form-urlencoded'
    'Authorization'=> 'Bearer ' . $token,
  ],
  'body'    => wp_json_encode($payload),  // for JSON
  // 'body' => http_build_query($payload), // for form-encoded
  'timeout' => 10,
];
```

Use the `GET`/`POST` your gateway expects; pass any query params in the `$arguments` array (added to URL).

---

## 5) Bulk, Media, and Two-Way

- **Bulk send**: Set `$bulk_send = true` if your API accepts **multiple recipients in one call**. Pass `$this->to` as an array; otherwise loop or use the API’s bulk endpoint.
- **Media (MMS/WhatsApp)**: Set `$supportMedia = true`. WP SMS will store media URLs in `$this->media` when present. You are responsible for mapping that to your API payload.  
  Example in a WhatsApp/template API:
  ```php
  // 'media' => $this->media
  // or map into template header params if required by your vendor.
  ```
- **Incoming/Two-Way**: Set `$supportIncoming = true` **only** if the gateway offers inbound webhooks compatible with the **WP SMS Two-Way** add-on. You’ll typically provide the webhook URL in your gateway’s documentation/help and parse inbound fields in the add-on layer. The base class will show “Available” on the UI if the add-on is active.

---

## 6) Logging & Hooks

Use `$this->log($from, $msg, $to, $response, $status = 'success', $media = [])` to write to **Outbox**. The logger stores:

- Sender, message, recipients (comma-joined), status, serialized response, and media.
- Fires `do_action('wp_sms_log_after_save', $result, $sender, $message, $to, $response, $status, $media)`.

Also, after successful send, WP SMS triggers:
```php
do_action('wp_sms_send', $response);
```

You can add custom hooks for your gateway if needed (keep namespaced to avoid clashes).

---

## 7) Number Handling & Normalization

The base constructor conditionally attaches:

- `cleanNumbers` if **Clean numbers** is enabled in WP SMS options.
- `applyCountryCode` if **Default country code** is set.

You can additionally call helpers yourself:
- `Helper::removeNumbersPrefix(array $prefixes, array $numbers): array`  
  Example: `Helper::removeNumbersPrefix(['+91', '0091', '91'], $this->to);`

> Don’t over-normalize; let WP SMS options and site admins control most formatting. Provide clear **`$validateNumber`** instructions if your API is strict.

---

## 8) Error Handling Best Practices

- Throw `Exception` inside `SendSMS()` to mark a failed send; return `WP_Error` from the catch block (as shown).
- If your API uses HTTP 200 with failure states in JSON, **inspect the body** and raise an exception when needed.
- **Never** log secrets (API keys, passwords, tokens) in `$response` or exception messages; the Outbox stores responses verbatim.

---

## 9) Testing Your Gateway

1. **Enable** your gateway in **WP SMS → Settings → Gateway**.
2. Fill the fields rendered from your `$gatewayFields`.
3. Use **SMS → Send SMS** to send a message.
4. Check **SMS → Outbox** for logs and responses.
5. (Optional) Implement `GetCredit()` and confirm the **Status** chip on the settings page shows your balance.

> If your API rate limits, set a sensible `timeout` and consider handling 429s gracefully (exception with a helpful message).

---

## 10) Optional: Delivery Reports & Templates

- **Delivery receipts:** If your provider supports callbacks, document how customers should configure the callback URL on the provider’s side. The core plugin does not process DLRs by default; you can integrate via an add-on or a custom hook.
- **Template IDs:** The base has `getTemplateIdAndMessageBody()` utility (used by some gateways) to split `"Hello|1234"` into `template_id` and text. You can adopt a similar pattern if your provider needs a template ID.

---

## 11) Security & Performance Guidelines

- Use `wp_json_encode()`; never manually assemble JSON strings.
- Set `timeout` to something reasonable (10–20 seconds).
- Sanitize and trim all options before use: the base already assigns `trim(Option::getOption())` for you.
- Do not expose tokens in error messages or logs.
- Respect WordPress coding standards and escape anything rendered to admin UI using `esc_html__`, `esc_attr`, etc.

---

## 12) Minimal Template You Can Copy

```php
<?php
namespace WP_SMS\Gateway;

use Exception;
use WP_Error;
use WP_SMS\Gateway;

class acme extends Gateway
{
    private $wsdl_link    = 'https://api.acme-sms.com';
    public  $bulk_send    = true;
    public  $supportMedia = false;
    public  $has_key      = true;

    public $gatewayFields = [
        'api_key' => [
            'id'   => 'acme_api_key',
            'name' => 'API Key',
            'desc' => 'Your ACME API Key.',
            'type' => 'text',
        ],
        'sender'  => [
            'id'   => 'acme_sender',
            'name' => 'Sender ID',
            'desc' => 'Alphanumeric or number.',
            'type' => 'text',
        ],
    ];

    public function SendSMS()
    {
        $this->from = apply_filters('wp_sms_from', $this->from);
        $this->to   = apply_filters('wp_sms_to',   $this->to);
        $this->msg  = apply_filters('wp_sms_msg',  $this->msg);

        try {
            if (empty($this->api_key)) {
                throw new Exception(__('API key is required.', 'wp-sms'));
            }

            $payload = [
                'from'    => $this->from ?: trim($this->sender),
                'to'      => $this->bulk_send ? $this->to : $this->to[0],
                'message' => $this->msg,
            ];

            $params = [
                'headers' => [
                    'Authorization' => 'Bearer ' . trim($this->api_key),
                    'Accept'        => 'application/json',
                    'Content-Type'  => 'application/json',
                ],
                'body'    => wp_json_encode($payload),
                'timeout' => 15,
            ];

            $response = $this->request('POST', $this->wsdl_link . '/v1/messages', [], $params, true);

            // Validate response schema
            if (is_object($response) && isset($response->error) && $response->error) {
                throw new Exception($response->message ?? 'Unknown error.');
            }

            $this->log($this->from, $this->msg, $this->to, $response);
            do_action('wp_sms_send', $response);

            return $response;
        } catch (Exception $e) {
            $this->log($this->from, $this->msg, $this->to, $e->getMessage(), 'error');
            return new WP_Error('send-sms', $e->getMessage());
        }
    }

    public function GetCredit()
    {
        try {
            if (empty($this->api_key)) {
                return new WP_Error('account-credit', __('API key is required.', 'wp-sms'));
            }

            $params = [
                'headers' => [
                    'Authorization' => 'Bearer ' . trim($this->api_key),
                    'Accept'        => 'application/json',
                ],
                'timeout' => 10,
            ];

            $response = $this->request('GET', $this->wsdl_link . '/v1/balance', [], $params, true);

            if (is_object($response) && isset($response->balance)) {
                return $response->balance;
            }

            return __('Balance not available.', 'wp-sms');
        } catch (Exception $e) {
            return new WP_Error('account-credit', $e->getMessage());
        }
    }
}
```

---

## 13) Pull Request Checklist

- [ ] File created at `includes/gateways/class-wpsms-gateway-<slug>.php`
- [ ] Gateway slug added to `$gateways` map in `includes/class-wpsms-gateway.php`
- [ ] `SendSMS()` implemented and returns success or `WP_Error` on failure
- [ ] (Optional) `GetCredit()` implemented or returns a friendly message
- [ ] `gatewayFields` defined and tested in admin settings
- [ ] Secrets are **not** logged
- [ ] Works with single and bulk recipients; honors WP SMS number options
- [ ] Documentation/help strings localized (`__()`, `esc_html__()`) with text domain `wp-sms`

---

## 14) Tips & References

- Look at existing gateways in `includes/gateways/` (e.g., ones with headers, form-encoded bodies, JSON payloads, bulk, or WhatsApp/template patterns).
- `src/Components/RemoteRequest.php` shows how responses are decoded/cached and when exceptions are thrown.
- `src/Components/Logger.php` shows how Outbox logging persists your responses.

That’s it, once merged, your gateway will be selectable in **SMS → Settings → SMS Gateway**, and ready to send.

If you're a service provider and want to add your gateway to our plugin, you can review the conditions for adding a gateway on the [Add new SMS Gateway](#) page and get in touch with us.

