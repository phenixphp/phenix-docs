# Views

## Table of Contents

- [Introduction](#introduction)
- [Basic Rendering](#basic-rendering)
- [Passing Data to Views](#passing-data-to-views)
- [Template Syntax](#template-syntax)
  - [Displaying Data](#displaying-data)
  - [Control Structures](#control-structures)
- [Layout Inheritance](#layout-inheritance)
  - [Defining a Layout](#defining-a-layout)
  - [Extending a Layout](#extending-a-layout)
  - [Sections](#sections)
- [Custom Directives](#custom-directives)
- [Including Sub-Views](#including-sub-views)
- [Template Directives](#template-directives)
- [Naming Conventions](#naming-conventions)
- [View Caching](#view-caching)
  - [Compiling Views](#compiling-views)
  - [Clearing Cache](#clearing-cache)
- [Configuration](#configuration)
- [CLI Commands](#cli-commands)

## Introduction

PhenixPHP is a framework designed primarily for creating RESTful APIs, however, it includes a lightweight view rendering system that can be useful in specific situations:

- **Email Templates**: The [Mailing](./mailing.md) module uses the view system to render email content.
- **Single Page Applications (SPAs)**: You might need to serve a simple interface that consumes your API.
- **Landing Pages or Static Pages**: Simple HTML content without complex logic.

> **Important Note**: PhenixPHP's view system is **not designed** for web applications with intensive view usage or for creating traditional multi-page applications. For those cases, consider using frontend-specialized frameworks.

PhenixPHP compiles views into PHP and supports `.php` view files and namespaced package views. Dynamic components are not supported.

> **Migration:** The former `TemplateCompiler`, `TemplateFactory`, `View`, `Layout`, and `EscapedValue` classes have been removed. Use the view facade to compile and render views or register directives, and the `e()` helper to escape strings. The `TemplateEngine` constructor now accepts only an optional `TemplateCache`; its former compiler and factory arguments and `TemplateCache::isCached()` and `put()` methods have been removed.

View rendering is serialized within each PHP process to protect PHP's shared output buffers when fibers suspend. Keep templates focused on presentation and resolve asynchronous data before rendering. A template must not wait for another fiber to render a view: the child cannot render until the parent releases the lock, and cancellation cannot interrupt that wait. Other fibers must not write directly to PHP's global output buffers while a view is suspended.

Compiled views are read through the asynchronous filesystem and evaluated in memory. As a result, PHP's OPcache does not cache their evaluated code, `__FILE__` and `__DIR__` refer to the evaluation context rather than the template, and errors may identify evaluated code instead of the original view. Template code itself still runs in the application process; avoid blocking operations in templates. Custom filesystem drivers must be non-blocking to preserve this behavior.

Custom implementations of `Phenix\Filesystem\Contracts\File` must provide non-blocking `realPath()` and `getStatus()` operations, both accepting an optional cancellation. `getStatus()` must return fresh metadata. The default service obtains file metadata in a worker so that it does not use cached results.

### Cancelling a View

Pass an optional cancellation when creating or rendering a view. Without one, there is no default time limit:

```php
use Amp\TimeoutCancellation;
use Phenix\Facades\View;

$cancellation = new TimeoutCancellation(2.0);
$view = View::view('welcome', ['title' => 'Hello'], $cancellation);
$html = $view->render();
```

You may instead pass a cancellation to `render()` or as the second argument to `View::compile()`. Cancellation is cooperative and is passed to filesystem operations that support it, such as path resolution and metadata retrieval. It does not interrupt waiting for the render lock, template PHP, compilation, or filesystem operations that do not support cancellation. Once an atomic cache move begins, the engine waits for its result before releasing the temporary file.

## Basic Rendering

### Returning Views from Controllers

The most common way to render a view is using the `response()->view()` helper method. This is the **recommended approach** for returning views from your controllers as HTTP responses:

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use Phenix\Http\Controller;
use Phenix\Http\Response;

class WelcomeController extends Controller
{
    public function index(): Response
    {
        return response()->view('welcome');
    }
}
```

The `response()->view()` method automatically:

- Creates an HTTP response with the rendered HTML
- Sets the appropriate `Content-Type` header (`text/html`)
- Returns a `Response` object ready to be sent to the client

### Using the View Facade Directly

For advanced use cases where you need to access the raw HTML output (for example, to generate email content or manipulate the HTML before sending), you can use the `View` facade directly:

```php
use Phenix\Facades\View;

// Get the rendered HTML as a string
$html = View::view('welcome')->render();

// Now you can manipulate the HTML or use it for other purposes
$modifiedHtml = ...;
```

**When to use each approach:**

- **`response()->view()`**: For returning views in controllers (most common)
- **`View::view()->render()`**: When you need the raw HTML string for processing

> **Note**: Internally, `response()->view()` uses the `View` facade to render the view and then wraps the result in an HTTP response object.

Views are stored in the `resources/views` directory by default. For example, a view named `welcome` corresponds to the file `resources/views/welcome.php`.

## Passing Data to Views

You can pass data to views by providing an associative array as the second argument. This works with both approaches:

```php
// In a controller using response()->view()
return response()->view('welcome', [
    'title' => 'Welcome to PhenixPHP',
    'user' => $user,
    'items' => ['Item 1', 'Item 2', 'Item 3']
]);

// Or using the facade directly
$html = View::view('welcome', [
    'title' => 'Welcome to PhenixPHP',
    'user' => $user,
    'items' => ['Item 1', 'Item 2', 'Item 3']
])->render();
```

Inside the view, you can access these variables directly:

```php
<!-- resources/views/welcome.php -->
<h1>{{ $title }}</h1>
<p>Hello, {{ $user->name }}</p>
```

## Template Syntax

### Displaying Data

PhenixPHP provides two ways to display data in views:

**Escaped Output (XSS-safe):**

```php
{{ $variable }}
```

This syntax automatically escapes HTML content, protecting you against XSS attacks. Internally it uses PHP's `e()` function.

**Unescaped Output (Raw HTML):**

```php
{!! $variable !!}
```

Use this syntax only when you fully trust the content, for example, when rendering HTML generated by your application.

```php
<!-- resources/views/post.php -->
<h1>{{ $post->title }}</h1>

<!-- Escaped content for security -->
<p>Author: {{ $post->author }}</p>

<!-- Unescaped HTML (use with caution) -->
<div class="content">
    {!! $post->htmlContent !!}
</div>
```

### Control Structures

PhenixPHP provides convenient directives for common control structures:

**Conditionals:**

```php
@if($user->isAdmin())
    <p>Welcome, administrator</p>
@elseif($user->isModerator())
    <p>Welcome, moderator</p>
@else
    <p>Welcome, user</p>
@endif
```

**Loops:**

```php
@foreach($items as $item)
    <li>{{ $item->name }}</li>
@endforeach
```

**Complete Example:**

```php
<!-- resources/views/users/index.php -->
<h1>User List</h1>

@if(count($users) > 0)
    <ul>
        @foreach($users as $user)
            <li>
                {{ $user->name }} - {{ $user->email }}
                @if($user->isActive())
                    <span class="badge">Active</span>
                @endif
            </li>
        @endforeach
    </ul>
@else
    <p>No registered users.</p>
@endif
```

## Layout Inheritance

The layout system allows you to create a base structure that can be reused by multiple views, avoiding code duplication.

### Defining a Layout

First, create a base layout that defines the general structure of your pages:

```php
<!-- resources/views/layouts/app.php -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>@yield('title') - My Application</title>
    <link rel="stylesheet" href="/css/app.css">
</head>
<body>
    <header>
        <nav>
            <a href="/">Home</a>
            <a href="/about">About</a>
        </nav>
    </header>

    <main>
        @yield('content')
    </main>

    <footer>
        <p>&copy; 2026 My Application</p>
    </footer>

    @yield('scripts')
</body>
</html>
```

The `@yield('name')` directive marks the positions where child views can inject content.

### Extending a Layout

To create a view that extends the layout, use the `@extends` directive:

```php
<!-- resources/views/home.php -->
@extends('layouts.app')

@section('title')
    Home
@endsection

@section('content')
    <h1>Welcome to the home page</h1>
    <p>This is the main content of the page.</p>
@endsection

@section('scripts')
    <script src="/js/home.js"></script>
@endsection
```

You can also pass additional data to the layout:

```php
@extends('layouts.app', ['pageClass' => 'home-page'])

@section('content')
    <!-- content -->
@endsection
```

### Sections

Sections allow you to define content blocks that will be inserted into the parent layout:

```php
<!-- Child view -->
@extends('layouts.app')

@section('title')
    Dashboard
@endsection

@section('content')
    <div class="dashboard">
        <h1>Dashboard</h1>
        @include('partials.widgets')
    </div>
@endsection

@section('sidebar')
    <aside>
        <h3>Side Menu</h3>
        <ul>
            <li>Option 1</li>
            <li>Option 2</li>
        </ul>
    </aside>
@endsection
```

In the parent layout, use `@yield('name')` to render each section:

```php
<!-- Parent layout -->
<div class="container">
    <div class="sidebar">
        @yield('sidebar')
    </div>
    <div class="main">
        @yield('content')
    </div>
</div>
```

## Custom Directives

You can create your own custom directives to extend the template engine's functionality:

```php
use Phenix\Facades\View;

// Register a custom directive
View::directive('can', function (string $action): string {
    return "<?php if({$action} === 'create'): ?>";
});

View::directive('endcan', function (): string {
    return "<?php endif; ?>";
});
```

Then you can use the directive in your views:

```php
@can('create')
    <button>Create new element</button>
@endcan
```

**More Complex Example:**

```php
use Phenix\Facades\View;

// Directive for formatting dates
View::directive('datetime', function (string $expression): string {
    return "<?php echo {$expression}->format('d/m/Y H:i'); ?>";
});
```

Usage in views:

```php
<p>Registration date: @datetime($user->createdAt)</p>
```

For language files, pluralization, fallback locale, and runtime locale switching, see the [Translation guide](/guide/translation).

Custom directives receive the expression as source code and return PHP source. Register them before rendering or running `view:cache`, and clear compiled views when their implementation changes. Custom directive names take precedence over built-in directives.

## Including Sub-Views

The `@include` directive allows you to include other views within a view:

```php
<!-- resources/views/dashboard.php -->
<h1>Dashboard</h1>

@include('partials.alerts')

<div class="content">
    @include('partials.stats', ['stats' => $statistics])
</div>
```

Sub-views have access to all variables from the parent view, in addition to the extra variables you explicitly pass to them:

```php
<!-- resources/views/partials/stats.php -->
<div class="stats-widget">
    <h3>Statistics</h3>
    <p>Total users: {{ $stats['users'] }}</p>
    <p>Total sales: {{ $stats['sales'] }}</p>
</div>
```

## Template Directives

Template directives provide shortcuts for control flow, layouts, reusable views, and HTML attributes. Directives that depend on authentication, authorization, CSRF, or validation are not integrated with Phenix services; register application-specific directives when needed.

### `@if`, `@elseif`, `@else`, and `@endif`

Render a block when its condition is true. Optional `@elseif` and `@else` blocks handle other cases.

```php
@if ($user->isAdmin())
    <p>Administrator</p>
@elseif ($user->isModerator())
    <p>Moderator</p>
@else
    <p>Member</p>
@endif
```

### `@unless` and `@endunless`

Render a block when its condition is false.

```php
@unless ($user->isActive())
    <p>Account inactive.</p>
@endunless
```

### `@isset` and `@endisset`

Render a block when the expression is set and is not `null`.

```php
@isset ($profile)
    <p>{{ $profile->name }}</p>
@endisset
```

### `@empty` and `@endempty`

Render a block when the expression is empty according to PHP's `empty()` rules. The argument-free form of `@empty` has a different purpose inside [`@forelse`](#forelse-empty-and-endforelse).

```php
@empty ($users)
    <p>No users found.</p>
@endempty
```

### `@switch`, `@case`, `@default`, and `@endswitch`

Choose a block based on a value. Use `@break` to prevent execution from falling through to the next case.

```php
@switch ($status)
    @case ('draft')
        <span>Draft</span>
        @break
    @case ('published')
        <span>Published</span>
        @break
    @default
        <span>Unknown</span>
@endswitch
```

### `@for` and `@endfor`

Repeat a block using a PHP `for` expression.

```php
@for ($i = 0; $i < 3; $i++)
    <span>{{ $i }}</span>
@endfor
```

### `@foreach` and `@endforeach`

Iterate over an array or another iterable value.

```php
@foreach ($users as $user)
    <p>{{ $user->name }}</p>
@endforeach
```

### `@forelse`, `@empty`, and `@endforelse`

Render the `@empty` block when an iterable contains no items.

```php
@forelse ($users as $user)
    <p>{{ $user->name }}</p>
@empty
    <p>No users found.</p>
@endforelse
```

### `@while` and `@endwhile`

Repeat a block while its condition is true. Ensure the condition can eventually become false.

```php
@while ($count > 0)
    <span>{{ $count }}</span>
    @php($count--)
@endwhile
```

### `@break`

Exit the current loop or switch. An optional condition makes the exit conditional.

```php
@foreach ($items as $item)
    @break ($item->isLast())
    <p>{{ $item->name }}</p>
@endforeach
```

### `@continue`

Skip to the next loop iteration. An optional condition controls when the skip occurs.

```php
@foreach ($users as $user)
    @continue (! $user->isActive())
    <p>{{ $user->name }}</p>
@endforeach
```

### `@extends`

Select a layout and optionally provide additional data. Define sections in the child view and render them in the layout with `@yield`.

```php
@extends('layouts.app', ['pageClass' => 'dashboard'])
```

See [Layout Inheritance](#layout-inheritance) for a complete example.

### `@section` and `@endsection`

Define content for a layout. A section can be a block or an inline value. Inline values are HTML-escaped by Phenix.

```php
@section('title', $title)

@section('content')
    <h1>Dashboard</h1>
@endsection
```

### `@yield`

Render a section in a layout. An optional second argument supplies a default when the section is absent.

```php
<title>@yield('title', 'My application')</title>
```

### `@show`

Close a section and immediately render its content in a layout.

```php
@section('sidebar')
    <a href="/">Home</a>
@show
```

### `@stop`

Close a section without rendering it immediately, like `@endsection`.

```php
@section('title')
    Dashboard
@stop
```

### `@overwrite`

Close a section and replace any content already registered under the same name.

```php
@section('sidebar')
    <a href="/settings">Settings</a>
@overwrite
```

### `@hasSection`

Render a block when the named section has non-empty content; close it with `@endif`.

```php
@hasSection('sidebar')
    <aside>@yield('sidebar')</aside>
@endif
```

### `@parent`

Insert the parent layout's section content into a child section.

```php
@section('sidebar')
    @parent
    <a href="/settings">Settings</a>
@endsection
```

### `@include`

Render another view, optionally providing additional data. Included views can also access the current view's variables.

```php
@include('partials.alert', ['message' => $message])
```

### `@includeIf`

Render a view only when it exists.

```php
@includeIf('partials.notice')
```

### `@includeWhen`

Render a view only when a condition is true. The referenced view must exist when the condition is true.

```php
@includeWhen($showNotice, 'partials.notice', ['message' => $message])
```

### `@includeFirst`

Render the first existing view in the list. If none exists, no content is rendered.

```php
@includeFirst(['custom.notice', 'partials.notice'], ['message' => $message])
```

### `@each`

Render a partial for each item in an array, assigning each item to the named variable. The partial also receives `key` and the current view's variables. An optional fourth argument names a view to render when the array is empty.

```php
@each('partials.user', $users, 'user', 'partials.no-users')
```

### `@push` and `@endpush`

Add content to a named stack, typically from a child view. Render the stack with `@stack`.

```php
@push('scripts')
    <script src="/app.js"></script>
@endpush
```

### `@prepend` and `@endprepend`

Add content before previously pushed content in a named stack.

```php
@prepend('scripts')
    <script src="/vendor.js"></script>
@endprepend
```

### `@pushOnce` and `@endPushOnce`

Push content once for a named stack during a render.

```php
@pushOnce('scripts')
    <script src="/widget.js"></script>
@endPushOnce
```

### `@stack`

Render content collected in a named stack.

```php
@stack('scripts')
```

### `@checked`

Output the `checked` attribute when the expression is true.

```php
<input type="checkbox" name="active" @checked($active)>
```

### `@selected`

Output the `selected` attribute when the expression is true.

```php
<option value="en" @selected($locale === 'en')>English</option>
```

### `@disabled`

Output the `disabled` attribute when the expression is true.

```php
<button @disabled($locked)>Save</button>
```

### `@readonly`

Output the `readonly` attribute when the expression is true.

```php
<input name="email" value="{{ $email }}" @readonly($locked)>
```

### `@required`

Output the `required` attribute when the expression is true.

```php
<input name="email" @required($emailRequired)>
```

### `@class`

Build a `class` attribute from an array. Numeric entries are always included; string keys are included when their values are truthy. Use trusted class names, since they are emitted as HTML attribute content.

```php
<div @class(['notice', 'notice-error' => $hasError])>...</div>
```

### `@json`

Encode a value as JSON. By default, HTML-sensitive characters are encoded using PHP's JSON hex options. Use this directive for JavaScript data, not as a replacement for escaping arbitrary HTML attributes.

```php
<script>
    const settings = @json($settings);
</script>
```

### `@php` and `@endphp`

Run PHP code in a view. Prefer preparing data before rendering; this directive is useful for small presentation-only operations.

```php
@php
    $label = strtoupper($status);
@endphp

<span>{{ $label }}</span>
```

### `@set`

Assign a value to a template variable. Prefer passing data to the view when possible.

```php
@set($label = 'Active')
<span>{{ $label }}</span>
```

### `@unset`

Unset a template variable.

```php
@unset($label)
```

### `@method`

Generate a hidden `_method` form field for the supplied HTTP method. Whether the server handles method overrides depends on the application's request handling.

```php
@method('PUT')
```

## Naming Conventions

PhenixPHP uses dot notation to reference views, which maps to the directory structure:

| View Name        | File Path                            |
| ---------------- | ------------------------------------ |
| `welcome`        | `resources/views/welcome.php`        |
| `users.index`    | `resources/views/users/index.php`    |
| `users.create`   | `resources/views/users/create.php`   |
| `layouts.app`    | `resources/views/layouts/app.php`    |
| `partials.form`  | `resources/views/partials/form.php`  |
| `emails.welcome` | `resources/views/emails/welcome.php` |

The `.php` extension is automatically added if you don't specify it.

**Name Security:**

The system normalizes and sanitizes view names automatically to prevent directory traversal attacks:

```php
// This is safe
View::view('../../etc/passwd'); // Will be normalized and fail safely
```

## View Caching

PhenixPHP compiles views into pure PHP files and stores them in cache to improve performance. Compiled views are saved in `storage/framework/views/` by default.

Compiled views are reused until their source file changes. The cache contains PHP templates, not rendered HTML. Ensure the compiled directory is writable by the application and deployment command.

### Compiling Views

The `view:cache` command pre-compiles all views in your application, which is useful in production:

```sh
php phenix view:cache
```

This command:

- Clears the existing cache
- Finds all views in `resources/views/`
- Compiles them in parallel using WorkerPool for faster speed
- Stores the compiled versions in cache

**Recommendation**: Run this command after each production deployment to ensure all views are pre-compiled.

### Clearing Cache

If you modify views during development or need to force recompilation, use the `view:clear` command:

```sh
php phenix view:clear
```

This command removes all compiled files from the cache directory.

**During development**: You don't need to manually clear the cache. The system automatically detects when a view has been modified (by comparing timestamps) and recompiles it if necessary.

## Configuration

The views configuration is located in `config/view.php`:

```php
<?php

declare(strict_types=1);

return [
    // Directory where views are located
    'path' => env('VIEW_PATH', static fn () => base_path('resources/views')),

    // Directory where compiled views are stored
    'compiled_path' => env('VIEW_COMPILED_PATH', static fn () => base_path('storage/framework/views')),
];
```

**Available Environment Variables:**

```text
# .env
VIEW_PATH=/custom/path/views
VIEW_COMPILED_PATH=/custom/path/cache
```

## CLI Commands

PhenixPHP provides CLI commands to manage views:

### `view:cache`

Compiles all application views:

```sh
php phenix view:cache
```

**Features:**

- Pre-compiles all views found in `resources/views/`
- Uses parallel processing for faster speed
- Clears existing cache before compiling
- Ideal for production environments

### `view:clear`

Removes all compiled views from cache:

```sh
php phenix view:clear
```

**When to use:**

- After updating the framework
- When experiencing issues with outdated views
- During development if you need to force recompilation

---

## Complete Example

Below is a complete example showing most features of the view system:

**Base Layout:**

```php
<!-- resources/views/layouts/dashboard.php -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>@yield('title') - Dashboard</title>
    <link rel="stylesheet" href="/css/dashboard.css">
</head>
<body class="{{ $pageClass ?? 'default' }}">
    <nav>
        @include('partials.navigation')
    </nav>

    <main>
        @yield('content')
    </main>

    <footer>
        @include('partials.footer')
    </footer>

    @yield('scripts')
</body>
</html>
```

**View that extends the layout:**

```php
<!-- resources/views/users/index.php -->
@extends('layouts.dashboard', ['pageClass' => 'users-page'])

@section('title')
    Users
@endsection

@section('content')
    <h1>User List</h1>

    @if($users->count() > 0)
        <table>
            <thead>
                <tr>
                    <th>Name</th>
                    <th>Email</th>
                    <th>Status</th>
                </tr>
            </thead>
            <tbody>
                @foreach($users as $user)
                    <tr>
                        <td>{{ $user->name }}</td>
                        <td>{{ $user->email }}</td>
                        <td>
                            @if($user->isActive())
                                <span class="badge success">Active</span>
                            @else
                                <span class="badge danger">Inactive</span>
                            @endif
                        </td>
                    </tr>
                @endforeach
            </tbody>
        </table>
    @else
        <p>No users to display.</p>
    @endif
@endsection

@section('scripts')
    <script src="/js/users.js"></script>
@endsection
```

**Included Partial:**

```php
<!-- resources/views/partials/navigation.php -->
<ul class="nav">
    <li><a href="/" class="{{ $currentRoute === 'home' ? 'active' : '' }}">Home</a></li>
    <li><a href="/users" class="{{ $currentRoute === 'users' ? 'active' : '' }}">Users</a></li>
    <li><a href="/settings" class="{{ $currentRoute === 'settings' ? 'active' : '' }}">Settings</a></li>
</ul>
```
