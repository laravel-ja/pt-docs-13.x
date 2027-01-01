# Desenvolvimento de Pacotes

- [Introdução](#introduction)
    - [Criando um Pacote](#creating-a-package)
    - [Uma Observação sobre Facades](#a-note-on-facades)
- [Descoberta de Pacotes](#package-discovery)
- [Service Providers](#service-providers)
- [Recursos](#resources)
    - [Configuração](#configuration)
    - [Rotas](#routes)
    - [Migrações](#migrations)
    - [Arquivos de Idioma](#language-files)
    - [Views](#views)
    - [Componentes de View](#view-components)
    - [Comando Artisan "About"](#about-artisan-command)
- [Comandos](#commands)
    - [Comandos de Otimização](#optimize-commands)
    - [Comandos de Recarregamento](#reload-commands)
- [Assets Públicos](#public-assets)
- [Publicando Grupos de Arquivos](#publishing-file-groups)

<a name="introduction"></a>
## Introdução

Os pacotes são a principal maneira de adicionar funcionalidade ao Laravel. Os pacotes podem ser qualquer coisa, desde uma ótima maneira de trabalhar com datas, como o [Carbon](https://github.com/briannesbitt/Carbon), ou um pacote que permite associar arquivos a modelos Eloquent, como a [Laravel Media Library](https://github.com/spatie/laravel-medialibrary) do Spatie.

Existem diferentes tipos de pacotes. Alguns pacotes são autônomos, ou seja, funcionam com qualquer framework PHP. O Carbon e o Pest são exemplos de pacotes autônomos. Qualquer um desses pacotes pode ser usado com o Laravel ao requerê-los no seu arquivo `composer.json`.

Por outro lado, outros pacotes são destinados especificamente para uso com o Laravel. Esses pacotes podem ter rotas, controladores, views e configurações destinados especificamente a aprimorar uma aplicação Laravel. Este guia aborda principalmente o desenvolvimento daqueles pacotes específicos do Laravel.

<a name="creating-a-package"></a>
### Criando um Pacote

A maneira mais fácil de começar a construir um novo pacote Laravel é usar o [esqueleto de pacote oficial do Laravel](https://github.com/laravel/package-skeleton). O esqueleto fornece tudo de que você precisa para construir um pacote Laravel, incluindo um service provider, testes via Pest, análise estática via Larastan, formatação de código via Pint e uma aplicação workbench para desenvolvimento de pacotes de ponta a ponta. Você pode criar um novo pacote usando o comando `package` da [CLI do instalador do Laravel](/docs/{{version}}/installation#creating-a-laravel-project):

```shell
laravel package my-package
```

Um script de configuração interativo personalizará o esqueleto para o seu pacote, configurando seu namespace, service provider e apenas os recursos de que você precisa, como arquivos de configuração, rotas, views, traduções, migrações, assets, comandos e uma facade.

<a name="a-note-on-facades"></a>
### Uma Observação sobre Facades

Ao escrever uma aplicação Laravel, geralmente não importa se você usa contratos ou facades, pois ambos oferecem níveis de testabilidade essencialmente iguais. No entanto, ao escrever pacotes, seu pacote normalmente não terá acesso a todos os helpers de teste do Laravel. Se você quiser poder escrever os testes do seu pacote como se o pacote estivesse instalado dentro de uma aplicação Laravel típica, você pode usar o pacote [Orchestral Testbench](https://github.com/orchestral/testbench).

<a name="package-discovery"></a>
## Descoberta de Pacotes

O arquivo `bootstrap/providers.php` de uma aplicação Laravel contém a lista de service providers que devem ser carregados pelo Laravel. No entanto, em vez de exigir que os usuários adicionem manualmente seu service provider à lista, você pode definir o provider na seção `extra` do arquivo `composer.json` do seu pacote para que ele seja carregado automaticamente pelo Laravel. Além dos service providers, você também pode listar quaisquer [facades](/docs/{{version}}/facades) que gostaria que fossem registradas:

```json
"extra": {
    "laravel": {
        "providers": [
            "Barryvdh\\Debugbar\\ServiceProvider"
        ],
        "aliases": {
            "Debugbar": "Barryvdh\\Debugbar\\Facade"
        }
    }
},
```

Depois que seu pacote for configurado para descoberta, o Laravel registrará automaticamente seus service providers e suas facades quando o pacote for instalado, criando uma experiência de instalação conveniente para os usuários do seu pacote.

<a name="opting-out-of-package-discovery"></a>
#### Desativando a Descoberta de Pacotes

Se você for o consumidor de um pacote e quiser desativar a descoberta de pacotes para um pacote, você pode listar o nome do pacote na seção `extra` do arquivo `composer.json` da sua aplicação:

```json
"extra": {
    "laravel": {
        "dont-discover": [
            "barryvdh/laravel-debugbar"
        ]
    }
},
```

Você pode desativar a descoberta de pacotes para todos os pacotes usando o caractere `*` dentro da diretiva `dont-discover` da sua aplicação:

```json
"extra": {
    "laravel": {
        "dont-discover": [
            "*"
        ]
    }
},
```

<a name="service-providers"></a>
## Service Providers

[Service providers](/docs/{{version}}/providers) são o ponto de conexão entre seu pacote e o Laravel. Um service provider é responsável por registrar bindings no [service container](/docs/{{version}}/container) do Laravel e informar ao Laravel onde carregar os recursos do pacote, como views, configuração e arquivos de idioma.

Um service provider estende a classe `Illuminate\Support\ServiceProvider` e contém dois métodos: `register` e `boot`. A classe base `ServiceProvider` está localizada no pacote Composer `illuminate/support`, que você deve adicionar às dependências do seu próprio pacote. Para aprender mais sobre a estrutura e o objetivo dos service providers, confira [sua documentação](/docs/{{version}}/providers).

<a name="resources"></a>
## Recursos

<a name="configuration"></a>
### Configuração

Normalmente, você precisará publicar o arquivo de configuração do seu pacote no diretório `config` da aplicação. Isso permitirá que os usuários do seu pacote substituam facilmente suas opções de configuração padrão. Para permitir que seus arquivos de configuração sejam publicados, chame o método `publishes` a partir do método `boot` do seu service provider:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishes([
        __DIR__.'/../config/courier.php' => config_path('courier.php'),
    ]);
}
```

Agora, quando os usuários do seu pacote executarem o comando `vendor:publish` do Laravel, seu arquivo será copiado para o local de publicação especificado. Depois que sua configuração for publicada, seus valores poderão ser acessados como qualquer outro arquivo de configuração:

```php
$value = config('courier.option');
```

> [!WARNING]
> Você não deve definir closures nos seus arquivos de configuração. Elas não podem ser serializadas corretamente quando os usuários executam o comando Artisan `config:cache`.

<a name="default-package-configuration"></a>
#### Configuração Padrão do Pacote

Você também pode mesclar o arquivo de configuração do seu próprio pacote com a cópia publicada da aplicação. Isso permitirá que seus usuários definam apenas as opções que realmente desejam substituir na cópia publicada do arquivo de configuração. Para mesclar os valores do arquivo de configuração, use o método `mergeConfigFrom` dentro do método `register` do seu service provider.

O método `mergeConfigFrom` aceita o caminho para o arquivo de configuração do seu pacote como seu primeiro argumento e o nome da cópia do arquivo de configuração na aplicação como seu segundo argumento:

```php
/**
 * Register any package services.
 */
public function register(): void
{
    $this->mergeConfigFrom(
        __DIR__.'/../config/courier.php', 'courier'
    );
}
```

> [!WARNING]
> Este método mescla apenas o primeiro nível do array de configuração. Se seus usuários definirem parcialmente um array de configuração multidimensional, as opções ausentes não serão mescladas.

<a name="routes"></a>
### Rotas

Se seu pacote contiver rotas, você pode carregá-las usando o método `loadRoutesFrom`. Este método determinará automaticamente se as rotas da aplicação estão em cache e não carregará seu arquivo de rotas se as rotas já tiverem sido colocadas em cache:

```php
/**
 * Inicialize quaisquer serviços do pacote
 */
public function boot(): void
{
    $this->loadRoutesFrom(__DIR__.'/../routes/web.php');
}
```

<a name="migrations"></a>
### Migrações

Se seu pacote contiver [migrações do banco de dados](/docs/{{version}}/migrations), você pode usar o método `publishesMigrations` para informar ao Laravel que o diretório ou arquivo fornecido contém migrações. Quando o Laravel publicar as migrações, ele atualizará automaticamente o timestamp no nome do arquivo para refletir a data e a hora atuais:

```php
/**
 * Inicialize quaisquer serviços do pacote
 */
public function boot(): void
{
    $this->publishesMigrations([
        __DIR__.'/../database/migrations' => database_path('migrations'),
    ]);
}
```

<a name="language-files"></a>
### Arquivos de Idioma

Se seu pacote contiver [arquivos de idioma](/docs/{{version}}/localization), você pode usar o método `loadTranslationsFrom` para informar ao Laravel como carregá-los. Por exemplo, se seu pacote se chamar `courier`, você deve adicionar o seguinte ao método `boot` do seu service provider:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadTranslationsFrom(__DIR__.'/../lang', 'courier');
}
```

As linhas de tradução do pacote são referenciadas usando a convenção de sintaxe `package::file.line`. Assim, você pode carregar a linha `welcome` do pacote `courier` do arquivo `messages` da seguinte forma:

```php
echo trans('courier::messages.welcome');
```

Você pode registrar arquivos de tradução JSON para seu pacote usando o método `loadJsonTranslationsFrom`. Este método aceita o caminho para o diretório que contém os arquivos de tradução JSON do seu pacote:

```php
/**
 * Inicialize quaisquer serviços do pacote
 */
public function boot(): void
{
    $this->loadJsonTranslationsFrom(__DIR__.'/../lang');
}
```

<a name="publishing-language-files"></a>
#### Publicando Arquivos de Idioma

Se você quiser publicar os arquivos de idioma do seu pacote no diretório `lang/vendor` da aplicação, você pode usar o método `publishes` do service provider. O método `publishes` aceita um array de caminhos do pacote e seus locais de publicação desejados. Por exemplo, para publicar os arquivos de idioma do pacote `courier`, você pode fazer o seguinte:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadTranslationsFrom(__DIR__.'/../lang', 'courier');

    $this->publishes([
        __DIR__.'/../lang' => $this->app->langPath('vendor/courier'),
    ]);
}
```

Agora, quando os usuários do seu pacote executarem o comando Artisan `vendor:publish` do Laravel, os arquivos de idioma do seu pacote serão publicados no local de publicação especificado.

<a name="views"></a>
### Views

Para registrar as [views](/docs/{{version}}/views) do seu pacote no Laravel, você precisa informar ao Laravel onde as views estão localizadas. Você pode fazer isso usando o método `loadViewsFrom` do service provider. O método `loadViewsFrom` aceita dois argumentos: o caminho para os templates de view e o nome do seu pacote. Por exemplo, se o nome do seu pacote for `courier`, você adicionaria o seguinte ao método `boot` do seu service provider:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadViewsFrom(__DIR__.'/../resources/views', 'courier');
}
```

As views do pacote são referenciadas usando a convenção de sintaxe `package::view`. Assim, depois que o caminho da sua view for registrado em um service provider, você pode carregar a view `dashboard` do pacote `courier` da seguinte forma:

```php
Route::get('/dashboard', function () {
    return view('courier::dashboard');
});
```

<a name="overriding-package-views"></a>
#### Substituindo Views do Pacote

Quando você usa o método `loadViewsFrom`, o Laravel na verdade registra dois locais para suas views: o diretório `resources/views/vendor` da aplicação e o diretório que você especificar. Assim, usando o pacote `courier` como exemplo, o Laravel primeiro verificará se uma versão personalizada da view foi colocada no diretório `resources/views/vendor/courier` pelo desenvolvedor. Em seguida, se a view não tiver sido personalizada, o Laravel pesquisará no diretório de views do pacote que você especificou na sua chamada para `loadViewsFrom`. Isso facilita que os usuários do pacote personalizem / substituam as views do seu pacote.

<a name="publishing-views"></a>
#### Publicando Views

Se você quiser disponibilizar suas views para publicação no diretório `resources/views/vendor` da aplicação, você pode usar o método `publishes` do service provider. O método `publishes` aceita um array de caminhos de views do pacote e seus locais de publicação desejados:

```php
/**
 * Bootstrap the package services.
 */
public function boot(): void
{
    $this->loadViewsFrom(__DIR__.'/../resources/views', 'courier');

    $this->publishes([
        __DIR__.'/../resources/views' => resource_path('views/vendor/courier'),
    ]);
}
```

Agora, quando os usuários do seu pacote executarem o comando Artisan `vendor:publish` do Laravel, suas views serão copiadas para o local de publicação especificado.

<a name="view-components"></a>
### Componentes de View

Se você estiver construindo um pacote que utiliza componentes Blade ou colocando componentes em diretórios não convencionais, você precisará registrar manualmente sua classe de componente e seu alias de tag HTML para que o Laravel saiba onde encontrar o componente. Normalmente, você deve registrar seus componentes no método `boot` do service provider do seu pacote:

```php
use Illuminate\Support\Facades\Blade;
use VendorPackage\View\Components\AlertComponent;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::component('package-alert', AlertComponent::class);
}
```

Depois que seu componente for registrado, ele poderá ser renderizado usando seu alias de tag:

```blade
<x-package-alert/>
```

<a name="autoloading-package-components"></a>
#### Carregando Automaticamente Componentes de Pacotes

Como alternativa, você pode usar o método `componentNamespace` para carregar classes de componentes automaticamente por convenção. Por exemplo, um pacote `Nightshade` pode ter componentes `Calendar` e `ColorPicker` que residem dentro do namespace `Nightshade\Views\Components`:

```php
use Illuminate\Support\Facades\Blade;

/**
 * Inicializar os serviços do seu pacote
 */
public function boot(): void
{
    Blade::componentNamespace('Nightshade\\Views\\Components', 'nightshade');
}
```

Isso permitirá o uso dos componentes do pacote pelo seu namespace de vendor usando a sintaxe `package-name::`:

```blade
<x-nightshade::calendar />
<x-nightshade::color-picker />
```

O Blade detectará automaticamente a classe vinculada a esse componente convertendo o nome do componente para PascalCase. Subdiretórios também são suportados usando a notação de "ponto".

<a name="anonymous-components"></a>
#### Componentes Anônimos

Se seu pacote contiver componentes anônimos, eles devem ser colocados dentro de um diretório `components` do diretório "views" do seu pacote (conforme especificado pelo [método loadViewsFrom](#views)). Em seguida, você pode renderizá-los prefixando o nome do componente com o namespace de view do pacote:

```blade
<x-courier::alert />
```

<a name="about-artisan-command"></a>
### Comando Artisan "About"

O comando Artisan `about` interno do Laravel fornece um resumo do ambiente e da configuração da aplicação. Os pacotes podem enviar informações adicionais para a saída desse comando por meio da classe `AboutCommand`. Normalmente, essas informações podem ser adicionadas a partir do método `boot` do service provider do seu pacote:

```php
use Illuminate\Foundation\Console\AboutCommand;

/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    AboutCommand::add('My Package', fn () => ['Version' => '1.0.0']);
}
```

<a name="commands"></a>
## Comandos

Para registrar os comandos Artisan do seu pacote no Laravel, você pode usar o método `commands`. Este método espera um array de nomes de classes de comando. Depois que os comandos forem registrados, você pode executá-los usando a [CLI do Artisan](/docs/{{version}}/artisan):

```php
use Courier\Console\Commands\InstallCommand;
use Courier\Console\Commands\NetworkCommand;

/**
 * Inicialize quaisquer serviços do pacote
 */
public function boot(): void
{
    if ($this->app->runningInConsole()) {
        $this->commands([
            InstallCommand::class,
            NetworkCommand::class,
        ]);
    }
}
```

<a name="optimize-commands"></a>
### Comandos de Otimização

[O comando optimize](/docs/{{version}}/deployment#optimization) do Laravel coloca em cache a configuração, os eventos, as rotas e as views da aplicação. Usando o método `optimizes`, você pode registrar os próprios comandos Artisan do seu pacote que devem ser invocados quando os comandos `optimize` e `optimize:clear` forem executados:

```php
/**
 * Inicialize quaisquer serviços do pacote
 */
public function boot(): void
{
    if ($this->app->runningInConsole()) {
        $this->optimizes(
            optimize: 'package:optimize',
            clear: 'package:clear-optimizations',
        );
    }
}
```

<a name="reload-commands"></a>
### Comandos de Recarregamento

[O comando reload](/docs/{{version}}/deployment#reloading-services) do Laravel encerra quaisquer serviços em execução para que eles possam ser reiniciados automaticamente por um monitor de processos do sistema. Usando o método `reloads`, você pode registrar os próprios comandos Artisan do seu pacote que devem ser invocados quando o comando `reload` for executado:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    if ($this->app->runningInConsole()) {
        $this->reloads('package:reload');
    }
}
```

<a name="public-assets"></a>
## Assets Públicos

Seu pacote pode ter assets como JavaScript, CSS e imagens. Para publicar esses assets no diretório `public` da aplicação, use o método `publishes` do service provider. Neste exemplo, também adicionaremos uma tag de grupo de assets `public`, que pode ser usada para publicar facilmente grupos de assets relacionados:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishes([
        __DIR__.'/../public' => public_path('vendor/courier'),
    ], 'public');
}
```

Agora, quando os usuários do seu pacote executarem o comando `vendor:publish`, seus assets serão copiados para o local de publicação especificado. Como os usuários normalmente precisarão substituir os assets toda vez que o pacote for atualizado, eles podem usar a flag `--force`:

```shell
php artisan vendor:publish --tag=public --force
```

<a name="publishing-file-groups"></a>
## Publicando Grupos de Arquivos

Você pode querer publicar grupos de assets e recursos do pacote separadamente. Por exemplo, você pode querer permitir que seus usuários publiquem os arquivos de configuração do seu pacote sem serem forçados a publicar os assets do seu pacote. Você pode fazer isso adicionando tags a eles ao chamar o método `publishes` a partir do service provider de um pacote. Por exemplo, vamos usar tags para definir dois grupos de publicação para o pacote `courier` (`courier-config` e `courier-migrations`) no método `boot` do service provider do pacote:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishes([
        __DIR__.'/../config/package.php' => config_path('package.php')
    ], 'courier-config');

    $this->publishesMigrations([
        __DIR__.'/../database/migrations/' => database_path('migrations')
    ], 'courier-migrations');
}
```

Agora seus usuários podem publicar esses grupos separadamente referenciando sua tag ao executar o comando `vendor:publish`:

```shell
php artisan vendor:publish --tag=courier-config
```

Seus usuários também podem publicar todos os arquivos publicáveis definidos pelo service provider do seu pacote usando a flag `--provider`:

```shell
php artisan vendor:publish --provider="Your\Package\ServiceProvider"
```
