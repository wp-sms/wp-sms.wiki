The WP-SMS notification system provides a flexible and extensible way to send SMS notifications for various WordPress events. It uses a factory pattern to create appropriate notification handlers and supports variable replacement in message content.

## Table of Contents

1. [Overview](#overview)
2. [Core Classes](#core-classes)
3. [Available Notification Handlers](#available-notification-handlers)
4. [Variable System](#variable-system)
5. [Usage Examples](#usage-examples)
6. [Creating Custom Notifications](#creating-custom-notifications)
7. [Best Practices](#best-practices)

## Overview

The notification system consists of three main components:

- **NotificationFactory**: Creates appropriate notification handlers
- **Notification**: Base class with common functionality
- **Handler Classes**: Specific implementations for different event types

## Core Classes

### NotificationFactory
**Location**: `src/Notification/NotificationFactory.php`

The factory class responsible for creating notification handler instances.

```php
class NotificationFactory {
    /**
     * Get a notification handler by name
     * @param string $handlerName The handler class name (without namespace)
     * @param mixed $handlerId Optional ID for the handler
     * @return Notification
     */
    public static function getHandler($handlerName = false, $handlerId = false)
    
    /**
     * Get WooCommerce order notification handler
     * @param int $orderId Order ID
     * @return WooCommerceOrderNotification
     */
    public static function getWooCommerceOrder($orderId = false)
    
    /**
     * Get WordPress post notification handler
     * @param int $postId Post ID
     * @return WordPressPostNotification
     */
    public static function getPost($postId = false)
    
    /**
     * Get WordPress user notification handler
     * @param int $userId User ID
     * @return WordPressUserNotification
     */
    public static function getUser($userId = false)
    
    /**
     * Get WordPress comment notification handler
     * @param int $commentId Comment ID
     * @return WordPressCommentNotification
     */
    public static function getComment($commentId = false)
    
    /**
     * Get subscriber notification handler
     * @param int $subscriberId Subscriber ID
     * @return SubscriberNotification
     */
    public static function getSubscriber($subscriberId = false)
    
    /**
     * Get custom notification handler
     * @return CustomNotification
     */
    public static function getCustom()
    
    /**
     * Get Forminator form notification handler
     * @param int $form_id Form ID
     * @param array $data Form data
     * @return ForminatorNotification
     */
    public static function getForminator($form_id, $data = [])
    
    /**
     * Get Formidable form notification handler
     * @param object $form Form object
     * @param array $data Form data
     * @return FormidableNotification
     */
    public static function getFormidable($form, $data = [])
}
```

### Notification (Base Class)
**Location**: `src/Notification/Notification.php`

The base notification class that provides core functionality for all notification types.

```php
class Notification {
    protected $variables = [];
    protected $optIn = true;
    
    /**
     * Send SMS notification
     * @param string $message Message content
     * @param array|string $to Recipient(s)
     * @param array $mediaUrls Media URLs
     * @param bool $isFlash Flash message flag
     * @param string|bool $senderId Sender ID
     * @return string|WP_Error
     */
    public function send($message, $to, $mediaUrls = [], $isFlash = false, $senderId = false)
    
    /**
     * Process message variables and return final content
     * @param string $message Original message
     * @return string Processed message
     */
    public function getOutputMessage($message)
    
    /**
     * Get available variables as HTML
     * @return string HTML formatted variables
     */
    public function printVariables()
    
    /**
     * Get available variables array
     * @return array Variables array
     */
    public function getVariables()
}
```

## Available Notification Handlers

### WordPress Core Notifications

#### WordPressPostNotification
**Location**: `src/Notification/Handler/WordPressPostNotification.php`

Handles notifications for WordPress post events.

**Available Variables**:
- `%post_title%` - Post title
- `%post_content%` - Post content
- `%post_excerpt%` - Post excerpt
- `%post_author%` - Post author name
- `%post_date%` - Post publication date
- `%post_url%` - Post URL
- `%post_status%` - Post status

#### WordPressUserNotification
**Location**: `src/Notification/Handler/WordPressUserNotification.php`

Handles notifications for WordPress user events.

**Available Variables**:
- `%user_login%` - Username
- `%user_email%` - User email
- `%user_first_name%` - First name
- `%user_last_name%` - Last name
- `%display_name%` - Display name
- `%user_registered%` - Registration date

#### WordPressCommentNotification
**Location**: `src/Notification/Handler/WordPressCommentNotification.php`

Handles notifications for WordPress comment events.

**Available Variables**:
- `%comment_author%` - Comment author name
- `%comment_author_email%` - Comment author email
- `%comment_content%` - Comment content
- `%comment_date%` - Comment date
- `%post_title%` - Related post title
- `%post_url%` - Related post URL

### WooCommerce Notifications

#### WooCommerceOrderNotification
**Location**: `src/Notification/Handler/WooCommerceOrderNotification.php`

Handles notifications for WooCommerce order events.

**Available Variables**:
- `%order_id%` - Order ID
- `%order_status%` - Order status
- `%order_total%` - Order total
- `%order_currency%` - Order currency
- `%billing_first_name%` - Billing first name
- `%billing_last_name%` - Billing last name
- `%billing_email%` - Billing email
- `%billing_phone%` - Billing phone
- `%shipping_first_name%` - Shipping first name
- `%shipping_last_name%` - Shipping last name
- `%order_meta_KEY%` - Custom order meta (replace KEY with meta key)
- `%item_meta_KEY%` - Order item meta (replace KEY with meta key)

#### WooCommerceProductNotification
**Location**: `src/Notification/Handler/WooCommerceProductNotification.php`

Handles notifications for WooCommerce product events.

**Available Variables**:
- `%product_name%` - Product name
- `%product_price%` - Product price
- `%product_sku%` - Product SKU
- `%product_stock%` - Product stock quantity
- `%product_url%` - Product URL
- `%product_short_description%` - Product short description

#### WooCommerceCustomerNotification
**Location**: `src/Notification/Handler/WooCommerceCustomerNotification.php`

Handles notifications for WooCommerce customer events.

**Available Variables**:
- `%customer_first_name%` - Customer first name
- `%customer_last_name%` - Customer last name
- `%customer_email%` - Customer email
- `%customer_phone%` - Customer phone
- `%customer_orders_count%` - Total orders count
- `%customer_total_spent%` - Total amount spent

### Form Integration Notifications

#### ForminatorNotification
**Location**: `src/Notification/Handler/ForminatorNotification.php`

Handles notifications for Forminator form submissions.

#### FormidableNotification
**Location**: `src/Notification/Handler/FormidableNotification.php`

Handles notifications for Formidable form submissions.

### Custom Notifications

#### CustomNotification
**Location**: `src/Notification/Handler/CustomNotification.php`

Handles custom notifications with user-defined variables.

#### SubscriberNotification
**Location**: `src/Notification/Handler/SubscriberNotification.php`

Handles notifications for newsletter subscribers.

**Available Variables**:
- `%subscriber_name%` - Subscriber name
- `%subscriber_mobile%` - Subscriber mobile number
- `%subscriber_group%` - Subscriber group name
- `%subscriber_date%` - Subscription date

## Variable System

The notification system supports dynamic variable replacement in message content.

### Variable Types

1. **Standard Variables**: Defined in each handler's `$variables` array
2. **Meta Variables**: Dynamic meta field access using `%order_meta_KEY%` or `%item_meta_KEY%` patterns
3. **Custom Variables**: User-defined variables in custom notifications

### Variable Processing

Variables are processed in the following order:

1. Standard variables are replaced using callback methods
2. Meta variables are processed using regex pattern matching
3. Final message is filtered through `wp_sms_output_variables_message` hook

### Example Variable Usage

```php
// Standard variables
$message = "Hello %user_name%, your order #%order_id% has been %order_status%.";

// Meta variables
$message = "Custom field value: %order_meta_custom_field%";

// Combined usage
$message = "Dear %billing_first_name%, your order #%order_id% with custom note: %order_meta_note% is ready.";
```

## Usage Examples

### Basic Notification Usage

```php
// Get a post notification handler
$notification = \WP_SMS\Notification\NotificationFactory::getPost(123);

// Send notification
$result = $notification->send(
    'New post published: %post_title% at %post_url%',
    ['+1234567890'],
    [], // media URLs
    false, // not flash
    'MyApp' // sender ID
);

if (is_wp_error($result)) {
    error_log('Notification failed: ' . $result->get_error_message());
}
```

### WooCommerce Order Notification

```php
// Get WooCommerce order notification
$notification = \WP_SMS\Notification\NotificationFactory::getWooCommerceOrder(456);

// Send order status update
$notification->send(
    'Hi %billing_first_name%, your order #%order_id% is now %order_status%. Total: %order_total% %order_currency%',
    ['+1234567890']
);
```

### Custom Notification with Variables

```php
// Get custom notification
$notification = \WP_SMS\Notification\NotificationFactory::getCustom();

// Set custom variables
$notification->variables = [
    '%site_name%' => get_bloginfo('name'),
    '%admin_email%' => get_option('admin_email'),
    '%current_time%' => current_time('mysql')
];

// Send notification
$notification->send(
    'Hello! This is a message from %site_name%. Contact us at %admin_email%. Sent at %current_time%.',
    ['+1234567890']
);
```

### Using Meta Variables

```php
$notification = \WP_SMS\Notification\NotificationFactory::getWooCommerceOrder(789);

// This will automatically fetch the 'delivery_note' meta field from the order
$notification->send(
    'Your order #%order_id% delivery note: %order_meta_delivery_note%',
    ['+1234567890']
);
```

## Creating Custom Notifications

### Step 1: Create Handler Class

```php
<?php
// File: src/Notification/Handler/MyCustomNotification.php

namespace WP_SMS\Notification\Handler;

use WP_SMS\Notification\Notification;

class MyCustomNotification extends Notification {
    protected $variables = [
        '%custom_field%' => 'getCustomField',
        '%user_name%' => 'getUserName',
        '%site_url%' => 'getSiteUrl'
    ];
    
    public function getCustomField() {
        return get_option('my_custom_field', 'Default Value');
    }
    
    public function getUserName() {
        $user = wp_get_current_user();
        return $user->display_name ?: 'Guest';
    }
    
    public function getSiteUrl() {
        return home_url();
    }
    
    // Optional: Handle success callback
    public function success($to) {
        \WP_SMS::log('Custom notification sent successfully to: ' . implode(', ', $to));
    }
    
    // Optional: Handle failure callback
    public function failed($to, $error) {
        \WP_SMS::log('Custom notification failed: ' . $error->get_error_message(), 'error');
    }
}
```

### Step 2: Register with Factory

```php
// Add to NotificationFactory class
public static function getMyCustom() {
    return new MyCustomNotification();
}
```

### Step 3: Use Custom Notification

```php
// Get custom notification
$notification = \WP_SMS\Notification\NotificationFactory::getMyCustom();

// Send with custom variables
$notification->send(
    'Hello %user_name%! Custom field: %custom_field%. Visit us at %site_url%',
    ['+1234567890']
);
```

### Advanced Custom Notification

```php
class AdvancedCustomNotification extends Notification {
    protected $variables = [
        '%product_list%' => 'getProductList',
        '%total_items%' => 'getTotalItems',
        '%order_summary%' => 'getOrderSummary'
    ];
    
    private $orderData;
    
    public function __construct($orderData = []) {
        $this->orderData = $orderData;
    }
    
    public function getProductList() {
        if (empty($this->orderData['products'])) {
            return 'No products';
        }
        
        $products = [];
        foreach ($this->orderData['products'] as $product) {
            $products[] = $product['name'] . ' (x' . $product['quantity'] . ')';
        }
        
        return implode(', ', $products);
    }
    
    public function getTotalItems() {
        return $this->orderData['total_items'] ?? 0;
    }
    
    public function getOrderSummary() {
        return sprintf(
            'Total: %s items for %s',
            $this->getTotalItems(),
            $this->orderData['total'] ?? '$0.00'
        );
    }
}
```

## Best Practices

### 1. Variable Naming
- Use descriptive variable names: `%order_total%` instead of `%total%`
- Follow consistent naming conventions: `%billing_first_name%`, `%shipping_first_name%`
- Use lowercase with underscores for meta variables: `%order_meta_delivery_date%`

### 2. Error Handling
- Always check for `WP_Error` responses
- Implement `failed()` method for custom error handling
- Use `\WP_SMS::log()` for debugging

### 3. Performance Considerations
- Cache expensive variable calculations
- Use lazy loading for database queries
- Minimize variable processing for high-volume notifications

### 4. Message Content
- Keep messages concise and clear
- Test variable replacement thoroughly
- Provide fallback values for optional variables

### 5. Testing
- Test all variable combinations
- Verify phone number formats
- Test with different character sets (Unicode)

### Example Testing Script

```php
// Test notification variables
function test_notification_variables() {
    $notification = \WP_SMS\Notification\NotificationFactory::getWooCommerceOrder(123);
    
    // Get available variables
    $variables = $notification->getVariables();
    
    echo "Available variables:\n";
    foreach ($variables as $variable => $callback) {
        echo "- {$variable}\n";
    }
    
    // Test message processing
    $test_message = 'Order #%order_id% for %billing_first_name% %billing_last_name%';
    $processed = $notification->getOutputMessage($test_message);
    
    echo "\nOriginal: {$test_message}\n";
    echo "Processed: {$processed}\n";
}
```

## Hooks and Filters

### Available Filters

- `wp_sms_output_variables`: Modify variables before processing
- `wp_sms_output_variables_message`: Modify final message after variable replacement

### Example Filter Usage

```php
// Add custom variables to all notifications
add_filter('wp_sms_output_variables', function($variables, $message) {
    $variables['%current_year%'] = date('Y');
    $variables['%site_name%'] = get_bloginfo('name');
    return $variables;
}, 10, 2);

// Modify final message
add_filter('wp_sms_output_variables_message', function($finalMessage, $originalMessage, $variables) {
    // Add signature to all messages
    return $finalMessage . "\n\n-- Sent by " . get_bloginfo('name');
}, 10, 3);
```

This notification system provides a powerful and flexible way to send contextual SMS notifications for various WordPress events while maintaining clean, maintainable code.
