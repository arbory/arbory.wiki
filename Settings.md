## Registration
Settings are registered in `config/settings.php` file.
```php
return [
    'key' => 'value'
]
```

also it is possible to define nested settings, but in this case only outer leaves will have values.
```php
return [
    'my_letter' => [
        'to' => 'a friend',
        'subject' => 'Hello!'
    ]
]
```

### Usage
```php
Settings::has('my_letter.to'); // true
Settings::get('my_letter.to'); // "a friend"
```

### Defining a specific field type
By default all settings will be editable as text values, but it is possible to define specific field type
```php
return [
    'my_setting_key' => [
        'value' => 'My setting value',
        'type' => Arbory\Base\Admin\Form\Fields\CompactRichtext::class
    ],
]
```

### File settings

```php
return [
    'my_setting_file' => [
        'value' => null,
        'type' => Arbory\Base\Admin\Form\Fields\ArboryFile::class
    ],
    'my_setting_image' => [
        'value' => null,
        'type' => Arbory\Base\Admin\Form\Fields\ArboryImage::class
    ],
]
```

### Translatable settings

```php
return [
    'hello' => [
        'type' => Arbory\Base\Admin\Form\Fields\Translatable::class,
        'value' => [
            'type' => Arbory\Base\Admin\Form\Fields\CompactRichtext::class,
            'value' => [
                'en' => 'Hello',
                'lv' => 'Sveiks'
            ]
        ]
    ],
]
```