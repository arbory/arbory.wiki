# Config
The ```config/arbory.php``` file contains configurable options of Arbory.

#### Title
This config option sets page title for admin panel pages.

#### Uri
This config option sets admin uri. Default value is set to ```/admin```.

#### Locales
This config option provides ability to register translatable locales for front-end and admin panel. 
Make sure all relevant app's locales are defined here.

#### Menu
This config option provides ability to arrange admin menu. 
Every admin module's controller needs to be registered here in order to be loaded into the admin menu.

Example of basic menu item registration:

```php
...

'menu' => [
    App\Http\Controllers\Admin\NodesController::class,
];

...
```

You can also group controllers into a submenu:

```php
...

'menu' => [
    'Products' => [
        App\Http\Controllers\Admin\ProductController::class,
        App\Http\Controllers\Admin\CategoryController::class,
        App\Http\Controllers\Admin\DiagramController::class,
        App\Http\Controllers\Admin\ProductElementController::class,
        App\Http\Controllers\Admin\PropertiesController::class, 
    ],
];

...
```

Or give a single controller a different menu item name:
```php
...

'menu' => [
    'Product catalog' => App\Http\Controllers\Admin\ProductController::class,
];

...
```

#### Glide (Image presets)

> **Important:** Glide presets have been moved to Arbory config starting from Arbory version 2.0.
For older versions, Glide presets are stored in Laravel Glide config.

Config option ```glide.output_disk_name``` sets the filesystem disk where modified images are stored.  

Config option ```glide.modifiable_image_extensions``` sets what kind of image types are accepted by the image modification service.

Config option ```glide.presets``` is where Glide image presets are defined.

Example of defining a glide image preset:

```php
'glide' => [
    'output_disk_name' => 'images_cache',
    'modifiable_image_extensions' => ['jpeg', 'jpg', 'png', 'webp', 'JPG'],
    'presets' => [
        'thumbnail_small' => [
            'h' => 64,
            'w' => 64,
            'q' => 40,
            'fm' => 'jpg',
            'fit' => 'crop',
        ],
    ]
],
```

#### Pagination
Config option ```pagination.items_per_page``` sets items per page for all admin resources.

#### Fields
This config option contains Arbory field configuration options by field types.

By default, there are 2 field types with configurable options - ```mapCoordinates``` and ```icon```.

##### Map coordinates

Config option ```fields.map_coordinates.zoom``` sets default map zoom.

Config option ```fields.map_coordinates.coordinates.lat```, ```fields.map_coordinates.coordinates.lng```  sets default location.

##### Icon
Config option ```fields.sprite_icon.path``` sets path to icon spritesheet.

#### Field types
This config option contains all Arbory field types, which are registered into the field type registry.
Fields which are registered here, will be directly callable from the ```Form\FieldSet $fields``` object in ```form()``` 
method by the key they are defined. 

An example to illustrate this, from default Arbory config:
```php
  'field_types' => [
        'text' => Arbory\Base\Admin\Form\Fields\Text::class,
```

later translates into this, when building admin forms:

```php
public function form(Form $form): Form
{
    $form->setFields(function (Form\FieldSet $fields) {
        $fields->text('title');
    }
}
```

This config option provides ability to make global field overrides and register new types of fields
to later be used via field type registry.

#### Default field style
This config option sets default field style for Arbory fields. Default value is set to ```normal```.

#### Auth
These config options provides ability to configure access to the admin panel.

Config option ```auth.ip.allowed``` sets IP addresses which are whitelisted for admin panel access, in cases when
```arbory.admin_has_allowed_ip``` middleware is enabled. If this array of allowed ip addresses is empty, then ```arbory.admin_has_allowed_ip``` 
is automatically bypassed.

Config option ```auth.throttling``` sets options for admin form throttling on a global, ip and admin user scope.

#### Preview
This config option provides ability to configure page preview.

Config option ```preview.enabled``` enables page preview. Default value set to true.

Config option ```preview.slug_salt``` sets slug salt for preview links. Default value set to ```env('APP_KEY')```.

