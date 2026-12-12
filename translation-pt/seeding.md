# Banco de Dados: Seeding

- [Introdução](#introduction)
- [Escrevendo Seeders](#writing-seeders)
    - [Usando Factories de Modelos](#using-model-factories)
    - [Chamando Seeders Adicionais](#calling-additional-seeders)
    - [Silenciando Eventos de Modelos](#muting-model-events)
- [Executando Seeders](#running-seeders)

<a name="introduction"></a>
## Introdução

O Laravel inclui a capacidade de popular seu banco de dados com dados usando classes seeder. Todas as classes seeder são armazenadas no diretório `database/seeders`. Por padrão, uma classe `DatabaseSeeder` é definida para você. A partir dessa classe, você pode usar o método `call` para executar outras classes seeder, permitindo que você controle a ordem do seeding.

> [!NOTE]
> A [proteção contra atribuição em massa](/docs/{{version}}/eloquent#mass-assignment) é desativada automaticamente durante o seeding do banco de dados.

<a name="writing-seeders"></a>
## Escrevendo Seeders

Para gerar um seeder, execute o [comando Artisan](/docs/{{version}}/artisan) `make:seeder`. Todos os seeders gerados pelo framework serão colocados no diretório `database/seeders`:

```shell
php artisan make:seeder UserSeeder
```

Uma classe seeder contém apenas um método por padrão: `run`. Este método é chamado quando o [comando Artisan](/docs/{{version}}/artisan) `db:seed` é executado. Dentro do método `run`, você pode inserir dados no seu banco de dados da maneira que desejar. Você pode usar o [construtor de consultas](/docs/{{version}}/queries) para inserir dados manualmente ou pode usar [factories de modelos Eloquent](/docs/{{version}}/eloquent-factories).

Como exemplo, vamos modificar a classe padrão `DatabaseSeeder` e adicionar uma instrução de inserção no banco de dados ao método `run`:

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Str;

class DatabaseSeeder extends Seeder
{
    /**
     * Run the database seeders.
     */
    public function run(): void
    {
        DB::table('users')->insert([
            'name' => Str::random(10),
            'email' => Str::random(10).'@example.com',
            'password' => Hash::make('password'),
        ]);
    }
}
```

> [!NOTE]
> Você pode declarar o type-hint de qualquer dependência necessária dentro da assinatura do método `run`. Elas serão resolvidas automaticamente através do [service container](/docs/{{version}}/container) do Laravel.

<a name="using-model-factories"></a>
### Usando Factories de Modelos

É claro que especificar manualmente os atributos de cada seed de modelo é trabalhoso. Em vez disso, você pode usar [factories de modelos](/docs/{{version}}/eloquent-factories) para gerar convenientemente grandes quantidades de registros no banco de dados. Primeiro, revise a [documentação de factories de modelos](/docs/{{version}}/eloquent-factories) para aprender como definir suas factories.

Por exemplo, vamos criar 50 usuários, cada um com um post relacionado:

```php
use App\Models\User;

/**
 * Run the database seeders.
 */
public function run(): void
{
    User::factory()
        ->count(50)
        ->hasPosts(1)
        ->create();
}
```

<a name="calling-additional-seeders"></a>
### Chamando Seeders Adicionais

Dentro da classe `DatabaseSeeder`, você pode usar o método `call` para executar classes seeder adicionais. Usar o método `call` permite dividir o seeding do seu banco de dados em vários arquivos, para que nenhuma classe seeder individual se torne muito grande. O método `call` aceita um array de classes seeder que devem ser executadas:

```php
/**
 * Run the database seeders.
 */
public function run(): void
{
    $this->call([
        UserSeeder::class,
        PostSeeder::class,
        CommentSeeder::class,
    ]);
}
```

<a name="muting-model-events"></a>
### Silenciando Eventos de Modelos

Ao executar seeds, você pode querer impedir que os modelos despachem eventos. Você pode fazer isso usando a trait `WithoutModelEvents`. Quando usada, a trait `WithoutModelEvents` garante que nenhum evento de modelo seja despachado, mesmo se classes seeder adicionais forem executadas por meio do método `call`:

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Database\Console\Seeds\WithoutModelEvents;

class DatabaseSeeder extends Seeder
{
    use WithoutModelEvents;

    /**
     * Run the database seeders.
     */
    public function run(): void
    {
        $this->call([
            UserSeeder::class,
        ]);
    }
}
```

<a name="running-seeders"></a>
## Executando Seeders

Você pode executar o comando Artisan `db:seed` para popular seu banco de dados. Por padrão, o comando `db:seed` executa a classe `Database\Seeders\DatabaseSeeder`, que por sua vez pode invocar outras classes seeder. No entanto, você pode usar a opção `--class` para especificar uma classe seeder específica para executar individualmente:

```shell
php artisan db:seed

php artisan db:seed --class=UserSeeder
```

Você também pode popular seu banco de dados usando o comando `migrate:fresh` em combinação com a opção `--seed`, que descartará todas as tabelas e executará novamente todas as suas migrações. Este comando é útil para reconstruir completamente seu banco de dados. A opção `--seeder` pode ser usada para especificar um seeder específico a ser executado:

```shell
php artisan migrate:fresh --seed

php artisan migrate:fresh --seed --seeder=UserSeeder
```

<a name="forcing-seeding-production"></a>
#### Forçando Seeders a Serem Executados em Produção

Algumas operações de seeding podem fazer com que você altere ou perca dados. Para protegê-lo de executar comandos de seeding no seu banco de dados de produção, você será solicitado a confirmar antes que os seeders sejam executados no ambiente `production`. Para forçar a execução dos seeders sem um prompt, use a flag `--force`:

```shell
php artisan db:seed --force
```
