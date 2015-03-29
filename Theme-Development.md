# Theme Development

## Prerequisite
Listed below are a few Laravel 5.0 resources that you should familiarise yourself with prior to developing your themes.

* [Service Providers](http://laravel.com/docs/5.0/providers)
* [Blade Templates](http://laravel.com/docs/5.0/templates)
* [Localisation](http://laravel.com/docs/5.0/localization)


## Guidelines
None of these guidelines are required per say, but are highly encouraged to maintain a good code base!

### Naming Conventions
There are plenty of naming conventions out there, e.g. Pascal Casing or Camel Casing. Most of these may cause unexpected autoloading issues because Windows isn't case sensitive, and Linux is. For developers, this is generally not a problem, but we cannot assume that all end users know this.

We therefore recommend an all lower case name, with hyphens as a substitute for spaces (`this-is-perfect`, `this ISNT` and  `NeitherIsThis`).

### Coding Standards
As pandaac is built upon Laravel 5.0, we follow their coding standards and highly recommend you to do so as well. Keeping a uniform coding style across all packages and themes helps a lot with readability, maintainability and may encourage more people to contribute to the well-being of your theme/package.

[Read the Laravel 5.0 guidelines here](http://laravel.com/docs/5.0/contributions#coding-style)


## Structure
This a very basic example of how a theme should be structured.

	/themes
		/custom-theme
			/assets
			/lang
				/en
			/packages
			/views

### Service Provider
Every theme needs its very own service provider, and with it, a unique namespace. This file *must* be in the root of your theme folder, and with the predefined name of **ServiceProvider.php**.

```php
<?php namespace Chris\CustomTheme;
	
use pandaac\Core\Contracts\Theme;

class ServiceProvider implements Theme {
		
	/**
	 * Register any application services.
	 *
	 * @return void
	 */
	public function register()
	{
		//
	}
		
}
```

### Assets
There is no right or wrong way to organise your assets. A common way of doing it however, would be to have your different resources in their own respective folders, as such:

	/assets
		/css
			app.css
		/img
			background.jpg
			logo.jpg
		/js
			app.js
		/less
			app.less

Whichever way you decide to organise your assets, you need to make sure to specify the appropriate asset paths in your Service Provider's `register` method.

```php
$this->publishes([
	__DIR__.'/assets/css' => public_path('my-theme/css'),
	__DIR__.'/assets/img' => public_path('my-theme/img'),
	__DIR__.'/assets/js'  => public_path('my-theme/js'),
]);
```

### Localisation
A namespace of `theme` is automatically assigned to the active theme (and since you can only have one theme active at a time, it will never reference any other theme than the one you're working with).

##### Example

```php
<?php // File path: /themes/my-theme/lang/en/app.php
	
return [

	'title'       => 'Hello, World',
	'description' => '<p>Lorem ipsum dolor sit amet...</p>',
	'welcome'     => 'Welcome, <strong>:name</strong>!',
	
];
```

##### Usage
As the `title` translation in `en/app.php` does not contain any HTML, we may access its content by using `{{ trans('theme::app.title') }}` and it would output `Hello, World` as expected.

If we were to do the same for the description however, we would get an unexpected result. The paragraph tags would be escaped rather than be converted into actual HTML paragraphs.

In order to bypass this security measure, you must use the `{!! !!}` control structure instead, `{!! trans('theme::app.description') !}}`. Please keep in mind though — whenever you do this, any user defined variables that are passed through may cause security concerns.

```php
// This is insecure.
{!! trans('theme::app.welcome', ['name' => $username]) !!}
	
// This is secure (note the e() function).
{!! trans('theme::app.welcome', ['name' => e($username)]) !!}
```

### Views
You'll want to create an `app.blade.php` file inside of your views folder. This is assumed as your layout file throughout the application. As with the translations, a namespace of `theme`is automatically assigned to the active theme.

Use the `@yield('content')` control structure to reveal the contents of any sub page that extends the layout file.

##### Example
```html
<!-- File path: /themes/my-theme/views/app.blade.php -->
	
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="utf-8">
	<title>My Theme</title>
		
	<link href="{{ asset('my-theme/css/app.css') }}" rel="stylesheet" media="all">
</head>
<body>
	
	<header>
		<img src="{{ asset('my-theme/img/logo.jpg') }}" alt="My Theme">
	</header>
		
	@yield('content')
		
	<footer>
		@include('theme::footer')
	</footer>
		
	<script src="{{ asset('my-theme/js/app.js') }}"></script>
	
</body>
</html>
```

## Package Overriding
Most themes will contain only a single view file, and this would be the `app.blade.php` layout file. Instead, themes rely on the views provided by the included packages. Luckily, there is an easy way to override these default package views and design them just the way you want!

### The Publisher
The publisher is an Artisan command that allows you to publish the views and/or translations from a specific, or all available pandaac packages for easy modification.

The blueprints of this command look like this,

	php artisan pandaac:publish [--all] [--translations] [--views] [--theme[="..."]] [--force] [package]

Say for example that you would like to override all of the view files of all available packages, you could run something like,

	php artisan pandaac:publish --all --views

Or if you would like to only override all of the translations instead, you'd run

	php artisan pandaac:publish --all --translations
	
Or if you want to override both views and translations, but only for a specific package

	php artisan pandaac:publish pandaac/account
	
I'm sure you can see the flexibility of the publisher. Once something has been published it will appear inside of your themes `/packages` folder, e.g. `/packages/pandaac/account`. You may then edit these files exactly as you see fit.

##### Force publishing
Beware that this will get rid of ***any*** modifications you have made, but by adding the `--force` option to the publisher command, you can completely re-publish the files.

##### A package modified some of its view/translation files, what to do?
You'll have to manually add these changes to your own files.

##### A package added some new view/translation files, what to do?
By running the publisher command again, you can publish the missing files without touching your existing, modified files.