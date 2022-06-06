## Introduction
It's possible to enable a feature programmatically. It means that feature check will be decided in-code rather than through DB.

> A programmatic feature activation is checked upon each call. There is no caching

## Enable a feature
To programmatically enable a feature, write the following in your during the boot of your application (e.g: in your `AppServiceProvider` class)

```php
use Illuminate\Support\ServiceProvider;
use Sancherie\Feature\Facades\Feature;

class AppServiceProvider extends ServiceProvider
{
    public function boot()
    {
        Feature::declare('my-new-feature'); // my-new-feature is enabled
    }
}
```

You can also pass a boolean as a second argument to conditionally enable a feature:
```php
use Illuminate\Support\Facades\App;
use Illuminate\Support\ServiceProvider;
use Sancherie\Feature\Facades\Feature;

class AppServiceProvider extends ServiceProvider
{
    public function boot()
    {
        Feature::declare('my-disabled-feature', false); // my-disabled-feature is disabled

        Feature::declare('my-new-feature', App::environment('local')); // my-new-feature is enabled on local environment
    }
}
```

## Declare a feature with a callback condition
For more advanced usage, you can declare a programmatic feature with a callback as a second argument. By this way, the feature check becomes lazy.
```php
use Illuminate\Support\ServiceProvider;
use Sancherie\Feature\Facades\Feature;

class AppServiceProvider extends ServiceProvider
{
    public function boot()
    {
        Feature::declare('my-new-feature'); // my-new-feature is enabled
    }
}
```

You can also pass a boolean as a second argument to conditionally enable a feature:
```php
use Illuminate\Support\Facades\Request;
use Illuminate\Support\ServiceProvider;
use Sancherie\Feature\Facades\Feature;

class AppServiceProvider extends ServiceProvider
{
    public function boot()
    {
        // my-private-feature will be enabled only for the given request IP
        Feature::declare('my-private-feature', function () { 
            return Request::ip() === '192.168.45.45;'
        }); 
    }
}
```

An instance of `Sancherie\Feature\Contracts\Featurable` can be passed as a first callback argument to conditionally enable a feature using featurable subjects:

> To read more about featurable subjects, go [here](https://github.com/sancherie/laravel-feature-flags/wiki/Directly-assigned-features#featurable-implementation).
```php
use Illuminate\Support\ServiceProvider;
use Sancherie\Feature\Facades\Feature;

class AppServiceProvider extends ServiceProvider
{
    public function boot()
    {
        // my-internal-feature will be enabled only if the user email finishes by the given domain name.
        Feature::declare('my-internal-feature', function (User $user) {
            return str_ends_with($user->email, '@my-company.com');
        }); 
    }
}
```

> Warning: the first callback argument MUST implement the `Sancherie\Feature\Contracts\Featurable` interface in order to be called.
