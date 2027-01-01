# Broadcasting

- [Introdução](#introduction)
- [Início Rápido](#quickstart)
- [Instalação no Lado do Servidor](#server-side-installation)
    - [Reverb](#reverb)
    - [Pusher Channels](#pusher-channels)
    - [Ably](#ably)
    - [Mercure](#mercure)
- [Instalação no Lado do Cliente](#client-side-installation)
    - [Reverb](#client-reverb)
    - [Pusher Channels](#client-pusher-channels)
    - [Ably](#client-ably)
    - [Mercure](#client-mercure)
- [Visão Geral dos Conceitos](#concept-overview)
    - [Usando um Aplicativo de Exemplo](#using-example-application)
- [Definindo Eventos de Broadcast](#defining-broadcast-events)
    - [Nome do Broadcast](#broadcast-name)
    - [Dados do Broadcast](#broadcast-data)
    - [Fila do Broadcast](#broadcast-queue)
    - [Condições do Broadcast](#broadcast-conditions)
    - [Broadcasting e Transações de Banco de Dados](#broadcasting-and-database-transactions)
- [Autorizando Canais](#authorizing-channels)
    - [Definindo Callbacks de Autorização](#defining-authorization-callbacks)
    - [Definindo Classes de Canal](#defining-channel-classes)
- [Transmitindo Eventos](#broadcasting-events)
    - [Somente para Outros](#only-to-others)
    - [Personalizando a Conexão](#customizing-the-connection)
    - [Eventos Anônimos](#anonymous-events)
    - [Resgatando Broadcasts](#rescuing-broadcasts)
- [Recebendo Broadcasts](#receiving-broadcasts)
    - [Escutando Eventos](#listening-for-events)
    - [Saindo de um Canal](#leaving-a-channel)
    - [Namespaces](#namespaces)
    - [Usando React, Vue ou Svelte](#using-react-or-vue)
- [Canais de Presença](#presence-channels)
    - [Autorizando Canais de Presença](#authorizing-presence-channels)
    - [Entrando em Canais de Presença](#joining-presence-channels)
    - [Transmitindo para Canais de Presença](#broadcasting-to-presence-channels)
- [Canais Privados Criptografados](#encrypted-private-channels)
- [Broadcast de Modelos](#model-broadcasting)
    - [Convenções de Broadcast de Modelos](#model-broadcasting-conventions)
    - [Escutando Broadcasts de Modelos](#listening-for-model-broadcasts)
- [Eventos do Cliente](#client-events)
- [Notificações](#notifications)

<a name="introduction"></a>
## Introdução

Em muitas aplicações web modernas, WebSockets são usados para implementar interfaces de usuário em tempo real, que são atualizadas continuamente. Quando alguns dados são atualizados no servidor, uma mensagem é normalmente enviada por uma conexão WebSocket para ser tratada pelo cliente. Os WebSockets oferecem uma alternativa mais eficiente a consultar continuamente o servidor da sua aplicação em busca de mudanças nos dados que devem ser refletidas na sua interface.

Por exemplo, imagine que a sua aplicação consiga exportar os dados de um usuário para um arquivo CSV e enviá-lo por e-mail para ele. No entanto, criar esse arquivo CSV leva vários minutos, então você opta por criar e enviar o CSV dentro de um [job enfileirado](/docs/{{version}}/queues). Quando o CSV tiver sido criado e enviado por e-mail ao usuário, podemos usar o broadcasting de eventos para despachar um evento `App\Events\UserDataExported` que será recebido pelo JavaScript da nossa aplicação. Assim que o evento for recebido, podemos exibir uma mensagem ao usuário de que seu CSV foi enviado por e-mail, sem que ele precise atualizar a página.

Para ajudar você a construir esses tipos de recurso, o Laravel facilita o "broadcast" dos seus [eventos](/docs/{{version}}/events) do Laravel no lado do servidor por uma conexão WebSocket. Fazer broadcast dos seus eventos do Laravel permite compartilhar os mesmos nomes de evento e dados entre a sua aplicação Laravel no lado do servidor e a sua aplicação JavaScript no lado do cliente.

Os conceitos centrais por trás do broadcasting são simples: os clientes se conectam a canais nomeados no frontend, enquanto a sua aplicação Laravel faz broadcast de eventos para esses canais no backend. Esses eventos podem conter quaisquer dados adicionais que você queira disponibilizar para o frontend.

<a name="supported-drivers"></a>
#### Drivers Suportados

Por padrão, o Laravel inclui quatro drivers de broadcasting no lado do servidor para você escolher: [Laravel Reverb](https://reverb.laravel.com), [Pusher Channels](https://pusher.com/channels), [Ably](https://ably.com) e [Mercure](https://mercure.rocks).

> [!NOTE]
> Antes de mergulhar no broadcasting de eventos, certifique-se de ter lido a documentação do Laravel sobre [eventos e listeners](/docs/{{version}}/events).

<a name="quickstart"></a>
## Início Rápido

Por padrão, o broadcasting não está habilitado em novas aplicações Laravel. Você pode habilitar o broadcasting usando o comando Artisan `install:broadcasting`:

```shell
php artisan install:broadcasting
```

O comando `install:broadcasting` solicitará o serviço de broadcasting de eventos que você gostaria de usar. Além disso, ele criará o arquivo de configuração `config/broadcasting.php` e o arquivo `routes/channels.php`, onde você pode registrar as rotas e callbacks de autorização de broadcast da sua aplicação.

O Laravel suporta vários drivers de broadcast prontos para uso: [Laravel Reverb](/docs/{{version}}/reverb), [Pusher Channels](https://pusher.com/channels), [Ably](https://ably.com), [Mercure](https://mercure.rocks) e um driver `log` para desenvolvimento local e depuração. Além disso, um driver `null` é incluído, o que permite desabilitar o broadcasting durante os testes. Um exemplo de configuração é incluído para cada um desses drivers no arquivo de configuração `config/broadcasting.php`.

Toda a configuração de broadcasting de eventos da sua aplicação é armazenada no arquivo de configuração `config/broadcasting.php`. Não se preocupe se esse arquivo não existir na sua aplicação; ele será criado quando você executar o comando Artisan `install:broadcasting`.

<a name="quickstart-next-steps"></a>
#### Próximos Passos

Assim que você tiver habilitado o broadcasting de eventos, estará pronto para aprender mais sobre [definir eventos de broadcast](#defining-broadcast-events) e [escutar eventos](#listening-for-events). Se você estiver usando os [starter kits](/docs/{{version}}/starter-kits) do Laravel para React, Vue ou Svelte, você pode escutar eventos usando o [hook `useEcho`](#using-react-or-vue) do Echo.

> [!NOTE]
> Antes de fazer broadcast de qualquer evento, você deve primeiro configurar e executar um [worker de fila](/docs/{{version}}/queues). Todo o broadcasting de eventos é feito por meio de jobs enfileirados, para que o tempo de resposta da sua aplicação não seja seriamente afetado pelos eventos transmitidos. O driver Mercure é uma exceção, pois ele [faz broadcast de eventos de forma síncrona](#mercure-synchronous-broadcasting) por padrão.

<a name="server-side-installation"></a>
## Instalação no Lado do Servidor

Para começar a usar o broadcasting de eventos do Laravel, precisamos fazer alguma configuração dentro da aplicação Laravel, além de instalar alguns pacotes.

O broadcasting de eventos é realizado por um driver de broadcasting no lado do servidor que faz broadcast dos seus eventos do Laravel para que o Laravel Echo (uma biblioteca JavaScript) possa recebê-los no cliente do navegador. Não se preocupe — guiaremos você por cada etapa do processo de instalação, passo a passo.

<a name="reverb"></a>
### Reverb

Para habilitar rapidamente o suporte aos recursos de broadcasting do Laravel usando o Reverb como seu broadcaster de eventos, invoque o comando Artisan `install:broadcasting` com a opção `--reverb`. Esse comando Artisan instalará os pacotes Composer e NPM necessários do Reverb e atualizará o arquivo `.env` da sua aplicação com as variáveis apropriadas:

```shell
php artisan install:broadcasting --reverb
```

<a name="reverb-manual-installation"></a>
#### Instalação Manual

Ao executar o comando `install:broadcasting`, você será solicitado a instalar o [Laravel Reverb](/docs/{{version}}/reverb). É claro que você também pode instalar o Reverb manualmente usando o gerenciador de pacotes Composer:

```shell
composer require laravel/reverb
```

Assim que o pacote estiver instalado, você pode executar o comando de instalação do Reverb para publicar a configuração, adicionar as variáveis de ambiente necessárias do Reverb e habilitar o broadcasting de eventos na sua aplicação:

```shell
php artisan reverb:install
```

Você pode encontrar instruções detalhadas de instalação e uso do Reverb na [documentação do Reverb](/docs/{{version}}/reverb).

<a name="pusher-channels"></a>
### Pusher Channels

Para habilitar rapidamente o suporte aos recursos de broadcasting do Laravel usando o Pusher como seu transmissor de eventos, invoque o comando Artisan `install:broadcasting` com a opção `--pusher`. Esse comando Artisan solicitará suas credenciais do Pusher, instalará os SDKs PHP e JavaScript do Pusher e atualizará o arquivo `.env` da sua aplicação com as variáveis apropriadas:

```shell
php artisan install:broadcasting --pusher
```

<a name="pusher-manual-installation"></a>
#### Instalação Manual

Para instalar o suporte ao Pusher manualmente, você deve instalar o SDK PHP do Pusher Channels usando o gerenciador de pacotes Composer:

```shell
composer require pusher/pusher-php-server
```

Em seguida, você deve configurar suas credenciais do Pusher Channels no arquivo de configuração `config/broadcasting.php`. Um exemplo de configuração do Pusher Channels já está incluído nesse arquivo, permitindo que você especifique rapidamente sua chave, segredo e ID da aplicação. Normalmente, você deve configurar suas credenciais do Pusher Channels no arquivo `.env` da sua aplicação:

```ini
PUSHER_APP_ID="your-pusher-app-id"
PUSHER_APP_KEY="your-pusher-key"
PUSHER_APP_SECRET="your-pusher-secret"
PUSHER_HOST=
PUSHER_PORT=443
PUSHER_SCHEME="https"
PUSHER_APP_CLUSTER="mt1"
```

A configuração `pusher` do arquivo `config/broadcasting.php` também permite especificar `options` adicionais suportadas pelo Channels, como o cluster.

Em seguida, defina a variável de ambiente `BROADCAST_CONNECTION` como `pusher` no arquivo `.env` da sua aplicação:

```ini
BROADCAST_CONNECTION=pusher
```

Por fim, você está pronto para instalar e configurar o [Laravel Echo](#client-side-installation), que receberá os eventos de broadcast no lado do cliente.

<a name="pusher-manual-installation-encrypted-private-channels"></a>
#### Canais Privados Criptografados

Se você planeja usar [canais privados criptografados de ponta a ponta](#encrypted-private-channels), você deve adicionar uma opção `encryption_master_key_base64` contendo uma chave de 32 bytes codificada em base64 às `options` da conexão `pusher`:

```php
'options' => [
    // ...
    'encryption_master_key_base64' => env('PUSHER_ENCRYPTION_MASTER_KEY'),
],
```

Você pode gerar uma chave adequada usando o comando `openssl`:

```shell
openssl rand -base64 32
```

<a name="ably"></a>
### Ably

> [!NOTE]
> A documentação abaixo discute como usar o Ably no modo "compatibilidade com Pusher". No entanto, a equipe do Ably recomenda e mantém um broadcaster e um cliente Echo capazes de aproveitar os recursos exclusivos oferecidos pelo Ably. Para mais informações sobre o uso dos drivers mantidos pelo Ably, consulte a [documentação do broadcaster do Laravel do Ably](https://github.com/ably/laravel-broadcaster).

Para habilitar rapidamente o suporte aos recursos de broadcasting do Laravel usando o [Ably](https://ably.com) como seu transmissor de eventos, invoque o comando Artisan `install:broadcasting` com a opção `--ably`. Esse comando Artisan solicitará suas credenciais do Ably, instalará os SDKs PHP e JavaScript do Ably e atualizará o arquivo `.env` da sua aplicação com as variáveis apropriadas:

```shell
php artisan install:broadcasting --ably
```

**Antes de continuar, você deve habilitar o suporte ao protocolo Pusher nas configurações da sua aplicação Ably. Você pode habilitar esse recurso na seção "Protocol Adapter Settings" do painel de configurações da sua aplicação Ably.**

<a name="ably-manual-installation"></a>
#### Instalação Manual

Para instalar o suporte ao Ably manualmente, você deve instalar o SDK PHP do Ably usando o gerenciador de pacotes Composer:

```shell
composer require ably/pubsub-server
```

> [!NOTE]
> O pacote `ably/pubsub-server` substitui o pacote `ably/ably-php`. Se a sua aplicação estiver usando atualmente o `ably/ably-php`, você deve substituí-lo por `ably/pubsub-server`. Se a sua configuração do Ably incluir as opções `environment` ou `restHost`, você deve substituí-las pela opção `endpoint`, pois essas opções são ignoradas pelo `ably/pubsub-server`. Para mais informações, consulte o [guia de atualização](https://github.com/ably/ably-pubsub-php/blob/main/UPDATING.md) do Ably.

Em seguida, você deve configurar suas credenciais do Ably no arquivo de configuração `config/broadcasting.php`. Um exemplo de configuração do Ably já está incluído nesse arquivo, permitindo que você especifique rapidamente sua chave. Normalmente, esse valor deve ser definido por meio da [variável de ambiente](/docs/{{version}}/configuration#environment-configuration) `ABLY_KEY`:

```ini
ABLY_KEY=your-ably-key
```

Em seguida, defina a variável de ambiente `BROADCAST_CONNECTION` como `ably` no arquivo `.env` da sua aplicação:

```ini
BROADCAST_CONNECTION=ably
```

Por fim, você está pronto para instalar e configurar o [Laravel Echo](#client-side-installation), que receberá os eventos de broadcast no lado do cliente.

<a name="mercure"></a>
### Mercure

Para habilitar rapidamente o suporte aos recursos de broadcasting do Laravel usando o Mercure como seu transmissor de eventos, invoque o comando Artisan `install:broadcasting` com a opção `--mercure`. Esse comando Artisan solicitará suas credenciais do Mercure, instalará os SDKs PHP e JavaScript do Mercure e atualizará o arquivo `.env` da sua aplicação com as variáveis apropriadas:

```shell
php artisan install:broadcasting --mercure
```

<a name="mercure-manual-installation"></a>
#### Instalação Manual

Para instalar o suporte ao Mercure manualmente, você deve instalar o componente Mercure do Symfony e a biblioteca JWT:

```shell
composer require symfony/mercure:^0.8 web-token/jwt-library:^4.1
```

Em seguida, você deve configurar a conexão do Mercure no arquivo `.env` da sua aplicação:

```ini
BROADCAST_CONNECTION=mercure

MERCURE_URL=https://mercure.example.com/.well-known/mercure
MERCURE_PUBLIC_URL=https://mercure.example.com/.well-known/mercure
MERCURE_JWT_SECRET=<your-mercure-jwt-secret>
```

O valor de `MERCURE_URL` é a URL que o Laravel usa para publicar atualizações, enquanto `MERCURE_PUBLIC_URL` é a URL que os clientes do navegador usam para assinar. Seu hub do Mercure deve ser configurado com o mesmo segredo JWT.

Para usar [canais privados criptografados de ponta a ponta](#encrypted-private-channels), configure uma variável de ambiente `MERCURE_ENCRYPTION_KEY` de 32 bytes:

```ini
MERCURE_ENCRYPTION_KEY=<your-32-byte-encryption-key>
```

Por fim, você está pronto para instalar e configurar o [Laravel Echo](#client-side-installation), que receberá os eventos de broadcast no lado do cliente.

<a name="mercure-frankenphp"></a>
#### Hub Interno do FrankenPHP

O [FrankenPHP](https://frankenphp.dev) inclui um hub Mercure interno. Quando sua aplicação é servida pelo FrankenPHP, você pode deixar as variáveis de ambiente `MERCURE_URL` e `MERCURE_PUBLIC_URL` vazias. O Laravel então publica as atualizações diretamente no hub, sem nenhuma requisição HTTP, e os navegadores assinam `/.well-known/mercure` no domínio da sua aplicação. Ao usar o [Laravel Octane](/docs/{{version}}/octane), o hub interno é configurado automaticamente.

Publicar diretamente no hub interno só é possível a partir de requisições servidas pelo FrankenPHP. Para fazer broadcast de eventos a partir de outros processos, como comandos Artisan ou workers de fila, configure a URL do hub:

```ini
MERCURE_URL="${APP_URL}/.well-known/mercure"
```

<a name="mercure-synchronous-broadcasting"></a>
#### Broadcasting Síncrono

Ao contrário de outros drivers, o driver Mercure faz broadcast de eventos imediatamente em vez de enfileirá-los, então ele não requer um worker de fila. Publicar uma atualização é rápido, pois o hub a despacha para os assinantes de forma assíncrona. Para fazer broadcast de eventos usando a sua [fila](#broadcast-queue) em vez disso, defina a variável de ambiente `MERCURE_ASYNC` como `true`:

```ini
MERCURE_ASYNC=true
```

Como os workers de fila publicam atualizações por HTTP, o `MERCURE_ASYNC` requer a variável de ambiente `MERCURE_URL`. Ao usar o hub interno do FrankenPHP, defina-a como a URL do hub, [conforme descrito acima](#mercure-frankenphp).

<a name="client-side-installation"></a>
## Instalação no Lado do Cliente

<a name="client-reverb"></a>
### Reverb

O [Laravel Echo](https://github.com/laravel/echo) é uma biblioteca JavaScript que torna simples assinar canais e escutar eventos transmitidos pelo seu driver de broadcasting no lado do servidor.

Ao instalar o Laravel Reverb por meio do comando Artisan `install:broadcasting`, a estrutura e a configuração do Reverb e do Echo serão injetadas automaticamente na sua aplicação. No entanto, se você quiser configurar o Laravel Echo manualmente, pode fazê-lo seguindo as instruções abaixo.

<a name="reverb-client-manual-installation"></a>
#### Instalação Manual

Para configurar manualmente o Laravel Echo para o frontend da sua aplicação, primeiro instale o pacote `pusher-js`, pois o Reverb utiliza o protocolo Pusher para assinaturas, canais e mensagens WebSocket:

```shell
npm install --save-dev laravel-echo pusher-js
```

Assim que o Echo estiver instalado, você está pronto para criar uma nova instância do Echo no JavaScript da sua aplicação. Um ótimo lugar para fazer isso é na parte inferior do arquivo `resources/js/app.js` incluído no framework Laravel:

```js tab=JavaScript
import Echo from 'laravel-echo';

import Pusher from 'pusher-js';
window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'reverb',
    key: import.meta.env.VITE_REVERB_APP_KEY,
    wsHost: import.meta.env.VITE_REVERB_HOST,
    wsPort: import.meta.env.VITE_REVERB_PORT ?? 80,
    wssPort: import.meta.env.VITE_REVERB_PORT ?? 443,
    forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    enabledTransports: ['ws', 'wss'],
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "reverb",
    // key: import.meta.env.VITE_REVERB_APP_KEY,
    // wsHost: import.meta.env.VITE_REVERB_HOST,
    // wsPort: import.meta.env.VITE_REVERB_PORT,
    // wssPort: import.meta.env.VITE_REVERB_PORT,
    // forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    // enabledTransports: ['ws', 'wss'],
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "reverb",
    // key: import.meta.env.VITE_REVERB_APP_KEY,
    // wsHost: import.meta.env.VITE_REVERB_HOST,
    // wsPort: import.meta.env.VITE_REVERB_PORT,
    // wssPort: import.meta.env.VITE_REVERB_PORT,
    // forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    // enabledTransports: ['ws', 'wss'],
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "reverb",
    // key: import.meta.env.VITE_REVERB_APP_KEY,
    // wsHost: import.meta.env.VITE_REVERB_HOST,
    // wsPort: import.meta.env.VITE_REVERB_PORT,
    // wssPort: import.meta.env.VITE_REVERB_PORT,
    // forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    // enabledTransports: ['ws', 'wss'],
});
```

Em seguida, você deve compilar os assets da sua aplicação:

```shell
npm run build
```

> [!WARNING]
> O broadcaster `reverb` do Laravel Echo requer laravel-echo v1.16.0+.

<a name="client-pusher-channels"></a>
### Pusher Channels

O [Laravel Echo](https://github.com/laravel/echo) é uma biblioteca JavaScript que torna indolor assinar canais e escutar eventos transmitidos pelo seu driver de broadcasting no lado do servidor.

Ao instalar o suporte ao broadcasting pelo comando Artisan `install:broadcasting --pusher`, a estrutura e a configuração do Pusher e do Echo serão injetadas automaticamente na sua aplicação. No entanto, se você quiser configurar o Laravel Echo manualmente, pode fazê-lo seguindo as instruções abaixo.

<a name="pusher-client-manual-installation"></a>
#### Instalação Manual

Para configurar manualmente o Laravel Echo para o frontend da sua aplicação, primeiro instale os pacotes `laravel-echo` e `pusher-js`, que utilizam o protocolo Pusher para assinaturas, canais e mensagens WebSocket:

```shell
npm install --save-dev laravel-echo pusher-js
```

Assim que o Echo estiver instalado, você está pronto para criar uma nova instância do Echo no arquivo `resources/js/app.js` da sua aplicação:

```js tab=JavaScript
import Echo from 'laravel-echo';

import Pusher from 'pusher-js';
window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'pusher',
    key: import.meta.env.VITE_PUSHER_APP_KEY,
    cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    forceTLS: true
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "pusher",
    // key: import.meta.env.VITE_PUSHER_APP_KEY,
    // cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    // forceTLS: true,
    // wsHost: import.meta.env.VITE_PUSHER_HOST,
    // wsPort: import.meta.env.VITE_PUSHER_PORT,
    // wssPort: import.meta.env.VITE_PUSHER_PORT,
    // enabledTransports: ["ws", "wss"],
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "pusher",
    // key: import.meta.env.VITE_PUSHER_APP_KEY,
    // cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    // forceTLS: true,
    // wsHost: import.meta.env.VITE_PUSHER_HOST,
    // wsPort: import.meta.env.VITE_PUSHER_PORT,
    // wssPort: import.meta.env.VITE_PUSHER_PORT,
    // enabledTransports: ["ws", "wss"],
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "pusher",
    // key: import.meta.env.VITE_PUSHER_APP_KEY,
    // cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    // forceTLS: true,
    // wsHost: import.meta.env.VITE_PUSHER_HOST,
    // wsPort: import.meta.env.VITE_PUSHER_PORT,
    // wssPort: import.meta.env.VITE_PUSHER_PORT,
    // enabledTransports: ["ws", "wss"],
});
```

Em seguida, você deve definir os valores apropriados para as variáveis de ambiente do Pusher no arquivo `.env` da sua aplicação. Se essas variáveis ainda não existirem no seu arquivo `.env`, você deve adicioná-las:

```ini
PUSHER_APP_ID="your-pusher-app-id"
PUSHER_APP_KEY="your-pusher-key"
PUSHER_APP_SECRET="your-pusher-secret"
PUSHER_HOST=
PUSHER_PORT=443
PUSHER_SCHEME="https"
PUSHER_APP_CLUSTER="mt1"

VITE_APP_NAME="${APP_NAME}"
VITE_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
VITE_PUSHER_HOST="${PUSHER_HOST}"
VITE_PUSHER_PORT="${PUSHER_PORT}"
VITE_PUSHER_SCHEME="${PUSHER_SCHEME}"
VITE_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"
```

Assim que você tiver ajustado a configuração do Echo de acordo com as necessidades da sua aplicação, você pode compilar os assets da sua aplicação:

```shell
npm run build
```

> [!NOTE]
> Para saber mais sobre como compilar os assets JavaScript da sua aplicação, consulte a documentação sobre o [Vite](/docs/{{version}}/vite).

<a name="using-an-existing-client-instance"></a>
#### Usando uma Instância de Cliente Existente

Se você já tiver uma instância de cliente do Pusher Channels pré-configurada que gostaria que o Echo utilizasse, você pode passá-la ao Echo por meio da opção de configuração `client`:

```js
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

const options = {
    broadcaster: 'pusher',
    key: import.meta.env.VITE_PUSHER_APP_KEY
}

window.Echo = new Echo({
    ...options,
    client: new Pusher(options.key, options)
});
```

<a name="client-ably"></a>
### Ably

> [!NOTE]
> A documentação abaixo discute como usar o Ably no modo "compatibilidade com Pusher". No entanto, a equipe do Ably recomenda e mantém um broadcaster e um cliente Echo capazes de aproveitar os recursos exclusivos oferecidos pelo Ably. Para mais informações sobre o uso dos drivers mantidos pelo Ably, consulte a [documentação do broadcaster do Laravel do Ably](https://github.com/ably/laravel-broadcaster).

O [Laravel Echo](https://github.com/laravel/echo) é uma biblioteca JavaScript que torna indolor assinar canais e escutar eventos transmitidos pelo seu driver de broadcasting no lado do servidor.

Ao instalar o suporte ao broadcasting pelo comando Artisan `install:broadcasting --ably`, a estrutura e a configuração do Ably e do Echo serão injetadas automaticamente na sua aplicação. No entanto, se você quiser configurar o Laravel Echo manualmente, pode fazê-lo seguindo as instruções abaixo.

<a name="ably-client-manual-installation"></a>
#### Instalação Manual

Para configurar manualmente o Laravel Echo para o frontend da sua aplicação, primeiro instale os pacotes `laravel-echo` e `pusher-js`, que utilizam o protocolo Pusher para assinaturas, canais e mensagens WebSocket:

```shell
npm install --save-dev laravel-echo pusher-js
```

**Antes de continuar, você deve habilitar o suporte ao protocolo Pusher nas configurações da sua aplicação Ably. Você pode habilitar esse recurso na seção "Protocol Adapter Settings" do painel de configurações da sua aplicação Ably.**

Assim que o Echo estiver instalado, você está pronto para criar uma nova instância do Echo no arquivo `resources/js/app.js` da sua aplicação:

```js tab=JavaScript
import Echo from 'laravel-echo';

import Pusher from 'pusher-js';
window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'pusher',
    key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    wsHost: 'realtime-pusher.ably.io',
    wsPort: 443,
    disableStats: true,
    encrypted: true,
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "ably",
    // key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    // wsHost: "realtime-pusher.ably.io",
    // wsPort: 443,
    // disableStats: true,
    // encrypted: true,
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "ably",
    // key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    // wsHost: "realtime-pusher.ably.io",
    // wsPort: 443,
    // disableStats: true,
    // encrypted: true,
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "ably",
    // key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    // wsHost: "realtime-pusher.ably.io",
    // wsPort: 443,
    // disableStats: true,
    // encrypted: true,
});
```

Você pode ter notado que nossa configuração do Echo do Ably faz referência a uma variável de ambiente `VITE_ABLY_PUBLIC_KEY`. O valor dessa variável deve ser sua chave pública do Ably. Sua chave pública é a parte da sua chave do Ably que vem antes do caractere `:`.

Assim que você tiver ajustado a configuração do Echo de acordo com as suas necessidades, você pode compilar os assets da sua aplicação:

```shell
npm run dev
```

> [!NOTE]
> Para saber mais sobre como compilar os assets JavaScript da sua aplicação, consulte a documentação sobre o [Vite](/docs/{{version}}/vite).

<a name="client-mercure"></a>
### Mercure

Para usar o Mercure com o Laravel Echo, instale o pacote `laravel-echo`:

```shell
npm install --save-dev laravel-echo
```

Em seguida, crie uma instância do Echo com o broadcaster `mercure`. A opção `host` tem como valor padrão `/.well-known/mercure` na origem atual:

```js tab=JavaScript
import Echo from 'laravel-echo';

window.Echo = new Echo({
    broadcaster: 'mercure',
    host: import.meta.env.VITE_MERCURE_HUB_URL,
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "mercure",
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "mercure",
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "mercure",
});
```

Defina a URL do hub no seu arquivo `.env`:

```ini
VITE_MERCURE_HUB_URL="${MERCURE_PUBLIC_URL}"
```

<a name="concept-overview"></a>
## Visão Geral dos Conceitos

O broadcasting de eventos do Laravel permite que você transmita seus eventos do Laravel no lado do servidor para a sua aplicação JavaScript no lado do cliente usando uma abordagem baseada em drivers. Atualmente, o Laravel inclui drivers [Laravel Reverb](https://reverb.laravel.com), [Pusher Channels](https://pusher.com/channels), [Ably](https://ably.com) e [Mercure](https://mercure.rocks). Os eventos podem ser facilmente consumidos no lado do cliente usando o pacote JavaScript [Laravel Echo](#client-side-installation).

Os eventos são transmitidos por "canais", que podem ser especificados como públicos ou privados. Qualquer visitante da sua aplicação pode assinar um canal público sem nenhuma autenticação ou autorização; no entanto, para assinar um canal privado, um usuário precisa estar autenticado e autorizado a escutar nesse canal.

<a name="using-example-application"></a>
### Usando um Aplicativo de Exemplo

Antes de mergulhar em cada componente do broadcasting de eventos, vamos apresentar uma visão geral de alto nível usando uma loja de e-commerce como exemplo.

Na nossa aplicação, vamos supor que temos uma página que permite aos usuários ver o status de envio dos seus pedidos. Vamos também supor que um evento `OrderShipmentStatusUpdated` é despachado quando uma atualização do status de envio é processada pela aplicação:

```php
use App\Events\OrderShipmentStatusUpdated;

OrderShipmentStatusUpdated::dispatch($order);
```

<a name="the-shouldbroadcast-interface"></a>
#### A Interface `ShouldBroadcast`

Quando um usuário está vendo um dos seus pedidos, não queremos que ele precise atualizar a página para ver as atualizações de status. Em vez disso, queremos fazer broadcast das atualizações para a aplicação à medida que elas são criadas. Para isso, precisamos marcar o evento `OrderShipmentStatusUpdated` com a interface `ShouldBroadcast`. Isso instruirá o Laravel a fazer broadcast do evento quando ele for disparado:

```php
<?php

namespace App\Events;

use App\Models\Order;
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class OrderShipmentStatusUpdated implements ShouldBroadcast
{
    /**
     * The order instance.
     *
     * @var \App\Models\Order
     */
    public $order;
}
```

A interface `ShouldBroadcast` requer que nosso evento defina um método `broadcastOn`. Esse método é responsável por retornar os canais nos quais o evento deve fazer broadcast. Um stub vazio desse método já está definido nas classes de evento geradas, então só precisamos preencher seus detalhes. Queremos apenas que o criador do pedido possa ver as atualizações de status, então faremos broadcast do evento em um canal privado vinculado ao pedido:

```php
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\PrivateChannel;

/**
 * Get the channel the event should broadcast on.
 */
public function broadcastOn(): Channel
{
    return new PrivateChannel('orders.'.$this->order->id);
}
```

Se você quiser que o evento faça broadcast em vários canais, você pode retornar um `array` em vez disso:

```php
use Illuminate\Broadcasting\PrivateChannel;

/**
 * Get the channels the event should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(): array
{
    return [
        new PrivateChannel('orders.'.$this->order->id),
        // ...
    ];
}
```

<a name="example-application-authorizing-channels"></a>
#### Autorizando Canais

Lembre-se: os usuários precisam estar autorizados a escutar em canais privados. Podemos definir nossas regras de autorização de canal no arquivo `routes/channels.php` da nossa aplicação. Neste exemplo, precisamos verificar se qualquer usuário que tenta escutar no canal privado `orders.1` é realmente o criador do pedido:

```php
use App\Models\Order;
use App\Models\User;

Broadcast::channel('orders.{orderId}', function (User $user, int $orderId) {
    return $user->id === Order::findOrNew($orderId)->user_id;
});
```

O método `channel` aceita dois argumentos: o nome do canal e um callback que retorna `true` ou `false` indicando se o usuário está autorizado a escutar no canal.

Todos os callbacks de autorização recebem o usuário atualmente autenticado como primeiro argumento e quaisquer parâmetros curinga adicionais como argumentos subsequentes. Neste exemplo, estamos usando o marcador de posição `{orderId}` para indicar que a parte "ID" do nome do canal é um curinga.

<a name="listening-for-event-broadcasts"></a>
#### Escutando Broadcasts de Eventos

Em seguida, tudo o que resta é escutar o evento na nossa aplicação JavaScript. Podemos fazer isso usando o [Laravel Echo](#client-side-installation). Os hooks internos para React, Vue e Svelte do Laravel Echo tornam simples começar e, por padrão, todas as propriedades públicas do evento serão incluídas no evento de broadcast:

```js tab=React
import { useEcho } from "@laravel/echo-react";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

<a name="defining-broadcast-events"></a>
## Definindo Eventos de Broadcast

Para informar ao Laravel que um determinado evento deve ser transmitido, você deve implementar a interface `Illuminate\Contracts\Broadcasting\ShouldBroadcast` na classe do evento. Essa interface já é importada em todas as classes de evento geradas pelo framework, para que você possa adicioná-la facilmente a qualquer um dos seus eventos.

A interface `ShouldBroadcast` requer que você implemente um único método: `broadcastOn`. O método `broadcastOn` deve retornar um canal ou um array de canais nos quais o evento deve fazer broadcast. Os canais devem ser instâncias de `Channel`, `PrivateChannel` ou `PresenceChannel`. As instâncias de `Channel` representam canais públicos aos quais qualquer usuário pode assinar, enquanto `PrivateChannels` e `PresenceChannels` representam canais privados que requerem [autorização de canal](#authorizing-channels):

```php
<?php

namespace App\Events;

use App\Models\User;
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class ServerCreated implements ShouldBroadcast
{
    use SerializesModels;

    /**
     * Crie uma nova instância de evento
     */
    public function __construct(
        public User $user,
    ) {}

    /**
     * Obtenha os canais nos quais o evento deve ser transmitido
     *
     * @return array<int, \Illuminate\Broadcasting\Channel>
     */
    public function broadcastOn(): array
    {
        return [
            new PrivateChannel('user.'.$this->user->id),
        ];
    }
}
```

Depois de implementar a interface `ShouldBroadcast`, você só precisa [despachar o evento](/docs/{{version}}/events) como normalmente faria. Assim que o evento tiver sido despachado, um [job enfileirado](/docs/{{version}}/queues) fará o broadcast do evento automaticamente usando o driver de broadcast que você especificou.

<a name="broadcast-name"></a>
### Nome do Broadcast

Por padrão, o Laravel fará broadcast do evento usando o nome da classe do evento. No entanto, você pode personalizar o nome do broadcast definindo um método `broadcastAs` no evento:

```php
/**
 * The event's broadcast name.
 */
public function broadcastAs(): string
{
    return 'server.created';
}
```

Se você personalizar o nome do broadcast usando o método `broadcastAs`, certifique-se de registrar seu listener com um caractere `.` inicial. Isso instruirá o Echo a não prefixar o namespace da aplicação ao evento:

```js
.listen('.server.created', function (e) {
    // ...
});
```

<a name="broadcast-data"></a>
### Dados do Broadcast

Quando um evento é transmitido, todas as suas propriedades `public` são serializadas automaticamente e transmitidas como o payload do evento, permitindo que você acesse quaisquer dados públicos dele a partir da sua aplicação JavaScript. Então, por exemplo, se o seu evento tiver uma única propriedade pública `$user` que contém um modelo Eloquent, o payload de broadcast do evento seria:

```json
{
    "user": {
        "id": 1,
        "name": "Patrick Stewart"
        ...
    }
}
```

No entanto, se você quiser ter um controle mais refinado sobre o payload de broadcast, você pode adicionar um método `broadcastWith` ao seu evento. Esse método deve retornar o array de dados que você deseja transmitir como payload do evento:

```php
/**
 * Get the data to broadcast.
 *
 * @return array<string, mixed>
 */
public function broadcastWith(): array
{
    return ['id' => $this->user->id];
}
```

<a name="broadcast-queue"></a>
### Fila do Broadcast

Por padrão, cada evento de broadcast é colocado na fila padrão da conexão de fila padrão especificada no seu arquivo de configuração `queue.php`. Você pode personalizar a conexão e o nome da fila usados pelo broadcaster usando os atributos `Connection` e `Queue` na sua classe de evento:

```php
use Illuminate\Queue\Attributes\Connection;
use Illuminate\Queue\Attributes\Queue;

#[Connection('redis')]
#[Queue('default')]
class ServerCreated implements ShouldBroadcast
{
    // ...
}
```

Alternativamente, você pode personalizar o nome da fila definindo um método `broadcastQueue` no seu evento:

```php
/**
 * O nome da fila na qual colocar o job de broadcasting
 */
public function broadcastQueue(): string
{
    return 'default';
}
```

Se você quiser que todos os seus eventos de broadcast usem a mesma fila sem personalizar cada classe de evento, você pode [encaminhar o contrato `ShouldBroadcast` para uma fila](/docs/{{version}}/queues#queue-routing) em vez disso.

Se você quiser fazer broadcast do seu evento usando a fila `sync` em vez do driver de fila padrão, você pode implementar a interface `ShouldBroadcastNow` em vez de `ShouldBroadcast`:

```php
<?php

namespace App\Events;

use Illuminate\Contracts\Broadcasting\ShouldBroadcastNow;

class OrderShipmentStatusUpdated implements ShouldBroadcastNow
{
    // ...
}
```

<a name="broadcast-conditions"></a>
### Condições do Broadcast

Às vezes, você quer fazer broadcast do seu evento somente se uma determinada condição for verdadeira. Você pode definir essas condições adicionando um método `broadcastWhen` à sua classe de evento:

```php
/**
 * Determine if this event should broadcast.
 */
public function broadcastWhen(): bool
{
    return $this->order->value > 100;
}
```

<a name="broadcasting-and-database-transactions"></a>
#### Broadcasting e Transações de Banco de Dados

Quando eventos de broadcast são despachados dentro de transações de banco de dados, eles podem ser processados pela fila antes que a transação de banco de dados tenha sido confirmada. Quando isso acontece, quaisquer atualizações que você tenha feito em modelos ou registros do banco de dados durante a transação de banco de dados podem ainda não estar refletidas no banco de dados. Além disso, quaisquer modelos ou registros do banco de dados criados dentro da transação podem não existir no banco de dados. Se o seu evento depender desses modelos, erros inesperados podem ocorrer quando o job que faz broadcast do evento for processado.

Se a opção de configuração `after_commit` da sua conexão de fila estiver definida como `false`, você ainda pode indicar que um determinado evento de broadcast deve ser despachado depois que todas as transações de banco de dados abertas tiverem sido confirmadas, implementando a interface `ShouldDispatchAfterCommit` na classe do evento:

```php
<?php

namespace App\Events;

use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;
use Illuminate\Queue\SerializesModels;

class ServerCreated implements ShouldBroadcast, ShouldDispatchAfterCommit
{
    use SerializesModels;
}
```

> [!NOTE]
> Para saber mais sobre como contornar esses problemas, consulte a documentação sobre [jobs enfileirados e transações de banco de dados](/docs/{{version}}/queues#jobs-and-database-transactions).

<a name="authorizing-channels"></a>
## Autorizando Canais

Canais privados exigem que você autorize o usuário atualmente autenticado a realmente escutar no canal. Para isso, envie uma requisição HTTP à sua aplicação Laravel com o nome do canal e permitindo que a sua aplicação determine se o usuário pode escutar nesse canal. Ao usar o [Laravel Echo](#client-side-installation), a requisição HTTP para autorizar assinaturas em canais privados será feita automaticamente.

Quando o broadcasting é instalado, o Laravel tenta registrar automaticamente a rota `/broadcasting/auth` para lidar com requisições de autorização. Se o Laravel não registrar essas rotas automaticamente, você pode registrá-las manualmente no arquivo `/bootstrap/app.php` da sua aplicação:

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    channels: __DIR__.'/../routes/channels.php',
    health: '/up',
)
```

<a name="defining-authorization-callbacks"></a>
### Definindo Callbacks de Autorização

Em seguida, precisamos definir a lógica que realmente determinará se o usuário atualmente autenticado pode escutar em um determinado canal. Isso é feito no arquivo `routes/channels.php` criado pelo comando Artisan `install:broadcasting`. Nesse arquivo, você pode usar o método `Broadcast::channel` para registrar callbacks de autorização de canal:

```php
use App\Models\User;

Broadcast::channel('orders.{orderId}', function (User $user, int $orderId) {
    return $user->id === Order::findOrNew($orderId)->user_id;
});
```

O método `channel` aceita dois argumentos: o nome do canal e um callback que retorna `true` ou `false` indicando se o usuário está autorizado a escutar no canal.

Todos os callbacks de autorização recebem o usuário atualmente autenticado como primeiro argumento e quaisquer parâmetros curinga adicionais como argumentos subsequentes. Neste exemplo, estamos usando o marcador de posição `{orderId}` para indicar que a parte "ID" do nome do canal é um curinga.

Você pode ver uma lista dos callbacks de autorização de broadcast da sua aplicação usando o comando Artisan `channel:list`:

```shell
php artisan channel:list
```

<a name="authorization-callback-model-binding"></a>
#### Binding de Modelo do Callback de Autorização

Assim como nas rotas HTTP, as rotas de canal também podem aproveitar o [binding de modelo de rota](/docs/{{version}}/routing#route-model-binding) implícito e explícito. Por exemplo, em vez de receber um ID de pedido como string ou número, você pode solicitar uma instância real do modelo `Order`:

```php
use App\Models\Order;
use App\Models\User;

Broadcast::channel('orders.{order}', function (User $user, Order $order) {
    return $user->id === $order->user_id;
});
```

> [!WARNING]
> Ao contrário do binding de modelo de rota HTTP, o binding de modelo de canal não suporta o [escopo implícito de binding de modelo](/docs/{{version}}/routing#implicit-model-binding-scoping) automático. No entanto, isso raramente é um problema, porque a maioria dos canais pode ter escopo com base na chave primária exclusiva de um único modelo.

<a name="authorization-callback-authentication"></a>
#### Autenticação do Callback de Autorização

Canais de broadcast privados e de presença autenticam o usuário atual por meio do guard de autenticação padrão da sua aplicação. Se o usuário não estiver autenticado, a autorização do canal é negada automaticamente e o callback de autorização nunca é executado. No entanto, você pode atribuir vários guards personalizados que devem autenticar a requisição recebida, se necessário:

```php
Broadcast::channel('channel', function () {
    // ...
}, ['guards' => ['web', 'admin']]);
```

<a name="defining-channel-classes"></a>
### Definindo Classes de Canal

Se a sua aplicação estiver consumindo muitos canais diferentes, o seu arquivo `routes/channels.php` pode ficar volumoso. Então, em vez de usar closures para autorizar canais, você pode usar classes de canal. Para gerar uma classe de canal, use o comando Artisan `make:channel`. Esse comando colocará uma nova classe de canal no diretório `App/Broadcasting`.

```shell
php artisan make:channel OrderChannel
```

Em seguida, registre seu canal no arquivo `routes/channels.php`:

```php
use App\Broadcasting\OrderChannel;

Broadcast::channel('orders.{order}', OrderChannel::class);
```

Por fim, você pode colocar a lógica de autorização do seu canal no método `join` da classe de canal. Esse método `join` abrigará a mesma lógica que você normalmente colocaria na closure de autorização do seu canal. Você também pode aproveitar o binding de modelo de canal:

```php
<?php

namespace App\Broadcasting;

use App\Models\Order;
use App\Models\User;

class OrderChannel
{
    /**
     * Crie uma nova instância de canal
     */
    public function __construct() {}

    /**
     * Autentique o acesso do usuário ao canal
     */
    public function join(User $user, Order $order): array|bool
    {
        return $user->id === $order->user_id;
    }
}
```

> [!NOTE]
> Como muitas outras classes do Laravel, as classes de canal serão resolvidas automaticamente pelo [service container](/docs/{{version}}/container). Assim, você pode declarar o type-hint de quaisquer dependências necessárias ao seu canal no seu construtor.

<a name="broadcasting-events"></a>
## Broadcasting de Eventos

Assim que você tiver definido um evento e o marcado com a interface `ShouldBroadcast`, só precisará despachar o evento usando o método dispatch do evento. O dispatcher de eventos notará que o evento está marcado com a interface `ShouldBroadcast` e enfileirará o evento para broadcasting:

```php
use App\Events\OrderShipmentStatusUpdated;

OrderShipmentStatusUpdated::dispatch($order);
```

<a name="only-to-others"></a>
### Somente para Outros

Ao construir uma aplicação que utiliza broadcasting de eventos, você pode ocasionalmente precisar fazer broadcast de um evento para todos os assinantes de um determinado canal, exceto o usuário atual. Você pode conseguir isso usando a função auxiliar `broadcast` e o método `toOthers`:

```php
use App\Events\OrderShipmentStatusUpdated;

broadcast(new OrderShipmentStatusUpdated($update))->toOthers();
```

Para entender melhor quando você pode querer usar o método `toOthers`, imagine uma aplicação de lista de tarefas em que um usuário pode criar uma nova tarefa inserindo um nome de tarefa. Para criar uma tarefa, sua aplicação pode fazer uma requisição a uma URL `/task`, que faz broadcast da criação da tarefa e retorna uma representação JSON da nova tarefa. Quando sua aplicação JavaScript receber a resposta do endpoint, ela pode inserir diretamente a nova tarefa na sua lista de tarefas assim:

```js
axios.post('/task', task)
    .then((response) => {
        this.tasks.push(response.data);
    });
```

No entanto, lembre-se de que também fizemos broadcast da criação da tarefa. Se a sua aplicação JavaScript também estiver escutando esse evento para adicionar tarefas à lista de tarefas, você terá tarefas duplicadas na sua lista: uma do endpoint e outra do broadcast. Você pode resolver isso usando o método `toOthers` para instruir o broadcaster a não fazer broadcast do evento para o usuário atual.

> [!WARNING]
> Seu evento deve usar a trait `Illuminate\Broadcasting\InteractsWithSockets` para poder chamar o método `toOthers`.

<a name="only-to-others-configuration"></a>
#### Configuração

Quando você inicializa uma instância do Laravel Echo, um ID de socket é atribuído à conexão. Se você estiver usando uma instância global do [Axios](https://github.com/axios/axios) para fazer requisições HTTP a partir da sua aplicação JavaScript, o ID do socket será anexado automaticamente a cada requisição de saída como um cabeçalho `X-Socket-ID`. Então, quando você chama o método `toOthers`, o Laravel extrairá o ID do socket do cabeçalho e instruirá o broadcaster a não fazer broadcast para conexões com esse ID de socket.

Se você não estiver usando uma instância global do Axios, será necessário configurar manualmente a sua aplicação JavaScript para enviar o cabeçalho `X-Socket-ID` com todas as requisições de saída. Você pode recuperar o ID do socket usando o método `Echo.socketId`:

```js
var socketId = Echo.socketId();
```

<a name="customizing-the-connection"></a>
### Personalizando a Conexão

Se a sua aplicação interage com várias conexões de broadcast e você quer fazer broadcast de um evento usando um broadcaster diferente do padrão, você pode especificar para qual conexão enviar um evento usando o método `via`:

```php
use App\Events\OrderShipmentStatusUpdated;

broadcast(new OrderShipmentStatusUpdated($update))->via('pusher');
```

Alternativamente, você pode especificar a conexão de broadcast do evento chamando o método `broadcastVia` dentro do construtor do evento. No entanto, antes de fazer isso, você deve garantir que a classe do evento use a trait `InteractsWithBroadcasting`:

```php
<?php

namespace App\Events;

use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithBroadcasting;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class OrderShipmentStatusUpdated implements ShouldBroadcast
{
    use InteractsWithBroadcasting;

    /**
     * Crie uma nova instância de evento
     */
    public function __construct()
    {
        $this->broadcastVia('pusher');
    }
}
```

<a name="anonymous-events"></a>
### Eventos Anônimos

Às vezes, você pode querer fazer broadcast de um evento simples para o frontend da sua aplicação sem criar uma classe de evento dedicada. Para acomodar isso, a facade `Broadcast` permite que você faça broadcast de "eventos anônimos":

```php
Broadcast::on('orders.'.$order->id)->send();
```

O exemplo acima fará broadcast do seguinte evento:

```json
{
    "event": "AnonymousEvent",
    "data": "[]",
    "channel": "orders.1"
}
```

Usando os métodos `as` e `with`, você pode personalizar o nome e os dados do evento:

```php
Broadcast::on('orders.'.$order->id)
    ->as('OrderPlaced')
    ->with($order)
    ->send();
```

O exemplo acima fará broadcast de um evento como o seguinte:

```json
{
    "event": "OrderPlaced",
    "data": "{ id: 1, total: 100 }",
    "channel": "orders.1"
}
```

Se você gostaria de fazer broadcast do evento anônimo em um canal privado ou de presença, você pode utilizar os métodos `private` e `presence`:

```php
Broadcast::private('orders.'.$order->id)->send();
Broadcast::presence('channels.'.$channel->id)->send();
```

Fazer broadcast de um evento anônimo usando o método `send` despacha o evento para a [fila](/docs/{{version}}/queues) da sua aplicação para processamento. No entanto, se você gostaria de fazer broadcast do evento imediatamente, você pode usar o método `sendNow`:

```php
Broadcast::on('orders.'.$order->id)->sendNow();
```

Para fazer broadcast do evento para todos os assinantes do canal, exceto o usuário atualmente autenticado, você pode invocar o método `toOthers`:

```php
Broadcast::on('orders.'.$order->id)
    ->toOthers()
    ->send();
```

<a name="rescuing-broadcasts"></a>
### Resgatando Broadcasts

Quando o servidor de fila da sua aplicação está indisponível ou o Laravel encontra um erro ao fazer broadcast de um evento, uma exceção é lançada e normalmente faz com que o usuário final veja um erro da aplicação. Como o broadcasting de eventos geralmente é complementar à funcionalidade central da sua aplicação, você pode impedir que essas exceções atrapalhem a experiência do usuário implementando a interface `ShouldRescue` nos seus eventos.

Eventos que implementam a interface `ShouldRescue` utilizam automaticamente a [função auxiliar `rescue`](/docs/{{version}}/helpers#method-rescue) do Laravel durante as tentativas de broadcast. Essa função auxiliar captura quaisquer exceções, relata-as ao manipulador de exceções da sua aplicação para logging e permite que a aplicação continue executando normalmente sem interromper o fluxo de trabalho do usuário:

```php
<?php

namespace App\Events;

use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Contracts\Broadcasting\ShouldRescue;

class ServerCreated implements ShouldBroadcast, ShouldRescue
{
    // ...
}
```

<a name="receiving-broadcasts"></a>
## Recebendo Broadcasts

<a name="listening-for-events"></a>
### Escutando Eventos

Assim que você tiver [instalado e instanciado o Laravel Echo](#client-side-installation), estará pronto para começar a escutar eventos transmitidos pela sua aplicação Laravel. Primeiro, use o método `channel` para recuperar uma instância de um canal e depois chame o método `listen` para escutar um evento especificado:

```js
Echo.channel(`orders.${this.order.id}`)
    .listen('OrderShipmentStatusUpdated', (e) => {
        console.log(e.order.name);
    });
```

Se você gostaria de escutar eventos em um canal privado, use o método `private` em vez disso. Você pode continuar encadeando chamadas ao método `listen` para escutar vários eventos em um único canal:

```js
Echo.private(`orders.${this.order.id}`)
    .listen(/* ... */)
    .listen(/* ... */)
    .listen(/* ... */);
```

<a name="stop-listening-for-events"></a>
#### Parando de Escutar Eventos

Se você gostaria de parar de escutar um determinado evento sem [sair do canal](#leaving-a-channel), você pode usar o método `stopListening`:

```js
Echo.private(`orders.${this.order.id}`)
    .stopListening('OrderShipmentStatusUpdated');
```

<a name="leaving-a-channel"></a>
### Saindo de um Canal

Para sair de um canal, você pode chamar o método `leaveChannel` na sua instância do Echo:

```js
Echo.leaveChannel(`orders.${this.order.id}`);
```

Se você gostaria de sair de um canal e também dos seus canais privados e de presença associados, você pode chamar o método `leave`:

```js
Echo.leave(`orders.${this.order.id}`);
```
<a name="namespaces"></a>
### Namespaces

Você pode ter notado nos exemplos acima que não especificamos o namespace completo `App\Events` para as classes de evento. Isso ocorre porque o Echo assumirá automaticamente que os eventos estão localizados no namespace `App\Events`. No entanto, você pode configurar o namespace raiz ao instanciar o Echo passando uma opção de configuração `namespace`:

```js
window.Echo = new Echo({
    broadcaster: 'pusher',
    // ...
    namespace: 'App.Other.Namespace'
});
```

Alternativamente, você pode prefixar as classes de evento com um `.` ao assiná-las usando o Echo. Isso permitirá especificar sempre o nome de classe totalmente qualificado:

```js
Echo.channel('orders')
    .listen('.Namespace\\Event\\Class', (e) => {
        // ...
    });
```

<a name="using-react-or-vue"></a>
### Usando React, Vue ou Svelte

O Laravel Echo inclui hooks para React, Vue e Svelte que tornam simples escutar eventos. Para começar, invoque o hook `useEcho`, que é usado para escutar eventos privados. O hook `useEcho` sairá automaticamente dos canais quando o componente consumidor for desmontado:

```js tab=React
import { useEcho } from "@laravel/echo-react";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

Você pode escutar vários eventos fornecendo um array de eventos ao `useEcho`:

```js
useEcho(
    `orders.${orderId}`,
    ["OrderShipmentStatusUpdated", "OrderShipped"],
    (e) => {
        console.log(e.order);
    },
);
```

Você também pode especificar o formato dos dados do payload do evento de broadcast, proporcionando maior segurança de tipos e conveniência na edição:

```ts
type OrderData = {
    order: {
        id: number;
        user: {
            id: number;
            name: string;
        };
        created_at: string;
    };
};

useEcho<OrderData>(`orders.${orderId}`, "OrderShipmentStatusUpdated", (e) => {
    console.log(e.order.id);
    console.log(e.order.user.id);
});
```

O hook `useEcho` sairá automaticamente dos canais quando o componente consumidor for desmontado; no entanto, você pode utilizar as funções retornadas para parar / começar a escutar canais manualmente de forma programática, quando necessário:

```js tab=React
import { useEcho } from "@laravel/echo-react";

const { leaveChannel, leave, stopListening, listen } = useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);

// Pare de escutar sem sair do canal
stopListening();

// Comece a escutar novamente
listen();

// Leave channel...
leaveChannel();

// Leave a channel and also its associated private and presence channels...
leave();
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

const { leaveChannel, leave, stopListening, listen } = useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);

// Pare de escutar sem sair do canal
stopListening();

// Comece a escutar novamente
listen();

// Leave channel...
leaveChannel();

// Leave a channel and also its associated private and presence channels...
leave();
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

const { leaveChannel, leave, stopListening, listen } = useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);

// Pare de escutar sem sair do canal
stopListening();

// Comece a escutar novamente
listen();

// Leave channel...
leaveChannel();

// Leave a channel and also its associated private and presence channels...
leave();
</script>
```

<a name="react-vue-connecting-to-public-channels"></a>
#### Conectando-se a Canais Públicos

Para se conectar a um canal público, você pode usar o hook `useEchoPublic`:

```js tab=React
import { useEchoPublic } from "@laravel/echo-react";

useEchoPublic("posts", "PostPublished", (e) => {
    console.log(e.post);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoPublic } from "@laravel/echo-vue";

useEchoPublic("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoPublic } from "@laravel/echo-svelte";

useEchoPublic("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

<a name="react-vue-connecting-to-presence-channels"></a>
#### Conectando-se a Canais de Presença

Para se conectar a um canal de presença, você pode usar o hook `useEchoPresence`:

```js tab=React
import { useEchoPresence } from "@laravel/echo-react";

useEchoPresence("posts", "PostPublished", (e) => {
    console.log(e.post);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoPresence } from "@laravel/echo-vue";

useEchoPresence("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoPresence } from "@laravel/echo-svelte";

useEchoPresence("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

<a name="react-vue-connection-status"></a>
#### Status da Conexão

Você pode recuperar o status atual da conexão WebSocket usando o hook `useConnectionStatus`, que fornece um status reativo que atualiza automaticamente quando o estado da conexão muda:

```js tab=React
import { useConnectionStatus } from "@laravel/echo-react";

function ConnectionIndicator() {
    const status = useConnectionStatus();

    return <div>Connection: {status}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useConnectionStatus } from "@laravel/echo-vue";

const status = useConnectionStatus();
</script>

<template>
    <div>Connection: {{ status }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useConnectionStatus } from "@laravel/echo-svelte";

const status = useConnectionStatus();
</script>

<div>Connection: {status()}</div>
```

Os valores de status possíveis são:

<div class="content-list" markdown="1">

- `connected` - Conectado com sucesso ao servidor WebSocket.
- `connecting` - Tentativa inicial de conexão em andamento.
- `reconnecting` - Tentando reconectar após uma desconexão.
- `disconnected` - Não conectado e não tentando reconectar.
- `failed` - A conexão falhou e não tentará novamente.

</div>

<a name="react-vue-socket-id"></a>
#### ID do Socket

Você pode recuperar o ID atual do socket WebSocket usando o hook `useSocketId`, que fornece um valor reativo que atualiza automaticamente quando a conexão é reconectada com um novo ID de socket:

```js tab=React
import { useSocketId } from "@laravel/echo-react";

function SocketIndicator() {
    const socketId = useSocketId();

    return <div>Socket ID: {socketId}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useSocketId } from "@laravel/echo-vue";

const socketId = useSocketId();
</script>

<template>
    <div>Socket ID: {{ socketId }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useSocketId } from "@laravel/echo-svelte";

const socketId = useSocketId();
</script>

<div>Socket ID: {socketId()}</div>
```

<a name="presence-channels"></a>
## Canais de Presença

Canais de presença se baseiam na segurança dos canais privados, ao mesmo tempo que expõem o recurso adicional de saber quem está assinado no canal. Isso facilita a construção de recursos poderosos e colaborativos da aplicação, como notificar usuários quando outro usuário está vendo a mesma página ou listar os habitantes de uma sala de chat.

<a name="authorizing-presence-channels"></a>
### Autorizando Canais de Presença

Todos os canais de presença também são canais privados; portanto, os usuários precisam estar [autorizados a acessá-los](#authorizing-channels). No entanto, ao definir callbacks de autorização para canais de presença, você não retornará `true` se o usuário estiver autorizado a entrar no canal. Em vez disso, você deve retornar um array de dados sobre o usuário.

Os dados retornados pelo callback de autorização ficarão disponíveis para os listeners de eventos do canal de presença na sua aplicação JavaScript. Se o usuário não estiver autorizado a entrar no canal de presença, você deve retornar `false` ou `null`:

```php
use App\Models\User;

Broadcast::channel('chat.{roomId}', function (User $user, int $roomId) {
    if ($user->canJoinRoom($roomId)) {
        return ['id' => $user->id, 'name' => $user->name];
    }
});
```

<a name="joining-presence-channels"></a>
### Entrando em Canais de Presença

Para entrar em um canal de presença, você pode usar o método `join` do Echo. O método `join` retornará uma implementação de `PresenceChannel` que, além de expor o método `listen`, permite que você assine os eventos `here`, `joining` e `leaving`.

```js
Echo.join(`chat.${roomId}`)
    .here((users) => {
        // ...
    })
    .joining((user) => {
        console.log(user.name);
    })
    .leaving((user) => {
        console.log(user.name);
    })
    .error((error) => {
        console.error(error);
    });
```

O callback `here` será executado imediatamente assim que você entrar no canal com sucesso e receberá um array contendo as informações do usuário para todos os outros usuários atualmente assinados no canal. O método `joining` será executado quando um novo usuário entrar em um canal, enquanto o método `leaving` será executado quando um usuário sair do canal. O método `error` será executado quando o endpoint de autenticação retornar um código de status HTTP diferente de 200 ou se houver um problema ao interpretar o JSON retornado.

<a name="broadcasting-to-presence-channels"></a>
### Fazendo Broadcast para Canais de Presença

Canais de presença podem receber eventos assim como canais públicos ou privados. Usando o exemplo de uma sala de chat, podemos querer fazer broadcast de eventos `NewMessage` para o canal de presença da sala. Para isso, retornaremos uma instância de `PresenceChannel` a partir do método `broadcastOn` do evento:

```php
/**
 * Get the channels the event should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(): array
{
    return [
        new PresenceChannel('chat.'.$this->message->room_id),
    ];
}
```

Como nos outros eventos, você pode usar a função auxiliar `broadcast` e o método `toOthers` para excluir o usuário atual do recebimento do broadcast:

```php
broadcast(new NewMessage($message));

broadcast(new NewMessage($message))->toOthers();
```

Como é típico de outros tipos de eventos, você pode escutar eventos enviados para canais de presença usando o método `listen` do Echo:

```js
Echo.join(`chat.${roomId}`)
    .here(/* ... */)
    .joining(/* ... */)
    .leaving(/* ... */)
    .listen('NewMessage', (e) => {
        // ...
    });
```

<a name="encrypted-private-channels"></a>
## Canais Privados Criptografados

Canais privados garantem que somente usuários autorizados possam escutar em um canal. No entanto, os dados do evento ainda passam pelo seu serviço de broadcasting em texto puro. Ao usar o Pusher Channels ou o Mercure, você pode usar canais privados criptografados de ponta a ponta para que somente a sua aplicação e seus clientes autorizados possam ler os dados do evento.

Para começar, configure uma chave de criptografia para o [Pusher Channels](#pusher-manual-installation) ou o [Mercure](#mercure-manual-installation). Depois, retorne uma instância de `EncryptedPrivateChannel` a partir do método `broadcastOn` do seu evento:

```php
use Illuminate\Broadcasting\EncryptedPrivateChannel;

/**
 * Get the channels the event should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(): array
{
    return [
        new EncryptedPrivateChannel('orders.'.$this->order->id),
    ];
}
```

Canais privados criptografados são autorizados exatamente como canais privados, então um callback de autorização `orders.{orderId}` no arquivo `routes/channels.php` da sua aplicação também autorizará o canal criptografado `orders.1`.

Na sua aplicação JavaScript, você pode assinar o canal usando o método `encryptedPrivate` do Echo:

```js
Echo.encryptedPrivate(`orders.${orderId}`)
    .listen('OrderShipmentStatusUpdated', (e) => {
        console.log(e.order);
    });
```

Ao usar o Pusher Channels, o build padrão do `pusher-js` não inclui o código necessário para descriptografar mensagens. Em vez disso, você deve importar o build `with-encryption` ao [configurar o Echo](#pusher-client-manual-installation):

```js
import Pusher from 'pusher-js/with-encryption';
window.Pusher = Pusher;
```

<a name="model-broadcasting"></a>
## Broadcast de Modelos

> [!NOTE]
> Antes de ler a documentação a seguir sobre broadcasting de modelos, recomendamos que você se familiarize com os conceitos gerais dos serviços de broadcasting de modelos do Laravel, bem como com a criação e a escuta manual de eventos de broadcast.

É comum fazer broadcast de eventos quando os [modelos Eloquent](/docs/{{version}}/eloquent) da sua aplicação são criados, atualizados ou excluídos. É claro que isso pode ser facilmente realizado [definindo eventos personalizados para mudanças de estado de modelo Eloquent](/docs/{{version}}/eloquent#events) manualmente e marcando esses eventos com a interface `ShouldBroadcast`.

No entanto, se você não estiver usando esses eventos para nenhum outro propósito na sua aplicação, pode ser trabalhoso criar classes de evento apenas com o propósito de transmiti-las. Para remediar isso, o Laravel permite indicar que um modelo Eloquent deve fazer broadcast automático das suas mudanças de estado.

Para começar, seu modelo Eloquent deve usar a trait `Illuminate\Database\Eloquent\BroadcastsEvents`. Além disso, o modelo deve definir um método `broadcastOn`, que retornará um array de canais nos quais os eventos do modelo devem fazer broadcast:

```php
<?php

namespace App\Models;

use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Database\Eloquent\BroadcastsEvents;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Post extends Model
{
    use BroadcastsEvents, HasFactory;

    /**
     * Get the user that the post belongs to.
     */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    /**
     * Obtenha os canais nos quais os eventos de modelo devem ser transmitidos
     *
     * @return array<int, \Illuminate\Broadcasting\Channel|\Illuminate\Database\Eloquent\Model>
     */
    public function broadcastOn(string $event): array
    {
        return [$this, $this->user];
    }
}
```

Assim que seu modelo incluir essa trait e definir seus canais de broadcast, ele começará automaticamente a fazer broadcast de eventos quando uma instância do modelo for criada, atualizada, excluída, enviada para a lixeira ou restaurada.

Além disso, você pode ter notado que o método `broadcastOn` recebe um argumento string `$event`. Esse argumento contém o tipo de evento que ocorreu no modelo e terá um valor de `created`, `updated`, `deleted`, `trashed` ou `restored`. Ao inspecionar o valor dessa variável, você pode determinar para quais canais (se houver) o modelo deve fazer broadcast em um determinado evento:

```php
/**
 * Get the channels that model events should broadcast on.
 *
 * @return array<string, array<int, \Illuminate\Broadcasting\Channel|\Illuminate\Database\Eloquent\Model>>
 */
public function broadcastOn(string $event): array
{
    return match ($event) {
        'deleted' => [],
        default => [$this, $this->user],
    };
}
```

<a name="customizing-model-broadcasting-event-creation"></a>
#### Personalizando a Criação de Eventos de Broadcast de Modelos

Ocasionalmente, você pode querer personalizar como o Laravel cria o evento de broadcasting de modelo subjacente. Você pode conseguir isso definindo um método `newBroadcastableEvent` no seu modelo Eloquent. Esse método deve retornar uma instância de `Illuminate\Database\Eloquent\BroadcastableModelEventOccurred`:

```php
use Illuminate\Database\Eloquent\BroadcastableModelEventOccurred;

/**
 * Create a new broadcastable model event for the model.
 */
protected function newBroadcastableEvent(string $event): BroadcastableModelEventOccurred
{
    return (new BroadcastableModelEventOccurred(
        $this, $event
    ))->dontBroadcastToCurrentUser();
}
```

<a name="model-broadcasting-conventions"></a>
### Convenções de Broadcast de Modelos

<a name="model-broadcasting-channel-conventions"></a>
#### Convenções de Canal

Como você pode ter notado, o método `broadcastOn` no exemplo de modelo acima não retornou instâncias de `Channel`. Em vez disso, modelos Eloquent foram retornados diretamente. Se uma instância de modelo Eloquent for retornada pelo método `broadcastOn` do seu modelo (ou estiver contida em um array retornado pelo método), o Laravel criará automaticamente uma instância de canal privado para o modelo usando o nome da classe do modelo e o identificador da chave primária como nome do canal.

Assim, um modelo `App\Models\User` com um `id` de `1` seria convertido em uma instância de `Illuminate\Broadcasting\PrivateChannel` com um nome `App.Models.User.1`. É claro que, além de retornar instâncias de modelos Eloquent a partir do método `broadcastOn` do seu modelo, você pode retornar instâncias completas de `Channel` para ter controle total sobre os nomes dos canais do modelo:

```php
use Illuminate\Broadcasting\PrivateChannel;

/**
 * Get the channels that model events should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(string $event): array
{
    return [
        new PrivateChannel('user.'.$this->id)
    ];
}
```

Se você planeja retornar explicitamente uma instância de canal a partir do método `broadcastOn` do seu modelo, você pode passar uma instância de modelo Eloquent ao construtor do canal. Ao fazer isso, o Laravel usará as convenções de canal de modelo discutidas acima para converter o modelo Eloquent em uma string de nome de canal:

```php
return [new Channel($this->user)];
```

Se você precisar determinar o nome do canal de um modelo, você pode chamar o método `broadcastChannel` em qualquer instância de modelo. Por exemplo, esse método retorna a string `App.Models.User.1` para um modelo `App\Models\User` com um `id` de `1`:

```php
$user->broadcastChannel();
```

<a name="model-broadcasting-event-conventions"></a>
#### Convenções de Evento

Como os eventos de broadcast de modelos não estão associados a um evento "real" dentro do diretório `App\Events` da sua aplicação, eles recebem um nome e um payload com base em convenções. A convenção do Laravel é fazer broadcast do evento usando o nome da classe do modelo (sem incluir o namespace) e o nome do evento do modelo que disparou o broadcast.

Assim, por exemplo, uma atualização no modelo `App\Models\Post` faria broadcast de um evento para a sua aplicação no lado do cliente como `PostUpdated` com o seguinte payload:

```json
{
    "model": {
        "id": 1,
        "title": "My first post"
        ...
    },
    ...
    "socket": "someSocketId"
}
```

A exclusão do modelo `App\Models\User` faria broadcast de um evento chamado `UserDeleted`.

Se você gostaria, você pode definir um nome de broadcast e um payload personalizados adicionando um método `broadcastAs` e `broadcastWith` ao seu modelo. Esses métodos recebem o nome do evento/operação do modelo que está ocorrendo, permitindo que você personalize o nome e o payload do evento para cada operação do modelo. Se `null` for retornado do método `broadcastAs`, o Laravel usará as convenções de nome de evento de broadcast de modelos discutidas acima ao fazer broadcast do evento:

```php
/**
 * The model event's broadcast name.
 */
public function broadcastAs(string $event): string|null
{
    return match ($event) {
        'created' => 'post.created',
        default => null,
    };
}

/**
 * Obtenha os dados a serem transmitidos para o modelo
 *
 * @return array<string, mixed>
 */
public function broadcastWith(string $event): array
{
    return match ($event) {
        'created' => ['title' => $this->title],
        default => ['model' => $this],
    };
}
```

<a name="listening-for-model-broadcasts"></a>
### Escutando Broadcasts de Modelos

Assim que você tiver adicionado a trait `BroadcastsEvents` ao seu modelo e definido o método `broadcastOn` do seu modelo, você está pronto para começar a escutar eventos de modelo transmitidos dentro da sua aplicação no lado do cliente. Antes de começar, você pode querer consultar a documentação completa sobre [escutar eventos](#listening-for-events).

Primeiro, use o método `private` para recuperar uma instância de um canal e depois chame o método `listen` para escutar um evento especificado. Normalmente, o nome do canal fornecido ao método `private` deve corresponder às [convenções de broadcast de modelos](#model-broadcasting-conventions) do Laravel.

Assim que você tiver obtido uma instância de canal, pode usar o método `listen` para escutar um evento específico. Como os eventos de broadcast de modelos não estão associados a um evento "real" dentro do diretório `App\Events` da sua aplicação, o [nome do evento](#model-broadcasting-event-conventions) deve ser prefixado com um `.` para indicar que ele não pertence a um namespace específico. Cada evento de broadcast de modelo tem uma propriedade `model` que contém todas as propriedades transmitíveis do modelo:

```js
Echo.private(`App.Models.User.${this.user.id}`)
    .listen('.UserUpdated', (e) => {
        console.log(e.model);
    });
```

<a name="model-broadcasts-with-react-or-vue"></a>
#### Usando React, Vue ou Svelte

Se você estiver usando React, Vue ou Svelte, você pode usar o hook `useEchoModel` incluído no Laravel Echo para escutar broadcasts de modelos facilmente:

```js tab=React
import { useEchoModel } from "@laravel/echo-react";

useEchoModel("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoModel } from "@laravel/echo-vue";

useEchoModel("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoModel } from "@laravel/echo-svelte";

useEchoModel("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model);
});
</script>
```

Você também pode especificar o formato dos dados do payload do evento de modelo, proporcionando maior segurança de tipos e conveniência na edição:

```ts
type User = {
    id: number;
    name: string;
    email: string;
};

useEchoModel<User, "App.Models.User">("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model.id);
    console.log(e.model.name);
});
```

<a name="client-events"></a>
## Eventos do Cliente

> [!NOTE]
> Ao usar o [Pusher Channels](https://pusher.com/channels), você deve habilitar a opção "Client Events" na seção "App Settings" do seu [painel da aplicação](https://dashboard.pusher.com/) para enviar eventos do cliente.

Às vezes, você pode querer fazer broadcast de um evento para outros clientes conectados sem tocar na sua aplicação Laravel. Isso pode ser particularmente útil para coisas como notificações de "digitando", em que você quer alertar os usuários da sua aplicação de que outro usuário está digitando uma mensagem em uma determinada tela.

Para fazer broadcast de eventos do cliente, você pode usar o método `whisper` do Echo:

```js tab=JavaScript
Echo.private(`chat.${roomId}`)
    .whisper('typing', {
        name: this.user.name
    });
```

```js tab=React
import { useEcho } from "@laravel/echo-react";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().whisper('typing', { name: user.name });
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().whisper('typing', { name: user.name });
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().whisper('typing', { name: user.name });
</script>
```

Para escutar eventos do cliente, você pode usar o método `listenForWhisper`:

```js tab=JavaScript
Echo.private(`chat.${roomId}`)
    .listenForWhisper('typing', (e) => {
        console.log(e.name);
    });
```

```js tab=React
import { useEcho } from "@laravel/echo-react";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().listenForWhisper('typing', (e) => {
    console.log(e.name);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().listenForWhisper('typing', (e) => {
    console.log(e.name);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().listenForWhisper('typing', (e) => {
    console.log(e.name);
});
</script>
```

<a name="notifications"></a>
## Notificações

Ao combinar o broadcasting de eventos com [notificações](/docs/{{version}}/notifications), a sua aplicação JavaScript pode receber novas notificações à medida que elas ocorrem, sem precisar atualizar a página. Antes de começar, certifique-se de ler a documentação sobre o uso do [canal de notificação por broadcast](/docs/{{version}}/notifications#broadcast-notifications).

Assim que você tiver configurado uma notificação para usar o canal de broadcast, você pode escutar os eventos de broadcast usando o método `notification` do Echo. Lembre-se: o nome do canal deve corresponder ao nome da classe da entidade que recebe as notificações:

```js tab=JavaScript
Echo.private(`App.Models.User.${userId}`)
    .notification((notification) => {
        console.log(notification.type);
    });
```

```js tab=React
import { useEchoModel } from "@laravel/echo-react";

const { channel } = useEchoModel('App.Models.User', userId);

channel().notification((notification) => {
    console.log(notification.type);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoModel } from "@laravel/echo-vue";

const { channel } = useEchoModel('App.Models.User', userId);

channel().notification((notification) => {
    console.log(notification.type);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoModel } from "@laravel/echo-svelte";

const { channel } = useEchoModel('App.Models.User', userId);

channel().notification((notification) => {
    console.log(notification.type);
});
</script>
```

Neste exemplo, todas as notificações enviadas para instâncias de `App\Models\User` pelo canal `broadcast` seriam recebidas pelo callback. Um callback de autorização de canal para o canal `App.Models.User.{id}` é incluído no arquivo `routes/channels.php` da sua aplicação.

<a name="stop-listening-for-notifications"></a>
#### Parando de Escutar Notificações

Se você gostaria de parar de escutar notificações sem [sair do canal](#leaving-a-channel), você pode usar o método `stopListeningForNotification`:

```js
const callback = (notification) => {
    console.log(notification.type);
}

// Start listening...
Echo.private(`App.Models.User.${userId}`)
    .notification(callback);

// Stop listening (callback must be the same)...
Echo.private(`App.Models.User.${userId}`)
    .stopListeningForNotification(callback);
```
