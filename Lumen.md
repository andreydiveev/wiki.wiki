### IDE-helper

Require package:

    composer require --dev barryvdh/laravel-ide-helper

Register ServiceProvider in `bootstrap/app.php`:

    $app->register(Barryvdh\LaravelIdeHelper\IdeHelperServiceProvider::class);

Generage helper data:

    ./artisan ide-helper:generate
    ./artisan ide-helper:meta
    ./artisan ide-helper:models

