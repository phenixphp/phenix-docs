# Package development

Phenix packages are regular Composer libraries. Composer loads their PHP classes through PSR-4, while Phenix discovers their service providers from Composer metadata.

Package discovery requires a framework version that includes this feature; it is not available in the skeleton's currently locked `0.10.1` version. The version constraint in the example below is illustrative until that feature is released.

## Package structure

```text
phenix-blog/
├── composer.json
├── config/blog.php
├── database/migrations/
├── lang/
├── resources/views/
├── routes/api.php
└── src/BlogServiceProvider.php
```

The package's `composer.json` declares its provider under `extra.phenix`:

```json
{
  "name": "acme/phenix-blog",
  "type": "library",
  "require": {
    "php": "^8.2",
    "phenixphp/framework": "^0.11"
  },
  "autoload": {
    "psr-4": {
      "Acme\\Blog\\": "src/"
    }
  },
  "extra": {
    "phenix": {
      "providers": [
        "Acme\\Blog\\BlogServiceProvider"
      ]
    }
  }
}
```

Phenix stores the generated manifest at `storage/framework/cache/packages.php`. At startup it automatically rebuilds the manifest when Composer package metadata or discovery exclusions change, even when Composer scripts are disabled. The cache directory must be writable when the manifest is rebuilt.

## Package service provider

Package providers extend the standard Phenix service provider. Resource-loading methods belong in `boot()`, because Phenix keeps service bindings in `register()` lazy.

```php
<?php

declare(strict_types=1);

namespace Acme\Blog;

use Phenix\Providers\ServiceProvider;

class BlogServiceProvider extends ServiceProvider
{
    public function provides(string $id): bool
    {
        $this->provided = [BlogManager::class];

        return $this->isProvided($id);
    }

    public function register(): void
    {
        $this->bind(BlogManager::class)->setShared(true);
    }

    public function boot(): void
    {
        $this->mergeConfigFrom(__DIR__ . '/../config/blog.php', 'blog');
        $this->loadRoutesFrom(__DIR__ . '/../routes/api.php');
        $this->loadMigrationsFrom(__DIR__ . '/../database/migrations');
        $this->loadViewsFrom(__DIR__ . '/../resources/views', 'blog');
        $this->loadTranslationsFrom(__DIR__ . '/../lang', 'blog');

        $this->publishes([
            __DIR__ . '/../config/blog.php' => base_path('config/blog.php'),
        ], 'blog-config');

        $this->publishesMigrations([
            __DIR__ . '/../database/migrations' => base_path('database/migrations'),
        ], 'blog-migrations');

        $this->commands(BlogCommand::class);
    }
}
```

Application configuration overrides the package defaults merged by `mergeConfigFrom()`.

## Views and translations

Package views and translations use their registered namespace:

```php
response()->view('blog::posts.index');
trans('blog::messages.created');
```

After upgrading, run `php phenix view:clear` to remove old compiled view files.

Applications can override them under:

```text
resources/views/vendor/blog/
lang/vendor/blog/
```

## Publishing resources

Publish resources by provider, tag, or all at once:

```bash
php phenix vendor:publish --tag=blog-config
php phenix vendor:publish --provider="Acme\Blog\BlogServiceProvider"
php phenix vendor:publish --all
php phenix vendor:publish --all --force
```

Existing files are preserved unless `--force` is supplied.

When a provider registers a migration with `loadMigrationsFrom()` and publishes the same file with `publishesMigrations()`, Phenix uses the published copy when it exists in a configured migration directory and retains the original filename. Publication preserves the original timestamp, so a migration already executed from the package is not executed again. Repeated publication skips the existing copy; `--force` replaces it. Conflicting migration names or versions are reported by Phinx.

## Controlling discovery

An application can disable selected packages in its root `composer.json`:

```json
{
  "extra": {
    "phenix": {
      "dont-discover": ["acme/phenix-blog"]
    }
  }
}
```

Use `"dont-discover": ["*"]` to disable all automatic discovery. Packages can still be registered manually in `config/app.php`.

To rebuild the manifest explicitly:

```bash
php phenix package:discover
```

## Local package development

Use a Composer path repository in the application:

```json
{
  "repositories": [
    {
      "type": "path",
      "url": "../phenix-blog",
      "options": { "symlink": true }
    }
  ]
}
```

Then install it normally with `composer require acme/phenix-blog:@dev`.
