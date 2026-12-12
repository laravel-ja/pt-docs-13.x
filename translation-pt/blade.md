# Templates Blade

- [Introdução](#introduction)
    - [Supercharging o Blade com o Livewire](#supercharging-blade-with-livewire)
- [Exibindo Dados](#displaying-data)
    - [Codificação de Entidades HTML](#html-entity-encoding)
    - [Blade e Frameworks JavaScript](#blade-and-javascript-frameworks)
- [Diretivas do Blade](#blade-directives)
    - [Instruções If](#if-statements)
    - [Instruções Switch](#switch-statements)
    - [Loops](#loops)
    - [A Variável do Loop](#the-loop-variable)
    - [Classes Condicionais](#conditional-classes)
    - [Atributos Adicionais](#additional-attributes)
    - [Incluindo Subviews](#including-subviews)
    - [A Diretiva `@once`](#the-once-directive)
    - [PHP Puro](#raw-php)
    - [Fontes](#fonts)
    - [Comentários](#comments)
- [Componentes](#components)
    - [Renderizando Componentes](#rendering-components)
    - [Componentes de Índice](#index-components)
    - [Passando Dados para Componentes](#passing-data-to-components)
    - [Atributos de Componentes](#component-attributes)
    - [Palavras-Chave Reservadas](#reserved-keywords)
    - [Slots](#slots)
    - [Views Inline de Componentes](#inline-component-views)
    - [Componentes Dinâmicos](#dynamic-components)
    - [Registrando Componentes Manualmente](#manually-registering-components)
- [Componentes Anônimos](#anonymous-components)
    - [Componentes de Índice Anônimos](#anonymous-index-components)
    - [Propriedades de Dados / Atributos](#data-properties-attributes)
    - [Acessando Dados do Pai](#accessing-parent-data)
    - [Caminhos de Componentes Anônimos](#anonymous-component-paths)
- [Criando Layouts](#building-layouts)
    - [Layouts com Componentes](#layouts-using-components)
    - [Layouts com Herança de Template](#layouts-using-template-inheritance)
- [Formulários](#forms)
    - [Campo CSRF](#csrf-field)
    - [Campo de Método](#method-field)
    - [Erros de Validação](#validation-errors)
- [Pilhas](#stacks)
- [Injeção de Serviços](#service-injection)
- [Renderizando Templates Blade Inline](#rendering-inline-blade-templates)
- [Renderizando Fragmentos Blade](#rendering-blade-fragments)
- [Estendendo o Blade](#extending-blade)
    - [Manipuladores de Echo Personalizados](#custom-echo-handlers)
    - [Instruções If Personalizadas](#custom-if-statements)

<a name="introduction"></a>
## Introdução

O Blade é o mecanismo de templates simples, porém poderoso, incluído no Laravel. Diferentemente de alguns mecanismos de templates em PHP, o Blade não restringe o uso de código PHP puro nos seus templates. Na verdade, todos os templates Blade são compilados para código PHP puro e mantidos em cache até serem modificados, o que significa que o Blade adiciona essencialmente zero de sobrecarga à sua aplicação. Os arquivos de template Blade usam a extensão `.blade.php` e normalmente são armazenados no diretório `resources/views`.

As views Blade podem ser retornadas de rotas ou controladores usando o helper global `view`. É claro que, como mencionado na documentação sobre [views](/docs/{{version}}/views), os dados podem ser passados para a view Blade usando o segundo argumento do helper `view`:

```php
Route::get('/', function () {
    return view('greeting', ['name' => 'Finn']);
});
```

<a name="supercharging-blade-with-livewire"></a>
### Supercharging o Blade com o Livewire

Quer levar seus templates Blade para o próximo nível e criar interfaces dinâmicas com facilidade? Confira o [Laravel Livewire](https://livewire.laravel.com). O Livewire permite escrever componentes Blade aprimorados com funcionalidade dinâmica que, normalmente, só seria possível por meio de frameworks de frontend como React, Svelte ou Vue, oferecendo uma ótima abordagem para criar frontends modernos e reativos, sem as complexidades, a renderização no lado do cliente ou as etapas de build de muitos frameworks JavaScript.

<a name="displaying-data"></a>
## Exibindo Dados

Você pode exibir dados passados para suas views Blade envolvendo a variável com chaves. Por exemplo, dada a seguinte rota:

```php
Route::get('/', function () {
    return view('welcome', ['name' => 'Samantha']);
});
```

Você pode exibir o conteúdo da variável `name` da seguinte forma:

```blade
Hello, {{ $name }}.
```

> [!NOTE]
> As instruções de exibição `{{ }}` do Blade são automaticamente processadas pela função `htmlspecialchars` do PHP para evitar ataques XSS.

Você não está limitado a exibir o conteúdo das variáveis passadas para a view. Você também pode exibir os resultados de qualquer função PHP. Na verdade, você pode colocar qualquer código PHP dentro de uma instrução de exibição do Blade:

```blade
The current UNIX timestamp is {{ time() }}.
```

<a name="html-entity-encoding"></a>
### Codificação de Entidades HTML

Por padrão, o Blade (e a função `e` do Laravel) codifica entidades HTML duas vezes. Se você quiser desativar a codificação dupla, chame o método `Blade::withoutDoubleEncoding` a partir do método `boot` do seu `AppServiceProvider`:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Blade;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Blade::withoutDoubleEncoding();
    }
}
```

<a name="displaying-unescaped-data"></a>
#### Exibindo Dados Não Escapados

Por padrão, as instruções `{{ }}` do Blade são automaticamente processadas pela função `htmlspecialchars` do PHP para evitar ataques XSS. Se você não quiser que seus dados sejam escapados, pode usar a seguinte sintaxe:

```blade
Hello, {!! $name !!}.
```

Como alternativa, você pode envolver uma string em uma instância de `Illuminate\Support\HtmlString`. O Blade não escapa essas instâncias, mesmo quando exibidas usando a instrução `{{ }}`:

```php
use Illuminate\Support\HtmlString;

$name = new HtmlString('<strong>Taylor</strong>');
```

```blade
Hello, {{ $name }}.
```

> [!WARNING]
> Tenha muito cuidado ao exibir conteúdo fornecido pelos usuários da sua aplicação. Normalmente, você deve usar a sintaxe escapada com chaves duplas para evitar ataques XSS ao exibir dados fornecidos pelo usuário.

<a name="blade-and-javascript-frameworks"></a>
### Blade e Frameworks JavaScript

Como muitos frameworks JavaScript também usam chaves "curly" para indicar que uma determinada expressão deve ser exibida no navegador, você pode usar o símbolo `@` para informar ao mecanismo de renderização do Blade que uma expressão deve permanecer intacta. Por exemplo:

```blade
<h1>Laravel</h1>

Hello, @{{ name }}.
```

Neste exemplo, o símbolo `@` será removido pelo Blade; no entanto, a expressão `{{ name }}` permanecerá intacta pelo mecanismo do Blade, permitindo que ela seja renderizada pelo seu framework JavaScript.

O símbolo `@` também pode ser usado para escapar diretivas do Blade:

```blade
{{-- Blade template --}}
@@if()

<!-- HTML output -->
@if()
```

<a name="rendering-json"></a>
#### Renderizando JSON

Às vezes, você pode passar um array para sua view com a intenção de renderizá-lo como JSON para inicializar uma variável JavaScript. Por exemplo:

```blade
<script>
    var app = <?php echo json_encode($array); ?>;
</script>
```

No entanto, em vez de chamar `json_encode` manualmente, você pode usar o método `Illuminate\Support\Js::from`. O método `from` aceita os mesmos argumentos da função `json_encode` do PHP; no entanto, ele garante que o JSON resultante seja escapado corretamente para inclusão em aspas HTML. O método `from` retorna uma instrução JavaScript em formato de string `JSON.parse` que converterá o objeto ou array fornecido em um objeto JavaScript válido:

```blade
<script>
    var app = {{ Illuminate\Support\Js::from($array) }};
</script>
```

As versões mais recentes do esqueleto da aplicação Laravel incluem uma facade `Js`, que fornece acesso conveniente a essa funcionalidade dentro dos seus templates Blade:

```blade
<script>
    var app = {{ Js::from($array) }};
</script>
```

> [!WARNING]
> Você deve usar o método `Js::from` apenas para renderizar variáveis existentes como JSON. Os templates Blade são baseados em expressões regulares e tentar passar uma expressão complexa para a diretiva pode causar falhas inesperadas.

<a name="the-at-verbatim-directive"></a>
#### A Diretiva `@verbatim`

Se você estiver exibindo variáveis JavaScript em uma parte grande do seu template, pode envolver o HTML na diretiva `@verbatim` para não precisar prefixar cada instrução de exibição do Blade com um símbolo `@`:

```blade
@verbatim
    <div class="container">
        Hello, {{ name }}.
    </div>
@endverbatim
```

<a name="blade-directives"></a>
## Diretivas do Blade

Além da herança de templates e da exibição de dados, o Blade também fornece atalhos convenientes para estruturas de controle comuns do PHP, como instruções condicionais e loops. Esses atalhos oferecem uma maneira muito limpa e concisa de trabalhar com estruturas de controle do PHP, ao mesmo tempo em que permanecem familiares em relação às suas contrapartes em PHP.

<a name="if-statements"></a>
### Instruções If

Você pode construir instruções `if` usando as diretivas `@if`, `@elseif`, `@else` e `@endif`. Essas diretivas funcionam exatamente como suas contrapartes em PHP:

```blade
@if (count($records) === 1)
    I have one record!
@elseif (count($records) > 1)
    I have multiple records!
@else
    I don't have any records!
@endif
```

Por conveniência, o Blade também fornece uma diretiva `@unless`:

```blade
@unless (Auth::check())
    You are not signed in.
@endunless
```

Além das diretivas condicionais já discutidas, as diretivas `@isset` e `@empty` podem ser usadas como atalhos convenientes para suas respectivas funções PHP:

```blade
@isset($records)
    // $records is defined and is not null...
@endisset

@empty($records)
    // $records is "empty"...
@endempty
```

<a name="authentication-directives"></a>
#### Diretivas de Autenticação

As diretivas `@auth` e `@guest` podem ser usadas para determinar rapidamente se o usuário atual está [autenticado](/docs/{{version}}/authentication) ou é um convidado:

```blade
@auth
    // The user is authenticated...
@endauth

@guest
    // The user is not authenticated...
@endguest
```

Se necessário, você pode especificar o guard de autenticação que deve ser verificado ao usar as diretivas `@auth` e `@guest`:

```blade
@auth('admin')
    // The user is authenticated...
@endauth

@guest('admin')
    // The user is not authenticated...
@endguest
```

<a name="environment-directives"></a>
#### Diretivas de Ambiente

Você pode verificar se a aplicação está em execução no ambiente de produção usando a diretiva `@production`:

```blade
@production
    // Production specific content...
@endproduction
```

Ou você pode determinar se a aplicação está em execução em um ambiente específico usando a diretiva `@env`:

```blade
@env('staging')
    // The application is running in "staging"...
@endenv

@env(['staging', 'production'])
    // The application is running in "staging" or "production"...
@endenv
```

<a name="section-directives"></a>
#### Diretivas de Seção

Você pode determinar se uma seção de herança de template tem conteúdo usando a diretiva `@hasSection`:

```blade
@hasSection('navigation')
    <div class="pull-right">
        @yield('navigation')
    </div>

    <div class="clearfix"></div>
@endif
```

Você pode usar a diretiva `sectionMissing` para determinar se uma seção não tem conteúdo:

```blade
@sectionMissing('navigation')
    <div class="pull-right">
        @include('default-navigation')
    </div>
@endif
```

<a name="session-directives"></a>
#### Diretivas de Sessão

A diretiva `@session` pode ser usada para determinar se existe um valor de [sessão](/docs/{{version}}/session). Se o valor da sessão existir, o conteúdo do template dentro das diretivas `@session` e `@endsession` será avaliado. Dentro do conteúdo da diretiva `@session`, você pode exibir a variável `$value` para mostrar o valor da sessão:

```blade
@session('status')
    <div class="p-4 bg-green-100">
        {{ $value }}
    </div>
@endsession
```

<a name="context-directives"></a>
#### Diretivas de Contexto

A diretiva `@context` pode ser usada para determinar se existe um valor de [contexto](/docs/{{version}}/context). Se o valor do contexto existir, o conteúdo do template dentro das diretivas `@context` e `@endcontext` será avaliado. Dentro do conteúdo da diretiva `@context`, você pode exibir a variável `$value` para mostrar o valor do contexto:

```blade
@context('canonical')
    <link href="{{ $value }}" rel="canonical">
@endcontext
```

<a name="switch-statements"></a>
### Instruções Switch

As instruções switch podem ser construídas usando as diretivas `@switch`, `@case`, `@break`, `@default` e `@endswitch`:

```blade
@switch($i)
    @case(1)
        First case...
        @break

    @case(2)
        Second case...
        @break

    @default
        Default case...
@endswitch
```

<a name="loops"></a>
### Loops

Além das instruções condicionais, o Blade fornece diretivas simples para trabalhar com as estruturas de loop do PHP. Novamente, cada uma dessas diretivas funciona exatamente como sua contraparte em PHP:

```blade
@for ($i = 0; $i < 10; $i++)
    The current value is {{ $i }}
@endfor

@foreach ($users as $user)
    <p>This is user {{ $user->id }}</p>
@endforeach

@forelse ($users as $user)
    <li>{{ $user->name }}</li>
@empty
    <p>No users</p>
@endforelse

@while (true)
    <p>I'm looping forever.</p>
@endwhile
```

> [!NOTE]
> Ao iterar por um loop `foreach`, você pode usar a [variável do loop](#the-loop-variable) para obter informações valiosas sobre o loop, como se você está na primeira ou na última iteração do loop.

Ao usar loops, você também pode pular a iteração atual ou encerrar o loop usando as diretivas `@continue` e `@break`:

```blade
@foreach ($users as $user)
    @if ($user->type == 1)
        @continue
    @endif

    <li>{{ $user->name }}</li>

    @if ($user->number == 5)
        @break
    @endif
@endforeach
```

Você também pode incluir a condição de continuação ou de encerramento dentro da declaração da diretiva:

```blade
@foreach ($users as $user)
    @continue($user->type == 1)

    <li>{{ $user->name }}</li>

    @break($user->number == 5)
@endforeach
```

<a name="the-loop-variable"></a>
### A Variável do Loop

Ao iterar por um loop `foreach`, uma variável `$loop` estará disponível dentro do seu loop. Essa variável fornece acesso a algumas informações úteis, como o índice atual do loop e se esta é a primeira ou a última iteração do loop:

```blade
@foreach ($users as $user)
    @if ($loop->first)
        This is the first iteration.
    @endif

    @if ($loop->last)
        This is the last iteration.
    @endif

    <p>This is user {{ $user->id }}</p>
@endforeach
```

Se você estiver em um loop aninhado, poderá acessar a variável `$loop` do loop pai por meio da propriedade `parent`:

```blade
@foreach ($users as $user)
    @foreach ($user->posts as $post)
        @if ($loop->parent->first)
            This is the first iteration of the parent loop.
        @endif
    @endforeach
@endforeach
```

A variável `$loop` também contém diversas outras propriedades úteis:

<div class="overflow-auto">

| Propriedade | Descrição |
| ------------------ | ------------------------------------------------------ |
| `$loop->index` | O índice da iteração atual do loop (começa em 0). |
| `$loop->iteration` | A iteração atual do loop (começa em 1). |
| `$loop->remaining` | As iterações restantes no loop. |
| `$loop->count` | O número total de itens no array que está sendo iterado. |
| `$loop->first` | Se esta é a primeira iteração do loop. |
| `$loop->last` | Se esta é a última iteração do loop. |
| `$loop->even` | Se esta é uma iteração par do loop. |
| `$loop->odd` | Se esta é uma iteração ímpar do loop. |
| `$loop->depth` | O nível de aninhamento do loop atual. |
| `$loop->parent` | Quando estiver em um loop aninhado, a variável do loop pai. |

</div>

<a name="conditional-classes"></a>
### Classes e Estilos Condicionais

A diretiva `@class` compila condicionalmente uma string de classe CSS. A diretiva aceita um array de classes em que a chave do array contém a classe ou classes que você deseja adicionar, enquanto o valor é uma expressão booleana. Se o elemento do array tiver uma chave numérica, ele sempre será incluído na lista de classes renderizada:

```blade
@php
    $isActive = false;
    $hasError = true;
@endphp

<span @class([
    'p-4',
    'font-bold' => $isActive,
    'text-gray-500' => ! $isActive,
    'bg-red' => $hasError,
])></span>

<span class="p-4 text-gray-500 bg-red"></span>
```

Da mesma forma, a diretiva `@style` pode ser usada para adicionar estilos CSS inline condicionalmente a um elemento HTML:

```blade
@php
    $isActive = true;
@endphp

<span @style([
    'background-color: red',
    'font-weight: bold' => $isActive,
])></span>

<span style="background-color: red; font-weight: bold;"></span>
```

<a name="additional-attributes"></a>
### Atributos Adicionais

Por conveniência, você pode usar a diretiva `@checked` para indicar facilmente se um determinado input de checkbox HTML está "marcado". Essa diretiva exibirá `checked` se a condição fornecida for avaliada como `true`:

```blade
<input
    type="checkbox"
    name="active"
    value="active"
    @checked(old('active', $user->active))
/>
```

Da mesma forma, a diretiva `@selected` pode ser usada para indicar se uma determinada opção de select deve ser "selecionada":

```blade
<select name="version">
    @foreach ($product->versions as $version)
        <option value="{{ $version }}" @selected(old('version') == $version)>
            {{ $version }}
        </option>
    @endforeach
</select>
```

Além disso, a diretiva `@disabled` pode ser usada para indicar se um determinado elemento deve estar "desativado":

```blade
<button type="submit" @disabled($errors->isNotEmpty())>Submit</button>
```

Além disso, a diretiva `@readonly` pode ser usada para indicar se um determinado elemento deve estar "somente leitura":

```blade
<input
    type="email"
    name="email"
    value="email@laravel.com"
    @readonly($user->isNotAdmin())
/>
```

Além disso, a diretiva `@required` pode ser usada para indicar se um determinado elemento deve ser "obrigatório":

```blade
<input
    type="text"
    name="title"
    value="title"
    @required($user->isAdmin())
/>
```

<a name="including-subviews"></a>
### Incluindo Subviews

> [!NOTE]
> Embora você tenha liberdade para usar a diretiva `@include`, os [componentes](#components) do Blade fornecem funcionalidade semelhante e oferecem diversos benefícios em relação à diretiva `@include`, como vinculação de dados e de atributos.

A diretiva `@include` do Blade permite incluir uma view Blade dentro de outra view. Todas as variáveis disponíveis para a view pai serão disponibilizadas para a view incluída:

```blade
<div>
    @include('shared.errors')

    <form>
        <!-- Form Contents -->
    </form>
</div>
```

Embora a view incluída herde todos os dados disponíveis na view pai, você também pode passar um array de dados adicionais que devem ser disponibilizados para a view incluída:

```blade
@include('view.name', ['status' => 'complete'])
```

Se você tentar usar `@include` para incluir uma view que não existe, o Laravel lançará um erro. Se você quiser incluir uma view que pode ou não estar presente, use a diretiva `@includeIf`:

```blade
@includeIf('view.name', ['status' => 'complete'])
```

Se você quiser usar `@include` para incluir uma view se uma determinada expressão booleana for avaliada como `true` ou `false`, pode usar as diretivas `@includeWhen` e `@includeUnless`:

```blade
@includeWhen($boolean, 'view.name', ['status' => 'complete'])

@includeUnless($boolean, 'view.name', ['status' => 'complete'])
```

Para incluir a primeira view existente a partir de uma lista fornecida de views, você pode usar a diretiva `includeFirst`:

```blade
@includeFirst(['custom.admin', 'admin'], ['status' => 'complete'])
```

Se você quiser incluir uma view sem herdar nenhuma variável da view pai, pode usar a diretiva `@includeIsolated`. A view incluída terá acesso apenas às variáveis que você passar explicitamente:

```blade
@includeIsolated('view.name', ['user' => $user])
```

> [!WARNING]
> Você deve evitar usar as constantes `__DIR__` e `__FILE__` nas suas views Blade, pois elas se referirão ao local da view compilada e em cache.

<a name="rendering-views-for-collections"></a>
#### Renderizando Views para Coleções

Você pode combinar loops e includes em uma única linha com a diretiva `@each` do Blade:

```blade
@each('view.name', $jobs, 'job')
```

O primeiro argumento da diretiva `@each` é a view a ser renderizada para cada elemento do array ou da coleção. O segundo argumento é o array ou a coleção sobre a qual você deseja iterar, enquanto o terceiro argumento é o nome da variável que será atribuída à iteração atual dentro da view. Portanto, por exemplo, se você estiver iterando sobre um array de `jobs`, normalmente desejará acessar cada job como uma variável `job` dentro da view. A chave do array da iteração atual estará disponível como a variável `key` dentro da view.

Você também pode passar um quarto argumento para a diretiva `@each`. Esse argumento determina a view que será renderizada se o array fornecido estiver vazio.

```blade
@each('view.name', $jobs, 'job', 'view.empty')
```

> [!WARNING]
> As views renderizadas via `@each` não herdam as variáveis da view pai. Se a view filha precisar dessas variáveis, você deve usar as diretivas `@foreach` e `@include`.

<a name="the-once-directive"></a>
### A Diretiva `@once`

A diretiva `@once` permite definir uma parte do template que será avaliada apenas uma vez por ciclo de renderização. Isso pode ser útil para enviar um determinado trecho de JavaScript para o cabeçalho da página usando [pilhas](#stacks). Por exemplo, se você estiver renderizando um determinado [componente](#components) dentro de um loop, talvez queira enviar o JavaScript para o cabeçalho apenas na primeira vez que o componente for renderizado:

```blade
@once
    @push('scripts')
        <script>
            // Your custom JavaScript...
        </script>
    @endpush
@endonce
```

Como a diretiva `@once` é frequentemente usada em conjunto com as diretivas `@push` ou `@prepend`, as diretivas `@pushOnce` e `@prependOnce` estão disponíveis por conveniência:

```blade
@pushOnce('scripts')
    <script>
        // Your custom JavaScript...
    </script>
@endPushOnce
```

Se você estiver enviando conteúdo duplicado a partir de dois templates Blade separados, deve fornecer um identificador único como segundo argumento para a diretiva `@pushOnce` para garantir que o conteúdo seja renderizado apenas uma vez:

```blade
<!-- pie-chart.blade.php -->
@pushOnce('scripts', 'chart.js')
    <script src="/chart.js"></script>
@endPushOnce

<!-- line-chart.blade.php -->
@pushOnce('scripts', 'chart.js')
    <script src="/chart.js"></script>
@endPushOnce
```

<a name="raw-php"></a>
### PHP Puro

Em algumas situações, é útil incorporar código PHP nas suas views. Você pode usar a diretiva `@php` do Blade para executar um bloco de PHP puro dentro do seu template:

```blade
@php
    $counter = 1;
@endphp
```

Ou, se você só precisar usar PHP para importar uma classe, pode usar a diretiva `@use`:

```blade
@use('App\Models\Flight')
```

Um segundo argumento pode ser fornecido à diretiva `@use` para criar um alias da classe importada:

```blade
@use('App\Models\Flight', 'FlightModel')
```

Se você tiver várias classes dentro do mesmo namespace, pode agrupar as importações dessas classes:

```blade
@use('App\Models\{Flight, Airport}')
```

A diretiva `@use` também suporta a importação de funções e constantes do PHP, prefixando o caminho de importação com os modificadores `function` ou `const`:

```blade
@use(function App\Helpers\format_currency)
@use(const App\Constants\MAX_ATTEMPTS)
```

Assim como nas importações de classes, aliases também são suportados para funções e constantes:

```blade
@use(function App\Helpers\format_currency, 'formatMoney')
@use(const App\Constants\MAX_ATTEMPTS, 'MAX_TRIES')
```

Importações agrupadas também são suportadas com os modificadores `function` e `const`, permitindo importar vários símbolos do mesmo namespace em uma única diretiva:

```blade
@use(function App\Helpers\{format_currency, format_date})
@use(const App\Constants\{MAX_ATTEMPTS, DEFAULT_TIMEOUT})
```

<a name="fonts"></a>
### Fontes

Ao usar a [otimização de fontes do Vite do Laravel](/docs/{{version}}/vite#working-with-fonts), você pode usar a diretiva `@fonts` para renderizar os links de pré-carregamento de fontes configuradas e o CSS de fonte inline no layout da sua aplicação:

```blade
<!doctype html>
<head>
    {{-- ... --}}

    @fonts
    @vite('resources/js/app.js')
</head>
```

A diretiva `@fonts` renderiza todas as famílias de fontes configuradas no arquivo `vite.config.js`. A diretiva normalmente deve ser colocada no `<head>` do layout raiz da sua aplicação, antes de qualquer conteúdo que use essas fontes.

Se uma página precisar de apenas algumas das suas fontes configuradas, você pode passar um ou mais aliases de fonte para a diretiva:

```blade
{{-- Load a single font alias... --}}
@fonts('sans')

{{-- Load multiple font aliases... --}}
@fonts(['sans', 'mono'])
```

Os aliases de fonte são configurados usando a opção `alias` ao definir fontes na sua configuração do Vite. A diretiva `@fonts` chama o método `fonts` fornecido pela facade `Vite`, que também pode ser invocado diretamente:

```blade
{{ Vite::fonts(['sans', 'mono']) }}
```

<a name="comments"></a>
### Comentários

O Blade também permite definir comentários nas suas views. No entanto, diferentemente dos comentários HTML, os comentários do Blade não são incluídos no HTML retornado pela sua aplicação:

```blade
{{-- This comment will not be present in the rendered HTML --}}
```

<a name="components"></a>
## Componentes

Os componentes e slots fornecem benefícios semelhantes aos de seções, layouts e includes; no entanto, alguns podem achar o modelo mental de componentes e slots mais fácil de entender. Existem duas abordagens para escrever componentes: componentes baseados em classe e componentes anônimos.

Para criar um componente baseado em classe, você pode usar o comando Artisan `make:component`. Para ilustrar como usar componentes, criaremos um componente `Alert` simples. O comando `make:component` colocará o componente no diretório `app/View/Components`:

```shell
php artisan make:component Alert
```

O comando `make:component` também criará um template de view para o componente. A view será colocada no diretório `resources/views/components`. Ao escrever componentes para sua própria aplicação, os componentes são descobertos automaticamente dentro do diretório `app/View/Components` e do diretório `resources/views/components`, portanto normalmente nenhum registro adicional de componentes é necessário.

Você também pode criar componentes dentro de subdiretórios:

```shell
php artisan make:component Forms/Input
```

O comando acima criará um componente `Input` no diretório `app/View/Components/Forms` e a view será colocada no diretório `resources/views/components/forms`.

<a name="manually-registering-package-components"></a>
#### Registrando Componentes de Pacotes Manualmente

Ao escrever componentes para sua própria aplicação, os componentes são descobertos automaticamente dentro do diretório `app/View/Components` e do diretório `resources/views/components`.

No entanto, se você estiver construindo um pacote que utiliza componentes Blade, precisará registrar manualmente sua classe de componente e seu alias de tag HTML. Normalmente, você deve registrar seus componentes no método `boot` do service provider do seu pacote:

```php
use Illuminate\Support\Facades\Blade;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::component('package-alert', Alert::class);
}
```

Depois que seu componente for registrado, ele poderá ser renderizado usando seu alias de tag:

```blade
<x-package-alert/>
```

Como alternativa, você pode usar o método `componentNamespace` para carregar automaticamente classes de componentes por convenção. Por exemplo, um pacote `Nightshade` pode ter componentes `Calendar` e `ColorPicker` que residem dentro do namespace `Nightshade\Views\Components`:

```php
use Illuminate\Support\Facades\Blade;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::componentNamespace('Nightshade\\Views\\Components', 'nightshade');
}
```

Isso permitirá o uso de componentes de pacote pelo namespace do fornecedor usando a sintaxe `package-name::`:

```blade
<x-nightshade::calendar />
<x-nightshade::color-picker />
```

O Blade detectará automaticamente a classe vinculada a esse componente ao converter o nome do componente para PascalCase. Subdiretórios também são suportados usando a notação "ponto".

<a name="rendering-components"></a>
### Renderizando Componentes

Para exibir um componente, você pode usar uma tag de componente Blade em um dos seus templates Blade. As tags de componente Blade começam com a string `x-`, seguida do nome da classe do componente em kebab-case:

```blade
<x-alert/>

<x-user-profile/>
```

Se a classe do componente estiver aninhada mais profundamente dentro do diretório `app/View/Components`, você pode usar o caractere `.` para indicar o aninhamento de diretórios. Por exemplo, se assumirmos que um componente está localizado em `app/View/Components/Inputs/Button.php`, você pode renderizá-lo da seguinte forma:

```blade
<x-inputs.button/>
```

Se você quiser renderizar seu componente condicionalmente, pode definir um método `shouldRender` na sua classe de componente. Se o método `shouldRender` retornar `false`, o componente não será renderizado:

```php
use Illuminate\Support\Str;

/**
 * Whether the component should be rendered
 */
public function shouldRender(): bool
{
    return Str::length($this->message) > 0;
}
```

<a name="index-components"></a>
### Componentes de Índice

Às vezes, os componentes fazem parte de um grupo de componentes e você pode querer agrupar os componentes relacionados dentro de um único diretório. Por exemplo, imagine um componente "card" com a seguinte estrutura de classes:

```text
App\View\Components\Card\Card
App\View\Components\Card\Header
App\View\Components\Card\Body
```

Como o componente raiz `Card` está aninhado dentro de um diretório `Card`, você pode esperar que precisasse renderizar o componente via `<x-card.card>`. No entanto, quando o nome do arquivo de um componente corresponde ao nome do diretório do componente, o Laravel assume automaticamente que esse componente é o componente "raiz" e permite renderizá-lo sem repetir o nome do diretório:

```blade
<x-card>
    <x-card.header>...</x-card.header>
    <x-card.body>...</x-card.body>
</x-card>
```

<a name="passing-data-to-components"></a>
### Passando Dados para Componentes

Você pode passar dados para componentes Blade usando atributos HTML. Valores primitivos codificados manualmente podem ser passados para o componente usando strings simples de atributo HTML. Expressões e variáveis PHP devem ser passadas para o componente por meio de atributos que usam o caractere `:` como prefixo:

```blade
<x-alert type="error" :message="$message"/>
```

Você deve definir todos os atributos de dados do componente no construtor da sua classe. Todas as propriedades públicas de um componente serão disponibilizadas automaticamente para a view do componente. Não é necessário passar os dados para a view a partir do método `render` do componente:

```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;
use Illuminate\View\View;

class Alert extends Component
{
    /**
     * Create the component instance.
     */
    public function __construct(
        public string $type,
        public string $message,
    ) {}

    /**
     * Get the view / contents that represent the component.
     */
    public function render(): View
    {
        return view('components.alert');
    }
}
```

Quando seu componente for renderizado, você pode exibir o conteúdo das variáveis públicas do seu componente exibindo as variáveis pelo nome:

```blade
<div class="alert alert-{{ $type }}">
    {{ $message }}
</div>
```

<a name="casing"></a>
#### Formatação de Nomes (Casing)

Os argumentos do construtor do componente devem ser especificados usando `camelCase`, enquanto `kebab-case` deve ser usado ao referenciar os nomes dos argumentos nos seus atributos HTML. Por exemplo, dado o seguinte construtor de componente:

```php
/**
 * Create the component instance.
 */
public function __construct(
    public string $alertType,
) {}
```

O argumento `$alertType` pode ser fornecido ao componente da seguinte forma:

```blade
<x-alert alert-type="danger" />
```

<a name="short-attribute-syntax"></a>
#### Sintaxe de Atributo Curto

Ao passar atributos para componentes, você também pode usar uma sintaxe de "atributo curto". Isso é frequentemente conveniente, pois os nomes dos atributos frequentemente correspondem aos nomes das variáveis às quais correspondem:

```blade
{{-- Short attribute syntax... --}}
<x-profile :$userId :$name />

{{-- Is equivalent to... --}}
<x-profile :user-id="$userId" :name="$name" />
```

<a name="escaping-attribute-rendering"></a>
#### Escapando a Renderização de Atributos

Como alguns frameworks JavaScript, como o Alpine.js, também usam atributos com prefixo de dois-pontos, você pode usar um prefixo de dois-pontos duplos (`::`) para informar ao Blade que o atributo não é uma expressão PHP. Por exemplo, dado o seguinte componente:

```blade
<x-button ::class="{ danger: isDeleting }">
    Submit
</x-button>
```

O seguinte HTML será renderizado pelo Blade:

```blade
<button :class="{ danger: isDeleting }">
    Submit
</button>
```

<a name="component-methods"></a>
#### Métodos do Componente

Além de as variáveis públicas estarem disponíveis para o template do seu componente, quaisquer métodos públicos do componente podem ser invocados. Por exemplo, imagine um componente que tenha um método `isSelected`:

```php
/**
 * Determine if the given option is the currently selected option.
 */
public function isSelected(string $option): bool
{
    return $option === $this->selected;
}
```

Você pode executar esse método a partir do template do seu componente invocando a variável correspondente ao nome do método:

```blade
<option {{ $isSelected($value) ? 'selected' : '' }} value="{{ $value }}">
    {{ $label }}
</option>
```

<a name="additional-dependencies"></a>
#### Dependências Adicionais

Se seu componente exigir dependências do [service container](/docs/{{version}}/container) do Laravel, você pode listá-las antes de quaisquer atributos de dados do componente e elas serão injetadas automaticamente pelo container:

```php
use App\Services\AlertCreator;

/**
 * Create the component instance.
 */
public function __construct(
    public AlertCreator $creator,
    public string $type,
    public string $message,
) {}
```

<a name="hiding-attributes-and-methods"></a>
#### Ocultando Atributos / Métodos

Se você quiser impedir que alguns métodos ou propriedades públicas sejam expostos como variáveis ao template do seu componente, pode adicioná-los a uma propriedade de array `$except` no seu componente:

```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;

class Alert extends Component
{
    /**
     * The properties / methods that should not be exposed to the component template.
     *
     * @var array
     */
    protected $except = ['type'];

    /**
     * Create the component instance.
     */
    public function __construct(
        public string $type,
    ) {}
}
```

<a name="component-attributes"></a>
### Atributos de Componentes

Já examinamos como passar atributos de dados para um componente; no entanto, às vezes você pode precisar especificar atributos HTML adicionais, como `class`, que não fazem parte dos dados necessários para um componente funcionar. Normalmente, você quer passar esses atributos adicionais para o elemento raiz do template do componente. Por exemplo, imagine que queremos renderizar um componente `alert` da seguinte forma:

```blade
<x-alert type="error" :message="$message" class="mt-4"/>
```

Todos os atributos que não fazem parte do construtor do componente serão adicionados automaticamente ao "attribute bag" do componente. Esse attribute bag é disponibilizado automaticamente ao componente por meio da variável `$attributes`. Todos os atributos podem ser renderizados dentro do componente exibindo essa variável:

```blade
<div {{ $attributes }}>
    <!-- Component content -->
</div>
```

> [!WARNING]
> Usar diretivas como `@env` dentro de tags de componente não é suportado no momento. Por exemplo, `<x-alert :live="@env('production')"/>` não será compilado.

<a name="default-merged-attributes"></a>
#### Atributos Padrão / Mesclados

Às vezes, você pode precisar especificar valores padrão para atributos ou mesclar valores adicionais em alguns dos atributos do componente. Para isso, você pode usar o método `merge` do attribute bag. Esse método é particularmente útil para definir um conjunto de classes CSS padrão que devem ser aplicadas sempre a um componente:

```blade
<div {{ $attributes->merge(['class' => 'alert alert-'.$type]) }}>
    {{ $message }}
</div>
```

Se assumirmos que este componente é utilizado da seguinte forma:

```blade
<x-alert type="error" :message="$message" class="mb-4"/>
```

O HTML final e renderizado do componente aparecerá da seguinte forma:

```blade
<div class="alert alert-error mb-4">
    <!-- Contents of the $message variable -->
</div>
```

<a name="conditionally-merge-classes"></a>
#### Mesclando Classes Condicionalmente

Às vezes, você pode querer mesclar classes se uma determinada condição for `true`. Você pode conseguir isso por meio do método `class`, que aceita um array de classes em que a chave do array contém a classe ou classes que você deseja adicionar, enquanto o valor é uma expressão booleana. Se o elemento do array tiver uma chave numérica, ele sempre será incluído na lista de classes renderizada:

```blade
<div {{ $attributes->class(['p-4', 'bg-red' => $hasError]) }}>
    {{ $message }}
</div>
```

Se você precisar mesclar outros atributos no seu componente, pode encadear o método `merge` ao método `class`:

```blade
<button {{ $attributes->class(['p-4'])->merge(['type' => 'button']) }}>
    {{ $slot }}
</button>
```

> [!NOTE]
> Se você precisar compilar classes condicionalmente em outros elementos HTML que não devem receber atributos mesclados, pode usar a [diretiva `@class`](#conditional-classes).

<a name="non-class-attribute-merging"></a>
#### Mesclagem de Atributos que Não São Classes

Ao mesclar atributos que não são atributos `class`, os valores fornecidos ao método `merge` serão considerados os valores "padrão" do atributo. No entanto, diferentemente do atributo `class`, esses atributos não serão mesclados com valores de atributo injetados. Em vez disso, eles serão sobrescritos. Por exemplo, a implementação de um componente `button` pode ser semelhante à seguinte:

```blade
<button {{ $attributes->merge(['type' => 'button']) }}>
    {{ $slot }}
</button>
```

Para renderizar o componente de botão com um `type` personalizado, ele pode ser especificado ao consumir o componente. Se nenhum tipo for especificado, o tipo `button` será usado:

```blade
<x-button type="submit">
    Submit
</x-button>
```

O HTML renderizado do componente `button` neste exemplo seria:

```blade
<button type="submit">
    Submit
</button>
```

Se você quiser que um atributo diferente de `class` tenha seu valor padrão e valores injetados unidos, pode usar o método `prepends`. Neste exemplo, o atributo `data-controller` sempre começará com `profile-controller` e quaisquer valores adicionais injetados de `data-controller` serão colocados depois desse valor padrão:

```blade
<div {{ $attributes->merge(['data-controller' => $attributes->prepends('profile-controller')]) }}>
    {{ $slot }}
</div>
```

<a name="filtering-attributes"></a>
#### Recuperando e Filtrando Atributos

Você pode filtrar atributos usando o método `filter`. Esse método aceita um closure que deve retornar `true` se você quiser manter o atributo no attribute bag:

```blade
{{ $attributes->filter(fn (string $value, string $key) => $key == 'foo') }}
```

Por conveniência, você pode usar o método `whereStartsWith` para recuperar todos os atributos cujas chaves começam com uma determinada string:

```blade
{{ $attributes->whereStartsWith('wire:model') }}
```

Conversamente, o método `whereDoesntStartWith` pode ser usado para excluir todos os atributos cujas chaves começam com uma determinada string:

```blade
{{ $attributes->whereDoesntStartWith('wire:model') }}
```

Usando o método `first`, você pode renderizar o primeiro atributo em um determinado attribute bag:

```blade
{{ $attributes->whereStartsWith('wire:model')->first() }}
```

Se você quiser verificar se um atributo está presente no componente, pode usar o método `has`. Esse método aceita o nome do atributo como seu único argumento e retorna um booleano indicando se o atributo está presente ou não:

```blade
@if ($attributes->has('class'))
    <div>Class attribute is present</div>
@endif
```

Se um array for passado para o método `has`, o método determinará se todos os atributos fornecidos estão presentes no componente:

```blade
@if ($attributes->has(['name', 'class']))
    <div>All of the attributes are present</div>
@endif
```

O método `hasAny` pode ser usado para determinar se algum dos atributos fornecidos está presente no componente:

```blade
@if ($attributes->hasAny(['href', ':href', 'v-bind:href']))
    <div>One of the attributes is present</div>
@endif
```

Você pode recuperar o valor de um atributo específico usando o método `get`:

```blade
{{ $attributes->get('class') }}
```

O método `only` pode ser usado para recuperar apenas os atributos com as chaves fornecidas:

```blade
{{ $attributes->only(['class']) }}
```

O método `except` pode ser usado para recuperar todos os atributos, exceto aqueles com as chaves fornecidas:

```blade
{{ $attributes->except(['class']) }}
```

<a name="reserved-keywords"></a>
### Palavras-Chave Reservadas

Por padrão, algumas palavras-chave são reservadas para uso interno do Blade para renderizar componentes. As seguintes palavras-chave não podem ser definidas como propriedades públicas ou nomes de métodos dentro dos seus componentes:

<div class="content-list" markdown="1">

- `data`
- `render`
- `resolve`
- `resolveView`
- `shouldRender`
- `view`
- `withAttributes`
- `withName`

</div>

<a name="slots"></a>
### Slots

Você frequentemente precisará passar conteúdo adicional para o seu componente por meio de "slots". Os slots dos componentes são renderizados exibindo a variável `$slot`. Para explorar esse conceito, imagine que um componente `alert` tenha a seguinte marcação:

```blade
<!-- /resources/views/components/alert.blade.php -->

<div class="alert alert-danger">
    {{ $slot }}
</div>
```

Podemos passar conteúdo para o `slot` injetando conteúdo no componente:

```blade
<x-alert>
    <strong>Whoops!</strong> Something went wrong!
</x-alert>
```

Às vezes, um componente pode precisar renderizar vários slots diferentes em locais diferentes dentro do componente. Vamos modificar nosso componente de alerta para permitir a injeção de um slot "title":

```blade
<!-- /resources/views/components/alert.blade.php -->

<span class="alert-title">{{ $title }}</span>

<div class="alert alert-danger">
    {{ $slot }}
</div>
```

Você pode definir o conteúdo do slot nomeado usando a tag `x-slot`. Qualquer conteúdo que não esteja dentro de uma tag `x-slot` explícita será passado para o componente na variável `$slot`:

```xml
<x-alert>
    <x-slot:title>
        Server Error
    </x-slot>

    <strong>Whoops!</strong> Something went wrong!
</x-alert>
```

Você pode invocar o método `isEmpty` de um slot para determinar se o slot contém conteúdo:

```blade
<span class="alert-title">{{ $title }}</span>

<div class="alert alert-danger">
    @if ($slot->isEmpty())
        This is default content if the slot is empty.
    @else
        {{ $slot }}
    @endif
</div>
```

Além disso, o método `hasActualContent` pode ser usado para determinar se o slot contém algum conteúdo "real" que não seja um comentário HTML:

```blade
@if ($slot->hasActualContent())
    The scope has non-comment content.
@endif
```

<a name="scoped-slots"></a>
#### Slots com Escopo (Scoped Slots)

Se você tiver usado um framework JavaScript como o Vue, pode estar familiarizado com "slots com escopo", que permitem acessar dados ou métodos do componente dentro do seu slot. Você pode obter comportamento semelhante no Laravel definindo métodos ou propriedades públicas no seu componente e acessando o componente dentro do seu slot por meio da variável `$component`. Neste exemplo, assumiremos que o componente `x-alert` tem um método público `formatAlert` definido na sua classe de componente:

```blade
<x-alert>
    <x-slot:title>
        {{ $component->formatAlert('Server Error') }}
    </x-slot>

    <strong>Whoops!</strong> Something went wrong!
</x-alert>
```

<a name="slot-attributes"></a>
#### Atributos de Slot

Como os componentes Blade, você pode atribuir [atributos](#component-attributes) adicionais aos slots, como nomes de classes CSS:

```xml
<x-card class="shadow-sm">
    <x-slot:heading class="font-bold">
        Heading
    </x-slot>

    Content

    <x-slot:footer class="text-sm">
        Footer
    </x-slot>
</x-card>
```

Para interagir com atributos de slot, você pode acessar a propriedade `attributes` da variável do slot. Para mais informações sobre como interagir com atributos, consulte a documentação sobre [atributos de componentes](#component-attributes):

```blade
@props([
    'heading',
    'footer',
])

<div {{ $attributes->class(['border']) }}>
    <h1 {{ $heading->attributes->class(['text-lg']) }}>
        {{ $heading }}
    </h1>

    {{ $slot }}

    <footer {{ $footer->attributes->class(['text-gray-700']) }}>
        {{ $footer }}
    </footer>
</div>
```

<a name="inline-component-views"></a>
### Views Inline de Componentes

Para componentes muito pequenos, pode ser trabalhoso gerenciar tanto a classe do componente quanto o template de view do componente. Por esse motivo, você pode retornar a marcação do componente diretamente do método `render`, envolvendo-a em uma instância de `Illuminate\View\RawTemplate`:

```php
use Illuminate\View\RawTemplate;

/**
 * Get the view / contents that represent the component.
 */
public function render(): RawTemplate
{
    return new RawTemplate(<<<'blade'
        <div class="alert alert-danger">
            {{ $slot }}
        </div>
    blade);
}
```

> [!WARNING]
> Um `RawTemplate` é compilado e executado como Blade, então o conteúdo injetado pode permitir a execução remota de código. Nunca construa o template a partir de dados não confiáveis. Em vez disso, passe os dados para o componente e exiba-os usando a sintaxe `{{ }}` escapada do Blade.

<a name="generating-inline-view-components"></a>
#### Gerando Componentes de View Inline

Para criar um componente que renderiza uma view inline, você pode usar a opção `inline` ao executar o comando `make:component`:

```shell
php artisan make:component Alert --inline
```

<a name="using-attributes-slots-within-component-class"></a>
#### Acessando Atributos e Slots em Views Inline

Se você precisar do nome do componente, dos atributos ou do slot dentro do método `render` da classe, pode retornar um closure. O closure recebe um array `$data` como seu único argumento:

```php
use Closure;
use Illuminate\View\RawTemplate;

/**
 * Get the view / contents that represent the component.
 */
public function render(): Closure
{
    return function (array $data) {
        // $data['componentName'];
        // $data['attributes'];
        // $data['slot'];

        if ($data['slot']->isEmpty()) {
            return new RawTemplate('<div {{ $attributes }}>No content provided.</div>');
        }

        return new RawTemplate('<div {{ $attributes }}>{{ $slot }}</div>');
    };
}
```

O `componentName` é igual ao nome usado na tag HTML depois do prefixo `x-`. Portanto, o `componentName` de `<x-alert />` será `alert`. O elemento `attributes` conterá todos os atributos que estavam presentes na tag HTML. O elemento `slot` é uma instância de `Illuminate\View\ComponentSlot` com o conteúdo do slot do componente.

O closure deve retornar o nome de uma view ou uma instância de `RawTemplate`.

> [!WARNING]
> Os elementos do array `$data` devem ser tratados como não confiáveis, pois contêm os atributos e o conteúdo do slot passado para o componente. Nunca os incorpore ao template retornado pelo seu closure, pois isso pode permitir a execução remota de código.

<a name="dynamic-components"></a>
### Componentes Dinâmicos

Às vezes, você pode precisar renderizar um componente, mas não saber qual componente deve ser renderizado até o runtime. Nessa situação, você pode usar o componente interno `dynamic-component` do Laravel para renderizar o componente com base em um valor ou variável de runtime:

```blade
// $componentName = "secondary-button";

<x-dynamic-component :component="$componentName" class="mt-4" />
```

<a name="manually-registering-components"></a>
### Registrando Componentes Manualmente

> [!NOTE]
> A documentação a seguir sobre o registro manual de componentes é aplicável principalmente a quem está escrevendo pacotes Laravel que incluem componentes de view. Se você não estiver escrevendo um pacote, esta parte da documentação de componentes pode não ser relevante para você.

Ao escrever componentes para sua própria aplicação, os componentes são descobertos automaticamente dentro do diretório `app/View/Components` e do diretório `resources/views/components`.

No entanto, se você estiver construindo um pacote que utiliza componentes Blade ou colocando componentes em diretórios não convencionais, precisará registrar manualmente sua classe de componente e seu alias de tag HTML para que o Laravel saiba onde encontrar o componente. Normalmente, você deve registrar seus componentes no método `boot` do service provider do seu pacote:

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

#### Carregando Automaticamente Componentes de Pacotes

Como alternativa, você pode usar o método `componentNamespace` para carregar automaticamente classes de componentes por convenção. Por exemplo, um pacote `Nightshade` pode ter componentes `Calendar` e `ColorPicker` que residem dentro do namespace `Nightshade\Views\Components`:

```php
use Illuminate\Support\Facades\Blade;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::componentNamespace('Nightshade\\Views\\Components', 'nightshade');
}
```

Isso permitirá o uso de componentes de pacote pelo namespace do fornecedor usando a sintaxe `package-name::`:

```blade
<x-nightshade::calendar />
<x-nightshade::color-picker />
```

O Blade detectará automaticamente a classe vinculada a esse componente ao converter o nome do componente para PascalCase. Subdiretórios também são suportados usando a notação "ponto".

<a name="anonymous-components"></a>
## Componentes Anônimos

Semelhante aos componentes inline, os componentes anônimos fornecem um mecanismo para gerenciar um componente por meio de um único arquivo. No entanto, os componentes anônimos utilizam um único arquivo de view e não têm nenhuma classe associada. Para definir um componente anônimo, basta colocar um template Blade dentro do diretório `resources/views/components` da sua aplicação. Por exemplo, assumindo que você definiu um componente em `resources/views/components/alert.blade.php`, você pode simplesmente renderizá-lo da seguinte forma:

```blade
<x-alert/>
```

Você pode usar o caractere `.` para indicar se um componente está aninhado mais profundamente dentro do diretório `components`. Por exemplo, assumindo que o componente é definido em `resources/views/components/inputs/button.blade.php`, você pode renderizá-lo da seguinte forma:

```blade
<x-inputs.button/>
```

Para criar um componente anônimo via Artisan, você pode usar a flag `--view` ao invocar o comando `make:component`:

```shell
php artisan make:component forms.input --view
```

O comando acima criará um arquivo Blade em `resources/views/components/forms/input.blade.php`, que pode ser renderizado como um componente via `<x-forms.input />`.

<a name="anonymous-index-components"></a>
### Componentes de Índice Anônimos

Às vezes, quando um componente é composto por muitos templates Blade, você pode querer agrupar os templates do componente fornecido dentro de um único diretório. Por exemplo, imagine um componente "accordion" com a seguinte estrutura de diretórios:

```text
/resources/views/components/accordion.blade.php
/resources/views/components/accordion/item.blade.php
```

Essa estrutura de diretórios permite renderizar o componente accordion e seu item da seguinte forma:

```blade
<x-accordion>
    <x-accordion.item>
        ...
    </x-accordion.item>
</x-accordion>
```

No entanto, para renderizar o componente accordion via `x-accordion`, fomos forçados a colocar o template do componente "index" do accordion no diretório `resources/views/components`, em vez de aninhá-lo dentro do diretório `accordion` junto com os outros templates relacionados ao accordion.

Felizmente, o Blade permite colocar um arquivo correspondente ao nome do diretório do componente dentro do próprio diretório do componente. Quando esse template existe, ele pode ser renderizado como o elemento "raiz" do componente, mesmo estando aninhado dentro de um diretório. Portanto, podemos continuar usando a mesma sintaxe Blade fornecida no exemplo acima; no entanto, ajustaremos nossa estrutura de diretórios da seguinte forma:

```text
/resources/views/components/accordion/accordion.blade.php
/resources/views/components/accordion/item.blade.php
```

<a name="data-properties-attributes"></a>
### Propriedades de Dados / Atributos

Como os componentes anônimos não têm nenhuma classe associada, você pode se perguntar como diferenciar quais dados devem ser passados ao componente como variáveis e quais atributos devem ser colocados no [attribute bag](#component-attributes) do componente.

Você pode especificar quais atributos devem ser considerados variáveis de dados usando a diretiva `@props` no topo do template Blade do seu componente. Todos os outros atributos do componente estarão disponíveis por meio do attribute bag do componente. Se você quiser dar um valor padrão a uma variável de dados, pode especificar o nome da variável como chave do array e o valor padrão como valor do array:

```blade
<!-- /resources/views/components/alert.blade.php -->

@props(['type' => 'info', 'message'])

<div {{ $attributes->merge(['class' => 'alert alert-'.$type]) }}>
    {{ $message }}
</div>
```

Dada a definição de componente acima, podemos renderizar o componente da seguinte forma:

```blade
<x-alert type="error" :message="$message" class="mb-4"/>
```

<a name="accessing-parent-data"></a>
### Acessando Dados do Pai

Às vezes, você pode querer acessar dados de um componente pai dentro de um componente filho. Nesses casos, você pode usar a diretiva `@aware`. Por exemplo, imagine que estamos construindo um componente de menu complexo, consistindo de um pai `<x-menu>` e um filho `<x-menu.item>`:

```blade
<x-menu color="purple">
    <x-menu.item>...</x-menu.item>
    <x-menu.item>...</x-menu.item>
</x-menu>
```

O componente `<x-menu>` pode ter uma implementação semelhante à seguinte:

```blade
<!-- /resources/views/components/menu/index.blade.php -->

@props(['color' => 'gray'])

<ul {{ $attributes->merge(['class' => 'bg-'.$color.'-200']) }}>
    {{ $slot }}
</ul>
```

Como a prop `color` foi passada apenas para o pai (`<x-menu>`), ela não estará disponível dentro de `<x-menu.item>`. No entanto, se usarmos a diretiva `@aware`, podemos disponibilizá-la dentro de `<x-menu.item>` também:

```blade
<!-- /resources/views/components/menu/item.blade.php -->

@aware(['color' => 'gray'])

<li {{ $attributes->merge(['class' => 'text-'.$color.'-800']) }}>
    {{ $slot }}
</li>
```

> [!WARNING]
> A diretiva `@aware` não consegue acessar dados do pai que não tenham sido passados explicitamente ao componente pai por meio de atributos HTML. Valores padrão do `@props` que não forem passados explicitamente ao componente pai não podem ser acessados pela diretiva `@aware`.

<a name="anonymous-component-paths"></a>
### Caminhos de Componentes Anônimos

Como discutido anteriormente, os componentes anônimos são normalmente definidos colocando um template Blade dentro do diretório `resources/views/components`. No entanto, ocasionalmente você pode querer registrar outros caminhos de componentes anônimos no Laravel, além do caminho padrão.

O método `anonymousComponentPath` aceita o "caminho" para o local do componente anônimo como seu primeiro argumento e um "namespace" opcional sob o qual os componentes devem ser colocados como seu segundo argumento. Normalmente, esse método deve ser chamado a partir do método `boot` de um dos [service providers](/docs/{{version}}/providers) da sua aplicação:

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Blade::anonymousComponentPath(__DIR__.'/../components');
}
```

Quando os caminhos de componentes são registrados sem um prefixo especificado, como no exemplo acima, eles também podem ser renderizados nos seus componentes Blade sem um prefixo correspondente. Por exemplo, se existir um componente `panel.blade.php` no caminho registrado acima, ele poderá ser renderizado da seguinte forma:

```blade
<x-panel />
```

Namespaces de prefixo podem ser fornecidos como segundo argumento para o método `anonymousComponentPath`:

```php
Blade::anonymousComponentPath(__DIR__.'/../components', 'dashboard');
```

Quando um prefixo é fornecido, os componentes dentro desse "namespace" podem ser renderizados prefixando o namespace do componente ao nome do componente quando o componente é renderizado:

```blade
<x-dashboard::panel />
```

<a name="building-layouts"></a>
## Criando Layouts

<a name="layouts-using-components"></a>
### Layouts com Componentes

A maioria das aplicações web mantém o mesmo layout geral em várias páginas. Seria incrivelmente trabalhoso e difícil de manter nossa aplicação se tivéssemos que repetir todo o HTML do layout em cada view que criamos. Felizmente, é conveniente definir esse layout como um único [componente Blade](#components) e depois usá-lo em toda a nossa aplicação.

<a name="defining-the-layout-component"></a>
#### Definindo o Componente de Layout

Por exemplo, imagine que estamos construindo uma aplicação de lista de "tarefas". Podemos definir um componente `layout` semelhante ao seguinte:

```blade
<!-- resources/views/components/layout.blade.php -->

<html>
    <head>
        <title>{{ $title ?? 'Todo Manager' }}</title>
    </head>
    <body>
        <h1>Todos</h1>
        <hr/>
        {{ $slot }}
    </body>
</html>
```

<a name="applying-the-layout-component"></a>
#### Aplicando o Componente de Layout

Depois que o componente `layout` for definido, podemos criar uma view Blade que utiliza o componente. Neste exemplo, definiremos uma view simples que exibe nossa lista de tarefas:

```blade
<!-- resources/views/tasks.blade.php -->

<x-layout>
    @foreach ($tasks as $task)
        <div>{{ $task }}</div>
    @endforeach
</x-layout>
```

Lembre-se: o conteúdo injetado em um componente será fornecido à variável `$slot` padrão dentro do nosso componente `layout`. Como você pode ter notado, nosso `layout` também respeita um slot `$title` se um for fornecido; caso contrário, um título padrão é exibido. Podemos injetar um título personalizado a partir da nossa view de lista de tarefas usando a sintaxe padrão de slot discutida na [documentação de componentes](#components):

```blade
<!-- resources/views/tasks.blade.php -->

<x-layout>
    <x-slot:title>
        Custom Title
    </x-slot>

    @foreach ($tasks as $task)
        <div>{{ $task }}</div>
    @endforeach
</x-layout>
```

Agora que definimos nosso layout e nossas views de lista de tarefas, só precisamos retornar a view `task` a partir de uma rota:

```php
use App\Models\Task;

Route::get('/tasks', function () {
    return view('tasks', ['tasks' => Task::all()]);
});
```

<a name="layouts-using-template-inheritance"></a>
### Layouts com Herança de Template

<a name="defining-a-layout"></a>
#### Definindo um Layout

Layouts também podem ser criados por meio de "herança de template". Essa era a principal forma de construir aplicações antes da introdução dos [componentes](#components).

Para começar, vejamos um exemplo simples. Primeiro, examinaremos um layout de página. Como a maioria das aplicações web mantém o mesmo layout geral em várias páginas, é conveniente definir esse layout como uma única view Blade:

```blade
<!-- resources/views/layouts/app.blade.php -->

<html>
    <head>
        <title>App Name - @yield('title')</title>
    </head>
    <body>
        @section('sidebar')
            This is the master sidebar.
        @show

        <div class="container">
            @yield('content')
        </div>
    </body>
</html>
```

Como você pode ver, este arquivo contém marcação HTML típica. No entanto, observe as diretivas `@section` e `@yield`. A diretiva `@section`, como o nome indica, define uma seção de conteúdo, enquanto a diretiva `@yield` é usada para exibir o conteúdo de uma determinada seção.

Agora que definimos um layout para nossa aplicação, vamos definir uma página filha que herda o layout.

<a name="extending-a-layout"></a>
#### Estendendo um Layout

Ao definir uma view filha, use a diretiva Blade `@extends` para especificar qual layout a view filha deve "herdar". Views que estendem um layout Blade podem injetar conteúdo nas seções do layout usando diretivas `@section`. Lembre-se: como visto no exemplo acima, o conteúdo dessas seções será exibido no layout usando `@yield`:

```blade
<!-- resources/views/child.blade.php -->

@extends('layouts.app')

@section('title', 'Page Title')

@section('sidebar')
    @@parent

    <p>This is appended to the master sidebar.</p>
@endsection

@section('content')
    <p>This is my body content.</p>
@endsection
```

Neste exemplo, a seção `sidebar` está utilizando a diretiva `@@parent` para anexar (em vez de sobrescrever) conteúdo à barra lateral do layout. A diretiva `@@parent` será substituída pelo conteúdo do layout quando a view for renderizada.

> [!NOTE]
> Contrariamente ao exemplo anterior, esta seção `sidebar` termina com `@endsection`, em vez de `@show`. A diretiva `@endsection` definirá apenas uma seção, enquanto `@show` definirá e **renderizará imediatamente** a seção.

A diretiva `@yield` também aceita um valor padrão como seu segundo parâmetro. Esse valor será renderizado se a seção que está sendo exibida for indefinida:

```blade
@yield('content', 'Default content')
```

<a name="forms"></a>
## Formulários

<a name="csrf-field"></a>
### Campo CSRF

Sempre que você definir um formulário HTML na sua aplicação, inclua um campo de token CSRF oculto no formulário para que o middleware de [proteção CSRF](/docs/{{version}}/csrf) possa validar a requisição. Você pode usar a diretiva Blade `@csrf` para gerar o campo do token:

```blade
<form method="POST" action="/profile">
    @csrf

    ...
</form>
```

<a name="method-field"></a>
### Campo de Método

Como os formulários HTML não conseguem fazer requisições `PUT`, `PATCH` ou `DELETE`, você precisará adicionar um campo oculto `_method` para falsificar esses verbos HTTP. A diretiva Blade `@method` pode criar esse campo para você:

```blade
<form action="/foo/bar" method="POST">
    @method('PUT')

    ...
</form>
```

<a name="validation-errors"></a>
### Erros de Validação

A diretiva `@error` pode ser usada para verificar rapidamente se existem [mensagens de erro de validação](/docs/{{version}}/validation#quick-displaying-the-validation-errors) para um determinado atributo. Dentro de uma diretiva `@error`, você pode exibir a variável `$message` para mostrar a mensagem de erro:

```blade
<!-- /resources/views/post/create.blade.php -->

<label for="title">Post Title</label>

<input
    id="title"
    type="text"
    class="@error('title') is-invalid @enderror"
/>

@error('title')
    <div class="alert alert-danger">{{ $message }}</div>
@enderror
```

Como a diretiva `@error` é compilada para uma instrução "if", você pode usar a diretiva `@else` para renderizar conteúdo quando não houver um erro para um atributo:

```blade
<!-- /resources/views/auth.blade.php -->

<label for="email">Email address</label>

<input
    id="email"
    type="email"
    class="@error('email') is-invalid @else is-valid @enderror"
/>
```

Você pode passar [o nome de um error bag específico](/docs/{{version}}/validation#named-error-bags) como segundo parâmetro para a diretiva `@error` para recuperar mensagens de erro de validação em páginas que contêm vários formulários:

```blade
<!-- /resources/views/auth.blade.php -->

<label for="email">Email address</label>

<input
    id="email"
    type="email"
    class="@error('email', 'login') is-invalid @enderror"
/>

@error('email', 'login')
    <div class="alert alert-danger">{{ $message }}</div>
@enderror
```

<a name="stacks"></a>
## Pilhas

O Blade permite enviar conteúdo para pilhas nomeadas que podem ser renderizadas em outro local em outra view ou layout. Isso pode ser particularmente útil para especificar quaisquer bibliotecas JavaScript exigidas pelas suas views filhas:

```blade
@push('scripts')
    <script src="/example.js"></script>
@endpush
```

Se você quiser usar `@push` para enviar conteúdo se uma determinada expressão booleana for avaliada como `true`, pode usar a diretiva `@pushIf`:

```blade
@pushIf($shouldPush, 'scripts')
    <script src="/example.js"></script>
@endPushIf
```

Você pode enviar conteúdo para uma pilha quantas vezes forem necessárias. Para renderizar o conteúdo completo da pilha, passe o nome da pilha para a diretiva `@stack`:

```blade
<head>
    <!-- Head Contents -->

    @stack('scripts')
</head>
```

A diretiva `@stack` renderiza o conteúdo que foi enviado no momento em que é alcançada. O conteúdo enviado posteriormente, como a partir de um componente renderizado abaixo da diretiva `@stack` no mesmo componente de layout, não será incluído. Se você precisar enviar conteúdo a partir desses componentes, coloque a diretiva `@stack` depois deles, por exemplo, no final da tag `<body>`.

Se você quiser prepend (inserir no início) conteúdo no começo de uma pilha, use a diretiva `@prepend`:

```blade
@push('scripts')
    This will be second...
@endpush

// Later...

@prepend('scripts')
    This will be first...
@endprepend
```

A diretiva `@hasstack` pode ser usada para determinar se uma pilha está vazia:

```blade
@hasstack('list')
    <ul>
        @stack('list')
    </ul>
@endif
```

<a name="service-injection"></a>
## Injeção de Serviços

A diretiva `@inject` pode ser usada para recuperar um serviço do [service container](/docs/{{version}}/container) do Laravel. O primeiro argumento passado para `@inject` é o nome da variável na qual o serviço será colocado, enquanto o segundo argumento é o nome da classe ou interface do serviço que você deseja resolver:

```blade
@inject('metrics', 'App\Services\MetricsService')

<div>
    Monthly Revenue: {{ $metrics->monthlyRevenue() }}.
</div>
```

<a name="rendering-inline-blade-templates"></a>
## Renderizando Templates Blade Inline

Às vezes, você pode precisar transformar uma string de template Blade bruta em HTML válido. Você pode fazer isso usando o método `render` fornecido pela facade `Blade`. O método `render` aceita a string do template Blade e um array opcional de dados a serem fornecidos ao template:

```php
use Illuminate\Support\Facades\Blade;

return Blade::render('Hello, {{ $name }}', ['name' => 'Julian Bashir']);
```

O Laravel renderiza templates Blade inline gravando-os no diretório `storage/framework/views`. Se você quiser que o Laravel remova esses arquivos temporários após renderizar o template Blade, pode fornecer o argumento `deleteCachedView` ao método:

```php
return Blade::render(
    'Hello, {{ $name }}',
    ['name' => 'Julian Bashir'],
    deleteCachedView: true
);
```

> [!WARNING]
> A string de template passada para o método `render` é compilada e executada como Blade, então o conteúdo injetado pode permitir a execução remota de código. Nunca construa o template a partir de dados não confiáveis. Em vez disso, passe os dados usando o segundo argumento do método e exiba-os usando a sintaxe `{{ }}` escapada do Blade.

<a name="rendering-blade-fragments"></a>
## Renderizando Fragmentos Blade

Ao usar frameworks de frontend como [Turbo](https://turbo.hotwired.dev/) e [htmx](https://htmx.org/), ocasionalmente você pode precisar retornar apenas uma parte de um template Blade dentro da sua resposta HTTP. Os "fragmentos" do Blade permitem fazer exatamente isso. Para começar, coloque uma parte do seu template Blade dentro das diretivas `@fragment` e `@endfragment`:

```blade
@fragment('user-list')
    <ul>
        @foreach ($users as $user)
            <li>{{ $user->name }}</li>
        @endforeach
    </ul>
@endfragment
```

Depois, ao renderizar a view que utiliza esse template, você pode invocar o método `fragment` para especificar que apenas o fragmento especificado deve ser incluído na resposta HTTP de saída:

```php
return view('dashboard', ['users' => $users])->fragment('user-list');
```

O método `fragmentIf` permite retornar condicionalmente um fragmento de uma view com base em uma determinada condição. Caso contrário, toda a view será retornada:

```php
return view('dashboard', ['users' => $users])
    ->fragmentIf($request->hasHeader('HX-Request'), 'user-list');
```

Os métodos `fragments` e `fragmentsIf` permitem retornar vários fragmentos de view na resposta. Os fragmentos serão concatenados:

```php
view('dashboard', ['users' => $users])
    ->fragments(['user-list', 'comment-list']);

view('dashboard', ['users' => $users])
    ->fragmentsIf(
        $request->hasHeader('HX-Request'),
        ['user-list', 'comment-list']
    );
```

<a name="extending-blade"></a>
## Estendendo o Blade

O Blade permite definir suas próprias diretivas personalizadas usando o método `directive`. Quando o compilador do Blade encontra a diretiva personalizada, ele chamará o callback fornecido com a expressão contida na diretiva.

O exemplo a seguir cria uma diretiva `@datetime($var)` que formata uma determinada `$var`, que deve ser uma instância de `DateTime`:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Blade;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Blade::directive('datetime', function (string $expression) {
            return "<?php echo ($expression)->format('m/d/Y H:i'); ?>";
        });
    }
}
```

Como você pode ver, encadearemos o método `format` a qualquer expressão passada para a diretiva. Portanto, neste exemplo, o PHP final gerado por essa diretiva será:

```php
<?php echo ($var)->format('m/d/Y H:i'); ?>
```

> [!WARNING]
> Depois de atualizar a lógica de uma diretiva Blade, você precisará excluir todas as views Blade em cache. As views Blade em cache podem ser removidas usando o comando Artisan `view:clear`.

<a name="custom-echo-handlers"></a>
### Manipuladores de Echo Personalizados

Se você tentar "exibir" um objeto usando o Blade, o método `__toString` do objeto será invocado. O método [__toString](https://www.php.net/manual/en/language.oop5.magic.php#object.tostring) é um dos "métodos mágicos" incorporados ao PHP. No entanto, às vezes você pode não ter controle sobre o método `__toString` de uma determinada classe, como quando a classe com a qual você está interagindo pertence a uma biblioteca de terceiros.

Nesses casos, o Blade permite registrar um manipulador de echo personalizado para esse tipo específico de objeto. Para isso, você deve invocar o método `stringable` do Blade. O método `stringable` aceita um closure. Esse closure deve usar type-hint para o tipo de objeto pelo qual é responsável renderizar. Normalmente, o método `stringable` deve ser invocado dentro do método `boot` da classe `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Support\Facades\Blade;
use Money\Money;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Blade::stringable(function (Money $money) {
        return $money->formatTo('en_GB');
    });
}
```

Depois que seu manipulador de echo personalizado for definido, você poderá simplesmente exibir o objeto no seu template Blade:

```blade
Cost: {{ $money }}
```

<a name="custom-if-statements"></a>
### Instruções If Personalizadas

Programar uma diretiva personalizada às vezes é mais complexo do que o necessário ao definir instruções condicionais personalizadas simples. Por esse motivo, o Blade fornece um método `Blade::if` que permite definir rapidamente diretivas condicionais personalizadas usando closures. Por exemplo, vamos definir uma condicional personalizada que verifica o "disco" padrão configurado para a aplicação. Podemos fazer isso no método `boot` do nosso `AppServiceProvider`:

```php
use Illuminate\Support\Facades\Blade;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Blade::if('disk', function (string $value) {
        return config('filesystems.default') === $value;
    });
}
```

Depois que a condicional personalizada for definida, você poderá usá-la dentro dos seus templates:

```blade
@disk('local')
    <!-- The application is using the local disk... -->
@elsedisk('s3')
    <!-- The application is using the s3 disk... -->
@else
    <!-- The application is using some other disk... -->
@enddisk

@unlessdisk('local')
    <!-- The application is not using the local disk... -->
@enddisk
```
