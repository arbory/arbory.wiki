# Modules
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

##Additional features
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

# Grid
The grid contains rows of records of a specified resource. Each admin controller has a grid available via ```grid()``` method.

## Definition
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

## Tools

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

### Filters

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

#### Select & Multi-checkbox filter setup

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

#### Setting order of grid records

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

#### Loading resources with custom query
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

#### Saving filters

You can save filters by using ```Arbory\Base\Admin\Traits\FilterCrudify;``` trait in an admin controller.
The filters you save will appear in the grid header as buttons and will work as pre-defined filters.

# Form
Form structure is defined in `form()` method. Form is used for `create` and `edit` views.

## Defining form fields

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

### Customising field display

#### Labels

Custom field labels can be set via ```->setLabel()``` method. By default, field label will be generated from passed field name.

#### Width

Width of fields can be modified by ```->setRows()``` method. By default, field is set to 100% width, which translates to
```->setRows(12)```. Numbers 1-12 can be passed to modify field width. 

## Field validation

[Validation rules](https://laravel.com/docs/9.x/validation#available-validation-rules) can be attached to any field, like so:

```php
$form->text('title')->rules('required|max:40');
```

### Validating translations

```php
$form->text('title')->translatable()->rules('required');
```

### Custom validators
```arbory_require_one_localized``` - at least one translation exists for this field
```arbory_file_required``` - file has been uploaded or is being passed in request

Please refer to official [Laravel docs](https://laravel.com/docs/9.x/validation#custom-validation-rules) on how to define custom validation rules.

## Form event listeners (hooks)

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


# Form field types
All the available form field types are described below.

## Text

A simple text input field. The database column should be of type text.

Example of adding the field:

```php
$fields->textarea('name');
```

## Textarea

A simple textarea input field. The database column should be of type text, longtext.

Example of adding the field:

```php
$fields->textarea('description');
```

## Richtext

This provides a CKEditor field. The database column should be of type text, longtext.

Example of adding the field:

```php
$fields->richtext('description');
```

The default CKEditor config of this field:

```javascript
export const CONFIG_EDITOR =  {
    language: 'en',
    entities_latin: false,
    forcePasteAsPlainText: true,
    height: '400px',
    allowedContent: true,
    format_tags: 'p;h2;h3',
    toolbar: [['Bold', 'Italic'], ['Format'], ['JustifyLeft', 'JustifyCenter', 'JustifyRight', 'JustifyBlock'], ['Subscript', 'Superscript'], ['NumberedList', 'BulletedList'], ['Link', 'Unlink', 'Anchor', 'Image', 'MediaEmbed'], ['Source', 'Maximize', 'ShowBlocks']],
    extraPlugins: 'mediaembed',
    coreStyles_bold: { element: 'b', overrides: 'strong' },
    coreStyles_italic: { element: 'i', overrides: 'em' }
};
```

If necessary to override/customize default config, you need to create a custom rich text javascript class, remove the original
field definition entry from the Arbory javascript field registry and register your custom field.

Example in ```resources/assets/js/admin.ts```:

```javascript
import RichText from "./admin/RichText";
import FieldRegistry from "../../../vendor/arbory/arbory/resources/assets/js/Admin/FieldRegistry";
import AdminPanel from "../../../vendor/arbory/arbory/resources/assets/js/Admin/AdminPanel";

// remove default richtext editor
FieldRegistry._definitions = FieldRegistry._definitions.filter(definition => definition._selector !== ".type-richText.full");

const adminPanel = new AdminPanel(FieldRegistry);

// add custom one
FieldRegistry.addDefinition({
    handler: RichText,
    selector: ".type-richText.full",
    config: {}
});

adminPanel.initialize();
```

and make the necessary adjustments in ```./admin/RichText``` class. This process can be repeated with any of the field types.

## Compact Richtext

A simple CKEditor field with limited config. Database column can be of type text, longtext.

Example of adding field:

```php
$fields->markup('description');
```

The default CKEditor config:

```javascript
export const CONFIG_EDITOR_COMPACT = {
    language: 'en',
    entities_latin: false,
    forcePasteAsPlainText: true,
    height: '400px',
    allowedContent: true,
    format_tags: 'p;h2;h3',
    toolbar: [['Bold', 'Italic'], ['Subscript', 'Superscript'], ['Link', 'Unlink'], ['Maximize', 'ShowBlocks']],
    forceEnterMode: true,
    enterMode : CKEDITOR.ENTER_BR,
    shiftEnterMode: CKEDITOR.ENTER_BR,
    autoParagraph: false
};
```

## Select

This field provides a select input field. Field name can be a resource attribute name or a relation.

In case of an attribute, the database column type should be integer.

In case of a relation, the field will be automatically populated with options and the default option title key will come
from the related resource's ```__toString()``` method. It is also possible to set a custom option title key via the field's ```setOptionTitleKey()``` method.

Custom options can also be passed via field's ```options()``` method. The method accepts both an array and collection.
If an array is passed the field will take care of converting it into a collection.

This field can also be used as a multiple select, to enable this feature use the ```setMultiple()``` field method.
In case of a multiselect, the field will convert the value to string before saving. The recommended database column type would be json.
Create an array cast for this attribute on the resource model.

Examples of adding field:

**As a relation from already uploaded Arbory files**

```php
$field->select('file');
```

**As a status attribute**
```php
$field->select('status')
    ->options(ApartmentInterestStatus::asSelectArray());
```


## Multiple Select

This field provides a checkbox group. Field options must be set manually via field's ```options()``` method.

Field values can be saved in a column of type json. This field uses strict ```in_array()``` check to set the checked values,
so make sure to create accessors on the resource model which convert saved data types upon retrieval, so it passes this strict check and displays saved data correctly.
This is relevant to all data types except string.

Example of adding field:

```php
$field->multipleSelect('categories')
    ->options(Category::pluck('name', 'id'));
```

## Checkbox

This field provides a simple checkbox, used for toggling boolean values. The database column should be of type boolean.

Example of adding field:

```php
$field->checkbox('active');
```

## File

The file field will have an upload input with a file download link with file details. Database column for files should be of type **uuid**.
The field name should be relation name.

Example of adding field:

```php
$field->file('attachment');
```

then, in resource model class:

```php
public function attachment(): BelongsTo
{
    return $this->belongsTo(ArboryFile::class);
}
```

## Image

Arbory image field is an extension of the Arbory file field. The database column for this field should
also be of type **uuid**. The image field will have a preview and an upload input.

Images can also be saved as Arbory files, the main difference is that files saved as Arbory images can use
glide presets to modify images. When retrieving images, the presets are applied via ```Arbory\Base\Services\Images\ImageModificationService```.

Example of adding field:

```php
$field->image('heroImage');
```

then, in resource model class:

```php
public function heroImage(): BelongsTo
{
    return $this->belongsTo(ArboryImage::class);
}
```

When retrieving ```ArboryImage``` in blade templates, you may pass an optional parameter of a glide preset to ```getUrl()```, to resize the image accordingly.
Read more about configuring glide presets [here](../config.md#glide-image-presets).

```php
$page->heroImage->getUrl('hero');
```

## Slug

This field type provides a slug generator field. The first field argument is attribute intended for generated slug value, second is name
of field which the slug should be generated from, third is slug generator API url.

The ```Crudify``` trait contains a default method ```slugGeneratorApi()```, which is responsible for generating slugs,
you may override it as necessary.

**Example of custom slug generator can be seen in ```NodesController```:**

```php
protected function slugGeneratorApi(Request $request)
{
    $reservedSlugs = [];

    if ($request->has('parent_id')) {
        $reservedSlugs = $this->resource()
                              ->where([
                                  ['parent_id', $request->get('parent_id')],
                                  ['id', '<>', $request->get('object_id')],
                              ])
                              ->pluck('slug')
                              ->toArray();
    }

    $from = $request->get('from');
    $slug = Str::slug($from);

    if (in_array($slug, $reservedSlugs, true) && $request->has('id')) {
        $slug = Str::slug($request->get('id').'-'.$from);
    }

    if (in_array($slug, $reservedSlugs, true)) {
        $slug = Str::slug($from.'-'.random_int(0, 9999));
    }

    return $slug;
}
```

**Example of adding slug field:**

```php
$fields->text('name');
$fields->slug('slug', 'name', $this->getSlugGeneratorUrl());
```

## Link

Link field extends HasOne field. It provides a fieldset of 3 fields - href, title, new_tab.
Links are stored in the ```links``` table. By default, these fields cannot be set as translatable,
but this can be extended and customized as necessary.

Example of adding field:

```php
$fields->link('link');
```

Make sure the resource model contains a ```belongsTo``` relation for this link resource:

```php
public function link(): BelongsTo
{
    return $this->belongsTo(Link::class);
}
```

## Datetime

This field provides an input with a custom datepicker. Default time format is ```Y-m-d H:i```.
This can be adjusted via the field's ```setFormat()``` method.

Example of adding the field:

```php
$fields->dateTime('activate_at');
```

## Deactivator

An example usage of this field can be seen in ```NodesController```.

```php
if ($fields->getModel()->active) {
    $fields->add(new Deactivator('deactivate'));
}
```

This field provides a checkbox, which, when checked, clears fields that are responsible for activating and deactivating a resource.
These two fields need to be added manually. The field value itself is not saved, therefore no need to create a database column for this field.

By default, this field expects two datetime fields with names ```'activate_at', 'expire_at'```,
but these names can be overridden via ```setExpireAtName()``` and ```setActivateAtName()``` methods.

## Password

A simple text field of type password. The field takes care of hashing the password, all you need to worry about is applying validation rules.

Example usage of field can be found in ```UsersController.php```:

```php
protected function form(Form $form)
{
    $form->setFields(function (Form\FieldSet $fields, User $user) {
        $fields->text('first_name')->rules('required');
        $fields->text('last_name');
        $fields->text('email')->rules('required|unique:admin_users,email,'.$user->getKey());
        $fields->password('password')->rules('min:6|'.($user->exists ? 'nullable' : 'required'));
        $fields->checkbox('active')->setValue($this->isActivated($user));
        $fields->belongsToMany('roles');
    });

    ...
}
```

## Hidden

This field provides a hidden input. This can be used to include data that might be necessary for some sort of functionality,
but does not need to be seen and/or edited by the CMS user.

Example of adding field:

```php
$fields->hidden('id');
```

## Empty Field

This field provides a field control scaffolding which can be used to render custom elements within a form.
Field content can be set via ```append()``` method.

An example usage of this field can be found in ```RolesController.php```:

```php
protected function getSelectionField(): Form\Fields\EmptyField
{
    $selectAllButton = Html::link(trans('arbory::permissions.select_all'))
        ->addClass('button primary')
        ->addAttributes(['id' => 'permissions_select_all']);

    $selectNoneButton = Html::link(trans('arbory::permissions.select_none'))
        ->addClass('button secondary')
        ->addAttributes(['id' => 'permissions_select_none']);

    return (new EmptyField())
        ->append($selectAllButton)
        ->append($selectNoneButton);
}
```

## Belongs To

This field extends the select field. Field name parameter is a reference to a ```belongsTo``` relation within resource model.
Field options will be automatically provided from said relation.

The default option title key will come from the related resource's ```__toString()``` method.

Example of adding field:

```php
$fields->belongsTo('category');
```

## Belongs To Many

This field provides a checkbox group. The field name should be a ```belongsToMany``` relation.
Field options will be automatically provided from said relation. Field values will be stored in the pivot table.

The default option title key will come from the related resource's ```__toString()``` method.

```php
$fields->belongsToMany('languages');
```

## Has Many

This field provides a nested fieldset where multiple instances of relation items can be added.
HasMany fields can be nested within each other as well. By default, field is not sortable, but sorting
can be enabled by calling ```->sortable()``` on the field definition. By default ```sortable()``` will save field item's
position in ```position``` attribute, so make sure the field item resource has a ```position``` attribute. Otherwise,
you may specify a custom sort order attribute passing name of the attribute like so ```sortable('sort_order')```.

Example of adding a field:

```php
$fields->hasMany('productImages', function (Form\FieldSet $fieldSet) {
    $fieldSet->image('image')->setLabel('');
})->sortable();
```

then, within resource model:

```php
public function productImages(): HasMany
{
    return $this->hasMany(ProductImage::class);
}
```

## Has One

This field provides a single fieldset of a ```hasOne``` relation. The first argument should be the name of
relation, second should be fieldset callback.

Example of adding field:

```php
$fields->hasOne('item', function (Form\FieldSet $fields) {
    $fields->text('name');
});
```

## Virtual Has One

This field provides a fieldset which will be saved as json within the provided resource model's attribute.
The first argument should be attribute name, second should be fieldset callback.

Make sure to cast this attribute as an array in the resource model, so data is retrieved and displayed correctly.

Example of adding field:

```php
$fields->add((new VirtualHasOne('info', function (Form\FieldSet $fields) {
    $fields->text('title');
    $fields->text('description');
})));
```

## Object Relation

This field types provides a sort of select/multiselect of ```morphOne, morphMany``` relations.

The first field argument is ```$name``` attribute of ```Relation::class```, which is this field's resource. Second field argument expects related model or related model collection,
third is ```$limit```, which determines whether the field should be select or multiselect and allow to save one or multiple records at once.
All entries of this field get saved into ```relations``` table.

> When using this field, make sure to specify limit parameter accordingly, as by default limit is set to 0.

**Example of using compact version (or single select) of object relation field:**

```php
$fields->objectRelation('node', Node::class, 1);
```

**Example of using full version (or multi-select) of object relation field:**

```php
$fields->objectRelation('node', Node::class, 10);
```

**An optional depth parameter can be passed (automatically set for the node relation), which adds visual nesting to the field items.**

```php
$fields->objectRelation('node', Node::class, 10)->setIdentAttribute('depth');
```

**Field items can also be grouped by related model attributes:**

```php
$fields->objectRelation('node', Node::class, 10)->groupBy('depth');
```

**An optional closure which is intended for custom group name mapping can also be passed:**

```php
$fields->objectRelation('node', Node::class, 10)->groupBy('depth', static function(Node $model) {
    return class_basename($model->content_type);
});
```

**Make sure to add the necessary relations in owner model. Example in case of a single select:**

```php
public function owner(): MorphTo
{
    return $this->morphTo();
}

public function relation(): MorphOne
{
    return $this->morphOne(Relation::class, 'owner');
}
```

## Map Coordinates

Before using this field, make sure your ```.env``` file contains Google Maps API key.

```
GOOGLE_MAPS_API_KEY=
```

This field provides a map canvas and a field to query for a specific place via the Google Maps API.
It will save the ```lat, lng``` coordinates in the provided model attribute. Field name should be a reference to the model attribute.
Database column can be of type text.

Example of adding field:

```php
$fields->mapCoordinates('location');
```

## Icon Picker

This field provides a select of icons loaded from a svg sprite sheet. The sprite sheet is not generated by default,
this has to be configured manually.

Example of sprite sheet configuration:

First, install plugin which will take care of generating the sprite sheet:
```npm install svg-spritemap-webpack-plugin --save-dev```

> Note: make sure to check your project's ```laravel-mix``` version and related Webpack version. The
```svg-spritemap-webpack-plugin```'s **v3** supports Webpack 4, **v4** and higher supports Webpack 5.

then, register the plugin in ```webpack_tasks/frontend.js```:

```javascript
module.exports = {
    //other plugin definitions
    
    svgSpriteMap: function (assetPath, targetPath) {
        return !isWatching ? new SVGSpritemapPlugin(assetPath, {
            output: {
                filename: targetPath,
                svg4everybody: true,
                chunk: {
                    keep: true
                },
            },
            sprite: {
                prefix: false
            }
        }) : new EmptyPlugin();
    }
};
```

then, add the Webpack task in ```webpack.mix.front.js``` (you can adjust the target file and asset path as needed, this is just an example):

```javascript
mix.webpackConfig({
    plugins: [
        //other plugins
        frontend.svgSpriteMap(assetPath + '/svg/*.svg', '/svg/sprite.svg')
    ],
});
```

then, make sure that the sprite path in ```config/arbory.php``` matches the sprite sheet file:

```php
    'fields' => [
    ....
        'sprite_icon' => [
            'path' => base_path('public/front/svg/sprite.svg'),
        ],
    ],
```

Finally, the field can be added:

```php
$fields->icon('icon');
```

> **Important to keep in mind:** downside of using sprite sheets is that every icon will have to be loaded even if not used.
So, it is recommended to avoid really bulky sprite sheet files, as it could affect pagespeed. You could plan around this and organize sprite sheets, for example, per view or per icon set.

If multiple sprite sheets are used, it is possible to set a different sprite path via the field's ```sprite()``` method:

```php
$fields->icon('icon')->sprite('base_path(path/to/other/sprite-sheet.svg)');
```

# Layouts

Layouts are applied to grids and forms via ```layouts()``` method defined in ```Crudify``` trait.

```php
    /**
     * Defined layouts.
     *
     * @return array
     */
    public function layouts()
    {
        return [
            'grid' => Grid\Layout::class,
            'form' => Form\Layout::class,
        ];
    }
```

Form layouts can be overridden by specifying a different layout class for the ```'form'``` key in ```layouts()``` method
and then passing the custom layout to the controller's ```form()``` method.

Grid layouts can be overridden by specifying a different layout class for the ```'grid'``` key in ```layouts()``` method.

Out of box Arbory offers an alternative form layout - ```PanelLayout```, otherwise it is up to you to create these custom layouts.

Example usage of ```PanelLayout```:

```php
/**
     * Defined layouts
     *
     * @return array
     */
    public function layouts(): array
    {
        return [
            'form' => PanelLayout::class,
            'grid' => Layout::class,
        ];
    }

    /**
     * @param Form $form
     * @param PanelLayout $layout
     * @return Form
     */
    protected function form(Form $form, PanelLayout $layout)
    {
        $layout->panel('Main', $layout->grid(function (GridLayout $grid) use ($layout) {
            $grid->column(12, $layout->fields(function (FieldSet $fields) {
                $fields->text('title')
                    ->setLabel('title')
                    ->translatable();
                $fields->slug('slug', 'title', $this->url('api', 'slug_generator'))
                    ->translatable();
                $fields->hasMany('images', function (Form\FieldSet $fieldSet) {
                    $fieldSet->image('file');
                })->sortable();
            }));
        }));
```
