# Translations

> For general translation usage, refer to the official [Laravel docs](https://laravel.com/docs/11.x/localization). Remember to check the app's Arbory/Laravel version and switch accordingly.

## File paths

Typically, translation strings are stored in files within the lang directory. Within this directory, there should be a subdirectory for each language supported by your application.

```resources/lang/{locale}/{filename}.php```

## Creating and updating translations
After creating translation files or updating strings in translation files, translations must be refreshed.
To do this, execute ```php artisan translator:flush && php artisan translator:load``` in the terminal.

## i18n fields
TODO
* translations model
* translations table
* translatable attributes
* admin field
* usage