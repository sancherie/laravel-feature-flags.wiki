## Introduction
The first way to enable a feature is to enable it globally. Enabling a feature globally means that the feature will be enabled in your whole application without condition neither authentication.

> A global feature activation is persisted into database through the `features` table.

## Enabling a global feature
There are two ways for enabling a global feature.

- Using an Artisan command:
```bash
php artisan feature:enable --feature my-new-feature
```

- Using the facade:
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
```

## Disabling a global feature
If you want to disable a global feature, there are also two ways.

- Using an Artisan command:
```bash
php artisan disable --feature my-new-feature
```

- Using the facade:
```php
use Sancherie\Features\Facades\Feature;

Feature::disable('my-new-feature');
```
