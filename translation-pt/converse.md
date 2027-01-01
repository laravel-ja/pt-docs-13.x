# Laravel Converse

- [Introdução](#introduction)
- [Instalação](#installation)
- [Configuração](#configuration)
    - [Webhooks](#webhooks)
    - [Filas](#queues)
    - [Limitações de Taxa](#rate-limits)
    - [Banco de Dados, Cache e Armazenamento](#database-and-cache)
- [Plataformas](#platforms)
    - [Slack](#slack)
    - [Telegram](#telegram)
    - [GitHub](#github)
    - [Microsoft Teams](#microsoft-teams)
- [Definindo Bots](#defining-bots)
    - [Conversando pelo Terminal](#chatting-from-the-terminal)
    - [Aplicando Debounce às Mensagens](#debouncing-messages)
    - [Middleware](#middleware)
- [Agentes de IA](#ai-agents)
    - [Bots de Agente](#agent-bots)
    - [Ferramentas do Agente](#agent-tools)
    - [Aprovações de Ferramentas](#tool-approvals)
    - [Turnos Agendados](#scheduled-turns)
    - [Enviando Prompts aos Agentes](#prompting-agents)
- [Manipuladores](#handlers)
    - [Criando Manipuladores](#creating-handlers)
    - [Eventos do Bot](#bot-events)
    - [Vinculando Contas de Plataformas](#linking-platform-accounts)
    - [Inscrições](#subscriptions)
    - [Mensagens em Lote](#batched-messages)
    - [Combinando Agentes e Manipuladores](#combining-agents-and-handlers)
- [Threads](#threads)
    - [Enviando Mensagens](#sending-messages)
    - [Editando, Excluindo e Reagindo](#editing-deleting-and-reacting)
    - [Indicadores de Digitação](#typing-indicators)
    - [Metadados da Thread](#thread-metadata)
    - [Histórico de Mensagens](#message-history)
    - [Canais e Mensagens Diretas](#channels-and-direct-messages)
    - [Capacidades](#capabilities)
- [Cards](#cards)
    - [Tratando Cliques em Botões](#handling-button-clicks)
    - [Menus](#menus)
    - [Botões de Link](#link-buttons)
    - [Payloads Brutos da Plataforma](#raw-platform-payloads)
- [Anexos](#attachments)
- [Chat na Web](#web-chat)
    - [Renderizando o Chat](#rendering-the-chat)
    - [Executando Turnos Web](#running-web-turns)
    - [Paginando Mensagens](#paginating-messages)
    - [Iniciando Novas Threads](#starting-new-threads)
    - [Enviando Mensagens pelo Navegador](#sending-messages-from-the-browser)
    - [Enviando Arquivos pelo Navegador](#sending-files-from-the-browser)
    - [Aprovando Ferramentas no Navegador](#approving-tools-in-the-browser)
    - [Reagindo ao Chat](#reacting-to-the-chat)
    - [Tratando Erros](#handling-errors)
    - [Identificando Usuários Web](#identifying-web-users)
    - [Permitindo Convidados](#allowing-guests)
    - [Criando seu Próprio Chat](#building-your-own-chat)
- [Drivers Personalizados](#custom-drivers)
- [Podando Threads](#pruning-threads)
- [Testes](#testing)
    - [Testando Chats Web](#testing-web-chats)

<a name="introduction"></a>
## Introdução

[Laravel Converse](https://github.com/laravel/converse) oferece uma API unificada para criar bots de chat que se comunicam no Slack, Telegram, GitHub, Microsoft Teams e nas páginas web da sua própria aplicação. Você escreve seu bot uma vez, e o Converse trata dos webhooks, threads e formatos de mensagem de cada plataforma.

Por exemplo, você pode criar um bot de suporte que responde perguntas nos canais do Slack da sua equipe, responde a novos issues do GitHub e conversa com clientes na página de ajuda da sua aplicação. O Converse também se integra ao [Laravel AI SDK](/docs/{{version}}/ai-sdk), para que um agente de IA possa responder às mensagens do seu bot enquanto o Converse gerencia a memória da conversa, os indicadores de digitação, as [ferramentas](#agent-tools) e as [aprovações de ferramentas](#tool-approvals).

Se você estiver começando um novo projeto de agente do zero, confira o [Agent Kit](/docs/{{version}}/agent-kit), que já vem com o Converse e o AI SDK configurados.

<a name="installation"></a>
## Instalação

O Converse requer PHP 8.4 ou superior. Instale-o na sua aplicação com o Composer:

```shell
composer require laravel/converse
```

No próximo passo, execute o comando Artisan `converse:install`:

```shell
php artisan converse:install
```

Este comando publica `config/converse.php`, `routes/bot.php` e as migrações do Converse e do AI SDK. Ele também gera um agente `Assistant` em `app/Ai/Agents`, registra-o como o bot `assistant` e oferece executar as migrações do seu banco de dados.

Durante a instalação, o comando pergunta se você pretende criar um chat web. Responder sim registra o bot `assistant` na conexão `web` e, em uma aplicação Inertia usando Vue ou React, cria a estrutura da página de chat descrita no [guia de chat web](#web-chat). Responder não deixa `assistant` sem conexões de plataforma até você adicioná-las em `routes/bot.php`. Você pode pular essa pergunta passando `--without-web`.

O agente `Assistant` usa o provider padrão do AI SDK, então adicione as credenciais do seu provider, como `OPENAI_API_KEY`, ao `.env`. Para configurar outro provider, confira o [guia de configuração do AI SDK](/docs/{{version}}/ai-sdk#configuration).

Depois que o Converse estiver instalado, teste o bot `assistant` diretamente no seu terminal com `php artisan converse:chat assistant`. Para saber mais sobre as opções do chat no terminal, confira [conversando pelo terminal](#chatting-from-the-terminal).

> [!WARNING]
> O Converse processa mensagens de plataformas de chat e chats web na sua fila, então seus bots só respondem enquanto um [worker de fila](/docs/{{version}}/queues#running-the-queue-worker) estiver em execução.

<a name="configuration"></a>
## Configuração

O Converse mantém suas configurações em `config/converse.php`. Seu array `connections` pareia cada driver com as credenciais de uma única conta de plataforma, e começa com uma conexão para cada plataforma com suporte:

```php
'connections' => [
    'slack' => [
        'driver' => 'slack',
        'bot_token' => env('SLACK_BOT_TOKEN'),
        'webhook_secret' => env('SLACK_WEBHOOK_SECRET'),
    ],

    'telegram' => [
        'driver' => 'telegram',
        'bot_token' => env('TELEGRAM_BOT_TOKEN'),
        'bot_username' => env('TELEGRAM_BOT_USERNAME'),
        'webhook_secret' => env('TELEGRAM_WEBHOOK_SECRET'),
    ],

    'github' => [
        'driver' => 'github',
        'app_id' => env('GITHUB_APP_ID'),
        'private_key' => env('GITHUB_PRIVATE_KEY'),
        'webhook_secret' => env('GITHUB_WEBHOOK_SECRET'),
    ],

    'teams' => [
        'driver' => 'teams',
        'client_id' => env('TEAMS_CLIENT_ID'),
        'client_secret' => env('TEAMS_CLIENT_SECRET'),
        'tenant_id' => env('TEAMS_TENANT_ID'),
    ],

    'web' => [
        'driver' => 'web',
        // ...
    ],
],
```

Como cada conexão representa uma conta, você pode definir várias conexões usando o mesmo driver, como duas conexões do Slack para workspaces do Slack separados. Para saber sobre as opções da conexão `web`, confira [executando turnos web](#running-web-turns).

<a name="webhooks"></a>
### Webhooks

Cada bot recebe webhooks para suas conexões nesta URL:

```text
{APP_URL}/converse/{bot}/{connection}
```

Por exemplo, um bot chamado `support` recebe webhooks do Slack em `/converse/support/slack`. O Converse verifica e confirma cada webhook recebido imediatamente, e depois processa o evento na sua fila.

Um bot aceita webhooks apenas para conexões [registradas nesse bot](#defining-bots) em `routes/bot.php`. O Converse retorna um código de status `404` para webhooks enviados a qualquer conexão não registrada, incluindo uma requisição de verificação de uma plataforma. Registre o bot na sua conexão antes de configurar a plataforma.

<a name="queues"></a>
### Filas

O Converse usa a conexão de fila padrão e o nome de fila padrão da sua aplicação, a menos que você os substitua com `CONVERSE_QUEUE_CONNECTION` e `CONVERSE_QUEUE_NAME`:

```ini
CONVERSE_QUEUE_CONNECTION=redis
CONVERSE_QUEUE_NAME=converse
```

Jobs enfileirados que respondem às mensagens dos seus bots atingem o timeout após 60 segundos por padrão. Se seus agentes chamarem várias ferramentas lentas, aumente o limite com `CONVERSE_TURN_TIMEOUT`, mantendo o valor de [`retry_after`](/docs/{{version}}/queues#job-expiration) da sua conexão de fila maior que o timeout:

```ini
CONVERSE_TURN_TIMEOUT=180
```

Este timeout também se aplica aos turnos de chat web, como abordado em [executando turnos web](#running-web-turns).

<a name="rate-limits"></a>
### Limitações de Taxa

Quando o Slack, Telegram, GitHub ou Microsoft Teams aplica limitação de taxa a uma requisição de API, o Converse aguarda pelo período que a plataforma solicita antes de tentar novamente. Para esperas curtas, de até 5 segundos por padrão, o Converse pausa o job e tenta a requisição novamente no mesmo lugar. Você pode ajustar esse limiar adicionando `rate_limit_wait` ao array `turns` em `config/converse.php`:

```php
'turns' => [
    // ...
    'rate_limit_wait' => 10,
],
```

Para esperas mais longas, o Converse libera o job de volta para a sua [fila](#queues) para que ele seja executado novamente quando a espera expirar, e também libera ações, reações e comandos com limitação de taxa de volta para a fila. Cada job tem até 3 tentativas por padrão, que você pode alterar com `max_attempts` no array `turns`. Quando as tentativas acabam, o Converse descarta o turno sem enviar uma mensagem de falha. Como os drivers de fila `sync`, `deferred` e `background` não conseguem adiar jobs, um job com limitação de taxa nesses drivers falha imediatamente, e o Converse reprocessa suas mensagens quando a próxima mensagem chegar.

Um manipulador retentado é executado desde o início, então ele reenvia quaisquer mensagens que tenha enviado antes de atingir a limitação de taxa. Para um bot de agente, o Converse guarda em cache a resposta concluída e a envia na próxima tentativa sem fazer um novo prompt ao agente, a menos que uma nova mensagem tenha chegado nesse meio-tempo.

Fora de um turno, como nos seus próprios jobs enfileirados, uma requisição com limitação de taxa lança `RateLimitedException`. Chame seu método `retryAfter` para obter o número de segundos a aguardar:

```php
use Laravel\Converse\Exceptions\RateLimitedException;

try {
    $thread->send('Your deployment finished.');
} catch (RateLimitedException $exception) {
    $this->release($exception->retryAfter());
}
```

<a name="database-and-cache"></a>
### Banco de Dados, Cache e Armazenamento

O Converse armazena threads e mensagens na conexão de banco de dados padrão da sua aplicação, e usa seu store de cache padrão para bloquear cada thread enquanto um bot a responde. O store de cache precisa oferecer suporte a [locks atômicos](/docs/{{version}}/cache#atomic-locks), e se você executar workers de fila em vários servidores, todos os workers precisam compartilhar o mesmo store de cache. Defina `CONVERSE_DB_CONNECTION` e `CONVERSE_CACHE_STORE` para escolher uma conexão de banco de dados ou um store de cache diferente:

```ini
CONVERSE_DB_CONNECTION=pgsql
CONVERSE_CACHE_STORE=redis
```

O Converse salva [arquivos enviados pelos usuários](#attachments) no disco de filesystem padrão da sua aplicação. Como um worker de fila armazena cada arquivo enquanto trata a mensagem e seu servidor web pode servi-lo depois ao navegador, ambos os processos precisam conseguir acessar o mesmo disco. Quando seus workers de fila são executados em servidores separados do seu servidor web, como no [Laravel Cloud](https://cloud.laravel.com), armazene anexos em object storage, como um bucket S3.

<a name="platforms"></a>
## Plataformas

O Converse vem com drivers para Slack, Telegram, GitHub e Microsoft Teams. Cada plataforma requer suas próprias credenciais e envia webhooks para uma URL HTTPS pública, como seu domínio no [Laravel Cloud](https://cloud.laravel.com) ou um túnel do [Laravel Herd](https://herd.laravel.com), [Expose](https://expose.dev) ou [Ngrok](https://ngrok.com/).

Execute o comando Artisan `converse:setup` para conectar uma plataforma e gravar suas credenciais no seu arquivo `.env` local. Se a URL do webhook apontar para um ambiente implantado, copie essas variáveis também para seu ambiente de produção. Você pode executar `converse:setup` novamente sempre que sua URL mudar, e passe `--bot` quando vários bots compartilharem uma conexão.

<a name="slack"></a>
### Slack

A maneira mais rápida de conectar um bot do Slack é com `converse:setup`. Primeiro, certifique-se de ter [registrado seu bot na conexão `slack`](#webhooks), e depois execute:

```shell
php artisan converse:setup slack
```

O comando cria o aplicativo Slack com um token de configuração do aplicativo que você pode gerar em **Your App Configuration Tokens** em [api.slack.com/apps](https://api.slack.com/apps). O Converse não salva esse token. Depois que você instalar o aplicativo e colar seu token de bot, o comando grava `SLACK_BOT_TOKEN` e `SLACK_WEBHOOK_SECRET` no `.env` e aponta o aplicativo para sua URL de webhook, que o Slack verifica imediatamente.

<a name="configuring-slack-manually"></a>
#### Configurando o Slack Manualmente

Se preferir criar o aplicativo Slack você mesmo, certifique-se de que sua aplicação está acessível em uma URL HTTPS pública e de que seu bot está [registrado na conexão `slack`](#webhooks) primeiro, porque o Slack envia uma requisição de verificação assim que você cria o aplicativo. Durante o desenvolvimento local, exponha sua aplicação com um túnel como [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/), [Expose](https://expose.dev) ou [Ngrok](https://ngrok.com/).

Abra [api.slack.com/apps](https://api.slack.com/apps), clique em **Create New App**, escolha **From a manifest** e selecione seu workspace. Cole o manifesto abaixo, substituindo `support` pelo nome do seu bot e cada URL pela [URL de webhook](#webhooks) do seu bot:

```json
{
    "display_information": {
        "name": "support"
    },
    "features": {
        "app_home": {
            "home_tab_enabled": false,
            "messages_tab_enabled": true,
            "messages_tab_read_only_enabled": false
        },
        "bot_user": {
            "display_name": "support",
            "always_online": true
        },
        "agent_view": {
            "agent_description": "Answers questions from the support team."
        },
        "slash_commands": [
            {
                "command": "/support",
                "url": "https://example.com/converse/support/slack",
                "description": "Talk to the support bot",
                "should_escape": false
            }
        ]
    },
    "oauth_config": {
        "scopes": {
            "bot": [
                "app_mentions:read",
                "assistant:write",
                "channels:history",
                "channels:read",
                "chat:write",
                "chat:write.public",
                "commands",
                "files:read",
                "files:write",
                "groups:history",
                "groups:read",
                "im:history",
                "im:read",
                "im:write",
                "mpim:history",
                "mpim:read",
                "reactions:read",
                "reactions:write",
                "users:read"
            ]
        },
        "pkce_enabled": false
    },
    "settings": {
        "event_subscriptions": {
            "request_url": "https://example.com/converse/support/slack",
            "bot_events": [
                "app_mention",
                "message.channels",
                "message.groups",
                "message.im",
                "message.mpim",
                "reaction_added",
                "reaction_removed"
            ]
        },
        "interactivity": {
            "is_enabled": true,
            "request_url": "https://example.com/converse/support/slack"
        },
        "org_deploy_enabled": false,
        "socket_mode_enabled": false,
        "token_rotation_enabled": false,
        "is_mcp_enabled": false
    }
}
```

Depois que você cria o aplicativo Slack, o Slack avisa que a URL de requisição ainda não foi verificada. Isso é esperado, porque o Converse rejeita a requisição de verificação do Slack até você configurar o signing secret.

Instale o aplicativo Slack no seu workspace e, em seguida, copie o "Bot User OAuth Token" de **Install App** e o "Signing Secret" de **Basic Information** para suas variáveis de ambiente:

```ini
SLACK_BOT_TOKEN=xoxb-your-bot-token
SLACK_WEBHOOK_SECRET=your-signing-secret
```

Reimplante sua aplicação e, em seguida, clique em **Click here to verify** no aviso na página **App Manifest**. O Slack reenvia o desafio de verificação e o Converse confirma o endpoint.

Em seguida, convide o bot para todos os canais que ele deve ler, enviando `/invite @support` em cada canal. O bot recebe mensagens diretas sem um convite. Reinstale o aplicativo Slack no seu workspace sempre que alterar seus scopes.

Seu bot responde ao comando de barra `/support` do manifesto apenas quando seu [manipulador](#creating-handlers) implementa `HandlesCommands`, porque bots de agente não respondem a comandos de barra por conta própria. Se você não precisar de comandos de barra, remova o bloco `slash_commands` do manifesto.

<a name="telegram"></a>
### Telegram

A maneira mais rápida de conectar um bot do Telegram é com `converse:setup`. Primeiro, certifique-se de ter [registrado seu bot na conexão `telegram`](#webhooks), e depois execute:

```shell
php artisan converse:setup telegram
```

O comando guia você pela criação do bot com [@BotFather](https://t.me/botfather), grava `TELEGRAM_BOT_TOKEN`, `TELEGRAM_BOT_USERNAME` e `TELEGRAM_WEBHOOK_SECRET` no `.env`, e registra a URL de webhook do seu bot no Telegram.

<a name="configuring-telegram-manually"></a>
#### Configurando o Telegram Manualmente

Se preferir configurar o bot você mesmo, envie `/newbot` para [@BotFather](https://t.me/botfather). Adicione o token do bot, seu nome de usuário sem o `@` e um secret de webhook aleatório ao `.env`. O Telegram permite letras, números, underscores e hífens no secret:

```ini
TELEGRAM_BOT_TOKEN=123456789:your-bot-token
TELEGRAM_BOT_USERNAME=support_bot
TELEGRAM_WEBHOOK_SECRET=your-random-secret
```

Em seguida, registre a URL de webhook e o secret do bot no Telegram, substituindo seu token de bot, a URL de webhook e o secret:

```shell
curl -X POST "https://api.telegram.org/bot<your-bot-token>/setWebhook" \
    -d "url=https://example.com/converse/support/telegram" \
    -d "secret_token=<your-webhook-secret>" \
    -d "allowed_updates=[\"message\",\"edited_message\",\"channel_post\",\"edited_channel_post\",\"callback_query\",\"message_reaction\"]"
```

Por padrão, o modo de privacidade do Telegram limita um bot a mensagens de grupo endereçadas diretamente a ele, como comandos e respostas ao bot. Para receber todas as mensagens de um grupo, envie `/setprivacy` ao BotFather, escolha "Disable", e depois remova o bot de cada grupo e adicione-o novamente. O Telegram também entrega eventos de reação apenas a bots que são administradores do grupo.

No Telegram, cada chat é um canal. Em um grupo com tópicos habilitados, cada tópico é sua própria thread. Caso contrário, todo o chat é uma única thread.

<a name="github"></a>
### GitHub

No GitHub, um repositório é um canal, cada issue ou pull request é uma thread, e cada comentário é uma mensagem. Seu bot publica comentários como um aplicativo GitHub.

A maneira mais rápida de conectar um bot do GitHub é com `converse:setup`. Primeiro, certifique-se de ter [registrado seu bot na conexão `github`](#webhooks), e depois execute:

```shell
php artisan converse:setup github
```

O comando abre uma página do GitHub preenchida com as permissões, eventos e URL de webhook de que seu bot precisa. Depois que você confirmar no GitHub, o comando grava `GITHUB_APP_ID`, `GITHUB_PRIVATE_KEY`, `GITHUB_WEBHOOK_SECRET`, `GITHUB_CLIENT_ID` e `GITHUB_CLIENT_SECRET` no `.env` e imprime um link para instalar o aplicativo.

<a name="configuring-github-manually"></a>
#### Configurando o GitHub Manualmente

Se preferir criar o aplicativo GitHub você mesmo, abra **Settings > Developer settings > GitHub Apps** para seu usuário ou organização, clique em **New GitHub App** e configure estas definições:

<div class="content-list" markdown="1">

- **URL do Webhook**: A [URL de webhook](#webhooks) do seu bot, como `https://example.com/converse/support/github`.
- **Secret do webhook**: Uma string aleatória que o Converse usa para verificar cada webhook.
- **Permissões do repositório**: "Leitura e escrita" para **Issues** e **Pull requests**, e "Somente leitura" para **Metadata**.
- **Eventos de inscrição**: **Issues**, **Issue comment**, **Pull request** e **Pull request review comment**.
- **Onde este aplicativo GitHub pode ser instalado?**: "Qualquer conta" se o aplicativo deve atender contas além da sua.

</div>

Depois que você criar o aplicativo, copie seu "App ID" e clique em **Generate a private key**. Instale o aplicativo nos repositórios que seu bot atende e, em seguida, adicione o App ID, a chave privada e o secret do webhook ao `.env`. Envolva a chave entre aspas duplas para que ela possa ocupar várias linhas, ou passe uma URL `file://` apontando para o arquivo da chave:

```ini
GITHUB_APP_ID=123456
GITHUB_WEBHOOK_SECRET=your-random-secret
GITHUB_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----
MIIEpAIBAAKCAQEA...
-----END RSA PRIVATE KEY-----"

# Or...
GITHUB_PRIVATE_KEY=file:///path/to/your-app.private-key.pem
```

Para repositórios hospedados no GitHub Enterprise Server, adicione uma opção `base_url` com a URL da API da sua instância à conexão `github` em `config/converse.php`:

```php
'github' => [
    'driver' => 'github',
    // ...
    'base_url' => 'https://github.example.com/api/v3',
],
```

<a name="github-platform-differences"></a>
#### Diferenças da Plataforma GitHub

O corpo de um issue ou pull request é a primeira mensagem da sua thread. Comentários na aba **Files changed** de um pull request formam threads separadas, então a resposta do seu bot aparece sob o comentário de revisão ao qual ela responde. O Converse trata tanto `@{slug}` quanto `@{slug}[bot]` como menções, onde `{slug}` é o slug do seu aplicativo GitHub.

O GitHub renderiza comentários como GitHub Flavored Markdown. O Converse publica strings simples como texto literal, então caracteres Markdown são escapados e handles `@` não notificam ninguém. Para formatar um comentário ou mencionar um usuário, envie uma instância de [`Markdown`](#sending-messages). O Converse também renderiza [cards](#cards) como Markdown, transformando botões de link em links e outros controles em rótulos em negrito.

Como o GitHub não oferece suporte a botões interativos, requisições de [aprovação de ferramentas](#tool-approvals) pedem que o usuário responda com uma palavra como `approve` ou `reject`. A resposta pode mencionar o bot, como em `@support approve`.

No GitHub, o método `id` do [usuário](#bot-events) de um evento retorna o login do GitHub do autor, como `taylorotwell`.

Seu bot pode adicionar e remover as oito reações que o GitHub suporta, que correspondem a estes casos do enum `Emoji`: `ThumbsUp`, `ThumbsDown`, `Laugh`, `Thinking`, `Heart`, `Party`, `Rocket` e `Eyes`. O GitHub não entrega eventos de reação ao seu bot, e embora seu bot possa editar o corpo de um issue ou pull request, ele não pode excluí-lo. Para verificar quais outros recursos o GitHub suporta, confira a tabela de [capacidades](#capabilities).

<a name="microsoft-teams"></a>
### Microsoft Teams

No Microsoft Teams, um chat pessoal com seu bot é uma mensagem direta, e um chat em grupo é um canal com uma única thread. Em um canal do Teams, cada postagem e suas respostas formam uma thread, então seu bot responde na cadeia de respostas onde foi mencionado.

A maneira mais rápida de conectar um bot do Teams é com `converse:setup`. Primeiro, certifique-se de ter [registrado seu bot na conexão `teams`](#webhooks), e depois execute:

```shell
php artisan converse:setup teams
```

Você precisará de uma conta Microsoft 365 que possa enviar aplicativos personalizados do Teams. O comando não pode definir o endpoint de mensagens do bot para você, então ele mostra sua URL de webhook e guia você pela criação do bot no [Teams Developer Portal](https://dev.teams.microsoft.com/bots). Depois que você colar o ID do bot, o client secret e o ID do tenant, o comando os verifica com o Microsoft Entra e grava `TEAMS_CLIENT_ID`, `TEAMS_CLIENT_SECRET` e `TEAMS_TENANT_ID` no `.env`.

<a name="configuring-microsoft-teams-manually"></a>
#### Configurando o Microsoft Teams Manualmente

Se preferir configurar o bot você mesmo, abra **Tools > Bot management** no [Teams Developer Portal](https://dev.teams.microsoft.com/bots) e crie um novo bot. Em **Configure**, escolha **HTTPS endpoint** e insira a [URL de webhook](#webhooks) do seu bot, como `https://example.com/converse/support/teams`. Em **Client secrets**, adicione um secret e copie seu valor. Em seguida, adicione o ID do bot, o secret e o ID do tenant do Microsoft Entra ao `.env`:

```ini
TEAMS_CLIENT_ID=00000000-0000-0000-0000-000000000000
TEAMS_CLIENT_SECRET=your-client-secret
TEAMS_TENANT_ID=00000000-0000-0000-0000-000000000000
```

Para enviar uma mensagem ao bot, adicione-o a um aplicativo do Teams em **Apps > App features > Bot** no Developer Portal e escolha **Preview in Teams**.

> [!WARNING]
> Quando `TEAMS_TENANT_ID` está vazio, o bot é multitenant e aceita mensagens de qualquer organização Microsoft 365 que o instale. Defina o ID do tenant para limitar o bot à sua própria organização.

<a name="microsoft-teams-platform-differences"></a>
#### Diferenças da Plataforma Microsoft Teams

Por padrão, o Teams envia ao seu bot apenas as mensagens de canal e de chat em grupo que o mencionam. O Converse remove a menção do próprio bot do texto da mensagem e transforma menções a outras pessoas em `@Name`.

No Teams, o método `id` do [usuário](#bot-events) de um evento retorna o ID de objeto do Microsoft Entra da pessoa, ou seu ID de usuário do Teams quando o Teams não envia um. O Converse publica strings simples como texto simples. Para formatar uma mensagem ou mencionar um usuário, envie uma instância de [`Markdown`](#sending-messages).

O Converse renderiza [cards](#cards) como Adaptive Cards, então botões, menus e [aprovações de ferramentas](#tool-approvals) funcionam como no Slack. Bots do Teams não podem adicionar reações nem enviar mensagens efêmeras, e o Converse não baixa arquivos que os usuários enviam no Teams. Para verificar quais outros recursos o Teams suporta, confira a tabela de [capacidades](#capabilities).

<a name="github-installation-tokens"></a>
#### Tokens de Instalação do GitHub

Às vezes, outro cliente do GitHub, como o servidor MCP do GitHub, deve agir como seu bot. Em vez de assinar você mesmo um token de aplicativo GitHub, você pode pedir ao driver do GitHub um token de acesso de instalação usando o método `installationToken`. Como `Converse::connection` pode retornar qualquer driver, verifique se é `GithubDriver` antes de chamá-lo:

```php
use Laravel\Converse\Drivers\Github\GithubDriver;
use Laravel\Converse\Facades\Converse;

$github = Converse::connection('github');

if ($github instanceof GithubDriver) {
    $token = $github->installationToken('laravel/converse');
}
```

Por padrão, o token só pode acessar o repositório que você nomear, o que o torna seguro para entregar às ferramentas de um agente. Se o cliente precisar de todos os repositórios que a instalação do seu aplicativo GitHub atende, defina o argumento `scoped` como `false`. O Converse então retorna o mesmo token que usa para suas próprias requisições ao GitHub:

```php
$token = $github->installationToken('laravel/converse', scoped: false);
```

Tokens de instalação do GitHub expiram após uma hora. O Converse guarda cada token em cache e o substitui antes que expire, então você deve chamar `installationToken` cada vez que precisar de um token, em vez de armazenar o valor por conta própria.

<a name="defining-bots"></a>
## Definindo Bots

Você registra bots em `routes/bot.php` com a fachada `Converse`. Executar `converse:install` já registra o bot `assistant` ali:

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connections([
        'web',
        // 'slack',
        // 'telegram',
    ]);
```

Cada bot tem um nome, uma ou mais [conexões](#configuration), e um agente de IA ou um manipulador que responde às mensagens recebidas:

<div class="content-list" markdown="1">

- Um **bot de agente** responde mensagens com um [agente de IA](#ai-agents) e é registrado com `Converse::agent`. Escolha um bot de agente para conversas abertas, como responder perguntas de suporte.
- Um **bot manipulador** responde mensagens com uma classe [manipuladora](#handlers) em PHP que você escreve e é registrado com `Converse::bot`. Escolha um bot manipulador para comandos e fluxos de trabalho previsíveis, como executar uma implantação quando alguém digita `/deploy`.

</div>

Um bot de agente também pode ser pareado com um manipulador para eventos específicos como comandos de barra. Para saber como eles funcionam juntos, confira [combinando agentes e manipuladores](#combining-agents-and-handlers).

Gere um agente com `php artisan make:bot SupportAgent --agent`, ou um manipulador com `php artisan make:bot DeployBot`. Para saber como personalizar cada classe, confira [bots de agente](#agent-bots) e [criando manipuladores](#creating-handlers). Registre-os em `routes/bot.php` usando `connection` para um ou mais nomes de conexão, ou `connections` para um array:

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\DeployBot;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack', 'telegram');

Converse::bot('deploy', DeployBot::class)
    ->connection('slack');
```

Cada vez que um bot responde a novas mensagens em uma thread é chamado de "turno". O Converse executa no máximo um turno por thread por vez.

Para inspecionar todos os bots registrados e suas conexões, execute o comando Artisan `converse:list`:

```shell
php artisan converse:list
```

<a name="chatting-from-the-terminal"></a>
### Conversando pelo Terminal

Enquanto cria um bot, você pode conversar com ele localmente no seu terminal usando `converse:chat`:

```shell
php artisan converse:chat support
```

Para conversar como um dos usuários da sua aplicação, passe o ID do usuário para `--user`. O Converse carrega o usuário por meio do guard configurado na conexão `web` do bot, ou do guard padrão da sua aplicação, e o processa pelo seu [resolvedor de usuário](#identifying-web-users) se você tiver definido um. O método `user` de cada evento de bot retorna esse usuário, e um bot de agente o recebe como seu [`$participant`](#agent-bots), como na conexão `web`:

```shell
php artisan converse:chat support --user=1
```

O chat no terminal é executado de forma síncrona no seu shell, então ele não precisa de uma plataforma de chat, de uma implantação ou de um worker de fila. Para bots de agente, ele também imprime cada chamada de ferramenta que o agente faz.

Cada linha que você digita chega como uma mensagem direta. Se um manipulador implementa `HandlesMentions` sem implementar `HandlesDirectMessages` ou `HandlesMessages`, o Converse entrega mensagens do terminal a `handleMention`, então o manipulador gerado por `make:bot` as responde já de início.

Linhas que começam com `/` chegam como comandos de barra, exceto pelos comandos internos do chat no terminal, que você pode listar digitando `/help`. Digite `exit` ou pressione Escape para sair do chat. O comando imprime o ID da thread para que você possa retomar a conversa depois com `--thread`. Ao retomar uma conversa de usuário, passe o mesmo ID de `--user` com o qual você começou.

Você pode omitir o nome do bot quando sua aplicação define apenas um bot. Você também pode passar uma mensagem como segundo argumento para enviar um único prompt, imprimir a resposta e sair:

```shell
php artisan converse:chat support "Where is my order?"
```

<a name="debouncing-messages"></a>
### Aplicando Debounce às Mensagens

As pessoas costumam enviar várias mensagens curtas em sequência em vez de um único parágrafo. Chame `debounce` para aguardar alguns segundos depois que uma mensagem chega antes de iniciar um turno, para que o Converse agrupe mensagens seguintes no mesmo turno:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->debounce(3);
```

Para aplicar um atraso de debounce padrão a todos os bots, defina `CONVERSE_TURN_DEBOUNCE` no `.env`.

<a name="middleware"></a>
### Middleware

Os middleware permitem inspecionar, transformar ou descartar eventos de bot recebidos antes que seu bot os trate. Gere uma classe de middleware em `app/Bots/Middleware` com `make:bot-middleware`:

```shell
php artisan make:bot-middleware EnsureUserIsEmployee
```

Chame `$next($event)` para passar o evento ao seu bot, ou retorne `null` para descartá-lo:

```php
<?php

namespace App\Bots\Middleware;

use Closure;
use Laravel\Converse\Contracts\BotEvent;

class EnsureUserIsEmployee
{
    /**
     * Handle an incoming bot event.
     */
    public function handle(BotEvent $event, Closure $next): mixed
    {
        if (! in_array($event->user()->id(), config('services.slack.employees', []))) {
            return null;
        }

        return $next($event);
    }
}
```

Anexe middleware a um bot em `routes/bot.php` com `middleware`, que aceita nomes de classe, closures e instâncias de middleware:

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\Middleware\EnsureUserIsEmployee;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->middleware(EnsureUserIsEmployee::class);
```

Por exemplo, para restringir um bot a mensagens diretas, passe uma closure que descarta todos os outros eventos:

```php
use App\Ai\Agents\SupportAgent;
use Closure;
use Laravel\Converse\Contracts\BotEvent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->middleware(function (BotEvent $event, Closure $next) {
        return $event->isDirectMessage() ? $next($event) : null;
    });
```

Quando o Converse [agrupa](#batched-messages) mensagens que chegam no meio de um turno no próximo turno, seu middleware é executado uma vez para cada mensagem do lote. Uma mensagem que seu middleware descartar fica fora do turno, e a mensagem mais recente que passar o coloca em andamento.

O middleware também é executado para turnos [agendados](#scheduled-turns) e [promovidos por prompt](#prompting-agents), onde o usuário é anônimo, então o `EnsureUserIsEmployee` acima os descartaria. Verifique `$event->isScheduled()` se quiser permitir que esses turnos prossigam.

<a name="ai-agents"></a>
## Agentes de IA

Qualquer agente criado com o [Laravel AI SDK](/docs/{{version}}/ai-sdk) pode responder às mensagens de um bot. O Converse instala o AI SDK como dependência, e `converse:install` publica as migrações de que os agentes precisam para armazenar o histórico de conversas.

<a name="agent-bots"></a>
### Bots de Agente

Um agente que responde às mensagens de um bot deve usar a trait [`RemembersConversations`](/docs/{{version}}/ai-sdk#remembering-conversations) do AI SDK para manter as mensagens anteriores de cada thread no seu histórico de conversas. Executar `make:bot` com `--agent` gera um agente com essa trait já aplicada, ou você pode gerar um com o comando `make:agent` do AI SDK e adicionar a trait por conta própria:

```shell
php artisan make:bot SupportAgent --agent
```

Depois de registrado com `Converse::agent`, o agente responde a menções, mensagens diretas e mensagens em threads inscritas, e o Converse mostra um indicador de digitação enquanto ele trabalha. Diferentemente de um bot manipulador, um bot de agente não aguarda um turno em andamento terminar: se uma nova mensagem chegar no meio de um turno, o Converse interrompe o turno atual e inicia um novo com todas as mensagens em espera. Interromper um turno não desfaz o trabalho que uma ferramenta já executou.

No Slack, Telegram e `converse:chat`, bots de agente não respondem a comandos de barra. Para tratar comandos de barra, [pareie o agente com um manipulador](#combining-agents-and-handlers) que implemente `HandlesCommands`. Na conexão `web`, uma mensagem que começa com `/` é tratada como comando de barra apenas quando o manipulador do bot implementa `HandlesCommands`. Caso contrário, ela chega ao agente como uma mensagem comum.

Por padrão, um bot de agente se inscreve em todas as threads em que alguém o menciona, então respostas seguintes não precisam de outra menção. Chame `unsubscribeFromMentions` em `routes/bot.php` para exigir uma menção em cada mensagem:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->unsubscribeFromMentions();
```

Se você precisar escolher qual agente trata um turno em tempo de execução, passe uma closure a `Converse::agent`. O Converse passa a `Thread` atual à closure:

```php
use App\Ai\Agents\ConciergeAgent;
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;

Converse::agent('support', fn (Thread $thread) => $thread->isDirectMessage()
    ? new ConciergeAgent
    : new SupportAgent
)->connection('slack');
```

Sua closure também pode declarar um parâmetro `$message` para receber o `BotEvent` mais recente, como para passar o remetente ao seu agente. Em turnos agendados e [promovidos por prompt](#prompting-agents), esse usuário é anônimo:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Contracts\BotEvent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', fn (BotEvent $message) => new SupportAgent($message->user()))
    ->connection('slack');
```

Na [`conexão web`](#web-chat), ou ao [conversar pelo terminal](#chatting-from-the-terminal) com `--user`, sua closure também pode declarar um parâmetro `$participant` para receber o proprietário do chat. Normalmente, é o usuário autenticado da sua aplicação, então você pode passá-lo ao seu agente e suas ferramentas para limitar consultas aos seus próprios registros:

```php
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', fn (?User $participant) => new Assistant($participant))
    ->connection('web');
```

> [!WARNING]
> Turnos web são executados na sua fila, onde nenhum usuário está autenticado, então `auth()->user()` retorna `null` dentro do seu agente e suas ferramentas. Passe `$participant` ao seu agente em vez disso. `$participant` é `null` para [convidados](#allowing-guests) e em outras conexões, a menos que você converse pelo terminal com `--user`.

<a name="agent-tools"></a>
### Ferramentas do Agente

O Converse oferece a todos os bots de agente ferramentas internas para interagir com a thread atual. Com essas ferramentas, um agente pode ler o histórico da thread, consultar usuários e canais, baixar anexos, adicionar e remover reações e gerenciar inscrições de threads. As ferramentas são agrupadas por capacidade:

<div class="overflow-auto">

| Grupo | Ferramentas | Habilitado por Padrão |
| --- | --- | --- |
| `threadContext` | `ListMessages`, `ListUsers`, `GetUser`, `GetChannel`, `DownloadAttachment` | Sim |
| `reactions` | `AddReaction`, `RemoveReaction` | Sim |
| `subscriptions` | `Subscribe`, `Unsubscribe` | Sim |
| `messaging` | `SendMessage`, `EditMessage`, `DeleteMessage`, `UpdateStatus` | Não |
| `cards` | `SendCard`, `EditCard` | Não |

</div>

O Converse registra apenas as ferramentas com suporte na thread atual. Por exemplo, ferramentas de reação são registradas apenas quando a plataforma suporta [reações](#capabilities), e `ListUsers`, `GetChannel`, `Subscribe` e `Unsubscribe` não são registradas em mensagens diretas. Como um chat web tem um único usuário e nenhum canal, agentes na conexão `web` não recebem nenhuma das ferramentas padrão.

Para desativar ferramentas padrão específicas para um bot de agente, chame `withoutTools` em `routes/bot.php`:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Ai\Tools\Subscribe;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->withoutTools([Subscribe::class]);
```

Os grupos `messaging` e `cards` são desativados por padrão. Para habilitá-los, retorne-os do método `tools` do seu agente usando `Converse::tools()`:

```php
use Laravel\Converse\Facades\Converse;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Converse::tools()->messaging(),
        ...Converse::tools()->cards(),
    ];
}
```

As ferramentas `cards` permitem que um agente envie [cards](#cards) interativos com botões. Clicar em um desses botões inicia um novo turno para o agente. Para tratar cliques em botões com seu próprio código PHP, em vez disso, [pareie o agente com um manipulador](#combining-agents-and-handlers) que implemente [`HandlesActions`](#handling-button-clicks). O Converse ainda trata automaticamente os botões de aprovação de ferramentas.

No Slack, você também pode retornar `SendEphemeralMessage` do método `tools` do seu agente para enviar uma resposta visível apenas ao usuário que iniciou o turno. Diferentemente das ferramentas agrupadas, `SendEphemeralMessage` [requer aprovação](#tool-approvals) por padrão. Chame `withoutApproval` se o agente deve enviar mensagens efêmeras sem perguntar:

```php
use Laravel\Converse\Ai\Tools\Slack\SendEphemeralMessage;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        (new SendEphemeralMessage)->withoutApproval(),
    ];
}
```

Suas próprias [ferramentas do AI SDK](/docs/{{version}}/ai-sdk#tools) são executadas ao lado das ferramentas do Converse. Para registrar uma ferramenta personalizada condicionalmente com base na thread, adicione um método `shouldRegister` à ferramenta. O Converse passa a `Thread` atual, injeta quaisquer outras dependências com type-hint a partir do [service container](/docs/{{version}}/container) e registra a ferramenta apenas quando o método retorna `true`:

```php
use Laravel\Converse\Enums\Capability;
use Laravel\Converse\Thread;

/**
 * Determine if the tool should be registered for the given thread.
 */
public function shouldRegister(Thread $thread): bool
{
    return $thread->supports(Capability::EditMessage);
}
```

O Converse chama `shouldRegister` apenas quando um bot está respondendo a uma thread. Se você fizer um prompt diretamente ao agente, como em `(new SupportAgent)->prompt('...')`, sua ferramenta personalizada é sempre registrada, enquanto os grupos retornados por `Converse::tools()` ficam vazios porque exigem uma thread ativa.

<a name="using-the-current-thread-in-tools"></a>
#### Usando a Thread Atual nas Ferramentas

Suas ferramentas personalizadas também podem agir sobre a thread atual, como enviar um card. Resolva `Laravel\Converse\ThreadContext` a partir do [service container](/docs/{{version}}/container) e chame seu método `thread`, que retorna `null` quando você faz um prompt ao agente diretamente fora de um bot:

```php
use App\Models\Order;
use Laravel\Ai\Tools\Request;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Text;
use Laravel\Converse\ThreadContext;
use Stringable;

/**
 * Execute the tool.
 */
public function handle(Request $request): Stringable|string
{
    $thread = app(ThreadContext::class)->thread();

    if ($thread === null) {
        return 'This tool may only be used in a chat.';
    }

    $order = Order::findOrFail($request['order_id']);

    $thread->send(
        Card::make("Order #{$order->id}")
            ->withChildren(Text::make("**Total:** {$order->total}"))
            ->withFallback("Order #{$order->id}"),
    );

    return 'The order card was sent.';
}
```

<a name="tool-approvals"></a>
### Aprovações de Ferramentas

Sempre que um bot de agente chama uma ferramenta que [requer aprovação](/docs/{{version}}/ai-sdk#human-tool-approval), o Converse pausa o turno e envia um card com botões **Approve** e **Reject**. Assim que o usuário responde, o Converse retoma o turno. Suas próprias ferramentas que requerem aprovação funcionam automaticamente, sem configuração adicional.

> [!NOTE]
> Aprovações de ferramentas requerem um agente que use a trait `RemembersConversations`.

Os grupos de ferramentas internos do Converse não requerem aprovação por padrão. Para exigir aprovação para ferramentas específicas, passe seus nomes de classe a `requireApproval` no grupo de ferramentas:

```php
use Laravel\Converse\Ai\Tools\SendMessage;
use Laravel\Converse\Facades\Converse;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Converse::tools()->messaging()->requireApproval(SendMessage::class),
    ];
}
```

Chamar `requireApproval` sem argumentos exige aprovação para todas as ferramentas desse grupo que a suportam. As ferramentas `threadContext` e `UpdateStatus` nunca requerem aprovação.

Apenas o usuário cuja mensagem iniciou o turno pode responder à requisição de aprovação. Em turnos [agendados](#scheduled-turns) e [promovidos por prompt](#prompting-agents), onde nenhum usuário iniciou o turno, qualquer pessoa na thread pode responder.

Os usuários podem responder clicando em um botão ou respondendo com uma única palavra como `yes`, `approve`, `no` ou `reject`. Em plataformas sem botões, como o [GitHub](#github-platform-differences), responder com texto é a única opção.

O card de aprovação mostra todos os argumentos da ferramenta na íntegra. Se os argumentos forem grandes demais para a plataforma exibir, o Converse se recusa a executar a ferramenta e notifica o usuário na thread de que a requisição era grande demais para revisar.

Em plataformas de chat, aprovações pendentes expiram após uma hora por padrão. Para alterar essa duração, adicione `approval_ttl` em segundos ao array `turns` em `config/converse.php`:

```php
'turns' => [
    // ...
    'approval_ttl' => 7200,
],
```

O Converse despacha os [eventos](/docs/{{version}}/events) `ApprovalRequested` e `ApprovalResolved` em plataformas de chat conforme as aprovações são solicitadas e decididas. Registre listeners no método `boot` de `AppServiceProvider` para auditar ou registrar cada decisão:

```php
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Log;
use Laravel\Converse\Events\ApprovalResolved;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Event::listen(function (ApprovalResolved $event) {
        Log::info('Tool approval resolved.', ['approved' => $event->isApproved()]);
    });
}
```

Na conexão `web`, o navegador renderiza e envia requisições de aprovação, em vez disso, e o Converse despacha `WebApprovalRequested` e `WebApprovalResolved`. Para tratar aprovações no seu frontend, confira [aprovando ferramentas no navegador](#approving-tools-in-the-browser).

<a name="scheduled-turns"></a>
### Turnos Agendados

Um bot de agente pode ser executado em um agendamento pelo [agendador de tarefas](/docs/{{version}}/scheduling) do Laravel. Em `routes/bot.php`, chame `schedule` com um prompt e um nome de agendamento opcional, chame `in` para escolher um destino e encadeie qualquer [método de frequência do agendador](/docs/{{version}}/scheduling#schedule-frequency-options):

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->schedule('Summarize yesterday and flag anything unusual.', 'daily-summary')
    ->in('slack', '#general')
    ->weekdays()
    ->dailyAt('09:00');
```

O segundo argumento opcional nomeia o agendamento para que você possa dispará-lo com `converse:schedule:run`. Como o nome é, por padrão, o nome do bot, dê a cada agendamento um nome único quando um bot definir mais de um.

O método `in` aceita um ID ou nome de canal como `#general` e, no Slack, também aceita um nome de usuário como `@taylor` para enviar uma mensagem direta. Você pode encadear `in` várias vezes para atingir vários destinos, depois de chamar `connection`.

Se o agente decidir que não há nada para relatar, como quando lhe pedem para publicar implantações com falha e nenhuma falhou, o Converse não envia mensagem alguma. Quando o agente publica, os usuários podem responder nessa thread sem mencionar o bot.

Os agendamentos usam o fuso horário da sua aplicação por padrão. Defina `CONVERSE_SCHEDULES_TIMEZONE` no `.env` para alterar o padrão de todos os agendamentos, ou encadeie `timezone` em um único agendamento:

```php
->weekdays()
->dailyAt('09:00')
->timezone('Europe/Lisbon');
```

Para desativar todos os turnos agendados, como na sua máquina local, defina `CONVERSE_SCHEDULES_ENABLED=false` no `.env`.

Liste todos os agendamentos registrados com `converse:schedule:list`, ou despache um imediatamente para sua fila com `converse:schedule:run`:

```shell
php artisan converse:schedule:list

php artisan converse:schedule:run support daily-summary
```

> [!NOTE]
> Turnos agendados requerem um [agendador](/docs/{{version}}/scheduling#running-the-scheduler) em execução e um worker de fila.

<a name="prompting-agents"></a>
### Enviando Prompts aos Agentes

Quando um evento na sua aplicação deve disparar um turno de agente, como uma implantação com falha dentro de um listener de eventos ou job enfileirado, chame `prompt` em uma thread obtida do bot de agente. Como nos turnos agendados, o turno promovido por prompt é executado na sua fila:

```php
use Laravel\Converse\Facades\Converse;

Converse::bot('support')
    ->thread('slack', '#deployments')
    ->prompt("Deployment {$deployment->id} failed. Find out why and tell the team.");
```

Passe um argumento `key` para tornar o prompt idempotente. O Converse ignora qualquer prompt subsequente com a mesma chave na mesma thread, evitando que um job retentado dispare turnos duplicados:

```php
->prompt('Summarize the incident.', key: "incident-{$incident->id}");
```

Diferentemente de uma mensagem de usuário recebida, um turno promovido por prompt aguarda qualquer turno ativo na thread terminar, em vez de interrompê-lo. Como nos turnos agendados, o Converse não publica nada se o agente decidir que não há nada para relatar.

<a name="handlers"></a>
## Manipuladores

Bots manipuladores respondem mensagens com seu próprio código PHP em vez de um agente de IA. Por exemplo, um bot manipulador pode disparar uma implantação quando alguém executa `/deploy`, ou publicar um card interativo quando um pedido precisa de revisão.

<a name="creating-handlers"></a>
### Criando Manipuladores

Gere um novo manipulador em `app/Bots` usando o comando Artisan `make:bot`:

```shell
php artisan make:bot DeployBot
```

O Converse resolve manipuladores por meio do [service container](/docs/{{version}}/container), então você pode declarar com type-hint quaisquer dependências no construtor. Implemente o contrato para cada tipo de evento que seu manipulador deve receber:

```php
<?php

namespace App\Bots;

use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Contracts\HandlesMentions;

class DeployBot implements HandlesMentions
{
    /**
     * Handle a message that mentions the bot.
     */
    public function handleMention(Message $message): void
    {
        $message->thread()->send('Hello, '.($message->user()->name() ?? 'there').'!');
    }
}
```

O Converse fornece estes contratos de manipulador em `Laravel\Converse\Contracts`, listados na ordem em que o Converse os verifica:

<div class="overflow-auto">

| Contrato | Método | Recebe |
| --- | --- | --- |
| `HandlesDirectMessages` | `handleDirectMessage` | Mensagens enviadas diretamente ao bot. |
| `HandlesSubscribedMessages` | `handleSubscribedMessage` | Mensagens em [threads inscritas](#subscriptions). |
| `HandlesMentions` | `handleMention` | Mensagens que mencionam o bot. |
| `HandlesMessages` | `handleMessage` | Qualquer outra mensagem. |
| `HandlesMessageUpdates` | `handleMessageUpdate` | Mensagens editadas. |
| `HandlesMessageDeletions` | `handleMessageDeletion` | Mensagens excluídas. |
| `HandlesCommands` | `handleCommand` | Comandos de barra. |
| `HandlesActions` | `handleAction` | Cliques em botões e seleções de menu. |
| `HandlesReactions` | `handleReaction` | Reações emoji. |
| `HandlesFallback` | `handleFallback` | Qualquer evento que nenhum outro método trate. |

</div>

O Converse chama apenas o primeiro método correspondente nesta tabela, mesmo se uma mensagem corresponder a vários contratos, e sempre ignora eventos disparados pelo próprio bot.

O manipulador gerado por `make:bot` implementa apenas `HandlesMentions`. No [chat no terminal](#chatting-from-the-terminal) e no [chat web](#web-chat), onde cada mensagem é uma mensagem direta, o Converse roteia essas mensagens para `handleMention` para que o manipulador gerado funcione já de início.

<a name="bot-events"></a>
### Eventos do Bot

Cada método de manipulador recebe um evento de `Laravel\Converse\BotEvents`, como o evento `Message` passado a `handleMention`. Todo evento fornece um método `thread` que retorna a [`Thread`](#threads) do evento:

<div class="overflow-auto">

| Evento | Métodos |
| --- | --- |
| `Message` | `id`, `text`, `user`, `sentAt`, `isMention`, `isDirectMessage`, `isEdited`, `isScheduled`, `attachments`, `batch`, `others`, `addReaction`, `removeReaction` |
| `Command` | `name`, `text`, `user` |
| `Action` | `actionId`, `value`, `messageId`, `user` |
| `Reaction` | `emoji`, `is`, `isAdded`, `messageId`, `user` |
| `MessageUpdated` | `message` |
| `MessageDeleted` | `messageId`, `deletedAt` |

</div>

Um método `user` de evento retorna uma instância de `Laravel\Converse\User` com os métodos `id`, `name`, `username`, `isBot` e `isAnonymous`. `name` e `username` retornam `null` quando a plataforma não os fornece, e `isAnonymous` retorna `true` para convidados e turnos agendados.

Em um evento `Command`, `name` retorna o nome do comando sem sua barra inicial:

```php
use App\Jobs\DeployApplication;
use Laravel\Converse\BotEvents\Command;

/**
 * Handle a slash command.
 */
public function handleCommand(Command $command): void
{
    match ($command->name()) {
        'deploy' => DeployApplication::dispatch($command->thread()),
        default => $command->thread()->send("Unknown command [/{$command->name()}]."),
    };
}
```

Como cada plataforma nomeia emoji de forma diferente, compare reações com casos do enum `Emoji` usando `is`:

```php
use Laravel\Converse\BotEvents\Reaction;
use Laravel\Converse\Enums\Emoji;

/**
 * Handle an emoji reaction.
 */
public function handleReaction(Reaction $reaction): void
{
    if ($reaction->is(Emoji::ThumbsUp) && $reaction->isAdded()) {
        // ...
    }
}
```

<a name="linking-platform-accounts"></a>
### Vinculando Contas de Plataformas

Cada plataforma atribui seu próprio ID de usuário, como `U0123456789` no Slack, então a mesma pessoa tem um ID diferente em cada plataforma. O Converse pode vincular cada conta de plataforma a um dos usuários da sua aplicação. Primeiro, publique e execute a migração que armazena os vínculos:

```shell
php artisan vendor:publish --tag=converse-account-migrations

php artisan migrate
```

A migração armazena o usuário da aplicação em uma coluna `morphs`. Se seus usuários tiverem chaves UUID ou ULID, altere-a para `uuidMorphs` ou `ulidMorphs` na migração publicada antes de migrar.

Depois que uma conta de plataforma é vinculada, o método `account` de um [evento de bot](#bot-events) retorna o usuário da aplicação proprietário dela, ou `null` se ninguém vinculou a conta ainda:

```php
public function handleMessage(Message $message): void
{
    $user = $message->account();

    // ...
}
```

Como uma closure de bot de agente pode aceitar tanto o [`$participant`](#agent-bots) do chat web quanto o `$message` recebido, uma definição de bot pode resolver o usuário da aplicação em todas as conexões:

```php
use App\Ai\Agents\SupportAgent;
use App\Models\User;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', fn (?User $participant, Message $message) => new SupportAgent(
    $participant ?? $message->account(),
))->connection('web', 'slack', 'telegram');
```

<a name="requiring-linked-accounts"></a>
#### Exigindo Contas Vinculadas

Para responder apenas a pessoas que vincularam sua conta, adicione o [middleware](#middleware) `RequireLinkedAccount` ao seu bot:

```php
use Laravel\Converse\Accounts\RequireLinkedAccount;

Converse::agent('support', SupportAgent::class)
    ->connection('slack', 'telegram', 'github')
    ->middleware(RequireLinkedAccount::class);
```

O middleware descarta eventos de pessoas sem uma conta vinculada e, em vez disso, envia-lhes um link. Qualquer pessoa que abrir o link se torna proprietária da conta da plataforma, então o middleware só o envia onde apenas o remetente pode vê-lo: na mensagem direta que o usuário escreveu, como uma mensagem efêmera no Slack, ou por mensagem direta no Telegram. Quando o bot não pode enviar primeiro uma mensagem a um usuário do Telegram, ele pede que ele envie uma mensagem direta. Até o usuário vincular, o bot continua oferecendo o mesmo link. Eventos de outros bots e de canais do Telegram não podem ser vinculados, então o middleware os descarta sem enviar um link. O middleware não se aplica ao chat web nem ao terminal, onde as [configurações de guard e de convidados da conexão](#web-chat) decidem quem pode conversar, e o método `account` retorna `null` ali.

O link abre uma página de confirmação na sua aplicação, atrás dos middleware `web` e `auth`. Como o [Laravel Fortify](/docs/{{version}}/fortify), o Converse não fornece essa página, então você deve dizer ao Converse como renderizá-la usando o método `linkAccountView`, normalmente no método `boot` de `AppServiceProvider` da sua aplicação. A closure recebe um `PendingLink` que descreve a conta da plataforma:

```php
use Laravel\Converse\Accounts\PendingLink;
use Laravel\Converse\Facades\Converse;

Converse::linkAccountView(fn (PendingLink $link) => view('accounts.link', [
    'platform' => $link->platform(),
    'handle' => $link->user()->username() ?? $link->user()->id(),
    'action' => $link->url(),
]));
```

A página deve pedir ao usuário conectado que confirme e enviar uma requisição `POST` à `url` do link. Alguém pode enviar seu próprio link a um usuário e pedir que ele o abra, e confirmar permitiria que a conta de chat dessa pessoa agisse como o usuário. Então a página deve nomear a plataforma e o handle da conta, e dizer ao usuário para continuar apenas se ele pediu o link ao bot. Nomes de exibição podem ser falsificados, então mostre o handle em vez do nome:

```blade
<form method="POST" action="{{ $action }}">
    @csrf

    <p>Connect the {{ $platform }} account <strong>{{ $handle }}</strong> to your account?</p>

    <p>Only continue if you asked the bot for this link yourself.</p>

    <button type="submit">Connect</button>
</form>
```

Depois que o usuário confirma, o Converse vincula a conta, despacha o evento `Laravel\Converse\Events\AccountLinked` e redireciona o navegador para `/`, enviando o nome da conexão para a sessão em flash como `converse.linked`. O bot então diz ao usuário que a conta está conectada e responde à mensagem que o usuário enviou antes de vincular, para que ele não precise enviá-la novamente. Você pode alterar o caminho de redirecionamento, o middleware que protege essas rotas e por quantos segundos um link permanece válido na seção `accounts` do arquivo de configuração `config/converse.php`.

No GitHub, todo comentário é público, então o bot, em vez disso, publica um link que faz login do usuário com o GitHub. Fazer login prova quem é o proprietário da conta do GitHub, então um estranho que abrir o link só pode vincular sua própria conta. Para oferecer suporte a isso, adicione o client ID e o client secret do aplicativo GitHub ao seu arquivo `.env` e adicione `https://example.com/converse/accounts/github/callback` como URL de callback do aplicativo. O comando `converse:setup` faz ambos para você quando cria o aplicativo. Para um aplicativo que já existe, gere um client secret e adicione a URL de callback nas configurações do aplicativo no GitHub, e se você publicou o arquivo de configuração `config/converse.php`, adicione as opções `client_id` e `client_secret` à sua conexão `github`:

```ini
GITHUB_CLIENT_ID=Iv1.0123456789abcdef
GITHUB_CLIENT_SECRET=your-client-secret
```

Logins do GitHub podem mudar, e um novo usuário pode depois assumir um login que outra pessoa liberou. Por esse motivo, o Converse vincula cada conta do GitHub pelo seu ID numérico, que ele lê de cada webhook de comentário, para que um link nunca siga um login até um novo proprietário.

<a name="linking-accounts-from-your-application"></a>
#### Vinculando Contas a partir da Sua Aplicação

Os usuários também podem iniciar a vinculação a partir da sua aplicação, como de uma página de configurações. O método `linkCode` cria um código de vida curta para o usuário e a conexão dados:

```php
use Laravel\Converse\Facades\Converse;

$code = Converse::linkCode($request->user(), 'telegram');

$code->code(); // link-...
$code->url();  // https://t.me/your_bot?start=link-...
```

Quando um usuário envia o código ao seu bot em uma mensagem direta, o Converse vincula sua conta da plataforma ao seu usuário e responde que a conta está conectada. Quem enviar o código primeiro será vinculado, então você só deve mostrá-lo ao usuário conectado. Cada código funciona uma vez, e um código publicado em um canal ou grupo que o bot pode ler deixa de funcionar imediatamente. Um código nunca move uma conta de plataforma já vinculada a outro usuário, então esse usuário precisa desvinculá-la primeiro. No Telegram, o método `url` retorna um link que abre um chat com seu bot e envia o código para o usuário. No GitHub, ele retorna a URL que faz login do usuário com o GitHub. No Slack, `url` retorna `null`, então você deve mostrar o código e pedir ao usuário que o envie ao seu bot em uma mensagem direta.

Para vincular, consultar ou desvincular uma conta por conta própria, use os métodos `linkAccount`, `linkedAccount` e `unlinkAccount`. Cada vínculo é armazenado como um modelo `Laravel\Converse\Models\LinkedAccount`, então você pode adicionar um relacionamento ao seu modelo `User` para listar ou remover os vínculos de um usuário:

```php
use Illuminate\Database\Eloquent\Relations\MorphMany;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Models\LinkedAccount;

Converse::linkAccount('slack', 'U0123456789', $user);

Converse::linkedAccount('slack', 'U0123456789'); // App\Models\User

Converse::unlinkAccount('slack', 'U0123456789');

/**
 * Get the user's linked chat accounts.
 */
public function linkedAccounts(): MorphMany
{
    return $this->morphMany(LinkedAccount::class, 'account');
}
```

<a name="subscriptions"></a>
### Inscrições

Chame `subscribe` em uma thread quando seu manipulador deve receber cada mensagem seguinte nessa thread sem precisar de outra menção. O Converse roteia mensagens subsequentes em threads inscritas para `handleSubscribedMessage`:

```php
use Laravel\Converse\BotEvents\Message;

/**
 * Handle a message that mentions the bot.
 */
public function handleMention(Message $message): void
{
    $message->thread()->subscribe();
}
```

Chame `unsubscribe` para parar de escutar a thread, ou `isSubscribed` para verificar se o bot está inscrito no momento.

<a name="batched-messages"></a>
### Mensagens em Lote

Mensagens que chegam enquanto um bot manipulador está no meio de um turno ou [com debounce](#debouncing-messages) aguardam o próximo turno, e o Converse passa a mensagem mais recente ao seu manipulador. Chame `batch` para iterar por todas as mensagens do turno, da mais antiga à mais recente:

```php
foreach ($message->batch() as $turnMessage) {
    // ...
}
```

Chame `others` para obter essas mesmas mensagens, excluindo a mensagem mais recente.

<a name="combining-agents-and-handlers"></a>
### Combinando Agentes e Manipuladores

Às vezes, você quer que um agente de IA trate conversas abertas enquanto seu próprio código PHP trata eventos específicos como comandos de barra ou cliques em botões. Passe uma classe de manipulador a `handler` no seu bot de agente em `routes/bot.php`:

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\SupportBot;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->handler(SupportBot::class)
    ->connection('slack');
```

Seu manipulador recebe todos os tipos de evento cobertos pelos contratos que ele implementa. O agente continua recebendo todas as demais menções, mensagens diretas, mensagens em threads inscritas e threads iniciadas pelo bot, cliques em botões e turnos [agendados](#scheduled-turns) ou [promovidos por prompt](#prompting-agents). Se seu manipulador implementar `HandlesFallback`, `handleFallback` recebe apenas eventos que nem o manipulador nem o agente reivindicam.

Lembre-se de que `HandlesMessages` captura todas as mensagens não reivindicadas por outro contrato de manipulador, incluindo menções e mensagens diretas. Se seu manipulador implementar `HandlesMessages`, o agente responderá apenas a cliques em botões e a turnos agendados ou promovidos por prompt.

<a name="threads"></a>
## Threads

Um `Laravel\Converse\Thread` representa uma thread de conversa em uma plataforma, como uma thread do Slack ou um issue do GitHub. Dentro de uma ferramenta de IA, acesse a thread ativa por meio do [contexto da thread](#using-the-current-thread-in-tools).

Para publicar fora de um turno, como a partir de um job enfileirado, obtenha uma thread com `thread` em qualquer bot. Passe o nome da conexão, um ID ou nome de canal e um ID de thread opcional. Sem um ID de thread, o Converse publica diretamente no canal, o que o GitHub não suporta:

```php
use Laravel\Converse\Facades\Converse;

$channel = Converse::bot('support')->thread('slack', '#support');

$thread = Converse::bot('support')->thread('slack', '#support', '1712345678.000100');

$issue = Converse::bot('support')->thread('github', 'laravel/converse', '42');
```

`Converse::bot` retorna qualquer bot registrado, seja um bot de agente ou um bot manipulador. Como com o `in` em um [turno agendado](#scheduled-turns), `thread` resolve nomes de canal como `#support` para seu ID de plataforma.

Para responder a uma thread depois, como quando um job de longa duração conclui, armazene os valores `connection`, `channel()->id()` e `id` da thread e passe-os de volta para `thread`:

```php
$order->update([
    'chat_connection' => $thread->connection(),
    'chat_channel' => $thread->channel()->id(),
    'chat_thread' => $thread->id(),
]);

Converse::bot('support')
    ->thread($order->chat_connection, $order->chat_channel, $order->chat_thread)
    ->send('Your order has shipped.');
```

<a name="sending-messages"></a>
### Enviando Mensagens

Chame `send` com uma string, uma instância de `Markdown` ou um [card](#cards). Ele retorna uma instância de `SentMessage`:

```php
use Laravel\Converse\Markdown;

$thread->send('Deployment complete.');

$thread->send(Markdown::make('**Deployed**. See the [release notes](https://example.com).'));
```

Para mencionar um usuário, interpole `$thread->mention($user)` dentro de uma mensagem `Markdown`:

```php
$thread->send(Markdown::make('Reviewed by '.$thread->mention($message->user())));
```

Chame `sendEphemeral` para enviar uma mensagem visível apenas ao usuário que disparou o evento. Em plataformas sem mensagens efêmeras, o Converse envia ao usuário uma mensagem direta, em vez disso, e dentro de uma mensagem direta envia uma resposta comum. Fora de um turno, passe o destinatário como segundo argumento:

```php
$message->thread()->sendEphemeral('Only you can see this message.');

$thread->sendEphemeral('Only you can see this message.', $userId);
```

Como o GitHub não suporta mensagens efêmeras nem mensagens diretas, `sendEphemeral` lança `UnsupportedCapabilityException` no GitHub.

<a name="editing-deleting-and-reacting"></a>
### Editando, Excluindo e Reagindo

Você pode editar, excluir e reagir à `SentMessage` retornada por `send`:

```php
use Laravel\Converse\Enums\Emoji;

$sent = $thread->send('Working on it...');

$sent->edit('All done!');
$sent->addReaction(Emoji::ThumbsUp);
$sent->removeReaction(Emoji::ThumbsUp);
$sent->delete();
```

Você também pode reagir diretamente a uma `Message` recebida em um manipulador, como para confirmar que seu bot a recebeu:

```php
$message->addReaction(Emoji::Eyes);
```

Quando você só tem o ID de uma mensagem, como `$action->messageId()` de um evento `Action` ou `Reaction`, chame `edit`, `delete`, `addReaction` ou `removeReaction` na thread:

```php
$thread->edit($messageId, 'All done!');

$thread->addReaction($messageId, Emoji::ThumbsUp);
```

Além dos casos do enum `Emoji`, métodos de reação aceitam um caractere emoji ou um shortcode como `'👀'` ou `'eyes'`. Cada plataforma limita quais reações os bots podem usar. `ThumbsUp`, `ThumbsDown`, `Heart`, `Party` e `Eyes` funcionam no Slack, Telegram e GitHub.

> [!NOTE]
> O Telegram permite uma reação por mensagem do seu bot, então adicionar uma nova reação substitui a anterior.

<a name="typing-indicators"></a>
### Indicadores de Digitação

Chame `updateStatus` para mostrar o indicador de digitação da plataforma e `clearStatus` para ocultá-lo. O Slack e o `converse:chat` também exibem o texto de status que você passar, usando "is thinking..." por padrão quando omitido. O Slack mostra o texto de status apenas dentro de threads, o Telegram e o Teams ignoram o texto, e em plataformas sem indicadores de digitação como o GitHub, ambos os métodos não fazem nada:

```php
$thread->updateStatus('Searching the docs...');

$thread->clearStatus();
```

<a name="thread-metadata"></a>
### Metadados da Thread

Cada thread pode persistir metadados chave-valor no seu banco de dados para que seu bot mantenha estado entre turnos:

```php
$thread->putMeta('step', 'awaiting-order-number');

$step = $thread->meta('step', 'start');

$thread->forgetMeta('step');
```

Passe um valor padrão como segundo argumento para `meta` quando a chave pode ainda não existir.

<a name="message-history"></a>
### Histórico de Mensagens

Chame `messages` para recuperar até 500 mensagens da thread, da mais recente à mais antiga. Passe o ID da mensagem mais antiga que você leu como `cursor` para paginar mais para trás. Em plataformas sem uma API de histórico, como Telegram e Teams, o Converse retorna as mensagens armazenadas no seu banco de dados para essa thread, em vez disso:

```php
foreach ($thread->messages(limit: 20) as $message) {
    // ...
}

$older = $thread->messages(limit: 20, cursor: $message->id());
```

Chame `users` para listar os participantes humanos da thread, excluindo bots, e `attachments` para listar todos os anexos que o Converse armazenou para a thread. Chame `getUser` para consultar os detalhes de um usuário, que retorna `null` em plataformas que não suportam consultas de usuário:

```php
$user = $thread->getUser($userId);
```

<a name="channels-and-direct-messages"></a>
### Canais e Mensagens Diretas

Para publicar no canal pai em vez de responder dentro da thread, chame `forChannel`, que retorna uma `Thread` voltada ao próprio canal. Como todo comentário do GitHub vive em um issue ou pull request, threads de canal não estão disponíveis no GitHub:

```php
$thread->forChannel()->send('Deployment v2.0 is live.');
```

Chame `channel` para obter uma instância de `Channel` com os métodos `id`, `name`, `memberCount` e `isDirectMessage`. Qualquer campo que a plataforma não forneça é `null`.

Para iniciar uma mensagem direta com um usuário, chame `directMessage` no bot:

```php
use Laravel\Converse\Facades\Converse;

Converse::bot('support')
    ->directMessage('slack', $userId)
    ->send('Your export is ready.');
```

No Telegram, seu bot só pode enviar uma mensagem direta a um usuário que já iniciou um chat com ele.

<a name="capabilities"></a>
### Capacidades

Cada plataforma suporta um conjunto diferente de recursos. O Converse lança `UnsupportedCapabilityException` se você editar, excluir, reagir, enviar um anexo, enviar uma mensagem efêmera ou abrir uma mensagem direta em uma plataforma que não suporta isso. Verifique o suporte com antecedência com `supports` e o enum `Capability`:

```php
use Laravel\Converse\Enums\Capability;

if ($thread->supports(Capability::EditMessage)) {
    $sent->edit('Updated.');
}
```

Esta tabela mostra quais plataformas suportam os casos mais comuns do enum `Capability`:

<div class="overflow-auto">

| Capacidade | Slack | Telegram | GitHub | Teams |
| --- | --- | --- | --- | --- |
| `EditMessage` | Sim | Sim | Sim | Sim |
| `DeleteMessage` | Sim | Sim | Sim | Sim |
| `AddReaction` | Sim | Sim | Sim | Não |
| `RemoveReaction` | Sim | Sim | Sim | Não |
| `UpdateStatus` | Sim | Sim | Não | Sim |
| `SendAttachment` | Sim | Sim | Não | Não |
| `DownloadAttachment` | Sim | Sim | Não | Não |
| `SendEphemeralMessage` | Sim | Não | Não | Não |
| `OpenDirectMessage` | Sim | Sim | Não | Não |
| `ListMessages` | Sim | Não | Sim | Não |
| `GetUser` | Sim | Não | Sim | Não |
| `GetChannel` | Sim | Sim | Sim | Não |

</div>

<a name="cards"></a>
## Cards

Cards são mensagens estruturadas que cada driver renderiza nativamente. O Slack recebe blocos do Block Kit, o Telegram recebe texto formatado com um teclado inline, o GitHub recebe GitHub Flavored Markdown e o Microsoft Teams recebe Adaptive Cards. Na conexão `web`, cards renderizam apenas seu texto de fallback, sem botões ou menus:

```php
use Laravel\Converse\Cards\Actions;
use Laravel\Converse\Cards\Button;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Field;
use Laravel\Converse\Cards\Fields;
use Laravel\Converse\Cards\Text;

$thread->send(
    Card::make('Refund request')
        ->withChildren(
            Text::make('**Order #1042** on the _Pro_ plan'),
            Fields::make(Field::make('Amount', '$49.00')),
            Actions::make(
                Button::make('approve-refund')
                    ->withLabel('Approve')
                    ->withValue('1042')
                    ->primary(),
                Button::make('deny-refund')
                    ->withLabel('Deny')
                    ->withValue('1042')
                    ->danger(),
            ),
        )
        ->withFallback('Refund request for order #1042'),
);
```

O Slack mostra o texto de fallback em notificações, enquanto outras plataformas o usam quando um card não tem conteúdo visível. Se você omitir o texto de fallback, o Converse recorre ao título do card. O namespace `Laravel\Converse\Cards` fornece estes elementos:

<div class="overflow-auto">

| Elemento | Descrição |
| --- | --- |
| `Text` | Um bloco de texto Markdown. |
| `Image` | Uma imagem com texto alternativo opcional. |
| `Fields` e `Field` | Pares de rótulos e valores. |
| `Table` | Cabeçalhos, linhas e uma legenda opcional. |
| `Section` | Um grupo de elementos. |
| `Divider` | Um separador. |
| `Link` | Um link. |
| `Actions` | Uma linha de controles. |
| `Button` | Um botão que envia uma ação ao seu bot. |
| `LinkButton` | Um botão que abre uma URL. |
| `Select` e `RadioSelect` | Um menu de opções. |

</div>

Cards e seus elementos são imutáveis. Métodos como `withLabel` e `primary` retornam uma nova instância, então encadeie-os ou atribua a instância retornada a uma variável.

O Converse lança `InvalidCardException` quando um card excede os limites da plataforma, como mais de 25 controles em uma linha `Actions` ou mais de 100 opções em um `Select`.

<a name="handling-button-clicks"></a>
### Tratando Cliques em Botões

Quando um usuário clica em um `Button`, o Converse passa um evento `Action` ao método `handleAction` do seu manipulador, desde que seu manipulador implemente `HandlesActions`. Chame `actionId` para ler o ID do botão e `value` para ler seu valor. Normalmente, você editará o card depois de tratar o clique para que os botões não possam ser clicados novamente:

```php
use App\Models\Order;
use Laravel\Converse\BotEvents\Action;

/**
 * Handle a button click or menu selection.
 */
public function handleAction(Action $action): void
{
    if ($action->actionId() !== 'approve-refund') {
        return;
    }

    Order::findOrFail($action->value())->refund();

    if ($action->messageId() !== null) {
        $action->thread()->edit($action->messageId(), "Refund for order #{$action->value()} approved.");
    }
}
```

Para encaminhar cliques a outra aplicação em vez de tratá-los no seu bot, chame `withCallbackUrl` com uma URL HTTPS pública. O Converse publica cada clique a partir de um job enfileirado, e encadear `once` entrega apenas o primeiro clique:

```php
use Laravel\Converse\Cards\Button;

Button::make('approve-refund')
    ->withLabel('Approve')
    ->withCallbackUrl('https://example.com/webhooks/refunds')
    ->once();
```

Cada requisição de callback envia um corpo JSON contendo `type`, `actionId`, `value`, `user`, `threadId`, `messageId` e `deliveryId`. O valor de `deliveryId`, que também aparece no cabeçalho `Converse-Delivery`, permanece idêntico entre tentativas, para que você possa deduplicar entregas.

O Converse guarda botões de callback em cache por 30 dias. Depois do primeiro clique em um botão `once`, ou assim que um botão expira, os cliques voltam ao seu bot como eventos `Action` normais, então `handleAction` deve ignorar IDs de ação que não espera.

O Converse assina cada requisição de callback usando `CONVERSE_CALLBACKS_SIGNING_SECRET`, que precisa ser definido como um secret aleatório dedicado. Enviar um botão de callback sem esse secret lança `InvalidActionCallbackException`. Se a aplicação receptora também usar o Converse, anexe o middleware `converse.signed` ao endpoint. `converse.signed` responde com `403` quando a assinatura é inválida, o timestamp está a mais de cinco minutos de distância ou um nonce é repetido. Defina a rota em `routes/api.php`, ou isente-a da proteção CSRF, porque o Converse não envia um token CSRF:

```php
use Illuminate\Support\Facades\Route;

Route::post('/webhooks/refunds', function () {
    // ...
})->middleware('converse.signed');
```

Passe um número de segundos como parâmetro do middleware para apertar ou ampliar a janela de timestamp:

```php
->middleware('converse.signed:60');
```

Se a aplicação receptora não usar o Converse, armazene o secret compartilhado em um valor de configuração como `services.converse.signing_secret` e verifique `Converse-Signature` por conta própria. O cabeçalho guarda `v1=` seguido do hash HMAC SHA-256 de `Converse-Timestamp`, `Converse-Nonce` e do corpo bruto da requisição unidos por pontos. Rejeite requisições cujo `Converse-Timestamp` esteja velho demais:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::post('/webhooks/refunds', function (Request $request) {
    $payload = $request->header('Converse-Timestamp').'.'.$request->header('Converse-Nonce').'.'.$request->getContent();

    $signature = 'v1='.hash_hmac('sha256', $payload, config('services.converse.signing_secret'));

    abort_unless(hash_equals($signature, (string) $request->header('Converse-Signature')), 403);
    abort_unless(abs(time() - (int) $request->header('Converse-Timestamp')) <= 300, 403);

    // ...
});
```

<a name="menus"></a>
### Menus

Elementos `Select` e `RadioSelect` também enviam um evento `Action` quando um usuário escolhe uma opção. `actionId` retorna o ID do menu, e `value` retorna o valor da opção selecionada:

```php
use Laravel\Converse\Cards\Actions;
use Laravel\Converse\Cards\Select;

Actions::make(
    Select::make('priority')
        ->withPlaceholder('Choose a priority')
        ->option('High', 'high')
        ->option('Low', 'low'),
);
```

O Slack renderiza `Select` como um menu suspenso e `RadioSelect` como botões de rádio. O Telegram renderiza cada opção como um botão, o Teams renderiza `Select` como um menu suspenso e `RadioSelect` como botões de rádio com um botão de envio, e o GitHub renderiza as opções como texto.

<a name="link-buttons"></a>
### Botões de Link

Use `LinkButton` quando um botão deve abrir uma URL diretamente no navegador do usuário, em vez de enviar um evento `Action` ao seu bot:

```php
use Laravel\Converse\Cards\LinkButton;

LinkButton::make('View the order', 'https://example.com/orders/1042');
```

<a name="raw-platform-payloads"></a>
### Payloads Brutos da Plataforma

Quando você precisa de formatação específica da plataforma além do que `Card` fornece, passe o nome do driver e o payload bruto para `withRaw`. Outras plataformas ainda renderizam o card padrão:

```php
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Text;

Card::make('Release notes')
    ->withChildren(Text::make('Version 2.0 has shipped.'))
    ->withRaw('slack', ['blocks' => [
        ['type' => 'section', 'text' => ['type' => 'mrkdwn', 'text' => '*Version 2.0* has shipped.']],
    ]]);
```

Para o GitHub, coloque o Markdown do comentário na chave `body` do payload bruto:

```php
->withRaw('github', ['body' => "> [!TIP]\n> **Version 2.0** has shipped."]);
```

Para o Microsoft Teams, passe o próprio Adaptive Card como payload bruto:

```php
->withRaw('teams', [
    'type' => 'AdaptiveCard',
    'version' => '1.5',
    'body' => [['type' => 'TextBlock', 'text' => '**Version 2.0** has shipped.', 'wrap' => true]],
]);
```

<a name="attachments"></a>
## Anexos

Antes de passar uma mensagem ao seu bot, o Converse baixa e armazena cada arquivo anexado no seu disco de anexos configurado. Leia arquivos armazenados com `$message->attachments()`:

```php
foreach ($message->attachments() as $attachment) {
    $name = $attachment->name();
    $mimeType = $attachment->mimeType();
    $contents = $attachment->contents();

    $attachment->store('exports/'.$name);
}
```

Por padrão, o Converse aceita até 5 arquivos por mensagem, até 10 MB cada, restritos a imagens, PDFs, texto simples e arquivos CSV. O Converse verifica o tipo MIME de cada arquivo a partir do seu conteúdo, em vez do seu nome de arquivo. Ajuste esses limites em `attachments` em `config/converse.php`, onde `mime_types` aceita curingas como `image/*`. Os mesmos limites se aplicam a uploads na [`conexão web`](#web-chat), que rejeita mensagens acima desses limites com uma resposta `422`.

Arquivos que falham nessas verificações não são armazenados. Inspecione arquivos ignorados com `unavailableAttachments` e leia o motivo da rejeição de cada um com `unavailable`:

```php
foreach ($message->unavailableAttachments() as $attachment) {
    $message->thread()->send(
        "I skipped {$attachment->name()}: {$attachment->unavailable()}."
    );
}
```

O GitHub não envia anexos a bots, então `attachments` sempre retorna uma coleção vazia no GitHub.

> [!WARNING]
> Como os usuários enviam esses arquivos, o Converse se recusa a armazená-los em um disco público. Quando seus workers de fila são executados em servidores separados do seu servidor web, use [object storage](#database-and-cache) como o S3 para que ambos os processos possam acessar os arquivos.

Para enviar um arquivo a partir do seu bot, passe uma instância de `Attachment` e uma legenda opcional a `sendAttachment`:

```php
use Laravel\Converse\Attachment;

$thread->sendAttachment(Attachment::fromStorage('reports/summary.pdf'), "This month's summary.");

$thread->sendAttachment(Attachment::fromPath(storage_path('app/exports/orders.csv')));

$thread->sendAttachment(Attachment::fromContents($csv, 'export.csv', 'text/csv'));
```

<a name="web-chat"></a>
## Chat na Web

O Converse também pode alimentar um chat diretamente dentro das páginas web da sua aplicação. Um chat web pareia um bot registrado na conexão `web` com o componente `Chat` de `@laravel/converse-react` ou `@laravel/converse-vue`.

Responder sim à pergunta sobre chat web durante `converse:install` cria tudo para você: registra `assistant` na conexão `web`, publica a migração do chat web, publica uma página de chat e seus componentes, adiciona as rotas `/chat` e oferece instalar e compilar o pacote frontend.

O instalador publica a página de chat em `resources/js/pages` e seus componentes em `resources/js/components/converse`, onde você pode personalizá-los livremente. Reexecutar `converse:install` nunca sobrescreve arquivos publicados, a menos que você passe `--force`.

<a name="rendering-the-chat"></a>
### Renderizando o Chat

Para conectar o chat web manualmente, comece publicando e executando a migração do chat web, que cria as tabelas que armazenam cada turno web e seus eventos:

```shell
php artisan vendor:publish --tag=converse-web-migrations

php artisan migrate
```

Em seguida, registre seu bot na conexão `web` em `routes/bot.php`:

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connection('web');
```

Qualquer agente na conexão `web` precisa usar a trait `RemembersConversations` do AI SDK, porque o Converse lê a transcrição de mensagens do navegador a partir da conversa armazenada do agente.

Bots manipuladores também funcionam na conexão `web`. Cada mensagem web chega como uma mensagem direta, e um manipulador que não implementa nem `HandlesDirectMessages` nem `HandlesMessages` as recebe em `handleMention`.

A conexão `web` registra rotas para enviar mensagens, transmitir eventos em streaming, baixar anexos e cancelar turnos. Essas rotas aplicam todos os middleware listados em `middleware` em `config/converse.php`, usando `['web']` por padrão. Seu [middleware de bot](#middleware) também é executado em turnos web.

Em seguida, passe as props do chat à sua página Inertia com `Converse::chat`. Essas props incluem a thread mais recente do usuário autenticado com o bot e as URLs dos endpoints do bot. Proteja a rota da página com o middleware `auth` para que um usuário conectado seja o proprietário do chat. A menos que você [permita convidados](#allowing-guests), chamar `Converse::chat` sem um usuário autenticado lança `AuthenticationException` e as rotas do bot respondem com `401`:

```php
use Illuminate\Support\Facades\Route;
use Inertia\Inertia;
use Laravel\Converse\Facades\Converse;

Route::get('/chat', function () {
    return Inertia::render('Chat', [
        'chat' => Converse::chat('assistant'),
    ]);
})->middleware('auth')->name('chat');
```

Instale o pacote frontend para o seu framework:

```shell tab=React
npm install @laravel/converse-react
```

```shell tab=Vue
npm install @laravel/converse-vue
```

Por fim, renderize o componente `Chat` com a prop `chat` a partir da sua página. Sua render prop ou slot expõe as `messages` da thread, um `composer` para o rascunho do usuário e `isAwaitingContent`. Chamar `composer.submit` envia e limpa o rascunho, enquanto `composer.clear` o esvazia sem enviar. `isAwaitingContent` retorna `true` enquanto uma resposta começou sem conteúdo ainda, então você pode mostrar um indicador "Thinking...":

```tsx tab=React
import { Chat } from "@laravel/converse-react";
import type { ChatPayload } from "@laravel/converse-react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    return (
        <Chat chat={chat}>
            {({ messages, composer, isAwaitingContent }) => (
                <>
                    {messages.map((message) => (
                        <div key={message.key}>
                            <strong>{message.role}</strong>
                            <p>{isAwaitingContent(message) ? "Thinking..." : message.content}</p>
                        </div>
                    ))}

                    <form
                        onSubmit={(event) => {
                            event.preventDefault();
                            composer.submit();
                        }}
                    >
                        <input
                            value={composer.draft}
                            onChange={(event) => composer.setDraft(event.target.value)}
                        />

                        <button type="submit">Send</button>
                    </form>
                </>
            )}
        </Chat>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { Chat } from "@laravel/converse-vue";
import type { ChatPayload } from "@laravel/converse-vue";

defineProps<{ chat: ChatPayload }>();
</script>

<template>
    <Chat :chat v-slot="{ messages, composer, isAwaitingContent }">
        <div v-for="message in messages" :key="message.key">
            <strong>{{ message.role }}</strong>
            <p>{{ isAwaitingContent(message) ? "Thinking..." : message.content }}</p>
        </div>

        <form @submit.prevent="composer.submit()">
            <input v-model="composer.draft" />

            <button type="submit">Send</button>
        </form>
    </Chat>
</template>
```

A propriedade `content` de cada mensagem guarda seu texto completo. Quando um turno inclui chamadas de ferramenta ou raciocínio, renderize `message.parts` em vez disso para exibir cada pedaço na ordem em que chegou. Diferentemente de `isAwaitingContent`, `isAwaitingNextPart` também retorna `true` depois que uma chamada de ferramenta termina enquanto o modelo prepara sua próxima parte, então você pode manter um indicador "Thinking..." visível abaixo das partes até a resposta retomar.

Ferramentas executadas pelo próprio provider de IA, como `WebSearch` ou `WebFetch`, aparecem como uma única parte `provider-tool` por chamada. `toolName` guarda o nome da ferramenta, `state` transita de `running` para `complete` ou `error`, e `data` carrega os detalhes mais recentes do provider, como a consulta de busca.

O array `citations` de cada mensagem lista cada fonte citada uma vez. Cada entrada fornece `title`, `url` e `host`, como `laravel.com`, para que você possa exibir citações abaixo da resposta.

Para rolar cada novo prompt até o topo da transcrição conforme a resposta entra em streaming, confira [rolando a transcrição](#scrolling-the-transcript).

O valor de `status` do chat acompanha o estado atual: `ready`, `submitted`, `streaming`, `resuming` ou `error`. Por exemplo, mostre uma mensagem de status enquanto `status` for `submitted` ou `streaming`:

```tsx tab=React
<Chat chat={chat}>
    {({ messages, composer, status }) => (
        <>
            {/* ... */}

            {(status === "submitted" || status === "streaming") && <p>Answering...</p>}
        </>
    )}
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, composer, status }">
    <!-- ... -->

    <p v-if="status === 'submitted' || status === 'streaming'">Answering...</p>
</Chat>
```

Como as mensagens enviadas no meio de um turno são [enfileiradas automaticamente](#sending-messages-from-the-browser), você não precisa desativar a entrada enquanto o bot está respondendo.

O `id` de uma mensagem atualiza para o ID persistido no banco de dados assim que o turno termina, enquanto `key` permanece constante. Sempre use `message.key` como chave para mensagens renderizadas, para que React ou Vue não as remontem no fim de um turno.

O Converse transmite Markdown ao navegador em streaming, em vez de HTML. Enquanto uma resposta está em streaming, seu Markdown pode estar temporariamente incompleto, como um link não fechado. Passe `message.content` a `renderStreamingMarkdown`, que escapa entradas inseguras e retorna HTML seguro para `dangerouslySetInnerHTML` no React ou `v-html` no Vue:

```tsx tab=React
import { renderStreamingMarkdown } from "@laravel/converse-react";

{messages.map((message) => (
    <div
        key={message.key}
        dangerouslySetInnerHTML={{ __html: renderStreamingMarkdown(message.content) }}
    />
))}
```

```vue tab=Vue
<script setup lang="ts">
import { renderStreamingMarkdown } from "@laravel/converse-vue";
</script>

<template>
    <div
        v-for="message in messages"
        :key="message.key"
        v-html="renderStreamingMarkdown(message.content)"
    />
</template>
```

<a name="scrolling-the-transcript"></a>
#### Rolando a Transcrição

Como a maioria das interfaces de chat de IA, `Chat` pode rolar cada novo prompt do usuário até o topo da transcrição e ancorá-lo ali enquanto a resposta entra em streaming abaixo dele. O usuário lê a resposta desde sua primeira linha, em vez de perseguir o fim da tela.

Para habilitar esse comportamento, anexe `composer.container` como o `ref` no seu elemento de transcrição rolável, adicione `promptAttribute` a cada elemento de mensagem do usuário e coloque um elemento vazio com `composer.spacerStyle` no fim da transcrição. O espaçador cria espaço suficiente na parte inferior para que o prompt mais recente role até o topo.

Como o contêiner da transcrição rola em vez da página, chats de página inteira colocam o contêiner rolável acima do formulário em uma coluna flex que preenche a viewport. O chat criado por `converse:install` já usa esse layout:

```tsx tab=React
import { promptAttribute } from "@laravel/converse-react";

<div className="flex h-dvh flex-col">
    <div ref={composer.container} className="flex min-h-0 flex-1 flex-col gap-6 overflow-y-auto">
        {messages.map((message) => (
            <div key={message.key} {...(message.role === "user" ? { [promptAttribute]: "" } : {})}>
                {message.content}
            </div>
        ))}

        <div style={composer.spacerStyle} />
    </div>

    <form>{/* ... */}</form>
</div>
```

```vue tab=Vue
<script setup lang="ts">
import { promptAttribute } from "@laravel/converse-vue";
</script>

<template>
    <div class="flex h-dvh flex-col">
        <div :ref="composer.container" class="flex min-h-0 flex-1 flex-col gap-6 overflow-y-auto">
            <div
                v-for="message in messages"
                :key="message.key"
                v-bind="message.role === 'user' ? { [promptAttribute]: '' } : {}"
            >
                {{ message.content }}
            </div>

            <div :style="composer.spacerStyle" />
        </div>

        <form><!-- ... --></form>
    </div>
</template>
```

Dentro de um layout que renderiza um cabeçalho, como o layout de aplicação de um kit inicial, dimensione a coluna para preencher o espaço abaixo do cabeçalho, em vez da viewport inteira.

Por padrão, `Chat` ancora cada novo prompt 24 pixels abaixo do topo do contêiner rolável. Altere esse deslocamento com `scroll-padding-top` no elemento rolável. Como `Chat` lê a propriedade para cada novo prompt, o deslocamento pode responder a breakpoints:

```tsx tab=React
<div ref={composer.container} className="overflow-y-auto scroll-pt-6 md:scroll-pt-12">
```

```vue tab=Vue
<div :ref="composer.container" class="overflow-y-auto scroll-pt-6 md:scroll-pt-12">
```

Você também pode passar um número de pixels para a prop `anchorOffset` em `Chat`, que substitui a propriedade CSS:

```tsx tab=React
<Chat chat={chat} anchorOffset={48}>
```

```vue tab=Vue
<Chat :chat :anchor-offset="48">
```

Se você usar `scroll-padding-top` ou `anchorOffset`, deixe pelo menos esse espaço entre mensagens para que a mensagem anterior fique fora de vista. A utilitária `gap-6` acima corresponde ao deslocamento padrão de 24 pixels.

Para desativar totalmente a ancoragem de prompts, como em um chat compacto de barra lateral, passe `false` para a prop `anchorPrompts` em `Chat`.

<a name="running-web-turns"></a>
### Executando Turnos Web

A conexão `web` é configurada em `config/converse.php`:

```php
'web' => [
    'driver' => 'web',
    'middleware' => ['web'],
    'guard' => env('CONVERSE_WEB_GUARD'),
    'guests' => env('CONVERSE_WEB_GUESTS', false),
    'transport' => env('CONVERSE_WEB_TRANSPORT', 'stream'),
],
```

Por padrão, o Converse despacha cada turno web para sua fila, então um [worker de fila](/docs/{{version}}/queues#running-the-queue-worker) precisa estar em execução. Cada turno pode durar até `CONVERSE_TURN_TIMEOUT` segundos, a menos que você o substitua por conexão com `run_timeout`.

> [!WARNING]
> O valor de [`retry_after`](/docs/{{version}}/queues#job-expiration) da sua conexão de fila precisa ser maior que este timeout. Caso contrário, o Converse lança uma exceção quando um usuário envia uma mensagem.

Quando sua aplicação usa o driver de fila `sync`, o Converse executa o turno depois de enviar a resposta HTTP, então nenhum worker de fila é necessário. Isso não funciona com `php artisan serve`, porque o servidor PHP embutido não consegue terminar uma resposta antes. Localmente, use o [Laravel Herd](https://herd.laravel.com) em vez disso. O timeout do turno não é imposto para turnos executados após a resposta.

<a name="streaming-and-polling"></a>
#### Streaming e Polling

Por padrão, o navegador lê os eventos de cada turno por um fluxo de eventos enviado pelo servidor (server-sent events), mantendo um worker PHP aberto enquanto o turno é executado. Para evitar ocupar workers PHP durante turnos longos, troque para polling com `CONVERSE_WEB_TRANSPORT`:

```ini
CONVERSE_WEB_TRANSPORT=poll
```

Com polling, o navegador verifica novos eventos a cada 2 segundos, ou a cada `poll_interval` segundos se configurado na conexão, então as respostas chegam em pequenos pedaços, em vez de token por token. Você também pode definir o transporte para um único bot em `routes/bot.php` com `poll` ou `stream`, passando um intervalo opcional em segundos:

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connection('web')
    ->poll(5);
```

O Converse limita cada usuário a seguir o streaming de uma thread 10 vezes por minuto, para que um visitante não possa ocupar workers repetidamente reabrindo streams. Requisições de polling e de recuperação não têm limitação de taxa. Para ajustar este limite, defina o [limitador de taxa](/docs/{{version}}/routing#rate-limiting) `converse-stream` no método `boot` de `AppServiceProvider`:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('converse-stream', function (Request $request) {
    return $request->boolean('follow', true)
        ? Limit::perMinute(5)->by(($request->user()?->id ?: $request->ip()).'|'.$request->route('thread'))
        : Limit::none();
});
```

Seu limitador é executado em cada requisição de stream, então retorne `Limit::none()` para requisições de recuperação onde `follow` for `false`.

<a name="limiting-turns"></a>
#### Limitando Turnos

Como cada turno pode chamar seu provider de IA, o Converse limita cada usuário a 10 turnos por minuto por bot, em todas as suas threads. Como um [convidado](#allowing-guests) poderia iniciar uma nova sessão para zerar seu contador por sessão, o Converse também limita todos os convidados que compartilham um endereço IP a 30 turnos por minuto por bot. Requisições rejeitadas, como duplicatas ou mensagens enviadas enquanto uma thread está bloqueada, não contam contra este limite. Para personalizar o limite, defina o [limitador de taxa](/docs/{{version}}/routing#rate-limiting) `converse-send` no método `boot` de `AppServiceProvider`:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('converse-send', function (Request $request) {
    return Limit::perMinute(30)->by(($request->user()?->id ?: $request->ip()).'|'.$request->route('bot'));
});
```

Chavear o limite por usuário e bot dá a cada bot uma cota separada. Se sua conexão `web` usar um [`guard`](#identifying-web-users) personalizado, leia o usuário desse guard, como `$request->user('admin')`. Retorne `Limit::none()` para desativar a limitação de taxa dos turnos. Como o Converse verifica o limite antes de um turno produzir uma resposta, `converse-send` não suporta limites `after`.

Você também pode retornar vários limites juntos. Por exemplo, combine um limite por minuto para conter rajadas com um limite diário para limitar o gasto de IA por usuário:

```php
RateLimiter::for('converse-send', function (Request $request) {
    $key = ($request->user()?->id ?: $request->ip()).'|'.$request->route('bot');

    return [
        Limit::perMinute(10)->by($key),
        Limit::perDay(200)->by($key),
    ];
});
```

Quando um usuário excede o limite, o Converse responde com `429`. O chat define [`errorCode`](#handling-errors) como `rate_limited` e preenche `error` com quantos segundos aguardar. `Chat` enfileira automaticamente essa mensagem novamente, junto com quaisquer mensagens enviadas enquanto aguarda, e depois as envia assim que o resfriamento termina. `waitingUntil` guarda o timestamp final em milissegundos desde a epoch, e `waitingSeconds` conta regressivamente a cada segundo para que você possa exibir uma contagem regressiva ao vivo:

```tsx tab=React
{waitingSeconds !== null && <p>Sending again in {waitingSeconds}s.</p>}
```

```vue tab=Vue
<p v-if="waitingSeconds !== null">Sending again in {{ waitingSeconds }}s.</p>
```

O Converse também limita cada usuário a 3 turnos simultâneos em execução por bot, em todas as suas threads, respondendo com `429` e o código de erro `concurrent_turn_limit` além desse teto. Altere o teto com `concurrent_turns` na sua conexão `web` em `config/converse.php`:

```php
'web' => [
    'driver' => 'web',
    // ...
    'concurrent_turns' => 5,
],
```

Defina `concurrent_turns` como `0` para permitir turnos simultâneos ilimitados. Não adicione o middleware `throttle` do Laravel ao array `middleware` da conexão `web`, porque ele também limitaria requisições de stream, de cancelamento e de download de arquivos.

<a name="paginating-messages"></a>
### Paginando Mensagens

Em uma aplicação [Inertia](https://inertiajs.com), `Converse::chat` carrega as 50 mensagens mais recentes como uma scroll prop do Inertia. Altere o tamanho da página com `perPage`:

```php
'chat' => Converse::chat('assistant')->perPage(20),
```

Para carregar mensagens mais antigas conforme o usuário rola para cima, espalhe `infiniteScrollProps` no componente `InfiniteScroll` do Inertia, envolvendo apenas as mensagens dentro dele:

```tsx tab=React
import { InfiniteScroll } from "@inertiajs/react";

<Chat chat={chat}>
    {({ messages, infiniteScrollProps }) => (
        <InfiniteScroll {...infiniteScrollProps!}>
            {messages.map((message) => (
                <article key={message.key}>{message.content}</article>
            ))}
        </InfiniteScroll>
    )}
</Chat>
```

```vue tab=Vue
<script setup lang="ts">
import { InfiniteScroll } from "@inertiajs/vue3";
</script>

<template>
    <Chat :chat v-slot="{ messages, infiniteScrollProps }">
        <InfiniteScroll v-bind="infiniteScrollProps!">
            <article v-for="message in messages" :key="message.key">
                {{ message.content }}
            </article>
        </InfiniteScroll>
    </Chat>
</template>
```

Fora do Inertia, `infiniteScrollProps` é `null` e as props do chat incluem apenas a página mais recente de mensagens. Como o objeto `ChatProps` retornado por `Converse::chat` implementa `Arrayable` e `Jsonable`, você também pode passá-lo a uma view Blade ou retorná-lo como JSON de uma rota.

<a name="starting-new-threads"></a>
### Iniciando Novas Threads

Passe `new: true` a `Converse::chat` para iniciar uma thread nova, em vez de retomar a mais recente do usuário. Para criar um botão "Nova conversa", adicione uma rota POST que envia `new_conversation` em flash para a sessão e redireciona de volta ao chat, e depois encaminhe esse sinalizador de sessão a `Converse::chat`:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
use Inertia\Inertia;
use Laravel\Converse\Facades\Converse;

Route::get('/chat', function (Request $request) {
    return Inertia::render('Chat', [
        'chat' => Converse::chat('assistant', new: $request->session()->has('new_conversation')),
    ]);
})->middleware('auth')->name('chat');

Route::post('/chat/new', function () {
    return to_route('chat')->with('new_conversation', true);
})->middleware('auth')->name('chat.new');
```

Como o valor enviado em flash dura uma requisição, o redirecionamento abre uma única thread nova. Assim que o usuário envia uma mensagem nela, recarregar a página retoma essa nova thread.

Em páginas Inertia, envolva o botão no componente `Form` do Inertia e zere `chat.messages` no envio. Caso contrário, `InfiniteScroll` mantém seu estado de rolagem entre visitas à mesma página e mostra mensagens mais antigas da thread anterior:

```tsx tab=React
import { Form } from "@inertiajs/react";

<Form action="/chat/new" method="post" options={{ reset: ["chat.messages"] }}>
    <button type="submit">New conversation</button>
</Form>
```

```vue tab=Vue
<script setup lang="ts">
import { Form } from "@inertiajs/vue3";
</script>

<template>
    <Form action="/chat/new" method="post" :options="{ reset: ['chat.messages'] }">
        <button type="submit">New conversation</button>
    </Form>
</template>
```

<a name="sending-messages-from-the-browser"></a>
### Enviando Mensagens pelo Navegador

Além de usar `composer`, você pode enviar uma mensagem programaticamente com a função `send` do chat. Por padrão, mensagens enviadas enquanto um turno está em execução aguardam no navegador até esse turno terminar. `queued` expõe essas mensagens pendentes, e recarregar a página as descarta porque elas vivem apenas na memória do navegador.

Controle como mensagens durante um turno se comportam com a prop `queue` em `Chat`:

<div class="content-list" markdown="1">

- `queue`: Manter a mensagem até o turno atual terminar. Este é o padrão.
- `drop`: Descartar a mensagem.
- `interrupt`: Interromper o turno atual e enviar a nova mensagem.

</div>

Por exemplo, para interromper uma resposta em andamento sempre que o usuário enviar uma nova mensagem:

```tsx tab=React
<Chat chat={chat} queue="interrupt">
```

```vue tab=Vue
<Chat :chat queue="interrupt">
```

`send` se resolve em `false` quando uma mensagem é descartada. Turnos interrompidos param no próximo evento em streaming, embora seu provider de IA ainda cobre pelos tokens já gerados.

Para permitir que os usuários parem uma resposta manualmente, chame `cancel`. Qualquer resposta parcial já transmitida em streaming permanece visível na tela.

Um chat web lê atualizações do servidor apenas enquanto um turno está em execução, então mensagens enviadas de outra aba do navegador ou de outro dispositivo geralmente aparecem no próximo envio ou recarregamento. Para buscar atualizações mais cedo, chame `sync` por uma ref em `Chat`, como quando um [evento de broadcast](/docs/{{version}}/broadcasting) chega:

```tsx tab=React
import { Chat, type ChatPayload, type ChatRef } from "@laravel/converse-react";
import { useRef } from "react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    const conversation = useRef<ChatRef>(null);

    function onThreadChanged() {
        conversation.current?.sync();
    }

    return <Chat chat={chat} ref={conversation}>{/* ... */}</Chat>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { Chat, type ChatPayload } from "@laravel/converse-vue";
import { useTemplateRef } from "vue";

defineProps<{ chat: ChatPayload }>();

const conversation = useTemplateRef("conversation");

function onThreadChanged() {
    conversation.value?.sync();
}
</script>

<template>
    <Chat ref="conversation" :chat>
        <!-- ... -->
    </Chat>
</template>
```

O Converse despacha `WebTurnAccepted` e `WebTurnFinished` conforme turnos começam e concluem. Ambos os eventos expõem `thread` e `owner`, então você pode fazer broadcast de um ping leve no canal privado do proprietário sem enviar payload algum, já que `sync` busca os novos eventos diretamente do stream da thread:

```php
use App\Models\User;
use Illuminate\Support\Facades\Broadcast;
use Illuminate\Support\Facades\Event;
use Laravel\Converse\Events\WebTurnAccepted;
use Laravel\Converse\Events\WebTurnFinished;

Event::listen(function (WebTurnAccepted|WebTurnFinished $event) {
    $owner = $event->owner();

    if ($owner instanceof User) {
        Broadcast::private("App.Models.User.{$owner->id}")->as('ChatUpdated')->send();
    }
});
```

Escute `.ChatUpdated` com o Laravel Echo na sua página e chame `onThreadChanged`. Como `$event->owner()` retorna `null` para convidados, este exemplo faz broadcast apenas para usuários conectados.

Em `WebTurnAccepted`, `isFirstTurn()` retorna `true` para a primeira mensagem em uma thread totalmente nova, o que é útil quando você quer atualizar uma lista lateral de conversas.

<a name="sending-files-from-the-browser"></a>
### Enviando Arquivos pelo Navegador

O composer pode anexar arquivos junto a um rascunho de mensagem. Chame `composer.addFiles` quando o usuário escolher ou colar arquivos, `composer.removeFile` para desanexar um, e leia `composer.files` para renderizar os anexos pendentes. Enviar o composer envia os arquivos anexados com o rascunho:

```tsx tab=React
<form
    onSubmit={(event) => {
        event.preventDefault();
        composer.submit();
    }}
>
    <input
        type="file"
        multiple
        accept={composer.accept}
        onChange={(event) => {
            composer.addFiles(event.target.files ?? []);
            event.target.value = "";
        }}
    />

    {composer.files.map((file, index) => (
        <button
            key={`${file.name}-${index}`}
            type="button"
            onClick={() => composer.removeFile(file)}
        >
            Remove {file.name}
        </button>
    ))}

    <input
        value={composer.draft}
        onChange={(event) => composer.setDraft(event.target.value)}
    />

    <button type="submit">Send</button>
</form>
```

```vue tab=Vue
<script setup lang="ts">
function pickedFiles(event: Event): File[] {
    const input = event.target as HTMLInputElement;
    const files = Array.from(input.files ?? []);

    input.value = "";

    return files;
}
</script>

<template>
    <form @submit.prevent="composer.submit()">
        <input
            type="file"
            multiple
            :accept="composer.accept"
            @change="composer.addFiles(pickedFiles($event))"
        />

        <button
            v-for="(file, index) in composer.files"
            :key="`${file.name}-${index}`"
            type="button"
            @click="composer.removeFile(file)"
        >
            Remove {{ file.name }}
        </button>

        <input v-model="composer.draft" />

        <button type="submit">Send</button>
    </form>
</template>
```

Limpar o input de arquivo após cada seleção permite ao usuário escolher o mesmo arquivo novamente.

`composer.accept` fornece os tipos MIME permitidos para o atributo `accept` do input de arquivo. O composer também valida arquivos contra seus [limites de anexo](#attachments) conforme são adicionados, para que arquivos inválidos sejam detectados antes do upload, listando arquivos rejeitados e seus motivos em `composer.rejectedFiles`:

```tsx tab=React
{composer.rejectedFiles.map(({ file, reason }, index) => (
    <p key={`${file.name}-${index}`}>
        {file.name}: {reason}
    </p>
))}
```

```vue tab=Vue
<p
    v-for="({ file, reason }, index) in composer.rejectedFiles"
    :key="`${file.name}-${index}`"
>
    {{ file.name }}: {{ reason }}
</p>
```

Como os navegadores inferem tipos MIME apenas a partir dos nomes de arquivo, o composer permite que arquivos de texto e arquivos sem um tipo MIME informado passem ao servidor, onde o Converse inspeciona o conteúdo dos arquivos.

Você também pode passar arquivos diretamente a `send`, e uma mensagem pode conter arquivos sem texto:

```ts
send("Here is the receipt.", { files: [file] });
```

Arquivos anexados aparecem imediatamente na mensagem do usuário como partes `file`. Sua propriedade `url` guarda uma URL de objeto do navegador para arquivos recém-enviados e uma URL de download assinada para arquivos armazenados. URLs assinadas são acessíveis apenas ao proprietário da thread e expiram após um dia por padrão, ou após `url_ttl` segundos no array `attachments` de `config/converse.php`. Os navegadores exibem imagens, áudio e vídeo inline e baixam outros tipos de arquivo.

O Converse salva uploads do navegador no seu disco de anexos, junto com [anexos de outras plataformas](#attachments). Manipuladores os leem por meio de `$message->attachments()`, e [agentes](#ai-agents) os recebem como anexos de prompt. Como seu worker de fila grava cada arquivo enquanto seu servidor web o serve de volta ao navegador, configure [object storage](#database-and-cache) como o S3 quando eles são executados em servidores separados.

O servidor também impõe seus [limites de anexo](#attachments), rejeitando uploads inválidos com uma resposta `422`. `validationErrors` lista erros por arquivo em `files.0`, `files.1` e assim por diante, e erros de todo o upload, como exceder a contagem de arquivos, em `files`. Como apenas mensagens comuns podem carregar arquivos, anexar arquivos a uma [resposta de aprovação](#approving-tools-in-the-browser) ou a um comando de barra também falha na validação com uma resposta `422`.

O navegador envia mensagens com arquivos como requisições multipart. O PHP descarta arquivos maiores que `upload_max_filesize`, enquanto `post_max_size` do PHP e o limite de corpo do seu servidor web, como `client_max_body_size` do Nginx, rejeitam requisições grandes demais com `413`. Certifique-se de que esses limites do servidor sejam pelo menos tão grandes quanto o tamanho máximo de arquivo e de mensagem que você permite em `config/converse.php`.

<a name="approving-tools-in-the-browser"></a>
### Aprovando Ferramentas no Navegador

Quando um agente pausa para [aprovação de ferramenta](#tool-approvals), o status da sua mensagem se torna `awaiting_approval` e `message.approvals` lista cada chamada de ferramenta em espera. Renderize as aprovações pendentes nessa mensagem e ligue os botões **Approve** e **Reject** a `approve` e `reject`:

```tsx tab=React
<Chat chat={chat}>
    {({ messages, can, approve, reject, streaming }) =>
        messages.map((message) => (
            <article key={message.key}>
                <p>{message.content}</p>

                {can.approve &&
                    message.approvals.map((approval) => (
                        <div key={approval.id}>
                            <p>{approval.tool}</p>
                            {approval.reason && <p>{approval.reason}</p>}

                            <button disabled={streaming} onClick={() => approve(approval.id)}>
                                Approve
                            </button>

                            <button disabled={streaming} onClick={() => reject(approval.id)}>
                                Reject
                            </button>
                        </div>
                    ))}
            </article>
        ))
    }
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, can, approve, reject, streaming }">
    <article v-for="message in messages" :key="message.key">
        <p>{{ message.content }}</p>

        <template v-if="can.approve">
            <div v-for="approval in message.approvals" :key="approval.id">
                <p>{{ approval.tool }}</p>
                <p v-if="approval.reason">{{ approval.reason }}</p>

                <button :disabled="streaming" @click="approve(approval.id)">Approve</button>
                <button :disabled="streaming" @click="reject(approval.id)">Reject</button>
            </div>
        </template>
    </article>
</Chat>
```

Como bots manipuladores nunca pausam para aprovação de ferramentas, `can.approve` é `false` para bots manipuladores.

O valor `pendingApprovals` do chat também expõe as aprovações na mensagem mais recente em espera, então você pode renderizar um prompt de aprovação fora da transcrição, como acima do formulário de mensagens.

Quando um turno pausa em várias chamadas de ferramenta ao mesmo tempo, `approve` e `reject` coletam cada decisão em `decisions`, chaveada pelo ID da aprovação, e enviam todas as decisões juntas assim que cada chamada de ferramenta tiver uma resposta. Use `decisions` para mostrar quais itens o usuário já respondeu:

```tsx tab=React
{decisions[approval.id] && <p>Waiting for the other approvals...</p>}
```

```vue tab=Vue
<p v-if="decisions[approval.id]">Waiting for the other approvals...</p>
```

Para enviar todas as decisões em uma única chamada, passe um mapa de IDs de aprovação a `respond`:

```ts
await respond({
    "call-1": { action: "approve" },
    "call-2": { action: "reject" },
});
```

O Converse despacha `WebApprovalRequested` quando um turno web pausa para aprovação e `WebApprovalResolved` quando o navegador envia suas decisões. Ambos os eventos expõem `thread` e `approvals`, e `WebApprovalResolved` fornece `decisionFor` para inspecionar a decisão de uma aprovação específica.

<a name="reacting-to-the-chat"></a>
### Reagindo ao Chat

O callback `onToolResult` em `Chat` dispara assim que uma chamada de ferramenta retorna seu resultado. Quando uma ferramenta de um agente modifica dados da aplicação, use `onToolResult` para atualizar as props afetadas do Inertia:

```tsx tab=React
<Chat chat={chat} onToolResult={() => router.reload({ only: ["todos"] })}>
```

```vue tab=Vue
<Chat :chat :on-tool-result="() => router.reload({ only: ['todos'] })">
```

O callback recebe a parte da chamada de ferramenta com `toolName`, `input`, `output`, `errorText` e `state`, que é `complete`, `error` ou `denied`. Para ferramentas que requerem [aprovação](#approving-tools-in-the-browser), `onToolResult` é executado depois que o usuário resolve a aprovação.

O callback `onFinish` recebe a mensagem do bot no fim de cada turno. Como pausar para aprovação também encerra o turno atual, `message.status` pode ser `awaiting_approval`:

```tsx tab=React
<Chat chat={chat} onFinish={(message) => console.log(message.content)}>
```

```vue tab=Vue
<Chat :chat :on-finish="(message) => console.log(message.content)">
```

Ambos os callbacks também disparam para turnos enviados de outra aba ou dispositivo, assim que o chat os lê, como depois de chamar [`sync`](#sending-messages-from-the-browser). Se uma aba reconectar depois que esses eventos foram [podados](#pruning-threads), o chat se atualiza a partir da transcrição armazenada sem invocar nenhum dos callbacks.

Para integrações de nível mais baixo, `onEvent` recebe cada evento bruto de AG-UI conforme entra em streaming.

<a name="handling-errors"></a>
### Tratando Erros

Quando uma requisição falha, a mensagem do usuário permanece na tela e `error` guarda a mensagem de erro. Chame `retry` para reenviar a requisição com falha ou `clearError` para descartá-la. Como bots manipuladores não repetem turnos com falha, verifique `can.retry` antes de renderizar um botão de nova tentativa:

```tsx tab=React
<Chat chat={chat}>
    {({ messages, composer, error, can, retry, clearError }) => (
        <>
            {/* ... */}

            {error && (
                <div>
                    <p>{error}</p>

                    {can.retry && <button onClick={() => retry()}>Retry</button>}

                    <button onClick={() => clearError()}>Dismiss</button>
                </div>
            )}
        </>
    )}
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, composer, error, can, retry, clearError }">
    <!-- ... -->

    <div v-if="error">
        <p>{{ error }}</p>

        <button v-if="can.retry" @click="retry()">Retry</button>

        <button @click="clearError()">Dismiss</button>
    </div>
</Chat>
```

Junto com `error`, `errorCode` fornece um código legível por máquina como `approval_mismatch` quando um usuário responde a uma aprovação que não está mais pendente. Quando o servidor rejeita uma requisição com `422`, como um upload que excede seus [limites de anexo](#attachments), `validationErrors` guarda os erros chaveados pelo nome do campo. Chamar `clearError` redefine os três valores.

Para executar efeitos colaterais sempre que uma requisição falha, passe um callback `onError` a `Chat`:

```tsx tab=React
<Chat chat={chat} onError={(error) => console.error(error)}>
```

```vue tab=Vue
<Chat :chat :on-error="(error) => console.error(error)">
```

<a name="identifying-web-users"></a>
### Identificando Usuários Web

Por padrão, o Converse associa cada chat web ao usuário conectado no guard de autenticação padrão da sua aplicação. Para usar outro guard, como um guard de painel de administração, defina `guard` na conexão `web` em `config/converse.php` e proteja a rota da página do chat com middleware correspondente como `auth:admin`:

```php
'guard' => 'admin',
```

Se um chat web deve ser limitado a algo diferente do modelo `User`, como um `TeamMember`, registre uma closure com `Converse::resolveUsersUsing` no método `boot` de `AppServiceProvider`. A closure recebe a `Request` recebida e o nome da conexão web:

```php
use App\Models\TeamMember;
use Illuminate\Http\Request;
use Laravel\Converse\Facades\Converse;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Converse::resolveUsersUsing(function (Request $request, string $connection): ?TeamMember {
        return $request->user()?->currentTeamMember;
    });
}
```

Seu resolvedor precisa retornar um modelo Eloquent ou um objeto com uma propriedade `id`, e deve retornar apenas um participante em nome de quem a requisição atual está autorizada a conversar. Depois que um resolvedor é registrado, o Converse ignora a opção `guard` da conexão, então leia o usuário do guard de que você precisar dentro da closure, como `$request->user('admin')`.

Seu resolvedor também é executado durante o [chat no terminal](#chatting-from-the-terminal) com `--user`. Nesse caso, o Converse passa o nome da conexão do terminal e uma requisição cujo método `user` retorna o usuário carregado daquele guard.

Na conexão `web`, o método `user` de cada evento de bot retorna um `Laravel\Converse\User` construído a partir da chave e do atributo `name` do modelo resolvido. Para personalizar esses campos, defina `toConverseUser` no seu modelo `User` ou no modelo retornado pelo seu resolvedor:

```php
use Laravel\Converse\User as ConverseUser;

/**
 * Get the Converse representation of the user.
 */
public function toConverseUser(): ConverseUser
{
    return new ConverseUser(
        id: (string) $this->getKey(),
        name: $this->name,
        username: $this->email,
    );
}
```

<a name="allowing-guests"></a>
### Permitindo Convidados

Por padrão, o Converse bloqueia requisições de chat web de visitantes que não estão conectados. Para permitir convidados na conexão `web`, defina `guests` como `true` em `config/converse.php` ou defina `CONVERSE_WEB_GUESTS=true` no `.env`:

```php
'guests' => true,
```

Como chats de convidados executam seu agente para qualquer visitante, o Converse aplica automaticamente o [limitador de taxa `converse-send`](#limiting-turns) em 10 turnos por minuto por sessão e 30 turnos por minuto por endereço IP. Você pode apertar esses limites em `converse-send` ou reduzir `concurrent_turns` na conexão.

Remova os middleware `auth` e `verified` da rota da página do chat para que convidados possam carregar a página. O Converse limita as threads de cada convidado à sua sessão, e o método `user` de cada evento de bot retorna um usuário anônimo.

Para permitir convidados para um único bot sem abrir toda a conexão, chame `allowGuests` em `routes/bot.php`. Isso tem precedência sobre a opção `guests` da conexão:

```php
use App\Ai\Agents\SalesAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('sales', SalesAgent::class)
    ->connection('web')
    ->allowGuests();
```

Passe `false` para bloquear convidados em um bot específico, mesmo quando a conexão os permite:

```php
use App\Ai\Agents\BillingAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('billing', BillingAgent::class)
    ->connection('web')
    ->allowGuests(false);
```

Como cada conexão web registra rotas e opções separadas, você também pode definir uma conexão `guest` dedicada com limites mais apertados, como menos turnos simultâneos, enquanto usuários conectados permanecem na `web`:

```php
'guest' => [
    'driver' => 'web',
    'middleware' => ['web'],
    'guests' => true,
    'concurrent_turns' => 1,
],
```

Registre seu bot em ambas as conexões em `routes/bot.php`, e passe `connection: 'guest'` a `Converse::chat` em páginas públicas:

```php
Converse::agent('sales', SalesAgent::class)
    ->connection('web', 'guest');
```

```php
'chat' => Converse::chat('sales', connection: 'guest'),
```

<a name="building-your-own-chat"></a>
### Criando seu Próprio Chat

O componente `Chat` é a maneira recomendada de renderizar o chat web. Por baixo dos panos, ele envolve o hook `useChat` no React e o composable no Vue, que expõem o mesmo estado e ações do chat sem renderizar marcação. Chame `useChat` diretamente quando você quiser controle total sobre a estrutura do seu componente, ligando o composer e a [rolagem da transcrição](#scrolling-the-transcript) por conta própria:

```tsx tab=React
import { useChat, type ChatPayload } from "@laravel/converse-react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    const { messages, send, status } = useChat(chat);

    // ...
}
```

```vue tab=Vue
<script setup lang="ts">
import { useChat, type ChatPayload } from "@laravel/converse-vue";

const props = defineProps<{ chat: ChatPayload }>();

const { messages, send, status } = useChat(() => props.chat);
</script>
```

No Vue, passe o payload do chat como um getter para que recarregamentos parciais do Inertia e páginas mais antigas de mensagens atualizem a transcrição reativamente. Para explorar todas as opções que `useChat` aceita, confira o [README do pacote React](https://github.com/laravel/converse/tree/1.x/packages/react#readme) ou o [README do pacote Vue](https://github.com/laravel/converse/tree/1.x/packages/vue#readme).

<a name="custom-drivers"></a>
## Drivers Personalizados

Para integrar outra plataforma de chat, registre um driver personalizado com `Converse::extend` no método `boot` de `AppServiceProvider`:

```php
use App\Bots\Drivers\DiscordDriver;
use Laravel\Converse\Facades\Converse;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Converse::extend('discord', fn ($app, array $config) => new DiscordDriver($config));
}
```

Em seguida, configure uma conexão usando esse driver em `config/converse.php`:

```php
'connections' => [
    'discord' => [
        'driver' => 'discord',
        'bot_token' => env('DISCORD_BOT_TOKEN'),
    ],
],
```

Estenda `Laravel\Converse\Drivers\Driver` e implemente `events`, que transforma um payload de webhook recebido em eventos de bot, e `sendMessage`. Para aceitar webhooks, também implemente `ReceivesWebhooks` e verifique a autenticidade da requisição em `verify`:

```php
<?php

namespace App\Bots\Drivers;

use Illuminate\Http\Request;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Contracts\Drivers\ReceivesWebhooks;
use Laravel\Converse\Drivers\Driver;
use Laravel\Converse\Markdown;
use Laravel\Converse\SentMessage;
use Laravel\Converse\Thread;

class DiscordDriver extends Driver implements ReceivesWebhooks
{
    /**
     * Determine se o webhook recebido é autêntico
     */
    public function verify(Request $request): bool
    {
        // ...
    }

    /**
     * Converta o payload do webhook em eventos de bot
     */
    public function events(array $payload): iterable
    {
        // ...
    }

    /**
     * Envie uma mensagem para a thread fornecida
     */
    public function sendMessage(Thread $thread, Card|Markdown|string $content): SentMessage
    {
        // ...
    }
}
```

A configuração da conexão do driver está disponível em `$this->config`.

Em `events`, produza um evento de bot por mensagem recebida. Anexe o ID da mensagem da plataforma com `withId` e o ID do evento com `withEventId` para que o Converse possa deduplicar webhooks repetidos, e passe `isSelf: true` em `User` para mensagens enviadas pelo próprio bot, para que o Converse as ignore:

```php
use DateTimeImmutable;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

/**
 * Convert the webhook payload into bot events.
 */
public function events(array $payload): iterable
{
    $author = $payload['author'];

    yield Message::make(
        new Thread($this->connection(), $payload['channel_id']),
        $payload['content'],
        new User($author['id'], name: $author['username'], isSelf: $author['id'] === $this->config['bot_id']),
        new DateTimeImmutable($payload['timestamp']),
    )->withId($payload['id'])->withEventId($payload['event_id']);
}
```

Implemente as interfaces correspondentes em `Laravel\Converse\Contracts\Drivers` para cada recurso que sua plataforma suporta. Cada interface habilita sua [capacidade](#capabilities) correspondente, como `SupportsEditMessages` habilitando `Capability::EditMessage`. Duas interfaces adicionais personalizam o comportamento de webhook e de agente:

<div class="content-list" markdown="1">

- `SupportsCreateInlineResponses`: Retornar uma resposta HTTP imediata de `createInlineResponse` para webhooks que a requerem, como um desafio de verificação de plataforma.
- `SuppliesAgentHistory`: Dizer ao Converse que os agentes já recebem seu histórico de mensagens em outro lugar, como de conversas armazenadas, para que o Converse não registre a ferramenta `ListMessages`.

</div>

Você também pode implementar `ProvidesSetup` para que `php artisan converse:setup` possa configurar sua plataforma interativamente. Seu método `setup` recebe um auxiliar `Laravel\Converse\Setup` e pode usar [Laravel Prompts](/docs/{{version}}/prompts) para coletar credenciais:

```php
use Laravel\Converse\Setup;

use function Laravel\Prompts\password;

/**
 * Connect the platform to the bot.
 */
public function setup(Setup $setup): void
{
    $token = password('Bot token', required: true);

    $setup->writeEnvironment([
        'bot_token' => $token,
        'webhook_secret' => $setup->webhookSecret(),
    ]);

    // Register $setup->webhookUrl() with the platform using $token...
}
```

`$setup->webhookUrl()` pede a URL pública da sua aplicação e retorna a URL de webhook do bot. `$setup->webhookSecret()` retorna o secret configurado ou gera um novo secret aleatório. `$setup->writeEnvironment()` grava cada valor alterado no `.env` usando o nome da conexão e da chave, como `DISCORD_BOT_TOKEN`, e atualiza o array de configuração em tempo de execução, embora a instância atual do driver mantenha seu `$this->config` original.

<a name="pruning-threads"></a>
## Podando Threads

O Converse retém threads e eventos de chat web por `CONVERSE_STORAGE_RETENTION` dias, usando 60 por padrão. Qualquer thread sem inscrição ativa e sem atividade por esse número de dias se torna elegível para poda, junto com suas mensagens e anexos armazenados. O Converse não poda as conversas separadas armazenadas pelo AI SDK.

Tanto `Thread` quanto `ThreadEvent` são [modelos Eloquent podáveis](/docs/{{version}}/eloquent#pruning-models). Como `model:prune` descobre modelos apenas em `app/Models`, passe os modelos do Converse explicitamente ao agendar a poda em `routes/console.php`. Se sua aplicação não usa [chat web](#web-chat), passe apenas `Thread::class`:

```php
use Illuminate\Support\Facades\Schedule;
use Laravel\Converse\Models\Thread;
use Laravel\Converse\Models\ThreadEvent;

Schedule::command('model:prune', [
    '--model' => [ThreadEvent::class, Thread::class],
])->daily();
```

<a name="testing"></a>
## Testes

Na sua suíte de testes, você não quer que bots atinjam APIs reais do Slack ou do Telegram. Chame `Converse::fake()` para capturar mensagens de saída em memória, despache um evento recebido com `Converse::incoming()` e faça asserções contra o fake.

Como o Converse persiste mensagens recebidas no seu banco de dados e executa turnos na sua fila, use `RefreshDatabase` e o driver de fila `sync` nos seus testes:

```php tab=Pest
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

test('the bot replies to a mention', function () {
    $fake = Converse::fake();

    Converse::incoming('deploy', Message::make(
        new Thread('slack', 'C0123456789'),
        'Hello @deploy',
        new User('U0000001', name: 'Jane'),
        now()->toDateTimeImmutable(),
    )->withMention());

    $fake->assertSent('Hello, Jane!');
});
```

```php tab=PHPUnit
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

public function test_the_bot_replies_to_a_mention(): void
{
    $fake = Converse::fake();

    Converse::incoming('deploy', Message::make(
        new Thread('slack', 'C0123456789'),
        'Hello @deploy',
        new User('U0000001', name: 'Jane'),
        now()->toDateTimeImmutable(),
    )->withMention());

    $fake->assertSent('Hello, Jane!');
}
```

O bot precisa já estar registrado na conexão do evento. Asserções de string correspondem a qualquer mensagem registrada que contenha o texto dado, cards correspondem ao seu texto de fallback, anexos correspondem à sua legenda ou nome de arquivo quando não há legenda, e mensagens efêmeras são registradas como mensagens enviadas. O fake fornece estas asserções:

```php
use Laravel\Converse\Enums\Emoji;

// Assert a message was sent...
$fake->assertSent('Hello, Jane!');
$fake->assertSentCount(1);
$fake->assertNothingSent();

// Assert a message was edited or deleted...
$fake->assertEdited('approved');
$fake->assertDeleted();

// Afirme que uma reação foi adicionada ou removida
$fake->assertReactionAdded(Emoji::Eyes);
$fake->assertReactionRemoved(Emoji::Eyes);

// Afirme que foi enviado um anexo ou uma mensagem direta
$fake->assertAttachmentSent();
$fake->assertDirectMessageSent('slack', 'U0000001');

// Afirme que um status de indicador de digitação foi exibido
$fake->assertStatus('Searching the docs...');

// Afirme que uma aprovação de ferramenta foi solicitada ou resolvida
$fake->assertApprovalRequested();
$fake->assertApprovalRequested('SendMessage');
$fake->assertApprovalResolved(approved: true);
```

A maioria das asserções também tem contrapartes negadas, incluindo `assertNotSent`, `assertNotEdited`, `assertNotDeleted`, `assertReactionNotAdded`, `assertAttachmentNotSent` e `assertNoApprovalRequested`.

Para asserções mais finas, passe uma closure a `assertSent`, `assertNotSent`, `assertEdited`, `assertNotEdited`, `assertAttachmentSent`, `assertAttachmentNotSent` ou `assertDirectMessageSent`. A closure recebe o conteúdo da mensagem, que pode ser uma string, `Markdown` ou `Card`, junto com a `Thread` de destino:

```php
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Thread;

$fake->assertSent(function (mixed $content, Thread $thread) {
    return $content instanceof Card && $thread->channel()->id() === 'C0123456789';
});
```

Para testar um bot de agente sem chamar seu provider de IA, [faça fake do agente](/docs/{{version}}/ai-sdk#testing-agents) antes de enviar o evento:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

SupportAgent::fake(['Hello, Jane!']);

$fake = Converse::fake();

Converse::incoming('support', Message::make(
    new Thread('slack', 'C0123456789'),
    'Hello @support',
    new User('U0000001', name: 'Jane'),
    now()->toDateTimeImmutable(),
)->withMention());

$fake->assertSent('Hello, Jane!');
```

Para testar um clique em botão, envie um evento `Action` a um bot cujo manipulador implemente `HandlesActions`, como o `SupportBot` do [exemplo combinado de agente e manipulador](#combining-agents-and-handlers):

```php
use Laravel\Converse\BotEvents\Action;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

Converse::incoming('support', new Action(
    new Thread('slack', 'C0123456789'),
    'approve-refund',
    new User('U0000001', name: 'Jane'),
    value: '1042',
    messageId: '1712345678.000100',
));

$fake->assertEdited('approved');
```

Quando as ferramentas de um agente consultam usuários ou baixam anexos, preencha o fake com `withUsers` e `withAttachmentContents`. `withUsers` e `withChannels` também fornecem os destinos `@user` e `#channel` resolvidos por [turnos agendados](#scheduled-turns):

```php
use Laravel\Converse\Channel;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\User;

$fake = Converse::fake()
    ->withUsers(new User('U0000001', name: 'Jane', username: 'jane'))
    ->withChannels(new Channel('C0123456789', '#support'))
    ->withAttachmentContents('F0000001', 'Invoice contents');
```

<a name="testing-web-chats"></a>
### Testando Chats Web

Como um [chat web](#web-chat) recebe mensagens por HTTP, teste-o publicando na rota `web` do bot como um usuário autenticado e lendo as mensagens resultantes a partir de `Converse::chat`:

```php tab=Pest
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

test('the assistant answers in the web chat', function () {
    Assistant::fake(['Hello, Jane!']);

    $this->actingAs(User::factory()->create());

    $this->postJson('/converse/assistant/web', [
        'messages' => [['id' => 'message-1', 'role' => 'user', 'content' => 'Hello']],
    ])->assertAccepted();

    $messages = collect(Converse::chat('assistant')->toArray()['messages']);

    expect($messages->firstWhere('role', 'assistant')['content'])->toBe('Hello, Jane!');
});
```

```php tab=PHPUnit
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

public function test_the_assistant_answers_in_the_web_chat(): void
{
    Assistant::fake(['Hello, Jane!']);

    $this->actingAs(User::factory()->create());

    $this->postJson('/converse/assistant/web', [
        'messages' => [['id' => 'message-1', 'role' => 'user', 'content' => 'Hello']],
    ])->assertAccepted();

    $messages = collect(Converse::chat('assistant')->toArray()['messages']);

    $this->assertSame('Hello, Jane!', $messages->firstWhere('role', 'assistant')['content']);
}
```

Com o driver de fila `sync`, o turno termina antes que a requisição HTTP retorne.
