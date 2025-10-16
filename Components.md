The Components layer provides reusable utilities and building blocks used across the WP SMS plugin. They encapsulate common concerns like asset management, view rendering, data formatting, database helpers, and more.

- **Location**: `src/Components`
- **Purpose**: Keep features modular, testable, and easy to reuse across admin, frontend, and services.

## Notable Components
- **Assets**: Consistent enqueueing and registering of JS/CSS assets with handle conventions and localization helpers.
- **View**: Simple template loader for files in `views/` with data injection and optional return buffering.
- **Singleton**: Lightweight base singleton to avoid multiple instances of the same service.
- **DBUtil**: Helpers to compute plugin table names and discover existing `sms_*` tables.
- **Sms**: High-level helper to send SMS payloads via the active gateway.
- **Countries**: Loads and augments `assets/countries.json` for country metadata and prefixes.
- **Logger, Event, DateTime, Ajax, NumberParser, RemoteRequest**: Utility wrappers for common tasks.

## Usage examples

- Render a template from `views/`:
```php
use WP_SMS\Components\View;

View::load('pages/send-sms', [
    'title' => 'Send SMS',
    'recipients' => ['+15551234567']
]);
```

- Enqueue admin assets with localization:
```php
use WP_SMS\Components\Assets;

Assets::style('admin', 'assets/css/admin.css');
Assets::script('admin', 'assets/js/admin.min.js', ['jquery'], [
    'nonce' => wp_create_nonce('wp_rest'),
    'apiBase' => get_rest_url(null, 'wp-sms/v1'),
], true);
```

- Access a singleton service:
```php
use WP_SMS\Components\Singleton;

class MyRegistry extends Singleton {
    private $store = [];
    public function set($key, $val) { $this->store[$key] = $val; }
    public function get($key, $default = null) { return $this->store[$key] ?? $default; }
}

MyRegistry::getInstance()->set('foo', 'bar');
```

## References
- `src/Components/Assets.php`
- `src/Components/View.php`
- `src/Components/Singleton.php`
- `src/Components/DBUtil.php`
- `src/Components/Sms.php`
- `src/Components/Countries.php`
