# Laravel Passport

- [Introdução](#introduction)
    - [Passport ou Sanctum?](#passport-or-sanctum)
- [Instalação](#installation)
    - [Implantando o Passport](#deploying-passport)
    - [Atualizando o Passport](#upgrading-passport)
- [Configuração](#configuration)
    - [Duração dos Tokens](#token-lifetimes)
    - [Sobrescrevendo os Models Padrão](#overriding-default-models)
    - [Sobrescrevendo as Rotas](#overriding-routes)
- [Grant de Código de Autorização](#authorization-code-grant)
    - [Gerenciando Clientes](#managing-clients)
    - [Solicitando Tokens](#requesting-tokens)
    - [Gerenciando Tokens](#managing-tokens)
    - [Atualizando Tokens](#refreshing-tokens)
    - [Revogando Tokens](#revoking-tokens)
    - [Expurgando Tokens](#purging-tokens)
- [Grant de Código de Autorização com PKCE](#code-grant-pkce)
    - [Criando o Cliente](#creating-a-auth-pkce-grant-client)
    - [Solicitando Tokens](#requesting-auth-pkce-grant-tokens)
- [Grant de Autorização de Dispositivo](#device-authorization-grant)
    - [Criando um Cliente de Grant de Autorização de Dispositivo](#creating-a-device-authorization-grant-client)
    - [Solicitando Tokens](#requesting-device-authorization-grant-tokens)
- [Grant de Senha](#password-grant)
    - [Criando um Cliente de Grant de Senha](#creating-a-password-grant-client)
    - [Solicitando Tokens](#requesting-password-grant-tokens)
    - [Solicitando Todos os Scopes](#requesting-all-scopes)
    - [Personalizando o Provider de Usuário](#customizing-the-user-provider)
    - [Personalizando o Campo de Nome de Usuário](#customizing-the-username-field)
    - [Personalizando a Validação de Senha](#customizing-the-password-validation)
- [Grant Implícito](#implicit-grant)
- [Grant de Credenciais do Cliente](#client-credentials-grant)
    - [Obtendo Tokens](#retrieving-tokens)
- [Tokens de Acesso Pessoal](#personal-access-tokens)
    - [Criando um Cliente de Acesso Pessoal](#creating-a-personal-access-client)
    - [Personalizando o Provider de Usuário](#customizing-the-user-provider-for-pat)
    - [Gerenciando Tokens de Acesso Pessoal](#managing-personal-access-tokens)
- [Protegendo Rotas](#protecting-routes)
    - [Via Middleware](#via-middleware)
    - [Passando o Token de Acesso](#passing-the-access-token)
- [Scopes do Token](#token-scopes)
    - [Definindo Scopes](#defining-scopes)
    - [Scope Padrão](#default-scope)
    - [Atribuindo Scopes aos Tokens](#assigning-scopes-to-tokens)
    - [Verificando Scopes](#checking-scopes)
- [Autenticação de SPA](#spa-authentication)
- [Eventos](#events)
- [Testes](#testing)

<a name="introduction"></a>
## Introdução

[Laravel Passport](https://github.com/laravel/passport) fornece uma implementação completa de servidor OAuth2 para sua aplicação Laravel em poucos minutos. O Passport é construído sobre o [servidor OAuth2 do League](https://github.com/thephpleague/oauth2-server) mantido por Andy Millington e Simon Hamp.

> [!NOTE]
> Esta documentação pressupõe que você já está familiarizado com o OAuth2. Se você não sabe nada sobre OAuth2, considere familiarizar-se com a [terminologia](https://oauth2.thephpleague.com/terminology/) geral e os recursos do OAuth2 antes de continuar.

<a name="passport-or-sanctum"></a>
### Passport ou Sanctum?

Antes de começar, talvez você queira determinar se o Laravel Passport ou o [Laravel Sanctum](/docs/{{version}}/sanctum) atenderia melhor sua aplicação. Se sua aplicação absolutamente precisa ser compatível com OAuth2, então você deve usar o Laravel Passport.

No entanto, se você está tentando autenticar uma aplicação de página única (single-page application), uma aplicação móvel ou emitir tokens de API, deve usar o [Laravel Sanctum](/docs/{{version}}/sanctum). O Laravel Sanctum não é compatível com OAuth2; no entanto, ele oferece uma experiência de desenvolvimento de autenticação de API muito mais simples.

<a name="installation"></a>
## Instalação

Você pode instalar o Laravel Passport por meio do comando Artisan `install:api`:

```shell
php artisan install:api --passport
```

Este comando publicará e executará as migrações de banco de dados necessárias para criar as tabelas de que sua aplicação precisa para armazenar clientes OAuth2 e tokens de acesso. O comando também criará as chaves de criptografia necessárias para gerar tokens de acesso seguros.

Depois de executar o comando `install:api`, adicione a trait `Laravel\Passport\HasApiTokens` e a interface `Laravel\Passport\Contracts\OAuthenticatable` ao seu model `App\Models\User`. Essa trait fornecerá alguns métodos auxiliares ao seu model que permitem inspecionar o token e os scopes do usuário autenticado:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Passport\Contracts\OAuthenticatable;
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable implements OAuthenticatable
{
    use HasApiTokens, HasFactory, Notifiable;
}
```

Por fim, no arquivo de configuração `config/auth.php` da sua aplicação, você deve definir um guard de autenticação `api` e definir a opção `driver` como `passport`. Isso instruirá sua aplicação a usar o `TokenGuard` do Passport ao autenticar requisições de API recebidas:

```php
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],

    'api' => [
        'driver' => 'passport',
        'provider' => 'users',
    ],
],
```

<a name="deploying-passport"></a>
### Implantando o Passport

Ao implantar o Passport nos servidores da sua aplicação pela primeira vez, você provavelmente precisará executar o comando `passport:keys`. Esse comando gera as chaves de criptografia de que o Passport precisa para gerar tokens de acesso. As chaves geradas normalmente não são mantidas no controle de versão:

```shell
php artisan passport:keys
```

Se necessário, você pode definir o caminho de onde as chaves do Passport devem ser carregadas. Você pode usar o método `Passport::loadKeysFrom` para isso. Normalmente, esse método deve ser chamado a partir do método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Passport::loadKeysFrom(__DIR__.'/../secrets/oauth');
}
```

<a name="loading-keys-from-the-environment"></a>
#### Carregando Chaves a partir do Ambiente

Como alternativa, você pode publicar o arquivo de configuração do Passport usando o comando Artisan `vendor:publish`:

```shell
php artisan vendor:publish --tag=passport-config
```

Depois que o arquivo de configuração for publicado, você pode carregar as chaves de criptografia da sua aplicação definindo-as como variáveis de ambiente:

```ini
PASSPORT_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----
<private key here>
-----END RSA PRIVATE KEY-----"

PASSPORT_PUBLIC_KEY="-----BEGIN PUBLIC KEY-----
<public key here>
-----END PUBLIC KEY-----"
```

<a name="upgrading-passport"></a>
### Atualizando o Passport

Ao atualizar para uma nova versão principal do Passport, é importante revisar cuidadosamente [o guia de atualização](https://github.com/laravel/passport/blob/master/UPGRADE.md).

<a name="configuration"></a>
## Configuração

<a name="token-lifetimes"></a>
### Duração dos Tokens

Por padrão, o Passport emite tokens de acesso de longa duração que expiram após um ano. Se você quiser configurar uma duração de token mais longa / mais curta, pode usar os métodos `tokensExpireIn`, `refreshTokensExpireIn` e `personalAccessTokensExpireIn`. Esses métodos devem ser chamados a partir do método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
use Carbon\CarbonInterval;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Passport::tokensExpireIn(CarbonInterval::days(15));
    Passport::refreshTokensExpireIn(CarbonInterval::days(30));
    Passport::personalAccessTokensExpireIn(CarbonInterval::months(6));
}
```

> [!WARNING]
> As colunas `expires_at` nas tabelas de banco de dados do Passport são somente leitura e servem apenas para exibição. Ao emitir tokens, o Passport armazena as informações de expiração dentro dos tokens assinados e criptografados. Se você precisar invalidar um token, deve [revogá-lo](#revoking-tokens).

<a name="overriding-default-models"></a>
### Sobrescrevendo os Models Padrão

Você pode estender os models usados internamente pelo Passport definindo seu próprio model e estendendo o model correspondente do Passport:

```php
use Laravel\Passport\Client as PassportClient;

class Client extends PassportClient
{
    // ...
}
```

Depois de definir seu model, você pode instruir o Passport a usar seu model personalizado por meio da classe `Laravel\Passport\Passport`. Normalmente, você deve informar ao Passport sobre seus models personalizados no método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
use App\Models\Passport\AuthCode;
use App\Models\Passport\Client;
use App\Models\Passport\DeviceCode;
use App\Models\Passport\RefreshToken;
use App\Models\Passport\Token;
use Laravel\Passport\Passport;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Passport::useTokenModel(Token::class);
    Passport::useRefreshTokenModel(RefreshToken::class);
    Passport::useAuthCodeModel(AuthCode::class);
    Passport::useClientModel(Client::class);
    Passport::useDeviceCodeModel(DeviceCode::class);
}
```

<a name="overriding-routes"></a>
### Sobrescrevendo as Rotas

Às vezes, você pode querer personalizar as rotas definidas pelo Passport. Para isso, primeiro você precisa ignorar as rotas registradas pelo Passport adicionando `Passport::ignoreRoutes` ao método `register` do `AppServiceProvider` da sua aplicação:

```php
use Laravel\Passport\Passport;

/**
 * Register any application services.
 */
public function register(): void
{
    Passport::ignoreRoutes();
}
```

Em seguida, você pode copiar as rotas definidas pelo Passport no [arquivo de rotas do Passport](https://github.com/laravel/passport/blob/master/routes/web.php) para o arquivo `routes/web.php` da sua aplicação e modificá-las como preferir:

```php
Route::group([
    'as' => 'passport.',
    'prefix' => config('passport.path', 'oauth'),
    'namespace' => '\Laravel\Passport\Http\Controllers',
], function () {
    // Passport routes...
});
```

<a name="authorization-code-grant"></a>
## Grant de Código de Autorização

Usar o OAuth2 por meio de códigos de autorização é a forma como a maioria dos desenvolvedores conhece o OAuth2. Ao usar códigos de autorização, uma aplicação cliente redirecionará um usuário para o seu servidor, onde ele poderá aprovar ou negar a requisição para emitir um token de acesso ao cliente.

Para começar, precisamos instruir o Passport sobre como retornar nossa view de "autorização".

Toda a lógica de renderização da view de autorização pode ser personalizada usando os métodos apropriados disponíveis na classe `Laravel\Passport\Passport`. Normalmente, você deve chamar esse método a partir do método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
use Inertia\Inertia;
use Laravel\Passport\Passport;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    // Ao fornecer um nome de view
    Passport::authorizationView('auth.oauth.authorize');

    // By providing a closure...
    Passport::authorizationView(
        fn ($parameters) => Inertia::render('Auth/OAuth/Authorize', [
            'request' => $parameters['request'],
            'authToken' => $parameters['authToken'],
            'client' => $parameters['client'],
            'user' => $parameters['user'],
            'scopes' => $parameters['scopes'],
        ])
    );
}
```

O Passport definirá automaticamente a rota `/oauth/authorize` que retorna essa view. Seu template `auth.oauth.authorize` deve incluir um formulário que faça uma requisição POST para a rota `passport.authorizations.approve` para aprovar a autorização e um formulário que faça uma requisição DELETE para a rota `passport.authorizations.deny` para negar a autorização. As rotas `passport.authorizations.approve` e `passport.authorizations.deny` esperam os campos `state`, `client_id` e `auth_token`.

<a name="managing-clients"></a>
### Gerenciando Clientes

Desenvolvedores que constroem aplicações que precisam interagir com a API da sua aplicação precisarão registrar a aplicação deles na sua, criando um "cliente". Normalmente, isso consiste em fornecer o nome da sua aplicação e uma URI para a qual sua aplicação pode redirecionar após os usuários aprovarem sua requisição de autorização.

<a name="managing-first-party-clients"></a>
#### Clientes First-Party

A maneira mais simples de criar um cliente é usar o comando Artisan `passport:client`. Esse comando pode ser usado para criar clientes first-party ou para testar sua funcionalidade OAuth2. Ao executar o comando `passport:client`, o Passport solicitará mais informações sobre seu cliente e fornecerá um ID de cliente e um segredo:

```shell
php artisan passport:client
```

Se você quiser permitir várias URIs de redirecionamento para seu cliente, pode especificá-las usando uma lista delimitada por vírgulas quando a URI for solicitada pelo comando `passport:client`. Todas as URIs que contêm vírgulas devem ser codificadas em URI:

```shell
https://third-party-app.com/callback,https://example.com/oauth/redirect
```

<a name="managing-third-party-clients"></a>
#### Clientes de Terceiros

Como os usuários da sua aplicação não poderão utilizar o comando `passport:client`, você pode usar o método `createAuthorizationCodeGrantClient` da classe `Laravel\Passport\ClientRepository` para registrar um cliente para um determinado usuário:

```php
use App\Models\User;
use Laravel\Passport\ClientRepository;

$user = User::find($userId);

// Creating an OAuth app client that belongs to the given user...
$client = app(ClientRepository::class)->createAuthorizationCodeGrantClient(
    user: $user,
    name: 'Example App',
    redirectUris: ['https://third-party-app.com/callback'],
    confidential: false,
    enableDeviceFlow: true
);

// Recuperando todos os clientes de aplicativo OAuth que pertencem ao usuário
$clients = $user->oauthApps()->get();
```

O método `createAuthorizationCodeGrantClient` retorna uma instância de `Laravel\Passport\Client`. Você pode exibir o `$client->id` como o ID do cliente e o `$client->plainSecret` como o segredo do cliente para o usuário.

<a name="requesting-tokens"></a>
### Solicitando Tokens

<a name="requesting-tokens-redirecting-for-authorization"></a>
#### Redirecionando para Autorização

Depois que um cliente for criado, os desenvolvedores podem usar seu ID de cliente e segredo para solicitar um código de autorização e um token de acesso da sua aplicação. Primeiro, a aplicação consumidora deve fazer uma requisição de redirecionamento para a rota `/oauth/authorize` da sua aplicação, da seguinte forma:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Str;

Route::get('/redirect', function (Request $request) {
    $request->session()->put('state', $state = Str::random(40));

    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'code',
        'scope' => 'user:read orders:create',
        'state' => $state,
        // 'prompt' => '', // "none", "consent", or "login"
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

O parâmetro `prompt` pode ser usado para especificar o comportamento de autenticação da aplicação Passport.

Se o valor de `prompt` for `none`, o Passport sempre lançará um erro de autenticação se o usuário ainda não estiver autenticado na aplicação Passport. Se o valor for `consent`, o Passport sempre exibirá a tela de aprovação da autorização, mesmo que todos os scopes já tenham sido concedidos anteriormente à aplicação consumidora. Quando o valor for `login`, a aplicação Passport sempre solicitará que o usuário faça login novamente na aplicação, mesmo que ele já tenha uma sessão existente.

Se nenhum valor de `prompt` for fornecido, o usuário será solicitado a autorizar apenas se ele não tiver autorizado anteriormente o acesso à aplicação consumidora para os scopes solicitados.

> [!NOTE]
> Lembre-se: a rota `/oauth/authorize` já é definida pelo Passport. Você não precisa definir essa rota manualmente.

<a name="approving-the-request"></a>
#### Aprovando a Requisição

Ao receber requisições de autorização, o Passport responderá automaticamente com base no valor do parâmetro `prompt` (se presente) e pode exibir um template ao usuário permitindo que ele aprove ou negue a requisição de autorização. Se ele aprovar a requisição, será redirecionado de volta para o `redirect_uri` especificado pela aplicação consumidora. O `redirect_uri` deve corresponder à URL `redirect` especificada quando o cliente foi criado.

Às vezes, você pode querer ignorar o prompt de autorização, como ao autorizar um cliente first-party. Você pode fazer isso [estendendo o model `Client`](#overriding-default-models) e definindo um método `skipsAuthorization`. Se `skipsAuthorization` retornar `true`, o cliente será aprovado e o usuário será redirecionado de volta para o `redirect_uri` imediatamente, a menos que a aplicação consumidora tenha definido explicitamente o parâmetro `prompt` ao redirecionar para autorização:

```php
<?php

namespace App\Models\Passport;

use Illuminate\Contracts\Auth\Authenticatable;
use Laravel\Passport\Client as BaseClient;

class Client extends BaseClient
{
    /**
     * Determine se o cliente deve ignorar o prompt de autorização
     *
     * @param  \Laravel\Passport\Scope[]  $scopes
     */
    public function skipsAuthorization(Authenticatable $user, array $scopes): bool
    {
        return $this->firstParty();
    }
}
```

<a name="requesting-tokens-converting-authorization-codes-to-access-tokens"></a>
#### Convertendo Códigos de Autorização em Tokens de Acesso

Se o usuário aprovar a requisição de autorização, ele será redirecionado de volta para a aplicação consumidora. O consumidor deve primeiro comparar o parâmetro `state` com o valor armazenado antes do redirecionamento. Se o parâmetro state corresponder, o consumidor deve enviar uma requisição `POST` para sua aplicação para solicitar um token de acesso. A requisição deve incluir o código de autorização emitido pela sua aplicação quando o usuário aprovou a requisição de autorização:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;

Route::get('/callback', function (Request $request) {
    $state = $request->session()->pull('state');

    throw_unless(
        strlen($state) > 0 && $state === $request->state,
        InvalidArgumentException::class,
        'Invalid state value.'
    );

    $response = Http::asForm()->post('https://passport-app.test/oauth/token', [
        'grant_type' => 'authorization_code',
        'client_id' => 'your-client-id',
        'client_secret' => 'your-client-secret',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'code' => $request->code,
    ]);

    return $response->json();
});
```

Esta rota `/oauth/token` retornará uma resposta JSON contendo os atributos `access_token`, `refresh_token` e `expires_in`. O atributo `expires_in` contém o número de segundos até o token de acesso expirar.

> [!NOTE]
> Como a rota `/oauth/authorize`, a rota `/oauth/token` é definida para você pelo Passport. Não há necessidade de definir essa rota manualmente.

<a name="managing-tokens"></a>
### Gerenciando Tokens

Você pode obter os tokens autorizados do usuário usando o método `tokens` da trait `Laravel\Passport\HasApiTokens`. Por exemplo, isso pode ser usado para oferecer aos seus usuários um painel de administração para acompanhar suas conexões com aplicações de terceiros:

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Support\Facades\Date;
use Laravel\Passport\Token;

$user = User::find($userId);

// Retrieving all of the valid tokens for the user...
$tokens = $user->tokens()
    ->where('revoked', false)
    ->where('expires_at', '>', Date::now())
    ->get();

// Recuperando todas as conexões do usuário com clientes de aplicativo OAuth de terceiros
$connections = $tokens->load('client')
    ->reject(fn (Token $token) => $token->client->firstParty())
    ->groupBy('client_id')
    ->map(fn (Collection $tokens) => [
        'client' => $tokens->first()->client,
        'scopes' => $tokens->pluck('scopes')->flatten()->unique()->values()->all(),
        'tokens_count' => $tokens->count(),
    ])
    ->values();
```

<a name="refreshing-tokens"></a>
### Atualizando Tokens

Se sua aplicação emite tokens de acesso de curta duração, os usuários precisarão atualizar seus tokens de acesso por meio do refresh token fornecido a eles quando o token de acesso foi emitido:

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'refresh_token',
    'refresh_token' => 'the-refresh-token',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret', // Necessário apenas para clientes confidenciais
    'scope' => 'user:read orders:create',
]);

return $response->json();
```

Esta rota `/oauth/token` retornará uma resposta JSON contendo os atributos `access_token`, `refresh_token` e `expires_in`. O atributo `expires_in` contém o número de segundos até o token de acesso expirar.

<a name="revoking-tokens"></a>
### Revogando Tokens

Você pode revogar um token usando o método `revoke` no model `Laravel\Passport\Token`. Você pode revogar o refresh token de um token usando o método `revoke` no model `Laravel\Passport\RefreshToken`:

```php
use Laravel\Passport\Passport;
use Laravel\Passport\Token;

$token = Passport::token()->find($tokenId);

// Revoke an access token...
$token->revoke();

// Revoke the token's refresh token...
$token->refreshToken?->revoke();

// Revoke all of the user's tokens...
User::find($userId)->tokens()->each(function (Token $token) {
    $token->revoke();
    $token->refreshToken?->revoke();
});
```

<a name="purging-tokens"></a>
### Expurgando Tokens

Quando os tokens tiverem sido revogados ou expirados, você pode querer expurgá-los do banco de dados. O comando Artisan `passport:purge` incluído no Passport pode fazer isso por você:

```shell
# Purge revoked and expired tokens, auth codes, and device codes...
php artisan passport:purge

# Only purge tokens expired for more than 6 hours...
php artisan passport:purge --expired --hours=6

# Only purge revoked tokens, auth codes, and device codes...
php artisan passport:purge --revoked

# Only purge expired tokens, auth codes, and device codes...
php artisan passport:purge --expired
```

Você também pode configurar um [job agendado](/docs/{{version}}/scheduling) no arquivo `routes/console.php` da sua aplicação para expurgar automaticamente seus tokens conforme um agendamento:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('passport:purge')->hourly();
```

<a name="code-grant-pkce"></a>
## Grant de Código de Autorização com PKCE

O grant de código de autorização com "Proof Key for Code Exchange" (PKCE) é uma maneira segura de autenticar aplicações de página única ou aplicações móveis para acessar sua API. Esse grant deve ser usado quando você não pode garantir que o segredo do cliente será armazenado de forma confidencial ou para mitigar a ameaça de o código de autorização ser interceptado por um atacante. Uma combinação de um "verificador de código" e um "desafio de código" substitui o segredo do cliente ao trocar o código de autorização por um token de acesso.

<a name="creating-a-auth-pkce-grant-client"></a>
### Criando o Cliente

Antes que sua aplicação possa emitir tokens por meio do grant de código de autorização com PKCE, você precisará criar um cliente com PKCE habilitado. Você pode fazer isso usando o comando Artisan `passport:client` com a opção `--public`:

```shell
php artisan passport:client --public
```

<a name="requesting-auth-pkce-grant-tokens"></a>
### Solicitando Tokens

<a name="code-verifier-code-challenge"></a>
#### Verificador de Código e Desafio de Código

Como esse grant de autorização não fornece um segredo de cliente, os desenvolvedores precisarão gerar uma combinação de um verificador de código e um desafio de código para solicitar um token.

O verificador de código deve ser uma string aleatória entre 43 e 128 caracteres contendo letras, números e caracteres `"-"`, `"."`, `"_"`, `"~"`, conforme definido na [especificação RFC 7636](https://tools.ietf.org/html/rfc7636).

O desafio de código deve ser uma string codificada em Base64 com caracteres seguros para URL e nomes de arquivo. Os caracteres `'='` finais devem ser removidos e não deve haver quebras de linha, espaços em branco ou outros caracteres adicionais.

```php
$encoded = base64_encode(hash('sha256', $codeVerifier, true));

$codeChallenge = strtr(rtrim($encoded, '='), '+/', '-_');
```

<a name="code-grant-pkce-redirecting-for-authorization"></a>
#### Redirecionando para Autorização

Depois que um cliente for criado, você pode usar o ID do cliente, o verificador de código e o desafio de código gerados para solicitar um código de autorização e um token de acesso da sua aplicação. Primeiro, a aplicação consumidora deve fazer uma requisição de redirecionamento para a rota `/oauth/authorize` da sua aplicação:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Str;

Route::get('/redirect', function (Request $request) {
    $request->session()->put('state', $state = Str::random(40));

    $request->session()->put(
        'code_verifier', $codeVerifier = Str::random(128)
    );

    $codeChallenge = strtr(rtrim(
        base64_encode(hash('sha256', $codeVerifier, true))
    , '='), '+/', '-_');

    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'code',
        'scope' => 'user:read orders:create',
        'state' => $state,
        'code_challenge' => $codeChallenge,
        'code_challenge_method' => 'S256',
        // 'prompt' => '', // "none", "consent", or "login"
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

<a name="code-grant-pkce-converting-authorization-codes-to-access-tokens"></a>
#### Convertendo Códigos de Autorização em Tokens de Acesso

Se o usuário aprovar a requisição de autorização, ele será redirecionado de volta para a aplicação consumidora. O consumidor deve comparar o parâmetro `state` com o valor armazenado antes do redirecionamento, como no Grant de Código de Autorização padrão.

Se o parâmetro state corresponder, o consumidor deve enviar uma requisição `POST` para sua aplicação para solicitar um token de acesso. A requisição deve incluir o código de autorização emitido pela sua aplicação quando o usuário aprovou a requisição de autorização, juntamente com o verificador de código gerado originalmente:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;

Route::get('/callback', function (Request $request) {
    $state = $request->session()->pull('state');

    $codeVerifier = $request->session()->pull('code_verifier');

    throw_unless(
        strlen($state) > 0 && $state === $request->state,
        InvalidArgumentException::class
    );

    $response = Http::asForm()->post('https://passport-app.test/oauth/token', [
        'grant_type' => 'authorization_code',
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'code_verifier' => $codeVerifier,
        'code' => $request->code,
    ]);

    return $response->json();
});
```

<a name="device-authorization-grant"></a>
## Grant de Autorização de Dispositivo

O grant de autorização de dispositivo OAuth2 permite que dispositivos sem navegador ou com entrada limitada, como TVs e consoles de videogame, obtenham um token de acesso trocando um "código de dispositivo". Ao usar o fluxo de dispositivo, o cliente de dispositivo instruirá o usuário a usar um dispositivo secundário, como um computador ou um smartphone, e conectar-se ao seu servidor, onde ele inserirá o "código de usuário" fornecido e aprovará ou negará a requisição de acesso.

Para começar, precisamos instruir o Passport sobre como retornar nossas views de "código de usuário" e de "autorização".

Toda a lógica de renderização da view de autorização pode ser personalizada usando os métodos apropriados disponíveis na classe `Laravel\Passport\Passport`. Normalmente, você deve chamar esse método a partir do método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação.

```php
use Inertia\Inertia;
use Laravel\Passport\Passport;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    // Ao fornecer um nome de view
    Passport::deviceUserCodeView('auth.oauth.device.user-code');
    Passport::deviceAuthorizationView('auth.oauth.device.authorize');

    // By providing a closure...
    Passport::deviceUserCodeView(
        fn ($parameters) => Inertia::render('Auth/OAuth/Device/UserCode')
    );

    Passport::deviceAuthorizationView(
        fn ($parameters) => Inertia::render('Auth/OAuth/Device/Authorize', [
            'request' => $parameters['request'],
            'authToken' => $parameters['authToken'],
            'client' => $parameters['client'],
            'user' => $parameters['user'],
            'scopes' => $parameters['scopes'],
        ])
    );

    // ...
}
```

O Passport definirá automaticamente rotas que retornam essas views. Seu template `auth.oauth.device.user-code` deve incluir um formulário que faça uma requisição GET para a rota `passport.device.authorizations.authorize`. A rota `passport.device.authorizations.authorize` espera um parâmetro de consulta `user_code`.

Seu template `auth.oauth.device.authorize` deve incluir um formulário que faça uma requisição POST para a rota `passport.device.authorizations.approve` para aprovar a autorização e um formulário que faça uma requisição DELETE para a rota `passport.device.authorizations.deny` para negar a autorização. As rotas `passport.device.authorizations.approve` e `passport.device.authorizations.deny` esperam os campos `state`, `client_id` e `auth_token`.

<a name="creating-a-device-authorization-grant-client"></a>
### Criando um Cliente de Grant de Autorização de Dispositivo

Antes que sua aplicação possa emitir tokens por meio do grant de autorização de dispositivo, você precisará criar um cliente com o fluxo de dispositivo habilitado. Você pode fazer isso usando o comando Artisan `passport:client` com a opção `--device`. Esse comando criará um cliente first-party com o fluxo de dispositivo habilitado e fornecerá um ID de cliente e um segredo:

```shell
php artisan passport:client --device
```

Além disso, você pode usar o método `createDeviceAuthorizationGrantClient` na classe `ClientRepository` para registrar um cliente de terceiros que pertence ao usuário informado:

```php
use App\Models\User;
use Laravel\Passport\ClientRepository;

$user = User::find($userId);

$client = app(ClientRepository::class)->createDeviceAuthorizationGrantClient(
    user: $user,
    name: 'Example Device',
    confidential: false,
);
```

<a name="requesting-device-authorization-grant-tokens"></a>
### Solicitando Tokens

<a name="device-code"></a>
#### Solicitando um Código de Dispositivo

Depois que um cliente for criado, os desenvolvedores podem usar seu ID de cliente para solicitar um código de dispositivo da sua aplicação. Primeiro, o dispositivo consumidor deve fazer uma requisição `POST` para a rota `/oauth/device/code` da sua aplicação para solicitar um código de dispositivo:

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/device/code', [
    'client_id' => 'your-client-id',
    'scope' => 'user:read orders:create',
]);

return $response->json();
```

Isso retornará uma resposta JSON contendo os atributos `device_code`, `user_code`, `verification_uri`, `interval` e `expires_in`. O atributo `expires_in` contém o número de segundos até o código de dispositivo expirar. O atributo `interval` contém o número de segundos que o dispositivo consumidor deve aguardar entre as requisições ao consultar a rota `/oauth/token` para evitar erros de limitação de taxa:

> [!NOTE]
> Lembre-se: a rota `/oauth/device/code` já é definida pelo Passport. Você não precisa definir essa rota manualmente.

<a name="user-code"></a>
#### Exibindo a URI de Verificação e o Código de Usuário

Depois de obter uma requisição de código de dispositivo, o dispositivo consumidor deve instruir o usuário a usar outro dispositivo e visitar o `verification_uri` fornecido e inserir o `user_code` para aprovar a requisição de autorização.

<a name="polling-token-request"></a>
#### Polling da Requisição de Token

Como o usuário estará usando um dispositivo separado para conceder (ou negar) acesso, o dispositivo consumidor deve consultar a rota `/oauth/token` da sua aplicação para determinar quando o usuário respondeu à requisição. O dispositivo consumidor deve usar o `interval` mínimo de polling fornecido na resposta JSON ao solicitar o código de dispositivo para evitar erros de limitação de taxa:

```php
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Sleep;

$interval = 5;

do {
    Sleep::for($interval)->seconds();

    $response = Http::asForm()->post('https://passport-app.test/oauth/token', [
        'grant_type' => 'urn:ietf:params:oauth:grant-type:device_code',
        'client_id' => 'your-client-id',
        'client_secret' => 'your-client-secret', // Necessário apenas para clientes confidenciais
        'device_code' => 'the-device-code',
    ]);

    if ($response->json('error') === 'slow_down') {
        $interval += 5;
    }
} while (in_array($response->json('error'), ['authorization_pending', 'slow_down']));

return $response->json();
```

Se o usuário tiver aprovado a requisição de autorização, isso retornará uma resposta JSON contendo os atributos `access_token`, `refresh_token` e `expires_in`. O atributo `expires_in` contém o número de segundos até o token de acesso expirar.

<a name="password-grant"></a>
## Grant de Senha

> [!WARNING]
> Não recomendamos mais o uso de tokens de grant de senha. Em vez disso, você deve escolher [um tipo de grant recomendado atualmente pelo OAuth2 Server](https://oauth2.thephpleague.com/authorization-server/which-grant/).

O grant de senha OAuth2 permite que seus outros clientes first-party, como uma aplicação móvel, obtenham um token de acesso usando um endereço de e-mail / nome de usuário e uma senha. Isso permite emitir tokens de acesso com segurança para seus clientes first-party sem exigir que seus usuários passem por todo o fluxo de redirecionamento de código de autorização OAuth2.

Para habilitar o grant de senha, chame o método `enablePasswordGrant` no método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::enablePasswordGrant();
}
```

<a name="creating-a-password-grant-client"></a>
### Criando um Cliente de Grant de Senha

Antes que sua aplicação possa emitir tokens por meio do grant de senha, você precisará criar um cliente de grant de senha. Você pode fazer isso usando o comando Artisan `passport:client` com a opção `--password`.

```shell
php artisan passport:client --password
```

<a name="requesting-password-grant-tokens"></a>
### Solicitando Tokens

Depois de habilitar o grant e criar um cliente de grant de senha, você pode solicitar um token de acesso emitindo uma requisição `POST` para a rota `/oauth/token` com o endereço de e-mail e a senha do usuário. Lembre-se: essa rota já está registrada pelo Passport, portanto não há necessidade de defini-la manualmente. Se a requisição for bem-sucedida, você receberá um `access_token` e um `refresh_token` na resposta JSON do servidor:

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'password',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret', // Necessário apenas para clientes confidenciais
    'username' => 'taylor@laravel.com',
    'password' => 'my-password',
    'scope' => 'user:read orders:create',
]);

return $response->json();
```

> [!NOTE]
> Lembre-se: os tokens de acesso são de longa duração por padrão. No entanto, você pode [configurar a duração máxima do seu token de acesso](#configuration) se necessário.

<a name="requesting-all-scopes"></a>
### Solicitando Todos os Scopes

Ao usar o grant de senha ou o grant de credenciais do cliente, você pode querer autorizar o token para todos os scopes suportados pela sua aplicação. Você pode fazer isso solicitando o scope `*`. Se você solicitar o scope `*`, o método `can` na instância do token sempre retornará `true`. Esse scope só pode ser atribuído a um token emitido usando o grant `password` ou `client_credentials`:

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'password',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret', // Necessário apenas para clientes confidenciais
    'username' => 'taylor@laravel.com',
    'password' => 'my-password',
    'scope' => '*',
]);
```

<a name="customizing-the-user-provider"></a>
### Personalizando o Provider de Usuário

Se sua aplicação usa mais de um [provider de usuário de autenticação](/docs/{{version}}/authentication#introduction), você pode especificar qual provider de usuário o cliente de grant de senha usa fornecendo uma opção `--provider` ao criar o cliente por meio do comando `artisan passport:client --password`. O nome do provider informado deve corresponder a um provider válido definido no arquivo de configuração `config/auth.php` da sua aplicação. Você pode então [proteger sua rota usando middleware](#multiple-authentication-guards) para garantir que apenas usuários do provider especificado pelo guard estejam autorizados.

<a name="customizing-the-username-field"></a>
### Personalizando o Campo de Nome de Usuário

Ao autenticar usando o grant de senha, o Passport usará o atributo `email` do seu model autenticável como o "nome de usuário". No entanto, você pode personalizar esse comportamento definindo um método `findForPassport` no seu model:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Passport\Bridge\Client;
use Laravel\Passport\Contracts\OAuthenticatable;
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable implements OAuthenticatable
{
    use HasApiTokens, Notifiable;

    /**
     * Encontre a instância de usuário para o nome de usuário fornecido
     */
    public function findForPassport(string $username, Client $client): User
    {
        return $this->where('username', $username)->first();
    }
}
```

<a name="customizing-the-password-validation"></a>
### Personalizando a Validação de Senha

Ao autenticar usando o grant de senha, o Passport usará o atributo `password` do seu model para validar a senha informada. Se seu model não tiver um atributo `password` ou se você quiser personalizar a lógica de validação de senha, pode definir um método `validateForPassportPasswordGrant` no seu model:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Support\Facades\Hash;
use Laravel\Passport\Contracts\OAuthenticatable;
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable implements OAuthenticatable
{
    use HasApiTokens, Notifiable;

    /**
     * Validate the password of the user for the Passport password grant.
     */
    public function validateForPassportPasswordGrant(string $password): bool
    {
        return Hash::check($password, $this->password);
    }
}
```

<a name="implicit-grant"></a>
## Grant Implícito

> [!WARNING]
> Não recomendamos mais o uso de tokens de grant implícito. Em vez disso, você deve escolher [um tipo de grant recomendado atualmente pelo OAuth2 Server](https://oauth2.thephpleague.com/authorization-server/which-grant/).

O grant implícito é semelhante ao grant de código de autorização; no entanto, o token é retornado ao cliente sem trocar um código de autorização. Esse grant é mais comumente usado para aplicações JavaScript ou móveis onde as credenciais do cliente não podem ser armazenadas com segurança. Para habilitar o grant, chame o método `enableImplicitGrant` no método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::enableImplicitGrant();
}
```

Antes que sua aplicação possa emitir tokens por meio do grant implícito, você precisará criar um cliente de grant implícito. Você pode fazer isso usando o comando Artisan `passport:client` com a opção `--implicit`.

```shell
php artisan passport:client --implicit
```

Depois que o grant tiver sido habilitado e um cliente implícito tiver sido criado, os desenvolvedores podem usar seu ID de cliente para solicitar um token de acesso da sua aplicação. A aplicação consumidora deve fazer uma requisição de redirecionamento para a rota `/oauth/authorize` da sua aplicação, da seguinte forma:

```php
use Illuminate\Http\Request;

Route::get('/redirect', function (Request $request) {
    $request->session()->put('state', $state = Str::random(40));

    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'token',
        'scope' => 'user:read orders:create',
        'state' => $state,
        // 'prompt' => '', // "none", "consent", or "login"
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

> [!NOTE]
> Lembre-se: a rota `/oauth/authorize` já é definida pelo Passport. Você não precisa definir essa rota manualmente.

<a name="client-credentials-grant"></a>
## Grant de Credenciais do Cliente

O grant de credenciais do cliente é adequado para autenticação máquina a máquina. Por exemplo, você pode usar esse grant em um job agendado que está executando tarefas de manutenção em uma API.

Antes que sua aplicação possa emitir tokens por meio do grant de credenciais do cliente, você precisará criar um cliente de grant de credenciais do cliente. Você pode fazer isso usando a opção `--client` do comando Artisan `passport:client`:

```shell
php artisan passport:client --client
```

Em seguida, atribua o middleware `Laravel\Passport\Http\Middleware\EnsureClientIsResourceOwner` a uma rota:

```php
use Laravel\Passport\Http\Middleware\EnsureClientIsResourceOwner;

Route::get('/orders', function (Request $request) {
    // Access token is valid and the client is resource owner...
})->middleware(EnsureClientIsResourceOwner::class);
```

Para restringir o acesso à rota a scopes específicos, você pode fornecer uma lista dos scopes necessários ao método `using`:

```php
Route::get('/orders', function (Request $request) {
    // Access token is valid, the client is resource owner, and has both "servers:read" and "servers:create" scopes...
})->middleware(EnsureClientIsResourceOwner::using('servers:read', 'servers:create'));
```

> [!WARNING]
> O [servidor OAuth2 subjacente](https://oauth2.thephpleague.com/database-setup/#:~:text=Please%20note%20that,the%20bearer%20token.) define a claim `sub` do token como o identificador do cliente para tokens de credenciais do cliente. Por padrão, o Passport usa UUIDs para clientes, então isso não pode colidir com a chave primária do tipo inteiro de um usuário. No entanto, se você tiver definido `Passport::$clientUuids` como `false`, um token de credenciais do cliente pode resolver inadvertidamente um usuário cujo ID corresponde ao ID do cliente. Nesses casos, usar esse middleware não pode garantir que o token de entrada seja um token de credenciais do cliente.

<a name="retrieving-tokens"></a>
### Obtendo Tokens

Para obter um token usando esse tipo de grant, faça uma requisição para o endpoint `oauth/token`:

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'client_credentials',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret',
    'scope' => 'servers:read servers:create',
]);

return $response->json()['access_token'];
```

<a name="personal-access-tokens"></a>
## Tokens de Acesso Pessoal

Às vezes, seus usuários podem querer emitir tokens de acesso para si mesmos sem passar pelo fluxo típico de redirecionamento de código de autorização. Permitir que os usuários emitam tokens para si mesmos por meio da interface da sua aplicação pode ser útil para que os usuários experimentem sua API ou pode servir como uma abordagem mais simples para emitir tokens de acesso em geral.

> [!NOTE]
> Se sua aplicação estiver usando o Passport principalmente para emitir tokens de acesso pessoais, considere usar o [Laravel Sanctum](/docs/{{version}}/sanctum), a biblioteca first-party leve do Laravel para emitir tokens de acesso de API.

<a name="creating-a-personal-access-client"></a>
### Criando um Cliente de Acesso Pessoal

Antes que sua aplicação possa emitir tokens de acesso pessoais, você precisará criar um cliente de acesso pessoal. Você pode fazer isso executando o comando Artisan `passport:client` com a opção `--personal`. Se você já executou o comando `passport:install`, não precisa executar este comando:

```shell
php artisan passport:client --personal
```

<a name="customizing-the-user-provider-for-pat"></a>
### Personalizando o Provider de Usuário

Se sua aplicação usa mais de um [provider de usuário de autenticação](/docs/{{version}}/authentication#introduction), você pode especificar qual provider de usuário o cliente de grant de acesso pessoal usa fornecendo uma opção `--provider` ao criar o cliente por meio do comando `artisan passport:client --personal`. O nome do provider informado deve corresponder a um provider válido definido no arquivo de configuração `config/auth.php` da sua aplicação. Você pode então [proteger sua rota usando middleware](#multiple-authentication-guards) para garantir que apenas usuários do provider especificado pelo guard estejam autorizados.

<a name="managing-personal-access-tokens"></a>
### Gerenciando Tokens de Acesso Pessoal

Depois de criar um cliente de acesso pessoal, você pode emitir tokens para um determinado usuário usando o método `createToken` na instância do model `App\Models\User`. O método `createToken` aceita o nome do token como primeiro argumento e um array opcional de [scopes](#token-scopes) como segundo argumento:

```php
use App\Models\User;
use Illuminate\Support\Facades\Date;
use Laravel\Passport\Token;

$user = User::find($userId);

// Creating a token without scopes...
$token = $user->createToken('My Token')->accessToken;

// Creating a token with scopes...
$token = $user->createToken('My Token', ['user:read', 'orders:create'])->accessToken;

// Creating a token with all scopes...
$token = $user->createToken('My Token', ['*'])->accessToken;

// Recuperando todos os tokens de acesso pessoal válidos que pertencem ao usuário
$tokens = $user->tokens()
    ->with('client')
    ->where('revoked', false)
    ->where('expires_at', '>', Date::now())
    ->get()
    ->filter(fn (Token $token) => $token->client->hasGrantType('personal_access'));
```

<a name="protecting-routes"></a>
## Protegendo Rotas

<a name="via-middleware"></a>
### Via Middleware

O Passport inclui um [guard de autenticação](/docs/{{version}}/authentication#adding-custom-guards) que validará tokens de acesso em requisições de entrada. Depois de configurar o guard `api` para usar o driver `passport`, você só precisa especificar o middleware `auth:api` em qualquer rota que deva exigir um token de acesso válido:

```php
Route::get('/user', function () {
    // Only API authenticated users may access this route...
})->middleware('auth:api');
```

> [!WARNING]
> Se você estiver usando o [grant de credenciais do cliente](#client-credentials-grant), deve usar [o middleware `Laravel\Passport\Http\Middleware\EnsureClientIsResourceOwner`](#client-credentials-grant) para proteger suas rotas em vez do middleware `auth:api`.

<a name="multiple-authentication-guards"></a>
#### Vários Guards de Autenticação

Se sua aplicação autentica diferentes tipos de usuários que talvez usem models Eloquent totalmente diferentes, você provavelmente precisará definir uma configuração de guard para cada tipo de provider de usuário na sua aplicação. Isso permite proteger requisições destinadas a providers de usuário específicos. Por exemplo, dada a seguinte configuração de guard no arquivo de configuração `config/auth.php`:

```php
'guards' => [
    'api' => [
        'driver' => 'passport',
        'provider' => 'users',
    ],

    'api-customers' => [
        'driver' => 'passport',
        'provider' => 'customers',
    ],
],
```

A rota a seguir utilizará o guard `api-customers`, que usa o provider de usuário `customers`, para autenticar requisições de entrada:

```php
Route::get('/customer', function () {
    // ...
})->middleware('auth:api-customers');
```

> [!NOTE]
> Para mais informações sobre o uso de vários providers de usuário com o Passport, consulte a [documentação de tokens de acesso pessoais](#customizing-the-user-provider-for-pat) e a [documentação do grant de senha](#customizing-the-user-provider).

<a name="passing-the-access-token"></a>
### Passando o Token de Acesso

Ao chamar rotas protegidas pelo Passport, os consumidores da API da sua aplicação devem especificar seu token de acesso como um token `Bearer` no cabeçalho `Authorization` da sua requisição. Por exemplo, ao usar a Facade `Http`:

```php
use Illuminate\Support\Facades\Http;

$response = Http::withHeaders([
    'Accept' => 'application/json',
    'Authorization' => "Bearer $accessToken",
])->get('https://passport-app.test/api/user');

return $response->json();
```

<a name="token-scopes"></a>
## Scopes do Token

Scopes permitem que seus clientes de API solicitem um conjunto específico de permissões ao pedir autorização para acessar uma conta. Por exemplo, se você está construindo uma aplicação de comércio eletrônico, nem todos os consumidores da API precisarão da capacidade de fazer pedidos. Em vez disso, você pode permitir que os consumidores solicitem apenas autorização para acessar os status de envio de pedidos. Em outras palavras, scopes permitem que os usuários da sua aplicação limitem as ações que uma aplicação de terceiros pode executar em seu nome.

<a name="defining-scopes"></a>
### Definindo Scopes

Você pode definir os scopes da sua API usando o método `Passport::tokensCan` no método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação. O método `tokensCan` aceita um array de nomes de scopes e descrições de scopes. A descrição do scope pode ser qualquer coisa que você desejar e será exibida aos usuários na tela de aprovação da autorização:

```php
/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Passport::tokensCan([
        'user:read' => 'Retrieve the user info',
        'orders:create' => 'Place orders',
        'orders:read:status' => 'Check order status',
    ]);
}
```

<a name="default-scope"></a>
### Scope Padrão

Se um cliente não solicitar nenhum scope específico, você pode configurar seu servidor Passport para anexar scopes padrão ao token usando o método `defaultScopes`. Normalmente, você deve chamar esse método a partir do método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
use Laravel\Passport\Passport;

Passport::tokensCan([
    'user:read' => 'Retrieve the user info',
    'orders:create' => 'Place orders',
    'orders:read:status' => 'Check order status',
]);

Passport::defaultScopes([
    'user:read',
    'orders:create',
]);
```

<a name="assigning-scopes-to-tokens"></a>
### Atribuindo Scopes aos Tokens

<a name="when-requesting-authorization-codes"></a>
#### Ao Solicitar Códigos de Autorização

Ao solicitar um token de acesso usando o grant de código de autorização, os consumidores devem especificar seus scopes desejados como o parâmetro de query string `scope`. O parâmetro `scope` deve ser uma lista de scopes delimitada por espaços:

```php
Route::get('/redirect', function () {
    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'code',
        'scope' => 'user:read orders:create',
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

<a name="when-issuing-personal-access-tokens"></a>
#### Ao Emitir Tokens de Acesso Pessoais

Se você estiver emitindo tokens de acesso pessoais usando o método `createToken` do model `App\Models\User`, pode passar o array de scopes desejados como o segundo argumento do método:

```php
$token = $user->createToken('My Token', ['orders:create'])->accessToken;
```

<a name="checking-scopes"></a>
### Verificando Scopes

O Passport inclui dois middlewares que podem ser usados para verificar se uma requisição de entrada está autenticada com um token ao qual foi concedido um determinado scope.

<a name="check-for-all-scopes"></a>
#### Verificando Todos os Scopes

O middleware `Laravel\Passport\Http\Middleware\CheckToken` pode ser atribuído a uma rota para verificar se o token de acesso da requisição de entrada tem todos os scopes listados:

```php
use Laravel\Passport\Http\Middleware\CheckToken;

Route::get('/orders', function () {
    // Access token has both "orders:read" and "orders:create" scopes...
})->middleware(['auth:api', CheckToken::using('orders:read', 'orders:create')]);
```

<a name="check-for-any-scopes"></a>
#### Verificando Qualquer Scope

O middleware `Laravel\Passport\Http\Middleware\CheckTokenForAnyScope` pode ser atribuído a uma rota para verificar se o token de acesso da requisição de entrada tem *pelo menos um* dos scopes listados:

```php
use Laravel\Passport\Http\Middleware\CheckTokenForAnyScope;

Route::get('/orders', function () {
    // Access token has either "orders:read" or "orders:create" scope...
})->middleware(['auth:api', CheckTokenForAnyScope::using('orders:read', 'orders:create')]);
```

<a name="scope-attributes"></a>
#### Atributos de Scope

Se sua aplicação usa [atributos de middleware de controladores](/docs/{{version}}/controllers#middleware-attributes), você pode usar o atributo `Laravel\Passport\Attributes\AuthorizeToken` como um atalho conveniente para o middleware de scope do Passport:

```php
<?php

namespace App\Http\Controllers;

use Laravel\Passport\Attributes\AuthorizeToken;

#[AuthorizeToken('orders:read')]
#[AuthorizeToken('orders:create', only: ['store'])]
class OrderController
{
    #[AuthorizeToken(['orders:read', 'orders:create'], anyScope: true)]
    public function index()
    {
        // Access token has either "orders:read" or "orders:create" scope...
    }

    public function store()
    {
        // Access token has both "orders:read" and "orders:create" scopes...
    }
}
```

Por padrão, o atributo `AuthorizeToken` exige todos os scopes informados. Se você passar `anyScope: true`, a requisição será autorizada quando o token tiver pelo menos um dos scopes informados.

<a name="checking-scopes-on-a-token-instance"></a>
#### Verificando Scopes em uma Instância de Token

Depois que uma requisição autenticada com token de acesso entrar na sua aplicação, você ainda pode verificar se o token tem um determinado scope usando o método `tokenCan` na instância autenticada de `App\Models\User`:

```php
use Illuminate\Http\Request;

Route::get('/orders', function (Request $request) {
    if ($request->user()->tokenCan('orders:create')) {
        // ...
    }
});
```

<a name="additional-scope-methods"></a>
#### Métodos Adicionais de Scope

O método `scopeIds` retornará um array de todos os IDs / nomes definidos:

```php
use Laravel\Passport\Passport;

Passport::scopeIds();
```

O método `scopes` retornará um array de todos os scopes definidos como instâncias de `Laravel\Passport\Scope`:

```php
Passport::scopes();
```

O método `scopesFor` retornará um array de instâncias de `Laravel\Passport\Scope` correspondentes aos IDs / nomes informados:

```php
Passport::scopesFor(['user:read', 'orders:create']);
```

Você pode determinar se um determinado scope foi definido usando o método `hasScope`:

```php
Passport::hasScope('orders:create');
```

<a name="spa-authentication"></a>
## Autenticação de SPA

Ao construir uma API, pode ser extremamente útil poder consumir sua própria API a partir da sua aplicação JavaScript. Essa abordagem para o desenvolvimento de API permite que sua própria aplicação consuma a mesma API que você está compartilhando com o mundo. A mesma API pode ser consumida pela sua aplicação web, por aplicações móveis, por aplicações de terceiros e por quaisquer SDKs que você possa publicar em vários gerenciadores de pacotes.

Normalmente, se você quiser consumir sua API a partir da sua aplicação JavaScript, precisaria enviar manualmente um token de acesso para a aplicação e passá-lo com cada requisição para sua aplicação. No entanto, o Passport inclui um middleware que pode lidar com isso para você. Tudo o que você precisa fazer é anexar o middleware `CreateFreshApiToken` ao grupo de middleware `web` no arquivo `bootstrap/app.php` da sua aplicação:

```php
use Laravel\Passport\Http\Middleware\CreateFreshApiToken;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->web(append: [
        CreateFreshApiToken::class,
    ]);
})
```

> [!WARNING]
> Você deve garantir que o middleware `CreateFreshApiToken` seja o último middleware listado na sua pilha de middleware.

Este middleware anexará um cookie `laravel_token` às respostas enviadas. Este cookie contém um JWT criptografado que o Passport usará para autenticar requisições de API da sua aplicação JavaScript. O JWT tem uma duração igual ao valor de configuração `session.lifetime`. Agora, como o navegador enviará automaticamente o cookie com todas as requisições subsequentes, você pode fazer requisições para a API da sua aplicação sem passar explicitamente um token de acesso:

```js
axios.get('/api/user')
    .then(response => {
        console.log(response.data);
    });
```

<a name="customizing-the-cookie-name"></a>
#### Personalizando o Nome do Cookie

Se necessário, você pode personalizar o nome do cookie `laravel_token` usando o método `Passport::cookie`. Normalmente, esse método deve ser chamado a partir do método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Passport::cookie('custom_name');
}
```

<a name="csrf-protection"></a>
#### Proteção CSRF

Ao usar esse método de autenticação, você precisará garantir que um cabeçalho de token CSRF válido esteja incluído nas suas requisições. A estrutura JavaScript padrão do Laravel incluída na aplicação esqueleto e em todos os kits iniciais inclui uma instância de [Axios](https://github.com/axios/axios), que usará automaticamente o valor criptografado do cookie `XSRF-TOKEN` para enviar um cabeçalho `X-XSRF-TOKEN` em requisições da mesma origem.

> [!NOTE]
> Se você optar por enviar o cabeçalho `X-CSRF-TOKEN` em vez de `X-XSRF-TOKEN`, precisará usar o token não criptografado fornecido por `csrf_token()`.

<a name="events"></a>
## Eventos

O Passport gera eventos ao emitir tokens de acesso e refresh tokens. Você pode [ouvir esses eventos](/docs/{{version}}/events) para expurgar ou revogar outros tokens de acesso no seu banco de dados:

<div class="overflow-auto">

| Nome do Evento                                    |
| --------------------------------------------- |
| `Laravel\Passport\Events\AccessTokenCreated`  |
| `Laravel\Passport\Events\AccessTokenRevoked`  |
| `Laravel\Passport\Events\RefreshTokenCreated` |

</div>

<a name="testing"></a>
## Testes

O método `actingAs` do Passport pode ser usado para especificar o usuário atualmente autenticado, bem como seus scopes. O primeiro argumento informado ao método `actingAs` é a instância do usuário e o segundo é um array de scopes que devem ser concedidos ao token do usuário:

```php tab=Pest
use App\Models\User;
use Laravel\Passport\Passport;

test('orders can be created', function () {
    Passport::actingAs(
        User::factory()->create(),
        ['orders:create']
    );

    $response = $this->post('/api/orders');

    $response->assertStatus(201);
});
```

```php tab=PHPUnit
use App\Models\User;
use Laravel\Passport\Passport;

public function test_orders_can_be_created(): void
{
    Passport::actingAs(
        User::factory()->create(),
        ['orders:create']
    );

    $response = $this->post('/api/orders');

    $response->assertStatus(201);
}
```

O método `actingAsClient` do Passport pode ser usado para especificar o cliente atualmente autenticado, bem como seus scopes. O primeiro argumento informado ao método `actingAsClient` é a instância do cliente e o segundo é um array de scopes que devem ser concedidos ao token do cliente:

```php tab=Pest
use Laravel\Passport\Client;
use Laravel\Passport\Passport;

test('servers can be retrieved', function () {
    Passport::actingAsClient(
        Client::factory()->create(),
        ['servers:read']
    );

    $response = $this->get('/api/servers');

    $response->assertStatus(200);
});
```

```php tab=PHPUnit
use Laravel\Passport\Client;
use Laravel\Passport\Passport;

public function test_servers_can_be_retrieved(): void
{
    Passport::actingAsClient(
        Client::factory()->create(),
        ['servers:read']
    );

    $response = $this->get('/api/servers');

    $response->assertStatus(200);
}
```
