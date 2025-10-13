# WP-SMS Gateway System

The WP-SMS gateway system provides a comprehensive and extensible framework for integrating with various SMS service providers. It supports over 150 SMS gateways worldwide and provides a consistent interface for sending SMS messages regardless of the underlying provider.

## Table of Contents

1. [Overview](#overview)
2. [Core Gateway Class](#core-gateway-class)
3. [Supported Gateways](#supported-gateways)
4. [Gateway Configuration](#gateway-configuration)
5. [Creating Custom Gateways](#creating-custom-gateways)
6. [Gateway Features](#gateway-features)
7. [Usage Examples](#usage-examples)
8. [Best Practices](#best-practices)

## Overview

The gateway system is built around a base `Gateway` class that all SMS providers must extend. This provides:

- **Consistent Interface**: All gateways implement the same methods
- **Automatic Configuration**: Standardized settings management
- **Error Handling**: Unified error reporting and logging
- **Feature Detection**: Automatic capability detection
- **Multi-language Support**: Unicode message support

## Core Gateway Class

### Gateway Base Class
**Location**: `includes/class-wpsms-gateway.php`

```php
class Gateway {
    // Configuration Properties
    public $username;           // API username
    public $password;           // API password
    public $from;              // Sender ID/Number
    public $has_key = false;   // API key support
    public $validateNumber;    // Number validation instruction
    public $help;              // Gateway help text
    public $documentUrl;       // Documentation URL
    
    // Message Properties
    public $to;                // Recipients array
    public $msg;               // Message content
    public $media = [];        // Media URLs array
    public $isflash = false;   // Flash message flag
    public $sms_action = '';   // OTP/Standard message flag
    public $payload = '';      // Additional payload data
    
    // Capability Flags
    public $bulk_send = true;     // Bulk SMS support
    public $supportMedia = false; // MMS support
    public $supportIncoming = false; // Incoming SMS support
    
    // Core Methods
    public static function initial()
    public function log($sender, $message, $to, $response, $status, $media)
    protected function request($method, $url, $arguments, $params)
    public function SendSMS() // Must be implemented by each gateway
    public function GetCredit() // Must be implemented by each gateway
}
```

### Gateway Initialization

```php
// Initialize gateway system
$sms = Gateway::initial();

// Gateway is automatically configured based on settings
// and ready to send SMS messages
```

## Supported Gateways

### Global Gateways
Popular international SMS providers:

- **Twilio** (`twilio`) - Cloud communications platform
- **Plivo** (`plivo`) - Communication platform
- **Nexmo/Vonage** (`nexmo`) - Communication APIs
- **MessageBird** (`messagebird`) - Communication platform
- **ClickSend** (`clicksend`) - SMS and voice platform
- **SMSAPI** (`smsapicom`) - SMS gateway service
- **Infobip** (`infobip`) - Communication platform
- **Clockwork SMS** (`clockworksms`) - SMS service provider
- **BulkSMS** (`bulksms`) - Bulk SMS service
- **Clickatell** (`clickatell`) - Communication platform

### Regional Gateways

#### United States
- **Telnyx** (`telnyx`) - Communications platform

#### United Kingdom
- **FireText** (`firetext`) - SMS service provider
- **TextPlode** (`_textplode`) - SMS marketing platform

#### Europe
- **Germany**: GTX Messaging (`gtxmessaging`)
- **France**: LinkMobility France (`linkmobilityFr`)
- **Spain**: Altiria (`altiria`), LabsMobile (`labsmobile`)
- **Italy**: SMS Hosting (`smshosting`), Comilio (`comilio`)
- **Poland**: SMS Eagle (`smseagle`)

#### Middle East & Arabic
- **Saudi Arabia**: Gateway (`gateway`), Deewan (`deewan`)
- **UAE**: Callifony (`callifony`), Smart SMS Gateway (`smartsmsgateway`)
- **General Arabic**: Msegat (`msegat`), Unifonic (`unifonic`)

#### Asia Pacific
- **India**: Bulk SMS Gateway (`bulksmsgateway`), SMS Bharti (`smsbharti`)
- **Malaysia**: Klasik SMS (`klasiksms`)
- **Indonesia**: Nusa SMS (`nusasms`), SMS Viro (`smsviro`)
- **Australia**: SMS Broadcast (`smsbroadcast`), Text Team (`textteam`)
- **Thailand**: Mailbit (`mailbit`)

#### Africa
- **Nigeria**: Bulk SMS Nigeria (`bulksmsnigeria`)
- **South Africa**: SMS Messenger (`smsmessenger`)
- **Ghana**: Eazi SMS Pro (`eazismspro`)
- **Kenya**: Host Pinnacle (`hostpinnacle`)

### Development & Testing
- **Custom Gateway** (`custom`) - For custom implementations
- **Test Gateway** (`test`) - For development and testing

## Gateway Configuration

### Standard Configuration Fields

All gateways support these standard configuration fields:

```php
public $gatewayFields = [
    'username' => [
        'id'           => 'gateway_username',
        'name'         => 'API Username',
        'place_holder' => 'e.g., YourGatewayUsername123',
        'desc'         => 'Enter the username provided by your SMS gateway.',
    ],
    'password' => [
        'id'           => 'gateway_password',
        'name'         => 'API Password',
        'place_holder' => 'e.g., YourGatewayPassword456',
        'desc'         => 'Enter the password associated with your SMS gateway account.',
    ],
    'from' => [
        'id'           => 'gateway_sender_id',
        'name'         => 'Sender Number',
        'place_holder' => 'e.g., +1 555 123 4567',
        'desc'         => 'This is the number or sender ID displayed on recipients' devices.',
    ],
    'has_key' => [
        'id'   => 'gateway_key',
        'name' => 'API Key',
        'desc' => 'Enter API key of gateway'
    ]
];
```

### Custom Configuration Fields

Gateways can define custom configuration fields:

```php
public $gatewayFields = [
    'api_token' => [
        'id'           => 'gateway_api_token',
        'name'         => 'API Token',
        'type'         => 'password',
        'place_holder' => 'Your API token',
        'desc'         => 'Enter your API token for authentication.',
    ],
    'region' => [
        'id'           => 'gateway_region',
        'name'         => 'Region',
        'type'         => 'select',
        'options'      => [
            'us-east-1' => 'US East (N. Virginia)',
            'us-west-2' => 'US West (Oregon)',
            'eu-west-1' => 'Europe (Ireland)',
        ],
        'desc'         => 'Select your preferred region.',
    ]
];
```

## Creating Custom Gateways

### Step 1: Create Gateway Class

```php
<?php
// File: includes/gateways/class-wpsms-gateway-mygateway.php

namespace WP_SMS\Gateway;

class mygateway extends \WP_SMS\Gateway {
    public $tariff = "https://mygateway.com/pricing/";
    public $unitrial = true;
    public $unit;
    public $flash = "disable";
    public $isflash = false;
    
    // Gateway capabilities
    public $bulk_send = true;
    public $supportMedia = true;
    public $supportIncoming = true;
    
    // Custom configuration fields
    public $gatewayFields = [
        'api_key' => [
            'id'           => 'gateway_api_key',
            'name'         => 'API Key',
            'type'         => 'password',
            'place_holder' => 'Your API key',
            'desc'         => 'Enter your API key from MyGateway dashboard.',
        ],
        'sender_id' => [
            'id'           => 'gateway_sender_id',
            'name'         => 'Sender ID',
            'place_holder' => 'MyCompany',
            'desc'         => 'Your registered sender ID or phone number.',
        ]
    ];
    
    public function __construct() {
        parent::__construct();
        $this->has_key = true;
        $this->help = "For help configuring this gateway, visit our documentation.";
        $this->documentUrl = "https://mygateway.com/docs/";
    }
    
    /**
     * Send SMS message
     * @return bool|WP_Error
     */
    public function SendSMS() {
        // Validate inputs
        if (empty($this->username) || empty($this->password)) {
            return new \WP_Error('send-sms', __('Username and Password are required.', 'wp-sms'));
        }
        
        // Prepare API request
        $api_url = 'https://api.mygateway.com/v1/sms/send';
        $api_data = [
            'api_key'    => $this->has_key,
            'to'         => implode(',', $this->to),
            'message'    => $this->msg,
            'from'       => $this->from,
            'flash'      => $this->isflash ? 1 : 0,
        ];
        
        // Add media if supported
        if ($this->supportMedia && !empty($this->media)) {
            $api_data['media'] = $this->media;
        }
        
        // Send request
        $response = $this->request('POST', $api_url, [], $api_data);
        
        // Check response
        if (is_wp_error($response)) {
            return $response;
        }
        
        // Parse response
        $response_data = json_decode($response->body, true);
        
        if (isset($response_data['success']) && $response_data['success']) {
            // Log successful send
            $this->log($this->from, $this->msg, $this->to, $response->body, 'success', $this->media);
            return true;
        } else {
            $error_message = $response_data['message'] ?? 'Unknown error occurred';
            $this->log($this->from, $this->msg, $this->to, $response->body, 'error', $this->media);
            return new \WP_Error('send-sms', $error_message);
        }
    }
    
    /**
     * Get account credit
     * @return string|WP_Error
     */
    public function GetCredit() {
        if (empty($this->has_key)) {
            return new \WP_Error('account-credit', __('API Key is required.', 'wp-sms'));
        }
        
        $api_url = 'https://api.mygateway.com/v1/account/balance';
        $response = $this->request('GET', $api_url, [
            'api_key' => $this->has_key
        ]);
        
        if (is_wp_error($response)) {
            return $response;
        }
        
        $response_data = json_decode($response->body, true);
        
        if (isset($response_data['balance'])) {
            return $response_data['balance'];
        } else {
            return new \WP_Error('account-credit', 'Unable to get account balance');
        }
    }
}
```

### Step 2: Register Gateway

Add your gateway to the gateway list:

```php
// In the Gateway class, add to the gateway() method
'mygateway' => 'mygateway.com',
```

### Step 3: Test Gateway

```php
// Test your gateway
function test_my_gateway() {
    $gateway = new \WP_SMS\Gateway\mygateway();
    
    // Set test credentials
    $gateway->has_key = 'your_test_api_key';
    $gateway->from = 'YourSenderID';
    $gateway->to = ['+1234567890'];
    $gateway->msg = 'Test message from MyGateway';
    
    // Test credit check
    $credit = $gateway->GetCredit();
    if (is_wp_error($credit)) {
        echo 'Credit check failed: ' . $credit->get_error_message();
        return;
    }
    echo 'Account credit: ' . $credit;
    
    // Test SMS sending
    $result = $gateway->SendSMS();
    if (is_wp_error($result)) {
        echo 'SMS sending failed: ' . $result->get_error_message();
    } else {
        echo 'SMS sent successfully!';
    }
}
```

## Gateway Features

### Bulk SMS Support

```php
// Enable bulk sending
public $bulk_send = true;

// In SendSMS method, handle multiple recipients
public function SendSMS() {
    // Send to multiple recipients in one request
    $recipients = implode(',', $this->to);
    // ... API call with multiple recipients
}
```

### Media/MMS Support

```php
// Enable media support
public $supportMedia = true;

// In SendSMS method, handle media
public function SendSMS() {
    if (!empty($this->media)) {
        // Process media URLs
        $media_data = [];
        foreach ($this->media as $media_url) {
            $media_data[] = [
                'url' => $media_url,
                'type' => $this->getMediaType($media_url)
            ];
        }
        // Add media to API request
    }
}
```

### Incoming SMS Support

```php
// Enable incoming SMS support
public $supportIncoming = true;

// Implement webhook handling
public function handleIncomingSms($data) {
    // Process incoming SMS data
    $sender = $data['from'];
    $message = $data['message'];
    $timestamp = $data['timestamp'];
    
    // Store in database or trigger actions
    $this->logIncomingSms($sender, $message, $timestamp);
}
```

### Unicode Support

```php
// Convert message to Unicode if needed
public function SendSMS() {
    if ($this->containsUnicode($this->msg)) {
        $this->msg = $this->convertToUnicode($this->msg);
    }
    // ... rest of sending logic
}

private function containsUnicode($message) {
    return preg_match('/[^\x00-\x7F]/', $message);
}

private function convertToUnicode($message) {
    // Use the built-in Unicode conversion method
    return $this->convertToUnicode($message);
}
```

## Usage Examples

### Basic SMS Sending

```php
// Initialize gateway
$sms = Gateway::initial();

// Configure message
$sms->to = ['+1234567890', '+0987654321'];
$sms->msg = 'Hello from WP-SMS!';
$sms->from = 'MyApp';

// Send SMS
$result = $sms->SendSMS();

if (is_wp_error($result)) {
    error_log('SMS failed: ' . $result->get_error_message());
} else {
    echo 'SMS sent successfully!';
}
```

### Flash SMS

```php
$sms = Gateway::initial();
$sms->to = ['+1234567890'];
$sms->msg = 'Urgent: System maintenance in 5 minutes';
$sms->isflash = true; // Enable flash SMS

$result = $sms->SendSMS();
```

### MMS with Media

```php
$sms = Gateway::initial();
$sms->to = ['+1234567890'];
$sms->msg = 'Check out this image!';
$sms->media = [
    'https://example.com/image.jpg',
    'https://example.com/document.pdf'
];

$result = $sms->SendSMS();
```

### Check Gateway Status

```php
// Check if gateway is working
$status = Gateway::status(true);
if ($status) {
    echo 'Gateway is active and working';
} else {
    echo 'Gateway is inactive or has issues';
}

// Get account credit
$credit = Gateway::credit();
echo 'Account credit: ' . $credit;
```

### Gateway Capabilities Check

```php
global $sms;

// Check bulk sending support
if ($sms->bulk_send) {
    echo 'Bulk SMS is supported';
}

// Check media support
if ($sms->supportMedia) {
    echo 'MMS/Media is supported';
}

// Check incoming SMS support
if ($sms->supportIncoming) {
    echo 'Incoming SMS is supported';
}
```

## Best Practices

### 1. Error Handling

```php
public function SendSMS() {
    try {
        // Validate required fields
        if (empty($this->has_key)) {
            return new \WP_Error('missing-credentials', 'API key is required');
        }
        
        // Make API request
        $response = $this->request('POST', $api_url, [], $data);
        
        if (is_wp_error($response)) {
            return $response;
        }
        
        // Parse and validate response
        $data = json_decode($response->body, true);
        
        if (!$data || !isset($data['success'])) {
            return new \WP_Error('invalid-response', 'Invalid API response');
        }
        
        // Handle success/failure
        if ($data['success']) {
            $this->log($this->from, $this->msg, $this->to, $response->body, 'success');
            return true;
        } else {
            $error = $data['error'] ?? 'Unknown error';
            $this->log($this->from, $this->msg, $this->to, $response->body, 'error');
            return new \WP_Error('api-error', $error);
        }
        
    } catch (Exception $e) {
        $this->log($this->from, $this->msg, $this->to, $e->getMessage(), 'error');
        return new \WP_Error('exception', $e->getMessage());
    }
}
```

### 2. Input Validation

```php
private function validateInputs() {
    // Validate recipients
    if (empty($this->to) || !is_array($this->to)) {
        return new \WP_Error('invalid-recipients', 'Recipients must be a non-empty array');
    }
    
    // Validate message
    if (empty($this->msg)) {
        return new \WP_Error('empty-message', 'Message cannot be empty');
    }
    
    // Validate sender ID
    if (empty($this->from)) {
        return new \WP_Error('missing-sender', 'Sender ID is required');
    }
    
    // Validate phone numbers
    foreach ($this->to as $number) {
        if (!$this->isValidPhoneNumber($number)) {
            return new \WP_Error('invalid-phone', "Invalid phone number: {$number}");
        }
    }
    
    return true;
}
```

### 3. Rate Limiting

```php
private function checkRateLimit() {
    $rate_limit_key = 'gateway_rate_limit_' . get_class($this);
    $last_request = get_transient($rate_limit_key);
    
    if ($last_request && (time() - $last_request) < 1) {
        // Wait if rate limit exceeded
        sleep(1);
    }
    
    set_transient($rate_limit_key, time(), 60);
}
```

### 4. Response Caching

```php
public function GetCredit() {
    $cache_key = 'gateway_credit_' . get_class($this);
    $cached_credit = get_transient($cache_key);
    
    if ($cached_credit !== false) {
        return $cached_credit;
    }
    
    $credit = $this->fetchCreditFromAPI();
    
    if (!is_wp_error($credit)) {
        // Cache for 5 minutes
        set_transient($cache_key, $credit, 300);
    }
    
    return $credit;
}
```

### 5. Logging and Debugging

```php
public function SendSMS() {
    // Log request details
    \WP_SMS::log([
        'gateway' => get_class($this),
        'recipients' => $this->to,
        'message_length' => strlen($this->msg),
        'has_media' => !empty($this->media)
    ], 'info');
    
    // Make API call
    $result = $this->makeAPICall();
    
    // Log response
    \WP_SMS::log([
        'gateway' => get_class($this),
        'result' => $result,
        'success' => !is_wp_error($result)
    ], $result ? 'info' : 'error');
    
    return $result;
}
```

## Gateway Testing

### Unit Testing

```php
class TestMyGateway extends WP_UnitTestCase {
    public function test_gateway_initialization() {
        $gateway = new \WP_SMS\Gateway\mygateway();
        
        $this->assertTrue($gateway->bulk_send);
        $this->assertTrue($gateway->supportMedia);
        $this->assertTrue($gateway->has_key);
    }
    
    public function test_credit_check() {
        $gateway = new \WP_SMS\Gateway\mygateway();
        $gateway->has_key = 'test_key';
        
        $credit = $gateway->GetCredit();
        $this->assertNotInstanceOf('WP_Error', $credit);
    }
    
    public function test_sms_sending() {
        $gateway = new \WP_SMS\Gateway\mygateway();
        $gateway->has_key = 'test_key';
        $gateway->from = 'TestSender';
        $gateway->to = ['+1234567890'];
        $gateway->msg = 'Test message';
        
        $result = $gateway->SendSMS();
        $this->assertNotInstanceOf('WP_Error', $result);
    }
}
```

This gateway system provides a robust foundation for SMS functionality with extensive customization options and support for various SMS providers worldwide.
