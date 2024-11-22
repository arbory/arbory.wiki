Arbory modules allows you to easily create a CRUD (Create, Read, Update, Delete) interface for your Eloquent Model.

## Create
Currently, there are no php artisan commands to generate an Arbory admin controller. You could either use the default controller make command and adjust file contents or create the file manually. By convention, admin controller files are stored in app/Http/Controllers/Admin/ directory. Admin controller should use `Crudify` trait.

```php
class UsersController extends Controller
{
    use Crudify;

    protected $resource = User::class;
}
```

## Registration
When controller is created, you need to register it in `routes/admin.php`.

```php
Admin::modules()->register( App\Http\Controllers\Admin\UsersController::class );
```

Arbory will automatically generate module slug and register resource routes - `index`, `show`,`create`,`store`,`edit`,`update`,`destroy`.

> Module slug is generated from controller full class name by throwing out unneeded parts and using `str_slug` method to make it URI friendly. In this example index route URI will be `/admin/text/`, but for controller `App\Http\Controllers\Admin\Product\TagsController::class` it will be `/admin/product-tags/`

### Adding the module to menu

For the module to show up in the sidebar menu, you need to add it to ```config/arbory.php```:

```php
...

'menu' => [
    App\Http\Controllers\Admin\UsersController::class,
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

### Apply permissions - Important!

After creating and registering the new module, **always** remember to update role permissions associated with the new controller under ```Users > Roles``` section, so that the users can access it.
Permissions can be viewed by clicking on a specific role.

### Get module URLs
```php
$module->url('index');
$module->url('activate', ['id' => $userId]);
```

### API and Dialog routes
In module registration process two magic routes `api` and `dialog` are registered. These routes allows you to simply access some API or render dialog of module. For example, to access user's API you need to call URI `/admin/users/api/list`. Module automatically finds and call method `listApi` and returns the result. Same logic is used for dialogs. URL's can be made using `$module->url('api', ['api' => 'list'])`

### Custom routes
If it's necessary, you can define custom routes for your module. Add closure as second parameter for `register()` method and you will get Illuminate Router instance, which allows you to define routes in this module context. 
```php
Admin::modules()->register(UsersController::class, function (Router $router) {
    $router->post('{id}/activate', UsersController::class . '@activate')->name('activate');
});
```


## Grid
The grid contains rows of records of a specified resource. Each admin controller has a grid available via ```grid()``` method.

### Definition
```php
use Arbory\Base\Admin\Grid;

...

