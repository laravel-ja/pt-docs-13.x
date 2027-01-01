# Testes de Console

- [Introdução](#introduction)
- [Expectativas de Sucesso / Falha](#success-failure-expectations)
- [Expectativas de Entrada / Saída](#input-output-expectations)
- [Eventos do Console](#console-events)

<a name="introduction"></a>
## Introdução

Além de simplificar o teste de HTTP, o Laravel fornece uma API simples para testar os [comandos de console personalizados](/docs/{{version}}/artisan) da sua aplicação.

<a name="success-failure-expectations"></a>
## Expectativas de Sucesso / Falha

Para começar, vamos explorar como fazer asserções sobre o código de saída de um comando Artisan. Para isso, usaremos o método `artisan` para invocar um comando Artisan a partir do seu teste. Em seguida, usaremos o método `assertExitCode` para afirmar que o comando foi concluído com um determinado código de saída:

```php tab=Pest
test('console command', function () {
    $this->artisan('inspire')->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Test a console command.
 */
public function test_console_command(): void
{
    $this->artisan('inspire')->assertExitCode(0);
}
```

Você pode usar o método `assertNotExitCode` para afirmar que o comando não encerrou com um determinado código de saída:

```php
$this->artisan('inspire')->assertNotExitCode(1);
```

É claro que todos os comandos de terminal normalmente encerram com um código de status `0` quando são bem-sucedidos e com um código de saída diferente de zero quando não são bem-sucedidos. Portanto, por conveniência, você pode usar as asserções `assertSuccessful` e `assertFailed` para afirmar se um determinado comando encerrou com um código de saída de sucesso ou não:

```php
$this->artisan('inspire')->assertSuccessful();

$this->artisan('inspire')->assertFailed();
```

<a name="input-output-expectations"></a>
## Expectativas de Entrada / Saída

O Laravel permite que você "simule" facilmente a entrada do usuário para seus comandos de console usando o método `expectsQuestion`. Além disso, você pode especificar o código de saída e o texto que você espera que o comando de console exiba usando os métodos `assertExitCode` e `expectsOutput`. Por exemplo, considere o seguinte comando de console:

```php
Artisan::command('question', function () {
    $name = $this->ask('What is your name?');

    $language = $this->choice('Which language do you prefer?', [
        'PHP',
        'Ruby',
        'Python',
    ]);

    $this->line('Your name is '.$name.' and you prefer '.$language.'.');
});
```

Você pode testar esse comando com o seguinte teste:

```php tab=Pest
test('console command', function () {
    $this->artisan('question')
        ->expectsQuestion('What is your name?', 'Taylor Otwell')
        ->expectsQuestion('Which language do you prefer?', 'PHP')
        ->expectsOutput('Your name is Taylor Otwell and you prefer PHP.')
        ->doesntExpectOutput('Your name is Taylor Otwell and you prefer Ruby.')
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Teste um comando de console
 */
public function test_console_command(): void
{
    $this->artisan('question')
        ->expectsQuestion('What is your name?', 'Taylor Otwell')
        ->expectsQuestion('Which language do you prefer?', 'PHP')
        ->expectsOutput('Your name is Taylor Otwell and you prefer PHP.')
        ->doesntExpectOutput('Your name is Taylor Otwell and you prefer Ruby.')
        ->assertExitCode(0);
}
```

Se você estiver usando as funções `search` ou `multisearch` fornecidas pelo [Laravel Prompts](/docs/{{version}}/prompts), poderá usar a asserção `expectsSearch` para simular a entrada, os resultados da busca e a seleção do usuário:

```php tab=Pest
test('console command', function () {
    $this->artisan('example')
        ->expectsSearch('What is your name?', search: 'Tay', answers: [
            'Taylor Otwell',
            'Taylor Swift',
            'Darian Taylor'
        ], answer: 'Taylor Otwell')
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Teste um comando de console
 */
public function test_console_command(): void
{
    $this->artisan('example')
        ->expectsSearch('What is your name?', search: 'Tay', answers: [
            'Taylor Otwell',
            'Taylor Swift',
            'Darian Taylor'
        ], answer: 'Taylor Otwell')
        ->assertExitCode(0);
}
```

Você também pode afirmar que um comando de console não gera nenhuma saída usando o método `doesntExpectOutput`:

```php tab=Pest
test('console command', function () {
    $this->artisan('example')
        ->doesntExpectOutput()
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Teste um comando de console
 */
public function test_console_command(): void
{
    $this->artisan('example')
        ->doesntExpectOutput()
        ->assertExitCode(0);
}
```

Os métodos `expectsOutputToContain` e `doesntExpectOutputToContain` podem ser usados para fazer asserções sobre uma parte da saída:

```php tab=Pest
test('console command', function () {
    $this->artisan('example')
        ->expectsOutputToContain('Taylor')
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Teste um comando de console
 */
public function test_console_command(): void
{
    $this->artisan('example')
        ->expectsOutputToContain('Taylor')
        ->assertExitCode(0);
}
```

<a name="confirmation-expectations"></a>
#### Expectativas de Confirmação

Ao escrever um comando que espera confirmação na forma de uma resposta "sim" ou "não", você pode usar o método `expectsConfirmation`:

```php
$this->artisan('module:import')
    ->expectsConfirmation('Do you really wish to run this command?', 'no')
    ->assertExitCode(1);
```

<a name="table-expectations"></a>
#### Expectativas de Tabela

Se o seu comando exibir uma tabela de informações usando o método `table` do Artisan, pode ser trabalhoso escrever expectativas de saída para a tabela inteira. Em vez disso, você pode usar o método `expectsTable`. Esse método aceita os cabeçalhos da tabela como seu primeiro argumento e os dados da tabela como seu segundo argumento:

```php
$this->artisan('users:all')
    ->expectsTable([
        'ID',
        'Email',
    ], [
        [1, 'taylor@example.com'],
        [2, 'abigail@example.com'],
    ]);
```

<a name="console-events"></a>
## Eventos do Console

Por padrão, os eventos `Illuminate\Console\Events\CommandStarting` e `Illuminate\Console\Events\CommandFinished` não são despachados enquanto os testes da sua aplicação são executados. Entretanto, você pode habilitar esses eventos para uma determinada classe de teste adicionando a trait `Illuminate\Foundation\Testing\WithConsoleEvents` à classe:

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\WithConsoleEvents;

pest()->use(WithConsoleEvents::class);

// ...
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\WithConsoleEvents;
use Tests\TestCase;

class ConsoleEventTest extends TestCase
{
    use WithConsoleEvents;

    // ...
}
```
