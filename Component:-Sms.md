The `Sms` component provides a simple, framework-style API to send SMS (and MMS) through the active gateway configured in WP SMS.

- **Namespace**: `WP_SMS\Components\Sms`
- **File**: `src/Components/Sms.php`

## Introduction
Call `Sms::send([...])` with recipients and message. The component normalizes inputs, validates basic requirements, and forwards the request to the active gateway.

## Send an SMS
```php
use WP_SMS\Components\Sms;

$response = Sms::send([
    'to'        => ['+15551234567', '+447911123456'], // string or array
    'msg'       => 'Your verification code is 123456',
    'is_flash'  => false,                               // optional
    'mediaUrls' => [],                                   // optional MMS URLs
    'from'      => 'MyBrand',                            // optional sender ID
]);

if (is_wp_error($response)) {
    // Handle error (invalid numbers, empty message, gateway failure)
}
```

## Parameters
- **to (required)**: string or array of phone numbers. Empty entries are removed; duplicates are de-duplicated.
- **msg (required)**: message content. Must be non-empty.
- **is_flash (optional)**: boolean to request Flash SMS when supported by the gateway.
- **mediaUrls (optional)**: array of URLs for MMS-capable gateways.
- **from (optional)**: sender ID override when supported by the provider.

## Behavior
- `to` is coerced to an array and filtered (no empty/"0").
- Returns `WP_Error('invalid_mobile_number')` if no recipients remain.
- Returns `WP_Error('empty_message')` if `msg` is empty.
- Delegates to the active gateway (`$sms->SendSMS()`) after setting `to`, `msg`, `isflash`, `media`, and optional `from`.
- Uses `Helper::removeDuplicateNumbers()` to avoid double sends.

## Example: String recipients
```php
$response = Sms::send([
    'to'  => '+15551234567,+15550001111',
    'msg' => 'Shipment created for your order.',
]);
```

## Example: MMS
```php
$response = Sms::send([
    'to'        => ['+15551234567'],
    'msg'       => 'See attachment',
    'mediaUrls' => ['https://example.com/invoice.pdf'],
]);
```

## Error handling
- Check for `is_wp_error($response)` to detect failures.
- Common errors: `invalid_mobile_number`, `empty_message`. Provider errors may bubble up from the underlying gateway.

## Best practices
- Validate and normalize numbers before sending.
- Keep messages short and avoid sensitive data.
- Use de-duplication (built-in) to prevent repeated charges.
- For bulk sends, consider background processing or batching via your gateway.

## References
- `src/Components/Sms.php`
- Active gateway class (`$sms->SendSMS()`) configured in plugin settings
