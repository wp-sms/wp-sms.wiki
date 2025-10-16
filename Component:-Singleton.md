A tiny, framework-style helper for creating shared instances. Use it when a class should have a single, globally accessible instance.

- **Namespace**: `WP_SMS\Components\Singleton`
- **File**: `src/Components/Singleton.php`

#### Introduction
`Singleton` provides a consistent pattern to access one instance of a class across the plugin. Extend it, keep your constructor non-public, and retrieve the instance via `YourClass::getInstance()`.

#### Define a class extending Singleton
```php
use WP_SMS\Components\Singleton;

class MyClass extends Singleton
{
    public function doSomething(): void
    {
        // Your logic here
        error_log('Doing something!');
    }
}
```

#### Use the Singleton instance
```php
$instance1 = MyClass::getInstance();
$instance1->doSomething(); // logs: Doing something!

$instance2 = MyClass::getInstance();

// Both instances are the same
var_dump($instance1 === $instance2); // bool(true)
```

#### How it works
- The base `Singleton` keeps a static map of class name → instance.
- Calling `getInstance()` will construct and cache an instance the first time, then return the same instance thereafter.
- `__construct` and `__clone` are protected in the base to discourage direct instantiation or cloning.

```php
namespace WP_SMS\Components;

class Singleton
{
    private static $instances = [];

    protected function __construct() {}
    protected function __clone() {}

    public static function getInstance()
    {
        $class = static::class;
        if (!isset(self::$instances[$class])) {
            self::$instances[$class] = new static();
        }
        return self::$instances[$class];
    }
}
```

#### When to use
- Configuration registries and service managers
- Caches and shared data providers
- Facilities that should be global within the plugin lifecycle (e.g., notice manager)

#### When to avoid
- Short-lived or request-scoped objects
- Code that benefits from dependency injection for testability
- Anything requiring multiple concurrent instances with different states

#### Testing tips
- Prefer resetting global/singleton state between tests to avoid leakage.
- If possible, design APIs to accept collaborators via setters or methods so you can mock dependencies without replacing the singleton itself.

#### Common pitfalls
- Overusing singletons can hide coupling and make testing harder.
- Storing request/user-specific state in singletons can cause cross-request leakage in unusual environments; keep state ephemeral when possible.

#### Examples in the codebase
- `src/Components/Countries.php` extends `Singleton` to provide a single page controller instance across admin flows.

#### Related
- [Components](https://github.com/wp-sms/wp-sms/wiki/Components) – broader components overview
- [Component: Assets](https://github.com/wp-sms/wp-sms/wiki/Component:-Assets) – asset management helper
- [Component: View](https://github.com/wp-sms/wp-sms/wiki/Component:-View) – template rendering and admin view abstractions
