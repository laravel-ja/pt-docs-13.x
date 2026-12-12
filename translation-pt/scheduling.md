# Agendamento de Tarefas

- [Introdução](#introduction)
- [Definindo Agendamentos](#defining-schedules)
    - [Agendando Comandos Artisan](#scheduling-artisan-commands)
    - [Agendando Jobs Enfileirados](#scheduling-queued-jobs)
    - [Agendando Comandos de Shell](#scheduling-shell-commands)
    - [Opções de Frequência de Agendamento](#schedule-frequency-options)
    - [Fusos Horários](#timezones)
    - [Impedindo a Sobreposição de Tarefas](#preventing-task-overlaps)
    - [Executando Tarefas em um Único Servidor](#running-tasks-on-one-server)
    - [Tarefas em Segundo Plano](#background-tasks)
    - [Modo de Manutenção](#maintenance-mode)
    - [Pausando Tarefas Agendadas](#pausing-scheduled-tasks)
    - [Grupos de Agendamento](#schedule-groups)
- [Executando o Agendador](#running-the-scheduler)
    - [Tarefas Agendadas em Sub-Minuto](#sub-minute-scheduled-tasks)
    - [Executando o Agendador Localmente](#running-the-scheduler-locally)
- [Saída da Tarefa](#task-output)
- [Hooks da Tarefa](#task-hooks)
- [Eventos](#events)

<a name="introduction"></a>
## Introdução

No passado, talvez você tenha escrito uma entrada de configuração do cron para cada tarefa que precisava agendar no seu servidor. No entanto, isso pode rapidamente se tornar um inconveniente, porque a sua agenda de tarefas não fica mais no controle de versão e você precisa acessar o seu servidor via SSH para visualizar as entradas de cron existentes ou adicionar novas entradas.

O agendador de comandos do Laravel oferece uma abordagem nova para gerenciar tarefas agendadas no seu servidor. O agendador permite definir a agenda de comandos de forma fluida e expressiva dentro da própria aplicação Laravel. Ao usar o agendador, apenas uma única entrada de cron é necessária no seu servidor. A agenda das suas tarefas geralmente é definida no arquivo `routes/console.php` da sua aplicação.

<a name="defining-schedules"></a>
## Definindo Agendamentos

Você pode definir todas as suas tarefas agendadas no arquivo `routes/console.php` da sua aplicação. Para começar, vamos ver um exemplo. Neste exemplo, agendaremos uma closure para ser chamada todos os dias à meia-noite. Dentro da closure, executaremos uma consulta no banco de dados para limpar uma tabela:

```php
<?php

use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schedule;

Schedule::call(function () {
    DB::table('recent_users')->delete();
})->daily();
```

Além do agendamento usando closures, você também pode agendar [objetos invocáveis](https://secure.php.net/manual/en/language.oop5.magic.php#object.invoke). Objetos invocáveis são classes PHP simples que contêm um método `__invoke`:

```php
Schedule::call(new DeleteRecentUsers)->daily();
```

Se você preferir reservar o arquivo `routes/console.php` apenas para definições de comandos, pode usar o método `withSchedule` no arquivo `bootstrap/app.php` da sua aplicação para definir suas tarefas agendadas. Este método aceita uma closure que recebe uma instância do agendador:

```php
use Illuminate\Console\Scheduling\Schedule;

->withSchedule(function (Schedule $schedule) {
    $schedule->call(new DeleteRecentUsers)->daily();
})
```

Se você quiser visualizar um resumo das suas tarefas agendadas e a próxima vez em que elas estão programadas para serem executadas, pode usar o comando Artisan `schedule:list`:

```shell
php artisan schedule:list
```

<a name="scheduling-artisan-commands"></a>
### Agendando Comandos Artisan

Além de agendar closures, você também pode agendar [comandos Artisan](/docs/{{version}}/artisan) e comandos do sistema. Por exemplo, você pode usar o método `command` para agendar um comando Artisan usando o nome ou a classe do comando.

Ao agendar comandos Artisan usando o nome da classe do comando, você pode passar um array de argumentos adicionais da linha de comando que devem ser fornecidos ao comando quando ele for invocado:

```php
use App\Console\Commands\SendEmailsCommand;
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send Taylor --force')->daily();

Schedule::command(SendEmailsCommand::class, ['Taylor', '--force'])->daily();
```

<a name="scheduling-artisan-closure-commands"></a>
#### Agendando Comandos Artisan Definidos por Closures

Se você quiser agendar um comando Artisan definido por uma closure, pode encadear os métodos relacionados ao agendamento após a definição do comando:

```php
Artisan::command('delete:recent-users', function () {
    DB::table('recent_users')->delete();
})->purpose('Delete recent users')->daily();
```

Se você precisar passar argumentos para o comando closure, pode fornecê-los ao método `schedule`:

```php
Artisan::command('emails:send {user} {--force}', function ($user) {
    // ...
})->purpose('Send emails to the specified user')->schedule(['Taylor', '--force'])->daily();
```

<a name="scheduling-queued-jobs"></a>
### Agendando Jobs Enfileirados

O método `job` pode ser usado para agendar um [job enfileirado](/docs/{{version}}/queues). Este método oferece uma maneira conveniente de agendar jobs enfileirados sem usar o método `call` para definir closures que enfileiram o job:

```php
use App\Jobs\Heartbeat;
use Illuminate\Support\Facades\Schedule;

Schedule::job(new Heartbeat)->everyFiveMinutes();
```

Argumentos opcionais segundo e terceiro podem ser fornecidos ao método `job`, os quais especificam o nome da fila e a conexão da fila que devem ser usados para enfileirar o job:

```php
use App\Jobs\Heartbeat;
use Illuminate\Support\Facades\Schedule;

// Dispatch the job to the "heartbeats" queue on the "sqs" connection...
Schedule::job(new Heartbeat, 'heartbeats', 'sqs')->everyFiveMinutes();
```

<a name="scheduling-shell-commands"></a>
### Agendando Comandos de Shell

O método `exec` pode ser usado para emitir um comando ao sistema operacional:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::exec('node /home/forge/script.js')->daily();
```

<a name="schedule-frequency-options"></a>
### Opções de Frequência de Agendamento

Já vimos alguns exemplos de como você pode configurar uma tarefa para ser executada em intervalos especificados. No entanto, existem muitas outras frequências de agendamento de tarefas que você pode atribuir a uma tarefa:

<div class="overflow-auto">

| Método                             | Descrição                                              |
| ---------------------------------- | -------------------------------------------------------- |
| `->cron('* * * * *');`             | Executar a tarefa em um agendamento cron personalizado. |
| `->everySecond();`                 | Executar a tarefa a cada segundo. |
| `->everyTwoSeconds();`             | Executar a tarefa a cada dois segundos. |
| `->everyFiveSeconds();`            | Executar a tarefa a cada cinco segundos. |
| `->everyTenSeconds();`             | Executar a tarefa a cada dez segundos. |
| `->everyFifteenSeconds();`         | Executar a tarefa a cada quinze segundos. |
| `->everyTwentySeconds();`          | Executar a tarefa a cada vinte segundos. |
| `->everyThirtySeconds();`          | Executar a tarefa a cada trinta segundos. |
| `->everyMinute();`                 | Executar a tarefa a cada minuto. |
| `->everyTwoMinutes();`             | Executar a tarefa a cada dois minutos. |
| `->everyThreeMinutes();`           | Executar a tarefa a cada três minutos. |
| `->everyFourMinutes();`            | Executar a tarefa a cada quatro minutos. |
| `->everyFiveMinutes();`            | Executar a tarefa a cada cinco minutos. |
| `->everyTenMinutes();`             | Executar a tarefa a cada dez minutos. |
| `->everyFifteenMinutes();`         | Executar a tarefa a cada quinze minutos. |
| `->everyThirtyMinutes();`          | Executar a tarefa a cada trinta minutos. |
| `->hourly();`                      | Executar a tarefa a cada hora. |
| `->hourlyAt(17);`                  | Executar a tarefa a cada hora aos 17 minutos da hora. |
| `->everyOddHour($minutes = 0);`    | Executar a tarefa a cada hora ímpar. |
| `->everyTwoHours($minutes = 0);`   | Executar a tarefa a cada duas horas. |
| `->everyThreeHours($minutes = 0);` | Executar a tarefa a cada três horas. |
| `->everyFourHours($minutes = 0);`  | Executar a tarefa a cada quatro horas. |
| `->everySixHours($minutes = 0);`   | Executar a tarefa a cada seis horas. |
| `->daily();`                       | Executar a tarefa todos os dias à meia-noite. |
| `->dailyAt('13:00');`              | Executar a tarefa todos os dias às 13:00. |
| `->twiceDaily(1, 13);`             | Executar a tarefa todos os dias às 1:00 & 13:00. |
| `->twiceDailyAt(1, 13, 15);`       | Executar a tarefa todos os dias às 1:15 & 13:15. |
| `->daysOfMonth([1, 10, 20]);`      | Executar a tarefa em dias específicos do mês. |
| `->weekly();`                      | Executar a tarefa todos os domingos às 00:00. |
| `->weeklyOn(1, '8:00');`           | Executar a tarefa todas as semanas na segunda-feira às 8:00. |
| `->monthly();`                     | Executar a tarefa no primeiro dia de cada mês às 00:00. |
| `->monthlyOn(4, '15:00');`         | Executar a tarefa todos os meses no dia 4 às 15:00. |
| `->twiceMonthly(1, 16, '13:00');`  | Executar a tarefa todos os meses nos dias 1 e 16 às 13:00. |
| `->lastDayOfMonth('15:00');`       | Executar a tarefa no último dia do mês às 15:00. |
| `->quarterly();`                   | Executar a tarefa no primeiro dia de cada trimestre às 00:00. |
| `->quarterlyOn(4, '14:00');`       | Executar a tarefa em cada trimestre no dia 4 às 14:00. |
| `->yearly();`                      | Executar a tarefa no primeiro dia de cada ano às 00:00. |
| `->yearlyOn(6, 1, '17:00');`       | Executar a tarefa todos os anos em 1º de junho às 17:00. |
| `->timezone('America/New_York');`  | Definir o fuso horário da tarefa. |

</div>

Esses métodos podem ser combinados com restrições adicionais para criar agendamentos ainda mais ajustados, que são executados apenas em determinados dias da semana. Por exemplo, você pode agendar um comando para ser executado semanalmente às segundas-feiras:

```php
use Illuminate\Support\Facades\Schedule;

// Run once per week on Monday at 1 PM...
Schedule::call(function () {
    // ...
})->weekly()->mondays()->at('13:00');

// Run hourly from 8 AM to 5 PM on weekdays...
Schedule::command('foo')
    ->weekdays()
    ->hourly()
    ->timezone('America/Chicago')
    ->between('8:00', '17:00');
```

Uma lista de restrições de agendamento adicionais pode ser encontrada abaixo:

<div class="overflow-auto">

| Método                                   | Descrição                                            |
| ---------------------------------------- | ------------------------------------------------------ |
| `->weekdays();`                          | Limitar a tarefa aos dias úteis. |
| `->weekends();`                          | Limitar a tarefa aos fins de semana. |
| `->sundays();`                           | Limitar a tarefa ao domingo. |
| `->mondays();`                           | Limitar a tarefa à segunda-feira. |
| `->tuesdays();`                          | Limitar a tarefa à terça-feira. |
| `->wednesdays();`                        | Limitar a tarefa à quarta-feira. |
| `->thursdays();`                         | Limitar a tarefa à quinta-feira. |
| `->fridays();`                           | Limitar a tarefa à sexta-feira. |
| `->saturdays();`                         | Limitar a tarefa ao sábado. |
| `->days(array\| Limitar a tarefa a dias específicos. | Limit the task to specific days.                       |
| `->between($startTime, $endTime);`       | Limitar a tarefa a ser executada entre os horários de início e término. |
| `->unlessBetween($startTime, $endTime);` | Limitar a tarefa a não ser executada entre os horários de início e término. |
| `->when(Closure);`                       | Limitar a tarefa com base em um teste de veracidade. |
| `->environments($env);`                  | Limitar a tarefa a ambientes específicos. |

</div>

<a name="day-constraints"></a>
#### Restrições por Dia

O método `days` pode ser usado para limitar a execução de uma tarefa a dias específicos da semana. Por exemplo, você pode agendar um comando para ser executado de hora em hora aos domingos e quartas-feiras:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')
    ->hourly()
    ->days([0, 3]);
```

Alternativamente, você pode usar as constantes disponíveis na classe `Illuminate\Console\Scheduling\Schedule` ao definir os dias em que uma tarefa deve ser executada:

```php
use Illuminate\Support\Facades;
use Illuminate\Console\Scheduling\Schedule;

Facades\Schedule::command('emails:send')
    ->hourly()
    ->days([Schedule::SUNDAY, Schedule::WEDNESDAY]);
```

<a name="between-time-constraints"></a>
#### Restrições por Intervalo de Tempo

O método `between` pode ser usado para limitar a execução de uma tarefa com base no horário do dia:

```php
Schedule::command('emails:send')
    ->hourly()
    ->between('7:00', '22:00');
```

Da mesma forma, o método `unlessBetween` pode ser usado para excluir a execução de uma tarefa por um período de tempo:

```php
Schedule::command('emails:send')
    ->hourly()
    ->unlessBetween('23:00', '4:00');
```

<a name="truth-test-constraints"></a>
#### Restrições do Teste de Veracidade

O método `when` pode ser usado para limitar a execução de uma tarefa com base no resultado de um determinado teste de veracidade. Em outras palavras, se a closure fornecida retornar `true`, a tarefa será executada desde que nenhuma outra condição restritiva impeça a execução da tarefa:

```php
Schedule::command('emails:send')->daily()->when(function () {
    return true;
});
```

O método `skip` pode ser visto como o inverso de `when`. Se o método `skip` retornar `true`, a tarefa agendada não será executada:

```php
Schedule::command('emails:send')->daily()->skip(function () {
    return true;
});
```

Ao usar métodos `when` encadeados, o comando agendado só será executado se todas as condições `when` retornarem `true`.

<a name="environment-constraints"></a>
#### Restrições por Ambiente

O método `environments` pode ser usado para executar tarefas apenas nos ambientes especificados (conforme definido pela `APP_ENV` [variável de ambiente](/docs/{{version}}/configuration#environment-configuration)):

```php
Schedule::command('emails:send')
    ->daily()
    ->environments(['staging', 'production']);
```

<a name="timezones"></a>
### Fusos Horários

Usando o método `timezone`, você pode especificar que o horário de uma tarefa agendada deve ser interpretado dentro de um determinado fuso horário:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('report:generate')
    ->timezone('America/New_York')
    ->at('2:00');
```

Se você estiver atribuindo repetidamente o mesmo fuso horário a todas as suas tarefas agendadas, pode especificar qual fuso horário deve ser atribuído a todos os agendamentos definindo uma opção `schedule_timezone` dentro do arquivo de configuração `app` da sua aplicação:

```php
'timezone' => 'UTC',

'schedule_timezone' => 'America/Chicago',
```

> [!WARNING]
> Lembre-se de que alguns fusos horários utilizam o horário de verão. Quando ocorrem mudanças no horário de verão, sua tarefa agendada pode ser executada duas vezes ou nem ser executada. Por esse motivo, recomendamos evitar o agendamento por fuso horário quando possível.

<a name="preventing-task-overlaps"></a>
### Impedindo a Sobreposição de Tarefas

Por padrão, as tarefas agendadas serão executadas mesmo se a instância anterior da tarefa ainda estiver em execução. Para impedir isso, você pode usar o método `withoutOverlapping`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')->withoutOverlapping();
```

Neste exemplo, o `emails:send` [comando Artisan](/docs/{{version}}/artisan) será executado a cada minuto se ainda não estiver em execução. O método `withoutOverlapping` é especialmente útil se você tiver tarefas que variam drasticamente em seu tempo de execução, o que impede você de prever exatamente quanto tempo uma determinada tarefa levará.

Se necessário, você pode especificar quantos minutos devem se passar antes que o lock de "without overlapping" expire. Por padrão, o lock expirará após 24 horas:

```php
Schedule::command('emails:send')->withoutOverlapping(10);
```

Nos bastidores, o método `withoutOverlapping` utiliza o [cache](/docs/{{version}}/cache) da sua aplicação para obter locks. Se necessário, você pode limpar esses locks de cache usando o comando Artisan `schedule:clear-cache`. Isso normalmente só é necessário se uma tarefa travar devido a um problema inesperado no servidor.

<a name="running-tasks-on-one-server"></a>
### Executando Tarefas em um Único Servidor

> [!WARNING]
> Para utilizar este recurso, sua aplicação deve estar usando o driver de cache `database`, `memcached`, `dynamodb` ou `redis` como driver de cache padrão da sua aplicação. Além disso, todos os servidores devem estar se comunicando com o mesmo servidor de cache central.

Se o agendador da sua aplicação estiver sendo executado em vários servidores, você pode limitar um job agendado para ser executado apenas em um único servidor. Por exemplo, suponha que você tenha uma tarefa agendada que gera um novo relatório todas as sextas-feiras à noite. Se o agendador de tarefas estiver sendo executado em três servidores workers, a tarefa agendada será executada nos três servidores e gerará o relatório três vezes. Nada bom!

Para indicar que a tarefa deve ser executada apenas em um servidor, use o método `onOneServer` ao definir a tarefa agendada. O primeiro servidor a obter a tarefa garantirá um lock atômico no job para impedir que outros servidores executem a mesma tarefa ao mesmo tempo:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('report:generate')
    ->fridays()
    ->at('17:00')
    ->onOneServer();
```

Para aplicar `onOneServer` a todas as tarefas agendadas, você pode chamar o método `alwaysOnOneServer` no método `boot` do `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Support\Facades\Schedule;

public function boot(): void
{
    Schedule::alwaysOnOneServer();
}
```

Closures agendadas sem um [nome](#naming-unique-jobs) são excluídas e continuarão sendo executadas em todos os servidores.

Você pode usar o método `useCache` para personalizar o store de cache usado pelo agendador para obter os locks atômicos necessários para tarefas em um único servidor:

```php
Schedule::useCache('database');
```

<a name="naming-unique-jobs"></a>
#### Nomeando Jobs para Servidor Único

Às vezes, você pode precisar agendar o mesmo job para ser despachado com parâmetros diferentes, instruindo ainda o Laravel a executar cada permutação do job em um único servidor. Para conseguir isso, você pode atribuir um nome único a cada definição de agendamento por meio do método `name`:

```php
Schedule::job(new CheckUptime('https://laravel.com'))
    ->name('check_uptime:laravel.com')
    ->everyFiveMinutes()
    ->onOneServer();

Schedule::job(new CheckUptime('https://vapor.laravel.com'))
    ->name('check_uptime:vapor.laravel.com')
    ->everyFiveMinutes()
    ->onOneServer();
```

Da mesma forma, closures agendadas devem ter um nome atribuído se forem destinadas a serem executadas em um único servidor:

```php
Schedule::call(fn () => User::resetApiRequestCount())
    ->name('reset-api-request-count')
    ->daily()
    ->onOneServer();
```

<a name="background-tasks"></a>
### Tarefas em Segundo Plano

Por padrão, várias tarefas agendadas para o mesmo horário serão executadas sequencialmente com base na ordem em que são definidas no seu método `schedule`. Se você tiver tarefas de longa execução, isso pode fazer com que as tarefas subsequentes comecem muito mais tarde do que o previsto. Se você quiser executar tarefas em segundo plano para que todas possam ser executadas simultaneamente, pode usar o método `runInBackground`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('analytics:report')
    ->daily()
    ->runInBackground();
```

> [!WARNING]
> O método `runInBackground` só pode ser usado ao agendar tarefas por meio dos métodos `command` e `exec`.

<a name="maintenance-mode"></a>
### Modo de Manutenção

As tarefas agendadas da sua aplicação não serão executadas quando a aplicação estiver no [modo de manutenção](/docs/{{version}}/configuration#maintenance-mode), pois não queremos que suas tarefas interfiram em nenhuma manutenção não concluída que você possa estar realizando no seu servidor. No entanto, se você quiser forçar uma tarefa a ser executada mesmo no modo de manutenção, pode chamar o método `evenInMaintenanceMode` ao definir a tarefa:

```php
Schedule::command('emails:send')->evenInMaintenanceMode();
```

<a name="pausing-scheduled-tasks"></a>
### Pausando Tarefas Agendadas

Você pode pausar temporariamente o processamento de tarefas agendadas sem alterar o código implantado usando o comando Artisan `schedule:pause`:

```shell
php artisan schedule:pause
```

Enquanto o agendador estiver pausado, nenhuma tarefa agendada será executada. Você pode retomar o processamento de tarefas agendadas usando o comando `schedule:continue`:

```shell
php artisan schedule:continue
```

Se uma tarefa deve continuar sendo executada enquanto o agendador estiver pausado, você pode marcá-la com o método `evenWhenPaused`:

```php
Schedule::command('emails:send')->evenWhenPaused();
```

<a name="schedule-groups"></a>
### Grupos de Agendamento

Ao definir várias tarefas agendadas com configurações semelhantes, você pode usar o recurso de agrupamento de tarefas do Laravel para evitar repetir as mesmas configurações para cada tarefa. Agrupar tarefas simplifica seu código e garante consistência entre tarefas relacionadas.

Para criar um grupo de tarefas agendadas, invoque os métodos de configuração de tarefa desejados, seguidos pelo método `group`. O método `group` aceita uma closure responsável por definir as tarefas que compartilham a configuração especificada:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::daily()
    ->onOneServer()
    ->timezone('America/New_York')
    ->group(function () {
        Schedule::command('emails:send --force');
        Schedule::command('emails:prune');
    });
```

<a name="running-the-scheduler"></a>
## Executando o Agendador

Agora que aprendemos como definir tarefas agendadas, vamos discutir como realmente executá-las no nosso servidor. O comando Artisan `schedule:run` avaliará todas as suas tarefas agendadas e determinará se elas precisam ser executadas com base no horário atual do servidor.

Portanto, ao usar o agendador do Laravel, só precisamos adicionar uma única entrada de configuração do cron ao nosso servidor, que executa o comando `schedule:run` a cada minuto. Se você não sabe como adicionar entradas de cron ao seu servidor, considere usar uma plataforma gerenciada como o [Laravel Cloud](https://cloud.laravel.com), que pode gerenciar a execução de tarefas agendadas para você:

```shell
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```

<a name="sub-minute-scheduled-tasks"></a>
### Tarefas Agendadas em Sub-Minuto

Na maioria dos sistemas operacionais, os jobs do cron são limitados a serem executados no máximo uma vez por minuto. No entanto, o agendador do Laravel permite agendar tarefas para serem executadas em intervalos mais frequentes, até mesmo uma vez por segundo:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::call(function () {
    DB::table('recent_users')->delete();
})->everySecond();
```

Quando tarefas em sub-minuto são definidas dentro da sua aplicação, o comando `schedule:run` continuará sendo executado até o final do minuto atual, em vez de sair imediatamente. Isso permite que o comando invoque todas as tarefas em sub-minuto necessárias ao longo do minuto.

Como tarefas em sub-minuto que levam mais tempo do que o esperado para serem executadas podem atrasar a execução de tarefas em sub-minuto posteriores, é recomendado que todas as tarefas em sub-minuto despachem jobs enfileirados ou comandos em segundo plano para cuidar do processamento real da tarefa:

```php
use App\Jobs\DeleteRecentUsers;

Schedule::job(new DeleteRecentUsers)->everyTenSeconds();

Schedule::command('users:delete')->everyTenSeconds()->runInBackground();
```

<a name="interrupting-sub-minute-tasks"></a>
#### Interrompendo Tarefas em Sub-Minuto

Como o comando `schedule:run` é executado durante todo o minuto de invocação quando tarefas em sub-minuto são definidas, às vezes você pode precisar interromper o comando ao implantar sua aplicação. Caso contrário, uma instância do comando `schedule:run` que já esteja em execução continuaria usando o código implantado anteriormente da sua aplicação até o final do minuto atual.

Para interromper invocações em andamento de `schedule:run`, você pode adicionar o comando `schedule:interrupt` ao script de implantação da sua aplicação. Este comando deve ser invocado depois que sua aplicação terminar de ser implantada:

```shell
php artisan schedule:interrupt
```

<a name="running-the-scheduler-locally"></a>
### Executando o Agendador Localmente

Normalmente, você não adicionaria uma entrada de cron do agendador à sua máquina local de desenvolvimento. Em vez disso, você pode usar o comando Artisan `schedule:work`. Este comando será executado em primeiro plano e invocará o agendador a cada minuto até você encerrar o comando. Quando tarefas em sub-minuto são definidas, o agendador continuará sendo executado dentro de cada minuto para processar essas tarefas:

```shell
php artisan schedule:work
```

<a name="task-output"></a>
## Saída da Tarefa

O agendador do Laravel fornece vários métodos convenientes para trabalhar com a saída gerada pelas tarefas agendadas. Primeiro, usando o método `sendOutputTo`, você pode enviar a saída para um arquivo para inspeção posterior:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')
    ->daily()
    ->sendOutputTo($filePath);
```

Se você quiser anexar a saída a um determinado arquivo, pode usar o método `appendOutputTo`:

```php
Schedule::command('emails:send')
    ->daily()
    ->appendOutputTo($filePath);
```

Usando o método `emailOutputTo`, você pode enviar a saída por e-mail para um endereço de e-mail de sua escolha. Antes de enviar por e-mail a saída de uma tarefa, você deve configurar os [serviços de e-mail](/docs/{{version}}/mail) do Laravel:

```php
Schedule::command('report:generate')
    ->daily()
    ->sendOutputTo($filePath)
    ->emailOutputTo('taylor@example.com');
```

Se você quiser enviar a saída por e-mail apenas se o comando Artisan ou do sistema agendado terminar com um código de saída diferente de zero, use o método `emailOutputOnFailure`:

```php
Schedule::command('report:generate')
    ->daily()
    ->emailOutputOnFailure('taylor@example.com');
```

> [!WARNING]
> Os métodos `emailOutputTo`, `emailOutputOnFailure`, `sendOutputTo` e `appendOutputTo` são exclusivos dos métodos `command` e `exec`.

<a name="task-hooks"></a>
## Hooks da Tarefa

Usando os métodos `before` e `after`, você pode especificar código a ser executado antes e depois da execução da tarefa agendada:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')
    ->daily()
    ->before(function () {
        // The task is about to execute...
    })
    ->after(function () {
        // The task has executed...
    });
```

Os métodos `onSuccess` e `onFailure` permitem especificar código a ser executado se a tarefa agendada for concluída com êxito ou falhar. Uma falha indica que o comando Artisan ou do sistema agendado terminou com um código de saída diferente de zero:

```php
Schedule::command('emails:send')
    ->daily()
    ->onSuccess(function () {
        // The task succeeded...
    })
    ->onFailure(function () {
        // The task failed...
    });
```

Se houver saída disponível do seu comando, você pode acessá-la nos seus hooks `after`, `onSuccess` ou `onFailure` tipando uma instância de `Illuminate\Support\Stringable` como o argumento `$output` da definição da closure do seu hook:

```php
use Illuminate\Support\Stringable;

Schedule::command('emails:send')
    ->daily()
    ->onSuccess(function (Stringable $output) {
        // The task succeeded...
    })
    ->onFailure(function (Stringable $output) {
        // The task failed...
    });
```

<a name="pinging-urls"></a>
#### Pingando URLs

Usando os métodos `pingBefore` e `thenPing`, o agendador pode fazer ping automaticamente em uma determinada URL antes ou depois da execução de uma tarefa. Este método é útil para notificar um serviço externo, como o [Envoyer](https://envoyer.io), de que sua tarefa agendada está começando ou terminou sua execução:

```php
Schedule::command('emails:send')
    ->daily()
    ->pingBefore($url)
    ->thenPing($url);
```

Os métodos `pingOnSuccess` e `pingOnFailure` podem ser usados para fazer ping em uma determinada URL apenas se a tarefa for concluída com êxito ou falhar. Uma falha indica que o comando Artisan ou do sistema agendado terminou com um código de saída diferente de zero:

```php
Schedule::command('emails:send')
    ->daily()
    ->pingOnSuccess($successUrl)
    ->pingOnFailure($failureUrl);
```

Os métodos `pingBeforeIf`, `thenPingIf`, `pingOnSuccessIf` e `pingOnFailureIf` podem ser usados para fazer ping em uma determinada URL apenas se uma determinada condição for `true`:

```php
Schedule::command('emails:send')
    ->daily()
    ->pingBeforeIf($condition, $url)
    ->thenPingIf($condition, $url);

Schedule::command('emails:send')
    ->daily()
    ->pingOnSuccessIf($condition, $successUrl)
    ->pingOnFailureIf($condition, $failureUrl);
```

<a name="events"></a>
## Eventos

O Laravel despacha uma variedade de [eventos](/docs/{{version}}/events) durante o processo de agendamento. Você pode [definir listeners](/docs/{{version}}/events) para qualquer um dos seguintes eventos:

<div class="overflow-auto">

| Nome do Evento                                                  |
| ----------------------------------------------------------- |
| `Illuminate\Console\Events\ScheduledTaskStarting`           |
| `Illuminate\Console\Events\ScheduledTaskFinished`           |
| `Illuminate\Console\Events\ScheduledBackgroundTaskFinished` |
| `Illuminate\Console\Events\ScheduledTaskSkipped`            |
| `Illuminate\Console\Events\ScheduledTaskFailed`             |

</div>
