The Notification system provides a clean API to build and send SMS notifications to users, customers, and subscribers across WordPress and WooCommerce events.

- **Namespace**: `WP_SMS\Notification`
- **Core classes**:
  - `Notification` – base utilities for message rendering and sending
  - `NotificationFactory` – helper to create concrete handlers
  - Handlers under `WP_SMS\Notification\Handler\*` (WordPress and WooCommerce events)

## Overview
- Use the factory to create a context-specific handler (post, user, order, etc.).
- Compose a message that may include variables (e.g., `%order_id%`).
- Call `send()` with recipients; hooks like `success()`/`failed()` on the handler will run if defined.

---

## Creating Handlers

```php
use WP_SMS\Notification\NotificationFactory;

// WordPress post
$postNotification = NotificationFactory::getPost($postId);

// WordPress user
$userNotification = NotificationFactory::getUser($userId);

// WooCommerce order (customer)
$orderNotification = NotificationFactory::getWooCommerceOrder($orderId);

// WooCommerce order (admin)
$adminOrderNotification = NotificationFactory::getWooCommerceAdminOrder($orderId);

// WooCommerce product/coupon/customer
$productNotification = NotificationFactory::getWooCommerceProduct($productId);
$couponNotification  = NotificationFactory::getWooCommerceCoupon($couponId);
$customerNotification = NotificationFactory::getWooCommerceCustomer($customerId);

// WordPress comment/subscriber
$commentNotification = NotificationFactory::getComment($commentId);
$subscriberNotification = NotificationFactory::getSubscriber($subscriberId);

// Forms
$forminatorNotification = NotificationFactory::getForminator($formId, $data);
$formidableNotification = NotificationFactory::getFormidable($form, $data);

// Awesome Support
$ticketNotification = NotificationFactory::getAwesomeSupportTicket($ticketId);

// Fallback/Generic
$defaultHandler = NotificationFactory::getHandler('DefaultNotification');

// Custom
$custom = NotificationFactory::getCustom();
```

Handler resolution
- `NotificationFactory::getHandler(string $handlerName, $handlerId = false)` will instantiate `WP_SMS\Notification\Handler\{HandlerName}` if it exists, otherwise falls back to `DefaultNotification`.

---

## Sending Messages

```php
// Recipients can be a string (comma-separated) or array
$to = ['+15551234567', '+447911123456'];
$message = 'Your order %order_id% has been shipped.';

$response = $orderNotification->send(
    $message,
    $to,
    $mediaUrls = [],              // optional MMS media URLs
    $isFlash = false,             // optional: flash SMS
    $senderId = false             // optional: override sender ID if supported
);

if (is_wp_error($response)) {
    // Handle error
}
```

Signature
```php
public function send(
    $message,
    $to,
    $mediaUrls = [],
    $isFlash = false,
    $senderId = false
): string|\WP_Error
```

Behavior
- If `$to` is a string, it will be split by comma into an array.
- If the handler sets `$optIn = false`, `send()` returns early and optionally calls `failed()` with `opt-out` error.
- On provider success, `success(array $to)` is called when defined; on failure, `failed(array $to, WP_Error $error)` is called when defined.

---

## Message Variables and Templating

Handlers declare `$variables` that will be replaced in your message. You can also extend variables via filters.

Replacement flow (simplified)
```php
$variables = apply_filters('wp_sms_output_variables', $this->variables, $message);
foreach ($variables as $variable => $callback) {
    // If %variable% exists in message and callback is callable or scalar,
    // replace it. Arrays become comma-separated.
}

// WooCommerce meta placeholders
// %order_meta_{meta_key}% and %order_item_meta_{meta_key}%
// call handler methods getMeta($key) / getItemMeta($key) when available

$finalMessage = apply_filters(
    'wp_sms_output_variables_message',
    $finalMessage,
    $message,
    $variables
);
```

Supported meta placeholders
- `%order_meta_{meta_key}%` – calls `getMeta($meta_key)` when implemented by the handler
- `%order_item_meta_{meta_key}%` – calls `getItemMeta($meta_key)` when implemented

Print available variables
```php
echo $handler->printVariables(); // e.g., <code>%order_id%</code> <code>%order_total%</code>
```

Get variables programmatically
```php
$vars = $handler->getVariables(); // returns the handler's variables map
```

---

## Custom Variables Example

```php
use WP_SMS\Notification\Notification;

class MyCustomNotification extends Notification
{
    protected $variables = [
        '%site_name%'   => 'getSiteName',
        '%user_mobile%' => 'getUserMobile',
        '%static_text%' => 'Hello World!',
    ];

    protected function getSiteName(): string
    {
        return get_bloginfo('name');
    }

    protected function getUserMobile(): string
    {
        return '+15551234567';
    }

    protected function success(array $to): void
    {
        // Log success
    }

    protected function failed(array $to, \WP_Error $error): void
    {
        // Log or escalate
    }
}

$handler = new MyCustomNotification();
$handler->send('Welcome to %site_name%! Phone: %user_mobile% — %static_text%', '+15550001111');
```

---

## WooCommerce Examples

Order shipped to customer
```php
$orderNotification = NotificationFactory::getWooCommerceOrder($orderId);
$orderNotification->send(
    'Order %order_id% has shipped. Total: %order_total%',
    $customerPhone
);
```

Admin alert for new order
```php
$adminOrderNotification = NotificationFactory::getWooCommerceAdminOrder($orderId);
$adminOrderNotification->send(
    'New order %order_id% received. Total: %order_total%',
    $adminPhones
);
```

Using meta placeholders
```php
$orderNotification->send(
    'Order %order_id%: PO=%order_meta_purchase_order% SKU=%order_item_meta_sku%',
    $customerPhone
);
```

---

## Hooks and Filters

- `wp_sms_output_variables` – Filter variables before replacement
  - Arguments: `array $variables, string $rawMessage`
- `wp_sms_output_variables_message` – Filter final message after variable replacement
  - Arguments: `string $finalMessage, string $rawMessage, array $variables`

Example: add a global variable
```php
add_filter('wp_sms_output_variables', function ($variables) {
    $variables['%site_url%'] = get_site_url();
    return $variables;
});
```

---

## Error Handling and Opt‑In

- `send()` returns `WP_Error` on failures (e.g., invalid numbers, provider errors).
- If `$optIn` is `false`, `send()` will call `failed()` with error code `opt-out` and abort.
- Use handler `success()`/`failed()` for post‑send auditing.

---

## Best Practices
- Keep templates short and avoid sensitive data.
- Prefer variables over string concatenation for readability and localization.
- Validate and normalize recipient phone numbers upstream.
- Use factory methods to pick the correct handler for your context.
- Handle both success and failure branches for reliability.

---

## Reference
- `src/Notification/Notification.php`
- `src/Notification/NotificationFactory.php`
- `src/Notification/Handler/*`
