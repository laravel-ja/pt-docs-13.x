# Banco de Dados: Primeiros Passos

- [Introdução](#introduction)
    - [Configuração](#configuration)
    - [Conexões de Leitura e Escrita](#read-and-write-connections)
    - [Conexões PostgreSQL com Pool](#pooled-postgresql-connections)
- [Executando Consultas SQL](#running-queries)
    - [Usando Várias Conexões com o Banco de Dados](#using-multiple-database-connections)
    - [Executando Consultas Analíticas no Vitess](#running-analytical-queries-on-vitess)
    - [Ouvindo Eventos de Consulta](#listening-for-query-events)
    - [Monitorando o Tempo Cumulativo de Consultas](#monitoring-cumulative-query-time)
- [Transações no Banco de Dados](#database-transactions)
- [Conectando-se ao CLI do Banco de Dados](#connecting-to-the-database-cli)
- [Inspecionando Seus Bancos de Dados](#inspecting-your-databases)
- [Monitorando Seus Bancos de Dados](#monitoring-your-databases)

<a name="introduction"></a>
## Introdução

Quase todas as aplicações web modernas interagem com um banco de dados. O Laravel torna extremamente simples interagir com uma variedade de bancos de dados suportados usando SQL bruto, um [construtor de consultas fluente](/docs/{{version}}/queries) e o [Eloquent ORM](/docs/{{version}}/eloquent). Atualmente, o Laravel oferece suporte first-party para cinco bancos de dados:

<div class="content-list" markdown="1">

- MariaDB 10.3+ ([Política de Versões](https://mariadb.org/about/#maintenance-policy))
- MySQL 5.7+ ([Política de Versões](https://en.wikipedia.org/wiki/MySQL#Release_history))
- PostgreSQL 10.0+ ([Política de Versões](https://www.postgresql.org/support/versioning/))
- SQLite 3.26.0+
- SQL Server 2017+ ([Política de Versões](https://docs.microsoft.com/en-us/lifecycle/products/?products=sql-server))

</div>

Além disso, o MongoDB é suportado por meio do pacote `mongodb/laravel-mongodb`, mantido oficialmente pela MongoDB. Consulte a documentação do [Laravel MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/) para obter mais informações.

<a name="configuration"></a>
### Configuração

A configuração dos serviços de banco de dados do Laravel está localizada no arquivo de configuração `config/database.php` da sua aplicação. Neste arquivo, você pode definir todas as suas conexões com o banco de dados, bem como especificar qual conexão deve ser usada por padrão. A maioria das opções de configuração neste arquivo é orientada pelos valores das variáveis de ambiente da sua aplicação. Exemplos para a maioria dos sistemas de banco de dados suportados pelo Laravel são fornecidos neste arquivo.

Por padrão, a [configuração de ambiente](/docs/{{version}}/configuration#environment-configuration) de exemplo do Laravel está pronta para uso com o [Laravel Sail](/docs/{{version}}/sail), que é uma configuração do Docker para desenvolver aplicações Laravel na sua máquina local. No entanto, você pode modificar a configuração do seu banco de dados conforme necessário para o seu banco de dados local.

<a name="sqlite-configuration"></a>
#### Configuração do SQLite

Os bancos de dados SQLite ficam armazenados em um único arquivo no seu sistema de arquivos. Você pode criar um novo banco de dados SQLite usando o comando `touch` no seu terminal: `touch database/database.sqlite`. Depois que o banco de dados for criado, você pode configurar facilmente suas variáveis de ambiente para apontarem para este banco de dados colocando o caminho absoluto para o banco de dados na variável de ambiente `DB_DATABASE`:

```ini
DB_CONNECTION=sqlite
DB_DATABASE=/absolute/path/to/database.sqlite
```

Por padrão, as restrições de chave estrangeira são ativadas para conexões SQLite. Se você quiser desativá-las, defina a variável de ambiente `DB_FOREIGN_KEYS` como `false`:

```ini
DB_FOREIGN_KEYS=false
```

> [!NOTE]
> Se você usar o [instalador do Laravel](/docs/{{version}}/installation#creating-a-laravel-project) para criar sua aplicação Laravel e selecionar o SQLite como seu banco de dados, o Laravel criará automaticamente um arquivo `database/database.sqlite` e executará as [migrações de banco de dados](/docs/{{version}}/migrations) padrão para você.

<a name="mssql-configuration"></a>
#### Configuração do Microsoft SQL Server

Para usar um banco de dados Microsoft SQL Server, você deve garantir que as extensões PHP `sqlsrv` e `pdo_sqlsrv` estejam instaladas, bem como quaisquer dependências que elas possam exigir, como o driver ODBC do Microsoft SQL.

<a name="configuration-using-urls"></a>
#### Configuração Usando URLs

Normalmente, as conexões com o banco de dados são configuradas usando vários valores de configuração, como `host`, `database`, `username`, `password`, etc. Cada um desses valores de configuração tem sua própria variável de ambiente correspondente. Isso significa que, ao configurar as informações da sua conexão com o banco de dados em um servidor de produção, você precisa gerenciar várias variáveis de ambiente.

Alguns provedores gerenciados de banco de dados, como AWS e Heroku, fornecem uma única "URL" de banco de dados que contém todas as informações de conexão em uma única string. Um exemplo de URL de banco de dados pode ser algo como o seguinte:

```html
mysql://root:password@127.0.0.1/forge?charset=UTF-8
```

Essas URLs normalmente seguem uma convenção de esquema padrão:

```html
driver://username:password@host:port/database?options
```

Para conveniência, o Laravel suporta essas URLs como uma alternativa à configuração do seu banco de dados com várias opções de configuração. Se a opção de configuração `url` (ou a variável de ambiente `DB_URL` correspondente) estiver presente, ela será usada para extrair as informações de conexão e credenciais do banco de dados.

<a name="read-and-write-connections"></a>
### Conexões de Leitura e Escrita

Às vezes, você pode querer usar uma conexão com o banco de dados para instruções SELECT e outra para instruções INSERT, UPDATE e DELETE. O Laravel torna isso muito simples, e as conexões apropriadas serão sempre usadas, quer você esteja usando consultas brutas, o construtor de consultas ou o Eloquent ORM.

Para ver como as conexões de leitura / escrita devem ser configuradas, vejamos este exemplo:

```php
'mysql' => [
    'driver' => 'mysql',
    
    'read' => [
        'host' => [
            '192.168.1.1',
            '196.168.1.2',
        ],
    ],
    'write' => [
        'host' => [
            '192.168.1.3',
        ],
    ],
    'sticky' => true,
    
    'port' => env('DB_PORT', '3306'),
    'database' => env('DB_DATABASE', 'laravel'),
    'username' => env('DB_USERNAME', 'root'),
    'password' => env('DB_PASSWORD', ''),
    'unix_socket' => env('DB_SOCKET', ''),
    'charset' => env('DB_CHARSET', 'utf8mb4'),
    'collation' => env('DB_COLLATION', 'utf8mb4_unicode_ci'),
    'prefix' => '',
    'prefix_indexes' => true,
    'strict' => true,
    'engine' => null,
    'options' => extension_loaded('pdo_mysql') ? array_filter([
        (PHP_VERSION_ID >= 80500 ? \Pdo\Mysql::ATTR_SSL_CA : \PDO::MYSQL_ATTR_SSL_CA) => env('MYSQL_ATTR_SSL_CA'),
    ]) : [],
],
```

Observe que três chaves foram adicionadas ao array de configuração: `read`, `write` e `sticky`. As chaves `read` e `write` têm valores de array contendo uma única chave: `host`. O restante das opções do banco de dados para as conexões `read` e `write` será mesclado a partir do array de configuração principal `mysql`.

Você só precisa colocar itens nos arrays `read` e `write` se quiser substituir os valores do array principal `mysql`. Assim, neste caso, `192.168.1.1` será usado como o host para a conexão de "leitura", enquanto `192.168.1.3` será usado para a conexão de "escrita". As credenciais do banco de dados, o prefixo, o conjunto de caracteres e todas as outras opções no array principal `mysql` serão compartilhados entre as duas conexões. Quando vários valores existirem no array de configuração `host`, um host do banco de dados será escolhido aleatoriamente para cada requisição.

<a name="the-sticky-option"></a>
#### A Opção `sticky`

A opção `sticky` é um valor *opcional* que pode ser usado para permitir a leitura imediata de registros que foram escritos no banco de dados durante o ciclo da requisição atual. Se a opção `sticky` estiver ativada e uma operação de "escrita" tiver sido realizada no banco de dados durante o ciclo da requisição atual, quaisquer operações de "leitura" subsequentes usarão a conexão de "escrita". Isso garante que quaisquer dados escritos durante o ciclo da requisição possam ser lidos imediatamente de volta do banco de dados durante essa mesma requisição. Cabe a você decidir se esse é o comportamento desejado para sua aplicação.

Se você precisar realizar operações de escrita sem acionar a aderência (stickiness) para leituras subsequentes (por exemplo, atualizando o progresso de um job ou registrando timestamps de auditoria), você pode executar as operações dentro do método `withoutAffectingStickiness`:

```php
use Illuminate\Support\Facades\DB;

DB::withoutAffectingStickiness(function () {
    DB::table('jobs')->where('id', $jobId)->update(['started_at' => now()]);
});

// Subsequent reads will continue using the read connection...
```

<a name="preventing-stale-database-reads"></a>
#### Evitando Leituras Desatualizadas do Banco de Dados

Embora a opção `sticky` afete apenas a requisição atual, o middleware `Illuminate\Foundation\Http\Middleware\PreventStaleDatabaseReads` permite que requisições subsequentes na mesma sessão leiam dados escritos recentemente a partir da conexão de escrita. Isso pode ajudar a evitar que os usuários vejam dados desatualizados enquanto suas réplicas de leitura acompanham o banco de dados de escrita.

Para ativar esse comportamento, anexe o middleware ao grupo de middleware `web` no arquivo `bootstrap/app.php` da sua aplicação:

```php
use Illuminate\Foundation\Configuration\Middleware;
use Illuminate\Foundation\Http\Middleware\PreventStaleDatabaseReads;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->web(append: [
        PreventStaleDatabaseReads::class,
    ]);
})
```

O middleware rastreia escritas na conexão padrão com o banco de dados na sessão do usuário. Por padrão, requisições feitas até dois segundos após uma escrita usarão a conexão de escrita para leituras nessa conexão. Você pode personalizar essa duração usando o método `for` do middleware:

```php
$middleware->web(append: [
    PreventStaleDatabaseReads::for(5),
]);
```

Como esse middleware depende da sessão, ele deve ser executado após o middleware `Illuminate\Session\Middleware\StartSession`. Ele não afeta leituras feitas por outras sessões ou em outras conexões com o banco de dados.

<a name="using-the-write-connection-for-reads"></a>
#### Usando a Conexão de Escrita para Leituras

Se você precisar garantir que todas as leituras de uma conexão usem o banco de dados de escrita durante a execução de um callback, você pode usar o método `usingWritePdo` da conexão:

```php
use Illuminate\Support\Facades\DB;

$users = DB::connection()->usingWritePdo(fn ($connection) => $connection->table('users')->get());
```

Isso também se aplica a consultas do Eloquent e consultas de relacionamento executadas dentro do callback usando a mesma conexão. O método retorna o resultado do callback e restaura a preferência de leitura anterior da conexão quando o callback termina, mesmo se uma exceção for lançada.

<a name="pooled-postgresql-connections"></a>
### Conexões PostgreSQL com Pool

Muitos provedores gerenciados de PostgreSQL oferecem pooling de conexões no modo de transação por meio de serviços como o PgBouncer ou proxy de conexão. Esses poolers são ideais para consultas da aplicação, mas algumas operações de esquema, migrações e comandos de manutenção exigem uma conexão direta com o banco de dados.

Para usar um pooler de transação com o PostgreSQL, configure a conexão com pool como de costume e forneça os detalhes da conexão direta por meio da opção de configuração `direct`:

```php
'pgsql' => [
    'driver' => 'pgsql',
    // ...
    'pooled' => env('DB_POOLED', false),
    'direct' => array_filter([
        'host' => env('DB_DIRECT_HOST'),
        'port' => env('DB_DIRECT_PORT'),
        'username' => env('DB_DIRECT_USERNAME'),
        'password' => env('DB_DIRECT_PASSWORD'),
        'sslmode' => env('DB_DIRECT_SSLMODE'),
    ]),
],
```

Quando uma conexão PostgreSQL é configurada como com pool, o Laravel ativa automaticamente os prepares emulados para a conexão com pool. A conexão direta herda quaisquer opções não definidas explicitamente na configuração `direct` e usa prepares nativos por padrão.

O Laravel usa automaticamente a conexão direta para migrações, dumps e restaurações de esquema, `db:wipe`, `db:show` e `db:table`. O comando `db` também usa a conexão direta por padrão quando o modo com pool está ativado e uma conexão direta está configurada; você pode passar a opção `--pooled` para usar a conexão com pool:

```shell
php artisan db --pooled
```

Se você precisar usar explicitamente a conexão direta na sua aplicação, anexe o sufixo `::direct` ao nome da conexão:

```php
DB::connection('pgsql::direct')->statement('create extension if not exists "uuid-ossp"');
```

<a name="running-queries"></a>
## Executando Consultas SQL

Depois de configurar sua conexão com o banco de dados, você pode executar consultas usando a facade `DB`. A facade `DB` fornece métodos para cada tipo de consulta: `select`, `update`, `insert`, `delete` e `statement`.

<a name="running-a-select-query"></a>
#### Executando uma Consulta Select

Para executar uma consulta SELECT básica, você pode usar o método `select` na facade `DB`:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\DB;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Mostre uma lista de todos os usuários da aplicação
     */
    public function index(): View
    {
        $users = DB::select('select * from users where active = ?', [1]);

        return view('user.index', ['users' => $users]);
    }
}
```

O primeiro argumento passado ao método `select` é a consulta SQL, enquanto o segundo corresponde a quaisquer bindings de parâmetros que precisam ser vinculados à consulta. Normalmente, esses são os valores das restrições da cláusula `where`. O binding de parâmetros fornece proteção contra injeção de SQL.

O método `select` sempre retornará um `array` de resultados. Cada resultado dentro do array será um objeto PHP `stdClass` representando um registro do banco de dados:

```php
use Illuminate\Support\Facades\DB;

$users = DB::select('select * from users');

foreach ($users as $user) {
    echo $user->name;
}
```

<a name="selecting-scalar-values"></a>
#### Selecionando Valores Escalares

Às vezes, sua consulta ao banco de dados pode resultar em um único valor escalar. Em vez de precisar recuperar o resultado escalar da consulta de um objeto de registro, o Laravel permite que você recupere esse valor diretamente usando o método `scalar`:

```php
$burgers = DB::scalar(
    "select count(case when food = 'burger' then 1 end) as burgers from menu"
);
```

<a name="selecting-multiple-result-sets"></a>
#### Selecionando Vários Conjuntos de Resultados

Se sua aplicação chama procedimentos armazenados que retornam vários conjuntos de resultados, você pode usar o método `selectResultSets` para recuperar todos os conjuntos de resultados retornados pelo procedimento armazenado:

```php
[$options, $notifications] = DB::selectResultSets(
    "CALL get_user_options_and_notifications(?)", [$request->user()->id]
);
```

<a name="using-named-bindings"></a>
#### Usando Bindings Nomeados

Em vez de usar `?` para representar seus bindings de parâmetros, você pode executar uma consulta usando bindings nomeados:

```php
$results = DB::select('select * from users where id = :id', ['id' => 1]);
```

<a name="running-an-insert-statement"></a>
#### Executando uma Instrução Insert

Para executar uma instrução `insert`, você pode usar o método `insert` na facade `DB`. Assim como o `select`, este método aceita a consulta SQL como seu primeiro argumento e bindings como seu segundo argumento:

```php
use Illuminate\Support\Facades\DB;

DB::insert('insert into users (id, name) values (?, ?)', [1, 'Marc']);
```

<a name="running-an-update-statement"></a>
#### Executando uma Instrução Update

O método `update` deve ser usado para atualizar registros existentes no banco de dados. O número de linhas afetadas pela instrução é retornado pelo método:

```php
use Illuminate\Support\Facades\DB;

$affected = DB::update(
    'update users set votes = 100 where name = ?',
    ['Anita']
);
```

<a name="running-a-delete-statement"></a>
#### Executando uma Instrução Delete

O método `delete` deve ser usado para excluir registros do banco de dados. Assim como o `update`, o número de linhas afetadas será retornado pelo método:

```php
use Illuminate\Support\Facades\DB;

$deleted = DB::delete('delete from users');
```

<a name="running-a-general-statement"></a>
#### Executando uma Instrução Genérica

Algumas instruções do banco de dados não retornam nenhum valor. Para esses tipos de operações, você pode usar o método `statement` na facade `DB`:

```php
DB::statement('drop table users');
```

<a name="running-an-unprepared-statement"></a>
#### Executando uma Instrução Não Preparada

Às vezes, você pode querer executar uma instrução SQL sem vincular nenhum valor. Você pode usar o método `unprepared` da facade `DB` para isso:

```php
DB::unprepared('update users set votes = 100 where name = "Dries"');
```

> [!WARNING]
> Como instruções não preparadas não vinculam parâmetros, elas podem ser vulneráveis a injeção de SQL. Você nunca deve permitir valores controlados pelo usuário dentro de uma instrução não preparada.

<a name="implicit-commits-in-transactions"></a>
#### Commits Implícitos

Ao usar os métodos `statement` e `unprepared` da facade `DB` dentro de transações, você deve ter cuidado para evitar instruções que causem [commits implícitos](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html). Essas instruções farão com que o mecanismo do banco de dados confirme indiretamente toda a transação, deixando o Laravel sem saber do nível de transação do banco de dados. Um exemplo de tal instrução é criar uma tabela no banco de dados:

```php
DB::unprepared('create table a (col varchar(1) null)');
```

Consulte o manual do MySQL para obter [uma lista de todas as instruções](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html) que acionam commits implícitos.

<a name="using-multiple-database-connections"></a>
### Usando Várias Conexões com o Banco de Dados

Se sua aplicação define várias conexões no arquivo de configuração `config/database.php`, você pode acessar cada conexão por meio do método `connection` fornecido pela facade `DB`. O nome da conexão passado ao método `connection` deve corresponder a uma das conexões listadas no seu arquivo de configuração `config/database.php` ou configuradas em tempo de execução usando o helper `config`:

```php
use Illuminate\Support\Facades\DB;

$users = DB::connection('sqlite')->select(/* ... */);
```

Você pode acessar a instância PDO bruta e subjacente de uma conexão usando o método `getPdo` em uma instância de conexão:

```php
$pdo = DB::connection()->getPdo();
```

<a name="running-analytical-queries-on-vitess"></a>
### Executando Consultas Analíticas no Vitess

Ao usar um banco de dados Vitess, como o PlanetScale, você pode usar o método `olap` para executar consultas analíticas usando a carga de trabalho OLAP:

```php
use Illuminate\Support\Facades\DB;

$totals = DB::connection('mysql')->olap(fn ($connection) => $connection->table('orders')
    ->selectRaw('customer_id, sum(total) as total')
    ->groupBy('customer_id')
    ->get()
);
```

O Laravel define a carga de trabalho nas conexões de leitura e escrita e, em seguida, a redefine para OLTP quando o callback termina, mesmo se uma exceção for lançada. O método `olap` retorna o resultado do callback. Em conexões MySQL que não estão usando o Vitess, o callback é executado sem alterar a carga de trabalho.

Você pode determinar se uma conexão MySQL está usando o Vitess por meio do método `isVitess`:

```php
$isVitess = DB::connection('mysql')->isVitess();
```

<a name="listening-for-query-events"></a>
### Ouvindo Eventos de Consulta

Se você quiser especificar uma closure que é invocada para cada consulta SQL executada pela sua aplicação, você pode usar o método `listen` da facade `DB`. Este método pode ser útil para registrar consultas ou depurar. Você pode registrar sua closure de listener de consulta no método `boot` de um [service provider](/docs/{{version}}/providers):

```php
<?php

namespace App\Providers;

use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Support\Facades\DB;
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
        DB::listen(function (QueryExecuted $query) {
            // $query->sql;
            // $query->bindings;
            // $query->time;
            // $query->toRawSql();
        });
    }
}
```

<a name="monitoring-cumulative-query-time"></a>
### Monitorando o Tempo Cumulativo de Consultas

Um gargalo comum de desempenho das aplicações web modernas é a quantidade de tempo gasto consultando bancos de dados. Felizmente, o Laravel pode invocar uma closure ou callback de sua escolha quando sua aplicação gasta muito tempo consultando o banco de dados durante uma única requisição. Para começar, forneça um limite de tempo de consulta (em milissegundos) e uma closure ao método `whenQueryingForLongerThan`. Você pode invocar este método no método `boot` de um [service provider](/docs/{{version}}/providers):

```php
<?php

namespace App\Providers;

use Illuminate\Database\Connection;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\ServiceProvider;
use Illuminate\Database\Events\QueryExecuted;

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
        DB::whenQueryingForLongerThan(500, function (Connection $connection, QueryExecuted $event) {
            // Notifique a equipe de desenvolvimento
        });
    }
}
```

<a name="database-transactions"></a>
## Transações no Banco de Dados

Você pode usar o método `transaction` fornecido pela facade `DB` para executar um conjunto de operações dentro de uma transação no banco de dados. Se uma exceção for lançada dentro da closure da transação, a transação será automaticamente revertida e a exceção será lançada novamente. Se a closure for executada com sucesso, a transação será automaticamente confirmada. Você não precisa se preocupar em reverter ou confirmar manualmente ao usar o método `transaction`:

```php
use Illuminate\Support\Facades\DB;

DB::transaction(function () {
    DB::update('update users set votes = 1');

    DB::delete('delete from posts');
});
```

<a name="handling-deadlocks"></a>
#### Lidando com Deadlocks

O método `transaction` aceita um segundo argumento opcional que define o número de vezes que uma transação deve ser tentada novamente quando ocorre um deadlock. Depois que essas tentativas se esgotarem, uma exceção será lançada:

```php
use Illuminate\Support\Facades\DB;

DB::transaction(function () {
    DB::update('update users set votes = 1');

    DB::delete('delete from posts');
}, attempts: 5);
```

<a name="manually-using-transactions"></a>
#### Usando Transações Manualmente

Se você quiser iniciar uma transação manualmente e ter controle completo sobre reversões e confirmações, você pode usar o método `beginTransaction` fornecido pela facade `DB`:

```php
use Illuminate\Support\Facades\DB;

DB::beginTransaction();
```

Você pode reverter a transação por meio do método `rollBack`:

```php
DB::rollBack();
```

Por fim, você pode confirmar uma transação por meio do método `commit`:

```php
DB::commit();
```

> [!NOTE]
> Os métodos de transação da facade `DB` controlam as transações tanto do [construtor de consultas](/docs/{{version}}/queries) quanto do [Eloquent ORM](/docs/{{version}}/eloquent).

<a name="connecting-to-the-database-cli"></a>
## Conectando-se ao CLI do Banco de Dados

Se você quiser se conectar ao CLI do seu banco de dados, você pode usar o comando Artisan `db`:

```shell
php artisan db
```

Se necessário, você pode especificar o nome de uma conexão para se conectar a uma que não seja a conexão padrão:

```shell
php artisan db mysql
```

<a name="inspecting-your-databases"></a>
## Inspecionando Seus Bancos de Dados

Usando os comandos Artisan `db:show` e `db:table`, você pode obter informações valiosas sobre seu banco de dados e suas tabelas associadas. Para ver uma visão geral do seu banco de dados, incluindo seu tamanho, tipo, número de conexões abertas e um resumo de suas tabelas, você pode usar o comando `db:show`:

```shell
php artisan db:show
```

Você pode especificar qual conexão com o banco de dados deve ser inspecionada fornecendo o nome da conexão com o banco de dados ao comando por meio da opção `--database`:

```shell
php artisan db:show --database=pgsql
```

Se você quiser incluir contagens de linhas de tabela e detalhes de views do banco de dados na saída do comando, você pode fornecer as opções `--counts` e `--views`, respectivamente. Em bancos de dados grandes, recuperar contagens de linhas e detalhes de views pode ser lento:

```shell
php artisan db:show --counts --views
```

Além disso, você pode usar os seguintes métodos `Schema` para inspecionar seu banco de dados:

```php
use Illuminate\Support\Facades\Schema;

$tables = Schema::getTables();
$views = Schema::getViews();
$columns = Schema::getColumns('users');
$indexes = Schema::getIndexes('users');
$foreignKeys = Schema::getForeignKeys('users');
```

Se você quiser inspecionar uma conexão com o banco de dados que não é a conexão padrão da sua aplicação, você pode usar o método `connection`:

```php
$columns = Schema::connection('sqlite')->getColumns('users');
```

<a name="table-overview"></a>
#### Visão Geral da Tabela

Se você quiser obter uma visão geral de uma tabela individual dentro do seu banco de dados, você pode executar o comando Artisan `db:table`. Este comando fornece uma visão geral de uma tabela do banco de dados, incluindo suas colunas, tipos, atributos, chaves e índices:

```shell
php artisan db:table users
```

<a name="monitoring-your-databases"></a>
## Monitorando Seus Bancos de Dados

Usando o comando Artisan `db:monitor`, você pode instruir o Laravel a despachar um evento `Illuminate\Database\Events\DatabaseBusy` se seu banco de dados estiver gerenciando mais do que um número especificado de conexões abertas.

Para começar, você deve agendar o comando `db:monitor` para [executar a cada minuto](/docs/{{version}}/scheduling). O comando aceita os nomes das configurações de conexão com o banco de dados que você deseja monitorar, bem como o número máximo de conexões abertas que deve ser tolerado antes de despachar um evento:

```shell
php artisan db:monitor --databases=mysql,pgsql --max=100
```

Agendar apenas esse comando não é suficiente para gerar uma notificação que o alerte sobre o número de conexões abertas. Quando o comando encontra um banco de dados cujo número de conexões abertas excede seu limite, um evento `DatabaseBusy` será despachado. Você deve ouvir esse evento dentro do `AppServiceProvider` da sua aplicação para enviar uma notificação a você ou à sua equipe de desenvolvimento:

```php
use App\Notifications\DatabaseApproachingMaxConnections;
use Illuminate\Database\Events\DatabaseBusy;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Notification;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Event::listen(function (DatabaseBusy $event) {
        Notification::route('mail', 'dev@example.com')
            ->notify(new DatabaseApproachingMaxConnections(
                $event->connectionName,
                $event->connections
            ));
    });
}
```
