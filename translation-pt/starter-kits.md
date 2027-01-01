# Kits Iniciais

- [Introdução](#introduction)
- [Criando uma Aplicação Usando um Kit Inicial](#creating-an-application)
- [Kits Iniciais Disponíveis](#available-starter-kits)
    - [React](#react)
    - [Svelte](#svelte)
    - [Vue](#vue)
    - [Livewire](#livewire)
    - [Agent Kit](#agent-kit)
- [Personalização do Kit Inicial](#starter-kit-customization)
    - [React](#react-customization)
    - [Svelte](#svelte-customization)
    - [Vue](#vue-customization)
    - [Livewire](#livewire-customization)
- [Autenticação](#authentication)
    - [Ativando e Desativando Recursos](#enabling-and-disabling-features)
    - [Personalizando a Criação de Usuário e a Redefinição de Senha](#customizing-actions)
    - [Autenticação de Dois Fatores](#two-factor-authentication)
    - [Passkeys](#passkeys)
    - [Limitação de Taxa](#rate-limiting)
- [Equipes](#teams)
- [Autenticação com WorkOS AuthKit](#workos)
    - [Configurando seu Kit Inicial do WorkOS](#configuring-your-workos-starter-kit)
- [Inertia SSR](#inertia-ssr)
- [Kits Iniciais Mantidos pela Comunidade](#community-maintained-starter-kits)
- [Perguntas Frequentes](#faqs)

<a name="introduction"></a>
## Introdução

Para dar a você um impulso inicial na construção da sua nova aplicação Laravel, temos o prazer de oferecer [kits iniciais de aplicação](https://laravel.com/starter-kits). Esses kits iniciais dão a você um impulso inicial na construção da sua próxima aplicação Laravel e incluem as rotas, os controladores e as views necessários para registrar e autenticar os usuários da sua aplicação. Os kits iniciais usam o [Laravel Fortify](/docs/{{version}}/fortify) para fornecer autenticação.

Embora você seja bem-vindo a usar esses kits iniciais, eles não são obrigatórios. Você é livre para construir sua própria aplicação do zero simplesmente instalando uma cópia nova do Laravel. De qualquer forma, sabemos que você vai construir algo ótimo!

<a name="creating-an-application"></a>
## Criando uma Aplicação Usando um Kit Inicial

Para criar uma nova aplicação Laravel usando um dos nossos kits iniciais, você deve primeiro [instalar o PHP e a CLI do Laravel](/docs/{{version}}/installation#installing-php). Se você já tiver o PHP e o Composer instalados, pode instalar a CLI do Laravel diretamente:

```shell tab=macOS / Linux
curl -fsSL https://laravel.com/install.sh | sh
```

```powershell tab=Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

Em seguida, crie uma nova aplicação Laravel usando a CLI do Laravel. A CLI solicitará que você selecione seu idioma e seu kit inicial preferido:

```shell
laravel new my-app
```

Depois de criar sua aplicação Laravel, você só precisa instalar suas dependências de frontend via NPM e iniciar o servidor de desenvolvimento do Laravel:

```shell
cd my-app
npm install && npm run build
composer run dev
```

Depois de iniciar o servidor de desenvolvimento do Laravel, sua aplicação ficará acessível no seu navegador web em [http://localhost:8000](http://localhost:8000).

<a name="available-starter-kits"></a>
## Kits Iniciais Disponíveis

<a name="react"></a>
### React

Nosso kit inicial do React oferece um ponto de partida robusto e moderno para construir aplicações Laravel com um frontend em React usando o [Inertia](https://inertiajs.com).

O Inertia permite que você crie aplicações modernas em React de página única usando roteamento e controladores clássicos do lado do servidor. Isso permite que você aproveite o poder do frontend do React combinado com a incrível produtividade de backend do Laravel e a compilação ultrarrápida do Vite.

O kit inicial do React utiliza React 19, TypeScript, Tailwind e a biblioteca de componentes [shadcn/ui](https://ui.shadcn.com).

<a name="svelte"></a>
### Svelte

Nosso kit inicial do Svelte oferece um ponto de partida robusto e moderno para construir aplicações Laravel com um frontend em Svelte usando o [Inertia](https://inertiajs.com).

O Inertia permite que você crie aplicações modernas em Svelte de página única usando roteamento e controladores clássicos do lado do servidor. Isso permite que você aproveite o poder do frontend do Svelte combinado com a incrível produtividade de backend do Laravel e a compilação relâmpago do Vite.

O kit inicial do Svelte utiliza Svelte 5, TypeScript, Tailwind e a biblioteca de componentes [shadcn-svelte](https://www.shadcn-svelte.com/).

<a name="vue"></a>
### Vue

Nosso kit inicial do Vue oferece um ótimo ponto de partida para construir aplicações Laravel com um frontend em Vue usando o [Inertia](https://inertiajs.com).

O Inertia permite que você crie aplicações modernas em Vue de página única usando roteamento e controladores clássicos do lado do servidor. Isso permite que você aproveite o poder do frontend do Vue combinado com a incrível produtividade de backend do Laravel e a compilação relâmpago do Vite.

O kit inicial do Vue utiliza a Vue Composition API, TypeScript, Tailwind e a biblioteca de componentes [shadcn-vue](https://www.shadcn-vue.com/).

<a name="livewire"></a>
### Livewire

Nosso kit inicial do Livewire oferece o ponto de partida perfeito para construir aplicações Laravel com um frontend em [Laravel Livewire](https://livewire.laravel.com).

O Livewire é uma maneira poderosa de construir UIs dinâmicas e reativas de frontend usando apenas PHP. É uma ótima opção para equipes que usam principalmente templates Blade e procuram uma alternativa mais simples aos frameworks SPA orientados a JavaScript como React, Svelte e Vue.

O kit inicial do Livewire utiliza Livewire, Tailwind e a biblioteca de componentes [Flux UI](https://fluxui.dev).

<a name="agent-kit"></a>
### Agent Kit

O [Agent Kit](/docs/{{version}}/agent-kit) é um kit inicial para construir agentes de IA que trabalham no Slack, Telegram e GitHub. Ao contrário dos outros kits iniciais, ele não inclui frontend web nem autenticação de usuário. Você pode criar uma aplicação Agent Kit usando o Composer:

```shell
composer create-project laravel/agent-kit my-agent
```

<a name="starter-kit-customization"></a>
## Personalização do Kit Inicial

<a name="react-customization"></a>
### React

Nosso kit inicial do React foi construído com Inertia 3, React 19, Tailwind 4 e [shadcn/ui](https://ui.shadcn.com). Como em todos os nossos kits iniciais, todo o código de backend e frontend reside dentro da sua aplicação para permitir personalização completa.

A maior parte do código de frontend está localizada no diretório `resources/js`. Você é livre para modificar qualquer parte do código para personalizar a aparência e o comportamento da sua aplicação:

```text
resources/js/
├── components/    # Reusable React components
├── hooks/         # React hooks
├── layouts/       # Application layouts
├── lib/           # Funções auxiliares e configuração
├── pages/         # Page components
└── types/         # TypeScript definitions
```

Para publicar componentes shadcn adicionais, primeiro [encontre o componente que deseja publicar](https://ui.shadcn.com). Em seguida, publique o componente usando `npx`:

```shell
npx shadcn@latest add switch
```

Neste exemplo, o comando publicará o componente Switch em `resources/js/components/ui/switch.tsx`. Depois que o componente for publicado, você poderá usá-lo em qualquer uma das suas páginas:

```jsx
import { Switch } from "@/components/ui/switch"

const MyPage = () => {
  return (
    <div>
      <Switch />
    </div>
  );
};

export default MyPage;
```

<a name="react-available-layouts"></a>
#### Layouts Disponíveis

O kit inicial do React inclui dois layouts principais diferentes para você escolher: um layout de "sidebar" e um layout de "header". O layout sidebar é o padrão, mas você pode mudar para o layout header modificando o layout que é importado no topo do arquivo `resources/js/layouts/app-layout.tsx` da sua aplicação:

```js
import AppLayoutTemplate from '@/layouts/app/app-sidebar-layout'; // [tl! remove]
import AppLayoutTemplate from '@/layouts/app/app-header-layout'; // [tl! add]
```

<a name="react-sidebar-variants"></a>
#### Variantes do Sidebar

O layout sidebar inclui três variantes diferentes: a variante sidebar padrão, a variante "inset" e a variante "floating". Você pode escolher a variante de que mais gosta modificando o componente `resources/js/components/app-sidebar.tsx`:

```text
<Sidebar collapsible="icon" variant="sidebar"> [tl! remove]
<Sidebar collapsible="icon" variant="inset"> [tl! add]
```

<a name="react-authentication-page-layout-variants"></a>
#### Variantes de Layout das Páginas de Autenticação

As páginas de autenticação incluídas no kit inicial do React, como a página de login e a página de registro, também oferecem três variantes de layout diferentes: "simple", "card" e "split".

Para alterar seu layout de autenticação, modifique o layout que é importado no topo do arquivo `resources/js/layouts/auth-layout.tsx` da sua aplicação:

```js
import AuthLayoutTemplate from '@/layouts/auth/auth-simple-layout'; // [tl! remove]
import AuthLayoutTemplate from '@/layouts/auth/auth-split-layout'; // [tl! add]
```

<a name="svelte-customization"></a>
### Svelte

Nosso kit inicial do Svelte foi construído com Inertia 3, Svelte 5, Tailwind e [shadcn-svelte](https://www.shadcn-svelte.com/). Como em todos os nossos kits iniciais, todo o código de backend e frontend reside dentro da sua aplicação para permitir personalização completa.

A maior parte do código de frontend está localizada no diretório `resources/js`. Você é livre para modificar qualquer parte do código para personalizar a aparência e o comportamento da sua aplicação:

```text
resources/js/
├── components/    # Reusable Svelte components
├── layouts/       # Application layouts
├── lib/           # Funções auxiliares e configuração e módulos de rune do Svelte
├── pages/         # Page components
└── types/         # TypeScript definitions
```

Para publicar componentes shadcn-svelte adicionais, primeiro [encontre o componente que deseja publicar](https://www.shadcn-svelte.com). Em seguida, publique o componente usando `npx`:

```shell
npx shadcn-svelte@latest add switch
```

Neste exemplo, o comando publicará o componente Switch em `resources/js/components/ui/switch/switch.svelte`. Depois que o componente for publicado, você poderá usá-lo em qualquer uma das suas páginas:

```svelte
<script lang="ts">
    import { Switch } from '@/components/ui/switch'
</script>

<div>
    <Switch />
</div>
```

<a name="svelte-available-layouts"></a>
#### Layouts Disponíveis

O kit inicial do Svelte inclui dois layouts principais diferentes para você escolher: um layout de "sidebar" e um layout de "header". O layout sidebar é o padrão, mas você pode mudar para o layout header modificando o layout que é importado no topo do arquivo `resources/js/layouts/AppLayout.svelte` da sua aplicação:

```js
import AppLayout from '@/layouts/app/AppSidebarLayout.svelte'; // [tl! remove]
import AppLayout from '@/layouts/app/AppHeaderLayout.svelte'; // [tl! add]
```

<a name="svelte-sidebar-variants"></a>
#### Variantes do Sidebar

O layout sidebar inclui três variantes diferentes: a variante sidebar padrão, a variante "inset" e a variante "floating". Você pode escolher a variante que mais gosta modificando o componente `resources/js/components/AppSidebar.svelte`:

```text
<Sidebar collapsible="icon" variant="sidebar"> [tl! remove]
<Sidebar collapsible="icon" variant="inset"> [tl! add]
```

<a name="svelte-authentication-page-layout-variants"></a>
#### Variantes de Layout das Páginas de Autenticação

As páginas de autenticação incluídas no kit inicial do Svelte, como a página de login e a página de registro, também oferecem três variantes de layout diferentes: "simple", "card" e "split".

Para alterar seu layout de autenticação, modifique o layout que é importado no topo do arquivo `resources/js/layouts/AuthLayout.svelte` da sua aplicação:

```js
import AuthLayout from '@/layouts/auth/AuthSimpleLayout.svelte'; // [tl! remove]
import AuthLayout from '@/layouts/auth/AuthSplitLayout.svelte'; // [tl! add]
```

<a name="vue-customization"></a>
### Vue

Nosso kit inicial do Vue foi construído com Inertia 3, Vue 3 Composition API, Tailwind e [shadcn-vue](https://www.shadcn-vue.com/). Como em todos os nossos kits iniciais, todo o código de backend e frontend reside dentro da sua aplicação para permitir personalização completa.

A maior parte do código de frontend está localizada no diretório `resources/js`. Você é livre para modificar qualquer parte do código para personalizar a aparência e o comportamento da sua aplicação:

```text
resources/js/
├── components/    # Reusable Vue components
├── composables/   # Vue composables / hooks
├── layouts/       # Application layouts
├── lib/           # Funções auxiliares e configuração
├── pages/         # Page components
└── types/         # TypeScript definitions
```

Para publicar componentes shadcn-vue adicionais, primeiro [encontre o componente que deseja publicar](https://www.shadcn-vue.com). Em seguida, publique o componente usando `npx`:

```shell
npx shadcn-vue@latest add switch
```

Neste exemplo, o comando publicará o componente Switch em `resources/js/components/ui/Switch.vue`. Depois que o componente for publicado, você poderá usá-lo em qualquer uma das suas páginas:

```vue
<script setup lang="ts">
import { Switch } from '@/components/ui/switch'
</script>

<template>
    <div>
        <Switch />
    </div>
</template>
```

<a name="vue-available-layouts"></a>
#### Layouts Disponíveis

O kit inicial do Vue inclui dois layouts principais diferentes para você escolher: um layout de "sidebar" e um layout de "header". O layout sidebar é o padrão, mas você pode mudar para o layout header modificando o layout que é importado no topo do arquivo `resources/js/layouts/AppLayout.vue` da sua aplicação:

```js
import AppLayout from '@/layouts/app/AppSidebarLayout.vue'; // [tl! remove]
import AppLayout from '@/layouts/app/AppHeaderLayout.vue'; // [tl! add]
```

<a name="vue-sidebar-variants"></a>
#### Variantes do Sidebar

O layout sidebar inclui três variantes diferentes: a variante sidebar padrão, a variante "inset" e a variante "floating". Você pode escolher a variante que mais gosta modificando o componente `resources/js/components/AppSidebar.vue`:

```text
<Sidebar collapsible="icon" variant="sidebar"> [tl! remove]
<Sidebar collapsible="icon" variant="inset"> [tl! add]
```

<a name="vue-authentication-page-layout-variants"></a>
#### Variantes de Layout das Páginas de Autenticação

As páginas de autenticação incluídas no kit inicial do Vue, como a página de login e a página de registro, também oferecem três variantes de layout diferentes: "simple", "card" e "split".

Para alterar seu layout de autenticação, modifique o layout que é importado no topo do arquivo `resources/js/layouts/AuthLayout.vue` da sua aplicação:

```js
import AuthLayout from '@/layouts/auth/AuthSimpleLayout.vue'; // [tl! remove]
import AuthLayout from '@/layouts/auth/AuthSplitLayout.vue'; // [tl! add]
```

<a name="livewire-customization"></a>
### Livewire

Nosso kit inicial do Livewire foi construído com Livewire 4, Tailwind e [Flux UI](https://fluxui.dev/). Como em todos os nossos kits iniciais, todo o código de backend e frontend reside dentro da sua aplicação para permitir personalização completa.

A maior parte do código de frontend está localizada no diretório `resources/views`. Você é livre para modificar qualquer parte do código para personalizar a aparência e o comportamento da sua aplicação:

```text
resources/views
├── components            # Reusable components
├── flux                  # Customized Flux components
├── layouts               # Application layouts
├── pages                 # Livewire pages
├── partials              # Reusable Blade partials
├── dashboard.blade.php   # Painel de administração do usuário autenticado
├── welcome.blade.php     # Guest user welcome page
```

<a name="livewire-available-layouts"></a>
#### Layouts Disponíveis

O kit inicial do Livewire inclui dois layouts principais diferentes para você escolher: um layout de "sidebar" e um layout de "header". O layout sidebar é o padrão, mas você pode mudar para o layout header modificando o layout usado no arquivo `resources/views/layouts/app.blade.php` da sua aplicação. Além disso, você deve adicionar o atributo `container` ao componente Flux principal:

```blade
<x-layouts::app.header>
    <flux:main container>
        {{ $slot }}
    </flux:main>
</x-layouts::app.header>
```

<a name="livewire-authentication-page-layout-variants"></a>
#### Variantes de Layout das Páginas de Autenticação

As páginas de autenticação incluídas no kit inicial do Livewire, como a página de login e a página de registro, também oferecem três variantes de layout diferentes: "simple", "card" e "split".

Para alterar seu layout de autenticação, modifique o layout usado no arquivo `resources/views/layouts/auth.blade.php` da sua aplicação:

```blade
<x-layouts::auth.split>
    {{ $slot }}
</x-layouts::auth.split>
```

<a name="authentication"></a>
## Autenticação

Todos os kits iniciais usam o [Laravel Fortify](/docs/{{version}}/fortify) para lidar com a autenticação. O Fortify fornece rotas, controladores e lógica para login, registro, redefinição de senha, verificação de e-mail e muito mais.

O Fortify registra automaticamente as rotas de autenticação a seguir com base nos recursos que estão ativados no arquivo de configuração `config/fortify.php` da sua aplicação:

<div class="overflow-auto">

| Rota                              | Método | Descrição                         |
| ---------------------------------- | ------ | ----------------------------------- |
| `/login`                           | `GET`    | Exibir formulário de login                  |
| `/login`                           | `POST`   | Autenticar usuário                   |
| `/logout`                          | `POST`   | Encerrar sessão do usuário                        |
| `/register`                        | `GET`    | Exibir formulário de registro           |
| `/register`                        | `POST`   | Criar novo usuário                     |
| `/forgot-password`                 | `GET`    | Exibir formulário de solicitação de redefinição de senha |
| `/forgot-password`                 | `POST`   | Enviar link de redefinição de senha            |
| `/reset-password/{token}`          | `GET`    | Exibir formulário de redefinição de senha         |
| `/reset-password`                  | `POST`   | Atualizar senha                     |
| `/email/verify`                    | `GET`    | Exibir aviso de verificação de e-mail   |
| `/email/verify/{id}/{hash}`        | `GET`    | Verificar endereço de e-mail                |
| `/email/verification-notification` | `POST`   | Reenviar e-mail de verificação           |
| `/user/confirm-password`           | `GET`    | Exibir formulário de confirmação de senha  |
| `/user/confirm-password`           | `POST`   | Confirmar senha                    |
| `/two-factor-challenge`            | `GET`    | Exibir formulário de desafio 2FA          |
| `/two-factor-challenge`            | `POST`   | Verificar código 2FA                     |

</div>

O comando Artisan `php artisan route:list` pode ser usado para exibir todas as rotas da sua aplicação.

<a name="enabling-and-disabling-features"></a>
### Ativando e Desativando Recursos

Você pode controlar quais recursos do Fortify estão ativados no arquivo de configuração `config/fortify.php` da sua aplicação:

```php
use Laravel\Fortify\Features;

'features' => [
    Features::registration(),
    Features::resetPasswords(),
    Features::emailVerification(),
    Features::twoFactorAuthentication([
        'confirm' => true,
        'confirmPassword' => true,
    ]),
    Features::passkeys([
        'confirmPassword' => true,
    ]),
],
```

Para desativar um recurso, comente ou remova a entrada desse recurso do array `features`. Por exemplo, remova `Features::registration()` para desativar o registro público.

Ao usar os kits iniciais [React](#react), [Svelte](#svelte) ou [Vue](#vue), você também precisará remover quaisquer referências às rotas do recurso desativado no seu código de frontend. Por exemplo, se desativar a verificação de e-mail, remova as importações e referências às rotas `verification` nos seus componentes React, Svelte ou Vue. Isso é necessário porque esses kits iniciais usam o Wayfinder para roteamento type-safe, que gera definições de rota em tempo de compilação. Se você referenciar rotas que não existem mais, sua aplicação não será compilada.

<a name="customizing-actions"></a>
### Personalizando a Criação de Usuário e a Redefinição de Senha

Quando um usuário se registra ou redefine sua senha, o Fortify invoca classes de ação localizadas no diretório `app/Actions/Fortify` da sua aplicação:

<div class="overflow-auto">

| Arquivo                          | Descrição                           |
| ----------------------------- | ------------------------------------- |
| `CreateNewUser.php`           | Valida e cria novos usuários       |
| `ResetUserPassword.php`       | Valida e atualiza as senhas dos usuários  |
| `PasswordValidationRules.php` | Define regras de validação de senha     |

</div>

Por exemplo, para personalizar a lógica de registro da sua aplicação, você deve editar a ação `CreateNewUser`:

```php
public function create(array $input): User
{
    Validator::make($input, [
        'name' => ['required', 'string', 'max:255'],
        'email' => ['required', 'email', 'max:255', 'unique:users'],
        'phone' => ['required', 'string', 'max:20'], // [tl! add]
        'password' => $this->passwordRules(),
    ])->validate();

    return User::create([
        'name' => $input['name'],
        'email' => $input['email'],
        'phone' => $input['phone'], // [tl! add]
        'password' => Hash::make($input['password']),
    ]);
}
```

<a name="two-factor-authentication"></a>
### Autenticação de Dois Fatores

Os kits iniciais incluem autenticação de dois fatores (2FA) integrada, permitindo que os usuários protejam suas contas usando qualquer aplicativo autenticador compatível com TOTP. A 2FA é ativada por padrão via `Features::twoFactorAuthentication()` no arquivo de configuração `config/fortify.php` da sua aplicação.

A opção `confirm` exige que os usuários verifiquem um código antes que a 2FA seja totalmente ativada, enquanto `confirmPassword` exige a confirmação de senha antes de ativar ou desativar a 2FA. Para mais detalhes, consulte a [documentação de autenticação de dois fatores do Fortify](/docs/{{version}}/fortify#two-factor-authentication).

<a name="passkeys"></a>
### Passkeys

Os kits iniciais incluem suporte integrado a passkeys, permitindo que os usuários façam login com Face ID, Touch ID, Windows Hello ou uma chave de segurança física em vez de uma senha. As passkeys são ativadas por padrão por meio de `Features::passkeys()` no arquivo de configuração `config/fortify.php` da sua aplicação.

A opção `confirmPassword` exige a confirmação de senha antes que um usuário cadastre ou exclua uma passkey. Para mais detalhes, consulte a [documentação de passkeys do Fortify](/docs/{{version}}/fortify#passkeys).

<a name="rate-limiting"></a>
### Limitação de Taxa

A limitação de taxa evita que ataques de força bruta e tentativas repetidas de login sobrecarreguem seus endpoints de autenticação. Você pode personalizar o comportamento de limitação de taxa do Fortify no `FortifyServiceProvider` da sua aplicação:

```php
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Cache\RateLimiting\Limit;

RateLimiter::for('login', function ($request) {
    return Limit::perMinute(5)->by($request->email.$request->ip());
});
```

<a name="teams"></a>
## Equipes

Os kits iniciais do React, Svelte, Vue e Livewire também podem ser gerados com suporte a equipes. Quando o recurso de equipes está ativado, cada usuário pertence a uma ou mais equipes e tem uma equipe atual. Durante o registro, novos usuários recebem automaticamente uma equipe pessoal. Os kits iniciais também incluem telas de gerenciamento de equipes para criar equipes, alternar entre equipes, convidar membros e atualizar detalhes da equipe.

Quando uma rota tem escopo restrito à equipe atual, o slug da equipe atual é incluído na URL. Por exemplo, a rota do painel de administração se torna `/{current_team}/dashboard`, enquanto as páginas de gerenciamento de equipes usam rotas como `settings/teams/{team}`. Ao usar os parâmetros de rota `{current_team}` e `{team}`, os kits iniciais garantem automaticamente que o usuário autenticado pertence à equipe solicitada antes de permitir o acesso à rota.

Para tornar a geração de URLs com reconhecimento de equipe mais conveniente, os kits iniciais registram padrões de URL para a equipe atual do usuário autenticado. Isso permite que chamadas a funções auxiliares como `route('dashboard')` incluam automaticamente o slug da equipe atual. Quando um usuário faz login, se registra ou troca de equipe, os kits iniciais atualizam a equipe atual e renovam esses padrões de URL para que os links gerados continuem usando o contexto de equipe correto.

Ao criar ou renomear uma equipe, os kits iniciais também impedem que os usuários escolham nomes reservados que possam produzir segmentos de rota inseguros ou conflitantes. Por exemplo, nomes que colidiriam com prefixos de rota como `settings`, `login` ou `dashboard` não podem ser usados.

<a name="workos"></a>
## Autenticação com WorkOS AuthKit

Por padrão, os kits iniciais do React, Svelte, Vue e Livewire utilizam o sistema de autenticação integrado do Laravel para oferecer login, registro, redefinição de senha, verificação de e-mail e muito mais. Além disso, também oferecemos uma variante de cada kit inicial baseada no [WorkOS AuthKit](https://authkit.com) que oferece:

<div class="content-list" markdown="1">

- Autenticação social (Google, Microsoft, GitHub e Apple)
- Autenticação com passkey
- "Magic Auth" baseado em e-mail
- SSO

</div>

Usar o WorkOS como seu provider de autenticação [requer uma conta no WorkOS](https://workos.com). O WorkOS oferece autenticação gratuita para aplicações com até 1 milhão de usuários ativos mensais.

Para usar o WorkOS AuthKit como provider de autenticação da sua aplicação, selecione a opção WorkOS ao criar sua nova aplicação baseada em kit inicial via `laravel new`.

<a name="configuring-your-workos-starter-kit"></a>
### Configurando seu Kit Inicial do WorkOS

Depois de criar uma nova aplicação usando um kit inicial baseado no WorkOS, você deve definir as variáveis de ambiente `WORKOS_CLIENT_ID`, `WORKOS_API_KEY` e `WORKOS_REDIRECT_URL` no arquivo `.env` da sua aplicação. Essas variáveis devem corresponder aos valores fornecidos a você no painel do WorkOS para a sua aplicação:

```ini
WORKOS_CLIENT_ID=your-client-id
WORKOS_API_KEY=your-api-key
WORKOS_REDIRECT_URL="${APP_URL}/authenticate"
```

Além disso, você deve configurar a URL da página inicial da aplicação no seu painel do WorkOS. Essa URL é para onde os usuários serão redirecionados depois de saírem da sua aplicação.

<a name="configuring-authkit-authentication-methods"></a>
#### Configurando os Métodos de Autenticação do AuthKit

Ao usar um kit inicial baseado no WorkOS, recomendamos desativar a autenticação "Email + Password" nas configurações do WorkOS AuthKit da sua aplicação, permitindo que os usuários se autentiquem apenas via providers de autenticação social, passkeys, "Magic Auth" e SSO. Isso permite que sua aplicação evite completamente lidar com senhas de usuário.

<a name="configuring-authkit-session-timeouts"></a>
#### Configurando os Timeouts de Sessão do AuthKit

Além disso, recomendamos configurar o timeout de inatividade da sessão do WorkOS AuthKit para corresponder ao limite de timeout de sessão configurado na sua aplicação Laravel, que geralmente é de duas horas.

<a name="inertia-ssr"></a>
### Inertia SSR

Os kits iniciais do React, Svelte e Vue são compatíveis com os recursos de [renderização do lado do servidor](https://inertiajs.com/server-side-rendering) do Inertia. Para construir um bundle compatível com Inertia SSR para sua aplicação, execute o comando `build:ssr`:

```shell
npm run build:ssr
```

Para conveniência, um comando `composer dev:ssr` também está disponível. Este comando inicia o servidor de desenvolvimento do Laravel e o servidor Inertia SSR depois de construir um bundle compatível com SSR para sua aplicação, permitindo que você teste sua aplicação localmente usando o mecanismo de renderização do lado do servidor do Inertia:

```shell
composer dev:ssr
```

<a name="community-maintained-starter-kits"></a>
### Kits Iniciais Mantidos pela Comunidade

Ao criar uma nova aplicação Laravel usando o instalador do Laravel, você pode fornecer qualquer kit inicial mantido pela comunidade disponível no Packagist para a flag `--using`:

```shell
laravel new my-app --using=example/starter-kit
```

<a name="creating-starter-kits"></a>
#### Criando Kits Iniciais

Para garantir que seu kit inicial esteja disponível para outras pessoas, você precisará publicá-lo no [Packagist](https://packagist.org). Seu kit inicial deve definir suas variáveis de ambiente obrigatórias no seu arquivo `.env.example`, e quaisquer comandos de pós-instalação necessários devem ser listados no array `post-create-project-cmd` do arquivo `composer.json` do kit inicial.

<a name="faqs"></a>
### Perguntas Frequentes

<a name="faq-upgrade"></a>
#### Como faço upgrade?

Cada kit inicial oferece um excelente ponto de partida para sua próxima aplicação. Com controle total sobre o código, você pode ajustar, personalizar e construir sua aplicação exatamente como imagina. No entanto, não há necessidade de atualizar o próprio kit inicial.

<a name="faq-enable-email-verification"></a>
#### Como ativio a verificação de e-mail?

A verificação de e-mail pode ser adicionada descomentando a importação de `MustVerifyEmail` no seu modelo `App/Models/User.php` e garantindo que o modelo implemente a interface `MustVerifyEmail`:

```php
<?php

namespace App\Models;

use Illuminate\Contracts\Auth\MustVerifyEmail;
// ...

class User extends Authenticatable implements MustVerifyEmail
{
    // ...
}
```

Depois do registro, os usuários receberão um e-mail de verificação. Para restringir o acesso a determinadas rotas até que o endereço de e-mail do usuário seja verificado, adicione o middleware `verified` às rotas:

```php
Route::middleware(['auth', 'verified'])->group(function () {
    Route::get('dashboard', function () {
        return Inertia::render('dashboard');
    })->name('dashboard');
});
```

> [!NOTE]
> A verificação de e-mail não é obrigatória ao usar a variante [WorkOS](#workos) dos kits iniciais.

<a name="faq-modify-email-template"></a>
#### Como modifico o template de e-mail padrão?

Você pode querer personalizar o template de e-mail padrão para alinhá-lo melhor à identidade visual da sua aplicação. Para modificar esse template, você deve publicar as views de e-mail para a sua aplicação com o seguinte comando:

```shell
php artisan vendor:publish --tag=laravel-mail
```

Este comando gerará vários arquivos em `resources/views/vendor/mail`. Você pode modificar qualquer um desses arquivos, assim como o arquivo `resources/views/vendor/mail/themes/default.css`, para alterar a aparência do template de e-mail padrão.
