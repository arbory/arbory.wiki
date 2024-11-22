# Pages

For those not familiar with Laravel, in simple words, the Arbory page creation process is very similar
to how you would create a basic view in Laravel. Since Arbory is a CMS framework, the key points that differ
in this process are creation of page models, migrations and where controller routes are being registered.
For a simple Laravel view you would create a controller with a method which returns a specific view, the view to be returned
and register a route in ```routes/web.php``` file. For more information you are always encouraged to refer
to the offical [Laravel docs](https://laravel.com/docs/9.x/lifecycle). Remember to always check your app's Laravel/Arbory version
and switch accordingly when reading docs.

## Page creation process

### Creating a page model

By convention, Arbory page models are stored within ```app/Pages/``` directory. The page models should be named ```{PageName}Page.php```.
Run ```php artisan make:model {ModelName}``` to create a new model.

Page model properties should include all fields that will be associated to this page.

> Tip: To speed this process up, you can also pass migration and controller flags to the model make command like so ```php artisan make:model {ModelName} -m -c```. This will create the associated migration and controller files simultaneously just make sure all the files are in correct directories. Check ```php artisan make:model -h``` to see what other flags/options are available.


```php
<?php

namespace App\Pages;

use App;
use Carbon\Carbon;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Waavi\Translation\Models\Language;
use Illuminate\Database\Eloquent\Factories\HasFactory;

class LanguagePage extends Model
{
    use HasFactory;
    /**
     * @var array
     */
    protected $fillable = [
        'id',
        'language_id',
    ];

    /**
     * @return BelongsTo
     */
    public function language(): BelongsTo
    {
        return $this->belongsTo(Language::class, 'language_id');
    }

    /**
     * @return string
     */
    public function getLocale(): string
    {
        return $this->language->getAttribute('locale');
    }
}
```

### Creating a migration

Create a migration for new page model. By convention, the table name should be called ```{page_name}_pages```.
In the migration file you should define all the fields and foreign keys associated to this page.
Run ```php artisan make:migration create_{page_name}_pages_table``` to create a new migration.

```php
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateLanguagePagesTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('language_pages', function (Blueprint $table) {
            $table->increments('id');
            $table->integer('language_id');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('language_pages');
    }
}
```

### Creating a controller

Create a page controller within ```app/Http/Controllers/Front/``` directory. By convention, the page controller should be named ```{PageName}PageController.php```.
Run ```php artisan make:controller Front/{ControllerName}``` to create a new controller.
Any page controller method which has a route registered can receive ```Node $node``` as an argument, which returns the current node.

```php
<?php

namespace App\Http\Controllers\Front;

use App;
use App\Http\Controllers\Controller;
use App\Pages\LanguagePage;
use Arbory\Base\Nodes\Node;
use Illuminate\Contracts\View\Factory;
use Illuminate\Http\Request;
use Illuminate\View\View;

class LanguagePageController extends Controller
{
    /**
     * @param  Request  $request
     * @param  Node  $node
     * @return Factory|View
     */
    public function index(Request $request, Node $node)
    {
        /** @var LanguagePage $page */
        $page = $node->content;

        return view('controllers.language.index', [
            'content' => $page,
        ]);
    }
}

```

### Accessing page data in controller

The ```Node $node``` argument has a content relation, which returns the current node's page model. 
From there on you can either call the page model methods or directly access the model attributes.
You can then pass the data to view in separate variables or simply pass ```$page``` variable and access page data in the view.

```php
public function index(Request $request, Node $node)
{
    /** @var LanguagePage $page */
    $page = $node->content;
    $id = $page->id;
    $pageLocale = $page->getLocale();

    return view('controllers.language.index', [
        'content' => $page,
        'id' => $id,
        'pageLocale' => $pageLocale,
        'createdAt' => $page->created_at
    ]);
}
```

### Creating a view

Create a view file extending the app's main layout. By convention, a page view should be located under ```resources/views/controllers/```, for example, ```resources/views/controllers/{controller-name}/index.blade.php```.

```html
@extends('layouts.main')

@section('content')

    <div class="container">
        <h1 class="page-title">{{ $node->name }}</h1>
        <p>{{ $page->description }}</p>
      ...
    </div>

@endsection
```

### Page registration

Arbory pages are registered in ```routes/pages.php```. Node field definitions and page routes are also registered here via corresponding callbacks.

```php
Page::register(LanguagePage::class)
    ->fields(function (FieldSet $fieldSet) {
        $languages = resolve(LanguageRepository::class)->all();
        /** @var Collection $languages */
        $languages = $languages->mapWithKeys(function (Language $language) {
            return [$language->getKey() => $language->getAttribute('name')];
        });
        $fieldSet->select('language_id')->options($languages));
        $fieldSet->text('title');
        $fieldSet->textarea('description');
        $fieldSet->image('image');
    })
    ->routes(function () {
        Route::get('/', LanguagePageController::class . '@index')->name('index');
    });
```

### Activating pages

Newly created pages can be activated via admin panel under **Nodes** section. **Root node should always be a language node.** 
Add a new node under a language node with content type of your newly created page.
Fill in required fields and remember to fill in **activate_at** field.

> Tip: For development purposes you may also use seeders to speed up the creation/data population of nodes.

### Updating pages

If any page updates are necessary regarding field data types or field definition changes (creation/deletion),
all of this is done via migrations and updating the page's field definitions in ```routes/pages.php```.
Same goes for deleting the page resource entirely.

## Allowed content types

By default, CMS users are allowed to create pages of any type of content, but this behavior can be changed
conditionally. The `getAllowedChildTypes` method in the page model can be used to change the default behavior.

The method `getAllowedChildTypes` should return all page models that can be created for a given page type. This method
takes two parameters:

- `$parent` - the Node under which the page will be created.
- `$allContentTypes` is a Collection of all registered content types in your application.

For example, it is possible to restrict the allowed child type so that the `LanguagePage` contains only `TextPage`'s.
To do this, the following code can be added to the Language page model class:

```php
use Arbory\Base\Nodes\Node;
use Illuminate\Support\Collection;

...

public function getAllowedChildTypes(Node $parent, Collection $allContentTypes): array
{
    return [
        TextPage::class,
    ];
}
```

Another use case could be to restrict the `LanguagePage` from creating other `LanguagePage`'s under itself.
To do this, the following code can be added to the `LanguagePage` model class, utilizing the second parameter available
to use `$allContentTypes`.

```php
use Arbory\Base\Nodes\Node;
use Illuminate\Support\Collection;

...

public function getAllowedChildTypes(Node $parent, Collection $allContentTypes): Collection
{
    return $allContentTypes->except(self::class)->keys();
}
```

These are simple examples of how the `getAllowedChildTypes` method can be used to change the default behaviour for
allowed content types. Same approach can be used to write custom logic, to determine whether the user is allowed to
create a certain type of page, determine whether the user is allowed to create another page of the same type or maybe
need to limit the number of child pages to a maximum of three.
