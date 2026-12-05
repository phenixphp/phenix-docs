# Installation

## Table of Contents

- [Requirements](#requirements)
- [Composer installation](#composer-installation)
- [Send request](#send-request)

## Requirements

- PHP 8.2 or later in the PHP 8 series (CLI)
- `ext-pcntl`
- `ext-sockets`
- `ext-sqlite3`

For new installations, use a [supported PHP release](https://www.php.net/supported-versions.php), such as PHP 8.5. Run `php -v` to check your CLI version and `php -m` to verify that `pcntl`, `sockets`, and `sqlite3` are enabled. Enable any missing extensions before running Composer.

## Composer installation

You must have [Composer](https://getcomposer.org/) installed on your computer. To create your first Phenix project, you can run Composer's **create-project** command.

```
composer create-project phenixphp/phenix phenix
```

After the project has been created, start Phenix's server with the following command:

```
php public/index.php
```

## Send request

Using CURL, you can send a test request:

```
curl http://127.0.0.1:1337
```

The server responds with a default greeting:

```
Hello, world!
```