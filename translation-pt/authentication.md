# Autenticação

- [Introdução](#introduction)
    - [Kits Iniciais](#starter-kits)
    - [Considerações sobre o Banco de Dados](#introduction-database-considerations)
    - [Visão Geral do Ecossistema](#ecosystem-overview)
- [Início Rápido da Autenticação](#authentication-quickstart)
    - [Instalar um Kit Inicial](#install-a-starter-kit)
    - [Recuperando o Usuário Autenticado](#retrieving-the-authenticated-user)
    - [Protegendo Rotas](#protecting-routes)
    - [Limitação de Taxa de Login](#login-throttling)
- [Autenticando Usuários Manualmente](#authenticating-users)
    - [Lembrando Usuários](#remembering-users)
    - [Outros Métodos de Autenticação](#other-authentication-methods)
- [Autenticação HTTP Basic](#http-basic-authentication)
    - [Autenticação HTTP Basic Sem Estado](#stateless-http-basic-authentication)
- [Encerrando a Sessão](#logging-out)
    - [Invalidando Sessões em Outros Dispositivos](#invalidating-sessions-on-other-devices)
- [Confirmação de Senha](#password-confirmation)
    - [Configuração](#password-confirmation-configuration)
    - [Roteamento](#password-confirmation-routing)
    - [Protegendo Rotas](#password-confirmation-protecting-routes)
- [Adicionando Guards Personalizados](#adding-custom-guards)
    - [Guards de Requisição com Closure](#closure-request-guards)
- [Adicionando Providers de Usuário Personalizados](#adding-custom-user-providers)
    - [O Contrato do Provider de Usuário](#the-user-provider-contract)
    - [O Contrato Authenticatable](#the-authenticatable-contract)
- [Rehash Automático de Senha](#automatic-password-rehashing)
- [Autenticação Social](/docs/{{version}}/socialite)
- [Eventos](#events)

<a name="introduction"></a>
## Introdução

Muitas aplicações web oferecem uma maneira de seus usuários se autenticarem com a aplicação e fazerem "login". Implementar esse recurso em aplicações web pode ser uma tarefa complexa e potencialmente arriscada. Por esse motivo, o Laravel se esforça para fornecer as ferramentas necessárias para que você implemente a autenticação de forma rápida, segura e fácil.

Em sua essência, os recursos de autenticação do Laravel são compostos por "guards" e "providers". Os guards definem como os usuários são autenticados em cada requisição. Por exemplo, o Laravel vem com um guard `session` que mantém o estado usando o armazenamento de sessão e cookies.

Os providers definem como os usuários são recuperados do seu armazenamento persistente. O Laravel oferece suporte para recuperar usuários usando [Eloquent](/docs/{{version}}/eloquent) e o construtor de consultas do banco de dados. No entanto, você pode definir providers adicionais conforme necessário para a sua aplicação.

O arquivo de configuração de autenticação da sua aplicação está localizado em `config/auth.php`. Esse arquivo contém várias opções bem documentadas para ajustar o comportamento dos serviços de autenticação do Laravel.

> [!NOTE]
> Guards e providers não devem ser confundidos com "papéis" (roles) e "permissões". Para saber mais sobre como autorizar ações do usuário por meio de permissões, consulte a documentação de [autorização](/docs/{{version}}/authorization).

<a name="starter-kits"></a>
### Kits Iniciais

Quer começar rápido? Instale um [kit inicial de aplicação Laravel](/docs/{{version}}/starter-kits) em uma aplicação Laravel nova. Depois de migrar o seu banco de dados, navegue com o navegador até `/register` ou qualquer outra URL atribuída à sua aplicação. Os kits iniciais cuidarão de criar toda a estrutura do seu sistema de autenticação!

**Mesmo que você escolha não usar um kit inicial na sua aplicação Laravel final, instalar um [kit inicial](/docs/{{version}}/starter-kits) pode ser uma excelente oportunidade para aprender como implementar todos os recursos de autenticação do Laravel em um projeto Laravel real.** Como os kits iniciais do Laravel contêm controladores, rotas e views de autenticação para você, você pode examinar o código dentro desses arquivos para aprender como os recursos de autenticação do Laravel podem ser implementados.

<a name="introduction-database-considerations"></a>
### Considerações sobre o Banco de Dados

Por padrão, o Laravel inclui um modelo [Eloquent](/docs/{{version}}/eloquent) `App\Models\User` no diretório `app/Models` da sua aplicação. Esse modelo pode ser usado com o driver de autenticação Eloquent padrão.

Se a sua aplicação não estiver usando o Eloquent, você pode usar o provider de autenticação `database`, que usa o construtor de consultas do Laravel. Se a sua aplicação estiver usando o MongoDB, consulte a [documentação oficial de autenticação de usuário do Laravel do MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/user-authentication/).

Ao construir o esquema do banco de dados para o modelo `App\Models\User`, certifique-se de que a coluna de senha tenha pelo menos 60 caracteres de comprimento. É claro que a migração da tabela `users` incluída nas novas aplicações Laravel já cria uma coluna que excede esse comprimento.

Além disso, você deve verificar se a sua tabela `users` (ou equivalente) contém uma coluna string anulável `remember_token` de 100 caracteres. Essa coluna será usada para armazenar um token para os usuários que selecionam a opção "lembre-me" ao entrar na sua aplicação. Novamente, a migração padrão da tabela `users` incluída nas novas aplicações Laravel já contém essa coluna.

<a name="ecosystem-overview"></a>
### Visão Geral do Ecossistema

O Laravel oferece vários pacotes relacionados à autenticação. Antes de continuar, revisaremos o ecossistema geral de autenticação no Laravel e discutiremos o propósito pretendido de cada pacote.

Primeiro, considere como a autenticação funciona. Ao usar um navegador web, um usuário fornece seu nome de usuário e senha por meio de um formulário de login. Se essas credenciais estiverem corretas, a aplicação armazenará informações sobre o usuário autenticado na [sessão](/docs/{{version}}/session) do usuário. Um cookie emitido para o navegador contém o ID da sessão para que requisições subsequentes à aplicação possam associar o usuário à sessão correta. Depois que o cookie de sessão é recebido, a aplicação recuperará os dados da sessão com base no ID da sessão, observará que as informações de autenticação foram armazenadas na sessão e considerará o usuário como "autenticado".

Quando um serviço remoto precisa se autenticar para acessar uma API, cookies normalmente não são usados para autenticação porque não há um navegador web. Em vez disso, o serviço remoto envia um token de API para a API em cada requisição. A aplicação pode validar o token recebido em relação a uma tabela de tokens de API válidos e "autenticar" a requisição como sendo realizada pelo usuário associado àquele token de API.

<a name="laravels-built-in-browser-authentication-services"></a>
#### Serviços de Autenticação de Navegador Integrados ao Laravel

O Laravel inclui serviços integrados de autenticação e sessão, geralmente acessados por meio das facades `Auth` e `Session`. Esses recursos fornecem autenticação baseada em cookies para requisições iniciadas a partir de navegadores web. Eles fornecem métodos que permitem verificar as credenciais de um usuário e autenticar o usuário. Além disso, esses serviços armazenarão automaticamente os dados de autenticação adequados na sessão do usuário e emitirão o cookie de sessão do usuário. Uma discussão sobre como usar esses serviços está contida nesta documentação.

**Kits Iniciais de Aplicação**

Como discutido nesta documentação, você pode interagir com esses serviços de autenticação manualmente para construir a camada de autenticação da sua própria aplicação. No entanto, para ajudar você a começar mais rapidamente, lançamos [kits iniciais gratuitos](/docs/{{version}}/starter-kits) que fornecem uma criação de estrutura robusta e moderna de toda a camada de autenticação.

<a name="laravels-api-authentication-services"></a>
#### Serviços de Autenticação de API do Laravel

O Laravel fornece dois pacotes opcionais para ajudar você a gerenciar tokens de API e autenticar requisições feitas com tokens de API: [Passport](/docs/{{version}}/passport) e [Sanctum](/docs/{{version}}/sanctum). Observe que essas bibliotecas e as bibliotecas integradas de autenticação baseada em cookies do Laravel não são mutuamente exclusivas. Essas bibliotecas se concentram principalmente na autenticação por token de API, enquanto os serviços integrados de autenticação se concentram na autenticação de navegador baseada em cookies. Muitas aplicações usarão tanto os serviços integrados de autenticação baseada em cookies do Laravel quanto um dos pacotes de API do Laravel.

**Passport**

O Passport é um provider de autenticação OAuth2, oferecendo uma variedade de tipos de grant OAuth2 que permitem emitir vários tipos de tokens. Em geral, esse é um pacote robusto e complexo para autenticação de API. No entanto, a maioria das aplicações não exige os recursos complexos oferecidos pela especificação OAuth2, o que pode ser confuso tanto para usuários quanto para desenvolvedores. Além disso, os desenvolvedores historicamente têm ficado confusos sobre como autenticar aplicações SPA ou aplicações móveis usando providers de autenticação OAuth2 como o Passport.

**Sanctum**

Em resposta à complexidade do OAuth2 e à confusão dos desenvolvedores, nos propusemos a construir um pacote de autenticação mais simples e direto que pudesse tratar tanto requisições web first-party de um navegador web quanto requisições de API via tokens. Esse objetivo foi alcançado com o lançamento do [Laravel Sanctum](/docs/{{version}}/sanctum), que deve ser considerado o pacote de autenticação preferido e recomendado para aplicações que oferecerão uma interface web first-party além de uma API, ou que serão impulsionadas por uma aplicação de página única (SPA) que existe separadamente da aplicação Laravel de backend, ou aplicações que oferecem um cliente móvel.

O Laravel Sanctum é um pacote híbrido de autenticação web / API que pode gerenciar todo o processo de autenticação da sua aplicação. Isso é possível porque, quando aplicações baseadas no Sanctum recebem uma requisição, o Sanctum determinará primeiro se a requisição inclui um cookie de sessão que faz referência a uma sessão autenticada. O Sanctum realiza isso chamando os serviços integrados de autenticação do Laravel que discutimos anteriormente. Se a requisição não estiver sendo autenticada por meio de um cookie de sessão, o Sanctum inspecionará a requisição em busca de um token de API. Se um token de API estiver presente, o Sanctum autenticará a requisição usando esse token. Para saber mais sobre esse processo, consulte a documentação ["como funciona"](/docs/{{version}}/sanctum#how-it-works) do Sanctum.

<a name="summary-choosing-your-stack"></a>
#### Resumo e Escolha do Seu Stack

Em resumo, se a sua aplicação será acessada usando um navegador e você está construindo uma aplicação Laravel monolítica, a sua aplicação usará os serviços integrados de autenticação do Laravel.

Em seguida, se a sua aplicação oferece uma API que será consumida por terceiros, você escolherá entre [Passport](/docs/{{version}}/passport) ou [Sanctum](/docs/{{version}}/sanctum) para fornecer autenticação por token de API para a sua aplicação. Em geral, o Sanctum deve ser preferido quando possível, pois é uma solução simples e completa para autenticação de API, autenticação de SPA e autenticação móvel, incluindo suporte a "scopes" ou "abilities".

Se você está construindo uma aplicação de página única (SPA) que será impulsionada por um backend Laravel, você deve usar o [Laravel Sanctum](/docs/{{version}}/sanctum). Ao usar o Sanctum, você precisará [implementar manualmente suas próprias rotas de autenticação de backend](#authenticating-users) ou utilizar o [Laravel Fortify](/docs/{{version}}/fortify) como um serviço de backend de autenticação headless que fornece rotas e controladores para recursos como registro, redefinição de senha, verificação de e-mail e muito mais.

O Passport pode ser escolhido quando a sua aplicação realmente precisa de todos os recursos fornecidos pela especificação OAuth2. Além disso, se você está construindo um [servidor MCP](/docs/{{version}}/mcp) que será acessado por clientes de IA, você deve usar o Passport, pois os clientes MCP normalmente esperam [autenticar usando OAuth](/docs/{{version}}/mcp#oauth).

E, se você gostaria de começar rapidamente, temos o prazer de recomendar [nossos kits iniciais de aplicação](/docs/{{version}}/starter-kits) como uma maneira rápida de iniciar uma nova aplicação Laravel que já usa nosso stack de autenticação preferido, composto pelos serviços integrados de autenticação do Laravel.

<a name="authentication-quickstart"></a>
## Início Rápido da Autenticação

> [!NOTE]
> Esta parte da documentação discute a autenticação de usuários por meio dos [kits iniciais de aplicação Laravel](/docs/{{version}}/starter-kits), que incluem a criação da estrutura da interface para ajudar você a começar rapidamente. Se você gostaria de se integrar diretamente aos sistemas de autenticação do Laravel, consulte a documentação sobre [autenticar usuários manualmente](#authenticating-users).

<a name="install-a-starter-kit"></a>
### Instalar um Kit Inicial

Primeiro, você deve [instalar um kit inicial de aplicação Laravel](/docs/{{version}}/starter-kits). Nossos kits iniciais oferecem pontos de partida lindamente projetados para incorporar a autenticação à sua aplicação Laravel nova.

<a name="retrieving-the-authenticated-user"></a>
### Recuperando o Usuário Autenticado

Depois de criar uma aplicação a partir de um kit inicial e permitir que os usuários se registrem e se autentiquem na sua aplicação, você frequentemente precisará interagir com o usuário atualmente autenticado. Ao tratar uma requisição recebida, você pode acessar o usuário autenticado por meio do método `user` da facade `Auth`:

```php
use Illuminate\Support\Facades\Auth;

// Retrieve the currently authenticated user...
$user = Auth::user();

// Retrieve the currently authenticated user's ID...
$id = Auth::id();
```

Como alternativa, depois que um usuário é autenticado, você pode acessar o usuário autenticado por meio de uma instância de `Illuminate\Http\Request`. Lembre-se: as classes com type-hint serão injetadas automaticamente nos métodos do seu controlador. Ao aplicar type-hint ao objeto `Illuminate\Http\Request`, você pode obter acesso conveniente ao usuário autenticado a partir de qualquer método de controlador na sua aplicação por meio do método `user` da requisição:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class FlightController extends Controller
{
    /**
     * Update the flight information for an existing flight.
     */
    public function update(Request $request): RedirectResponse
    {
        $user = $request->user();

        // ...

        return redirect('/flights');
    }
}
```

<a name="determining-if-the-current-user-is-authenticated"></a>
#### Determinando se o Usuário Atual Está Autenticado

Para determinar se o usuário que está fazendo a requisição HTTP recebida está autenticado, você pode usar o método `check` da facade `Auth`. Esse método retornará `true` se o usuário estiver autenticado:

```php
use Illuminate\Support\Facades\Auth;

if (Auth::check()) {
    // The user is logged in...
}
```

> [!NOTE]
> Embora seja possível determinar se um usuário está autenticado usando o método `check`, normalmente você usará um middleware para verificar se o usuário está autenticado antes de permitir que o usuário acesse determinadas rotas / controladores. Para saber mais sobre isso, consulte a documentação sobre [proteção de rotas](/docs/{{version}}/authentication#protecting-routes).

<a name="protecting-routes"></a>
### Protegendo Rotas

[Middleware de rota](/docs/{{version}}/middleware) pode ser usado para permitir apenas que usuários autenticados acessem uma determinada rota. O Laravel vem com um middleware `auth`, que é um [alias de middleware](/docs/{{version}}/middleware#middleware-aliases) para a classe `Illuminate\Auth\Middleware\Authenticate`. Como esse middleware já é alias internamente pelo Laravel, tudo o que você precisa fazer é anexar o middleware a uma definição de rota:

```php
Route::get('/flights', function () {
    // Only authenticated users may access this route...
})->middleware('auth');
```

<a name="redirecting-unauthenticated-users"></a>
#### Redirecionando Usuários Não Autenticados

Quando o middleware `auth` detecta um usuário não autenticado, ele redirecionará o usuário para a [rota nomeada](/docs/{{version}}/routing#named-routes) `login`. Você pode modificar esse comportamento usando o método `redirectGuestsTo` dentro do arquivo `bootstrap/app.php` da sua aplicação:

```php
use Illuminate\Http\Request;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->redirectGuestsTo('/login');

    // Using a closure...
    $middleware->redirectGuestsTo(fn (Request $request) => route('login'));
})
```

<a name="redirecting-authenticated-users"></a>
#### Redirecionando Usuários Autenticados

Quando o middleware `guest` detecta um usuário autenticado, ele redirecionará o usuário para a rota nomeada `dashboard` ou `home`. Você pode modificar esse comportamento usando o método `redirectUsersTo` dentro do arquivo `bootstrap/app.php` da sua aplicação:

```php
use Illuminate\Http\Request;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->redirectUsersTo('/panel');

    // Using a closure...
    $middleware->redirectUsersTo(fn (Request $request) => route('panel'));
})
```

<a name="specifying-a-guard"></a>
#### Especificando um Guard

Ao anexar o middleware `auth` a uma rota, você também pode especificar qual "guard" deve ser usado para autenticar o usuário. O guard especificado deve corresponder a uma das chaves do array `guards` do arquivo de configuração `auth.php`:

```php
Route::get('/flights', function () {
    // Only authenticated users may access this route...
})->middleware('auth:admin');
```

<a name="login-throttling"></a>
### Limitação de Taxa de Login

Se você estiver usando um dos nossos [kits iniciais de aplicação](/docs/{{version}}/starter-kits), a limitação de taxa será aplicada automaticamente às tentativas de login. Por padrão, o usuário não poderá fazer login por um minuto se falhar ao fornecer as credenciais corretas após várias tentativas. A limitação de taxa é exclusiva para o nome de usuário / endereço de e-mail do usuário e o endereço IP dele.

> [!NOTE]
> Se você gostaria de aplicar limitação de taxa a outras rotas na sua aplicação, consulte a [documentação de limitação de taxa](/docs/{{version}}/routing#rate-limiting).

<a name="authenticating-users"></a>
## Autenticando Usuários Manualmente

Você não precisa usar a estrutura de autenticação incluída nos [kits iniciais de aplicação](/docs/{{version}}/starter-kits) do Laravel. Se você optar por não usar essa estrutura, precisará gerenciar a autenticação do usuário usando diretamente as classes de autenticação do Laravel. Não se preocupe, é muito simples!

Acessaremos os serviços de autenticação do Laravel por meio da facade `Auth`, portanto, precisaremos garantir a importação da facade `Auth` no topo da classe. Em seguida, vamos examinar o método `attempt`. O método `attempt` normalmente é usado para tratar tentativas de autenticação a partir do formulário de "login" da sua aplicação. Se a autenticação for bem-sucedida, você deve regenerar a [sessão](/docs/{{version}}/session) do usuário para evitar a [fixação de sessão](https://en.wikipedia.org/wiki/Session_fixation):

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Auth;

class LoginController extends Controller
{
    /**
     * Handle an authentication attempt.
     */
    public function authenticate(Request $request): RedirectResponse
    {
        $credentials = $request->validate([
            'email' => ['required', 'email'],
            'password' => ['required'],
        ]);

        if (Auth::attempt($credentials)) {
            $request->session()->regenerate();

            return redirect()->intended('dashboard');
        }

        return back()->withErrors([
            'email' => 'The provided credentials do not match our records.',
        ])->onlyInput('email');
    }
}
```

O método `attempt` aceita um array de pares chave / valor como seu primeiro argumento. Os valores no array serão usados para encontrar o usuário na sua tabela do banco de dados. Assim, no exemplo acima, o usuário será recuperado pelo valor da coluna `email`. Se o usuário for encontrado, a senha com hash armazenada no banco de dados será comparada com o valor de `password` passado ao método por meio do array. Você não deve aplicar hash ao valor de `password` da requisição recebida, pois o framework aplicará hash automaticamente ao valor antes de compará-lo com a senha com hash no banco de dados. Uma sessão autenticada será iniciada para o usuário se as duas senhas com hash corresponderem.

Lembre-se: os serviços de autenticação do Laravel recuperarão usuários do seu banco de dados com base na configuração do "provider" do guard de autenticação. No arquivo de configuração padrão `config/auth.php`, o provider de usuário Eloquent é especificado e instruído a usar o modelo `App\Models\User` ao recuperar usuários. Você pode alterar esses valores dentro do seu arquivo de configuração conforme as necessidades da sua aplicação.

O método `attempt` retornará `true` se a autenticação for bem-sucedida. Caso contrário, `false` será retornado.

O método `intended` fornecido pelo redirecionador do Laravel redirecionará o usuário para a URL que ele estava tentando acessar antes de ser interceptado pelo middleware de autenticação. Uma URI alternativa pode ser fornecida a esse método caso o destino pretendido não esteja disponível.

<a name="specifying-additional-conditions"></a>
#### Especificando Condições Adicionais

Se desejar, você também pode adicionar condições de consulta extras à consulta de autenticação, além do e-mail e da senha do usuário. Para isso, podemos simplesmente adicionar as condições de consulta ao array passado ao método `attempt`. Por exemplo, podemos verificar se o usuário está marcado como "ativo":

```php
if (Auth::attempt(['email' => $email, 'password' => $password, 'active' => 1])) {
    // Authentication was successful...
}
```

Para condições de consulta complexas, você pode fornecer um closure no seu array de credenciais. Esse closure será invocado com a instância de consulta, permitindo que você personalize a consulta com base nas necessidades da sua aplicação:

```php
use Illuminate\Database\Eloquent\Builder;

if (Auth::attempt([
    'email' => $email,
    'password' => $password,
    fn (Builder $query) => $query->has('activeSubscription'),
])) {
    // Authentication was successful...
}
```

> [!NOTE]
> Nesses exemplos, `email` não é uma opção obrigatória, é apenas usado como exemplo. Você deve usar o nome de coluna que corresponde a um "nome de usuário" na sua tabela do banco de dados.

O método `attemptWhen`, que recebe um closure como segundo argumento, pode ser usado para realizar uma inspeção mais extensa do usuário em potencial antes de realmente autenticar o usuário. O closure recebe o usuário em potencial e deve retornar `true` ou `false` para indicar se o usuário pode ser autenticado:

```php
if (Auth::attemptWhen([
    'email' => $email,
    'password' => $password,
], function (User $user) {
    return $user->isNotBanned();
})) {
    // Authentication was successful...
}
```

<a name="accessing-specific-guard-instances"></a>
#### Acessando Instâncias de Guard Específicas

Por meio do método `guard` da facade `Auth`, você pode especificar qual instância de guard gostaria de utilizar ao autenticar o usuário. Isso permite gerenciar a autenticação para partes separadas da sua aplicação usando modelos autenticáveis ou tabelas de usuários totalmente separadas.

O nome do guard passado ao método `guard` deve corresponder a um dos guards configurados no seu arquivo de configuração `auth.php`:

```php
if (Auth::guard('admin')->attempt($credentials)) {
    // ...
}
```

<a name="remembering-users"></a>
### Lembrando Usuários

Muitas aplicações web fornecem uma caixa de seleção "lembre-me" no formulário de login. Se você gostaria de fornecer a funcionalidade "lembre-me" na sua aplicação, você pode passar um valor booleano como segundo argumento ao método `attempt`.

Quando esse valor é `true`, o Laravel manterá o usuário autenticado indefinidamente ou até que ele encerre a sessão manualmente. Sua tabela `users` deve incluir a coluna string `remember_token`, que será usada para armazenar o token "lembre-me". A migração da tabela `users` incluída nas novas aplicações Laravel já inclui essa coluna:

```php
use Illuminate\Support\Facades\Auth;

if (Auth::attempt(['email' => $email, 'password' => $password], $remember)) {
    // The user is being remembered...
}
```

Se a sua aplicação oferece a funcionalidade "lembre-me", você pode usar o método `viaRemember` para determinar se o usuário atualmente autenticado foi autenticado usando o cookie "lembre-me":

```php
use Illuminate\Support\Facades\Auth;

if (Auth::viaRemember()) {
    // ...
}
```

<a name="other-authentication-methods"></a>
### Outros Métodos de Autenticação

<a name="authenticate-a-user-instance"></a>
#### Autenticar uma Instância de Usuário

Se você precisar definir uma instância de usuário existente como o usuário atualmente autenticado, você pode passar a instância de usuário ao método `login` da facade `Auth`. A instância de usuário fornecida deve ser uma implementação do [contrato](/docs/{{version}}/contracts) `Illuminate\Contracts\Auth\Authenticatable`. O modelo `App\Models\User` incluído no Laravel já implementa essa interface. Esse método de autenticação é útil quando você já tem uma instância de usuário válida, como logo após um usuário se registrar na sua aplicação:

```php
use Illuminate\Support\Facades\Auth;

Auth::login($user);
```

Você pode passar um valor booleano como segundo argumento ao método `login`. Esse valor indica se a funcionalidade "lembre-me" é desejada para a sessão autenticada. Lembre-se: isso significa que a sessão permanecerá autenticada indefinidamente ou até que o usuário encerre a sessão manualmente na aplicação:

```php
Auth::login($user, $remember = true);
```

Se necessário, você pode especificar um guard de autenticação antes de chamar o método `login`:

```php
Auth::guard('admin')->login($user);
```

<a name="authenticate-a-user-by-id"></a>
#### Autenticar um Usuário pelo ID

Para autenticar um usuário usando a chave primária do registro dele no banco de dados, você pode usar o método `loginUsingId`. Esse método aceita a chave primária do usuário que você deseja autenticar:

```php
Auth::loginUsingId(1);
```

Você pode passar um valor booleano ao argumento `remember` do método `loginUsingId`. Esse valor indica se a funcionalidade "lembre-me" é desejada para a sessão autenticada. Lembre-se: isso significa que a sessão permanecerá autenticada indefinidamente ou até que o usuário encerre a sessão manualmente na aplicação:

```php
Auth::loginUsingId(1, remember: true);
```

<a name="authenticate-a-user-once"></a>
#### Autenticar um Usuário Uma Vez

Você pode usar o método `once` para autenticar um usuário com a aplicação por uma única requisição. Nenhuma sessão ou cookie será utilizado ao chamar esse método, e o evento `Login` não será despachado:

```php
if (Auth::once($credentials)) {
    // ...
}
```

<a name="http-basic-authentication"></a>
## Autenticação HTTP Basic

[Autenticação HTTP Basic](https://en.wikipedia.org/wiki/Basic_access_authentication) fornece uma maneira rápida de autenticar os usuários da sua aplicação sem configurar uma página de "login" dedicada. Para começar, anexe o [middleware](/docs/{{version}}/middleware) `auth.basic` a uma rota. O middleware `auth.basic` está incluído no framework Laravel, portanto, você não precisa defini-lo:

```php
Route::get('/profile', function () {
    // Only authenticated users may access this route...
})->middleware('auth.basic');
```

Depois que o middleware for anexado à rota, você será solicitado automaticamente a fornecer credenciais ao acessar a rota no seu navegador. Por padrão, o middleware `auth.basic` assumirá que a coluna `email` na tabela `users` do seu banco de dados é o "nome de usuário" do usuário.

<a name="a-note-on-fastcgi"></a>
#### Uma Observação sobre o FastCGI

Se você estiver usando [PHP FastCGI](https://www.php.net/manual/en/install.fpm.php) e o Apache para servir a sua aplicação Laravel, a autenticação HTTP Basic pode não funcionar corretamente. Para corrigir esses problemas, as linhas seguintes podem ser adicionadas ao arquivo `.htaccess` da sua aplicação:

```apache
RewriteCond %{HTTP:Authorization} ^(.+)$
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
```

<a name="stateless-http-basic-authentication"></a>
### Autenticação HTTP Basic Sem Estado

Você também pode usar a Autenticação HTTP Basic sem definir um cookie de identificador de usuário na sessão. Isso é principalmente útil se você optar por usar a Autenticação HTTP para autenticar requisições à API da sua aplicação. Para isso, [defina um middleware](/docs/{{version}}/middleware) que chama o método `onceBasic`. Se nenhum response for retornado pelo método `onceBasic`, a requisição pode ser repassada à aplicação:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Symfony\Component\HttpFoundation\Response;

class AuthenticateOnceWithBasicAuth
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        return Auth::onceBasic() ?: $next($request);
    }

}
```

Em seguida, anexe o middleware a uma rota:

```php
Route::get('/api/user', function () {
    // Only authenticated users may access this route...
})->middleware(AuthenticateOnceWithBasicAuth::class);
```

<a name="logging-out"></a>
## Encerrando a Sessão

Para encerrar manualmente as sessões dos usuários na sua aplicação, você pode usar o método `logout` fornecido pela facade `Auth`. Isso removerá as informações de autenticação da sessão do usuário para que as requisições subsequentes não sejam autenticadas.

Além de chamar o método `logout`, é recomendado invalidar a sessão do usuário e regenerar seu [token CSRF](/docs/{{version}}/csrf). Depois de encerrar a sessão do usuário, você normalmente redirecionará o usuário para a raiz da sua aplicação:

```php
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Auth;

/**
 * Log the user out of the application.
 */
public function logout(Request $request): RedirectResponse
{
    Auth::logout();

    $request->session()->invalidate();

    $request->session()->regenerateToken();

    return redirect('/');
}
```

<a name="invalidating-sessions-on-other-devices"></a>
### Invalidando Sessões em Outros Dispositivos

O Laravel também fornece um mecanismo para invalidar e "encerrar" as sessões de um usuário que estão ativas em outros dispositivos sem invalidar a sessão no dispositivo atual dele. Esse recurso normalmente é utilizado quando um usuário está alterando ou atualizando sua senha e você gostaria de invalidar as sessões em outros dispositivos mantendo o dispositivo atual autenticado.

Antes de começar, você deve garantir que o middleware `Illuminate\Session\Middleware\AuthenticateSession` esteja incluído nas rotas que devem receber autenticação de sessão. Normalmente, você deve colocar esse middleware em uma definição de grupo de rotas para que ele possa ser aplicado à maioria das rotas da sua aplicação. Por padrão, o middleware `AuthenticateSession` pode ser anexado a uma rota usando o [alias de middleware](/docs/{{version}}/middleware#middleware-aliases) `auth.session`:

```php
Route::middleware(['auth', 'auth.session'])->group(function () {
    Route::get('/', function () {
        // ...
    });
});
```

Em seguida, você pode usar o método `logoutOtherDevices` fornecido pela facade `Auth`. Esse método exige que o usuário confirme sua senha atual, que a sua aplicação deve aceitar por meio de um formulário de entrada:

```php
use Illuminate\Support\Facades\Auth;

Auth::logoutOtherDevices($currentPassword);
```

Quando o método `logoutOtherDevices` é invocado, as outras sessões do usuário serão invalidadas por completo, o que significa que ele será "desconectado" de todos os guards pelos quais havia sido autenticado anteriormente.

<a name="password-confirmation"></a>
## Confirmação de Senha

Ao construir a sua aplicação, você pode ocasionalmente ter ações que devem exigir que o usuário confirme sua senha antes que a ação seja executada ou antes que o usuário seja redirecionado para uma área sensível da aplicação. O Laravel inclui middleware integrado para tornar esse processo muito fácil. Implementar esse recurso exigirá que você defina duas rotas: uma rota para exibir uma view que solicita que o usuário confirme sua senha e outra rota para confirmar que a senha é válida e redirecionar o usuário para seu destino pretendido.

> [!NOTE]
> A documentação seguinte discute como se integrar diretamente aos recursos de confirmação de senha do Laravel; no entanto, se você gostaria de começar mais rapidamente, os [kits iniciais de aplicação Laravel](/docs/{{version}}/starter-kits) incluem suporte para esse recurso!

<a name="password-confirmation-configuration"></a>
### Configuração

Depois de confirmar sua senha, um usuário não será solicitado a confirmá-la novamente por três horas. No entanto, você pode configurar o tempo antes que o usuário seja solicitado novamente pela sua senha alterando o valor da configuração `password_timeout` dentro do arquivo de configuração `config/auth.php` da sua aplicação.

<a name="password-confirmation-routing"></a>
### Roteamento

<a name="the-password-confirmation-form"></a>
#### O Formulário de Confirmação de Senha

Primeiro, definiremos uma rota para exibir uma view que solicita que o usuário confirme sua senha:

```php
Route::get('/confirm-password', function () {
    return view('auth.confirm-password');
})->middleware('auth')->name('password.confirm');
```

Como você pode esperar, a view retornada por essa rota deve ter um formulário contendo um campo `password`. Além disso, sinta-se à vontade para incluir na view um texto explicando que o usuário está entrando em uma área protegida da aplicação e precisa confirmar sua senha.

<a name="confirming-the-password"></a>
#### Confirmando a Senha

Em seguida, definiremos uma rota que tratará a requisição do formulário a partir da view "confirmar senha". Essa rota será responsável por validar a senha e redirecionar o usuário para seu destino pretendido:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;

Route::post('/confirm-password', function (Request $request) {
    if (! Hash::check($request->password, $request->user()->password)) {
        return back()->withErrors([
            'password' => ['The provided password does not match our records.']
        ]);
    }

    $request->session()->passwordConfirmed();

    return redirect()->intended();
})->middleware(['auth', 'throttle:6,1']);
```

Antes de continuar, vamos examinar essa rota mais detalhadamente. Primeiro, determina-se que o campo `password` da requisição realmente corresponde à senha do usuário autenticado. Se a senha for válida, precisamos informar à sessão do Laravel que o usuário confirmou sua senha. O método `passwordConfirmed` definirá um registro de data e hora (timestamp) na sessão do usuário que o Laravel pode usar para determinar quando o usuário confirmou sua senha pela última vez. Por fim, podemos redirecionar o usuário para seu destino pretendido.

<a name="password-confirmation-protecting-routes"></a>
### Protegendo Rotas

Você deve garantir que qualquer rota que execute uma ação que exige confirmação recente de senha seja atribuída ao middleware `password.confirm`. Esse middleware está incluído na instalação padrão do Laravel e armazenará automaticamente o destino pretendido do usuário na sessão para que o usuário possa ser redirecionado para esse local depois de confirmar sua senha. Depois de armazenar o destino pretendido do usuário na sessão, o middleware redirecionará o usuário para a [rota nomeada](/docs/{{version}}/routing#named-routes) `password.confirm`:

```php
Route::get('/settings', function () {
    // ...
})->middleware(['password.confirm']);

Route::post('/settings', function () {
    // ...
})->middleware(['password.confirm']);
```

<a name="adding-custom-guards"></a>
## Adicionando Guards Personalizados

Você pode definir seus próprios guards de autenticação usando o método `extend` da facade `Auth`. Você deve colocar sua chamada ao método `extend` dentro de um [service provider](/docs/{{version}}/providers). Como o Laravel já vem com um `AppServiceProvider`, podemos colocar o código nesse provider:

```php
<?php

namespace App\Providers;

use App\Services\Auth\JwtGuard;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    // ...

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Auth::extend('jwt', function (Application $app, string $name, array $config) {
            // Return an instance of Illuminate\Contracts\Auth\Guard...

            return new JwtGuard(Auth::createUserProvider($config['provider']));
        });
    }
}
```

Como você pode ver no exemplo acima, o callback passado ao método `extend` deve retornar uma implementação de `Illuminate\Contracts\Auth\Guard`. Essa interface contém alguns métodos que você precisará implementar para definir um guard personalizado. Depois que seu guard personalizado for definido, você pode fazer referência ao guard na configuração `guards` do seu arquivo de configuração `auth.php`:

```php
'guards' => [
    'api' => [
        'driver' => 'jwt',
        'provider' => 'users',
    ],
],
```

<a name="closure-request-guards"></a>
### Guards de Requisição com Closure

A maneira mais simples de implementar um sistema de autenticação personalizado baseado em requisições HTTP é usando o método `Auth::viaRequest`. Esse método permite definir rapidamente seu processo de autenticação usando um único closure.

Para começar, chame o método `Auth::viaRequest` dentro do método `boot` do `AppServiceProvider` da sua aplicação. O método `viaRequest` aceita um nome de driver de autenticação como primeiro argumento. Esse nome pode ser qualquer string que descreva o seu guard personalizado. O segundo argumento passado ao método deve ser um closure que recebe a requisição HTTP recebida e retorna uma instância de usuário ou, se a autenticação falhar, `null`:

```php
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Auth::viaRequest('custom-token', function (Request $request) {
        return User::where('token', (string) $request->token)->first();
    });
}
```

Depois que seu driver de autenticação personalizado for definido, você pode configurá-lo como um driver dentro da configuração `guards` do seu arquivo de configuração `auth.php`:

```php
'guards' => [
    'api' => [
        'driver' => 'custom-token',
    ],
],
```

Por fim, você pode fazer referência ao guard ao atribuir o middleware de autenticação a uma rota:

```php
Route::middleware('auth:api')->group(function () {
    // ...
});
```

<a name="adding-custom-user-providers"></a>
## Adicionando Providers de Usuário Personalizados

Se você não estiver usando um banco de dados relacional tradicional para armazenar seus usuários, precisará estender o Laravel com seu próprio provider de usuário de autenticação. Usaremos o método `provider` da facade `Auth` para definir um provider de usuário personalizado. O resolvedor do provider de usuário deve retornar uma implementação de `Illuminate\Contracts\Auth\UserProvider`:

```php
<?php

namespace App\Providers;

use App\Extensions\MongoUserProvider;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    // ...

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Auth::provider('mongo', function (Application $app, array $config) {
            // Return an instance of Illuminate\Contracts\Auth\UserProvider...

            return new MongoUserProvider($app->make('mongo.connection'));
        });
    }
}
```

Depois de registrar o provider usando o método `provider`, você pode alternar para o novo provider de usuário no seu arquivo de configuração `auth.php`. Primeiro, defina um `provider` que usa seu novo driver:

```php
'providers' => [
    'users' => [
        'driver' => 'mongo',
    ],
],
```

Por fim, você pode fazer referência a esse provider na sua configuração `guards`:

```php
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],
],
```

<a name="the-user-provider-contract"></a>
### O Contrato do Provider de Usuário

As implementações de `Illuminate\Contracts\Auth\UserProvider` são responsáveis por buscar uma implementação de `Illuminate\Contracts\Auth\Authenticatable` em um sistema de armazenamento persistente, como MySQL, MongoDB, etc. Essas duas interfaces permitem que os mecanismos de autenticação do Laravel continuem funcionando independentemente de como os dados do usuário são armazenados ou de qual tipo de classe é usado para representar o usuário autenticado:

Vamos examinar o contrato `Illuminate\Contracts\Auth\UserProvider`:

```php
<?php

namespace Illuminate\Contracts\Auth;

interface UserProvider
{
    public function retrieveById($identifier);
    public function retrieveByToken($identifier, $token);
    public function updateRememberToken(Authenticatable $user, $token);
    public function retrieveByCredentials(array $credentials);
    public function validateCredentials(Authenticatable $user, array $credentials);
    public function rehashPasswordIfRequired(Authenticatable $user, array $credentials, bool $force = false);
}
```

A função `retrieveById` normalmente recebe uma chave que representa o usuário, como um ID com incremento automático de um banco de dados MySQL. A implementação de `Authenticatable` correspondente ao ID deve ser recuperada e retornada pelo método.

A função `retrieveByToken` recupera um usuário pelo seu `$identifier` exclusivo e pelo `$token` "lembre-me", geralmente armazenado em uma coluna do banco de dados como `remember_token`. Como no método anterior, a implementação de `Authenticatable` com um valor de token correspondente deve ser retornada por esse método.

O método `updateRememberToken` atualiza o `remember_token` da instância `$user` com o novo `$token`. Um token novo é atribuído aos usuários em uma tentativa bem-sucedida de autenticação "lembre-me" ou quando o usuário está encerrando a sessão.

O método `retrieveByCredentials` recebe o array de credenciais passado ao método `Auth::attempt` ao tentar se autenticar em uma aplicação. O método deve então "consultar" o armazenamento persistente subjacente em busca do usuário correspondente a essas credenciais. Normalmente, esse método executará uma consulta com uma condição "where" que procura um registro de usuário com um "nome de usuário" correspondente ao valor de `$credentials['username']`. O método deve retornar uma implementação de `Authenticatable`. **Esse método não deve tentar realizar nenhuma validação de senha ou autenticação.**

O método `validateCredentials` deve comparar o `$user` fornecido com as `$credentials` para autenticar o usuário. Por exemplo, esse método normalmente usará o método `Hash::check` para comparar o valor de `$user->getAuthPassword()` com o valor de `$credentials['password']`. Esse método deve retornar `true` ou `false` indicando se a senha é válida.

O método `rehashPasswordIfRequired` deve gerar novamente o hash da senha do `$user` fornecido, se necessário e suportado. Por exemplo, esse método normalmente usará o método `Hash::needsRehash` para determinar se o valor de `$credentials['password']` precisa ter o hash gerado novamente. Se a senha precisar ter o hash gerado novamente, o método deve usar o método `Hash::make` para gerar novamente o hash da senha e atualizar o registro do usuário no armazenamento persistente subjacente.

<a name="the-authenticatable-contract"></a>
### O Contrato Authenticatable

Agora que exploramos cada um dos métodos do `UserProvider`, vamos examinar o contrato `Authenticatable`. Lembre-se: os providers de usuário devem retornar implementações dessa interface a partir dos métodos `retrieveById`, `retrieveByToken` e `retrieveByCredentials`:

```php
<?php

namespace Illuminate\Contracts\Auth;

interface Authenticatable
{
    public function getAuthIdentifierName();
    public function getAuthIdentifier();
    public function getAuthPasswordName();
    public function getAuthPassword();
    public function getRememberToken();
    public function setRememberToken($value);
    public function getRememberTokenName();
}
```

Essa interface é simples. O método `getAuthIdentifierName` deve retornar o nome da coluna de "chave primária" do usuário e o método `getAuthIdentifier` deve retornar a "chave primária" do usuário. Ao usar um backend MySQL, provavelmente seria a chave primária com incremento automático atribuída ao registro do usuário. O método `getAuthPasswordName` deve retornar o nome da coluna de senha do usuário. O método `getAuthPassword` deve retornar a senha com hash do usuário.

Essa interface permite que o sistema de autenticação trabalhe com qualquer classe de "usuário", independentemente do ORM ou da camada de abstração de armazenamento que você esteja usando. Por padrão, o Laravel inclui uma classe `App\Models\User` no diretório `app/Models` que implementa essa interface.

<a name="automatic-password-rehashing"></a>
## Rehash Automático de Senha

O algoritmo padrão de hashing de senha do Laravel é o bcrypt. O "fator de trabalho" para hashes bcrypt pode ser ajustado por meio do arquivo de configuração `config/hashing.php` da sua aplicação ou da variável de ambiente `BCRYPT_ROUNDS`.

Normalmente, o fator de trabalho do bcrypt deve ser aumentado ao longo do tempo conforme a capacidade de processamento da CPU / GPU aumenta. Se você aumentar o fator de trabalho do bcrypt para a sua aplicação, o Laravel gerará novamente os hashes das senhas dos usuários de forma graciosa e automática conforme os usuários se autenticam na sua aplicação por meio dos kits iniciais do Laravel ou quando você [autentica usuários manualmente](#authenticating-users) por meio do método `attempt`.

Normalmente, o rehash automático de senha não deve interromper a sua aplicação; no entanto, você pode desativar esse comportamento publicando o arquivo de configuração `hashing`:

```shell
php artisan config:publish hashing
```

Depois que o arquivo de configuração for publicado, você pode definir o valor de configuração `rehash_on_login` como `false`:

```php
'rehash_on_login' => false,
```

<a name="events"></a>
## Eventos

O Laravel despacha uma variedade de [eventos](/docs/{{version}}/events) durante o processo de autenticação. Você pode [definir listeners](/docs/{{version}}/events) para qualquer um dos eventos seguintes:

<div class="overflow-auto">

| Event Name                                     |
| ---------------------------------------------- |
| `Illuminate\Auth\Events\Registered`            |
| `Illuminate\Auth\Events\Attempting`            |
| `Illuminate\Auth\Events\Authenticated`         |
| `Illuminate\Auth\Events\Login`                 |
| `Illuminate\Auth\Events\Failed`                |
| `Illuminate\Auth\Events\Validated`             |
| `Illuminate\Auth\Events\Verified`              |
| `Illuminate\Auth\Events\Logout`                |
| `Illuminate\Auth\Events\CurrentDeviceLogout`   |
| `Illuminate\Auth\Events\OtherDeviceLogout`     |
| `Illuminate\Auth\Events\Lockout`               |
| `Illuminate\Auth\Events\PasswordReset`         |
| `Illuminate\Auth\Events\PasswordResetLinkSent` |

</div>