public function grid(Grid $grid)
{
    $grid->column('first_name', 'First name');
    $grid->column('last_name');
    $grid->column('email');
}
```
If column title isn't defined, name will be used as column title.

### Sortable fields
```php
$grid->column('first_name')->sortable();
```

### Searchable fields
All grid fields by default are searchable. To disable search for field, you can add `searchable(false)`
```php
$grid->column('first_name')->searchable(false);
```

### Customize column output
```php
$grid->column('email', 'Avatar')->display(function ($value) {
    return '<img src="//www.gravatar.com/avatar/' . md5($value) . '?d=retro" width="32" alt="' . $value . '">';
});
```

### Relations
You can also output object relation fields. All relations will be loaded with eager load.
```php
$grid->column('phone.number');
```

### Tools

This refers to tools available in grid. By default, create and search actions are enabled.
To enable additional tools, for example, such as filters, you can pass ```'filter'``` to the grid ```tools()``` method.
To disable tools, remove them from the tools array. There also may be additional steps to enabling/disabling a tool, that depends on its type.

```php
public function grid(Grid $grid)
{
    $grid->tools(['create', 'search', 'filter']);
    
    ...
    
    return $grid;
}
```

#### Filters

Filters can be added via **filter manager's** ```addFilter()``` method, which accepts column name, label, filter type and an optional parameter of field config.

```php
public function grid(Grid $grid)
{
    $grid->tools(['search', 'create', 'filter']);
    
    $grid->column('name');

    $filterManager = $grid->getFilterManager();
    $filterManager->addTransformer(QueryStringTransformer::class);
    $filterManager->addFilter('created_at', 'Created at', DateRangeFilterType::class);
    $filterManager->addFilter('name', 'Name', TextFilterType::class);

    return $grid;
}
```

Out of box, Arbory provides following filter types: **date range, range, multi-checkbox, select and text** filter types.
Filters are located under ```Arbory\Base\Admin\Filter\Types``` namespace.

##### Select & Multi-checkbox filter setup

These filter types need to be instantiated with the field config parameter. Both of these field types use ```SelectTypeConfig```.
Field values are passed through the config class. Field values should be of type array.

Example of adding a multi-checkbox filter:
```php
$filterManager->addFilter(
    'status',
    'Status',
    MultiCheckboxFilterType::class,
    (new SelectLikeTypeConfig())->setOptions(LoanApplicationStatus::toTranslatedSelectArray())
);
```

##### Setting order of grid records

It is also possible to set default order of grid records.

```php
public function grid(Grid $grid)
{
    $grid->tools(['search', 'create']);
    
    $grid->column('name');
    
    $filter = $grid->getFilter();
    $filter->setDefaultOrderBy('created_at');
    $grid->setFilter($filter);

    return $grid;
}
```

##### Loading resources with custom query
By default Arbory loads all resources, but you can create custom query to filter out some records.

```php
public function grid(Grid $grid)
{
    $grid->tools(['search', 'create']);
    
    $grid->column('name');
    
    $filter = $grid->getFilter();
    $filter->getQuery()->where('active', 1);
    $grid->setFilter($filter);

    return $grid;
}
```

##### Saving filters

You can save filters by using ```Arbory\Base\Admin\Traits\FilterCrudify;``` trait in an admin controller.
The filters you save will appear in the grid header as buttons and will work as pre-defined filters.

## Form
Form structure is defined in `form()` method. Form is used for `create` and `edit` views.

### Defining form fields

Form fields are added in the ```form()``` method of an admin controller.
If the default form layout is used, the form fields can be added via ```setFields()``` method of ```$form``` object:

```php
use Arbory\Base\Admin\Form;
use Arbory\Base\Admin\Form\FieldSet;

...

public function form(Form $form): Form
{
    $form->setFields(function (Form\FieldSet $fields) {
        $fields->text('title')->rules('required')->setLabel('Name')->setRows(4);
        $fields->richtext('description');

        return $fields;
    });

    return $form;
}
```

In edit view field value will be filled automatically.

Example of adding fields when form with ```PanelLayout``` is used:

```php
    protected function form(Form $form, PanelLayout $layout)
    {
        $layout->panel('Main', $layout->grid(function (GridLayout $grid) use ($layout) {
            $grid->column(12, $layout->fields(function (FieldSet $fields) {
                $fields->text('title')
                    ->setLabel('title')
                    ->translatable();
                $fields->slug('slug', 'title', $this->url('api', 'slug_generator'))
                    ->translatable();
                $fields->image('image')->setLabel('Main image (942x666)');
            }));
        }));
        
        $layout->panel('Calculator', $layout->grid(function (GridLayout $grid) use ($layout) {
            $grid->column(12, $layout->fields(function (FieldSet $fields) {
                $fields->belongsTo('calculatorProductGroup')->setLabel('Product group');
            }));
        }));
        
        $layout->panel('Categories', $layout->grid(function (GridLayout $grid) use ($layout) {
            $grid->column(12, $layout->fields(function (FieldSet $fields) {
                $fields->belongsToMany('categories')->rules('required');
                $fields->belongsToMany('types');
                $fields->belongsToMany('usages');
            }));
        }));

        return $form;
    }
