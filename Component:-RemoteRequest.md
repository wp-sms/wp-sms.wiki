A small helper to perform HTTP requests using the WordPress HTTP API, with optional response caching via transients.

- **Namespace**: `WP_SMS\Components\RemoteRequest`
- **File**: `src/Components/RemoteRequest.php`
- **Caching**: Uses `TransientCacheTrait` for optional caching

## Introduction
Create a new `RemoteRequest` with method, URL, and optional query arguments and params. Call `execute()` to perform the request. Results are automatically parsed to JSON objects/arrays when possible, and can be cached.

## Create and execute a request
```php
use WP_SMS\Components\RemoteRequest;

$request = new RemoteRequest(
    'GET',
    'https://api.example.com/data',
    $arguments = ['foo' => 'bar'],   // appended to URL as query string
    $params    = ['timeout' => 15]   // merged into WP HTTP args
);

$result = $request->execute(
    $throwFailedHttpCodeResponse = true,  // throw on non-2xx
    $useCache = true,                     // use transient cache
    $cacheExpiration = HOUR_IN_SECONDS    // cache TTL
);
```

- On success, returns decoded JSON (object/array) or raw body (string) if not JSON.
- Throws `Exception` on WP HTTP errors (connection issues) or on non-2xx when `$throwFailedHttpCodeResponse` is true.

## Filters
- `wp_sms_request_arguments` – filter URL query arguments before building the request URL
- `wp_sms_request_params` – filter WP HTTP params (timeout, headers, method, etc.)

## Accessing response details
```php
$url     = $request->getRequestUrl();      // final URL
$args    = $request->getParsedArgs();      // merged WP HTTP args
$code    = $request->getResponseCode();    // HTTP status code
$body    = $request->getResponseBody();    // raw body
$full    = $request->getResponse();        // WP HTTP API array
$isJson  = $request->isValidJsonResponse();
```

## Caching behaviour
- Cache key is derived from final URL + serialized params (`generateCacheKey()`).
- When `$useCache` is true, a cache lookup happens before the request; on a hit, the cached value is returned.
- Successful JSON responses (object/array) are cached for the specified TTL.

## Example: POST with headers
```php
$request = new RemoteRequest('POST', 'https://api.example.com/send');

// Override defaults via filter or pass params
$params = [
    'headers' => [ 'Authorization' => 'Bearer '.$token ],
    'body'    => wp_json_encode(['message' => 'Hello!']),
    'timeout' => 20,
];

$result = (new RemoteRequest('POST', 'https://api.example.com/send', [], $params))
    ->execute(true, false); // no cache for POST
```

## Example: Handling non-JSON responses
```php
$result = (new RemoteRequest('GET', 'https://example.com/plain'))
    ->execute();

if (is_string($result)) {
    // handle raw text/HTML
}
```

## Best practices
- Cache GETs that hit rate-limited or slow APIs.
- Avoid caching POST/PUT unless idempotent.
- Validate and sanitise any dynamic input used for building URLs or headers.
- Use filters for global defaults (timeouts, headers) instead of repeating options.

## References
- `src/Components/RemoteRequest.php`
- `src/Traits/TransientCacheTrait.php`
- WordPress HTTP API (`wp_remote_request`, `wp_remote_retrieve_*`)
