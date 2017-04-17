First, pull in the package through Composer.

```shell
composer require cybercog/laravel-eloquent-flag
```

And then include the service provider within `app/config/app.php`.

*// Service provider not using yet. This step not mandatory. Will be used to boot console commands in future.*

```php
'providers' => [
    Cog\Flag\Providers\FlagServiceProvider::class,
];
```
