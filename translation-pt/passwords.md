# Redefinição de Senhas

- [Introdução](#introduction)
    - [Configuração](#configuration)
    - [Pré-requisitos do Driver](#driver-prerequisites)
    - [Preparação do Modelo](#model-preparation)
    - [Configuração de Hosts Confiáveis](#configuring-trusted-hosts)
- [Roteamento](#routing)
    - [Solicitação do Link de Redefinição de Senha](#requesting-the-password-reset-link)
    - [Redefinição da Senha](#resetting-the-password)
- [Exclusão de Tokens Expirados](#deleting-expired-tokens)
- [Personalização](#password-customization)

<a name="introduction"></a>
## Introdução

A maioria das aplicações web oferece uma maneira de os usuários redefinirem suas senhas esquecidas. Em vez de obrigar você a reimplementar isso manualmente para cada aplicação que cria, o Laravel oferece serviços convenientes para enviar links de redefinição de senha e redefinir senhas com segurança.

> [!NOTE]
> Quer começar rápido? Instale um [kit inicial de aplicação](/docs/{{version}}/starter-kits) em uma nova aplicação Laravel. Os kits iniciais do Laravel cuidarão de criar toda a estrutura do seu sistema de autenticação, incluindo a redefinição de senhas esquecidas.

<a name="configuration"></a>
### Configuração

O arquivo de configuração de redefinição de senha da sua aplicação está armazenado em `config/auth.php`. Certifique-se de revisar as opções disponíveis neste arquivo. Por padrão, o Laravel está configurado para usar o driver de redefinição de senha `database`.

A opção de configuração `driver` de redefinição de senha define onde os dados de redefinição de senha serão armazenados. O Laravel inclui dois drivers:

<div class="content-list" markdown="1">

- `database` - os dados de redefinição de senha são armazenados em um banco de dados relacional.
- `cache` - os dados de redefinição de senha são armazenados em um dos seus stores de cache.

</div>

<a name="driver-prerequisites"></a>
### Pré-requisitos do Driver

<a name="database"></a>
#### Banco de Dados

Ao usar o driver `database` padrão, uma tabela deve ser criada para armazenar os tokens de redefinição de senha da sua aplicação. Normalmente, isso está incluído na migração padrão do banco de dados do Laravel `0001_01_01_000000_create_users_table.php`.

<a name="cache"></a>
#### Cache

Há também um driver de cache disponível para lidar com redefinições de senha, que não requer uma tabela dedicada no banco de dados. As entradas são indexadas por um hash SHA-256 do endereço de e-mail do usuário:

```php
'passwords' => [
    'users' => [
        'driver' => 'cache',
        'provider' => 'users',
        'store' => 'passwords', // Optional...
        'expire' => 60,
        'throttle' => 60,
    ],
],
```

Para evitar que uma chamada para `artisan cache:clear` apague seus dados de redefinição de senha, você pode opcionalmente especificar um store de cache separado com a chave de configuração `store`. O valor deve corresponder a um store configurado no arquivo de configuração `config/cache.php`.

<a name="model-preparation"></a>
### Preparação do Modelo

Antes de usar os recursos de redefinição de senha do Laravel, o modelo `App\Models\User` da sua aplicação deve usar a trait `Illuminate\Notifications\Notifiable`. Normalmente, essa trait já está incluída no modelo `App\Models\User` padrão criado com novas aplicações Laravel.

Em seguida, verifique se o seu modelo `App\Models\User` implementa o contrato `Illuminate\Contracts\Auth\CanResetPassword`. O modelo `App\Models\User` incluído no framework já implementa essa interface e usa a trait `Illuminate\Auth\Passwords\CanResetPassword` para incluir os métodos necessários para implementar a interface.

<a name="configuring-trusted-hosts"></a>
### Configuração de Hosts Confiáveis

Por padrão, o Laravel responderá a todas as requisições que receber, independentemente do conteúdo do cabeçalho `Host` da requisição HTTP. Além disso, o valor do cabeçalho `Host` será usado ao gerar URLs absolutas para a sua aplicação durante uma requisição web.

Normalmente, você deve configurar seu servidor web, como Nginx ou Apache, para enviar apenas requisições à sua aplicação que correspondam a um determinado nome de host. No entanto, se você não puder personalizar seu servidor web diretamente e precisar instruir o Laravel a responder apenas a determinados nomes de host, poderá fazê-lo usando o método de middleware `trustHosts` no arquivo `bootstrap/app.php` da sua aplicação. Isso é especialmente importante quando sua aplicação oferece funcionalidade de redefinição de senha.

Para saber mais sobre esse método de middleware, consulte a [documentação do middleware TrustHosts](/docs/{{version}}/requests#configuring-trusted-hosts).

<a name="routing"></a>
## Roteamento

Para implementar corretamente o suporte para permitir que os usuários redefinam suas senhas, precisaremos definir várias rotas. Primeiro, precisaremos de um par de rotas para tratar da solicitação de um link de redefinição de senha pelo usuário via seu endereço de e-mail. Segundo, precisaremos de um par de rotas para tratar da redefinição efetiva da senha, depois que o usuário visitar o link de redefinição de senha enviado por e-mail e concluir o formulário de redefinição de senha.

<a name="requesting-the-password-reset-link"></a>
### Solicitação do Link de Redefinição de Senha

<a name="the-password-reset-link-request-form"></a>
#### O Formulário de Solicitação do Link de Redefinição de Senha

Primeiro, definiremos as rotas necessárias para solicitar links de redefinição de senha. Para começar, definiremos uma rota que retorna uma view com o formulário de solicitação do link de redefinição de senha:

```php
Route::get('/forgot-password', function () {
    return view('auth.forgot-password');
})->middleware('guest')->name('password.request');
```

A view retornada por essa rota deve ter um formulário contendo um campo `email`, que permitirá ao usuário solicitar um link de redefinição de senha para um determinado endereço de e-mail.

<a name="password-reset-link-handling-the-form-submission"></a>
#### Tratamento do Envio do Formulário

Em seguida, definiremos uma rota que trata a requisição de envio do formulário a partir da view "esqueci a senha". Essa rota será responsável por validar o endereço de e-mail e enviar a solicitação de redefinição de senha ao usuário correspondente:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Password;

Route::post('/forgot-password', function (Request $request) {
    $request->validate(['email' => 'required|email']);

    $status = Password::sendResetLink(
        $request->only('email')
    );

    return $status === Password::ResetLinkSent
        ? back()->with(['status' => __($status)])
        : back()->withErrors(['email' => __($status)]);
})->middleware('guest')->name('password.email');
```

Antes de continuar, vamos examinar esta rota em mais detalhes. Primeiro, o atributo `email` da requisição é validado. Em seguida, usaremos o "password broker" interno do Laravel (por meio da facade `Password`) para enviar um link de redefinição de senha ao usuário. O password broker cuidará de recuperar o usuário pelo campo informado (neste caso, o endereço de e-mail) e enviar ao usuário um link de redefinição de senha por meio do [sistema de notificações](/docs/{{version}}/notifications) interno do Laravel.

O método `sendResetLink` retorna um slug de "status". Esse status pode ser traduzido usando as funções auxiliares de [localização](/docs/{{version}}/localization) do Laravel para exibir uma mensagem amigável ao usuário sobre o status da solicitação. A tradução do status de redefinição de senha é determinada pelo arquivo de idioma `lang/{lang}/passwords.php` da sua aplicação. Uma entrada para cada valor possível do slug de status está localizada no arquivo de idioma `passwords`.

> [!NOTE]
> Por padrão, o esqueleto da aplicação Laravel não inclui o diretório `lang`. Se você quiser personalizar os arquivos de idioma do Laravel, poderá publicá-los usando o comando Artisan `lang:publish`.

Você pode estar se perguntando como o Laravel sabe como recuperar o registro do usuário do banco de dados da sua aplicação ao chamar o método `sendResetLink` da facade `Password`. O password broker do Laravel utiliza os "user providers" do seu sistema de autenticação para recuperar registros do banco de dados. O user provider usado pelo password broker é configurado no array de configuração `passwords` do arquivo de configuração `config/auth.php`. Para saber mais sobre como escrever user providers personalizados, consulte a [documentação de autenticação](/docs/{{version}}/authentication#adding-custom-user-providers).

> [!NOTE]
> Ao implementar manualmente redefinições de senha, você precisa definir você mesmo o conteúdo das views e rotas. Se você quiser uma estrutura que inclua toda a lógica necessária de autenticação e verificação, confira os [kits iniciais de aplicações Laravel](/docs/{{version}}/starter-kits).

<a name="resetting-the-password"></a>
### Redefinição da Senha

<a name="the-password-reset-form"></a>
#### O Formulário de Redefinição de Senha

Em seguida, definiremos as rotas necessárias para realmente redefinir a senha, depois que o usuário clicar no link de redefinição de senha enviado por e-mail para ele e fornecer uma nova senha. Primeiro, vamos definir a rota que exibirá o formulário de redefinição de senha exibido quando o usuário clicar no link de redefinição de senha. Essa rota receberá um parâmetro `token` que usaremos posteriormente para verificar a requisição de redefinição de senha:

```php
Route::get('/reset-password/{token}', function (string $token) {
    return view('auth.reset-password', ['token' => $token]);
})->middleware('guest')->name('password.reset');
```

A view retornada por essa rota deve exibir um formulário contendo um campo `email`, um campo `password`, um campo `password_confirmation` e um campo oculto `token`, que deve conter o valor do `$token` secreto recebido pela nossa rota.

<a name="password-reset-handling-the-form-submission"></a>
#### Tratamento do Envio do Formulário

Claro, precisamos definir uma rota para realmente tratar o envio do formulário de redefinição de senha. Essa rota será responsável por validar a requisição recebida e atualizar a senha do usuário no banco de dados:

```php
use App\Models\User;
use Illuminate\Auth\Events\PasswordReset;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Password;
use Illuminate\Support\Str;

Route::post('/reset-password', function (Request $request) {
    $request->validate([
        'token' => 'required',
        'email' => 'required|email',
        'password' => 'required|min:8|confirmed',
    ]);

    $status = Password::reset(
        $request->only('email', 'password', 'password_confirmation', 'token'),
        function (User $user, string $password) {
            $user->forceFill([
                'password' => Hash::make($password)
            ])->setRememberToken(Str::random(60));

            $user->save();

            event(new PasswordReset($user));
        }
    );

    return $status === Password::PasswordReset
        ? redirect()->route('login')->with('status', __($status))
        : back()->withErrors(['email' => [__($status)]]);
})->middleware('guest')->name('password.update');
```

Antes de continuar, vamos examinar esta rota em mais detalhes. Primeiro, os atributos `token`, `email` e `password` da requisição são validados. Em seguida, usaremos o "password broker" interno do Laravel (por meio da facade `Password`) para validar as credenciais da requisição de redefinição de senha.

Se o token, o endereço de e-mail e a senha fornecidos ao password broker forem válidos, a closure passada para o método `reset` será invocada. Dentro dessa closure, que recebe a instância do usuário e a senha em texto simples fornecida ao formulário de redefinição de senha, podemos atualizar a senha do usuário no banco de dados.

O método `reset` retorna um slug de "status". Esse status pode ser traduzido usando as funções auxiliares de [localização](/docs/{{version}}/localization) do Laravel para exibir uma mensagem amigável ao usuário sobre o status da solicitação. A tradução do status de redefinição de senha é determinada pelo arquivo de idioma `lang/{lang}/passwords.php` da sua aplicação. Uma entrada para cada valor possível do slug de status está localizada no arquivo de idioma `passwords`. Se a sua aplicação não contiver um diretório `lang`, você poderá criá-lo usando o comando Artisan `lang:publish`.

Antes de continuar, você pode estar se perguntando como o Laravel sabe como recuperar o registro do usuário do banco de dados da sua aplicação ao chamar o método `reset` da facade `Password`. O password broker do Laravel utiliza os "user providers" do seu sistema de autenticação para recuperar registros do banco de dados. O user provider usado pelo password broker é configurado no array de configuração `passwords` do arquivo de configuração `config/auth.php`. Para saber mais sobre como escrever user providers personalizados, consulte a [documentação de autenticação](/docs/{{version}}/authentication#adding-custom-user-providers).

<a name="deleting-expired-tokens"></a>
## Exclusão de Tokens Expirados

Se você estiver usando o driver `database`, os tokens de redefinição de senha expirados ainda estarão presentes no seu banco de dados. No entanto, você pode facilmente excluir esses registros usando o comando Artisan `auth:clear-resets`:

```shell
php artisan auth:clear-resets
```

Se você quiser automatizar esse processo, considere adicionar o comando ao [agendador](/docs/{{version}}/scheduling) da sua aplicação:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('auth:clear-resets')->everyFifteenMinutes();
```

<a name="password-customization"></a>
## Personalização

<a name="reset-link-customization"></a>
#### Personalização do Link de Redefinição

Você pode personalizar a URL do link de redefinição de senha usando o método `createUrlUsing` fornecido pela classe de notificação `ResetPassword`. Esse método aceita uma closure que recebe a instância do usuário que está recebendo a notificação, bem como o token do link de redefinição de senha. Normalmente, você deve chamar esse método a partir do método `boot` do `AppServiceProvider` da sua aplicação:

```php
use App\Models\User;
use Illuminate\Auth\Notifications\ResetPassword;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    ResetPassword::createUrlUsing(function (User $user, string $token) {
        return 'https://example.com/reset-password?token='.$token;
    });
}
```

<a name="reset-email-customization"></a>
#### Personalização do E-mail de Redefinição

Você pode facilmente modificar a classe de notificação usada para enviar o link de redefinição de senha ao usuário. Para começar, substitua o método `sendPasswordResetNotification` no seu modelo `App\Models\User`. Dentro desse método, você pode enviar a notificação usando qualquer [classe de notificação](/docs/{{version}}/notifications) criada por você. O `$token` da redefinição de senha é o primeiro argumento recebido pelo método. Você pode usar esse `$token` para construir a URL de redefinição de senha da sua escolha e enviar sua notificação ao usuário:

```php
use App\Notifications\ResetPasswordNotification;

/**
 * Send a password reset notification to the user.
 *
 * @param  string  $token
 */
public function sendPasswordResetNotification($token): void
{
    $url = 'https://example.com/reset-password?token='.$token;

    $this->notify(new ResetPasswordNotification($url));
}
```
