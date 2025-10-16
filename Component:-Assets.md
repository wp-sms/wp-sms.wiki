### Assets

The Assets component provides a clean API for registering and enqueuing JavaScript and CSS.

- **Namespace**: `WP_SMS\Components\Assets`
- **Source files**: `assets/src/scripts`
- **Built files**: `assets/js/[name].min.js`, `assets/css/*.css`

#### Introduction
Use the Assets API to load scripts and styles with consistent handles and automatic versioning. You can also localise data for your scripts.

#### Enqueueing Scripts
```php
use WP_SMS\Components\Assets;

Assets::script(
    'admin-dashboard',                 // handle (becomes wp-sms-admin-dashboard)
    'assets/js/admin.min.js',          // source URL (relative to plugin)
    ['jquery'],                        // dependencies
    [ 'ajaxurl' => admin_url('admin-ajax.php') ], // localized data
    true                               // in footer
);
```

#### Registering Scripts
```php
use WP_SMS\Components\Assets;

Assets::registerScript(
    'chart-js',                        // handle
    'assets/src/scripts/chart.min.js', // source URL
    [],                                // dependencies
    '3.7.1',                           // version
    true                               // in footer
);
```

#### Enqueueing Styles
```php
use WP_SMS\Components\Assets;

Assets::style(
    'admin-styles',                    // handle (becomes wp-sms-admin-styles)
    'assets/css/admin.css',            // source URL (relative to plugin)
    [],                                // dependencies
    'all'                              // media
);
```

#### Behaviour and Conventions
- **Handles**: Automatically prefixed to `wp-sms-{handle}`.
- **Localization object**: Exposed as `WP_Sms_{HandleInCamel}_Object`.
- **Versioning**: Defaults to `WP_SMS_VERSION`, ensuring proper cache-busting.
- **URLs**: Paths are resolved via the plugin helper, so provide paths relative to the plugin root (e.g., `assets/js/...`).

#### When To Use Register vs Enqueue
- **Register** a script when you need to declare it early and enqueue it later based on conditions.
- **Enqueue** a script or style when you want it included immediately on the current request.

#### Example: Localise REST configuration
```php
use WP_SMS\Components\Assets;

Assets::script('settings', 'assets/js/admin.min.js', ['jquery'], [
    'rest' => [
        'base' => get_rest_url(null, 'wp-sms/v1'),
        'nonce' => wp_create_nonce('wp_rest'),
    ],
], true);
```

#### Related
- See [Components](https://github.com/wp-sms/wp-sms/wiki/Components) for the broader Components overview.
- Frontend and admin hooks also enqueue assets in `includes/class-front.php` and `includes/admin/class-wpsms-admin.php`.
