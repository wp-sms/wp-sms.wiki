# Classes and Components

This document provides a comprehensive overview of the classes and components in the WP-SMS WordPress plugin. The plugin follows a modern object-oriented architecture with clear separation of concerns.

## Table of Contents

1. [Core Classes](#core-classes)
2. [Gateway System](#gateway-system)
3. [Notification System](#notification-system)
4. [Component Classes](#component-classes)
5. [Admin Management](#admin-management)
6. [Service Classes](#service-classes)
7. [Background Processing](#background-processing)
8. [Webhook System](#webhook-system)
9. [User Management](#user-management)
10. [Utility Classes](#utility-classes)
11. [Examples and Usage](#examples-and-usage)

## Core Classes

### WP_SMS Class
**Location**: `includes/class-wpsms.php`

The main plugin class that orchestrates the entire WP-SMS functionality.

```php
class WP_SMS {
    protected static $instance = null;
    private $remoteRequestAsync;
    private $remoteRequestQueue;
    
    // Core methods
    public static function get_instance()
    public function plugin_setup()
    public static function log($message, $level = 'info')
    public function notification()
    public function newsletter()
}
```

**Key Responsibilities**:
- Plugin initialization and setup
- Manager class instantiation
- Background process setup
- Logging functionality
- Factory method access

### Gateway Class
**Location**: `includes/class-wpsms-gateway.php`

Base class for all SMS gateway implementations.

```php
class Gateway {
    // Gateway configuration
    public $username;
    public $password;
    public $from;
    public $to;
    public $msg;
    public $media = [];
    
    // Gateway capabilities
    public $bulk_send = true;
    public $supportMedia = false;
    public $supportIncoming = false;
    
    // Core methods
    public static function initial()
    public function log($sender, $message, $to, $response, $status, $media)
    protected function request($method, $url, $arguments, $params)
}
```

**Supported Gateways**: 150+ SMS gateways including Twilio, Plivo, Nexmo, and regional providers.

## Notification System

### NotificationFactory Class
**Location**: `src/Notification/NotificationFactory.php`

Factory class for creating notification handlers for different WordPress events.

```php
class NotificationFactory {
    public static function getHandler($handlerName = false, $handlerId = false)
    public static function getWooCommerceOrder($orderId = false)
    public static function getPost($postId = false)
    public static function getUser($userId = false)
    public static function getComment($commentId = false)
    public static function getSubscriber($subscriberId = false)
    public static function getCustom()
}
```

### Notification Class
**Location**: `src/Notification/Notification.php`

Base class for all notification types with variable replacement and sending capabilities.

```php
class Notification {
    protected $variables = [];
    protected $optIn = true;
    
    public function send($message, $to, $mediaUrls = [], $isFlash = false, $senderId = false)
    public function getOutputMessage($message)
    public function printVariables()
    public function getVariables()
}
```

**Available Notification Handlers**:
- `WordPressPostNotification` - Post publish/update notifications
- `WordPressUserNotification` - User registration notifications
- `WordPressCommentNotification` - Comment notifications
- `WooCommerceOrderNotification` - Order status notifications
- `WooCommerceProductNotification` - Product notifications
- `SubscriberNotification` - Newsletter subscriber notifications
- `CustomNotification` - Custom event notifications

## Component Classes

### SMS Component
**Location**: `src/Components/Sms.php`

Core SMS sending functionality with validation and error handling.

```php
class Sms {
    public static function send($parameters) {
        // Parameters: to, msg, is_flash, mediaUrls, from
        // Returns: SMS response or WP_Error
    }
}
```

**Usage Example**:
```php
$result = \WP_SMS\Components\Sms::send([
    'to' => ['+1234567890'],
    'msg' => 'Hello World!',
    'is_flash' => false,
    'from' => 'MyApp'
]);
```

### View Component
**Location**: `src/Components/View.php`

Template rendering system for admin and frontend views.

```php
class View {
    public static function load($view, $args = [], $return = false)
}
```

**Usage Example**:
```php
// Load and display view
\WP_SMS\Components\View::load('admin/settings', ['option' => $value]);

// Get view as string
$html = \WP_SMS\Components\View::load('email/template', $data, true);
```

### Other Components
- **Ajax**: AJAX request handling utilities
- **Assets**: CSS/JS asset management
- **Countries**: Country code and flag utilities
- **DateTime**: Date/time formatting utilities
- **DBUtil**: Database utility functions
- **Event**: Event system for hooks and filters
- **Logger**: Logging functionality
- **NumberParser**: Phone number parsing and validation
- **RemoteRequest**: HTTP request utilities
- **Singleton**: Singleton pattern implementation

## Admin Management

### AdminManager Class
**Location**: `src/Admin/AdminManager.php`

Manages admin interface functionality including notices, footer modifications, and site health.

```php
class AdminManager {
    public function __construct() {
        $this->initFooterModifier();
        $this->initNoticeHandler();
        $this->initAjaxOptionUpdater();
        $this->initSiteHealthInfo();
    }
}
```

### ControllerManager Class
**Location**: `src/Controller/ControllerManager.php`

Manages AJAX controllers for both admin and public interfaces.

```php
class ControllerManager {
    public function init() {
        $this->registerPublicControllers();
        $this->registerAdminControllers();
    }
}
```

**Available Controllers**:
- `PublicSubscribeAjax` - Public subscription handling
- `SubscriberFormAjax` - Admin subscriber management
- `ExportAjax` - Data export functionality
- `OnBoardingTestGateway` - Gateway testing during setup

## Service Classes

### WebhookManager Class
**Location**: `src/Webhook/WebhookManager.php`

Manages webhook functionality for external integrations.

```php
class WebhookManager {
    public function init()
    public function trigger($event, $data = [])
}
```

**Available Webhooks**:
- `NewSmsWebhook` - SMS sent events
- `NewIncomingSmsWebhook` - Incoming SMS events
- `NewSubscriberWebhook` - New subscriber events

### Background Process Classes
**Location**: `src/BackgroundProcess/`

Handles asynchronous operations for better performance.

```php
class RemoteRequestAsync extends WP_Async_Request {
    // Handles remote HTTP requests asynchronously
}

class RemoteRequestQueue extends WP_Background_Process {
    // Queues and processes remote requests
}
```

## User Management

### MobileFieldManager Class
**Location**: `src/User/MobileFieldManager.php`

Manages mobile phone number fields for WordPress users.

```php
class MobileFieldManager {
    public function init()
    public function addMobileField($user)
    public function saveMobileField($user_id)
}
```

### User Helper Classes
- `UserHelper`: User data manipulation utilities
- `RegisterUserViaPhone`: Phone-based user registration
- `UserLoginHandler`: Login process enhancements

## Utility Classes

### Helper Class
**Location**: `src/Helper.php`

Global utility functions for the plugin.

```php
class Helper {
    public static function loadTemplate($template, $args = [])
    public static function sendMail($subject, $data)
    public static function removeDuplicateNumbers($numbers)
}
```

### MenuUtil Class
**Location**: `src/Utils/MenuUtil.php`

Admin menu management utilities.

```php
class MenuUtil {
    public static function init()
    public static function addMenu($page_title, $menu_title, $capability, $menu_slug)
}
```

## Examples and Usage

### Sending an SMS
```php
// Using the main plugin instance
$wp_sms = WP_SMS::get_instance();

// Using the SMS component directly
$result = \WP_SMS\Components\Sms::send([
    'to' => ['+1234567890', '+0987654321'],
    'msg' => 'Hello from WP-SMS!',
    'is_flash' => false
]);

if (is_wp_error($result)) {
    error_log('SMS failed: ' . $result->get_error_message());
}
```

### Creating Custom Notifications
```php
// Create a custom notification handler
class MyCustomNotification extends \WP_SMS\Notification\Notification {
    protected $variables = [
        '%custom_field%' => 'getCustomField',
        '%user_name%' => 'getUserName'
    ];
    
    public function getCustomField() {
        return get_option('my_custom_field');
    }
    
    public function getUserName() {
        return wp_get_current_user()->display_name;
    }
}

// Use the notification
$notification = new MyCustomNotification();
$notification->send(
    'Hello %user_name%, your custom field is: %custom_field%',
    ['+1234567890']
);
```

### Using Webhooks
```php
// Trigger a custom webhook
$webhook_manager = new \WP_SMS\Webhook\WebhookManager();
$webhook_manager->trigger('custom_event', [
    'message' => 'Custom webhook data',
    'timestamp' => current_time('mysql')
]);
```

### Background Processing
```php
// Queue a remote request for background processing
$queue = new \WP_SMS\BackgroundProcess\Queues\RemoteRequestQueue();
$queue->push_to_queue([
    'url' => 'https://api.example.com/webhook',
    'method' => 'POST',
    'data' => ['message' => 'Hello World']
]);
$queue->save()->dispatch();
```

## Architecture Benefits

1. **Modular Design**: Clear separation of concerns with dedicated classes for specific functionality
2. **Extensible**: Easy to add new gateways, notifications, and features
3. **Performance**: Background processing for heavy operations
4. **Maintainable**: Well-structured codebase with consistent patterns
5. **Flexible**: Multiple ways to interact with the system (direct classes, factory methods, hooks)

## Development Guidelines

When extending WP-SMS:

1. **Follow Namespace Conventions**: Use `WP_SMS\` prefix for new classes
2. **Extend Base Classes**: Inherit from appropriate base classes like `Notification` or `Gateway`
3. **Use Factory Patterns**: Follow the established factory patterns for consistency
4. **Implement Proper Error Handling**: Use `WP_Error` for failures
5. **Add Logging**: Use `WP_SMS::log()` for debugging and monitoring
6. **Follow WordPress Standards**: Adhere to WordPress coding standards and best practices

This architecture provides a solid foundation for SMS functionality in WordPress while maintaining flexibility and extensibility for future enhancements.