#### Laravel File Manager
This config option provides ability to configure Laravel File Manager options for admin panel.

Config option ```lfm.register_routes``` determines whether to register Laravel File Manager Arbory routes.

Config option ```lfm.prefix``` sets Laravel File Manager Arbory route prefix.

Config option ```lfm.middleware``` sets middleware for Laravel File Manager Arbory routes.

#### Services
This config option stores relevant third party service configurations. 

By default, there is 1 third party service configuration included.

##### Google
Config option ```services.google.maps_api_key``` stores Google Maps API key necessary for ```mapsCoordinates``` Arbory field.

#### Search
Config option for global search. 

Config option ```search.enabled``` determines whether global search is enabled.

Config option ```search.min_length``` sets minimum search keyword length.

Config option ```search.results_count_per_module``` sets how meny results show per admin module.

Config option ```search.result_title_length``` sets title length for display in results.


# Routes

## Arbory page routes
Arbory page routes are registered in ```routes/pages.php```.

```php
Page::register(LanguagePage::class)
    ->routes(function () {
        Route::get('/', LanguagePageController::class . '@index')->name('index');
    });
```

## Admin routes
By default, Arbory admin resources will have all necessary CRUD routes defined. All you have to do is register the module in ```routes/admin.php```.

```php
<?php

Admin::modules()->register(\App\Http\Controllers\Admin\NodesController::class);
```
### Custom routes 
Custom routes can be defined by passing a route callback to module's register method.

```php
<?php

use App\Http\Controllers\Admin\ProductController;

Admin::modules()->register(ProductController::class,
    function (\Illuminate\Routing\Router $router) {
        $router->get('{product}/copy', [ProductController::class, 'copy'])
            ->name('copy');
    }
);
```

## URL generation

### Front
It is possible to generate URLs via any Arbory node model using ```getUrl()``` method.

#### Generating URLs in current controller

Current node's page urls can be generated in the page controller using the ```Node $node``` parameter.

For example, in ```app\Http\Controllers\Front\BlogPageController.php```:

```php
public function index(Node $node)
{
    return view('controllers.blog.index', [
        'articleLink' => $node->getUrl('article', ['slug' => Article::first()->slug]), 
    ]);
}
```

#### Generating URLs via NodeUrl

The ```NodeUrl::class``` ```get()``` method will always query for requested node under current language node.
If no results are found, it will provide a fallback to the language node.

Generating URLs like this will also store all requested routes into cache. 
Upon a new route request, the ```get()``` method will first check cached routes and if a requested entry exists, then it will return the cached route.

For example, if you need a link to a specific blog article in homepage, you could generate this url
in ```app\Http\Controllers\Front\LanguagePageController.php``` via ```NodeUrl::class``` and pass it to the homepage view. 

```php
$articleUrl = resolve(NodeUrl::class)->get(BlogPage::class, 'article', ['slug' => $slug]);
```

#### The node tree traversing

For more custom/advanced route generation, ```NodesRepository::class``` can be used.

Node tree traversing can be done via ```NodesRepository``` - by default, there are 
```findUnder()```, ```findAbove()```, ```findBySlug()``` methods available to build queries.

This may come in handy, when it is necessary to find parents or children of a specific node.

Custom queries can be built via ```newQuery()``` method.

The ```Node``` model also contains relations to access related nodes.

### Admin
For URL generation in admin you may use Laravel's route helpers, for example, ```route(...)``` helper or ```$this->url(...)``` within an admin controller using ```Crudify``` trait.

Admin route names will be prefixed with ```admin.```, to see all available admin routes, run ```php artisan route:list```.

#### API and dialog routes

In module registration process two magic routes api and dialog are registered. 
These routes allow you to simply access some API or render dialog of module. For example, 
to access user's API you need to call URI ```/admin/users/api/list```. Module automatically finds and call method 
```listApi``` and returns the result. Same logic is used for dialogs. 
URL's can be made using ```$module->url('api', ['api' => 'list'])```