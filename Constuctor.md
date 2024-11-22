# Constructor

Arbory constructor gives ability to structure and arrange page content via positionable, repeatable constructor blocks. 

## Enabling constructor

### Add Constructor service provider

Add constructor service provider and register it in ```config/app.php```.

```php
<?php

namespace App\Providers;

use App\Admin\Constructor\ConstructorRenderer;
use Arbory\Base\Admin\Constructor\BlockRegistry;
use Illuminate\Support\ServiceProvider;

class ConstructorServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     *
     * @return void
     */
    public function boot(): void
    {
        $this->registerBlocks($this->app[BlockRegistry::class]);
    }

    /**
     * Register any application services.
     *
     * @return void
     */
    public function register(): void
    {
        $this->app->singleton(ConstructorRenderer::class);
    }

    /**
     * @param  BlockRegistry  $registry
     *
     * @return void
     */
    public function registerBlocks(BlockRegistry $registry): void
    {
        //
    }
}
```


### Add default block concerns

```php
<?php

namespace App\Admin\Constructor\Blocks\Concerns;

use Arbory\Base\Admin\Constructor\Models\ConstructorBlock;
use Illuminate\Contracts\View\View;
use Illuminate\Database\Eloquent\Model;

trait HasView
{
    public function view()
    {
        return property_exists($this, 'view') ? $this->view : null;
    }

    public function render(Model $content, ?ConstructorBlock $block = null)
    {
        $view = view($this->view());

        $this->data($content, $view);

        return $view;
    }

    public function data(Model $content, View $view)
    {
        $view->with('content', $content);
    }
}
```

```php
<?php

namespace App\Admin\Constructor\Blocks\Concerns;

use Arbory\Base\Admin\Constructor\Models\ConstructorBlock;
use Illuminate\Contracts\View\View;
use Illuminate\Database\Eloquent\Model;

interface RenderableBlockInterface
{
    /**
     * @return mixed
     */
    public function view();

    /**
     * @param  Model  $content
     * @param  View  $view
     *
     * @return mixed
     */
    public function data(Model $content, View $view);

    /**
     * @param  Model  $content
     * @param  ConstructorBlock  $block
     *
     * @return \Illuminate\Contracts\View\Factory|\Illuminate\View\View
     */
    public function render(Model $content, ConstructorBlock $block);
}
```

### Add Constructor renderer

This class will take care of rendering all constructor blocks that belong to a page.

```php
<?php

namespace App\Admin\Constructor;

use Arbory\Base\Admin\Constructor\BlockRegistry;
use Illuminate\View\View;
use App\Constructor\Blocks\RenderableBlockInterface;

class ConstructorRenderer
{
    /**
     * @var BlockRegistry
     */
    protected $registry;

    /**
     * ConstructorRenderer constructor.
     * @param BlockRegistry $registry
     */
    public function __construct(BlockRegistry $registry)
    {
        $this->registry = $registry;
    }

    /**
     * @param $blocks
     * @param null $pageData
     * @return View
     */
    public function render($blocks): View
    {
        $views = [];

        foreach ($blocks as $constructorBlock) {
            $block = $this->registry->resolve($constructorBlock->name);

            if ($block instanceof RenderableBlockInterface) {
                $views[] = $block->render($constructorBlock->content, $constructorBlock);
            }
        }

        return view('constructor.blocks', [
            'blocks' => $views
        ]);
    }
}
```

### Make sure your page model contains blocks relation

```php
public function blocks(): MorphMany
{
    return $this->morphMany(ConstructorBlock::class, 'owner')->orderBy('position');
}
```

### Enable constructor on selected page
```php
Page::register(LanguagePage::class)
    ->fields(function (FieldSet $fieldSet) {
        $languages = resolve(LanguageRepository::class)->all();
        /** @var Collection $languages */
        $languages = $languages->mapWithKeys(function (Language $language) {
            return [$language->getKey() => $language->getAttribute('name')];
        });
        $fieldSet->add((new Select('language_id'))->options($languages))->rules('required');
        $fieldSet->constructor('blocks')->setHidden(true)->setRows(12);
    })
    ->routes(function () {
        Route::get('/', LanguagePageController::class . '@index')->name('index');
    })->layout(function ($form, $layout) {
        $constructor = new ConstructorLayout('content.blocks');
        $constructor->setForm($form);

        $layout->use(
            $constructor
        );
    });
```

