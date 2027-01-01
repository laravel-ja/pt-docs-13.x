# Testes de Banco de Dados

- [Introdução](#introduction)
    - [Redefinindo o Banco de Dados Após Cada Teste](#resetting-the-database-after-each-test)
- [Factories de Modelos](#model-factories)
- [Executando Seeders](#running-seeders)
- [Asserções Disponíveis](#available-assertions)

<a name="introduction"></a>
## Introdução

O Laravel oferece uma variedade de ferramentas e asserções úteis para facilitar o teste das suas aplicações orientadas a banco de dados. Além disso, as factories de modelos e os seeders do Laravel facilitam a criação de registros no banco de dados de teste usando os models e relacionamentos do Eloquent da sua aplicação. Discutiremos todos esses recursos poderosos na documentação a seguir.

<a name="resetting-the-database-after-each-test"></a>
### Redefinindo o Banco de Dados Após Cada Teste

Antes de irmos muito mais longe, vamos ver como redefinir seu banco de dados após cada um dos seus testes, para que os dados de um teste anterior não interfiram nos testes subsequentes. A trait `Illuminate\Foundation\Testing\RefreshDatabase` incluída no Laravel cuidará disso para você. Basta usar a trait na sua classe de teste:

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->use(RefreshDatabase::class);

test('basic example', function () {
    $response = $this->get('/');

    // ...
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    use RefreshDatabase;

    /**
     * A basic functional test example.
     */
    public function test_basic_example(): void
    {
        $response = $this->get('/');

        // ...
    }
}
```

A trait `Illuminate\Foundation\Testing\RefreshDatabase` não migra seu banco de dados se o seu esquema estiver atualizado. Em vez disso, ela executará o teste apenas dentro de uma transação de banco de dados. Portanto, quaisquer registros adicionados ao banco de dados por casos de teste que não usem essa trait ainda poderão existir no banco de dados.

Se você quiser redefinir completamente o banco de dados, poderá usar as traits `Illuminate\Foundation\Testing\DatabaseMigrations` ou `Illuminate\Foundation\Testing\DatabaseTruncation` em seu lugar. No entanto, ambas as opções são significativamente mais lentas que a trait `RefreshDatabase`.

<a name="model-factories"></a>
## Factories de Modelos

Ao testar, talvez você precise inserir alguns registros no seu banco de dados antes de executar o teste. Em vez de especificar manualmente o valor de cada coluna ao criar esses dados de teste, o Laravel permite definir um conjunto de atributos padrão para cada um dos seus [models do Eloquent](/docs/{{version}}/eloquent) usando [factories de modelos](/docs/{{version}}/eloquent-factories).

Para saber mais sobre como criar e usar factories de modelos para criar models, consulte a [documentação completa de factories de modelos](/docs/{{version}}/eloquent-factories). Depois de definir uma factory de modelo, você pode usar a factory dentro do seu teste para criar models:

```php tab=Pest
use App\Models\User;

test('models can be instantiated', function () {
    $user = User::factory()->create();

    // ...
});
```

```php tab=PHPUnit
use App\Models\User;

public function test_models_can_be_instantiated(): void
{
    $user = User::factory()->create();

    // ...
}
```

<a name="running-seeders"></a>
## Executando Seeders

Se você quiser usar [seeders de banco de dados](/docs/{{version}}/seeding) para popular seu banco de dados durante um teste de recurso, poderá invocar o método `seed`. Por padrão, o método `seed` executará o `DatabaseSeeder`, que deverá executar todos os seus outros seeders. Como alternativa, você pode passar um nome de classe de seeder específico para o método `seed`:

```php tab=Pest
<?php

use Database\Seeders\OrderStatusSeeder;
use Database\Seeders\TransactionStatusSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->use(RefreshDatabase::class);

test('orders can be created', function () {
    // Run the DatabaseSeeder...
    $this->seed();

    // Run a specific seeder...
    $this->seed(OrderStatusSeeder::class);

    // ...

    // Run an array of specific seeders...
    $this->seed([
        OrderStatusSeeder::class,
        TransactionStatusSeeder::class,
        // ...
    ]);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Database\Seeders\OrderStatusSeeder;
use Database\Seeders\TransactionStatusSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    use RefreshDatabase;

    /**
     * Teste a criação de um novo pedido
     */
    public function test_orders_can_be_created(): void
    {
        // Execute o DatabaseSeeder
        $this->seed();

        // Run a specific seeder...
        $this->seed(OrderStatusSeeder::class);

        // ...

        // Run an array of specific seeders...
        $this->seed([
            OrderStatusSeeder::class,
            TransactionStatusSeeder::class,
            // ...
        ]);
    }
}
```

Como alternativa, você pode instruir o Laravel a popular automaticamente o banco de dados antes de cada teste que use a trait `RefreshDatabase`. Você pode fazer isso adicionando o atributo `Seed` à sua classe de teste base:

```php
<?php

namespace Tests;

use Illuminate\Foundation\Testing\Attributes\Seed;
use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

#[Seed]
abstract class TestCase extends BaseTestCase
{
}
```

Quando o atributo `Seed` estiver presente, o teste executará a classe `Database\Seeders\DatabaseSeeder` antes de cada teste que use a trait `RefreshDatabase`. No entanto, você pode especificar um seeder específico que deve ser executado usando o atributo `Seeder` na sua classe de teste:

```php
<?php

namespace Tests\Feature;

use Database\Seeders\OrderStatusSeeder;
use Illuminate\Foundation\Testing\Attributes\Seeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

#[Seeder(OrderStatusSeeder::class)]
class OrderTest extends TestCase
{
    use RefreshDatabase;

    // ...
}
```

<a name="available-assertions"></a>
## Asserções Disponíveis

O Laravel oferece várias asserções de banco de dados para seus testes de recurso do [Pest](https://pestphp.com) ou do [PHPUnit](https://phpunit.de). Discutiremos cada uma dessas asserções abaixo.

<a name="assert-database-count"></a>
#### assertDatabaseCount

Afirme que uma tabela no banco de dados contém o número informado de registros:

```php
$this->assertDatabaseCount('users', 5);
```

Você também pode passar um array de tabelas e suas contagens esperadas de registros para afirmar as contagens de várias tabelas ao mesmo tempo. Nomes de classes de model podem ser usados no lugar de nomes de tabelas:

```php
$this->assertDatabaseCount([
    'users' => 5,
    Post::class => 10,
]);
```

<a name="assert-database-empty"></a>
#### assertDatabaseEmpty

Afirme que uma tabela no banco de dados não contém nenhum registro:

```php
$this->assertDatabaseEmpty('users');
```

<a name="assert-database-has"></a>
#### assertDatabaseHas

Afirme que uma tabela no banco de dados contém registros que correspondem às restrições de consulta de chave / valor informadas:

```php
$this->assertDatabaseHas('users', [
    'email' => 'sally@example.com',
]);
```

<a name="assert-database-missing"></a>
#### assertDatabaseMissing

Afirme que uma tabela no banco de dados não contém registros que correspondem às restrições de consulta de chave / valor informadas:

```php
$this->assertDatabaseMissing('users', [
    'email' => 'sally@example.com',
]);
```

<a name="assert-deleted"></a>
#### assertSoftDeleted

O método `assertSoftDeleted` pode ser usado para afirmar que um determinado model do Eloquent foi "excluído temporariamente":

```php
$this->assertSoftDeleted($user);
```

<a name="assert-not-deleted"></a>
#### assertNotSoftDeleted

O método `assertNotSoftDeleted` pode ser usado para afirmar que um determinado model do Eloquent não foi "excluído temporariamente":

```php
$this->assertNotSoftDeleted($user);
```

<a name="assert-model-exists"></a>
#### assertModelExists

Afirme que um determinado model ou coleção de models existe no banco de dados:

```php
use App\Models\User;

$user = User::factory()->create();

$this->assertModelExists($user);
```

<a name="assert-model-missing"></a>
#### assertModelMissing

Afirme que um determinado model ou coleção de models não existe no banco de dados:

```php
use App\Models\User;

$user = User::factory()->create();

$user->delete();

$this->assertModelMissing($user);
```

<a name="expects-database-query-count"></a>
#### expectsDatabaseQueryCount

O método `expectsDatabaseQueryCount` pode ser invocado no início do seu teste para especificar o número total de consultas ao banco de dados que você espera que sejam executadas durante o teste. Se o número real de consultas executadas não corresponder exatamente a essa expectativa, o teste falhará:

```php
$this->expectsDatabaseQueryCount(5);

// Test...
```
