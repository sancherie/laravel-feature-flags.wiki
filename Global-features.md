# Introduction
The first way to enable a feature is to enable it globally. Enabling a feature globally means that the feature will be enabled in your whole application without condition neither authentication. There are two ways for enabling a global feature:

- Using an artisan command:
```bash
php artisan feature:enable "my-new-feature"
```

- Using the facade:
```php
use Sancherie\Features\Facades\Feature;

Feature::enabled('my-new-feature');
```

Then, you can check that the feature has been enabled with the following code:
```php
use Sancherie\Features\Facades\Feature;

if (Feature::enable('my-new-feature')) {
    // do something
}
```
