# Introduction
The first way to enable a feature is to enable it globally. Enabling a feature globally means that the feature will be enabled in your whole application without condition neither authentication.
To enable a feature globally, run the following command:

```bash
php artisan feature:enable "my-new-feature"
```

You can also enable it programmatically or using Tinker with the Facade:
```php
Sancherie\Features\Facades\Feature::enable('my-new-feature');
```

Check that the feature has been enabled with the following code:
```php
Sancherie\Features\Facades\Feature::enabled('my-new-feature'); // true
Sancherie\Features\Facades\Feature::isEnabled('my-new-feature'); // true
Sancherie\Features\Facades\Feature::isGloballyEnabled('my-new-feature'); // true
```
