# Frontend

- [Introdução](#introduction)
- [Usando PHP](#using-php)
    - [PHP e Blade](#php-and-blade)
    - [Livewire](#livewire)
    - [Kits Iniciais](#php-starter-kits)
- [Usando React, Svelte ou Vue](#using-react-svelte-or-vue)
    - [Inertia](#inertia)
    - [Kits Iniciais](#inertia-starter-kits)
- [Empacotando Assets](#bundling-assets)

<a name="introduction"></a>
## Introdução

O Laravel é um framework de backend que oferece todos os recursos de que você precisa para criar aplicações web modernas, como [roteamento](/docs/{{version}}/routing), [validação](/docs/{{version}}/validation), [cache](/docs/{{version}}/cache), [filas](/docs/{{version}}/queues), [armazenamento de arquivos](/docs/{{version}}/filesystem) e muito mais. No entanto, acreditamos que é importante oferecer aos desenvolvedores uma excelente experiência full-stack, incluindo abordagens poderosas para construir o frontend da sua aplicação.

Existem dois modos principais de abordar o desenvolvimento do frontend ao criar uma aplicação com o Laravel, e a abordagem que você escolhe depende de você querer construir seu frontend aproveitando o PHP ou usando frameworks JavaScript como React, Svelte e Vue. Discutiremos as duas opções abaixo para que você possa tomar uma decisão informada sobre a melhor abordagem de desenvolvimento do frontend da sua aplicação.

<a name="using-php"></a>
## Usando PHP

<a name="php-and-blade"></a>
### PHP e Blade

No passado, a maioria das aplicações PHP renderizava HTML no navegador usando templates HTML simples intercalados com instruções `echo` do PHP que exibem dados que foram recuperados de um banco de dados durante a requisição:

```blade
<div>
    <?php foreach ($users as $user): ?>
        Hello, <?php echo $user->name; ?> <br />
    <?php endforeach; ?>
</div>
```

No Laravel, essa abordagem de renderização de HTML ainda pode ser obtida usando [views](/docs/{{version}}/views) e [Blade](/docs/{{version}}/blade). O Blade é uma linguagem de templates extremamente leve que oferece uma sintaxe conveniente e curta para exibir dados, iterar sobre dados e muito mais:

```blade
<div>
    @foreach ($users as $user)
        Hello, {{ $user->name }} <br />
    @endforeach
</div>
```

Ao criar aplicações dessa forma, envios de formulários e outras interações com a página normalmente recebem um documento HTML totalmente novo do servidor e a página inteira é renderizada novamente pelo navegador. Mesmo hoje, muitas aplicações podem ser perfeitamente adequadas para ter seus frontends construídos dessa forma usando templates Blade simples.

<a name="growing-expectations"></a>
#### Expectativas Crescentes

No entanto, à medida que as expectativas dos usuários em relação às aplicações web amadureceram, muitos desenvolvedores sentiram a necessidade de criar frontends mais dinâmicos, com interações mais refinadas. Diante disso, alguns desenvolvedores optam por começar a criar o frontend de suas aplicações usando frameworks JavaScript como React, Svelte e Vue.

Outros, preferindo permanecer na linguagem de backend com a qual estão confortáveis, desenvolveram soluções que permitem a criação de UIs de aplicações web modernas ainda utilizando principalmente a linguagem de backend de sua escolha. Por exemplo, no ecossistema do [Rails](https://rubyonrails.org/), isso impulsionou a criação de bibliotecas como [Turbo](https://turbo.hotwired.dev/) [Hotwire](https://hotwired.dev/) e [Stimulus](https://stimulus.hotwired.dev/).

Dentro do ecossistema do Laravel, a necessidade de criar frontends modernos e dinâmicos utilizando principalmente PHP levou à criação do [Laravel Livewire](https://livewire.laravel.com) e do [Alpine.js](https://alpinejs.dev/).

<a name="livewire"></a>
### Livewire

O [Laravel Livewire](https://livewire.laravel.com) é um framework para criar frontends baseados no Laravel que parecem dinâmicos, modernos e vivos, assim como frontends criados com frameworks JavaScript modernos como React, Svelte e Vue.

Ao usar o Livewire, você criará "componentes" do Livewire que renderizam uma parte discreta da sua UI e expõem métodos e dados que podem ser invocados e com os quais é possível interagir a partir do frontend da sua aplicação. Por exemplo, um componente simples "Counter" pode ser assim:

```php
<?php

use Livewire\Component;

new class extends Component
{
    public $count = 0;

    public function increment()
    {
        $this->count++;
    }
};
?>

<div>
    <button wire:click="increment">+</button>
    <h1>{{ $count }}</h1>
</div>

```

Como você pode ver, o Livewire permite escrever novos atributos HTML como `wire:click` que conectam o frontend e o backend da sua aplicação Laravel. Além disso, você pode renderizar o estado atual do seu componente usando expressões Blade simples.

Para muitos, o Livewire revolucionou o desenvolvimento de frontend com o Laravel, permitindo que permaneçam no conforto do Laravel enquanto constroem aplicações web modernas e dinâmicas. Normalmente, desenvolvedores que usam o Livewire também utilizam o [Alpine.js](https://alpinejs.dev/) para "polvilhar" JavaScript no seu frontend apenas onde é necessário, como para renderizar uma janela de diálogo.

Se você é novo no Laravel, recomendamos se familiarizar com o uso básico de [views](/docs/{{version}}/views) e [Blade](/docs/{{version}}/blade). Em seguida, consulte a [documentação oficial do Laravel Livewire](https://livewire.laravel.com/docs) para aprender como levar sua aplicação ao próximo nível com componentes Livewire interativos.

<a name="php-starter-kits"></a>
### Kits Iniciais

Se você quiser criar seu frontend usando PHP e Livewire, pode aproveitar nosso [kit inicial do Livewire](/docs/{{version}}/starter-kits) para dar um impulso inicial ao desenvolvimento da sua aplicação.

<a name="using-react-svelte-or-vue"></a>
## Usando React, Svelte ou Vue

Embora seja possível criar frontends modernos usando Laravel e Livewire, muitos desenvolvedores ainda preferem aproveitar o poder de um framework JavaScript como React, Svelte ou Vue. Isso permite que os desenvolvedores aproveitem o rico ecossistema de pacotes e ferramentas JavaScript disponíveis via NPM.

No entanto, sem ferramentas adicionais, combinar o Laravel com React, Svelte ou Vue nos obrigaria a resolver uma variedade de problemas complicados, como roteamento no lado do cliente, hidratação de dados e autenticação. O roteamento no lado do cliente é frequentemente simplificado usando frameworks opinativos de React / Svelte / Vue como [Next](https://nextjs.org/) e [Nuxt](https://nuxt.com/); no entanto, a hidratação de dados e a autenticação continuam sendo problemas complicados e trabalhosos de resolver ao combinar um framework de backend como o Laravel com esses frameworks de frontend.

Além disso, os desenvolvedores acabam mantendo dois repositórios de código separados, muitas vezes precisando coordenar manutenção, lançamentos e implantações entre os dois repositórios. Embora esses problemas não sejam intransponíveis, não acreditamos que seja uma forma produtiva ou agradável de desenvolver aplicações.

<a name="inertia"></a>
### Inertia

Felizmente, o Laravel oferece o melhor dos dois mundos. O [Inertia](https://inertiajs.com) conecta sua aplicação Laravel ao seu frontend moderno em React, Svelte ou Vue, permitindo que você crie frontends modernos e completos usando React, Svelte ou Vue enquanto aproveita rotas e controladores do Laravel para roteamento, hidratação de dados e autenticação — tudo dentro de um único repositório de código. Com essa abordagem, você pode desfrutar de todo o poder do Laravel e do React / Svelte / Vue sem prejudicar os recursos de nenhuma das ferramentas.

Depois de instalar o Inertia na sua aplicação Laravel, você escreverá rotas e controladores como de costume. No entanto, em vez de retornar um template Blade do seu controlador, você retornará uma página do Inertia:

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Inertia\Inertia;
use Inertia\Response;

class UserController extends Controller
{
    /**
     * Mostre o perfil de um usuário fornecido
     */
    public function show(string $id): Response
    {
        return Inertia::render('users/show', [
            'user' => User::findOrFail($id)
        ]);
    }
}
```

Uma página do Inertia corresponde a um componente React, Svelte ou Vue, normalmente armazenado no diretório `resources/js/pages` da sua aplicação. Os dados passados à página por meio do método `Inertia::render` serão usados para hidratar as "props" do componente da página:

```jsx
import Layout from '@/layouts/authenticated';
import { Head } from '@inertiajs/react';

export default function Show({ user }) {
    return (
        <Layout>
            <Head title="Welcome" />
            <h1>Welcome</h1>
            <p>Hello {user.name}, welcome to Inertia.</p>
        </Layout>
    )
}
```

Como você pode ver, o Inertia permite que você aproveite todo o poder do React, Svelte ou Vue ao criar seu frontend, ao mesmo tempo em que fornece uma ponte leve entre seu backend baseado no Laravel e seu frontend baseado em JavaScript.

#### Renderização do Lado do Servidor

Se você está preocupado em mergulhar no Inertia porque sua aplicação exige renderização no lado do servidor, não se preocupe. O Inertia oferece [suporte à renderização no lado do servidor](https://inertiajs.com/server-side-rendering). E, ao implantar sua aplicação via [Laravel Cloud](https://cloud.laravel.com) ou [Laravel Forge](https://forge.laravel.com), é muito fácil garantir que o processo de renderização no lado do servidor do Inertia esteja sempre em execução.

<a name="inertia-starter-kits"></a>
### Kits Iniciais

Se você quiser criar seu frontend usando Inertia e React / Svelte / Vue, pode aproveitar nossos [kits iniciais de aplicação React, Svelte ou Vue](/docs/{{version}}/starter-kits) para impulsionar o desenvolvimento da sua aplicação. Todos esses kits iniciais criam a estrutura do fluxo de autenticação de backend e frontend da sua aplicação usando Inertia, React / Svelte / Vue, [Tailwind](https://tailwindcss.com) e [Vite](https://vitejs.dev) para que você possa começar a criar sua próxima grande ideia.

<a name="bundling-assets"></a>
## Empacotando Assets

Independentemente de você optar por desenvolver seu frontend usando Blade e Livewire ou React / Svelte / Vue e Inertia, provavelmente precisará empacotar o CSS da sua aplicação em assets prontos para produção. É claro que, se você optar por criar o frontend da sua aplicação com React, Svelte ou Vue, também precisará empacotar seus componentes em assets JavaScript prontos para o navegador.

Por padrão, o Laravel utiliza o [Vite](https://vitejs.dev) para empacotar seus assets. O Vite oferece tempos de compilação extremamente rápidos e Hot Module Replacement (HMR) quase instantâneo durante o desenvolvimento local. Em todas as novas aplicações Laravel, incluindo aquelas que usam nossos [kits iniciais](/docs/{{version}}/starter-kits), você encontrará um arquivo `vite.config.js` que carrega nosso plugin leve do Laravel para o Vite, que torna o uso do Vite nas aplicações Laravel um prazer.

A maneira mais rápida de começar com Laravel e Vite é iniciar o desenvolvimento da sua aplicação usando [nossos kits iniciais de aplicação](/docs/{{version}}/starter-kits), que dão um impulso inicial à sua aplicação fornecendo a estrutura de autenticação de frontend e backend.

> [!NOTE]
> Para obter documentação mais detalhada sobre o uso do Vite com o Laravel, consulte nossa [documentação dedicada sobre empacotamento e compilação dos seus assets](/docs/{{version}}/vite).
