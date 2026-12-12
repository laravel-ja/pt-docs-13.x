# Implantação

- [Introdução](#introduction)
- [Requisitos do Servidor](#server-requirements)
    - [Requisitos PHP do Laravel](#laravel-php-requirements)
- [Configuração do Servidor](#server-configuration)
    - [Nginx](#nginx)
    - [FrankenPHP](#frankenphp)
    - [Permissões de Diretório](#directory-permissions)
- [Otimização](#optimization)
    - [Armazenando a Configuração em Cache](#optimizing-configuration-loading)
    - [Armazenando Eventos em Cache](#caching-events)
    - [Armazenando Rotas em Cache](#optimizing-route-loading)
    - [Armazenando Views em Cache](#optimizing-view-loading)
- [Recarregando Serviços](#reloading-services)
- [Modo de Depuração](#debug-mode)
- [A Rota de Verificação de Integridade](#the-health-route)
- [Implantação com o Laravel Cloud ou o Forge](#deploying-with-cloud-or-forge)

<a name="introduction"></a>
## Introdução

Quando você estiver pronto para implantar sua aplicação Laravel em produção, há algumas coisas importantes que você pode fazer para garantir que sua aplicação esteja funcionando da forma mais eficiente possível. Neste documento, abordaremos alguns pontos de partida excelentes para garantir que sua aplicação Laravel seja implantada corretamente.

<a name="server-requirements"></a>
## Requisitos do Servidor

<a name="laravel-php-requirements"></a>
### Requisitos PHP do Laravel

O Laravel 13 requer o PHP 8.3 ou superior. Seu servidor deve estar executando uma versão compatível do PHP e ter as extensões PHP exigidas pelo framework Laravel.

Para o Laravel 13, o requisito mínimo de PHP é:

<div class="content-list" markdown="1">

- PHP >= 8.3

</div>

O Laravel também requer as seguintes extensões PHP:

<div class="content-list" markdown="1">

- Extensão PHP Ctype
- Extensão PHP cURL
- Extensão PHP DOM
- Extensão PHP Fileinfo
- Extensão PHP Filter
- Extensão PHP Hash
- Extensão PHP Mbstring
- Extensão PHP OpenSSL
- Extensão PHP PCRE
- Extensão PHP PDO
- Extensão PHP Session
- Extensão PHP Tokenizer
- Extensão PHP XML

</div>

Você pode verificar a versão do PHP instalada no seu servidor com:

```shell
php -v
```

Sua versão do PHP deve ser 8.3 ou superior para executar o Laravel 13.

<a name="server-configuration"></a>
## Configuração do Servidor

<a name="nginx"></a>
### Nginx

Se você estiver implantando sua aplicação em um servidor que executa o Nginx, pode usar o seguinte arquivo de configuração como ponto de partida para configurar seu servidor web. Provavelmente, esse arquivo precisará ser personalizado de acordo com a configuração do seu servidor. **Se você quiser ajuda para gerenciar seu servidor, considere usar uma plataforma Laravel totalmente gerenciada, como o [Laravel Cloud](https://cloud.laravel.com).**

Certifique-se, como na configuração abaixo, de que seu servidor web direciona todas as requisições para o arquivo `public/index.php` da sua aplicação. Você nunca deve tentar mover o arquivo `index.php` para a raiz do seu projeto, pois servir a aplicação a partir da raiz do projeto exporá muitos arquivos de configuração confidenciais à Internet pública:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.com;
    root /srv/example.com/public;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_buffer_size 32k;
        fastcgi_buffers 8 32k;
        fastcgi_busy_buffers_size 64k;
        fastcgi_hide_header X-Powered-By;
    }

    location ~ \.php$ {
        return 404;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

<a name="frankenphp"></a>
### FrankenPHP

O [FrankenPHP](https://frankenphp.dev/) também pode ser usado para servir suas aplicações Laravel. O FrankenPHP é um servidor de aplicações PHP moderno escrito em Go. Para servir uma aplicação PHP Laravel usando o FrankenPHP, você pode simplesmente invocar seu comando `php-server`:

```shell
frankenphp php-server -r public/
```

Para aproveitar recursos mais poderosos compatíveis com o FrankenPHP, como sua integração com o [Laravel Octane](/docs/{{version}}/octane), HTTP/3, compactação moderna ou a capacidade de empacotar aplicações Laravel como binários independentes, consulte a [documentação do FrankenPHP para Laravel](https://frankenphp.dev/docs/laravel/).

<a name="directory-permissions"></a>
### Permissões de Diretório

O Laravel precisará escrever nos diretórios `bootstrap/cache` e `storage`, então você deve garantir que o proprietário do processo do servidor web tenha permissão para escrever nesses diretórios.

<a name="optimization"></a>
## Otimização

Ao implantar sua aplicação em produção, há vários arquivos que devem ser armazenados em cache, incluindo sua configuração, eventos, rotas e views. O Laravel fornece um único e conveniente comando Artisan `optimize` que armazenará todos esses arquivos em cache. Esse comando normalmente deve ser invocado como parte do processo de implantação da sua aplicação:

```shell
php artisan optimize
```

O método `optimize:clear` pode ser usado para remover todos os arquivos de cache gerados pelo comando `optimize`, bem como todas as chaves no driver de cache padrão:

```shell
php artisan optimize:clear
```

Na documentação a seguir, discutiremos cada um dos comandos de otimização detalhados executados pelo comando `optimize`.

<a name="optimizing-configuration-loading"></a>
### Armazenando a Configuração em Cache

Ao implantar sua aplicação em produção, certifique-se de executar o comando Artisan `config:cache` durante o processo de implantação:

```shell
php artisan config:cache
```

Esse comando combinará todos os arquivos de configuração do Laravel em um único arquivo em cache, o que reduz bastante o número de acessos do framework ao sistema de arquivos ao carregar seus valores de configuração.

> [!WARNING]
> Se você executar o comando `config:cache` durante o processo de implantação, certifique-se de chamar a função `env` apenas de dentro dos seus arquivos de configuração. Depois que a configuração for armazenada em cache, o arquivo `.env` não será carregado e todas as chamadas à função `env` para variáveis `.env` retornarão `null`.

<a name="caching-events"></a>
### Armazenando Eventos em Cache

Você deve armazenar em cache os mapeamentos de eventos para listeners descobertos automaticamente da sua aplicação durante o processo de implantação. Isso pode ser feito invocando o comando Artisan `event:cache` durante a implantação:

```shell
php artisan event:cache
```

<a name="optimizing-route-loading"></a>
### Armazenando Rotas em Cache

Se você estiver construindo uma aplicação grande com muitas rotas, certifique-se de executar o comando Artisan `route:cache` durante o processo de implantação:

```shell
php artisan route:cache
```

Esse comando reduz todos os registros de rotas a uma única chamada de método dentro de um arquivo em cache, melhorando o desempenho do registro de rotas ao registrar centenas de rotas.

<a name="optimizing-view-loading"></a>
### Armazenando Views em Cache

Ao implantar sua aplicação em produção, certifique-se de executar o comando Artisan `view:cache` durante o processo de implantação:

```shell
php artisan view:cache
```

Esse comando pré-compila todas as suas views Blade para que não sejam compiladas sob demanda, melhorando o desempenho de cada requisição que retorna uma view.

<a name="reloading-services"></a>
## Recarregando Serviços

> [!NOTE]
> Ao implantar no [Laravel Cloud](https://cloud.laravel.com), não é necessário usar o comando `reload`, pois o recarregamento suave de todos os serviços é tratado automaticamente.

Após implantar uma nova versão da sua aplicação, quaisquer serviços de longa execução, como workers de fila, Laravel Reverb ou Laravel Octane, devem ser recarregados/reiniciados para usar o novo código. O Laravel fornece um único comando Artisan `reload` que encerrará esses serviços:

```shell
php artisan reload
```

Se você não estiver usando o [Laravel Cloud](https://cloud.laravel.com), você deve configurar manualmente um monitor de processos que possa detectar quando seus processos recarregáveis forem encerrados e reiniciá-los automaticamente.

<a name="debug-mode"></a>
## Modo de Depuração

A opção de depuração no seu arquivo de configuração `config/app.php` determina quantas informações sobre um erro são realmente exibidas ao usuário. Por padrão, essa opção é definida para respeitar o valor da variável de ambiente `APP_DEBUG`, armazenada no arquivo `.env` da sua aplicação.

> [!WARNING]
> **No seu ambiente de produção, esse valor deve ser sempre `false`. Se a variável `APP_DEBUG` estiver definida como `true` em produção, você corre o risco de expor valores de configuração confidenciais aos usuários finais da sua aplicação.**

<a name="the-health-route"></a>
## A Rota de Verificação de Integridade

O Laravel inclui uma rota de verificação de integridade integrada que pode ser usada para monitorar o status da sua aplicação. Em produção, essa rota pode ser usada para informar o status da sua aplicação a um monitor de disponibilidade, balanceador de carga ou sistema de orquestração, como o Kubernetes.

Por padrão, a rota de verificação de integridade é servida em `/up` e retornará uma resposta HTTP 200 se a aplicação tiver sido inicializada sem exceções. Caso contrário, uma resposta HTTP 500 será retornada. Você pode configurar a URI dessa rota no arquivo `bootstrap/app` da sua aplicação:

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up', // [tl! remove]
    health: '/status', // [tl! add]
)
```

Quando requisições HTTP são feitas a essa rota, o Laravel também disparará um evento `Illuminate\Foundation\Events\DiagnosingHealth`, permitindo que você execute verificações de integridade adicionais relevantes para sua aplicação. Dentro de um [listener](/docs/{{version}}/events) para esse evento, você pode verificar o status do banco de dados ou do cache da sua aplicação. Se você detectar um problema na sua aplicação, basta lançar uma exceção a partir do listener.

<a name="deploying-with-cloud-or-forge"></a>
## Implantação com o Laravel Cloud ou o Forge

<a name="laravel-cloud"></a>
#### Laravel Cloud

Se você quiser uma plataforma de implantação totalmente gerenciada e com escala automática, ajustada para o Laravel, conheça o [Laravel Cloud](https://cloud.laravel.com). O Laravel Cloud é uma plataforma de implantação robusta para o Laravel, que oferece computação gerenciada, bancos de dados, caches e armazenamento de objetos.

Lance sua aplicação Laravel no Cloud e apaixone-se pela simplicidade escalável. O Laravel Cloud foi ajustado pelos criadores do Laravel para funcionar perfeitamente com o framework, para que você possa continuar escrevendo suas aplicações Laravel exatamente como está acostumado.

<a name="laravel-forge"></a>
#### Laravel Forge

Se você prefere gerenciar seus próprios servidores, mas não se sente confortável configurando todos os vários serviços necessários para executar uma aplicação Laravel robusta, o [Laravel Forge](https://forge.laravel.com) é uma plataforma de gerenciamento de servidores VPS para aplicações Laravel.

O Laravel Forge pode criar servidores em vários provedores de infraestrutura, como DigitalOcean, Linode, AWS e outros. Além disso, o Forge instala e gerencia todas as ferramentas necessárias para criar aplicações Laravel robustas, como Nginx, MySQL, Redis, Memcached, Beanstalk e outros.
