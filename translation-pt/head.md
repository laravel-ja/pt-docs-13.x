# Laravel Head

- [Introdução](#introduction)
- [Instalação](#installation)
- [Início Rápido](#quickstart)
- [Precedência de Resolução](#resolution-precedence)
- [Definindo Metadados](#defining-metadata)
    - [Padrões](#defaults)
    - [Metadados de Rota](#route-metadata)
    - [Metadados em Tempo de Execução](#runtime-metadata)
    - [Páginas de Erro](#error-pages)
- [Open Graph](#open-graph)
    - [Cartões X / Twitter](#twitter-cards)
- [Cores do Tema](#theme-colors)
- [Metadados e Ícones do Aplicativo](#app-metadata-and-icons)
- [Aplicativos Web Progressivos](#progressive-web-apps)
- [Desempenho e Descoberta](#performance-and-discovery)
- [Tags Personalizadas](#custom-tags)
- [Esquemas](#schemas)
    - [Migalhas de Navegação](#breadcrumbs)
    - [Perguntas Frequentes](#faqs)
    - [Esquemas Personalizados](#custom-schemas)
- [Renderização](#rendering)
    - [Blade](#blade)
    - [Livewire](#livewire)
    - [Inertia](#inertia)

<a name="introduction"></a>
## Introdução

O [Laravel Head](https://github.com/laravel/head) fornece uma API fluente para gerenciar o elemento `<head>` do documento da sua aplicação, incluindo título e tags meta, metadados Open Graph, URLs canônicas, diretivas de robots, dicas de desempenho e dados estruturados. Ele funciona com Blade, Livewire e Inertia.

<a name="installation"></a>
## Instalação

Você pode instalar o Laravel Head usando o gerenciador de pacotes Composer:

```shell
composer require laravel/head
```

<a name="quickstart"></a>
## Início Rápido

Registre os padrões para todo o site em um service provider:

```php
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head
    ->title('Laravel', suffix: ' - Laravel')
    ->description('Build something great.'));
```

Defina metadados específicos da página em tempo de execução:

```php
Head::title($post->title)
    ->description($post->description);
```

Renderize as tags resolvidas no seu layout:

```blade
<head>
    @head
</head>
```

<a name="resolution-precedence"></a>
## Precedência de Resolução

Os metadados da página são resolvidos a partir de cinco camadas, listadas da menor para a maior prioridade:

1. Valores padrão da página
2. Metadados do grupo de rotas
3. Metadados de rota
4. Metadados em tempo de execução
5. Metadados de erro

Camadas superiores substituem camadas inferiores campo por campo. Por exemplo, um título em tempo de execução substitui o título da rota sem substituir a descrição da rota. As seções a seguir descrevem como definir metadados em cada camada. Para informações sobre como renderizar os metadados resolvidos no Blade, Livewire e Inertia, consulte [Renderização](#rendering).

<a name="defining-metadata"></a>
## Definindo Metadados

O Laravel Head permite que você defina metadados usando padrões para todo o site, metadados de rota, chamadas em tempo de execução e definições de páginas de erro.

<a name="defaults"></a>
### Padrões

Registre os padrões da página em um service provider:

```php
use Laravel\Head\Enums\OgType;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(function (HeadBuilder $head) {
    $head
        ->title('Laravel', suffix: ' - Laravel')
        ->description('Build something great.')
        ->canonical()
        ->og(siteName: 'Laravel', type: OgType::Website)
        ->searchableByRobots()
        ->preconnect('https://fonts.example.com');
});
```

Os padrões são a camada de metadados da página de menor prioridade. Se nenhum metadado de rota, em tempo de execução ou de erro definir um título, `Laravel` será renderizado como está. Quando uma camada superior define um título de página, o sufixo herdado é aplicado, então `Head::title('About')` renderiza `About - Laravel`. Passe `exact: true` para títulos que devem ignorar um prefixo ou sufixo herdado.

Chamar `Head::canonical()` renderiza uma URL canônica usando a URL da requisição atual. Para definir uma URL explícita, passe uma string como `Head::canonical('/about')`. As URLs canônicas são normalizadas para `https` por padrão; passe `forceHttps: false` para preservar o esquema da requisição.

As diretivas de robots podem ser passadas como uma string bruta, como casos do enum `RobotsRule`, ou como uma lista que mistura as duas formas. As listas são renderizadas como diretivas separadas por vírgula, então `Head::robots([RobotsRule::NoIndex, RobotsRule::NoFollow])` renderiza `noindex, nofollow`.

Por conveniência, o método `searchableByRobots` renderiza `all`, enquanto o método `hiddenFromRobots` renderiza `none`.

<a name="route-metadata"></a>
### Metadados de Rota

Você pode definir metadados diretamente nas rotas, o que é especialmente útil para páginas semiestáticas cujos metadados já são conhecidos de antemão.

<a name="routes-and-groups"></a>
#### Rotas e Grupos

```php
Route::view('/contact', 'contact')
    ->name('contact')
    ->withHead(
        title: 'Contact Us',
        description: 'Get in touch.',
    );
```

Os metadados de rota compartilhados podem ser aplicados a um grupo em qualquer posição da cadeia:

```php
Route::withHead(robots: 'noindex, nofollow')
    ->prefix('admin')
    ->name('admin.')
    ->group(function () {
        Route::get('/dashboard', DashboardController::class)
            ->name('dashboard')
            ->withHead(title: 'Dashboard');
    });
```

Você também pode definir metadados para rotas de resource e singleton:

```php
Route::resource('posts', PostController::class)->withHead(
    robots: 'index, follow',
);

Route::singleton('profile', ProfileController::class)->withHead(
    title: 'Your Profile',
);
```

O método `withHead` armazena arrays simples por meio da API nativa de metadados de rota do Laravel. Ele equivale a chamar o método `metadata` com os atributos aninhados sob uma chave `head`, de modo que os metadados permaneçam compatíveis com rotas em cache.

Os argumentos nomeados são intencionalmente limitados às propriedades de rota integradas do Laravel Head para que editores e ferramentas de análise estática possam detectar nomes digitados incorretamente. Os atributos de rota registrados por construtores de tags personalizadas podem ser passados por meio de `extensions`:

```php
Route::get('/article', ArticleController::class)->withHead(
    title: 'Article',
    extensions: ['readingTime' => 4],
);
```

<a name="supported-properties"></a>
#### Propriedades Suportadas

As propriedades de rota suportadas correspondem aos mesmos nomes dos métodos do builder fluente:

| Categoria | Propriedades |
| --- | --- |
| Documento | `title`, `description`, `canonical`, `robots` |
| Metadados do aplicativo | `themeColor`, `applicationName`, `colorScheme`, `referrer`, `viewport`, `appleWebAppTitle`, `webAppCapable`, `appleWebAppStatusBarStyle` |
| Social | `og`, `ogImage`, `ogVideo`, `ogAudio`, `twitter`, `twitterImage` |
| Desempenho | `preload`, `prefetch`, `preconnect`, `dnsPrefetch` |
| Descoberta | `alternates`, `feed`, `icon`, `favicon`, `appleTouchIcon`, `appleTouchStartupImage`, `maskIcon`, `manifest` |
| Dados estruturados | `schema` |
| Tags personalizadas | `meta`, `link` |

Os nomes de opções aninhadas usam a mesma nomenclatura `camelCase` da API fluente, como `forceHttps`, `siteName` e `secureUrl`.

Propriedades repetíveis, como `ogImage`, `preload`, `feed`, `schema`, `icon` e `appleTouchStartupImage`, aceitam um único valor ou uma lista.

<a name="runtime-metadata"></a>
### Metadados em Tempo de Execução

Quando um valor só é conhecido no momento em que uma requisição chega, como o título de um post sendo visualizado, você pode defini-lo em tempo de execução:

```php
use Laravel\Head\Facades\Head;

public function __invoke(Post $post): Response
{
    Head::title($post->title);

    // ...
}
```

As chamadas em tempo de execução feitas por meio da facade `Head` substituem os metadados de rota para dados dependentes da requisição. Controladores e actions são os locais mais comuns para fazer essas chamadas:

```php
use App\Models\Post;
use Laravel\Head\Facades\Head;

public function show(Post $post)
{
    Head::title($post->title)
        ->description($post->description);

    return view('posts.show', ['post' => $post]);
}
```

Múltiplas chamadas em tempo de execução são mescladas na ordem em que são executadas. Para campos de valor único, como título, descrição, URL canônica e diretivas de robots, a chamada posterior tem precedência. Campos repetíveis mantêm múltiplas entradas, mas adicionar a mesma chave novamente atualiza a entrada anterior. Para o método `ogImage`, a URL é a chave:

```php
Head::ogImage('/images/cover.jpg', alt: 'Draft cover')
    ->ogImage('/images/gallery.jpg', alt: 'Gallery image')
    ->ogImage('/images/cover.jpg', alt: 'Final cover', width: 1200, height: 630);
```

```html
<meta property="og:image" content="/images/cover.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="Final cover">
<meta property="og:image" content="/images/gallery.jpg">
<meta property="og:image:alt" content="Gallery image">
```

A mídia Open Graph herdada dos seus padrões atua como fallback. Quando metadados de rota, em tempo de execução ou de erro definem sua própria mídia do mesmo tipo, a mídia padrão é substituída em vez de mesclada, então um `og:image` da página tem precedência sobre uma imagem padrão de todo o site.

Você pode definir metadados condicionais fluentemente usando os métodos `when` e `unless`:

```php
Head::title($post->title)
    ->when($post->isDraft(), fn ($head) => $head->hiddenFromRobots());
```

<a name="error-pages"></a>
### Páginas de Erro

Normalmente, você deve registrar os metadados de erro dentro do método `boot` da classe `AppServiceProvider` da sua aplicação:

```php
use Laravel\Head\ErrorPages;
use Laravel\Head\Facades\Head;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Head::errors(function (ErrorPages $errors) {
        $errors->defaults(robots: 'noindex, follow');

        $errors->status(
            404,
            title: 'Page Not Found',
            description: 'The page you are looking for could not be found.',
        );
    });
}
```

Os métodos `defaults` e `status` também aceitam o mesmo callback do builder fluente usado por `Head::defaults()`:

```php
use Laravel\Head\ErrorPages;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::errors(function (ErrorPages $errors) {
    $errors->status(404, fn (HeadBuilder $head) => $head
        ->title('Page Not Found')
        ->description('The page you are looking for could not be found.'));
});
```

Quando uma resposta é renderizada para um status de erro registrado, esses metadados têm precedência sobre todas as outras camadas.

O Laravel detecta automaticamente o status da resposta ao renderizar uma view de erro ou executar um hook da fase de resposta, como o método `handleExceptionsUsing()` do Inertia. Se você renderizar uma resposta de erro dentro de um callback `$exceptions->render()`, chame `Head::status(404)` antes da renderização para que os metadados de erro sejam aplicados.

<a name="open-graph"></a>
## Open Graph

Você pode definir propriedades Open Graph usando o método `og`. Mídia repetível pode ser adicionada usando os métodos de nível superior, que aceitam argumentos nomeados diretamente:

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\OgType;

Head::og(type: OgType::Article, title: $post->title)
    ->ogImage($post->hero_image_url)
    ->ogImage(
        $post->gallery_image_url,
        alt: $post->gallery_image_alt,
        width: 1200,
        height: 630,
        type: ImageType::Jpeg,
    );
```

Os métodos `ogImage`, `ogVideo` e `ogAudio` aceitam uma URL como primeiro argumento, juntamente com argumentos nomeados opcionais como `alt`, `width`, `height`, `type` e `secureUrl`, onde houver suporte pela especificação Open Graph.

Você pode passar tipos MIME de imagem como casos do enum `ImageType` em qualquer lugar onde a API aceita um `type` de imagem, como `ImageType::Svg`, `ImageType::Png`, `ImageType::Jpeg` e `ImageType::Webp`.

Para uma única imagem Open Graph sem outros atributos, você pode passar o argumento nomeado `image` para o método `og`:

```php
Head::og(
    type: OgType::Website,
    title: $page->title,
    description: $page->description,
    image: $page->og_image_url,
);
```

As chamadas `og(image: ...)` e `ogImage(...)` escrevem na mesma lista de imagens subjacente, então você pode usar a que for mais expressiva no local da chamada. Você pode usar o método [`meta`](#custom-tags) para extensões personalizadas do Open Graph, como propriedades de produto ou artigo.

> [!NOTE]
> `title` e `description` do documento preenchem automaticamente os valores ausentes de `og:title` e `og:description`.

Quando uma página renderiza tags Open Graph sem uma `url`, o Laravel Head usa a [URL canônica](#defaults) da página como valor de `og:url`. Como a URL canônica é resolvida para cada requisição, você pode registrar ambas nos seus padrões:

```php
use Laravel\Head\Enums\OgType;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head
    ->canonical()
    ->og(siteName: 'Laravel', type: OgType::Website));
```

Para uma requisição a `/pricing`, isso renderiza:

```html
<link rel="canonical" href="https://example.com/pricing">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Laravel">
<meta property="og:url" content="https://example.com/pricing">
```

Se nenhuma URL canônica estiver definida, `og:url` é omitido. Uma `url` explícita passada para o método `og` sempre tem precedência sobre a URL canônica.

<a name="twitter-cards"></a>
### Cartões X / Twitter

Para renderizar cartões X / Twitter a partir do mesmo título, descrição e imagem usados pelo Open Graph, registre `twitter()` nos seus padrões:

```php
use Laravel\Head\Enums\TwitterCard;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head->twitter(
    card: TwitterCard::SummaryWithLargeImage,
));
```

Em seguida, defina os metadados no nível da página:

```php
Head::title('Introducing Laravel Head')
    ->description('A fluent API for Laravel document head metadata.')
    ->ogImage('https://example.com/social.jpg', alt: 'Introducing Laravel Head');
```

Isso renderiza as tags do Twitter correspondentes:

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Introducing Laravel Head">
<meta name="twitter:description" content="A fluent API for Laravel document head metadata.">
<meta name="twitter:image" content="https://example.com/social.jpg">
<meta name="twitter:image:alt" content="Introducing Laravel Head">
```

Você pode personalizar páginas individuais com valores explícitos do Twitter:

```php
Head::twitter(title: $post->social_title)
    ->twitterImage($post->social_image_url, alt: $post->title);
```

Os metadados de rota aceitam `twitter` e `twitterImage`.

<a name="theme-colors"></a>
## Cores do Tema

Você pode definir cores do tema globalmente, por rota ou em tempo de execução:

```php
Head::themeColor('#0f172a');
```

Isso renderiza uma tag `<meta name="theme-color">`. Para cores do tema específicas por mídia, você pode usar o enum `Media`:

```php
use Laravel\Head\Enums\Media;

Head::themeColor('#ffffff', media: Media::Light)
    ->themeColor('#111827', media: Media::Dark);
```

O enum `Media` também inclui `Portrait` e `Landscape`. O argumento `media` também aceita uma string de media query personalizada.

Os metadados de rota suportam uma única cor do tema por meio da mesma chave `camelCase`:

```php
Route::view('/dashboard', 'dashboard')->withHead(
    themeColor: '#0f172a',
);
```

<a name="app-metadata-and-icons"></a>
## Metadados e Ícones do Aplicativo

O Laravel Head inclui métodos para metadados comuns de navegador e de aplicativo:

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\Media;

Head::applicationName('Laravel')
    ->colorScheme('light dark')
    ->referrer('strict-origin-when-cross-origin')
    ->viewport('width=device-width, initial-scale=1')
    ->appleWebAppTitle('Laravel')
    ->webAppCapable()
    ->appleWebAppStatusBarStyle('black')
    ->favicon('/favicon.svg', type: ImageType::Svg)
    ->icon('/favicon-32x32.png', type: ImageType::Png, sizes: '32x32')
    ->appleTouchIcon('/apple-touch-icon.png', sizes: '180x180')
    ->appleTouchStartupImage('/launch.png', media: Media::Portrait)
    ->maskIcon('/safari-pinned-tab.svg', color: '#111827')
    ->manifest('/site.webmanifest');
```

O método `favicon` é um alias para o método `icon` e aceita os mesmos argumentos `type`, `sizes` e `media`.

Os metadados de rota usam os mesmos nomes:

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\Media;

Route::view('/dashboard', 'dashboard')->withHead(
    applicationName: 'Laravel',
    colorScheme: 'light dark',
    appleWebAppTitle: 'Laravel',
    webAppCapable: true,
    appleWebAppStatusBarStyle: 'black',
    favicon: [
        ['href' => '/favicon.svg', 'type' => ImageType::Svg],
        ['href' => '/favicon-32x32.png', 'type' => ImageType::Png, 'sizes' => '32x32'],
    ],
    appleTouchIcon: ['href' => '/apple-touch-icon.png', 'sizes' => '180x180'],
    appleTouchStartupImage: ['href' => '/launch.png', 'media' => Media::Portrait],
    manifest: '/site.webmanifest',
);
```

<a name="progressive-web-apps"></a>
## Aplicativos Web Progressivos

O método `pwa` configura as tags `<head>` comuns do documento necessárias para um web app instalável:

```php
Head::pwa(
    name: 'Laravel',
    manifest: '/site.webmanifest',
    themeColor: '#0f172a',
    appleTouchIcon: '/apple-touch-icon.png',
    appleWebAppStatusBarStyle: 'black',
);
```

Isso renderiza o nome do aplicativo, o link do manifest do web app e os metadados standalone do iOS. Se fornecidos, a cor do tema, o estilo da barra de status da Apple e o ícone touch da Apple também são renderizados. Criar o manifest do web app e registrar um service worker permanecem responsabilidade da sua aplicação.

Você pode usar o método `pwa` em padrões ou em metadados em tempo de execução. Os metadados de rota suportam as propriedades individuais mostradas acima.

<a name="performance-and-discovery"></a>
## Desempenho e Descoberta

O Laravel Head renderiza dicas de desempenho, links de paginação, alternativas de locale e descoberta de feed:

```php
Head::preload(asset('fonts/inter.woff2'), as: 'font', crossorigin: true)
    ->prefetch(asset('images/next.webp'))
    ->preconnect('https://cdn.example.com')
    ->dnsPrefetch('https://analytics.example.com')
    ->paginate($posts)
    ->alternates([
        'en' => 'https://example.com/en/about',
        'fr' => 'https://example.com/fr/about',
        'x-default' => 'https://example.com/about',
    ])
    ->feed('/feed', title: 'Laravel RSS')
    ->feed('/feed.atom', type: 'atom', title: 'Laravel Atom');
```

Para assets locais, `preloadAsset()` e `prefetchAsset()` resolvem a URL por meio do helper `asset()` e detectam o atributo `as` a partir da extensão do arquivo. Preloads de fontes incluem automaticamente `crossorigin`, que a especificação de preload exige mesmo para fontes de mesma origem:

```php
Head::preloadAsset('fonts/inter.woff2')
    ->prefetchAsset('images/next.webp');
```

```html
<link rel="preload" href="https://example.com/fonts/inter.woff2" as="font" crossorigin>
<link rel="prefetch" href="https://example.com/images/next.webp" as="image">
```

Você pode passar `as` explicitamente para substituir a detecção. O método `preloadAsset` lançará uma exceção quando o atributo `as` não puder ser detectado a partir da extensão porque os navegadores ignoram preloads sem esse atributo; o método `prefetchAsset` simplesmente o omitirá.

<a name="custom-tags"></a>
## Tags Personalizadas

Para tags sem um método dedicado, use `meta()` e `link()`:

```php
Head::meta('format-detection', 'telephone=no')
    ->meta('article:author', $post->author->name)
    ->link('search', '/opensearch.xml', [
        'type' => 'application/opensearchdescription+xml',
        'title' => 'Laravel Search',
    ])
    ->link('me', 'https://social.example.com/@laravel');
```

Você pode incluir uma media query em uma tag meta quando o navegador deve aplicar a tag somente sob condições correspondentes:

```php
use Laravel\Head\Enums\Media;

Head::meta('theme-color', '#ffffff', media: Media::Light)
    ->meta('theme-color', '#111827', media: Media::Dark);
```

O método `meta` usa o atributo `name` para tags meta regulares. Para chaves que normalmente usam o atributo `property`, como Open Graph (`og:`) ou metadados de artigo (`article:`), o método muda automaticamente:

```php
Head::meta('description', 'About Laravel')
    ->meta('og:title', 'About Laravel');
```

```html
<meta name="description" content="About Laravel">
<meta property="og:title" content="About Laravel">
```

Você pode passar `property: true` ou `property: false` para selecionar explicitamente qualquer um dos atributos.

<a name="schemas"></a>
## Esquemas

Os construtores de esquema integrados cobrem os tipos JSON-LD comuns:

```php
use Laravel\Head\Enums\OfferAvailability;
use Laravel\Head\Facades\Schema;

Head::schema(
    Schema::product()
        ->name($product->name)
        ->offers(
            Schema::offer()
                ->price($product->price)
                ->currency('USD')
                ->availability(OfferAvailability::InStock)
        )
);
```

Os métodos factory integrados são `article`, `blogPosting`, `product`, `offer`, `brand`, `breadcrumbs`, `faq`, `organization`, `person`, `webPage` e `webSite`. Métodos factory desconhecidos criam um objeto de esquema genérico, então você ainda pode expressar tipos personalizados do schema.org.

Quando os dados de esquema JSON-LD são inválidos, o Laravel Head lança uma exceção em ambientes que não são de produção e registra um aviso em produção.

<a name="breadcrumbs"></a>
### Migalhas de Navegação

Os itens de migalha de navegação podem ser adicionados um por um ou em massa. As posições são atribuídas automaticamente na ordem em que os itens são adicionados:

```php
Head::schema(
    Schema::breadcrumbs()->items([
        'Home' => route('home'),
        'Shop' => route('shop.index'),
        'Shoes' => route('shop.category', 'shoes'),
    ])
);
```

Você pode usar o método `item` para acrescentar um único item de breadcrumb:

```php
Schema::breadcrumbs()
    ->item('Home', route('home'))
    ->item('Shop', route('shop.index'));
```

<a name="faqs"></a>
### Perguntas Frequentes

As entradas de FAQ seguem o mesmo padrão. Você pode adicioná-las uma por uma usando o método `question` ou em massa usando o método `questions`:

```php
Head::schema(
    Schema::faq()->questions([
        'What is Laravel Head?' => 'A fluent API for managing the document head.',
        'Is it free?' => 'Yes, it is open source.',
    ])
);
```

<a name="custom-schemas"></a>
### Esquemas Personalizados

Você pode registrar explicitamente tipos de esquema personalizados:

```php
use DateTimeInterface;
use Laravel\Head\Facades\Schema;
use Laravel\Head\Schema\SchemaObject;
use Laravel\Head\SchemaType;

#[SchemaType('JobPosting')]
class JobPosting extends SchemaObject
{
    public function title(string $title): static
    {
        return $this->set('title', $title);
    }

    public function datePosted(DateTimeInterface|string $date): static
    {
        return $this->date('datePosted', $date);
    }
}

Schema::register(JobPosting::class);

Head::schema(
    Schema::jobPosting()
        ->title('Senior Laravel Developer')
        ->datePosted(now())
);
```

<a name="rendering"></a>
## Renderização

O Laravel Head resolve os metadados da página em tags para a resposta atual. Como essas tags são renderizadas depende da stack da sua aplicação.

O renderizador HTML é responsável pela diretiva `@head` e os elementos renderizados que o Laravel Head compartilha com o Inertia por meio da prop `head`. O renderizador em array é responsável por `Head::toArray()` para aplicações que precisam dos metadados resolvidos como dados estruturados.

<a name="blade"></a>
### Blade

Renderize as tags acumuladas no `<head>` do seu layout com a diretiva `@head`:

```blade
<head>
    <meta charset="utf-8">
    @head
</head>
```

A diretiva `@head` renderiza de forma síncrona, então você deve definir os metadados da página antes que o layout seja renderizado.

<a name="livewire"></a>
### Livewire

Aplicações Livewire usam a mesma diretiva `@head` no layout do documento:

```blade
<head>
    @head
</head>

<body>
    {{ $slot }}

    @livewireScripts
</body>
```

Nenhuma configuração específica do Livewire é necessária. Os metadados do Laravel Head são resolvidos por requisição, e o resolver tem escopo de requisição. Portanto, cada visita com `wire:navigate` busca um documento novo cujo resultado do `@head` reflete os metadados da rota de destino. Páginas visitadas usando `wire:navigate` recebem os metadados de rota, em tempo de execução e de erro apropriados sem exigir código de head no nível do componente.

<a name="inertia"></a>
### Inertia

Use a mesma diretiva `@head` no template raiz do seu Inertia, juntamente com os próprios componentes do Inertia:

```blade
<html>
<head>
    <meta charset="utf-8">
    @head

    @viteReactRefresh
    @vite(['resources/css/app.css', 'resources/js/app.tsx'])
    <x-inertia::head />
</head>
<body>
    <x-inertia::app />
</body>
</html>
```

Quando o Inertia está instalado, o Laravel Head compartilha automaticamente o head gerenciado pela página como um array de strings de elementos renderizados sob uma prop `head` em cada objeto de página:

```json
{
    "props": {
        "head": [
            "<title data-inertia=\"title\">Dashboard - Laravel</title>",
            "<meta data-inertia=\"description\" name=\"description\" content=\"Your application overview.\">"
        ]
    }
}
```

Ative a opção `serverHead` do Inertia onde quer que sua aplicação chame `createInertiaApp()`. A opção está disponível no Inertia 3.5 e posteriores:

```js
createInertiaApp({
    // ...
    serverHead: true,
});
```

Cada elemento gerenciado pela página tem uma chave `data-inertia` estável. A diretiva `@head` renderiza o documento inicial, após o qual o Inertia adota esses elementos e os mantém sincronizados durante visitas padrão, [visitas instantâneas](https://inertiajs.com/docs/v3/the-basics/instant-visits) e navegação para frente e para trás. Os elementos estão presentes na resposta HTML inicial, então crawlers e bots de pré-visualização de links podem lê-los sem executar JavaScript. Nenhum componente `<Head>` do lado do cliente é necessário.

Isso funciona com ou sem [renderização do lado do servidor (SSR)](https://inertiajs.com/docs/v3/advanced/server-side-rendering). Se sua aplicação tiver um ponto de entrada SSR separado, ative `serverHead` lá também. O Laravel Head remove automaticamente duplicatas de elementos gerenciados pela página entre `@head` e `<x-inertia::head />`, independentemente da ordem, preservando outros elementos do head produzidos pela SSR em JavaScript.

> [!NOTE]
> Ao adicionar o Laravel Head a uma aplicação Inertia existente, remova quaisquer callbacks de título de `resources/js/app.tsx` e `resources/js/ssr.tsx` para que o Laravel Head possa gerenciar o título final do documento, e mova as tags gerenciadas pelo componente [`<Head>`](https://inertiajs.com/docs/v3/the-basics/title-and-meta) do Inertia para o Laravel Head para que os dois nunca definam o mesmo elemento.

A prop `head` é omitida das respostas de recarregamento parcial, então o Inertia retém o head da última página completa. Visitas instantâneas igualmente retêm o head atual até que a resposta em segundo plano chegue. Se sua aplicação já usa a prop `head`, altere o nome dela em um service provider:

```php
use Laravel\Head\Facades\Head;

public function boot(): void
{
    Head::inertia(prop: '_head');
}
```

Em seguida, aponte o Inertia para a mesma prop com `serverHead: '_head'`.

<a name="static-inertia-tags"></a>
#### Tags Estáticas do Inertia

A maioria das tags deve ficar nos padrões, nos metadados de rota ou nos metadados em tempo de execução para que o Laravel Head possa resolver o valor certo para cada página. Use globais do Inertia apenas para tags do documento renderizadas na primeira resposta HTML e mantidas inalteradas pelo Inertia durante o resto da sessão.

Registre-as em um service provider com `Head::inertiaGlobals()`:

```php
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::inertiaGlobals(function (HeadBuilder $head) {
    $head
        ->viewport('width=device-width, initial-scale=1')
        ->colorScheme('light dark')
        ->icon('/favicon.svg', type: 'image/svg+xml')
        ->appleTouchIcon('/apple-touch-icon.png', sizes: '180x180')
        ->manifest('/site.webmanifest');
});
```

Os globais do Inertia são excluídos da prop `head`, renderizados sem os atributos de propriedade `data-inertia` e nunca atualizados após a primeira resposta. Esses globais são adequados para dicas estáveis do navegador, como viewport, esquema de cores, favicons, ícones touch e manifests. Se uma tag for específica da página, relevante para SEO ou puder ser substituída posteriormente, coloque-a em `defaults`, em metadados de rota ou em metadados em tempo de execução.

Aplicações que precisam dos metadados resolvidos como dados estruturados em vez de tags renderizadas podem chamar `Head::toArray()`. Os dados retornados incluem títulos, valores Open Graph, esquemas JSON-LD e outros metadados resolvidos.
