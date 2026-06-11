![alt text](https://marshmallow.dev/cdn/media/logo-red-237x46.png "marshmallow.")

# Nova Input with Type Package

[![Latest Version on Packagist](https://img.shields.io/packagist/v/marshmallow/nova-input-with-type.svg?style=flat-square)](https://packagist.org/packages/marshmallow/nova-input-with-type)
[![Total Downloads](https://img.shields.io/packagist/dt/marshmallow/nova-input-with-type.svg?style=flat-square)](https://packagist.org/packages/marshmallow/nova-input-with-type)
[![Issues](https://img.shields.io/github/issues/marshmallow-packages/nova-input-with-type?style=flat-square)](https://github.com/marshmallow-packages/nova-input-with-type/issues)
[![License](https://img.shields.io/packagist/l/marshmallow/nova-input-with-type?style=flat-square)](https://github.com/marshmallow-packages/nova-input-with-type)

Do you ever just wish you can set an input type for the Nova Field you are creating? You need a field with the time type but there is no package available for this. Wait no more! This extremely simple package lets you set your input type yourself.

<strong>
🚨 Please make sure your browser supports the field types you are using!
</strong>

<img src="resources/readme/preview.png">

## Requirements

- PHP `^7.3` or `^8.0`
- Laravel Nova

## Installation

You can install the package via Composer:

```bash
composer require marshmallow/nova-input-with-type
```

The field is registered automatically through Laravel's package discovery (`Marshmallow\InputWithType\FieldServiceProvider`); no further setup is required.

## Usage

You can just call the `type` method on your new field and nothing extra is needed:

```php
use Marshmallow\InputWithType\InputWithType;

InputWithType::make('Started working at')->type('time'),
```

### Methods

We've also created some alias methods for you if you don't want to use the `type` method. Here are some examples:

### text()

```php
InputWithType::make('My field')->text(),
```

### color()

```php
InputWithType::make('My field')->color(),
```

### date()

```php
InputWithType::make('My field')->date(),
```

### datetimeLocal()

```php
InputWithType::make('My field')->datetimeLocal(),
```

### email()

```php
InputWithType::make('My field')->email(),
```

### hidden()

```php
InputWithType::make('My field')->hidden(),
```

### number()

```php
InputWithType::make('My field')->number(),
```

### password()

```php
InputWithType::make('My field')->password(),
```

### range()

```php
InputWithType::make('My field')
    ->range()
    ->min(0)
    ->max(10)
    ->step(2),
```

### tel()

```php
InputWithType::make('My field')->tel(),
```

### time()

```php
InputWithType::make('My field')->time(),
```

### url()

```php
InputWithType::make('My field')->url(),
```

### week()

```php
InputWithType::make('My field')
    ->week()
    ->min('2018-W18')
    ->max('2018-W26'),
```

### month()

```php
InputWithType::make('My field')
    ->month()
    ->min('2018-03'),
```

### search()

```php
InputWithType::make('My field')->search(),
```

The `min()`, `max()` and `step()` helpers are passed straight through to the rendered input element, so they apply to any type that supports them (such as `number`, `range`, `date`, `week` and `month`).

## Security

If you discover any security related issues, please email stef@marshmallow.dev instead of using the issue tracker.

## Credits

-   [Stef van Esch](https://github.com/stefvanesch)
-   [All Contributors](https://github.com/marshmallow-packages/nova-input-with-type/contributors)

## License

The MIT License (MIT).
