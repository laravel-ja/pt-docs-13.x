# Console do Artisan

- [Introdução](#introduction)
    - [Tinker (REPL)](#tinker)
- [Escrevendo Comandos](#writing-commands)
    - [Gerando Comandos](#generating-commands)
    - [Estrutura do Comando](#command-structure)
    - [Comandos Closure](#closure-commands)
    - [Comandos Isoláveis](#isolatable-commands)
- [Definindo as Expectativas de Entrada](#defining-input-expectations)
    - [Argumentos](#arguments)
    - [Opções](#options)
    - [Arrays de Entrada](#input-arrays)
    - [Descrições da Entrada](#input-descriptions)
    - [Solicitando Entrada Ausente](#prompting-for-missing-input)
- [E/S do Comando](#command-io)
    - [Obtendo a Entrada](#retrieving-input)
    - [Solicitando Entrada](#prompting-for-input)
    - [Escrevendo a Saída](#writing-output)
- [Registrando Comandos](#registering-commands)
- [Executando Comandos Programaticamente](#programmatically-executing-commands)
    - [Chamando Comandos de Outros Comandos](#calling-commands-from-other-commands)
- [Tratamento de Sinais](#signal-handling)
- [O Comando Dev](#the-dev-command)
    - [Personalizando os Processos Dev](#customizing-dev-processes)
    - [Filtrando os Processos Dev](#filtering-dev-processes)
- [Personalização de Stubs](#stub-customization)
- [Eventos](#events)

<a name="introduction"></a>
## Introdução

O Artisan é a interface de linha de comando incluída no Laravel. O Artisan fica na raiz da sua aplicação como o script `artisan` e fornece vários comandos úteis que você pode usar enquanto desenvolve sua aplicação. Para ver uma lista de todos os comandos do Artisan disponíveis, você pode usar o comando `list`:

```shell
php artisan list
```

Cada comando também inclui uma tela de "ajuda" que exibe e descreve os argumentos e opções disponíveis do comando. Para ver uma tela de ajuda, preceda o nome do comando com `help`:

```shell
php artisan help migrate
```

<a name="laravel-sail"></a>
#### Laravel Sail

Se você estiver usando [Laravel Sail](/docs/{{version}}/sail) como seu ambiente de desenvolvimento local, lembre-se de usar a linha de comando `sail` para invocar os comandos do Artisan. O Sail executará seus comandos do Artisan dentro dos contêineres Docker da sua aplicação:

```shell
./vendor/bin/sail artisan list
```

<a name="tinker"></a>
### Tinker (REPL)

[Laravel Tinker](https://github.com/laravel/tinker) é um REPL poderoso para o framework Laravel, alimentado pelo pacote [PsySH](https://github.com/bobthecow/psysh).

<a name="installation"></a>
#### Instalação

Todas as aplicações Laravel incluem o Tinker por padrão. No entanto, você pode instalar o Tinker usando o Composer se você o tiver removido anteriormente da sua aplicação:

```shell
composer require laravel/tinker
```

> [!NOTE]
> Procurando recarregamento a quente (hot reloading), edição de código com várias linhas e preenchimento automático ao interagir com sua aplicação Laravel? Confira o [Tinkerwell](https://tinkerwell.app)!

<a name="usage"></a>
#### Uso

O Tinker permite que você interaja com toda a sua aplicação Laravel na linha de comando, incluindo seus models Eloquent, jobs, eventos e muito mais. Para entrar no ambiente do Tinker, execute o comando Artisan `tinker`:

```shell
php artisan tinker
```

Você pode publicar o arquivo de configuração do Tinker usando o comando `vendor:publish`:

```shell
php artisan vendor:publish --provider="Laravel\Tinker\TinkerServiceProvider"
```

> [!WARNING]
> A função auxiliar `dispatch` e o método `dispatch` da classe `Dispatchable` dependem da coleta de lixo (garbage collection) para colocar o job na fila. Portanto, ao usar o Tinker, você deve usar `Bus::dispatch` ou `Queue::push` para despachar jobs.

<a name="command-allow-list"></a>
#### Lista de Comandos Permitidos

O Tinker utiliza uma lista de "permissão" (allow) para determinar quais comandos do Artisan podem ser executados dentro do seu shell. Por padrão, você pode executar os comandos `clear-compiled`, `down`, `env`, `inspire`, `migrate`, `migrate:install`, `up` e `optimize`. Se você quiser permitir mais comandos, pode adicioná-los ao array `commands` no seu arquivo de configuração `tinker.php`:

```php
'commands' => [
    // App\Console\Commands\ExampleCommand::class,
],
```

<a name="classes-that-should-not-be-aliased"></a>
#### Classes que Não Devem Receber Alias

Normalmente, o Tinker cria alias automaticamente para as classes conforme você interage com elas no Tinker. No entanto, você pode não querer criar alias para algumas classes. Isso pode ser feito listando as classes no array `dont_alias` do seu arquivo de configuração `tinker.php`:

```php
'dont_alias' => [
    App\Models\User::class,
],
```

<a name="writing-commands"></a>
## Escrevendo Comandos

Além dos comandos fornecidos pelo Artisan, você pode criar seus próprios comandos personalizados. Os comandos normalmente ficam no diretório `app/Console/Commands`; no entanto, você pode escolher seu próprio local de armazenamento, desde que instrua o Laravel a [procurar comandos do Artisan em outros diretórios](#registering-commands).

<a name="generating-commands"></a>
### Gerando Comandos

Para criar um novo comando, você pode usar o comando Artisan `make:command`. Esse comando criará uma nova classe de comando no diretório `app/Console/Commands`. Não se preocupe se esse diretório não existir na sua aplicação — ele será criado na primeira vez que você executar o comando Artisan `make:command`:

```shell
php artisan make:command SendEmails
```

<a name="command-structure"></a>
### Estrutura do Comando

Depois de gerar seu comando, você deve definir a assinatura e a descrição do comando usando os atributos `Signature` e `Description`. O atributo `Signature` também permite definir [as expectativas de entrada do seu comando](#defining-input-expectations). O método `handle` será chamado quando seu comando for executado. Você pode colocar a lógica do seu comando nesse método.

Vejamos um exemplo de comando. Note que podemos solicitar qualquer dependência de que precisemos por meio do método `handle` do comando. O [service container](/docs/{{version}}/container) do Laravel injetará automaticamente todas as dependências declaradas com type-hint na assinatura desse método:

```php
<?php

namespace App\Console\Commands;

use App\Models\User;
use App\Support\DripEmailer;
use Illuminate\Console\Attributes\Description;
use Illuminate\Console\Attributes\Signature;
use Illuminate\Console\Command;

#[Signature('mail:send {user}')]
#[Description('Send a marketing email to a user')]
class SendEmails extends Command
{
    /**
     * Execute the console command.
     */
    public function handle(DripEmailer $drip): void
    {
        $drip->send(User::find($this->argument('user')));
    }
}
```

> [!NOTE]
> Para maior reutilização de código, é uma boa prática manter seus comandos de console leves e deixar que eles deleguem aos serviços da aplicação a realização de suas tarefas. No exemplo acima, note que injetamos uma classe de serviço para fazer o "trabalho pesado" de enviar os e-mails.

<a name="exit-codes"></a>
#### Códigos de Saída

Se nada for retornado do método `handle` e o comando for executado com sucesso, o comando terminará com o código de saída `0`, indicando sucesso. No entanto, o método `handle` também pode retornar opcionalmente um inteiro para especificar manualmente o código de saída do comando:

```php
$this->error('Something went wrong.');

return 1;
```

Se você quiser fazer o comando falhar a partir de qualquer método dentro dele, você pode utilizar o método `fail`. O método `fail` encerrará imediatamente a execução do comando e retornará um código de saída de `1`:

```php
$this->fail('Something went wrong.');
```

<a name="closure-commands"></a>
### Comandos Closure

Comandos baseados em closure fornecem uma alternativa à definição de comandos de console como classes. Da mesma forma que closures de rota são uma alternativa aos controladores, pense nas closures de comando como uma alternativa às classes de comando.

Mesmo que o arquivo `routes/console.php` não defina rotas HTTP, ele define pontos de entrada (rotas) baseados em console na sua aplicação. Dentro desse arquivo, você pode definir todos os seus comandos de console baseados em closure usando o método `Artisan::command`. O método `command` aceita dois argumentos: a [assinatura do comando](#defining-input-expectations) e uma closure que recebe os argumentos e opções do comando:

```php
Artisan::command('mail:send {user}', function (string $user) {
    $this->info("Sending email to: {$user}!");
});
```

A closure é vinculada à instância subjacente do comando, então você tem acesso total a todos os métodos auxiliares aos quais normalmente teria acesso em uma classe de comando completa.

<a name="type-hinting-dependencies"></a>
#### Type-Hinting de Dependências

Além de receber os argumentos e opções do seu comando, as closures de comando também podem declarar o type-hint de dependências adicionais que você queira resolver a partir do [service container](/docs/{{version}}/container):

```php
use App\Models\User;
use App\Support\DripEmailer;
use Illuminate\Support\Facades\Artisan;

Artisan::command('mail:send {user}', function (DripEmailer $drip, string $user) {
    $drip->send(User::find($user));
});
```

<a name="closure-command-descriptions"></a>
#### Descrições de Comandos Closure

Ao definir um comando baseado em closure, você pode usar o método `purpose` para adicionar uma descrição ao comando. Essa descrição será exibida quando você executar os comandos `php artisan list` ou `php artisan help`:

```php
Artisan::command('mail:send {user}', function (string $user) {
    // ...
})->purpose('Send a marketing email to a user');
```

<a name="isolatable-commands"></a>
### Comandos Isoláveis

> [!WARNING]
> Para utilizar esse recurso, sua aplicação deve estar usando o driver de cache `memcached`, `redis`, `dynamodb`, `database`, `file` ou `array` como driver de cache padrão da aplicação. Além disso, todos os servidores devem estar se comunicando com o mesmo servidor de cache central.

Às vezes, você pode querer garantir que apenas uma instância de um comando seja executada por vez. Para isso, você pode implementar a interface `Illuminate\Contracts\Console\Isolatable` na sua classe de comando:

```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Contracts\Console\Isolatable;

class SendEmails extends Command implements Isolatable
{
    // ...
}
```

Quando você marca um comando como `Isolatable`, o Laravel disponibiliza automaticamente a opção `--isolated` para o comando, sem que você precise defini-la explicitamente nas opções do comando. Quando o comando é invocado com essa opção, o Laravel garantirá que nenhuma outra instância dele já esteja em execução. O Laravel faz isso tentando adquirir um bloqueio atômico usando o driver de cache padrão da sua aplicação. Se outras instâncias do comando estiverem em execução, o comando não será executado; no entanto, o comando ainda terminará com um código de status bem-sucedido:

```shell
php artisan mail:send 1 --isolated
```

Se você quiser especificar o código de status de saída que o comando deve retornar caso não consiga ser executado, você pode fornecer o código de status desejado por meio da opção `isolated`:

```shell
php artisan mail:send 1 --isolated=12
```

<a name="lock-id"></a>
#### ID do Bloqueio

Por padrão, o Laravel usará o nome do comando para gerar a chave de string usada para adquirir o bloqueio atômico no cache da sua aplicação. No entanto, você pode personalizar essa chave definindo um método `isolatableId` na sua classe de comando do Artisan, permitindo integrar os argumentos ou opções do comando à chave:

```php
/**
 * Get the isolatable ID for the command.
 */
public function isolatableId(): string
{
    return $this->argument('user');
}
```

<a name="lock-expiration-time"></a>
#### Tempo de Expiração do Bloqueio

Por padrão, os bloqueios de isolamento expiram após o término do comando. Ou, se o comando for interrompido e não conseguir terminar, o bloqueio expirará após uma hora. No entanto, você pode ajustar o tempo de expiração do bloqueio definindo um método `isolationLockExpiresAt` no seu comando:

```php
use DateTimeInterface;
use DateInterval;

/**
 * Determine when an isolation lock expires for the command.
 */
public function isolationLockExpiresAt(): DateTimeInterface|DateInterval
{
    return now()->plus(minutes: 5);
}
```

<a name="defining-input-expectations"></a>
## Definindo as Expectativas de Entrada

Ao escrever comandos de console, é comum coletar a entrada do usuário por meio de argumentos ou opções. O Laravel torna muito conveniente definir a entrada que você espera do usuário usando a propriedade `signature` nos seus comandos. A propriedade `signature` permite definir o nome, os argumentos e as opções do comando em uma única sintaxe expressiva, semelhante à de rotas.

<a name="arguments"></a>
### Argumentos

Todos os argumentos e opções fornecidos pelo usuário ficam entre chaves. No exemplo a seguir, o comando define um argumento obrigatório: `user`:

```php
/**
 * The name and signature of the console command.
 *
 * @var string
 */
protected $signature = 'mail:send {user}';
```

Você também pode tornar os argumentos opcionais ou definir valores padrão para os argumentos:

```php
// Optional argument...
'mail:send {user?}'

// Optional argument with default value...
'mail:send {user=foo}'
```

<a name="options"></a>
### Opções

As opções, assim como os argumentos, são outra forma de entrada do usuário. As opções são prefixadas por dois hífens (`--`) quando fornecidas pela linha de comando. Existem dois tipos de opções: as que recebem um valor e as que não recebem. As opções que não recebem um valor servem como uma "chave" booleana. Vejamos um exemplo desse tipo de opção:

```php
/**
 * The name and signature of the console command.
 *
 * @var string
 */
protected $signature = 'mail:send {user} {--queue}';
```

Neste exemplo, a chave `--queue` pode ser especificada ao chamar o comando do Artisan. Se a chave `--queue` for passada, o valor da opção será `true`. Caso contrário, o valor será `false`:

```shell
php artisan mail:send 1 --queue
```

<a name="options-with-values"></a>
#### Opções com Valores

Em seguida, vejamos uma opção que espera um valor. Se o usuário precisar especificar um valor para uma opção, você deve acrescentar um sinal de `=` ao final do nome da opção:

```php
/**
 * The name and signature of the console command.
 *
 * @var string
 */
protected $signature = 'mail:send {user} {--queue=}';
```

Neste exemplo, o usuário pode passar um valor para a opção assim. Se a opção não for especificada ao invocar o comando, seu valor será `null`:

```shell
php artisan mail:send 1 --queue=default
```

Você pode atribuir valores padrão às opções especificando o valor padrão após o nome da opção. Se nenhum valor de opção for passado pelo usuário, o valor padrão será usado:

```php
'mail:send {user} {--queue=default}'
```

<a name="option-shortcuts"></a>
#### Atalhos de Opção

Para atribuir um atalho ao definir uma opção, você pode especificá-lo antes do nome da opção e usar o caractere `|` como delimitador para separar o atalho do nome completo da opção:

```php
'mail:send {user} {--Q|queue=}'
```

Ao invocar o comando no seu terminal, os atalhos de opção devem ser prefixados por um único hífen e nenhum caractere `=` deve ser incluído ao especificar um valor para a opção:

```shell
php artisan mail:send 1 -Qdefault
```

<a name="input-arrays"></a>
### Arrays de Entrada

Se você quiser definir argumentos ou opções que esperam vários valores de entrada, você pode usar o caractere `*`. Primeiro, vejamos um exemplo que especifica esse tipo de argumento:

```php
'mail:send {user*}'
```

Ao executar esse comando, os argumentos `user` podem ser passados, em sequência, na linha de comando. Por exemplo, o comando a seguir definirá o valor de `user` como um array com `1` e `2` como seus valores:

```shell
php artisan mail:send 1 2
```

Esse caractere `*` pode ser combinado com uma definição de argumento opcional para permitir zero ou mais instâncias de um argumento:

```php
'mail:send {user?*}'
```

<a name="option-arrays"></a>
#### Arrays de Opção

Ao definir uma opção que espera vários valores de entrada, cada valor de opção passado para o comando deve ser prefixado com o nome da opção:

```php
'mail:send {--id=*}'
```

Esse comando pode ser invocado passando vários argumentos `--id`:

```shell
php artisan mail:send --id=1 --id=2
```

<a name="input-descriptions"></a>
### Descrições da Entrada

Você pode atribuir descrições a argumentos e opções de entrada separando o nome do argumento da descrição usando dois-pontos. Se você precisar de um pouco mais de espaço para definir seu comando, fique à vontade para distribuir a definição por várias linhas:

```php
/**
 * The name and signature of the console command.
 *
 * @var string
 */
protected $signature = 'mail:send
                        {user : The ID of the user}
                        {--queue : Whether the job should be queued}';
```

<a name="prompting-for-missing-input"></a>
### Solicitando Entrada Ausente

Se o seu comando contiver argumentos obrigatórios, o usuário receberá uma mensagem de erro quando eles não forem fornecidos. Como alternativa, você pode configurar seu comando para solicitar automaticamente ao usuário as informações que faltam quando argumentos obrigatórios estiverem ausentes, implementando a interface `PromptsForMissingInput`:

```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Contracts\Console\PromptsForMissingInput;

class SendEmails extends Command implements PromptsForMissingInput
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'mail:send {user}';

    // ...
}
```

Se o Laravel precisar coletar um argumento obrigatório do usuário, ele solicitará automaticamente ao usuário o argumento, formulando a pergunta de forma inteligente usando o nome ou a descrição do argumento. Se você quiser personalizar a pergunta usada para coletar o argumento obrigatório, você pode implementar o método `promptForMissingArgumentsUsing`, retornando um array de perguntas indexadas pelos nomes dos argumentos:

```php
/**
 * Prompt for missing input arguments using the returned questions.
 *
 * @return array<string, string>
 */
protected function promptForMissingArgumentsUsing(): array
{
    return [
        'user' => 'Which user ID should receive the mail?',
    ];
}
```

Você também pode fornecer um texto de marcador de posição usando uma tupla contendo a pergunta e o marcador de posição:

```php
return [
    'user' => ['Which user ID should receive the mail?', 'E.g. 123'],
];
```

Se você quiser controle completo sobre o prompt, você pode fornecer uma closure que deve solicitar ao usuário e retornar sua resposta:

```php
use App\Models\User;
use function Laravel\Prompts\search;

// ...

return [
    'user' => fn () => search(
        label: 'Search for a user:',
        placeholder: 'E.g. Taylor Otwell',
        options: fn ($value) => strlen($value) > 0
            ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
            : []
    ),
];
```

> [!NOTE]
A documentação abrangente do [Laravel Prompts](/docs/{{version}}/prompts) inclui informações adicionais sobre os prompts disponíveis e seu uso.

Se você quiser solicitar que o usuário selecione ou insira [opções](#options), pode incluir prompts no método `handle` do seu comando. No entanto, se quiser fazer uma solicitação apenas quando o usuário também tiver sido questionado automaticamente por causa de argumentos ausentes, pode implementar o método `afterPromptingForMissingArguments`:

```php
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;
use function Laravel\Prompts\confirm;

// ...

/**
 * Perform actions after the user was prompted for missing arguments.
 */
protected function afterPromptingForMissingArguments(InputInterface $input, OutputInterface $output): void
{
    $input->setOption('queue', confirm(
        label: 'Would you like to queue the mail?',
        default: $this->option('queue')
    ));
}
```

<a name="command-io"></a>
## E/S do Comando

<a name="retrieving-input"></a>
### Obtendo a Entrada

Enquanto seu comando estiver em execução, você provavelmente precisará acessar os valores dos argumentos e opções aceitos pelo seu comando. Para isso, você pode usar os métodos `argument` e `option`. Se um argumento ou opção não existir, `null` será retornado:

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    $userId = $this->argument('user');
}
```

Se você precisar recuperar todos os argumentos como um `array`, chame o método `arguments`:

```php
$arguments = $this->arguments();
```

As opções podem ser recuperadas tão facilmente quanto os argumentos usando o método `option`. Para recuperar todas as opções como um array, chame o método `options`:

```php
// Retrieve a specific option...
$queueName = $this->option('queue');

// Retrieve all options as an array...
$options = $this->options();
```

Você pode usar o método `input` para recuperar os argumentos e opções de um comando como uma instância de `Illuminate\Console\CommandInput`, que fornece os mesmos acessores tipados disponíveis em requisições HTTP e outros contêineres de dados:

```php
use App\Enums\ReportType;

/**
 * Execute the console command.
 */
public function handle(): void
{
    $input = $this->input()->date('from');

    // ...
}
```

O método `input` também pode ser usado para recuperar um único valor de entrada, seja dos argumentos ou das opções:

```php
$queue = $this->input('queue', 'default');
```

<a name="prompting-for-input"></a>
### Solicitando Entrada

> [!NOTE]
> [Laravel Prompts](/docs/{{version}}/prompts) é um pacote PHP para adicionar formulários bonitos e fáceis de usar às suas aplicações de linha de comando, com recursos semelhantes aos de um navegador, incluindo texto de placeholder e validação.

Além de exibir a saída, você também pode pedir ao usuário para fornecer entrada durante a execução do seu comando. O método `ask` fará ao usuário a pergunta fornecida, aceitará sua entrada e então retornará a entrada do usuário de volta ao seu comando:

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    $name = $this->ask('What is your name?');

    // ...
}
```

O método `ask` também aceita um segundo argumento opcional que especifica o valor padrão que deve ser retornado se nenhuma entrada do usuário for fornecida:

```php
$name = $this->ask('What is your name?', 'Taylor');
```

O método `secret` é semelhante ao `ask`, mas a entrada do usuário não ficará visível para ele enquanto digita no console. Esse método é útil ao pedir informações confidenciais, como senhas:

```php
$password = $this->secret('What is the password?');
```

<a name="asking-for-confirmation"></a>
#### Pedindo Confirmação

Se você precisar pedir ao usuário uma confirmação simples de "sim ou não", você pode usar o método `confirm`. Por padrão, esse método retornará `false`. No entanto, se o usuário inserir `y` ou `yes` em resposta ao prompt, o método retornará `true`.

```php
if ($this->confirm('Do you wish to continue?')) {
    // ...
}
```

Se necessário, você pode especificar que o prompt de confirmação deve retornar `true` por padrão, passando `true` como o segundo argumento do método `confirm`:

```php
if ($this->confirm('Do you wish to continue?', true)) {
    // ...
}
```

<a name="auto-completion"></a>
#### Preenchimento Automático

O método `anticipate` pode ser usado para fornecer preenchimento automático para escolhas possíveis. O usuário ainda pode fornecer qualquer resposta, independentemente das dicas de preenchimento automático:

```php
$name = $this->anticipate('What is your name?', ['Taylor', 'Dayle']);
```

Como alternativa, você pode passar uma closure como o segundo argumento do método `anticipate`. A closure será chamada toda vez que o usuário digitar um caractere de entrada. A closure deve aceitar um parâmetro de string contendo a entrada do usuário até o momento e retornar um array de opções para o preenchimento automático:

```php
use App\Models\Address;

$name = $this->anticipate('What is your address?', function (string $input) {
    return Address::whereLike('name', "{$input}%")
        ->limit(5)
        ->pluck('name')
        ->all();
});
```

<a name="multiple-choice-questions"></a>
#### Perguntas de Múltipla Escolha

Se você precisar fornecer ao usuário um conjunto predefinido de escolhas ao fazer uma pergunta, você pode usar o método `choice`. Você pode passar o índice como terceiro argumento do método para definir o índice, no array, do valor padrão que deve ser retornado caso nenhuma opção seja escolhida:

```php
$name = $this->choice(
    'What is your name?',
    ['Taylor', 'Dayle'],
    $defaultIndex
);
```

Além disso, o método `choice` aceita um quarto e um quinto argumento opcionais para determinar o número máximo de tentativas para selecionar uma resposta válida e se múltiplas seleções são permitidas:

```php
$name = $this->choice(
    'What is your name?',
    ['Taylor', 'Dayle'],
    $defaultIndex,
    $maxAttempts = null,
    $allowMultipleSelections = false
);
```

<a name="writing-output"></a>
### Escrevendo a Saída

Para enviar saída para o console, você pode usar os métodos `line`, `newLine`, `info`, `comment`, `question`, `warn`, `alert` e `error`. Cada um desses métodos usará cores ANSI apropriadas para sua finalidade. Por exemplo, vamos exibir algumas informações gerais ao usuário. Normalmente, o método `info` exibirá o texto na cor verde no console:

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    // ...

    $this->info('The command was successful!');
}
```

Para exibir uma mensagem de erro, use o método `error`. O texto da mensagem de erro normalmente é exibido em vermelho:

```php
$this->error('Something went wrong!');
```

Você pode usar o método `line` para exibir texto simples, sem cor:

```php
$this->line('Display this on the screen');
```

Você pode usar o método `newLine` para exibir uma linha em branco:

```php
// Write a single blank line...
$this->newLine();

// Write three blank lines...
$this->newLine(3);
```

<a name="tables"></a>
#### Tabelas

O método `table` facilita a formatação correta de várias linhas / colunas de dados. Tudo o que você precisa fazer é fornecer os nomes das colunas e os dados da tabela, e o Laravel calculará automaticamente a largura e a altura apropriadas da tabela para você:

```php
use App\Models\User;

$this->table(
    ['Name', 'Email'],
    User::all(['name', 'email'])->toArray()
);
```

<a name="progress-bars"></a>
#### Barras de Progresso

Para tarefas de longa duração, pode ser útil mostrar uma barra de progresso que informe aos usuários o quanto a tarefa foi concluída. Usando o método `withProgressBar`, o Laravel exibirá uma barra de progresso e avançará seu progresso a cada iteração sobre um valor iterável dado:

```php
use App\Models\User;

$users = $this->withProgressBar(User::all(), function (User $user) {
    $this->performTask($user);
});
```

Às vezes, você pode precisar de mais controle manual sobre como uma barra de progresso avança. Primeiro, defina o número total de etapas pelas quais o processo vai iterar. Depois, avance a barra de progresso após processar cada item:

```php
$users = App\Models\User::all();

$bar = $this->output->createProgressBar(count($users));

$bar->start();

foreach ($users as $user) {
    $this->performTask($user);

    $bar->advance();
}

$bar->finish();
```

> [!NOTE]
> Para opções mais avançadas, confira a [documentação do componente Symfony Progress Bar](https://symfony.com/doc/current/components/console/helpers/progressbar.html).

<a name="registering-commands"></a>
## Registrando Comandos

Por padrão, o Laravel registra automaticamente todos os comandos dentro do diretório `app/Console/Commands`. No entanto, você pode instruir o Laravel a procurar comandos do Artisan em outros diretórios usando o método `withCommands` no arquivo `bootstrap/app.php` da sua aplicação:

```php
->withCommands([
    __DIR__.'/../app/Domain/Orders/Commands',
])
```

Se necessário, você também pode registrar comandos manualmente fornecendo o nome da classe do comando ao método `withCommands`:

```php
use App\Domain\Orders\Commands\SendEmails;

->withCommands([
    SendEmails::class,
])
```

Quando o Artisan é inicializado, todos os comandos da sua aplicação serão resolvidos pelo [service container](/docs/{{version}}/container) e registrados no Artisan.

<a name="programmatically-executing-commands"></a>
## Executando Comandos Programaticamente

Às vezes, você pode querer executar um comando do Artisan fora da CLI. Por exemplo, você pode querer executar um comando do Artisan a partir de uma rota ou controlador. Você pode usar o método `call` da facade `Artisan` para isso. O método `call` aceita o nome da assinatura ou o nome da classe do comando como primeiro argumento, e um array de parâmetros do comando como o segundo argumento. O código de saída será retornado:

```php
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Route;

Route::post('/user/{user}/mail', function (string $user) {
    $exitCode = Artisan::call('mail:send', [
        'user' => $user, '--queue' => 'default'
    ]);

    // ...
});
```

Como alternativa, você pode passar todo o comando do Artisan para o método `call` como uma string:

```php
Artisan::call('mail:send 1 --queue=default');
```

<a name="passing-array-values"></a>
#### Passando Valores de Array

Se o seu comando definir uma opção que aceita um array, você pode passar um array de valores para essa opção:

```php
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Route;

Route::post('/mail', function () {
    $exitCode = Artisan::call('mail:send', [
        '--id' => [5, 13]
    ]);
});
```

<a name="passing-boolean-values"></a>
#### Passando Valores Booleanos

Se você precisar especificar o valor de uma opção que não aceita valores de string, como a flag `--force` no comando `migrate:refresh`, você deve passar `true` ou `false` como o valor da opção:

```php
$exitCode = Artisan::call('migrate:refresh', [
    '--force' => true,
]);
```

<a name="queueing-artisan-commands"></a>
#### Enfileirando Comandos do Artisan

Usando o método `queue` da facade `Artisan`, você pode até enfileirar comandos do Artisan para que sejam processados em segundo plano pelos seus [queue workers](/docs/{{version}}/queues). Antes de usar esse método, certifique-se de ter configurado sua fila e estar executando um listener de fila:

```php
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Route;

Route::post('/user/{user}/mail', function (string $user) {
    Artisan::queue('mail:send', [
        'user' => $user, '--queue' => 'default'
    ]);

    // ...
});
```

Usando os métodos `onConnection` e `onQueue`, você pode especificar a conexão ou a fila para a qual o comando do Artisan deve ser despachado:

```php
Artisan::queue('mail:send', [
    'user' => 1, '--queue' => 'default'
])->onConnection('redis')->onQueue('commands');
```

<a name="calling-commands-from-other-commands"></a>
### Chamando Comandos de Outros Comandos

Às vezes, você pode querer chamar outros comandos a partir de um comando do Artisan existente. Você pode fazer isso usando o método `call`. Esse método `call` aceita o nome do comando e um array de argumentos / opções do comando:

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    $this->call('mail:send', [
        'user' => 1, '--queue' => 'default'
    ]);

    // ...
}
```

Se você quiser chamar outro comando de console e suprimir toda a sua saída, você pode usar o método `callSilently`. O método `callSilently` tem a mesma assinatura do método `call`:

```php
$this->callSilently('mail:send', [
    'user' => 1, '--queue' => 'default'
]);
```

<a name="signal-handling"></a>
## Tratamento de Sinais

Como você já deve saber, os sistemas operacionais permitem que sinais sejam enviados para processos em execução. Por exemplo, o sinal `SIGTERM` é como os sistemas operacionais pedem a um programa para terminar de forma ordenada. Se você quiser ouvir sinais nos seus comandos de console do Artisan e executar código quando eles ocorrerem, você pode usar o método `trap`:

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    $this->trap(SIGTERM, fn () => $this->shouldKeepRunning = false);

    while ($this->shouldKeepRunning) {
        // ...
    }
}
```

Para ouvir vários sinais ao mesmo tempo, você pode fornecer um array de sinais ao método `trap`:

```php
$this->trap([SIGTERM, SIGQUIT], function (int $signal) {
    $this->shouldKeepRunning = false;

    dump($signal); // SIGTERM / SIGQUIT
});
```

<a name="the-dev-command"></a>
## O Comando Dev

O comando Artisan `dev` inicia todos os processos necessários para o desenvolvimento local em uma única janela de terminal. Por padrão, ele executa simultaneamente o servidor de desenvolvimento PHP, um queue worker, o tailing de logs via [Pail](/docs/{{version}}/logging#tailing-log-messages-using-pail) e a compilação de assets do Vite:

```shell
php artisan dev
```

Por baixo dos panos, o comando `dev` usa o pacote npm `@laravel/multiplex` para gerenciar os processos, dando a cada processo sua própria aba com saída pesquisável e rolável. Cada processo recebe um rótulo e uma cor para que você possa distingui-los facilmente. Se um processo falhar, ele será reiniciado automaticamente e, quando você sair, toda a saída será escrita de volta no seu terminal para que nada se perca.

> [!NOTE]
> O comando `dev` requer o Node 22.13 ou posterior. No Windows, ele usa como fallback o pacote npm `concurrently` e a interface com abas não está disponível.

Os processos padrão são:

| Nome | Comando |
| --- | --- |
| `server` | `php artisan serve` |
| `queue` | `php artisan queue:listen --tries=1 --timeout=0` |
| `logs` | `php artisan pail --timeout=0` |
| `vite` | `npm run dev` |

> [!NOTE]
> O processo `vite` detecta automaticamente o seu gerenciador de pacotes Node (npm, pnpm, Yarn ou Bun) e usa o comando de execução apropriado.

<a name="customizing-dev-processes"></a>
### Personalizando os Processos Dev

Você pode personalizar os processos executados pelo comando `dev` usando a classe `DevCommands`, normalmente dentro do método `boot` do `AppServiceProvider` da sua aplicação. O método `register` aceita uma string de comando e um nome opcional:

```php
use Illuminate\Foundation\DevCommands;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    DevCommands::register('some-command --flag', 'my-process');
}
```

Ao registrar um comando do Artisan, você pode usar o método `artisan`, que prefixa automaticamente o comando com `php artisan`:

```php
DevCommands::artisan('horizon', 'horizon');
```

Da mesma forma, o método `node` prefixa o comando com o comando de execução do seu gerenciador de pacotes detectado (por exemplo, `npm run`), e o método `nodeExec` prefixa o comando com o comando exec do gerenciador de pacotes (por exemplo, `npx`):

```php
DevCommands::node('storybook', 'storybook');

DevCommands::nodeExec('tailwindcss -i resources/css/app.css -o public/css/app.css --watch', 'tailwind');
```

Se você registrar um processo com o mesmo nome de um processo padrão, seu processo substituirá o padrão. Por exemplo, você pode personalizar o processo do servidor para usar uma porta diferente:

```php
DevCommands::artisan('serve --host=localhost --port=9000', 'server');
```

Você também pode personalizar a cor do rótulo de um processo no seu terminal. Os métodos de cor disponíveis são `blue`, `purple`, `pink`, `orange`, `green` e `yellow`. Você também pode passar uma cor hexadecimal personalizada para o método `color`:

```php
DevCommands::register('my-command', 'my-process')->green();

DevCommands::register('my-command', 'my-process')->color('#ff6347');
```

Para ver todos os processos dev registrados sem iniciá-los, use o comando `dev:list`:

```shell
php artisan dev:list
```

<a name="restarting-failed-processes"></a>
#### Reiniciando Processos com Falha

Se um processo falhar, o Laravel o reiniciará após um curto atraso, até cinco vezes, antes de marcá-lo como tendo falhado. Um processo que encerra dentro de um segundo após iniciar não é reiniciado, pois provavelmente nunca foi iniciado com sucesso. Reiniciar um processo manualmente com `r` redefine o contador.

Você pode desativar esse comportamento para uma única execução usando a opção `--no-restart`:

```shell
php artisan dev --no-restart
```

Ou você pode desativá-lo para toda a sua aplicação usando o método `disableAutoRestart`:

```php
DevCommands::disableAutoRestart();
```

<a name="filtering-dev-processes"></a>
### Filtrando os Processos Dev

Você pode instruir o comando `dev` a executar apenas processos específicos quando ele é invocado usando o método `only`. Da mesma forma, você pode excluir processos específicos usando o método `except`:

```php
// Only run the server and vite processes...
DevCommands::only('server', 'vite');

// Run all processes except the queue worker...
DevCommands::except('queue');
```

Você pode excluir comandos registrados por pacotes ou comandos padrão do Laravel usando os métodos `withoutVendorCommands` e `withoutDefaultCommands`:

```php
DevCommands::withoutVendorCommands();

DevCommands::withoutDefaultCommands();
```

<a name="stub-customization"></a>
## Personalização de Stubs

Os comandos `make` do console do Artisan são usados para criar uma variedade de classes, como controladores, jobs, migrações e testes. Essas classes são geradas usando arquivos "stub" preenchidos com valores com base na sua entrada. No entanto, você pode querer fazer pequenas alterações nos arquivos gerados pelo Artisan. Para isso, você pode usar o comando `stub:publish` para publicar os stubs mais comuns na sua aplicação para poder personalizá-los:

```shell
php artisan stub:publish
```

Os stubs publicados ficarão localizados em um diretório `stubs` na raiz da sua aplicação. Quaisquer alterações que você fizer nesses stubs serão refletidas quando você gerar suas classes correspondentes usando os comandos `make` do Artisan.

<a name="events"></a>
## Eventos

O Artisan despacha três eventos ao executar comandos: `Illuminate\Console\Events\ArtisanStarting`, `Illuminate\Console\Events\CommandStarting` e `Illuminate\Console\Events\CommandFinished`. O evento `ArtisanStarting` é despachado imediatamente quando o Artisan começa a ser executado. Em seguida, o evento `CommandStarting` é despachado imediatamente antes da execução de um comando. Por fim, o evento `CommandFinished` é despachado assim que um comando termina de ser executado.
