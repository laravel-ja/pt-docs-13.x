# Empacotamento de Assets (Vite)

- [Introdução](#introduction)
- [Instalação e Configuração](#installation)
  - [Instalando o Node](#installing-node)
  - [Instalando o Vite e o Plugin do Laravel](#installing-vite-and-laravel-plugin)
  - [Configurando o Vite](#configuring-vite)
  - [Carregando Seus Scripts e Estilos](#loading-your-scripts-and-styles)
- [Executando o Vite](#running-vite)
- [Trabalhando com JavaScript](#working-with-scripts)
  - [Aliases](#aliases)
  - [Vue](#vue)
  - [React](#react)
  - [Svelte](#svelte)
  - [Inertia](#inertia)
  - [Processamento de URL](#url-processing)
- [Trabalhando com Folhas de Estilo](#working-with-stylesheets)
- [Trabalhando com Fontes](#working-with-fonts)
  - [Provedores de Fonte](#font-providers)
  - [Fontes Locais](#local-fonts)
  - [Opções de Fonte](#font-options)
- [Trabalhando com Blade e Rotas](#working-with-blade-and-routes)
  - [Processando Assets Estáticos com o Vite](#blade-processing-static-assets)
  - [Atualizando ao Salvar](#blade-refreshing-on-save)
  - [Aliases](#blade-aliases)
- [Pré-carregamento de Assets](#asset-prefetching)
- [URLs Base Personalizadas](#custom-base-urls)
- [Variáveis de Ambiente](#environment-variables)
- [Desativando o Vite nos Testes](#disabling-vite-in-tests)
- [Renderização no Lado do Servidor (SSR)](#ssr)
- [Atributos das Tags Script e Style](#script-and-style-attributes)
  - [Nonce da Content Security Policy (CSP)](#content-security-policy-csp-nonce)
  - [Subresource Integrity (SRI)](#subresource-integrity-sri)
  - [Atributos Arbitrários](#arbitrary-attributes)
- [Personalização Avançada](#advanced-customization)
  - [Cross-Origin Resource Sharing (CORS) do Servidor de Desenvolvimento](#cors)
  - [Corrigindo URLs do Servidor de Desenvolvimento](#correcting-dev-server-urls)

<a name="introduction"></a>
## Introdução

[Vite](https://vitejs.dev) é uma ferramenta moderna de build de frontend que oferece um ambiente de desenvolvimento extremamente rápido e empacota seu código para produção. Ao criar aplicações com o Laravel, você normalmente usará o Vite para empacotar os arquivos CSS e JavaScript da sua aplicação em assets prontos para produção.

O Laravel se integra perfeitamente ao Vite, fornecendo um plugin oficial e uma diretiva Blade para carregar seus assets em desenvolvimento e produção.

<a name="installation"></a>
## Instalação e Configuração

> [!NOTE]
> A documentação a seguir discute como instalar e configurar manualmente o plugin Vite do Laravel. No entanto, os [kits iniciais](/docs/{{version}}/starter-kits) do Laravel já incluem toda essa estrutura e são a maneira mais rápida de começar com o Laravel e o Vite.

<a name="installing-node"></a>
### Instalando o Node

Você deve garantir que o Node.js (16+) e o NPM estejam instalados antes de executar o Vite e o plugin do Laravel:

```shell
node -v
npm -v
```

Você pode instalar facilmente a versão mais recente do Node e do NPM usando instaladores gráficos simples do [site oficial do Node](https://nodejs.org/en/download/). Ou, se estiver usando o [Laravel Sail](https://laravel.com/docs/{{version}}/sail), você pode invocar o Node e o NPM por meio do Sail:

```shell
./vendor/bin/sail node -v
./vendor/bin/sail npm -v
```

<a name="installing-vite-and-laravel-plugin"></a>
### Instalando o Vite e o Plugin do Laravel

Em uma instalação nova do Laravel, você encontrará um arquivo `package.json` na raiz da estrutura de diretórios da sua aplicação. O arquivo `package.json` padrão já inclui tudo o que você precisa para começar a usar o Vite e o plugin do Laravel. Você pode instalar as dependências de frontend da sua aplicação via NPM:

```shell
npm install
```

<a name="configuring-vite"></a>
### Configurando o Vite

O Vite é configurado por meio de um arquivo `vite.config.js` na raiz do seu projeto. Você pode personalizar esse arquivo conforme suas necessidades e também pode instalar quaisquer outros plugins que sua aplicação exija, como `@vitejs/plugin-react`, `@sveltejs/vite-plugin-svelte` ou `@vitejs/plugin-vue`.

O plugin Vite do Laravel exige que você especifique os pontos de entrada da sua aplicação. Eles podem ser arquivos JavaScript ou CSS e incluem linguagens pré-processadas como TypeScript, JSX, TSX e Sass.

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel([
            'resources/css/app.css',
            'resources/js/app.js',
        ]),
    ],
});
```

Se você estiver criando um SPA, incluindo aplicações criadas com Inertia, o Vite funciona melhor sem pontos de entrada de CSS:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel([
            'resources/css/app.css', // [tl! remove]
            'resources/js/app.js',
        ]),
    ],
});
```

Em vez disso, você deve importar seu CSS via JavaScript. Normalmente, isso seria feito no arquivo `resources/js/app.js` da sua aplicação:

```js
import './bootstrap';
import '../css/app.css'; // [tl! add]
```

O plugin do Laravel também suporta múltiplos pontos de entrada e opções avançadas de configuração, como [pontos de entrada SSR](#ssr).

<a name="working-with-a-secure-development-server"></a>
#### Trabalhando com um Servidor de Desenvolvimento Seguro

Se o seu servidor web de desenvolvimento local estiver servindo sua aplicação via HTTPS, você pode encontrar problemas ao se conectar ao servidor de desenvolvimento do Vite.

Se você estiver usando o [Laravel Herd](https://herd.laravel.com) e tiver protegido o site, ou estiver usando o [Laravel Valet](/docs/{{version}}/valet) e tiver executado o [comando secure](/docs/{{version}}/valet#securing-sites) na sua aplicação, o plugin Vite do Laravel detectará e usará automaticamente o certificado TLS gerado para você.

Se você protegeu o site usando um host que não corresponde ao nome do diretório da aplicação, você pode especificar manualmente o host no arquivo `vite.config.js` da sua aplicação:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            detectTls: 'my-app.test', // [tl! add]
        }),
    ],
});
```

Ao usar outro servidor web, você deve gerar um certificado confiável e configurar manualmente o Vite para usar os certificados gerados:

```js
// ...
import fs from 'fs'; // [tl! add]

const host = 'my-app.test'; // [tl! add]

export default defineConfig({
    // ...
    server: { // [tl! add]
        host, // [tl! add]
        hmr: { host }, // [tl! add]
        https: { // [tl! add]
            key: fs.readFileSync(`/path/to/${host}.key`), // [tl! add]
            cert: fs.readFileSync(`/path/to/${host}.crt`), // [tl! add]
        }, // [tl! add]
    }, // [tl! add]
});
```

Se você não conseguir gerar um certificado confiável para o seu sistema, você pode instalar e configurar o [plugin @vitejs/plugin-basic-ssl](https://github.com/vitejs/vite-plugin-basic-ssl). Ao usar certificados não confiáveis, você precisará aceitar o aviso de certificado do servidor de desenvolvimento do Vite no seu navegador, seguindo o link "Local" no seu console ao executar o comando `npm run dev`.

<a name="configuring-hmr-in-sail-on-wsl2"></a>
#### Executando o Servidor de Desenvolvimento no Sail no WSL2

Ao executar o servidor de desenvolvimento do Vite dentro do [Laravel Sail](/docs/{{version}}/sail) no Windows Subsystem for Linux 2 (WSL2), você deve adicionar a seguinte configuração ao seu arquivo `vite.config.js` para garantir que o navegador possa se comunicar com o servidor de desenvolvimento:

```js
// ...

export default defineConfig({
    // ...
    server: { // [tl! add:start]
        hmr: {
            host: 'localhost',
        },
    }, // [tl! add:end]
});
```

Se as alterações nos seus arquivos não estiverem sendo refletidas no navegador enquanto o servidor de desenvolvimento estiver em execução, você também pode precisar configurar a [opção server.watch.usePolling do Vite](https://vitejs.dev/config/server-options.html#server-watch).

<a name="loading-your-scripts-and-styles"></a>
### Carregando Seus Scripts e Estilos

Com os pontos de entrada do Vite configurados, você agora pode referenciá-los em uma diretiva Blade `@vite()` que adiciona ao `<head>` do template raiz da sua aplicação:

```blade
<!DOCTYPE html>
<head>
    {{-- ... --}}

    @vite(['resources/css/app.css', 'resources/js/app.js'])
</head>
```

Se você estiver importando seu CSS via JavaScript, só precisa incluir o ponto de entrada de JavaScript:

```blade
<!DOCTYPE html>
<head>
    {{-- ... --}}

    @vite('resources/js/app.js')
</head>
```

A diretiva `@vite` detectará automaticamente o servidor de desenvolvimento do Vite e injetará o cliente do Vite para habilitar o Hot Module Replacement. No modo de build, a diretiva carregará seus assets compilados e versionados, incluindo qualquer CSS importado.

Se necessário, você também pode especificar o caminho de build dos seus assets compilados ao invocar a diretiva `@vite`:

```blade
<!doctype html>
<head>
    {{-- Given build path is relative to public path. --}}

    @vite('resources/js/app.js', 'vendor/courier/build')
</head>
```

<a name="inline-assets"></a>
#### Assets Inline

Às vezes pode ser necessário incluir o conteúdo bruto dos assets em vez de vincular à URL com versionamento do asset. Por exemplo, você pode precisar incluir o conteúdo do asset diretamente na sua página ao passar conteúdo HTML para um gerador de PDF. Você pode exibir o conteúdo dos assets do Vite usando o método `content` fornecido pela facade `Vite`:

```blade
@use('Illuminate\Support\Facades\Vite')

<!doctype html>
<head>
    {{-- ... --}}

    <style>
        {!! Vite::content('resources/css/app.css') !!}
    </style>
    <script>
        {!! Vite::content('resources/js/app.js') !!}
    </script>
</head>
```

<a name="running-vite"></a>
## Executando o Vite

Existem duas maneiras de executar o Vite. Você pode executar o servidor de desenvolvimento por meio do comando `dev`, que é útil ao desenvolver localmente. O servidor de desenvolvimento detectará automaticamente as alterações nos seus arquivos e as refletirá instantaneamente em qualquer janela do navegador aberta.

Ou, executar o comando `build` versionará e empacotará os assets da sua aplicação e os deixará prontos para implantação em produção:

```shell
# Run the Vite development server...
npm run dev

# Build and version the assets for production...
npm run build
```

Se você estiver executando o servidor de desenvolvimento no [Sail](/docs/{{version}}/sail) no WSL2, talvez precise de algumas opções de [configuração adicional](#configuring-hmr-in-sail-on-wsl2).

<a name="working-with-scripts"></a>
## Trabalhando com JavaScript

<a name="aliases"></a>
### Aliases

Por padrão, o plugin do Laravel fornece um alias comum para ajudar você a começar imediatamente e importar convenientemente os assets da sua aplicação:

```js
{
    '@' => '/resources/js'
}
```

Você pode sobrescrever o alias `'@'` adicionando o seu próprio ao arquivo de configuração `vite.config.js`:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel(['resources/ts/app.tsx']),
    ],
    resolve: {
        alias: {
            '@': '/resources/ts',
        },
    },
});
```

<a name="vue"></a>
### Vue

Se você quiser criar seu frontend usando o framework [Vue](https://vuejs.org/), também precisará instalar o plugin `@vitejs/plugin-vue`:

```shell
npm install --save-dev @vitejs/plugin-vue
```

Em seguida, você pode incluir o plugin no seu arquivo de configuração `vite.config.js`. Existem algumas opções adicionais de que você precisará ao usar o plugin Vue com o Laravel:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
    plugins: [
        laravel(['resources/js/app.js']),
        vue({
            template: {
                transformAssetUrls: {
                    // The Vue plugin will re-write asset URLs, when referenced
                    // in Single File Components, to point to the Laravel web
                    // server. Setting this to `null` allows the Laravel plugin
                    // to instead re-write asset URLs to point to the Vite
                    // server instead.
                    base: null,

                    // The Vue plugin will parse absolute URLs and treat them
                    // as absolute paths to files on disk. Setting this to
                    // `false` will leave absolute URLs un-touched so they can
                    // reference assets in the public directory as expected.
                    includeAbsolute: false,
                },
            },
        }),
    ],
});
```

> [!NOTE]
> Os [kits iniciais](/docs/{{version}}/starter-kits) do Laravel já incluem a configuração adequada do Laravel, Vue e Vite. Esses kits iniciais oferecem a maneira mais rápida de começar com Laravel, Vue e Vite.

<a name="react"></a>
### React

Se você quiser criar seu frontend usando o framework [React](https://reactjs.org/), também precisará instalar o plugin `@vitejs/plugin-react`:

```shell
npm install --save-dev @vitejs/plugin-react
```

Em seguida, você pode incluir o plugin no seu arquivo de configuração `vite.config.js`:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import react from '@vitejs/plugin-react';

export default defineConfig({
    plugins: [
        laravel(['resources/js/app.jsx']),
        react(),
    ],
});
```

Você precisará garantir que quaisquer arquivos que contenham JSX tenham a extensão `.jsx` ou `.tsx`, lembrando de atualizar seu ponto de entrada, se necessário, como [mostrado acima](#configuring-vite).

Você também precisará incluir a diretiva Blade adicional `@viteReactRefresh` ao lado da sua diretiva `@vite` existente.

```blade
@viteReactRefresh
@vite('resources/js/app.jsx')
```

A diretiva `@viteReactRefresh` deve ser chamada antes da diretiva `@vite`.

> [!NOTE]
> Os [kits iniciais](/docs/{{version}}/starter-kits) do Laravel já incluem a configuração adequada do Laravel, React e Vite. Esses kits iniciais oferecem a maneira mais rápida de começar com Laravel, React e Vite.

<a name="svelte"></a>
### Svelte

Se você quiser criar seu frontend usando o framework [Svelte](https://svelte.dev/), também precisará instalar o plugin `@sveltejs/vite-plugin-svelte`:

```shell
npm install --save-dev @sveltejs/vite-plugin-svelte
```

Em seguida, você pode incluir o plugin no seu arquivo de configuração `vite.config.js`.

```js
import { svelte } from '@sveltejs/vite-plugin-svelte';
import laravel from 'laravel-vite-plugin';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [
    laravel({
      input: ['resources/js/app.ts'],
      ssr: 'resources/js/ssr.ts',
      refresh: true,
    }),
    svelte(),
  ],
});
```

> [!NOTE]
> Os [kits iniciais](/docs/{{version}}/starter-kits) do Laravel já incluem a configuração adequada do Laravel, Svelte e Vite. Esses kits iniciais oferecem a maneira mais rápida de começar com Laravel, Svelte e Vite.

<a name="inertia"></a>
### Inertia

O plugin Vite do Laravel fornece uma função conveniente `resolvePageComponent` para ajudar você a resolver os componentes de página do Inertia. Abaixo está um exemplo da função auxiliar em uso com o Vue 3; no entanto, você também pode utilizar a função em outros frameworks, como React ou Svelte:

```js
import { createApp, h } from 'vue';
import { createInertiaApp } from '@inertiajs/vue3';
import { resolvePageComponent } from 'laravel-vite-plugin/inertia-helpers';

createInertiaApp({
  resolve: (name) => resolvePageComponent(`./Pages/${name}.vue`, import.meta.glob('./Pages/**/*.vue')),
  setup({ el, App, props, plugin }) {
    createApp({ render: () => h(App, props) })
      .use(plugin)
      .mount(el)
  },
});
```

Se você estiver usando o recurso de code splitting do Vite com o Inertia, recomendamos configurar o [pré-carregamento de assets](#asset-prefetching).

> [!NOTE]
> Os [kits iniciais](/docs/{{version}}/starter-kits) do Laravel já incluem a configuração adequada do Laravel, Inertia e Vite. Esses kits iniciais oferecem a maneira mais rápida de começar com Laravel, Inertia e Vite.

<a name="url-processing"></a>
### Processamento de URL

Ao usar o Vite e referenciar assets no HTML, CSS ou JS da sua aplicação, há algumas ressalvas a considerar. Primeiro, se você referenciar assets com um caminho absoluto, o Vite não incluirá o asset no build; portanto, você deve garantir que o asset esteja disponível no seu diretório público. Você deve evitar o uso de caminhos absolutos ao usar um [ponto de entrada de CSS dedicado](#configuring-vite), porque, durante o desenvolvimento, os navegadores tentarão carregar esses caminhos a partir do servidor de desenvolvimento do Vite, onde o CSS está hospedado, em vez do seu diretório público.

Ao referenciar caminhos relativos de assets, você deve lembrar que os caminhos são relativos ao arquivo onde são referenciados. Quaisquer assets referenciados por meio de um caminho relativo serão reescritos, versionados e empacotados pelo Vite.

Considere a seguinte estrutura de projeto:

```text
public/
  taylor.png
resources/
  js/
    Pages/
      Welcome.vue
  images/
    abigail.png
```

O exemplo a seguir demonstra como o Vite tratará URLs relativas e absolutas:

```html
<!-- Este asset não é tratado pelo Vite e não será incluído no build-->
<img src="/taylor.png">

<!-- This asset will be re-written, versioned, and bundled by Vite -->
<img src="../../images/abigail.png">
```

<a name="working-with-stylesheets"></a>
## Trabalhando com Folhas de Estilo

> [!NOTE]
> Os [kits iniciais](/docs/{{version}}/starter-kits) do Laravel já incluem a configuração adequada do Tailwind e do Vite. Ou, se você quiser usar o Tailwind e o Laravel sem usar um dos nossos kits iniciais, consulte o [guia de instalação do Tailwind para Laravel](https://tailwindcss.com/docs/guides/laravel).

Todas as aplicações Laravel já incluem o Tailwind e um arquivo `vite.config.js` devidamente configurado. Portanto, você só precisa iniciar o servidor de desenvolvimento do Vite ou executar o comando Composer `dev`, que iniciará os servidores de desenvolvimento do Laravel e do Vite:

```shell
composer run dev
```

O CSS da sua aplicação pode ser colocado dentro do arquivo `resources/css/app.css`.

<a name="working-with-fonts"></a>
## Trabalhando com Fontes

O plugin Vite do Laravel pode servir fontes otimizadas e hospedadas na própria aplicação. Quando as fontes são configuradas, o plugin resolve os arquivos de fonte solicitados, os emite como assets do Vite, gera o CSS das fontes e escreve um manifesto de fontes que pode ser consumido pela diretiva [`@fonts`](/docs/{{version}}/blade#fonts) do Blade.

Para configurar fontes, importe uma ou mais funções auxiliares de provedor de `laravel-vite-plugin/fonts` e adicione-as à opção `fonts` do plugin do Laravel:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import { google } from 'laravel-vite-plugin/fonts';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            fonts: [
                google('Inter', {
                    alias: 'sans',
                    weights: [400, 500, 600, 700],
                    styles: ['normal', 'italic'],
                    subsets: ['latin'],
                    display: 'swap',
                    preload: [
                        { weight: 400 },
                        { weight: 700 },
                    ],
                    fallbacks: ['system-ui', 'sans-serif'],
                }),
            ],
        }),
    ],
});
```

Neste exemplo, a fonte `Inter` estará disponível por meio do alias `sans`. O plugin gerará uma variável CSS `--font-sans` e uma classe utilitária `.font-sans` que aplica a pilha de fontes gerada.

<a name="font-providers"></a>
### Provedores de Fonte

O plugin Vite do Laravel inclui funções auxiliares de provedor para Google Fonts, Bunny Fonts, Fontsource e fontes locais:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import { bunny, fontsource, google, local } from 'laravel-vite-plugin/fonts';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            fonts: [
                google('Inter', { alias: 'sans' }),
                bunny('Figtree', { alias: 'body' }),
                fontsource('JetBrains Mono', { alias: 'mono' }),
                local('Brand Sans', {
                    alias: 'brand',
                    src: 'resources/fonts/brand-sans',
                }),
            ],
        }),
    ],
});
```

O provedor `fontsource` lê fontes de um pacote Fontsource instalado. Por padrão, o nome do pacote é derivado da família da fonte, como `@fontsource/jetbrains-mono`. Se sua aplicação usar um nome de pacote diferente, você pode especificá-lo usando a opção `package`.

<a name="local-fonts"></a>
### Fontes Locais

Ao usar fontes locais, a opção `src` pode apontar para um único arquivo de fonte, um diretório ou um padrão glob. O plugin descobrirá os arquivos de fonte suportados e inferirá seu peso e estilo a partir dos nomes dos arquivos:

```js
local('Brand Sans', {
    alias: 'brand',
    src: 'resources/fonts/brand-sans/*.woff2',
})
```

Se você precisar de controle total sobre as variantes disponíveis, você pode defini-las explicitamente usando a opção `variants`:

```js
local('Brand Sans', {
    alias: 'brand',
    variants: [
        { src: 'resources/fonts/BrandSans-Regular.woff2', weight: 400 },
        { src: 'resources/fonts/BrandSans-Italic.woff2', weight: 400, style: 'italic' },
        { src: ['resources/fonts/BrandSans-Bold.woff2', 'resources/fonts/BrandSans-Bold.ttf'], weight: 700 },
    ],
})
```

<a name="font-options"></a>
### Opções de Fonte

Dependendo do provedor, as definições de fonte podem aceitar várias opções que permitem personalizar o CSS de fonte gerado:

<div class="content-list" markdown="1">

- `alias` define o nome usado pela diretiva `@fonts` do Blade e, por padrão, usa um slug da família da fonte.
- `variable` define a variável CSS gerada e, por padrão, usa `--font-{alias}`.
- `weights` define os pesos de fonte remotos ou do Fontsource que devem ser resolvidos e, por padrão, usa `[400]`.
- `styles` define os estilos de fonte remotos ou do Fontsource que devem ser resolvidos e, por padrão, usa `['normal']`.
- `subsets` define os subconjuntos de fonte remotos ou do Fontsource que devem ser resolvidos e, por padrão, usa `['latin']`.
- `display` define o valor de `font-display` e, por padrão, usa `swap`.
- `preload` controla quais variantes de fonte WOFF2 devem ser pré-carregadas. Esta opção pode ser `true`, `false` ou um array de seletores `{ weight, style }`.
- `fallbacks` define fontes fallback adicionais que devem ser acrescentadas à pilha de fontes gerada.
- `optimizedFallbacks` tenta gerar faces de fonte fallback com ajuste de métricas usando o pacote opcional `fontaine` e, por padrão, usa `true`.

</div>

Fallbacks otimizados exigem o pacote `fontaine`, que não é instalado por padrão. Se você quiser que o Laravel gere faces de fonte fallback com ajuste de métricas, você deve instalar o `fontaine` como dependência de desenvolvimento:

```shell
npm install --save-dev fontaine
```

Se o `fontaine` não estiver instalado ou não conseguir ler um arquivo de fonte, o Laravel ignorará o fallback otimizado dessa fonte e continuará usando quaisquer fontes configuradas por meio da opção `fallbacks`.

As fontes locais são resolvidas a partir das opções `src` ou `variants` descritas acima, em vez de usar `weights`, `styles` e `subsets`.

<a name="working-with-blade-and-routes"></a>
## Trabalhando com Blade e Rotas

<a name="blade-processing-static-assets"></a>
### Processando Assets Estáticos com o Vite

Ao referenciar assets no seu JavaScript ou CSS, o Vite os processa e versiona automaticamente. Além disso, ao criar aplicações baseadas em Blade, o Vite também pode processar e versionar assets estáticos que você referencia somente em templates Blade.

No entanto, para isso, você precisa informar ao Vite sobre seus assets, especificando-os na opção `assets` do plugin. Esta opção destina-se a arquivos estáticos que você quer referenciar diretamente com `Vite::asset`. Se você quiser que o Laravel gere o CSS das fontes e links de pré-carregamento, use a [opção `fonts`](#working-with-fonts) em vez disso.

Por exemplo, se você quiser processar e versionar todas as imagens armazenadas em `resources/images` e todas as fontes armazenadas em `resources/fonts`, você deve adicionar o seguinte à sua configuração do Vite:

```js
laravel({
    input: 'resources/js/app.js',
    assets: ['resources/images/**', 'resources/fonts/**'],
})
```

Esses assets agora serão processados pelo Vite ao executar `npm run build`. Em seguida, você pode referenciar esses assets em templates Blade usando o método `Vite::asset`, que retornará a URL com versionamento para um determinado asset:

```blade
<img src="{{ Vite::asset('resources/images/logo.png') }}">
```

> [!NOTE]
> Antes da versão 3 do plugin Vite do Laravel, os assets estáticos precisavam ser importados no ponto de entrada da sua aplicação usando `import.meta.glob`. A opção `assets` foi introduzida devido a alterações no Vite 8.

<a name="blade-refreshing-on-save"></a>
### Atualizando ao Salvar

Quando sua aplicação é construída usando renderização tradicional no lado do servidor com Blade, o Vite pode melhorar seu fluxo de trabalho de desenvolvimento atualizando automaticamente o navegador quando você faz alterações nos arquivos de view da sua aplicação. Para começar, você pode simplesmente especificar a opção `refresh` como `true`.

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            refresh: true,
        }),
    ],
});
```

Quando a opção `refresh` é `true`, salvar arquivos nos seguintes diretórios fará o navegador recarregar a página inteira enquanto você executa `npm run dev`:

- `app/Livewire/**`
- `app/View/Components/**`
- `lang/**`
- `resources/lang/**`
- `resources/views/**`
- `routes/**`

Monitorar o diretório `routes/**` é útil se você estiver utilizando [Ziggy](https://github.com/tighten/ziggy) para gerar links de rota dentro do frontend da sua aplicação.

Se esses caminhos padrão não atenderem às suas necessidades, você pode especificar sua própria lista de caminhos para monitorar:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            refresh: ['resources/views/**'],
        }),
    ],
});
```

Por baixo dos panos, o plugin Vite do Laravel usa o pacote [vite-plugin-full-reload](https://github.com/ElMassimo/vite-plugin-full-reload), que oferece algumas opções avançadas de configuração para ajustar o comportamento desse recurso. Se você precisar desse nível de personalização, você pode fornecer uma definição `config`:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            refresh: [{
                paths: ['path/to/watch/**'],
                config: { delay: 300 }
            }],
        }),
    ],
});
```

<a name="blade-aliases"></a>
### Aliases

É comum em aplicações JavaScript [criar aliases](#aliases) para diretórios referenciados regularmente. Mas você também pode criar aliases para usar no Blade usando o método `macro` na classe `Illuminate\Support\Facades\Vite`. Normalmente, "macros" devem ser definidas dentro do método `boot` de um [service provider](/docs/{{version}}/providers):

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Vite::macro('image', fn (string $asset) => $this->asset("resources/images/{$asset}"));
}
```

Depois que uma macro é definida, ela pode ser invocada dentro dos seus templates. Por exemplo, podemos usar a macro `image` definida acima para referenciar um asset localizado em `resources/images/logo.png`:

```blade
<img src="{{ Vite::image('logo.png') }}" alt="Laravel Logo">
```

<a name="asset-prefetching"></a>
## Pré-carregamento de Assets

Ao criar um SPA usando o recurso de code splitting do Vite, os assets necessários são buscados em cada navegação de página. Esse comportamento pode levar a uma renderização de UI atrasada. Se isso for um problema para o framework de frontend da sua escolha, o Laravel oferece a capacidade de pré-carregar seus assets JavaScript e CSS na carga inicial da página.

Você pode instruir o Laravel a pré-carregar seus assets invocando o método `Vite::prefetch` no método `boot` de um [service provider](/docs/{{version}}/providers):

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Vite;
use Illuminate\Support\ServiceProvider;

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
        Vite::prefetch(concurrency: 3);
    }
}
```

No exemplo acima, os assets serão pré-carregados com um máximo de `3` downloads simultâneos em cada carregamento de página. Você pode modificar a simultaneidade para atender às necessidades da sua aplicação ou não especificar limite de simultaneidade, caso a aplicação deva baixar todos os assets de uma vez:

```php
/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Vite::prefetch();
}
```

Por padrão, o pré-carregamento começará quando o [evento _load_ da página](https://developer.mozilla.org/en-US/docs/Web/API/Window/load_event) for disparado. Se você quiser personalizar quando o pré-carregamento começa, você pode especificar um evento que o Vite escutará:

```php
/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Vite::prefetch(event: 'vite:prefetch');
}
```

Dado o código acima, o pré-carregamento agora começará quando você despachar manualmente o evento `vite:prefetch` no objeto `window`. Por exemplo, você poderia fazer o pré-carregamento começar três segundos após o carregamento da página:

```html
<script>
    addEventListener('load', () => setTimeout(() => {
        dispatchEvent(new Event('vite:prefetch'))
    }, 3000))
</script>
```

<a name="custom-base-urls"></a>
## URLs Base Personalizadas

Se seus assets compilados pelo Vite forem implantados em um domínio separado da sua aplicação, como por meio de uma CDN, você deve especificar a variável de ambiente `ASSET_URL` dentro do arquivo `.env` da sua aplicação:

```env
ASSET_URL=https://cdn.example.com
```

Depois de configurar a URL do asset, todas as URLs reescritas para seus assets serão prefixadas com o valor configurado:

```text
https://cdn.example.com/build/assets/app.9dce8d17.js
```

Lembre-se de que [URLs absolutas não são reescritas pelo Vite](#url-processing), portanto, não serão prefixadas.

<a name="environment-variables"></a>
## Variáveis de Ambiente

Você pode injetar variáveis de ambiente no seu JavaScript prefixando-as com `VITE_` no arquivo `.env` da sua aplicação:

```env
VITE_SENTRY_DSN_PUBLIC=http://example.com
```

Você pode acessar as variáveis de ambiente injetadas por meio do objeto `import.meta.env`:

```js
import.meta.env.VITE_SENTRY_DSN_PUBLIC
```

<a name="disabling-vite-in-tests"></a>
## Desativando o Vite nos Testes

A integração do Vite com o Laravel tentará resolver seus assets enquanto seus testes são executados, o que exige que você execute o servidor de desenvolvimento do Vite ou compile seus assets.

Se você preferir simular o Vite durante os testes, você pode chamar o método `withoutVite`, disponível para quaisquer testes que estendam a classe `TestCase` do Laravel:

```php tab=Pest
test('without vite example', function () {
    $this->withoutVite();

    // ...
});
```

```php tab=PHPUnit
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_without_vite_example(): void
    {
        $this->withoutVite();

        // ...
    }
}
```

Se você quiser desativar o Vite para todos os testes, você pode chamar o método `withoutVite` a partir do método `setUp` da sua classe `TestCase` base:

```php
<?php

namespace Tests;

use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

abstract class TestCase extends BaseTestCase
{
    protected function setUp(): void// [tl! add:start]
    {
        parent::setUp();

        $this->withoutVite();
    }// [tl! add:end]
}
```

<a name="ssr"></a>
## Renderização no Lado do Servidor (SSR)

O plugin Vite do Laravel torna simples configurar a renderização no lado do servidor com o Vite. Para começar, crie um ponto de entrada SSR em `resources/js/ssr.js` e especifique o ponto de entrada passando uma opção de configuração para o plugin do Laravel:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            ssr: 'resources/js/ssr.js',
        }),
    ],
});
```

Para garantir que você não esqueça de reconstruir o ponto de entrada SSR, recomendamos complementar o script "build" no `package.json` da sua aplicação para criar seu build SSR:

```json
"scripts": {
     "dev": "vite",
     "build": "vite build" // [tl! remove]
     "build": "vite build && vite build --ssr" // [tl! add]
}
```

Em seguida, para construir e iniciar o servidor SSR, você pode executar os seguintes comandos:

```shell
npm run build
node bootstrap/ssr/ssr.js
```

Se você estiver usando [SSR com Inertia](https://inertiajs.com/server-side-rendering), você pode, em vez disso, usar o comando Artisan `inertia:start-ssr` para iniciar o servidor SSR:

```shell
php artisan inertia:start-ssr
```

> [!NOTE]
> Os [kits iniciais](/docs/{{version}}/starter-kits) do Laravel já incluem a configuração adequada do Laravel, Inertia SSR e Vite. Esses kits iniciais oferecem a maneira mais rápida de começar com Laravel, Inertia SSR e Vite.

<a name="script-and-style-attributes"></a>
## Atributos das Tags Script e Style

<a name="content-security-policy-csp-nonce"></a>
### Nonce da Content Security Policy (CSP)

Se você quiser incluir um [atributo nonce](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/nonce) nas suas tags script e style como parte da sua [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP), você pode gerar ou especificar um nonce usando o método `useCspNonce` dentro de um [middleware](/docs/{{version}}/middleware) personalizado:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Vite;
use Symfony\Component\HttpFoundation\Response;

class AddContentSecurityPolicyHeaders
{
    /**
     * Manipular uma requisição recebida
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        Vite::useCspNonce();

        return $next($request)->withHeaders([
            'Content-Security-Policy' => "script-src 'nonce-".Vite::cspNonce()."'",
        ]);
    }
}
```

Depois de invocar o método `useCspNonce`, o Laravel incluirá automaticamente os atributos `nonce` em todas as tags script e style geradas.

Se você precisar especificar o nonce em outro lugar, incluindo a [diretiva `@route` do Ziggy](https://github.com/tighten/ziggy#using-routes-with-a-content-security-policy) incluída com os [kits iniciais](/docs/{{version}}/starter-kits) do Laravel, você pode recuperá-lo usando o método `cspNonce`:

```blade
@routes(nonce: Vite::cspNonce())
```

Se você já tiver um nonce que deseja que o Laravel use, você pode passá-lo para o método `useCspNonce`:

```php
Vite::useCspNonce($nonce);
```

<a name="subresource-integrity-sri"></a>
### Subresource Integrity (SRI)

Se o manifesto do seu Vite incluir hashes de `integrity` para seus assets, o Laravel adicionará automaticamente o atributo `integrity` a quaisquer tags script e style que gerar, a fim de aplicar a [Subresource Integrity](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity). Por padrão, o Vite não inclui o hash `integrity` no seu manifesto, mas você pode habilitá-lo instalando o plugin NPM [vite-plugin-manifest-sri](https://www.npmjs.com/package/vite-plugin-manifest-sri):

```shell
npm install --save-dev vite-plugin-manifest-sri
```

Em seguida, você pode habilitar este plugin no seu arquivo `vite.config.js`:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import manifestSRI from 'vite-plugin-manifest-sri';// [tl! add]

export default defineConfig({
    plugins: [
        laravel({
            // ...
        }),
        manifestSRI(),// [tl! add]
    ],
});
```

Se necessário, você também pode personalizar a chave do manifesto onde o hash de integridade pode ser encontrado:

```php
use Illuminate\Support\Facades\Vite;

Vite::useIntegrityKey('custom-integrity-key');
```

Se você quiser desativar completamente essa detecção automática, você pode passar `false` para o método `useIntegrityKey`:

```php
Vite::useIntegrityKey(false);
```

<a name="arbitrary-attributes"></a>
### Atributos Arbitrários

Se você precisar incluir atributos adicionais nas suas tags script e style, como o atributo [data-turbo-track](https://turbo.hotwired.dev/handbook/drive#reloading-when-assets-change), você pode especificá-los por meio dos métodos `useScriptTagAttributes` e `useStyleTagAttributes`. Normalmente, esses métodos devem ser invocados a partir de um [service provider](/docs/{{version}}/providers):

```php
use Illuminate\Support\Facades\Vite;

Vite::useScriptTagAttributes([
    'data-turbo-track' => 'reload', // Specify a value for the attribute...
    'async' => true, // Specify an attribute without a value...
    'integrity' => false, // Exclude an attribute that would otherwise be included...
]);

Vite::useStyleTagAttributes([
    'data-turbo-track' => 'reload',
]);
```

Se você precisar adicionar atributos condicionalmente, você pode passar um callback que receberá o caminho de origem do asset, sua URL, seu chunk do manifesto e todo o manifesto:

```php
use Illuminate\Support\Facades\Vite;

Vite::useScriptTagAttributes(fn (string $src, string $url, array|null $chunk, array|null $manifest) => [
    'data-turbo-track' => $src === 'resources/js/app.js' ? 'reload' : false,
]);

Vite::useStyleTagAttributes(fn (string $src, string $url, array|null $chunk, array|null $manifest) => [
    'data-turbo-track' => $chunk && $chunk['isEntry'] ? 'reload' : false,
]);
```

> [!WARNING]
> Os argumentos `$chunk` e `$manifest` serão `null` enquanto o servidor de desenvolvimento do Vite estiver em execução.

<a name="advanced-customization"></a>
## Personalização Avançada

Por padrão, o plugin Vite do Laravel usa convenções sensatas que devem funcionar para a maioria das aplicações; no entanto, às vezes você pode precisar personalizar o comportamento do Vite. Para habilitar opções adicionais de personalização, oferecemos os seguintes métodos e opções que podem ser usados no lugar da diretiva Blade `@vite`:

```blade
<!doctype html>
<head>
    {{-- ... --}}

    {{
        Vite::useHotFile(storage_path('vite.hot')) // Customize the "hot" file...
            ->useBuildDirectory('bundle') // Customize the build directory...
            ->useManifestFilename('assets.json') // Customize the manifest filename...
            ->withEntryPoints(['resources/js/app.js']) // Specify the entry points...
            ->createAssetPathsUsing(function (string $path, ?bool $secure) { // Customize the backend path generation for built assets...
                return "https://cdn.example.com/{$path}";
            })
    }}
</head>
```

Dentro do arquivo `vite.config.js`, você deve então especificar a mesma configuração:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            hotFile: 'storage/vite.hot', // Customize the "hot" file...
            buildDirectory: 'bundle', // Customize the build directory...
            input: ['resources/js/app.js'], // Especificar os pontos de entrada
        }),
    ],
    build: {
      manifest: 'assets.json', // Customize the manifest filename...
    },
});
```

<a name="cors"></a>
### Cross-Origin Resource Sharing (CORS) do Servidor de Desenvolvimento

Se você estiver enfrentando problemas de Cross-Origin Resource Sharing (CORS) no navegador ao buscar assets do servidor de desenvolvimento do Vite, talvez precise conceder ao seu origin personalizado acesso ao servidor de desenvolvimento. O Vite combinado com o plugin do Laravel permite os seguintes origins sem nenhuma configuração adicional:

- `::1`
- `127.0.0.1`
- `localhost`
- `*.test`
- `*.localhost`
- `APP_URL` no `.env` do projeto

A maneira mais fácil de permitir um origin personalizado para o seu projeto é garantir que a variável de ambiente `APP_URL` da sua aplicação corresponda ao origin que você está visitando no navegador. Por exemplo, se você estiver visitando `https://my-app.laravel`, você deve atualizar seu `.env` para corresponder:

```env
APP_URL=https://my-app.laravel
```

Se você precisar de um controle mais granular sobre os origins, como suportar múltiplos origins, você deve utilizar a [configuração CORS integrada abrangente e flexível do servidor do Vite](https://vite.dev/config/server-options.html#server-cors). Por exemplo, você pode especificar múltiplos origins na opção de configuração `server.cors.origin` no arquivo `vite.config.js` do projeto:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            refresh: true,
        }),
    ],
    server: {  // [tl! add]
        cors: {  // [tl! add]
            origin: [  // [tl! add]
                'https://backend.laravel',  // [tl! add]
                'http://admin.laravel:8566',  // [tl! add]
            ],  // [tl! add]
        },  // [tl! add]
    },  // [tl! add]
});
```

Você também pode incluir padrões de regex, o que pode ser útil se você quiser permitir todos os origins para um determinado domínio de topo, como `*.laravel`:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            refresh: true,
        }),
    ],
    server: {  // [tl! add]
        cors: {  // [tl! add]
            origin: [ // [tl! add]
                // Supports: SCHEME://DOMAIN.laravel[:PORT] [tl! add]
                /^https?:\/\/.*\.laravel(:\d+)?$/, //[tl! add]
            ], // [tl! add]
        }, // [tl! add]
    }, // [tl! add]
});
```

<a name="correcting-dev-server-urls"></a>
### Corrigindo URLs do Servidor de Desenvolvimento

Alguns plugins dentro do ecossistema Vite assumem que URLs que começam com uma barra sempre apontarão para o servidor de desenvolvimento do Vite. No entanto, devido à natureza da integração com o Laravel, isso não é o caso.

Por exemplo, o plugin `vite-imagetools` gera URLs como as seguintes enquanto o Vite está servindo seus assets:

```html
<img src="/@imagetools/f0b2f404b13f052c604e632f2fb60381bf61a520">
```

O plugin `vite-imagetools` está esperando que a URL de saída seja interceptada pelo Vite e que o plugin possa então lidar com todas as URLs que começam com `/@imagetools`. Se você estiver usando plugins que esperam esse comportamento, será necessário corrigir manualmente as URLs. Você pode fazer isso no seu arquivo `vite.config.js` usando a opção `transformOnServe`.

Neste exemplo específico, prefixaremos a URL do servidor de desenvolvimento a todas as ocorrências de `/@imagetools` dentro do código gerado:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import { imagetools } from 'vite-imagetools';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            transformOnServe: (code, devServerUrl) => code.replaceAll('/@imagetools', devServerUrl+'/@imagetools'),
        }),
        imagetools(),
    ],
});
```

Agora, enquanto o Vite estiver servindo assets, ele gerará URLs que apontam para o servidor de desenvolvimento do Vite:

```html
- <img src="/@imagetools/f0b2f404b13f052c604e632f2fb60381bf61a520"><!-- [tl! remove] -->
+ <img src="http://[::1]:5173/@imagetools/f0b2f404b13f052c604e632f2fb60381bf61a520"><!-- [tl! add] -->
```
