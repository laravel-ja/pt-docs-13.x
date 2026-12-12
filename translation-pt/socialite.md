# Laravel Socialite

- [Introdução](#introduction)
- [Instalação](#installation)
- [Atualizando o Socialite](#upgrading-socialite)
- [Configuração](#configuration)
- [Autenticação](#authentication)
    - [Roteamento](#routing)
    - [Autenticação e Armazenamento](#authentication-and-storage)
    - [Scopes de Acesso](#access-scopes)
    - [Scopes do Bot do Slack](#slack-bot-scopes)
    - [Parâmetros Opcionais](#optional-parameters)
- [Obtendo os Detalhes do Usuário](#retrieving-user-details)
- [Testes](#testing)

<a name="introduction"></a>
## Introdução

Além da autenticação típica baseada em formulários, o Laravel também oferece uma maneira simples e conveniente de se autenticar com providers OAuth usando o [Laravel Socialite](https://github.com/laravel/socialite). Atualmente, o Socialite oferece suporte à autenticação por meio do Facebook, X, LinkedIn, Google, GitHub, GitLab, Bitbucket e Slack.

> [!NOTE]
> Adaptadores para outras plataformas estão disponíveis por meio do site [Socialite Providers](https://socialiteproviders.com/), mantido pela comunidade.

<a name="installation"></a>
## Instalação

Para começar a usar o Socialite, use o gerenciador de pacotes Composer para adicionar o pacote às dependências do seu projeto:

```shell
composer require laravel/socialite
```

<a name="upgrading-socialite"></a>
## Atualizando o Socialite

Ao atualizar para uma nova versão principal do Socialite, é importante que você revise cuidadosamente [o guia de atualização](https://github.com/laravel/socialite/blob/master/UPGRADE.md).

<a name="configuration"></a>
## Configuração

Antes de usar o Socialite, você precisará adicionar credenciais para os providers OAuth que sua aplicação utiliza. Normalmente, essas credenciais podem ser obtidas criando um "aplicativo de desenvolvedor" no painel do serviço com o qual você se autenticará.

Essas credenciais devem ser colocadas no arquivo de configuração `config/services.php` da sua aplicação e devem usar a chave `facebook`, `x`, `linkedin-openid`, `google`, `github`, `gitlab`, `bitbucket`, `slack` ou `slack-openid`, dependendo dos providers que sua aplicação requer:

```php
'github' => [
    'client_id' => env('GITHUB_CLIENT_ID'),
    'client_secret' => env('GITHUB_CLIENT_SECRET'),
    'redirect' => 'http://example.com/callback-url',
],
```

> [!NOTE]
> Se a opção `redirect` contiver um caminho relativo, ela será resolvida automaticamente para uma URL completa.

<a name="authentication"></a>
## Autenticação

<a name="routing"></a>
### Roteamento

Para autenticar usuários usando um provider OAuth, você precisará de duas rotas: uma para redirecionar o usuário para o provider OAuth e outra para receber o callback do provider após a autenticação. As rotas de exemplo abaixo demonstram a implementação de ambas as rotas:

```php
use Laravel\Socialite\Socialite;

Route::get('/auth/redirect', function () {
    return Socialite::driver('github')->redirect();
});

Route::get('/auth/callback', function () {
    $user = Socialite::driver('github')->user();

    // $user->token
});
```

O método `redirect`, fornecido pela facade `Socialite`, cuida de redirecionar o usuário para o provider OAuth, enquanto o método `user` examinará a requisição de entrada e recuperará as informações do usuário do provider depois que ele aprovar a requisição de autenticação.

<a name="authentication-and-storage"></a>
### Autenticação e Armazenamento

Depois que o usuário for recuperado do provider OAuth, você poderá determinar se o usuário existe no banco de dados da sua aplicação e [autenticar o usuário](/docs/{{version}}/authentication#authenticate-a-user-instance). Se o usuário não existir no banco de dados da sua aplicação, você geralmente criará um novo registro no seu banco de dados para representar o usuário:

```php
use App\Models\User;
use Illuminate\Support\Facades\Auth;
use Laravel\Socialite\Socialite;

Route::get('/auth/callback', function () {
    $githubUser = Socialite::driver('github')->user();

    $user = User::updateOrCreate([
        'github_id' => $githubUser->id,
    ], [
        'name' => $githubUser->name,
        'email' => $githubUser->email,
        'github_token' => $githubUser->token,
        'github_refresh_token' => $githubUser->refreshToken,
    ]);

    Auth::login($user);

    return redirect('/dashboard');
});
```

> [!NOTE]
> Para mais informações sobre quais informações do usuário estão disponíveis em providers OAuth específicos, consulte a documentação sobre [como obter os detalhes do usuário](#retrieving-user-details).

<a name="access-scopes"></a>
### Scopes de Acesso

Antes de redirecionar o usuário, você poderá usar o método `scopes` para especificar os "scopes" que devem ser incluídos na requisição de autenticação. Esse método mesclará todos os scopes especificados anteriormente com os scopes que você especificar:

```php
use Laravel\Socialite\Socialite;

return Socialite::driver('github')
    ->scopes(['read:user', 'public_repo'])
    ->redirect();
```

Você pode sobrescrever todos os scopes existentes na requisição de autenticação usando o método `setScopes`:

```php
return Socialite::driver('github')
    ->setScopes(['read:user', 'public_repo'])
    ->redirect();
```

<a name="slack-bot-scopes"></a>
### Scopes do Bot do Slack

A API do Slack fornece [diferentes tipos de tokens de acesso](https://api.slack.com/authentication/token-types), cada um com seu próprio conjunto de [scopes de permissão](https://api.slack.com/scopes). O Socialite é compatível com ambos os seguintes tipos de tokens de acesso do Slack:

<div class="content-list" markdown="1">

- Bot (prefixado com `xoxb-`)
- User (prefixado com `xoxp-`)

</div>

Por padrão, o driver `slack` gerará um token `user`, e a invocação do método `user` do driver retornará os detalhes do usuário.

Os tokens de bot são úteis principalmente se sua aplicação enviará notificações para workspaces do Slack externos pertencentes aos usuários da sua aplicação. Para gerar um token de bot, invoque o método `asBotUser` antes de redirecionar o usuário para o Slack para autenticação:

```php
return Socialite::driver('slack')
    ->asBotUser()
    ->setScopes(['chat:write', 'chat:write.public', 'chat:write.customize'])
    ->redirect();
```

Além disso, você deve invocar o método `asBotUser` antes de invocar o método `user` depois que o Slack redirecionar o usuário de volta para sua aplicação após a autenticação:

```php
$user = Socialite::driver('slack')->asBotUser()->user();
```

Ao gerar um token de bot, o método `user` ainda retornará uma instância de `Laravel\Socialite\Two\User`; no entanto, somente a propriedade `token` será hidratada. Esse token pode ser armazenado para [enviar notificações para os workspaces do Slack do usuário autenticado](/docs/{{version}}/notifications#notifying-external-slack-workspaces).

<a name="optional-parameters"></a>
### Parâmetros Opcionais

Vários providers OAuth oferecem suporte a outros parâmetros opcionais na requisição de redirecionamento. Para incluir qualquer parâmetro opcional na requisição, chame o método `with` com um array associativo:

```php
use Laravel\Socialite\Socialite;

return Socialite::driver('google')
    ->with(['hd' => 'example.com'])
    ->redirect();
```

> [!WARNING]
> Ao usar o método `with`, tenha cuidado para não passar nenhuma palavra-chave reservada, como `state` ou `response_type`.

<a name="retrieving-user-details"></a>
## Obtendo os Detalhes do Usuário

Depois que o usuário for redirecionado de volta para a rota de callback de autenticação da sua aplicação, você poderá recuperar os detalhes do usuário usando o método `user` do Socialite. O objeto de usuário retornado pelo método `user` fornece várias propriedades e métodos que você poderá usar para armazenar informações sobre o usuário no seu próprio banco de dados.

Propriedades e métodos diferentes podem estar disponíveis neste objeto dependendo de se o provider OAuth com o qual você está se autenticando oferece suporte ao OAuth 1.0 ou ao OAuth 2.0:

```php
use Laravel\Socialite\Socialite;

Route::get('/auth/callback', function () {
    $user = Socialite::driver('github')->user();

    // OAuth 2.0 providers...
    $token = $user->token;
    $refreshToken = $user->refreshToken;
    $expiresIn = $user->expiresIn;

    // OAuth 1.0 providers...
    $token = $user->token;
    $tokenSecret = $user->tokenSecret;

    // All providers...
    $user->getId();
    $user->getNickname();
    $user->getName();
    $user->getEmail();
    $user->getAvatar();
});
```

<a name="retrieving-user-details-from-a-token-oauth2"></a>
#### Obtendo os Detalhes do Usuário a partir de um Token

Se você já tiver um token de acesso válido para um usuário, poderá recuperar os detalhes desse usuário usando o método `userFromToken` do Socialite:

```php
use Laravel\Socialite\Socialite;

$user = Socialite::driver('github')->userFromToken($token);
```

Se você estiver usando o Facebook Limited Login por meio de um aplicativo iOS, o Facebook retornará um token OIDC em vez de um token de acesso. Para recuperar os detalhes do usuário a partir do token OIDC, forneça o nonce usado para iniciar o login ao método `userFromToken`:

```php
$user = Socialite::driver('facebook')->userFromToken($token, $nonce);
```

<a name="stateless-authentication"></a>
#### Autenticação sem Estado

O método `stateless` pode ser usado para desativar a verificação do estado da sessão. Isso é útil ao adicionar autenticação social a uma API sem estado que não utiliza sessões baseadas em cookies:

```php
use Laravel\Socialite\Socialite;

return Socialite::driver('google')->stateless()->user();
```

<a name="testing"></a>
## Testes

O Laravel Socialite fornece uma maneira conveniente de testar fluxos de autenticação OAuth sem fazer requisições reais aos providers OAuth. O método `fake` permite que você simule o comportamento do provider OAuth e defina os dados do usuário que devem ser retornados.

<a name="faking-the-redirect"></a>
#### Simulando o Redirecionamento

Para testar se sua aplicação redireciona corretamente os usuários para um provider OAuth, você poderá invocar o método `fake` antes de fazer uma requisição para sua rota de redirecionamento. Isso fará com que o Socialite retorne um redirecionamento para uma URL de autorização falsa em vez de redirecionar para o provider OAuth real:

```php
use Laravel\Socialite\Socialite;

test('user is redirected to github', function () {
    Socialite::fake('github');

    $response = $this->get('/auth/github/redirect');

    $response->assertRedirect();
});
```

<a name="faking-the-callback"></a>
#### Simulando o Callback

Para testar a rota de callback da sua aplicação, você poderá invocar o método `fake` e fornecer uma instância de `User` que deverá ser retornada quando sua aplicação solicitar os detalhes do usuário ao provider. A instância de `User` pode ser criada usando o método `fake`:

```php
use Laravel\Socialite\Socialite;
use Laravel\Socialite\Two\User;

test('user can login with github', function () {
    Socialite::fake('github', User::fake([
        'id' => 'github-123',
        'name' => 'Jason Beggs',
        'email' => 'jason@example.com',
    ]));

    $response = $this->get('/auth/github/callback');

    $response->assertRedirect('/dashboard');

    $this->assertDatabaseHas('users', [
        'name' => 'Jason Beggs',
        'email' => 'jason@example.com',
        'github_id' => 'github-123',
    ]);
});
```

Por padrão, a instância de `User` incluirá valores fictícios de token OAuth. Se necessário, você poderá substituir esses valores passando atributos adicionais para o método `fake`:

```php
$fakeUser = User::fake([
    'id' => 'github-123',
    'name' => 'Jason Beggs',
    'email' => 'jason@example.com',
    'token' => 'fake-token',
    'refreshToken' => 'fake-refresh-token',
    'expiresIn' => 3600,
    'approvedScopes' => ['read', 'write'],
]);
```

Os usuários do OAuth 1 podem ser simulados usando a classe `Laravel\Socialite\One\User`.
