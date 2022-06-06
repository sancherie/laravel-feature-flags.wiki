## Introduction
It is possible to enable a feature specifically for one subject (ex: a user). It means that a link will be created between a subject and a feature and only linked subjects will have the feature enabled.

> A directly assigned feature is persisted into database through the `model_has_feature` table.

## Featurable implementation
Before assigning a feature, the subject must implement the `Sancherie\Feature\Contracts\Featurable` interface. 

For Eloquent models, the helper trait `Sancherie\Feature\Helpers\WithFeatures` easily implement that interface for you. It creates a polymorphic pivot relation between the `Feature` model and the model subject:

```php
use \Illuminate\Database\Eloquent\Model;
use \Sancherie\Feature\Contracts\Featurable;
use \Sancherie\Feature\Helpers\WithFeatures;

class User extends Model implements Featurable
{
    use WithFeatures;
}
```

## Assigning a feature
Once you have a implemented the interface into the subject, there are several ways of assigning a feature.

- Using an Artisan command
```bash
php artisan feature:enable --feature=my-new-feature --model=User --id=342f5a57-a163-4c8d-9747-1a8b375194ad
```

- Using the subject implementation
```php
use App\Models\User;

$user = User::find('342f5a57-a163-4c8d-9747-1a8b375194ad');

$user->giveFeature('my-new-feature');
```

- Using the facade:
```php
use App\Models\User;
use Sancherie\Features\Facades\Feature;

$user = User::find('342f5a57-a163-4c8d-9747-1a8b375194ad');

Feature::enable('my-new-feature', $user);
```

Finally, check that the feature is correctly enabled:
```php
use App\Models\User;
use Sancherie\Features\Facades\Feature;

$user = User::find('342f5a57-a163-4c8d-9747-1a8b375194ad');

if (Feature::enabled('my-new-feature', $user)) {
    // do something
}
```

> The `$user` parameter is mandatory here to check that the feature is directly assigned.

## Deassign a feature
You are free to deassign a specific feature in several ways.

- Using an Artisan command
```bash
php artisan feature:disable --feature=my-new-feature --model=User --id=342f5a57-a163-4c8d-9747-1a8b375194ad
```

- Using the subject implementation
```php
use App\Models\User;

$user = User::find('342f5a57-a163-4c8d-9747-1a8b375194ad');

$user->revokeFeature('my-new-feature');
```

- Using the facade:
```php
use App\Models\User;
use Sancherie\Features\Facades\Feature;

$user = User::find('342f5a57-a163-4c8d-9747-1a8b375194ad');

Feature::disable('my-new-feature', $user);
```
