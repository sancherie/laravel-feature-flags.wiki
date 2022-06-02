# Introduction
The first way to enable a feature is to enable it globally. Enabling a feature globally means that the feature will be enabled in your whole application without condition neither authentication. 

## Enabling a global feature
There are two ways for enabling a global feature:

- using an artisan command:
```bash
php artisan feature:enable --feature my-new-feature
```

- using the facade:
```php
use Sancherie\Features\Facades\Feature;

Feature::enable('my-new-feature');
```

Then, you can check that the feature has been enabled with the following code:
```php
use Sancherie\Features\Facades\Feature;

if (Feature::enabled('my-new-feature')) {
    // do something
}

## Disabling a global feature
If you want to disable a global feature, you can do it:

- using an artisan command:
```bash
php artisan disable --feature my-new-feature
```

- using the facade:
```php
use Sancherie\Features\Facades\Feature;

Feature::disable('my-new-feature');
```

```
