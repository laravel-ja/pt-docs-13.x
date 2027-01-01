# Testes: Começando

- [Introdução](#introduction)
- [Ambiente](#environment)
- [Criando Testes](#creating-tests)
- [Executando Testes](#running-tests)
    - [Executando Testes em Paralelo](#running-tests-in-parallel)
    - [Relatando a Cobertura dos Testes](#reporting-test-coverage)
- [Profiling de Testes](#profiling-tests)
- [Cache de Configuração](#configuration-caching)
- [Cache da Descoberta de Eventos](#event-discovery-caching)

<a name="introduction"></a>
## Introdução

O Laravel foi criado pensando nos testes. Na verdade, o suporte para testes com [Pest](https://pestphp.com) e [PHPUnit](https://phpunit.de) já vem incluído de fábrica e um arquivo `phpunit.xml` já está configurado para a sua aplicação. O framework também inclui métodos auxiliares convenientes que permitem testar suas aplicações de forma expressiva.

Por padrão, o diretório `tests` da sua aplicação contém dois diretórios: `Feature` e `Unit`. Testes unitários são testes focados em uma parte muito pequena e isolada do seu código. Na verdade, a maioria dos testes unitários provavelmente se concentra em um único método. Os testes dentro do diretório "Unit" não inicializam a sua aplicação Laravel e, portanto, não conseguem acessar o banco de dados da aplicação nem outros serviços do framework.

Testes de recurso podem testar uma parte maior do seu código, incluindo como vários objetos interagem entre si ou até mesmo uma requisição HTTP completa para um endpoint JSON. **Geralmente, a maioria dos seus testes deve ser testes de recurso. Esses tipos de teste oferecem a maior confiança de que o seu sistema como um todo está funcionando como esperado.**

Um arquivo `ExampleTest.php` é fornecido tanto no diretório de testes `Feature` quanto no `Unit`. Após instalar uma nova aplicação Laravel, execute os comandos `vendor/bin/pest`, `vendor/bin/phpunit` ou `php artisan test` para executar seus testes.

<a name="environment"></a>
## Ambiente

Ao executar testes, o Laravel define automaticamente o [ambiente de configuração](/docs/{{version}}/configuration#environment-configuration) como `testing` por causa das variáveis de ambiente definidas no arquivo `phpunit.xml`. O Laravel também configura automaticamente a sessão e o cache para o driver `array`, para que nenhum dado de sessão ou cache seja persistido durante os testes.

Você pode definir livremente outros valores de configuração do ambiente de testes conforme necessário. As variáveis de ambiente de `testing` podem ser configuradas no arquivo `phpunit.xml` da sua aplicação, mas certifique-se de limpar o cache de configuração usando o comando Artisan `config:clear` antes de executar seus testes!

<a name="the-env-testing-environment-file"></a>
#### O Arquivo de Ambiente `.env.testing`

Além disso, você pode criar um arquivo `.env.testing` na raiz do seu projeto. Este arquivo será usado em vez do arquivo `.env` ao executar testes do Pest e do PHPUnit ou ao executar comandos Artisan com a opção `--env=testing`.

<a name="creating-tests"></a>
## Criando Testes

Para criar um novo caso de teste, use o comando Artisan `make:test`. Por padrão, os testes serão colocados no diretório `tests/Feature`:

```shell
php artisan make:test UserTest
```

Se você quiser criar um teste dentro do diretório `tests/Unit`, pode usar a opção `--unit` ao executar o comando `make:test`:

```shell
php artisan make:test UserTest --unit
```

Se você tiver uma classe de teste que depende principalmente dos recursos de teste do Laravel, mas um método de teste específico não precisar do framework inicializado, poderá aplicar o atributo `#[UnitTest]` a esse método para pular a inicialização da aplicação apenas para esse teste.

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\Attributes\UnitTest;
use Tests\TestCase;

class LocationServiceTest extends TestCase
{
    public function test_get_coordinates_resolves_address(): void
    {
        // This test uses Laravel's testing features...
    }

    #[UnitTest]
    public function test_get_state_returns_state_from_abbreviation(): void
    {
        // Este teste é executado sem inicializar a aplicação
    }
}
```

> [!NOTE]
> Os stubs de teste podem ser personalizados usando a [publicação de stubs](/docs/{{version}}/artisan#stub-customization).

Depois que o teste for gerado, você pode definir o teste como faria normalmente usando o Pest ou o PHPUnit. Para executar seus testes, execute o comando `vendor/bin/pest`, `vendor/bin/phpunit` ou `php artisan test` no seu terminal:

```php tab=Pest
<?php

test('basic', function () {
    expect(true)->toBeTrue();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Unit;

use PHPUnit\Framework\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_basic_test(): void
    {
        $this->assertTrue(true);
    }
}
```

> [!WARNING]
> Se você definir seus próprios métodos `setUp` / `tearDown` dentro de uma classe de teste, certifique-se de chamar os respectivos métodos `parent::setUp()` / `parent::tearDown()` na classe pai. Normalmente, você deve invocar `parent::setUp()` no início do seu próprio método `setUp` e `parent::tearDown()` no final do seu método `tearDown`.

<a name="running-tests"></a>
## Executando Testes

Como mencionado anteriormente, depois de escrever seus testes, você pode executá-los usando `pest` ou `phpunit`:

```shell tab=Pest
./vendor/bin/pest
```

```shell tab=PHPUnit
./vendor/bin/phpunit
```

Além dos comandos `pest` ou `phpunit`, você também pode usar o comando Artisan `test` para executar seus testes. O executor de testes do Artisan fornece relatórios detalhados dos testes para facilitar o desenvolvimento e a depuração:

```shell
php artisan test
```

Quaisquer argumentos que possam ser passados para os comandos `pest` ou `phpunit` também podem ser passados para o comando Artisan `test`:

```shell
php artisan test --testsuite=Feature --stop-on-failure
```

<a name="running-tests-in-parallel"></a>
### Executando Testes em Paralelo

Por padrão, o Laravel e o Pest / PHPUnit executam seus testes sequencialmente em um único processo. No entanto, você pode reduzir muito o tempo necessário para executar seus testes executando-os simultaneamente em vários processos. Para começar, você deve instalar o pacote Composer `brianium/paratest` como uma dependência "dev". Em seguida, inclua a opção `--parallel` ao executar o comando Artisan `test`:

```shell
composer require brianium/paratest --dev

php artisan test --parallel
```

Por padrão, o Laravel criará tantos processos quantos forem os núcleos de CPU disponíveis na sua máquina. No entanto, você pode ajustar o número de processos usando a opção `--processes`:

```shell
php artisan test --parallel --processes=4
```

> [!WARNING]
> Quando executar testes em paralelo, algumas opções do Pest / PHPUnit (como `--do-not-cache-result`) podem não estar disponíveis.

<a name="parallel-testing-and-databases"></a>
#### Testes em Paralelo e Bancos de Dados

Desde que você tenha configurado uma conexão primária com o banco de dados, o Laravel trata automaticamente da criação e da migração de um banco de dados de teste para cada processo paralelo que estiver executando seus testes. Os bancos de dados de teste receberão um sufixo com um token de processo que é único por processo. Por exemplo, se você tiver dois processos de teste em paralelo, o Laravel criará e usará os bancos de dados de teste `your_db_test_1` e `your_db_test_2`.

Por padrão, os bancos de dados de teste persistem entre chamadas ao comando Artisan `test`, para que possam ser usados novamente nas invocações subsequentes do `test`. No entanto, você pode recriá-los usando a opção `--recreate-databases`:

```shell
php artisan test --parallel --recreate-databases
```

<a name="parallel-testing-hooks"></a>
#### Hooks de Testes em Paralelo

Ocasionalmente, pode ser necessário preparar determinados recursos usados pelos testes da sua aplicação para que eles possam ser usados com segurança por vários processos de teste.

Usando a facade `ParallelTesting`, você pode especificar código a ser executado no `setUp` e no `tearDown` de um processo ou caso de teste. As closures fornecidas recebem as variáveis `$token` e `$testCase`, que contêm o token do processo e o caso de teste atual, respectivamente:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\ParallelTesting;
use Illuminate\Support\ServiceProvider;
use PHPUnit\Framework\TestCase;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        ParallelTesting::setUpProcess(function (int $token) {
            // ...
        });

        ParallelTesting::setUpTestCase(function (int $token, TestCase $testCase) {
            // ...
        });

        // Executado quando um banco de dados de teste é criado
        ParallelTesting::setUpTestDatabase(function (string $database, int $token) {
            Artisan::call('db:seed');
        });

        ParallelTesting::tearDownTestCase(function (int $token, TestCase $testCase) {
            // ...
        });

        ParallelTesting::tearDownProcess(function (int $token) {
            // ...
        });
    }
}
```

<a name="accessing-the-parallel-testing-token"></a>
#### Acessando o Token de Teste em Paralelo

Se você quiser acessar o "token" do processo paralelo atual de qualquer outro local no código de teste da sua aplicação, pode usar o método `token`. Esse token é um identificador de string único para um processo de teste individual e pode ser usado para segmentar recursos entre processos de teste em paralelo. Por exemplo, o Laravel acrescenta automaticamente esse token ao final dos bancos de dados de teste criados por cada processo de teste em paralelo:

    $token = ParallelTesting::token();

<a name="reporting-test-coverage"></a>
### Relatando a Cobertura dos Testes

> [!WARNING]
> Esta funcionalidade requer [Xdebug](https://xdebug.org) ou [PCOV](https://pecl.php.net/package/pcov).

Ao executar os testes da sua aplicação, você pode querer determinar se seus casos de teste realmente estão cobrindo o código da aplicação e quanto do código da aplicação é usado ao executar seus testes. Para isso, você pode fornecer a opção `--coverage` ao invocar o comando `test`:

```shell
php artisan test --coverage
```

<a name="enforcing-a-minimum-coverage-threshold"></a>
#### Aplicando um Limite Mínimo de Cobertura

Você pode usar a opção `--min` para definir um limite mínimo de cobertura de testes para a sua aplicação. O conjunto de testes falhará se esse limite não for atingido:

```shell
php artisan test --coverage --min=80.3
```

<a name="profiling-tests"></a>
### Profiling de Testes

O executor de testes do Artisan também inclui um mecanismo conveniente para listar os testes mais lentos da sua aplicação. Invoque o comando `test` com a opção `--profile` para ver uma lista dos seus dez testes mais lentos, permitindo investigar facilmente quais testes podem ser melhorados para acelerar seu conjunto de testes:

```shell
php artisan test --profile
```

<a name="configuration-caching"></a>
## Cache de Configuração

Ao executar testes, o Laravel inicializa a aplicação para cada método de teste individual. Sem um arquivo de configuração em cache, cada arquivo de configuração da sua aplicação precisa ser carregado no início de um teste. Para construir a configuração uma vez e reutilizá-la em todos os testes em uma única execução, você pode usar a trait `Illuminate\Foundation\Testing\WithCachedConfig`:

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\WithCachedConfig;

pest()->use(WithCachedConfig::class);

// ...
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\WithCachedConfig;
use Tests\TestCase;

class ConfigTest extends TestCase
{
    use WithCachedConfig;

    // ...
}
```

<a name="event-discovery-caching"></a>
## Cache da Descoberta de Eventos

Para evitar percorrer os caminhos de [descoberta de eventos](/docs/{{version}}/events#event-discovery) da sua aplicação cada vez que o Laravel inicializa a aplicação para um teste, você pode usar a trait `Illuminate\Foundation\Testing\WithCachedEvents`. Os testes que usam essa trait reutilizam os listeners descobertos na memória dentro do mesmo processo de teste:

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\WithCachedEvents;

pest()->use(WithCachedEvents::class);

// ...
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\WithCachedEvents;
use Tests\TestCase;

class EventTest extends TestCase
{
    use WithCachedEvents;

    // ...
}
```

Se seus testes dependem de diferentes [listeners descobertos dinamicamente](/docs/{{version}}/events#dynamic-event-discovery), não use a trait nesses testes para que o Laravel descubra seus listeners novamente.
