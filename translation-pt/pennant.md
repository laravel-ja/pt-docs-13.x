# Laravel Pennant

- [Introdução](#introduction)
- [Instalação](#installation)
- [Configuração](#configuration)
- [Definindo Recursos](#defining-features)
    - [Recursos Baseados em Classes](#class-based-features)
- [Verificando Recursos](#checking-features)
    - [Execução Condicional](#conditional-execution)
    - [A Trait `HasFeatures`](#the-has-features-trait)
    - [Diretiva Blade](#blade-directive)
    - [Middleware](#middleware)
    - [Interceptando Verificações de Recursos](#intercepting-feature-checks)
    - [Cache em Memória](#in-memory-cache)
- [Escopo](#scope)
    - [Especificando o Escopo](#specifying-the-scope)
    - [Escopo Global](#global-scope)
    - [Escopo Padrão](#default-scope)
    - [Escopo Anulável](#nullable-scope)
    - [Identificando o Escopo](#identifying-scope)
    - [Serializando o Escopo](#serializing-scope)
- [Valores Ricos de Recursos](#rich-feature-values)
- [Recuperando Vários Recursos](#retrieving-multiple-features)
- [Carregamento Antecipado](#eager-loading)
- [Atualizando Valores](#updating-values)
    - [Atualizações em Lote](#bulk-updates)
    - [Limpando Recursos](#purging-features)
- [Testes](#testing)
- [Adicionando Drivers Personalizados do Pennant](#adding-custom-pennant-drivers)
    - [Implementando o Driver](#implementing-the-driver)
    - [Registrando o Driver](#registering-the-driver)
    - [Definindo Recursos Externamente](#defining-features-externally)
- [Eventos](#events)

<a name="introduction"></a>
## Introdução

[Laravel Pennant](https://github.com/laravel/pennant) é um pacote simples e leve de feature flags - sem excessos. As feature flags permitem que você lance novos recursos da aplicação de forma incremental e com confiança, faça testes A/B de novos designs de interface, complemente uma estratégia de desenvolvimento baseada em trunk e muito mais.

<a name="installation"></a>
## Instalação

Primeiro, instale o Pennant no seu projeto usando o gerenciador de pacotes Composer:

```shell
composer require laravel/pennant
```

Em seguida, você deve publicar os arquivos de configuração e de migração do Pennant usando o comando Artisan `vendor:publish`:

```shell
php artisan vendor:publish --provider="Laravel\Pennant\PennantServiceProvider"
```

Por fim, você deve executar as migrações do banco de dados da sua aplicação. Isso criará uma tabela `features` que o Pennant usa para dar suporte ao seu driver `database`:

```shell
php artisan migrate
```

<a name="configuration"></a>
## Configuração

Depois de publicar os assets do Pennant, seu arquivo de configuração estará localizado em `config/pennant.php`. Esse arquivo de configuração permite especificar o mecanismo de armazenamento padrão que será usado pelo Pennant para armazenar os valores resolvidos das feature flags.

O Pennant inclui suporte para armazenar valores resolvidos de feature flags em um array em memória por meio do driver `array`. Ou então, o Pennant pode armazenar valores resolvidos de feature flags de forma persistente em um banco de dados relacional por meio do driver `database`, que é o mecanismo de armazenamento padrão usado pelo Pennant.

<a name="defining-features"></a>
## Definindo Recursos

Para definir um recurso, você pode usar o método `define` oferecido pela facade `Feature`. Você precisará fornecer um nome para o recurso, bem como uma closure que será invocada para resolver o valor inicial do recurso.

Normalmente, os recursos são definidos em um service provider usando a facade `Feature`. A closure receberá o "escopo" da verificação do recurso. Na maioria dos casos, o escopo é o usuário atualmente autenticado. Neste exemplo, definiremos um recurso para lançar gradualmente uma nova API para os usuários da nossa aplicação:

```php
<?php

namespace App\Providers;

use App\Models\User;
use Illuminate\Support\Lottery;
use Illuminate\Support\ServiceProvider;
use Laravel\Pennant\Feature;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        Feature::define('new-api', fn (User $user) => match (true) {
            $user->isInternalTeamMember() => true,
            $user->isHighTrafficCustomer() => false,
            default => Lottery::odds(1 / 100),
        });
    }
}
```

Como você pode ver, temos as seguintes regras para o nosso recurso:

- Todos os membros da equipe interna devem estar usando a nova API.
- Qualquer cliente de alto tráfego não deve estar usando a nova API.
- Caso contrário, o recurso deve ser atribuído aleatoriamente aos usuários com chance de 1 em 100 de estar ativo.

Na primeira vez que o recurso `new-api` for verificado para um determinado usuário, o resultado da closure será armazenado pelo driver de armazenamento. Na próxima vez que o recurso for verificado para o mesmo usuário, o valor será recuperado do armazenamento e a closure não será invocada.

Por conveniência, se uma definição de recurso retornar apenas um Lottery, você pode omitir a closure completamente:

    Feature::define('site-redesign', Lottery::odds(1, 1000));

<a name="class-based-features"></a>
### Recursos Baseados em Classes

O Pennant também permite definir recursos baseados em classes. Diferentemente das definições de recursos baseadas em closures, não há necessidade de registrar um recurso baseado em classe em um service provider. Para criar um recurso baseado em classe, você pode invocar o comando Artisan `pennant:feature`. Por padrão, a classe do recurso será colocada no diretório `app/Features` da sua aplicação:

```shell
php artisan pennant:feature NewApi
```

Ao escrever uma classe de recurso, você só precisa definir um método `resolve`, que será invocado para resolver o valor inicial do recurso para um determinado escopo. Novamente, o escopo normalmente será o usuário atualmente autenticado:

```php
<?php

namespace App\Features;

use App\Models\User;
use Illuminate\Support\Lottery;

class NewApi
{
    /**
     * Resolva o valor inicial do recurso
     */
    public function resolve(User $user): mixed
    {
        return match (true) {
            $user->isInternalTeamMember() => true,
            $user->isHighTrafficCustomer() => false,
            default => Lottery::odds(1 / 100),
        };
    }
}
```

Se você quiser resolver manualmente uma instância de um recurso baseado em classe, pode invocar o método `instance` na facade `Feature`:

```php
use App\Features\NewApi;
use Laravel\Pennant\Feature;

$instance = Feature::instance(NewApi::class);
```

> [!NOTE]
> As classes de recurso são resolvidas por meio do [container](/docs/{{version}}/container), então você pode injetar dependências no construtor da classe do recurso quando necessário.

#### Personalizando o Nome Armazenado do Recurso

Por padrão, o Pennant armazenará o nome de classe totalmente qualificado da classe do recurso. Se você quiser desvincular o nome armazenado do recurso da estrutura interna da aplicação, pode adicionar o atributo `Name` à classe do recurso. O valor desse atributo será armazenado no lugar do nome da classe:

```php
<?php

namespace App\Features;

use Laravel\Pennant\Attributes\Name;

#[Name('new-api')]
class NewApi
{
    // ...
}
```

<a name="checking-features"></a>
## Verificando Recursos

Para determinar se um recurso está ativo, você pode usar o método `active` na facade `Feature`. Por padrão, os recursos são verificados em relação ao usuário atualmente autenticado:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Laravel\Pennant\Feature;

class PodcastController
{
    /**
     * Exiba uma listagem do recurso
     */
    public function index(Request $request): Response
    {
        return Feature::active('new-api')
            ? $this->resolveNewApiResponse($request)
            : $this->resolveLegacyApiResponse($request);
    }

    // ...
}
```

Embora os recursos sejam verificados em relação ao usuário atualmente autenticado por padrão, você pode facilmente verificar o recurso em relação a outro usuário ou [escopo](#scope). Para isso, use o método `for` oferecido pela facade `Feature`:

```php
return Feature::for($user)->active('new-api')
    ? $this->resolveNewApiResponse($request)
    : $this->resolveLegacyApiResponse($request);
```

O Pennant também oferece alguns métodos de conveniência adicionais que podem ser úteis ao determinar se um recurso está ativo ou não:

```php
// Determine if all of the given features are active...
Feature::allAreActive(['new-api', 'site-redesign']);

// Determine if any of the given features are active...
Feature::someAreActive(['new-api', 'site-redesign']);

// Determine if a feature is inactive...
Feature::inactive('new-api');

// Determine if all of the given features are inactive...
Feature::allAreInactive(['new-api', 'site-redesign']);

// Determine if any of the given features are inactive...
Feature::someAreInactive(['new-api', 'site-redesign']);
```

> [!NOTE]
> Ao usar o Pennant fora de um contexto HTTP, como em um comando Artisan ou em um job enfileirado, você normalmente deve [especificar explicitamente o escopo do recurso](#specifying-the-scope). Como alternativa, você pode definir um [escopo padrão](#default-scope) que leve em conta tanto contextos HTTP autenticados quanto contextos não autenticados.

<a name="checking-class-based-features"></a>
#### Verificando Recursos Baseados em Classes

Para recursos baseados em classes, você deve fornecer o nome da classe ao verificar o recurso:

```php
<?php

namespace App\Http\Controllers;

use App\Features\NewApi;
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Laravel\Pennant\Feature;

class PodcastController
{
    /**
     * Exiba uma listagem do recurso
     */
    public function index(Request $request): Response
    {
        return Feature::active(NewApi::class)
            ? $this->resolveNewApiResponse($request)
            : $this->resolveLegacyApiResponse($request);
    }

    // ...
}
```

<a name="conditional-execution"></a>
### Execução Condicional

O método `when` pode ser usado para executar de forma fluente uma determinada closure se um recurso estiver ativo. Além disso, uma segunda closure pode ser fornecida e será executada se o recurso estiver inativo:

```php
<?php

namespace App\Http\Controllers;

use App\Features\NewApi;
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Laravel\Pennant\Feature;

class PodcastController
{
    /**
     * Exiba uma listagem do recurso
     */
    public function index(Request $request): Response
    {
        return Feature::when(NewApi::class,
            fn () => $this->resolveNewApiResponse($request),
            fn () => $this->resolveLegacyApiResponse($request),
        );
    }

    // ...
}
```

O método `unless` serve como o inverso do método `when`, executando a primeira closure se o recurso estiver inativo:

```php
return Feature::unless(NewApi::class,
    fn () => $this->resolveLegacyApiResponse($request),
    fn () => $this->resolveNewApiResponse($request),
);
```

<a name="the-has-features-trait"></a>
### A Trait `HasFeatures`

A trait `HasFeatures` do Pennant pode ser adicionada ao model `User` da sua aplicação (ou a qualquer outro model que tenha recursos) para fornecer uma maneira fluente e conveniente de verificar recursos diretamente a partir do model:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Laravel\Pennant\Concerns\HasFeatures;

class User extends Authenticatable
{
    use HasFeatures;

    // ...
}
```

Depois que a trait for adicionada ao seu model, você pode facilmente verificar recursos invocando o método `features`:

```php
if ($user->features()->active('new-api')) {
    // ...
}
```

Claro, o método `features` fornece acesso a muitos outros métodos convenientes para interagir com recursos:

```php
// Values...
$value = $user->features()->value('purchase-button');
$values = $user->features()->values(['new-api', 'purchase-button']);

// State...
$user->features()->active('new-api');
$user->features()->allAreActive(['new-api', 'server-api']);
$user->features()->someAreActive(['new-api', 'server-api']);

$user->features()->inactive('new-api');
$user->features()->allAreInactive(['new-api', 'server-api']);
$user->features()->someAreInactive(['new-api', 'server-api']);

// Execução condicional
$user->features()->when('new-api',
    fn () => /* ... */,
    fn () => /* ... */,
);

$user->features()->unless('new-api',
    fn () => /* ... */,
    fn () => /* ... */,
);
```

<a name="blade-directive"></a>
### Diretiva Blade

Para tornar a verificação de recursos no Blade uma experiência fluida, o Pennant oferece as diretivas `@feature` e `@featureany`:

```blade
@feature('site-redesign')
    <!-- 'site-redesign' is active -->
@else
    <!-- 'site-redesign' is inactive -->
@endfeature

@featureany(['site-redesign', 'beta'])
    <!-- 'site-redesign' or `beta` is active -->
@endfeatureany
```

<a name="middleware"></a>
### Middleware

O Pennant também inclui um [middleware](/docs/{{version}}/middleware) que pode ser usado para verificar se o usuário atualmente autenticado tem acesso a um recurso antes mesmo que uma rota seja invocada. Você pode atribuir o middleware a uma rota e especificar os recursos necessários para acessar a rota. Se qualquer um dos recursos especificados estiver inativo para o usuário atualmente autenticado, uma resposta HTTP `400 Bad Request` será retornada pela rota. Vários recursos podem ser passados para o método estático `using`.

```php
use Illuminate\Support\Facades\Route;
use Laravel\Pennant\Middleware\EnsureFeaturesAreActive;

Route::get('/api/servers', function () {
    // ...
})->middleware(EnsureFeaturesAreActive::using('new-api', 'servers-api'));
```

<a name="customizing-the-response"></a>
#### Personalizando a Resposta

Se você quiser personalizar a resposta retornada pelo middleware quando um dos recursos listados estiver inativo, pode usar o método `whenInactive` fornecido pelo middleware `EnsureFeaturesAreActive`. Normalmente, esse método deve ser invocado dentro do método `boot` de um dos service providers da sua aplicação:

```php
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Laravel\Pennant\Middleware\EnsureFeaturesAreActive;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    EnsureFeaturesAreActive::whenInactive(
        function (Request $request, array $features) {
            return new Response(status: 403);
        }
    );

    // ...
}
```

<a name="intercepting-feature-checks"></a>
### Interceptando Verificações de Recursos

Às vezes, pode ser útil realizar algumas verificações em memória antes de recuperar o valor armazenado de um determinado recurso. Imagine que você está desenvolvendo uma nova API por trás de uma feature flag e quer poder desativar a nova API sem perder nenhum dos valores resolvidos do recurso no armazenamento. Se você notar um bug na nova API, poderá desativá-la facilmente para todos, exceto os membros da equipe interna, corrigir o bug e depois reativar a nova API para os usuários que anteriormente tinham acesso ao recurso.

Você pode conseguir isso com o método `before` de um [recurso baseado em classe](#class-based-features). Quando presente, o método `before` é sempre executado em memória antes de recuperar o valor do armazenamento. Se um valor diferente de `null` for retornado pelo método, ele será usado no lugar do valor armazenado do recurso durante toda a requisição:

```php
<?php

namespace App\Features;

use App\Models\User;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Lottery;

class NewApi
{
    /**
     * Execute uma verificação sempre em memória antes de recuperar o valor armazenado
     */
    public function before(User $user): mixed
    {
        if (Config::get('features.new-api.disabled')) {
            return $user->isInternalTeamMember();
        }
    }

    /**
     * Resolva o valor inicial do recurso
     */
    public function resolve(User $user): mixed
    {
        return match (true) {
            $user->isInternalTeamMember() => true,
            $user->isHighTrafficCustomer() => false,
            default => Lottery::odds(1 / 100),
        };
    }
}
```

Você também pode usar essa funcionalidade para agendar o lançamento global de um recurso que estava anteriormente por trás de uma feature flag:

```php
<?php

namespace App\Features;

use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Config;

class NewApi
{
    /**
     * Execute uma verificação sempre em memória antes de recuperar o valor armazenado
     */
    public function before(User $user): mixed
    {
        if (Config::get('features.new-api.disabled')) {
            return $user->isInternalTeamMember();
        }

        if (Carbon::parse(Config::get('features.new-api.rollout-date'))->isPast()) {
            return true;
        }
    }

    // ...
}
```

<a name="in-memory-cache"></a>
### Cache em Memória

Ao verificar um recurso, o Pennant criará um cache em memória do resultado. Se você estiver usando o driver `database`, isso significa que verificar novamente a mesma feature flag dentro de uma única requisição não acionará consultas adicionais ao banco de dados. Isso também garante que o recurso tenha um resultado consistente durante toda a requisição.

Se você precisar limpar manualmente o cache em memória, pode usar o método `flushCache` oferecido pela facade `Feature`:

```php
Feature::flushCache();
```

<a name="scope"></a>
## Escopo

<a name="specifying-the-scope"></a>
### Especificando o Escopo

Como discutido, os recursos normalmente são verificados em relação ao usuário atualmente autenticado. No entanto, isso pode nem sempre atender às suas necessidades. Portanto, é possível especificar o escopo em relação ao qual você gostaria de verificar um determinado recurso por meio do método `for` da facade `Feature`:

```php
return Feature::for($user)->active('new-api')
    ? $this->resolveNewApiResponse($request)
    : $this->resolveLegacyApiResponse($request);
```

Claro, os escopos de recursos não se limitam a "usuários". Imagine que você construiu uma nova experiência de faturamento que você está lançando para equipes inteiras em vez de usuários individuais. Talvez você queira que as equipes mais antigas tenham um lançamento mais lento do que as equipes mais novas. Sua closure de resolução de recursos pode ser algo como o seguinte:

```php
use App\Models\Team;
use Illuminate\Support\Carbon;
use Illuminate\Support\Lottery;
use Laravel\Pennant\Feature;

Feature::define('billing-v2', function (Team $team) {
    if ($team->created_at->isAfter(new Carbon('1st Jan, 2023'))) {
        return true;
    }

    if ($team->created_at->isAfter(new Carbon('1st Jan, 2019'))) {
        return Lottery::odds(1 / 100);
    }

    return Lottery::odds(1 / 1000);
});
```

Você notará que a closure que definimos não espera um `User`, mas sim um model `Team`. Para determinar se este recurso está ativo para a equipe de um usuário, você deve passar a equipe para o método `for` oferecido pela facade `Feature`:

```php
if (Feature::for($user->team)->active('billing-v2')) {
    return redirect('/billing/v2');
}

// ...
```

<a name="global-scope"></a>
### Escopo Global

Para verificar ou interagir com um recurso usando um escopo global, independentemente do resolvedor de escopo padrão configurado, use o método `globally`. Isso é útil para feature flags em toda a aplicação, como ativar temporariamente um comportamento de manutenção ou lançar um recurso para todos os usuários:

```php
Feature::globally()->active('new-api');

Feature::globally()->activate('new-api');
```

<a name="default-scope"></a>
### Escopo Padrão

Também é possível personalizar o escopo padrão que o Pennant usa para verificar recursos. Por exemplo, talvez todos os seus recursos sejam verificados em relação à equipe do usuário atualmente autenticado em vez do usuário. Em vez de ter que chamar `Feature::for($user->team)` toda vez que verificar um recurso, você pode especificar a equipe como o escopo padrão. Normalmente, isso deve ser feito em um dos service providers da sua aplicação:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Auth;
use Illuminate\Support\ServiceProvider;
use Laravel\Pennant\Feature;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        Feature::resolveScopeUsing(fn ($driver) => Auth::user()?->team);

        // ...
    }
}
```

Se nenhum escopo for fornecido explicitamente por meio do método `for`, a verificação do recurso agora usará a equipe do usuário atualmente autenticado como escopo padrão:

```php
Feature::active('billing-v2');

// Is now equivalent to...

Feature::for($user->team)->active('billing-v2');
```

<a name="nullable-scope"></a>
### Escopo Anulável

Se o escopo que você fornece ao verificar um recurso for `null` e a definição do recurso não suportar `null` por meio de um tipo anulável ou incluindo `null` em um tipo union, o Pennant retornará automaticamente `false` como valor de resultado do recurso.

Então, se o escopo que você está passando para um recurso for potencialmente `null` e você quiser que o resolvedor de valores do recurso seja invocado, deve levar isso em conta na definição do seu recurso. Um escopo `null` pode ocorrer se você verificar um recurso dentro de um comando Artisan, de um job enfileirado ou de uma rota não autenticada. Como normalmente não há um usuário autenticado nesses contextos, o escopo padrão será `null`.

Se você nem sempre [especificar explicitamente o escopo do seu recurso](#specifying-the-scope), deve garantir que o tipo do escopo seja "anulável" e tratar o valor de escopo `null` dentro da lógica de definição do seu recurso:

```php
use App\Models\User;
use Illuminate\Support\Lottery;
use Laravel\Pennant\Feature;

Feature::define('new-api', fn (User $user) => match (true) {// [tl! remove]
Feature::define('new-api', fn (User|null $user) => match (true) {// [tl! add]
    $user === null => true,// [tl! add]
    $user->isInternalTeamMember() => true,
    $user->isHighTrafficCustomer() => false,
    default => Lottery::odds(1 / 100),
});
```

<a name="identifying-scope"></a>
### Identificando o Escopo

Os drivers de armazenamento internos `array` e `database` do Pennant sabem como armazenar corretamente identificadores de escopo para todos os tipos de dados do PHP, bem como para models Eloquent. No entanto, se sua aplicação utilizar um driver Pennant de terceiros, esse driver pode não saber como armazenar corretamente um identificador para um model Eloquent ou outros tipos personalizados na sua aplicação.

Diante disso, o Pennant permite formatar valores de escopo para armazenamento implementando o contrato `FeatureScopeable` nos objetos da sua aplicação que são usados como escopos do Pennant.

Por exemplo, imagine que você está usando dois drivers de recursos diferentes em uma única aplicação: o driver interno `database` e um driver de terceiros "Flag Rocket". O driver "Flag Rocket" não sabe como armazenar corretamente um model Eloquent. Em vez disso, ele requer uma instância de `FlagRocketUser`. Implementando o método `toFeatureIdentifier` definido pelo contrato `FeatureScopeable`, podemos personalizar o valor de escopo armazenável fornecido a cada driver usado pela nossa aplicação:

```php
<?php

namespace App\Models;

use FlagRocket\FlagRocketUser;
use Illuminate\Database\Eloquent\Model;
use Laravel\Pennant\Contracts\FeatureScopeable;

class User extends Model implements FeatureScopeable
{
    /**
     * Converta o objeto em um identificador de escopo de recurso para o driver fornecido
     */
    public function toFeatureIdentifier(string $driver): mixed
    {
        return match($driver) {
            'database' => $this,
            'flag-rocket' => FlagRocketUser::fromId($this->flag_rocket_id),
        };
    }
}
```

<a name="serializing-scope"></a>
### Serializando o Escopo

Por padrão, o Pennant usará um nome de classe totalmente qualificado ao armazenar um recurso associado a um model Eloquent. Se você já está usando um [morph map do Eloquent](/docs/{{version}}/eloquent-relationships#custom-polymorphic-types), pode optar por fazer com que o Pennant também use o morph map para desvincular o recurso armazenado da estrutura da sua aplicação.

Para isso, depois de definir seu morph map do Eloquent em um service provider, você pode invocar o método `useMorphMap` da facade `Feature`:

```php
use Illuminate\Database\Eloquent\Relations\Relation;
use Laravel\Pennant\Feature;

Relation::enforceMorphMap([
    'post' => 'App\Models\Post',
    'video' => 'App\Models\Video',
]);

Feature::useMorphMap();
```

<a name="rich-feature-values"></a>
## Valores Ricos de Recursos

Até agora, mostramos principalmente recursos em um estado binário, ou seja, eles estão "ativos" ou "inativos", mas o Pennant também permite armazenar valores ricos.

Por exemplo, imagine que você está testando três novas cores para o botão "Comprar agora" da sua aplicação. Em vez de retornar `true` ou `false` da definição do recurso, você pode retornar uma string:

```php
use Illuminate\Support\Arr;
use Laravel\Pennant\Feature;

Feature::define('purchase-button', fn (User $user) => Arr::random([
    'blue-sapphire',
    'seafoam-green',
    'tart-orange',
]));
```

Você pode recuperar o valor do recurso `purchase-button` usando o método `value`:

```php
$color = Feature::value('purchase-button');
```

A diretiva Blade incluída no Pennant também facilita renderizar conteúdo condicionalmente com base no valor atual do recurso:

```blade
@feature('purchase-button', 'blue-sapphire')
    <!-- 'blue-sapphire' is active -->
@elsefeature('purchase-button', 'seafoam-green')
    <!-- 'seafoam-green' is active -->
@elsefeature('purchase-button', 'tart-orange')
    <!-- 'tart-orange' is active -->
@endfeature
```

> [!NOTE]
> Ao usar valores ricos, é importante saber que um recurso é considerado "ativo" quando tem qualquer valor diferente de `false`.

Ao chamar o método condicional [`when`](#conditional-execution), o valor rico do recurso será fornecido à primeira closure:

```php
Feature::when('purchase-button',
    fn ($color) => /* ... */,
    fn () => /* ... */,
);
```

Da mesma forma, ao chamar o método condicional `unless`, o valor rico do recurso será fornecido à segunda closure opcional:

```php
Feature::unless('purchase-button',
    fn () => /* ... */,
    fn ($color) => /* ... */,
);
```

<a name="retrieving-multiple-features"></a>
## Recuperando Vários Recursos

O método `values` permite recuperar vários recursos para um determinado escopo:

```php
Feature::values(['billing-v2', 'purchase-button']);

// [
//     'billing-v2' => false,
//     'purchase-button' => 'blue-sapphire',
// ]
```

Ou você pode usar o método `all` para recuperar os valores de todos os recursos definidos para um determinado escopo:

```php
Feature::all();

// [
//     'billing-v2' => false,
//     'purchase-button' => 'blue-sapphire',
//     'site-redesign' => true,
// ]
```

No entanto, recursos baseados em classes são registrados dinamicamente e não são conhecidos pelo Pennant até serem verificados explicitamente. Isso significa que os recursos baseados em classes da sua aplicação podem não aparecer nos resultados retornados pelo método `all` se ainda não tiverem sido verificados durante a requisição atual.

Se você quiser garantir que as classes de recurso sejam sempre incluídas ao usar o método `all`, pode usar a funcionalidade de descoberta de recursos do Pennant. Para começar, invoque o método `discover` em um dos service providers da sua aplicação:

```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Laravel\Pennant\Feature;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        Feature::discover();

        // ...
    }
}
```

O método `discover` registrará todas as classes de recurso no diretório `app/Features` da sua aplicação. O método `all` agora incluirá essas classes em seus resultados, independentemente de terem sido verificadas durante a requisição atual:

```php
Feature::all();

// [
//     'App\Features\NewApi' => true,
//     'billing-v2' => false,
//     'purchase-button' => 'blue-sapphire',
//     'site-redesign' => true,
// ]
```

<a name="eager-loading"></a>
## Carregamento Antecipado

Embora o Pennant mantenha um cache em memória de todos os recursos resolvidos para uma única requisição, ainda é possível encontrar problemas de desempenho. Para aliviar isso, o Pennant oferece a capacidade de carregar antecipadamente valores de recursos.

Para ilustrar isso, imagine que estamos verificando se um recurso está ativo dentro de um loop:

```php
use Laravel\Pennant\Feature;

foreach ($users as $user) {
    if (Feature::for($user)->active('notifications-beta')) {
        $user->notify(new RegistrationSuccess);
    }
}
```

Supondo que estamos usando o driver de banco de dados, esse código executará uma consulta ao banco de dados para cada usuário no loop - executando potencialmente centenas de consultas. No entanto, usando o método `load` do Pennant, podemos remover esse possível gargalo de desempenho carregando antecipadamente os valores dos recursos para uma coleção de usuários ou escopos:

```php
Feature::for($users)->load(['notifications-beta']);

foreach ($users as $user) {
    if (Feature::for($user)->active('notifications-beta')) {
        $user->notify(new RegistrationSuccess);
    }
}
```

Para carregar valores de recursos apenas quando ainda não tiverem sido carregados, você pode usar o método `loadMissing`:

```php
Feature::for($users)->loadMissing([
    'new-api',
    'purchase-button',
    'notifications-beta',
]);
```

Você pode carregar todos os recursos definidos usando o método `loadAll`:

```php
Feature::for($users)->loadAll();
```

<a name="updating-values"></a>
## Atualizando Valores

Quando o valor de um recurso é resolvido pela primeira vez, o driver subjacente armazenará o resultado. Isso geralmente é necessário para garantir uma experiência consistente para seus usuários entre requisições. No entanto, às vezes você pode querer atualizar manualmente o valor armazenado do recurso.

Para isso, você pode usar os métodos `activate` e `deactivate` para alternar um recurso entre "ligado" e "desligado":

```php
use Laravel\Pennant\Feature;

// Activate the feature for the default scope...
Feature::activate('new-api');

// Deactivate the feature for the given scope...
Feature::for($user->team)->deactivate('billing-v2');
```

Também é possível definir manualmente um valor rico para um recurso fornecendo um segundo argumento para o método `activate`:

```php
Feature::activate('purchase-button', 'seafoam-green');
```

Para instruir o Pennant a esquecer o valor armazenado de um recurso, você pode usar o método `forget`. Quando o recurso for verificado novamente, o Pennant resolverá o valor do recurso a partir da sua definição:

```php
Feature::forget('purchase-button');
```

<a name="bulk-updates"></a>
### Atualizações em Lote

Para atualizar valores de recursos armazenados em lote, você pode usar os métodos `activateForEveryone` e `deactivateForEveryone`.

Por exemplo, imagine que agora você está confiante na estabilidade do recurso `new-api` e escolheu a melhor cor `'purchase-button'` para o seu fluxo de checkout - você pode atualizar o valor armazenado para todos os usuários de acordo:

```php
use Laravel\Pennant\Feature;

Feature::activateForEveryone('new-api');

Feature::activateForEveryone('purchase-button', 'seafoam-green');
```

Como alternativa, você pode desativar o recurso para todos os usuários:

```php
Feature::deactivateForEveryone('new-api');
```

> [!NOTE]
> Isso atualizará apenas os valores de recursos resolvidos que foram armazenados pelo driver de armazenamento do Pennant. Você também precisará atualizar a definição do recurso na sua aplicação.

<a name="purging-features"></a>
### Limpando Recursos

Às vezes, pode ser útil limpar completamente um recurso do armazenamento. Isso normalmente é necessário se você removeu o recurso da sua aplicação ou fez ajustes na definição do recurso que gostaria de lançar para todos os usuários.

Você pode remover todos os valores armazenados de um recurso usando o método `purge`:

```php
// Purging a single feature...
Feature::purge('new-api');

// Purging multiple features...
Feature::purge(['new-api', 'purchase-button']);
```

Se você quiser limpar _todos_ os recursos do armazenamento, pode invocar o método `purge` sem nenhum argumento:

```php
Feature::purge();
```

Como pode ser útil limpar recursos como parte do pipeline de implantação da sua aplicação, o Pennant inclui um comando Artisan `pennant:purge` que limpará os recursos fornecidos do armazenamento:

```shell
php artisan pennant:purge new-api

php artisan pennant:purge new-api purchase-button
```

Também é possível limpar todos os recursos, _exceto_ aqueles em uma determinada lista de recursos. Por exemplo, imagine que você queria limpar todos os recursos, mas manter os valores dos recursos "new-api" e "purchase-button" no armazenamento. Para isso, você pode passar esses nomes de recursos para a opção `--except`:

```shell
php artisan pennant:purge --except=new-api --except=purchase-button
```

Por conveniência, o comando `pennant:purge` também suporta uma flag `--except-registered`. Essa flag indica que todos os recursos, exceto aqueles registrados explicitamente em um service provider, devem ser limpos:

```shell
php artisan pennant:purge --except-registered
```

<a name="testing"></a>
## Testes

Ao testar código que interage com feature flags, a maneira mais fácil de controlar o valor retornado pela feature flag nos seus testes é simplesmente redefinir o recurso. Por exemplo, imagine que você tem o seguinte recurso definido em um dos service providers da sua aplicação:

```php
use Illuminate\Support\Arr;
use Laravel\Pennant\Feature;

Feature::define('purchase-button', fn () => Arr::random([
    'blue-sapphire',
    'seafoam-green',
    'tart-orange',
]));
```

Para modificar o valor retornado pelo recurso nos seus testes, você pode redefinir o recurso no início do teste. O seguinte teste sempre passará, mesmo que a implementação de `Arr::random()` ainda esteja presente no service provider:

```php tab=Pest
use Laravel\Pennant\Feature;

test('it can control feature values', function () {
    Feature::define('purchase-button', 'seafoam-green');

    expect(Feature::value('purchase-button'))->toBe('seafoam-green');
});
```

```php tab=PHPUnit
use Laravel\Pennant\Feature;

public function test_it_can_control_feature_values()
{
    Feature::define('purchase-button', 'seafoam-green');

    $this->assertSame('seafoam-green', Feature::value('purchase-button'));
}
```

A mesma abordagem pode ser usada para recursos baseados em classes:

```php tab=Pest
use Laravel\Pennant\Feature;

test('it can control feature values', function () {
    Feature::define(NewApi::class, true);

    expect(Feature::value(NewApi::class))->toBeTrue();
});
```

```php tab=PHPUnit
use App\Features\NewApi;
use Laravel\Pennant\Feature;

public function test_it_can_control_feature_values()
{
    Feature::define(NewApi::class, true);

    $this->assertTrue(Feature::value(NewApi::class));
}
```

Se o seu recurso estiver retornando uma instância de `Lottery`, existem algumas [funções auxiliares de teste úteis disponíveis](/docs/{{version}}/helpers#testing-lotteries).

<a name="store-configuration"></a>
#### Configuração da Store

Você pode configurar a store que o Pennant usará durante os testes definindo a variável de ambiente `PENNANT_STORE` no arquivo `phpunit.xml` da sua aplicação:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit colors="true">
    <!-- ... -->
    <php>
        <env name="PENNANT_STORE" value="array"/>
        <!-- ... -->
    </php>
</phpunit>
```

<a name="adding-custom-pennant-drivers"></a>
## Adicionando Drivers Personalizados do Pennant

<a name="implementing-the-driver"></a>
#### Implementando o Driver

Se nenhum dos drivers de armazenamento existentes do Pennant atender às necessidades da sua aplicação, você pode escrever seu próprio driver de armazenamento. Seu driver personalizado deve implementar a interface `Laravel\Pennant\Contracts\Driver`:

```php
<?php

namespace App\Extensions;

use Laravel\Pennant\Contracts\Driver;

class RedisFeatureDriver implements Driver
{
    public function define(string $feature, callable $resolver): void {}
    public function defined(): array {}
    public function getAll(array $features): array {}
    public function get(string $feature, mixed $scope): mixed {}
    public function set(string $feature, mixed $scope, mixed $value): void {}
    public function setForAllScopes(string $feature, mixed $value): void {}
    public function delete(string $feature, mixed $scope): void {}
    public function purge(array|null $features): void {}
}
```

Agora, só precisamos implementar cada um desses métodos usando uma conexão Redis. Para um exemplo de como implementar cada um desses métodos, veja o `Laravel\Pennant\Drivers\DatabaseDriver` no [código-fonte do Pennant](https://github.com/laravel/pennant/blob/1.x/src/Drivers/DatabaseDriver.php)

> [!NOTE]
> O Laravel não vem com um diretório para conter suas extensões. Você é livre para colocá-las onde quiser. Neste exemplo, criamos um diretório `Extensions` para abrigar o `RedisFeatureDriver`.

<a name="registering-the-driver"></a>
#### Registrando o Driver

Depois que seu driver for implementado, você estará pronto para registrá-lo no Laravel. Para adicionar drivers adicionais ao Pennant, você pode usar o método `extend` fornecido pela facade `Feature`. Você deve chamar o método `extend` a partir do método `boot` de um dos [service provider](/docs/{{version}}/providers) da sua aplicação:

```php
<?php

namespace App\Providers;

use App\Extensions\RedisFeatureDriver;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\ServiceProvider;
use Laravel\Pennant\Feature;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Registrar quaisquer serviços da aplicação
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        Feature::extend('redis', function (Application $app) {
            return new RedisFeatureDriver($app->make('redis'), $app->make('events'), []);
        });
    }
}
```

Depois que o driver for registrado, você pode usar o driver `redis` no arquivo de configuração `config/pennant.php` da sua aplicação:

```php
'stores' => [

    'redis' => [
        'driver' => 'redis',
        'connection' => null,
    ],

    // ...

],
```

<a name="defining-features-externally"></a>
### Definindo Recursos Externamente

Se o seu driver for um wrapper em torno de uma plataforma de feature flags de terceiros, você provavelmente definirá recursos na plataforma em vez de usar o método `Feature::define` do Pennant. Se for esse o caso, seu driver personalizado também deve implementar a interface `Laravel\Pennant\Contracts\DefinesFeaturesExternally`:

```php
<?php

namespace App\Extensions;

use Laravel\Pennant\Contracts\Driver;
use Laravel\Pennant\Contracts\DefinesFeaturesExternally;

class FeatureFlagServiceDriver implements Driver, DefinesFeaturesExternally
{
    /**
     * Obtenha os recursos definidos para o escopo fornecido
     */
    public function definedFeaturesForScope(mixed $scope): array {}

    /* ... */
}
```

O método `definedFeaturesForScope` deve retornar uma lista de nomes de recursos definidos para o escopo fornecido.

<a name="events"></a>
## Eventos

O Pennant despacha uma variedade de eventos que podem ser úteis ao rastrear feature flags em toda a sua aplicação.

### `Laravel\Pennant\Events\FeatureRetrieved`

Este evento é despachado sempre que um [recurso é verificado](#checking-features). Este evento pode ser útil para criar e rastrear métricas sobre o uso de uma feature flag em toda a sua aplicação.

### `Laravel\Pennant\Events\FeatureResolved`

Este evento é despachado na primeira vez que o valor de um recurso é resolvido para um escopo específico.

### `Laravel\Pennant\Events\UnknownFeatureResolved`

Este evento é despachado na primeira vez que um recurso desconhecido é resolvido para um escopo específico. Ouvir este evento pode ser útil se você pretendia remover uma feature flag, mas acidentalmente deixou referências a ela espalhadas pela sua aplicação:

```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Log;
use Laravel\Pennant\Events\UnknownFeatureResolved;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        Event::listen(function (UnknownFeatureResolved $event) {
            Log::error("Resolving unknown feature [{$event->feature}].");
        });
    }
}
```

### `Laravel\Pennant\Events\DynamicallyRegisteringFeatureClass`

Este evento é despachado quando um [recurso baseado em classe](#class-based-features) é verificado dinamicamente pela primeira vez durante uma requisição.

### `Laravel\Pennant\Events\UnexpectedNullScopeEncountered`

Este evento é despachado quando um escopo `null` é passado para uma definição de recurso que [não suporta null](#nullable-scope).

Essa situação é tratada de forma transparente e o recurso retornará `false`. No entanto, se você quiser desativar esse tratamento transparente padrão, pode registrar um listener para este evento no método `boot` do `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Support\Facades\Log;
use Laravel\Pennant\Events\UnexpectedNullScopeEncountered;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Event::listen(UnexpectedNullScopeEncountered::class, fn () => abort(500));
}
```

### `Laravel\Pennant\Events\FeatureUpdated`

Este evento é despachado ao atualizar um recurso para um escopo, geralmente chamando `activate` ou `deactivate`.

### `Laravel\Pennant\Events\FeatureUpdatedForAllScopes`

Este evento é despachado ao atualizar um recurso para todos os escopos, geralmente chamando `activateForEveryone` ou `deactivateForEveryone`.

### `Laravel\Pennant\Events\FeatureDeleted`

Este evento é despachado ao excluir um recurso para um escopo, geralmente chamando `forget`.

### `Laravel\Pennant\Events\FeaturesPurged`

Este evento é despachado ao limpar recursos específicos.

### `Laravel\Pennant\Events\AllFeaturesPurged`

Este evento é despachado ao limpar todos os recursos.
