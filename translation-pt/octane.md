# Laravel Octane

- [Introdução](#introduction)
- [Instalação](#installation)
- [Pré-requisitos do Servidor](#server-prerequisites)
    - [FrankenPHP](#frankenphp)
    - [RoadRunner](#roadrunner)
    - [Swoole](#swoole)
- [Servindo Sua Aplicação](#serving-your-application)
    - [Servindo Sua Aplicação via HTTPS](#serving-your-application-via-https)
    - [Servindo Sua Aplicação via Nginx](#serving-your-application-via-nginx)
    - [Monitorando Alterações em Arquivos](#watching-for-file-changes)
    - [Especificando o Número de Workers](#specifying-the-worker-count)
    - [Especificando o Número Máximo de Requisições](#specifying-the-max-request-count)
    - [Especificando o Tempo Máximo de Execução](#specifying-the-max-execution-time)
    - [Recarregando os Workers](#reloading-the-workers)
    - [Parando o Servidor](#stopping-the-server)
- [Injeção de Dependência e Octane](#dependency-injection-and-octane)
    - [Injeção do Container](#container-injection)
    - [Injeção da Requisição](#request-injection)
    - [Injeção do Repositório de Configuração](#configuration-repository-injection)
- [Gerenciando Vazamentos de Memória](#managing-memory-leaks)
- [Tarefas Concorrentes](#concurrent-tasks)
- [Ticks e Intervalos](#ticks-and-intervals)
- [O Cache do Octane](#the-octane-cache)
    - [Intervalos de Cache](#cache-intervals)
- [Tabelas](#tables)

<a name="introduction"></a>
## Introdução

[Laravel Octane](https://github.com/laravel/octane) turbina o desempenho da sua aplicação ao servi-la usando servidores de aplicação de alto desempenho, incluindo [FrankenPHP](https://frankenphp.dev/), [Open Swoole](https://openswoole.com/), [Swoole](https://github.com/swoole/swoole-src) e [RoadRunner](https://roadrunner.dev). O Octane inicializa sua aplicação uma vez, a mantém em memória e, em seguida, envia requisições a ela em velocidades supersônicas.

<a name="installation"></a>
## Instalação

O Octane pode ser instalado pelo gerenciador de pacotes do Composer:

```shell
composer require laravel/octane
```

Depois de instalar o Octane, você pode executar o comando Artisan `octane:install`, que instalará o arquivo de configuração do Octane na sua aplicação:

```shell
php artisan octane:install
```

<a name="server-prerequisites"></a>
## Pré-requisitos do Servidor

<a name="frankenphp"></a>
### FrankenPHP

[FrankenPHP](https://frankenphp.dev) é um servidor de aplicação PHP, escrito em Go, que oferece suporte a recursos web modernos, como early hints, compressão Brotli e Zstandard. Quando você instala o Octane e escolhe o FrankenPHP como servidor, o Octane baixará e instalará automaticamente o binário do FrankenPHP para você.

> [!WARNING]
> O binário estático do FrankenPHP inclui sua própria cópia do PHP, portanto atualizar a instalação do PHP do seu sistema não atualiza a versão do PHP usada pelo Octane. Você pode conferir a versão do PHP incluída usando o comando `./frankenphp version`. Para aplicar atualizações de segurança do PHP, exclua o binário `frankenphp` do diretório raiz do seu projeto e execute o comando Artisan `php artisan octane:install --server=frankenphp` para baixar a versão mais recente e, em seguida, reinicie o Octane. Se o FrankenPHP estiver instalado em todo o sistema, atualize-o usando o método usado para instalá-lo.

<a name="frankenphp-via-laravel-sail"></a>
#### FrankenPHP via Laravel Sail

Se você planeja desenvolver sua aplicação usando o [Laravel Sail](/docs/{{version}}/sail), deve executar os seguintes comandos para instalar o Octane e o FrankenPHP:

```shell
./vendor/bin/sail up

./vendor/bin/sail composer require laravel/octane
```

Em seguida, você deve usar o comando Artisan `octane:install` para instalar o binário do FrankenPHP:

```shell
./vendor/bin/sail artisan octane:install --server=frankenphp
```

Por fim, adicione uma variável de ambiente `SUPERVISOR_PHP_COMMAND` à definição do serviço `laravel.test` no arquivo `docker-compose.yml` da sua aplicação. Essa variável de ambiente conterá o comando que o Sail usará para servir sua aplicação com o Octane em vez do servidor de desenvolvimento do PHP:

```yaml
services:
  laravel.test:
    environment:
      SUPERVISOR_PHP_COMMAND: "/usr/bin/php -d variables_order=EGPCS /var/www/html/artisan octane:start --server=frankenphp --host=0.0.0.0 --admin-port=2019 --port='${APP_PORT:-80}'" # [tl! add]
      XDG_CONFIG_HOME:  /var/www/html/config # [tl! add]
      XDG_DATA_HOME:  /var/www/html/data # [tl! add]
```

Para ativar HTTPS, HTTP/2 e HTTP/3, aplique estas modificações:

```yaml
services:
  laravel.test:
    ports:
        - '${APP_PORT:-80}:80'
        - '${VITE_PORT:-5173}:${VITE_PORT:-5173}'
        - '443:443' # [tl! add]
        - '443:443/udp' # [tl! add]
    environment:
      SUPERVISOR_PHP_COMMAND: "/usr/bin/php -d variables_order=EGPCS /var/www/html/artisan octane:start --host=localhost --port=443 --admin-port=2019 --https" # [tl! add]
      XDG_CONFIG_HOME:  /var/www/html/config # [tl! add]
      XDG_DATA_HOME:  /var/www/html/data # [tl! add]
```

Normalmente, você deve acessar sua aplicação FrankenPHP do Sail via `https://localhost`, pois usar `https://127.0.0.1` requer configuração adicional e [não é recomendado](https://frankenphp.dev/docs/known-issues/#using-https127001-with-docker).

<a name="frankenphp-via-docker"></a>
#### FrankenPHP via Docker

Usar as imagens Docker oficiais do FrankenPHP pode oferecer melhor desempenho e o uso de extensões adicionais não incluídas nas instalações estáticas do FrankenPHP. Além disso, as imagens Docker oficiais oferecem suporte para executar o FrankenPHP em plataformas que ele não suporta nativamente, como o Windows. As imagens Docker oficiais do FrankenPHP são adequadas tanto para desenvolvimento local quanto para uso em produção.

Você pode usar o seguinte Dockerfile como ponto de partida para colocar sua aplicação Laravel com FrankenPHP em um contêiner:

```dockerfile
FROM dunglas/frankenphp

RUN install-php-extensions \
    pcntl
    # Add other PHP extensions here...

COPY . /app

ENTRYPOINT ["php", "artisan", "octane:frankenphp"]
```

Então, durante o desenvolvimento, você pode usar o seguinte arquivo do Docker Compose para executar sua aplicação:

```yaml
# compose.yaml
services:
  frankenphp:
    build:
      context: .
    entrypoint: php artisan octane:frankenphp --workers=1 --max-requests=1
    ports:
      - "8000:8000"
    volumes:
      - .:/app
```

Se a opção `--log-level` for passada explicitamente para o comando `php artisan octane:start`, o Octane usará o logger nativo do FrankenPHP e, a menos que configurado de outra forma, produzirá logs JSON estruturados.

Você pode consultar [a documentação oficial do FrankenPHP](https://frankenphp.dev/docs/docker/) para obter mais informações sobre como executar o FrankenPHP com o Docker.

<a name="frankenphp-caddyfile"></a>
#### Configuração Personalizada do Caddyfile

Ao usar o FrankenPHP, você pode especificar um Caddyfile personalizado usando a opção `--caddyfile` ao iniciar o Octane:

```shell
php artisan octane:start --server=frankenphp --caddyfile=/path/to/your/Caddyfile
```

Isso permite personalizar a configuração do FrankenPHP além das configurações padrão, como adicionar middleware personalizado, configurar roteamento avançado ou configurar diretivas personalizadas. Você pode consultar a [documentação oficial do Caddy](https://caddyserver.com/docs/caddyfile) para obter mais informações sobre a sintaxe e as opções de configuração do Caddyfile.

<a name="roadrunner"></a>
### RoadRunner

[RoadRunner](https://roadrunner.dev) funciona por meio do binário do RoadRunner, construído com Go. Na primeira vez que você iniciar um servidor Octane baseado em RoadRunner, o Octane oferecerá baixar e instalar o binário do RoadRunner para você.

<a name="roadrunner-via-laravel-sail"></a>
#### RoadRunner via Laravel Sail

Se você planeja desenvolver sua aplicação usando o [Laravel Sail](/docs/{{version}}/sail), deve executar os seguintes comandos para instalar o Octane e o RoadRunner:

```shell
./vendor/bin/sail up

./vendor/bin/sail composer require laravel/octane spiral/roadrunner-cli spiral/roadrunner-http
```

Em seguida, você deve iniciar um shell do Sail e usar o executável `rr` para obter a build mais recente do binário do RoadRunner baseada em Linux:

```shell
./vendor/bin/sail shell

# Within the Sail shell...
./vendor/bin/rr get-binary
```

Então, adicione uma variável de ambiente `SUPERVISOR_PHP_COMMAND` à definição do serviço `laravel.test` no arquivo `docker-compose.yml` da sua aplicação. Essa variável de ambiente conterá o comando que o Sail usará para servir sua aplicação com o Octane em vez do servidor de desenvolvimento do PHP:

```yaml
services:
  laravel.test:
    environment:
      SUPERVISOR_PHP_COMMAND: "/usr/bin/php -d variables_order=EGPCS /var/www/html/artisan octane:start --server=roadrunner --host=0.0.0.0 --rpc-port=6001 --port='${APP_PORT:-80}'" # [tl! add]
```

Por fim, certifique-se de que o binário `rr` seja executável e construa suas imagens do Sail:

```shell
chmod +x ./rr

./vendor/bin/sail build --no-cache
```

<a name="swoole"></a>
### Swoole

Se você planeja usar o servidor de aplicação Swoole para servir sua aplicação Laravel Octane, deve instalar a extensão PHP do Swoole. Normalmente, isso pode ser feito via PECL:

```shell
pecl install swoole
```

<a name="openswoole"></a>
#### Open Swoole

Se você quiser usar o servidor de aplicação Open Swoole para servir sua aplicação Laravel Octane, deve instalar a extensão PHP do Open Swoole. Normalmente, isso pode ser feito via PECL:

```shell
pecl install openswoole
```

Usar o Laravel Octane com o Open Swoole oferece a mesma funcionalidade fornecida pelo Swoole, como tarefas concorrentes, ticks e intervalos.

<a name="swoole-via-laravel-sail"></a>
#### Swoole via Laravel Sail

> [!WARNING]
> Antes de servir uma aplicação Octane via Sail, certifique-se de ter a versão mais recente do Laravel Sail e execute `./vendor/bin/sail build --no-cache` no diretório raiz da sua aplicação.

Como alternativa, você pode desenvolver sua aplicação Octane baseada em Swoole usando o [Laravel Sail](/docs/{{version}}/sail), o ambiente oficial de desenvolvimento do Laravel baseado em Docker. O Laravel Sail inclui a extensão Swoole por padrão. No entanto, você ainda precisará ajustar o arquivo `docker-compose.yml` usado pelo Sail.

Para começar, adicione uma variável de ambiente `SUPERVISOR_PHP_COMMAND` à definição do serviço `laravel.test` no arquivo `docker-compose.yml` da sua aplicação. Essa variável de ambiente conterá o comando que o Sail usará para servir sua aplicação com o Octane em vez do servidor de desenvolvimento do PHP:

```yaml
services:
  laravel.test:
    environment:
      SUPERVISOR_PHP_COMMAND: "/usr/bin/php -d variables_order=EGPCS /var/www/html/artisan octane:start --server=swoole --host=0.0.0.0 --port='${APP_PORT:-80}'" # [tl! add]
```

Por fim, construa suas imagens do Sail:

```shell
./vendor/bin/sail build --no-cache
```

<a name="swoole-configuration"></a>
#### Configuração do Swoole

O Swoole oferece algumas opções de configuração adicionais que você pode adicionar ao seu arquivo de configuração `octane`, se necessário. Como raramente precisam ser alteradas, essas opções não são incluídas no arquivo de configuração padrão:

```php
'swoole' => [
    'options' => [
        'log_file' => storage_path('logs/swoole_http.log'),
        'package_max_length' => 10 * 1024 * 1024,
    ],
],
```

<a name="serving-your-application"></a>
## Servindo Sua Aplicação

O servidor do Octane pode ser iniciado pelo comando Artisan `octane:start`. Por padrão, esse comando utilizará o servidor especificado pela opção de configuração `server` do arquivo de configuração `octane` da sua aplicação:

```shell
php artisan octane:start
```

Por padrão, o Octane iniciará o servidor na porta 8000, então você pode acessar sua aplicação em um navegador web via `http://localhost:8000`.

<a name="keeping-octane-running-in-production"></a>
#### Mantendo o Octane em Execução em Produção

Se você estiver implantando sua aplicação Octane em produção, deve usar um monitor de processos como o Supervisor para garantir que o servidor do Octane continue em execução. Um arquivo de configuração de exemplo do Supervisor para o Octane pode ser parecido com o seguinte:

```ini
[program:octane]
process_name=%(program_name)s_%(process_num)02d
command=php /home/forge/example.com/artisan octane:start --server=frankenphp --host=127.0.0.1 --port=8000
autostart=true
autorestart=true
user=forge
redirect_stderr=true
stdout_logfile=/home/forge/example.com/storage/logs/octane.log
stopwaitsecs=3600
```

<a name="serving-your-application-via-https"></a>
### Servindo Sua Aplicação via HTTPS

Por padrão, as aplicações que executam via Octane geram links com o prefixo `http://`. A variável de ambiente `OCTANE_HTTPS`, usada no arquivo de configuração `config/octane.php` da sua aplicação, pode ser definida como `true` ao servir sua aplicação via HTTPS. Quando esse valor de configuração é definido como `true`, o Octane instruirá o Laravel a prefixar todos os links gerados com `https://`:

```php
'https' => env('OCTANE_HTTPS', false),
```

<a name="serving-your-application-via-nginx"></a>
### Servindo Sua Aplicação via Nginx

> [!NOTE]
> Se você ainda não estiver pronto para gerenciar sua própria configuração de servidor ou não se sentir confortável configurando todos os vários serviços necessários para executar uma aplicação Laravel Octane robusta, considere o [Laravel Cloud](https://cloud.laravel.com), que oferece suporte totalmente gerenciado ao Laravel Octane.

Em ambientes de produção, você deve servir sua aplicação Octane atrás de um servidor web tradicional, como Nginx ou Apache. Isso permitirá que o servidor web sirva seus assets estáticos, como imagens e folhas de estilo, além de gerenciar a terminação SSL.

No exemplo de configuração do Nginx abaixo, o Nginx servirá os assets estáticos do site e fará proxy das requisições para o servidor do Octane em execução na porta 8000:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    listen [::]:80;
    server_name domain.com;
    server_tokens off;
    root /home/forge/domain.com/public;

    index index.php;

    charset utf-8;

    location /index.php {
        try_files /not_exists @octane;
    }

    location / {
        try_files $uri $uri/ @octane;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    access_log off;
    error_log  /var/log/nginx/domain.com-error.log error;

    error_page 404 /index.php;

    location @octane {
        set $suffix "";

        if ($uri = /index.php) {
            set $suffix ?$query_string;
        }

        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header Scheme $scheme;
        proxy_set_header SERVER_PORT $server_port;
        proxy_set_header REMOTE_ADDR $remote_addr;
        proxy_set_header HTTPS $https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_pass http://127.0.0.1:8000$suffix;
    }
}
```

<a name="watching-for-file-changes"></a>
### Monitorando Alterações em Arquivos

Como sua aplicação é carregada em memória uma única vez, no momento em que o servidor do Octane inicia, quaisquer alterações nos arquivos da sua aplicação não serão refletidas quando você atualizar seu navegador. Por exemplo, definições de rota adicionadas ao seu arquivo `routes/web.php` não serão refletidas até que o servidor seja reiniciado. Por conveniência, você pode usar a opção `--watch` para instruir o Octane a reiniciar automaticamente o servidor em qualquer alteração de arquivo dentro da sua aplicação:

```shell
php artisan octane:start --watch
```

Antes de usar esse recurso, você deve garantir que o [Node](https://nodejs.org) esteja instalado no seu ambiente de desenvolvimento local. Além disso, você deve instalar a biblioteca de monitoramento de arquivos [Chokidar](https://github.com/paulmillr/chokidar) no seu projeto:

```shell
npm install --save-dev chokidar
```

Você pode configurar os diretórios e arquivos que devem ser monitorados usando a opção de configuração `watch` no arquivo de configuração `config/octane.php` da sua aplicação.

<a name="specifying-the-worker-count"></a>
### Especificando o Número de Workers

Por padrão, o Octane iniciará um worker de requisições da aplicação para cada núcleo de CPU disponível na sua máquina. Esses workers serão então usados para servir as requisições HTTP recebidas à medida que entram na sua aplicação. Você pode especificar manualmente quantos workers deseja iniciar usando a opção `--workers` ao invocar o comando `octane:start`:

```shell
php artisan octane:start --workers=4
```

Se você estiver usando o servidor de aplicação Swoole, também pode especificar quantos ["task workers"](#concurrent-tasks) deseja iniciar:

```shell
php artisan octane:start --workers=4 --task-workers=6
```

<a name="specifying-the-max-request-count"></a>
### Especificando o Número Máximo de Requisições

Para ajudar a evitar vazamentos de memória inesperados, o Octane reinicia de forma transparente qualquer worker depois que ele tratou 500 requisições. Para ajustar esse número, você pode usar a opção `--max-requests`:

```shell
php artisan octane:start --max-requests=250
```

<a name="specifying-the-max-execution-time"></a>
### Especificando o Tempo Máximo de Execução

Por padrão, o Laravel Octane define um tempo máximo de execução de 30 segundos para requisições recebidas por meio da opção `max_execution_time` no arquivo de configuração `config/octane.php` da sua aplicação:

```php
'max_execution_time' => 30,
```

Essa configuração define o número máximo de segundos durante os quais uma requisição recebida pode ser executada antes de ser encerrada. Definir esse valor como `0` desativa completamente o limite de tempo de execução. Essa opção de configuração é particularmente útil para aplicações que tratam requisições de longa duração, como uploads de arquivo, processamento de dados ou chamadas de API para serviços externos.

> [!WARNING]
> Quando você modificar a configuração `max_execution_time`, deve reiniciar o servidor do Octane para que as alterações tenham efeito.

<a name="reloading-the-workers"></a>
### Recarregando os Workers

Você pode reiniciar de forma transparente os workers da aplicação do servidor do Octane usando o comando `octane:reload`. Normalmente, isso deve ser feito após a implantação, para que seu código recém-implantado seja carregado na memória e usado para servir as requisições subsequentes:

```shell
php artisan octane:reload
```

<a name="stopping-the-server"></a>
### Parando o Servidor

Você pode parar o servidor do Octane usando o comando Artisan `octane:stop`:

```shell
php artisan octane:stop
```

<a name="checking-the-server-status"></a>
#### Verificando o Status do Servidor

Você pode verificar o status atual do servidor do Octane usando o comando Artisan `octane:status`:

```shell
php artisan octane:status
```

<a name="dependency-injection-and-octane"></a>
## Injeção de Dependência e Octane

Como o Octane inicializa sua aplicação uma vez e a mantém em memória enquanto serve requisições, há algumas ressalvas que você deve considerar ao construir sua aplicação. Por exemplo, os métodos `register` e `boot` dos service providers da sua aplicação serão executados apenas uma vez, quando o worker de requisições for inicializado pela primeira vez. Nas requisições subsequentes, a mesma instância da aplicação será reutilizada.

Diante disso, você deve tomar um cuidado especial ao injetar o service container da aplicação ou a requisição no construtor de qualquer objeto. Ao fazer isso, esse objeto pode ter uma versão desatualizada do container ou da requisição nas requisições subsequentes.

O Octane tratará automaticamente da redefinição de qualquer estado do framework first-party entre requisições. No entanto, o Octane nem sempre sabe como redefinir o estado global criado pela sua aplicação. Portanto, você deve estar ciente de como construir sua aplicação de uma forma compatível com o Octane. Abaixo, discutiremos as situações mais comuns que podem causar problemas ao usar o Octane.

<a name="container-injection"></a>
### Injeção do Container

Em geral, você deve evitar injetar o service container da aplicação ou a instância da requisição HTTP nos construtores de outros objetos. Por exemplo, o seguinte binding injeta todo o service container da aplicação em um objeto vinculado como singleton:

```php
use App\Service;
use Illuminate\Contracts\Foundation\Application;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->singleton(Service::class, function (Application $app) {
        return new Service($app);
    });
}
```

Neste exemplo, se a instância `Service` for resolvida durante o processo de inicialização da aplicação, o container será injetado no service e esse mesmo container será mantido pela instância `Service` nas requisições subsequentes. Isso **pode** não ser um problema para a sua aplicação específica; no entanto, pode fazer com que o container fique inesperadamente sem bindings que foram adicionados posteriormente no ciclo de inicialização ou por uma requisição subsequente.

Como alternativa, você pode parar de registrar o binding como singleton, ou pode injetar no service uma closure de resolução de container que sempre resolve a instância atual do container:

```php
use App\Service;
use Illuminate\Container\Container;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(Service::class, function (Application $app) {
    return new Service($app);
});

$this->app->singleton(Service::class, function () {
    return new Service(fn () => Container::getInstance());
});
```

A função auxiliar global `app` e o método `Container::getInstance()` sempre retornarão a versão mais recente do container da aplicação.

<a name="request-injection"></a>
### Injeção da Requisição

Em geral, você deve evitar injetar o service container da aplicação ou a instância da requisição HTTP nos construtores de outros objetos. Por exemplo, o seguinte binding injeta toda a instância da requisição em um objeto vinculado como singleton:

```php
use App\Service;
use Illuminate\Contracts\Foundation\Application;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->singleton(Service::class, function (Application $app) {
        return new Service($app['request']);
    });
}
```

Neste exemplo, se a instância `Service` for resolvida durante o processo de inicialização da aplicação, a requisição HTTP será injetada no service e essa mesma requisição será mantida pela instância `Service` nas requisições subsequentes. Portanto, todos os cabeçalhos, os dados de entrada e os dados da query string estarão incorretos, bem como todos os outros dados da requisição.

Como alternativa, você pode parar de registrar o binding como singleton, ou pode injetar no service uma closure de resolução de requisição que sempre resolve a instância atual da requisição. Ou, a abordagem mais recomendada é simplesmente passar as informações específicas da requisição de que seu objeto precisa para um dos métodos do objeto em tempo de execução:

```php
use App\Service;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(Service::class, function (Application $app) {
    return new Service($app['request']);
});

$this->app->singleton(Service::class, function (Application $app) {
    return new Service(fn () => $app['request']);
});

// Or...

$service->method($request->input('name'));
```

A função auxiliar global `request` sempre retornará a requisição que a aplicação está tratando no momento e, portanto, é seguro usá-la na sua aplicação.

> [!NOTE]
> É aceitável declarar o type-hint da instância `Illuminate\Http\Request` nos métodos do controlador e nas closures de rota da sua aplicação.

<a name="configuration-repository-injection"></a>
### Injeção do Repositório de Configuração

Em geral, você deve evitar injetar a instância do repositório de configuração nos construtores de outros objetos. Por exemplo, o seguinte binding injeta o repositório de configuração em um objeto vinculado como singleton:

```php
use App\Service;
use Illuminate\Contracts\Foundation\Application;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->singleton(Service::class, function (Application $app) {
        return new Service($app->make('config'));
    });
}
```

Neste exemplo, se os valores de configuração mudarem entre requisições, esse service não terá acesso aos novos valores porque depende da instância original do repositório.

Como alternativa, você pode parar de registrar o binding como singleton, ou pode injetar uma closure de resolução do repositório de configuração na classe:

```php
use App\Service;
use Illuminate\Container\Container;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(Service::class, function (Application $app) {
    return new Service($app->make('config'));
});

$this->app->singleton(Service::class, function () {
    return new Service(fn () => Container::getInstance()->make('config'));
});
```

O `config` global sempre retornará a versão mais recente do repositório de configuração e, portanto, é seguro usá-lo na sua aplicação.

<a name="managing-memory-leaks"></a>
### Gerenciando Vazamentos de Memória

Lembre-se: o Octane mantém sua aplicação em memória entre requisições; portanto, adicionar dados a um array estático resultará em um vazamento de memória. Por exemplo, o seguinte controlador tem um vazamento de memória, pois cada requisição à aplicação continuará adicionando dados ao array estático `$data`:

```php
use App\Service;
use Illuminate\Http\Request;
use Illuminate\Support\Str;

/**
 * Manipular uma requisição recebida
 */
public function index(Request $request): array
{
    Service::$data[] = Str::random(10);

    return [
        // ...
    ];
}
```

Ao construir sua aplicação, você deve tomar um cuidado especial para evitar criar esses tipos de vazamentos de memória. Recomenda-se monitorar o uso de memória da sua aplicação durante o desenvolvimento local para garantir que você não esteja introduzindo novos vazamentos de memória na sua aplicação.

<a name="concurrent-tasks"></a>
## Tarefas Concorrentes

> [!WARNING]
> Esse recurso requer o [Swoole](#swoole).

Ao usar o Swoole, você pode executar operações concorrentemente por meio de tarefas leves em segundo plano. Você pode fazer isso usando o método `concurrently` do Octane. Você pode combinar esse método com a desestruturação de arrays do PHP para recuperar os resultados de cada operação:

```php
use App\Models\User;
use App\Models\Server;
use Laravel\Octane\Facades\Octane;

[$users, $servers] = Octane::concurrently([
    fn () => User::all(),
    fn () => Server::all(),
]);
```

As tarefas concorrentes processadas pelo Octane utilizam os "task workers" do Swoole e são executadas em um processo totalmente diferente daquele da requisição recebida. O número de workers disponíveis para processar tarefas concorrentes é determinado pela diretiva `--task-workers` no comando `octane:start`:

```shell
php artisan octane:start --workers=4 --task-workers=6
```

Ao invocar o método `concurrently`, você não deve fornecer mais de 1024 tarefas devido às limitações impostas pelo sistema de tarefas do Swoole.

<a name="ticks-and-intervals"></a>
## Ticks e Intervalos

> [!WARNING]
> Esse recurso requer o [Swoole](#swoole).

Ao usar o Swoole, você pode registrar operações "tick" que serão executadas a cada intervalo de segundos especificado. Você pode registrar callbacks "tick" por meio do método `tick`. O primeiro argumento fornecido ao método `tick` deve ser uma string que representa o nome do ticker. O segundo argumento deve ser um callable que será invocado no intervalo especificado.

Neste exemplo, registraremos uma closure para ser invocada a cada 10 segundos. Normalmente, o método `tick` deve ser chamado dentro do método `boot` de um dos service providers da sua aplicação:

```php
Octane::tick('simple-ticker', fn () => ray('Ticking...'))
    ->seconds(10);
```

Usando o método `immediate`, você pode instruir o Octane a invocar imediatamente o callback do tick quando o servidor do Octane for inicializado pela primeira vez, e a cada N segundos a partir daí:

```php
Octane::tick('simple-ticker', fn () => ray('Ticking...'))
    ->seconds(10)
    ->immediate();
```

<a name="the-octane-cache"></a>
## O Cache do Octane

> [!WARNING]
> Esse recurso requer o [Swoole](#swoole).

Ao usar o Swoole, você pode aproveitar o driver de cache do Octane, que fornece velocidades de leitura e escrita de até 2 milhões de operações por segundo. Portanto, esse driver de cache é uma excelente escolha para aplicações que precisam de velocidades extremas de leitura/escrita na camada de cache.

Esse driver de cache funciona com base em [tabelas do Swoole](https://www.swoole.co.uk/docs/modules/swoole-table). Todos os dados armazenados no cache ficam disponíveis para todos os workers do servidor. No entanto, os dados em cache serão limpos quando o servidor for reiniciado:

```php
Cache::store('octane')->put('framework', 'Laravel', 30);
```

> [!NOTE]
> O número máximo de entradas permitidas no cache do Octane pode ser definido no arquivo de configuração `octane` da sua aplicação.

<a name="cache-intervals"></a>
### Intervalos de Cache

Além dos métodos típicos fornecidos pelo sistema de cache do Laravel, o driver de cache do Octane oferece caches baseados em intervalos. Esses caches são atualizados automaticamente no intervalo especificado e devem ser registrados dentro do método `boot` de um dos service providers da sua aplicação. Por exemplo, o seguinte cache será atualizado a cada cinco segundos:

```php
use Illuminate\Support\Str;

Cache::store('octane')->interval('random', function () {
    return Str::random(10);
}, seconds: 5);
```

<a name="tables"></a>
## Tabelas

> [!WARNING]
> Esse recurso requer o [Swoole](#swoole).

Ao usar o Swoole, você pode definir e interagir com suas próprias [tabelas do Swoole](https://www.swoole.co.uk/docs/modules/swoole-table) arbitrárias. As tabelas do Swoole oferecem vazão extremamente alta e os dados nessas tabelas podem ser acessados por todos os workers do servidor. No entanto, os dados dentro delas serão perdidos quando o servidor for reiniciado.

As tabelas devem ser definidas dentro do array de configuração `tables` do arquivo de configuração `octane` da sua aplicação. Um exemplo de tabela que permite um máximo de 1000 linhas já está configurado para você. O tamanho máximo das colunas string pode ser configurado especificando o tamanho da coluna após o tipo da coluna, como visto abaixo:

```php
'tables' => [
    'example:1000' => [
        'name' => 'string:1000',
        'votes' => 'int',
    ],
],
```

Para acessar uma tabela, você pode usar o método `Octane::table`:

```php
use Laravel\Octane\Facades\Octane;

Octane::table('example')->set('uuid', [
    'name' => 'Nuno Maduro',
    'votes' => 1000,
]);

return Octane::table('example')->get('uuid');
```

> [!WARNING]
> Os tipos de coluna suportados pelas tabelas do Swoole são: `string`, `int` e `float`.
