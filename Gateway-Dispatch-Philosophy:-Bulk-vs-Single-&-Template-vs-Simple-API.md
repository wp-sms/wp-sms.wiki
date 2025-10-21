This document outlines how WP SMS handles message sending via different gateways: choosing between bulk vs single-number sending, and simple free-text vs template-based API types. It also guides message formatting conventions and queue logic.

## 1. Executing API Types  
- **Simple SMS API** – Free-text messages (transactional or marketing) without a registered template.  
- **Template-Based API** – For transactional/OTP messages where the gateway requires a pre-registered template ID.

## 2. Gateway Capabilities  
Each gateway driver should support two capability flags:  
- **Bulk support** – Can the gateway send to multiple recipients in a single API request?  
- **Template support** – Does the gateway require the use of a template ID rather than free text?

## 3. Queue & Dispatch Logic  
WP SMS uses a background queue (via `src/BackgroundProcess/SmsDispatcher.php`) to manage sending logic:  
- Messages are queued with metadata: recipients list, message or template reference, gateway driver.  
- The dispatcher checks the gateway’s capability flags and decides the send path.  
- A **bulk dispatch limit** applies:  
  `$bulkDispatchLimit = apply_filters('wp_sms_bulk_dispatch_limit', 20);`  
- **Dispatch Decision Summary**:  
  - If the gateway supports bulk AND the number of recipients is within the bulk limit → send one bulk request.  
  - Otherwise → loop through recipients and send individually.

## 4. Template-Based API Usage  
For gateways that support templates:  
- Append the template ID at the end of the message text using a vertical bar (`|`). example: `Hello %billing_first_name%, your order %order_id% is %status%|385`
- The system should parse the message, extract the template ID and send via the gateway’s template API.  
- If the gateway supports bulk template sending AND recipient count ≤ bulk dispatch limit → send as bulk; else loop individually.  
- If a template-supporting gateway is used but the message lacks the template ID suffix → the driver should throw/log a clear error.
