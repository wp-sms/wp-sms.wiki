The View component provides a simple API for loading PHP templates and passing data to them.

- **Namespace**: `WP_SMS\Components\View`
- **File**: `src/Components/View.php`
- **Templates directory**: `views/` (use paths relative to this directory, without `.php`)

#### Introduction
Use `View::load()` to render one or more template files. Pass an associative array to expose data inside the template. Optionally, return the rendered output as a string.

## Load a single view
```php
use WP_SMS\Components\View;

View::load('admin/dashboard', [
    'user_count' => $user_count,
    'page_views' => $page_views,
]);
```

- Renders `views/admin/dashboard.php` and exposes `$user_count` and `$page_views` in the template scope.

## Load multiple views
```php
use WP_SMS\Components\View;

View::load(['header', 'content', 'footer'], [
    'title'   => 'Dashboard',
    'content' => $dashboard_content,
]);
```

- Renders `views/header.php`, `views/content.php`, and `views/footer.php` in order, sharing the same data array for each include.

## Load a view and return the content
```php
use WP_SMS\Components\View;

$email_content = View::load('emails/weekly-report', [
    'stats' => $weekly_stats,
], true);

// $email_content now contains the rendered HTML
```

- When the third parameter is `true`, `View::load()` buffers and returns the rendered output instead of including it directly.

## Behavior and conventions
- **Path resolution**: The path you pass is relative to `views/` and should omit the `.php` extension.
- **Data extraction**: Keys of the `$args` array become variables inside your template via `extract($args)`.
- **Multiple views**: You can pass an array of view paths; each will be included in sequence with the same `$args`.
- **Errors**: Missing view files throw an internal exception and are logged via `\WP_SMS::log(...)`.

## Example templates
```php
// views/admin/dashboard.php
<h1>Dashboard</h1>
<p>Users: <?php echo (int) $user_count; ?></p>
<p>Page Views: <?php echo (int) $page_views; ?></p>
```

```php
// views/emails/weekly-report.php
<h2>Weekly Report</h2>
<ul>
  <?php foreach ($stats as $label => $value): ?>
    <li><?php echo esc_html($label); ?>: <?php echo esc_html($value); ?></li>
  <?php endforeach; ?>
</ul>
```

## Related
- [Components](https://github.com/wp-sms/wp-sms/wiki/Components) – components overview
- [Component: Assets](https://github.com/wp-sms/wp-sms/wiki/Component:-Assets) – asset management helper
- `src/Abstracts/{BaseView, BaseTabView, MultiViewPage}.php` – admin view abstractions