### Create main view for blocks

```resources/views/constructor/blocks.blade.php```

```php
@foreach($blocks as $block)
    {!! $block !!}
@endforeach

```

## Creating Blocks

### Create block class for admin

This comes down to preference, but it would be recommended to keep files related to constructor under one namespace, for example,
```App\Admin\Constructor\Blocks```.

Blocks are like small modular Arbory forms, where field definitions can be added.

If the block is used to illustrate content, then every new such block class should implement ```BlockInterface```, ```RenderableBlockInterface``` and ```HasView``` trait.

An example of a block class:

```php
<?php

namespace App\Admin\Constructor\Blocks;

use App\Admin\Constructor\Blocks\Concerns\HasView;
use App\Admin\Constructor\Blocks\Concerns\RenderableBlockInterface;
use Arbory\Base\Admin\Constructor\BlockInterface;
use Arbory\Base\Admin\Constructor\Blocks\AbstractBlock;
use Arbory\Base\Admin\Form\FieldSet;
use Arbory\Base\Services\AssetPipeline;

class SimpleTextBlock extends AbstractBlock implements BlockInterface, RenderableBlockInterface
{
    use HasView;

    protected $view = 'constructor.blocks.simple-text-block';

    public function assets(AssetPipeline $pipeline)
    {
        //
    }

    /**
     * @param FieldSet $fields
     */
    public function fields(FieldSet $fields)
    {
        $fields->text('title');
        $fields->richtext('content');
    }

    /**
     * @return string
     */
    public function name(): string
    {
        return 'simple text block';
    }

    /**
     * @return string
     */
    public function resource(): string
    {
        return \App\Models\Blocks\SimpleTextBlock::class;
    }

    /**
     * @return string
     */
    public function title(): string
    {
        return 'Simple Text Block';
    }
}
```

#### Block data

```HasView``` trait's ```data()``` method is where template variables are declared and passed to the block's view. By default, this method provides a 
```$content``` variable, but this can be overridden, if necessary. 

```php
public function data(Model $content, View $view)
{
    $view->with('content', $content);
}
```

For example, in ```app/Admin/Constructor/Blocks/NewsBlock.php```:
```php
public function data(Model $content, View $view)
{
    $view->with([
        'content' => $content,
        'articles' => Article::latest()->take(3),
    ]);
}
```

### Create block model and migration

Do this as usual, using ```php artisan``` command. Constructor models could be stored in ```app/Models/Blocks``` directory.

Define all fields in the model and migration which will be used in the block definition.

### Create block view

Under ```resources/views/constructor/blocks``` create a corresponding view.

Example: 

```html
<section class="simple-block-section">
    <div class="container simple-block">
        <h2>{{ $content->title }}</h2>
        {!! $content->content !!}
    </div>
</section>
```

### Registering new blocks

Register the newly created block in ```ConstructorServiceProvider``` class' ```registerBlocks()``` function.
Use the block class, not the model.

```php
public function registerBlocks(BlockRegistry $registry): void
{
    $registry->register(SimpleTextBlock::class);
}
```

## Using blocks in front controllers/views

```php
class LanguagePageController extends Controller
{

    /**
     * @var ConstructorRenderer
     */
    protected $constructorRenderer;

    public function __construct(ConstructorRenderer $constructorRenderer)
    {
        $this->constructorRenderer = $constructorRenderer;
    }

    /**
     * @param Request $request
     * @param Node $node
     * @param News $news
     * @return Factory|View
     */
    public function index(Request $request, Node $node, News $news)
    {
        /** @var LanguagePage $page */
        $page = $node->content;

        return view('controllers.language.index', [
            'content' => $page,
            'constructorBlocks' => $this->constructorRenderer->render($page->blocks),
        ]);
    }
}
```

and then in ```resources/views/controllers/language/index.blade.php```:

```php
@extends('layouts.main', [
    'stylesheet' => mix('css/language.css', 'front')
])

@section('content')
    @include('controllers.language.partials.hero')
    {!! $constructorBlocks !!}
@endsection
```