```

Nested forms are defined using field sets

```php
$fields->hasMany('items', function (FieldSet $fieldSet) {
            $fields->text('name')->translatable();
            $fields->select('unit')->options(['unit1', 'unit2']);
        })->sortable()->setLabel('Items');
```

Only those field types that are registered in Arbory config - ```arbory.field_types``` can be called directly from the ```$fieldSet``` object like so:

```php
public function form(Form $form): Form
{
    $form->setFields(function (Form\FieldSet $fieldSet) {
        $fieldSet->text('title')->rules('required');
    });
    
    return $form;
}
```

Otherwise, the fields need to be added via ```->add()``` like so:

```php
public function form(Form $form): Form
{
    $form->setFields(function (Form\FieldSet $fieldSet) {
        $fieldSet->add((new VirtualHasOne('info', function (Form\FieldSet $fields) {
            $fields->text('title');
            $fields->text('description');
        })));
    });
    
    return $form;
}
```

or, you may add it to the field config and call it directly. 
Read more about Arbory field type definitions and how to configure them [here](../config.md#field-types).

#### Customising field display

##### Labels

Custom field labels can be set via ```->setLabel()``` method. By default, field label will be generated from passed field name.

##### Width

Width of fields can be modified by ```->setRows()``` method. By default, field is set to 100% width, which translates to
```->setRows(12)```. Numbers 1-12 can be passed to modify field width. 

### Field validation

[Validation rules](https://laravel.com/docs/9.x/validation#available-validation-rules) can be attached to any field, like so:

```php
$form->text('title')->rules('required|max:40');
```

##### Validating translations

```php
$form->text('title')->translatable()->rules('required');
```

##### Custom validators
```arbory_require_one_localized``` - at least one translation exists for this field
```arbory_file_required``` - file has been uploaded or is being passed in request

Please refer to official [Laravel docs](https://laravel.com/docs/9.x/validation#custom-validation-rules) on how to define custom validation rules.

### Form event listeners (hooks)

It is possible to register form event listeners, which will perform actions at the given time.

Hooks available are:

```validate.before```<br/>
```create.before```<br/>
```create.after```<br/>
```update.before```<br/>
```update.after```<br/>
```delete.before```<br/>
```delete.after```<br/>
```apply```<br/>

Examples of event registration:

```php
protected function form(Form $form, PanelLayout $layout)
{
    //field definitions
    
    $form->addEventListener('create.after', function () use ($form) {
        $this->afterSave($form);
    });
    
    return $form;
}
```

```php
protected function form(Form $form, PanelLayout $layout)
{
    //field definitions
    
    $form->addEventListeners(['create.after', 'update.after'], function () use ($form) {
        $this->afterSave($form);
    });
    
    return $form;
}
```

### Possible field types
* **Text** - text input
* **Textarea** - simple HTML textarea
* **Richtext** - WYSIWYG editor. By Default CK Editor
* **CompactRichtext** - minimalistic WYSIWYG editor
* **Checkbox** - standard HTML checkbox. Given value will be saved if checkbox will be checked 
* **Boolean** - standard HTML checkbox. 1 or 0 will be saved
* **Select** - HTML select
* **DateTime** - date picker
* **Password** - HTML password field
* **MapCoordinates** - Google MAP point
* **Slug** - HTML input with integrated API to generate model slug
* **SpriteIcon** - dropdown with predefined SVG icons
* **Hidden** - HTML hidden field
* **ArboryFile** - image upload field
* **ArboryImage** - file upload field

### Relation types
* **BelongsTo** - outputs select with related model options
* **BelongsToMany** - outputs checkbox list with relate model options
* **HasMany** - outputs nested form with possibility to define multiple related items
* **HasOne** - outputs nested form with possibility to define single related item
* **Link** - predefined HasOne relation which consists from _URL_, _title_ and _target_ fields
* **ObjectRelation** - possibility to link single or multiple Eloquent models to current model
* **MultipleSelect** - HTML select with possibility to select multiple items
* **Translatable** - used for i18n fields

