# Testes HTTP

- [Introdução](#introduction)
- [Fazendo Requisições](#making-requests)
    - [Personalizando Cabeçalhos da Requisição](#customizing-request-headers)
    - [Cookies](#cookies)
    - [Sessão / Autenticação](#session-and-authentication)
    - [Depurando Respostas](#debugging-responses)
    - [Tratamento de Exceções](#exception-handling)
- [Testando APIs JSON](#testing-json-apis)
    - [Teste Fluente de JSON](#fluent-json-testing)
- [Testando Uploads de Arquivo](#testing-file-uploads)
- [Testando Views](#testing-views)
    - [Renderizando Blade e Componentes](#rendering-blade-and-components)
- [Cacheando Rotas](#caching-routes)
- [Asserções Disponíveis](#available-assertions)
    - [Asserções de Resposta](#response-assertions)
    - [Asserções de Autenticação](#authentication-assertions)
    - [Asserções de Validação](#validation-assertions)

<a name="introduction"></a>
## Introdução

O Laravel fornece uma API muito fluente para fazer requisições HTTP para a sua aplicação e examinar as respostas. Por exemplo, veja o teste de recurso definido abaixo:

```php tab=Pest
<?php

test('the application returns a successful response', function () {
    $response = $this->get('/');

    $response->assertStatus(200);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_the_application_returns_a_successful_response(): void
    {
        $response = $this->get('/');

        $response->assertStatus(200);
    }
}
```

O método `get` faz uma requisição `GET` para a aplicação, enquanto o método `assertStatus` afirma que a resposta retornada deve ter o código de status HTTP informado. Além dessa asserção simples, o Laravel também contém uma variedade de asserções para inspecionar os cabeçalhos da resposta, o conteúdo, a estrutura JSON e muito mais.

<a name="making-requests"></a>
## Fazendo Requisições

Para fazer uma requisição para a sua aplicação, você pode invocar os métodos `get`, `post`, `put`, `patch` ou `delete` dentro do seu teste. Esses métodos não emitem uma requisição HTTP "real" para a sua aplicação. Em vez disso, toda a requisição de rede é simulada internamente.

Em vez de retornar uma instância de `Illuminate\Http\Response`, os métodos de requisição de teste retornam uma instância de `Illuminate\Testing\TestResponse`, que fornece uma [variedade de asserções úteis](#available-assertions) que permitem inspecionar as respostas da sua aplicação:

```php tab=Pest
<?php

test('basic request', function () {
    $response = $this->get('/');

    $response->assertStatus(200);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_a_basic_request(): void
    {
        $response = $this->get('/');

        $response->assertStatus(200);
    }
}
```

Em geral, cada um dos seus testes deve fazer apenas uma requisição para a sua aplicação. Um comportamento inesperado pode ocorrer se várias requisições forem executadas dentro de um único método de teste.

> [!NOTE]
> Por conveniência, o middleware CSRF é desativado automaticamente ao executar os testes.

<a name="customizing-request-headers"></a>
### Personalizando Cabeçalhos da Requisição

Você pode usar o método `withHeaders` para personalizar os cabeçalhos da requisição antes de ela ser enviada para a aplicação. Esse método permite adicionar à requisição qualquer cabeçalho personalizado que você desejar:

```php tab=Pest
<?php

test('interacting with headers', function () {
    $response = $this->withHeaders([
        'X-Header' => 'Value',
    ])->post('/user', ['name' => 'Sally']);

    $response->assertStatus(201);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic functional test example.
     */
    public function test_interacting_with_headers(): void
    {
        $response = $this->withHeaders([
            'X-Header' => 'Value',
        ])->post('/user', ['name' => 'Sally']);

        $response->assertStatus(201);
    }
}
```

<a name="cookies"></a>
### Cookies

Você pode usar os métodos `withCookie` ou `withCookies` para definir valores de cookie antes de fazer uma requisição. O método `withCookie` aceita o nome e o valor de um cookie como seus dois argumentos, enquanto o método `withCookies` aceita um array de pares nome / valor:

```php tab=Pest
<?php

test('interacting with cookies', function () {
    $response = $this->withCookie('color', 'blue')->get('/');

    $response = $this->withCookies([
        'color' => 'blue',
        'name' => 'Taylor',
    ])->get('/');

    //
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_interacting_with_cookies(): void
    {
        $response = $this->withCookie('color', 'blue')->get('/');

        $response = $this->withCookies([
            'color' => 'blue',
            'name' => 'Taylor',
        ])->get('/');

        //
    }
}
```

<a name="session-and-authentication"></a>
### Sessão / Autenticação

O Laravel fornece várias funções auxiliares para interagir com a sessão durante os testes HTTP. Primeiro, você pode definir os dados da sessão como um array fornecido usando o método `withSession`. Isso é útil para carregar a sessão com dados antes de emitir uma requisição para a sua aplicação:

```php tab=Pest
<?php

test('interacting with the session', function () {
    $response = $this->withSession(['banned' => false])->get('/');

    //
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_interacting_with_the_session(): void
    {
        $response = $this->withSession(['banned' => false])->get('/');

        //
    }
}
```

A sessão do Laravel normalmente é usada para manter o estado do usuário atualmente autenticado. Portanto, o método auxiliar `actingAs` fornece uma maneira simples de autenticar um usuário informado como o usuário atual. Por exemplo, podemos usar um [model factory](/docs/{{version}}/eloquent-factories) para gerar e autenticar um usuário:

```php tab=Pest
<?php

use App\Models\User;

test('an action that requires authentication', function () {
    $user = User::factory()->create();

    $response = $this->actingAs($user)
        ->withSession(['banned' => false])
        ->get('/');

    //
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Models\User;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_an_action_that_requires_authentication(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)
            ->withSession(['banned' => false])
            ->get('/');

        //
    }
}
```

Você também pode especificar qual guard deve ser usado para autenticar o usuário informado passando o nome do guard como segundo argumento do método `actingAs`. O guard fornecido ao método `actingAs` também se tornará o guard padrão durante o teste:

```php
$this->actingAs($user, 'web');
```

Se você quiser garantir que a requisição não esteja autenticada, pode usar o método `actingAsGuest`:

```php
$this->actingAsGuest();
```

<a name="debugging-responses"></a>
### Depurando Respostas

Depois de fazer uma requisição de teste para a sua aplicação, os métodos `dump`, `dumpHeaders` e `dumpSession` podem ser usados para examinar e depurar o conteúdo da resposta:

```php tab=Pest
<?php

test('basic test', function () {
    $response = $this->get('/');

    $response->dump();
    $response->dumpHeaders();
    $response->dumpSession();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_basic_test(): void
    {
        $response = $this->get('/');

        $response->dump();
        $response->dumpHeaders();
        $response->dumpSession();
    }
}
```

Alternativamente, você pode usar os métodos `dd`, `ddHeaders`, `ddBody`, `ddJson` e `ddSession` para exibir informações sobre a resposta e então interromper a execução:

```php tab=Pest
<?php

test('basic test', function () {
    $response = $this->get('/');

    $response->dd();
    $response->ddHeaders();
    $response->ddBody();
    $response->ddJson();
    $response->ddSession();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_basic_test(): void
    {
        $response = $this->get('/');

        $response->dd();
        $response->ddHeaders();
        $response->ddBody();
        $response->ddJson();
        $response->ddSession();
    }
}
```

<a name="exception-handling"></a>
### Tratamento de Exceções

Às vezes, você pode precisar testar se a sua aplicação lança uma exceção específica. Para isso, você pode "simular" o manipulador de exceções por meio da facade `Exceptions`. Depois que o manipulador de exceções for simulado, você pode utilizar os métodos `assertReported` e `assertNotReported` para fazer asserções sobre as exceções lançadas durante a requisição:

```php tab=Pest
<?php

use App\Exceptions\InvalidOrderException;
use Illuminate\Support\Facades\Exceptions;

test('exception is thrown', function () {
    Exceptions::fake();

    $response = $this->get('/order/1');

    // Assert an exception was thrown...
    Exceptions::assertReported(InvalidOrderException::class);

    // Assert against the exception...
    Exceptions::assertReported(function (InvalidOrderException $e) {
        return $e->getMessage() === 'The order was invalid.';
    });
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Exceptions\InvalidOrderException;
use Illuminate\Support\Facades\Exceptions;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_exception_is_thrown(): void
    {
        Exceptions::fake();

        $response = $this->get('/');

        // Assert an exception was thrown...
        Exceptions::assertReported(InvalidOrderException::class);

        // Assert against the exception...
        Exceptions::assertReported(function (InvalidOrderException $e) {
            return $e->getMessage() === 'The order was invalid.';
        });
    }
}
```

Os métodos `assertNotReported` e `assertNothingReported` podem ser usados para afirmar que uma exceção informada não foi lançada durante a requisição ou que nenhuma exceção foi lançada:

```php
Exceptions::assertNotReported(InvalidOrderException::class);

Exceptions::assertNothingReported();
```

Você pode desativar completamente o tratamento de exceções para uma determinada requisição invocando o método `withoutExceptionHandling` antes de fazer a sua requisição:

```php
$response = $this->withoutExceptionHandling()->get('/');
```

Além disso, se você quiser garantir que a sua aplicação não esteja utilizando recursos descontinuados pela linguagem PHP ou pelas bibliotecas que a sua aplicação está usando, você pode invocar o método `withoutDeprecationHandling` antes de fazer a sua requisição. Quando o tratamento de descontinuação é desativado, os avisos de descontinuação serão convertidos em exceções, fazendo com que o seu teste falhe:

```php
$response = $this->withoutDeprecationHandling()->get('/');
```

O método `assertThrows` pode ser usado para afirmar que o código dentro de uma closure informada lança uma exceção do tipo especificado:

```php
$this->assertThrows(
    fn () => (new ProcessOrder)->execute(),
    OrderInvalid::class
);
```

Se você quiser inspecionar e fazer asserções sobre a exceção lançada, pode fornecer uma closure como segundo argumento do método `assertThrows`:

```php
$this->assertThrows(
    fn () => (new ProcessOrder)->execute(),
    fn (OrderInvalid $e) => $e->orderId() === 123
);
```

O método `assertDoesntThrow` pode ser usado para afirmar que o código dentro de uma closure não lança nenhuma exceção:

```php
$this->assertDoesntThrow(fn () => (new ProcessOrder)->execute());
```

<a name="testing-json-apis"></a>
## Testando APIs JSON

O Laravel também fornece várias funções auxiliares para testar APIs JSON e suas respostas. Por exemplo, os métodos `json`, `getJson`, `postJson`, `putJson`, `patchJson`, `deleteJson` e `optionsJson` podem ser usados para emitir requisições JSON com vários verbos HTTP. Você também pode passar facilmente dados e cabeçalhos para esses métodos. Para começar, vamos escrever um teste para fazer uma requisição `POST` para `/api/user` e afirmar que os dados JSON esperados foram retornados:

```php tab=Pest
<?php

test('making an api request', function () {
    $response = $this->postJson('/api/user', ['name' => 'Sally']);

    $response
        ->assertStatus(201)
        ->assertJson([
            'created' => true,
        ]);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic functional test example.
     */
    public function test_making_an_api_request(): void
    {
        $response = $this->postJson('/api/user', ['name' => 'Sally']);

        $response
            ->assertStatus(201)
            ->assertJson([
                'created' => true,
            ]);
    }
}
```

Além disso, os dados da resposta JSON podem ser acessados como variáveis de array na resposta, o que torna conveniente inspecionar os valores individuais retornados dentro de uma resposta JSON:

```php tab=Pest
expect($response['created'])->toBeTrue();
```

```php tab=PHPUnit
$this->assertTrue($response['created']);
```

> [!NOTE]
> O método `assertJson` converte a resposta em um array para verificar se o array informado existe dentro da resposta JSON retornada pela aplicação. Portanto, se houver outras propriedades na resposta JSON, este teste ainda passará, desde que o fragmento informado esteja presente.

<a name="verifying-exact-match"></a>
#### Afirmando Correspondências Exatas de JSON

Como mencionado anteriormente, o método `assertJson` pode ser usado para afirmar que um fragmento de JSON existe dentro da resposta JSON. Se você quiser verificar se um array informado **corresponde exatamente** ao JSON retornado pela sua aplicação, deve usar o método `assertExactJson`:

```php tab=Pest
<?php

test('asserting an exact json match', function () {
    $response = $this->postJson('/user', ['name' => 'Sally']);

    $response
        ->assertStatus(201)
        ->assertExactJson([
            'created' => true,
        ]);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic functional test example.
     */
    public function test_asserting_an_exact_json_match(): void
    {
        $response = $this->postJson('/user', ['name' => 'Sally']);

        $response
            ->assertStatus(201)
            ->assertExactJson([
                'created' => true,
            ]);
    }
}
```

<a name="verifying-json-paths"></a>
#### Afirmando Caminhos JSON

Se você quiser verificar se a resposta JSON contém os dados informados em um caminho especificado, deve usar o método `assertJsonPath`:

```php tab=Pest
<?php

test('asserting a json path value', function () {
    $response = $this->postJson('/user', ['name' => 'Sally']);

    $response
        ->assertStatus(201)
        ->assertJsonPath('team.owner.name', 'Darian');
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic functional test example.
     */
    public function test_asserting_a_json_paths_value(): void
    {
        $response = $this->postJson('/user', ['name' => 'Sally']);

        $response
            ->assertStatus(201)
            ->assertJsonPath('team.owner.name', 'Darian');
    }
}
```

O método `assertJsonPath` também aceita uma closure, que pode ser usada para determinar dinamicamente se a asserção deve passar:

```php
$response->assertJsonPath('team.owner.name', fn (string $name) => strlen($name) >= 3);
```

Se você precisar afirmar vários caminhos JSON de uma vez, pode usar o método `assertJsonPaths`. O valor esperado de cada caminho também pode ser uma closure:

```php
$response->assertJsonPaths([
    'team.owner.name' => 'Darian',
    'team.owner.email' => fn (string $email) => str($email)->is('*@laravel.com'),
    'team.members.0.name' => 'Sally',
]);
```

Você pode usar o método `assertJsonMissingPaths` para afirmar que vários caminhos JSON estão ausentes da resposta:

```php
$response->assertJsonMissingPaths([
    'team.owner.password',
    'team.members.0.api_token',
]);
```

<a name="fluent-json-testing"></a>
### Teste Fluente de JSON

O Laravel também oferece uma maneira elegante de testar com fluência as respostas JSON da sua aplicação. Para começar, passe uma closure ao método `assertJson`. Essa closure será invocada com uma instância de `Illuminate\Testing\Fluent\AssertableJson`, que pode ser usada para fazer asserções sobre o JSON retornado pela sua aplicação. O método `where` pode ser usado para fazer asserções sobre um determinado atributo do JSON, enquanto o método `missing` pode ser usado para afirmar que um determinado atributo está ausente do JSON:

```php tab=Pest
use Illuminate\Testing\Fluent\AssertableJson;

test('fluent json', function () {
    $response = $this->getJson('/users/1');

    $response
        ->assertJson(fn (AssertableJson $json) =>
            $json->where('id', 1)
                ->where('name', 'Victoria Faith')
                ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                ->whereNot('status', 'pending')
                ->missing('password')
                ->etc()
        );
});
```

```php tab=PHPUnit
use Illuminate\Testing\Fluent\AssertableJson;

/**
 * Um exemplo básico de teste funcional
 */
public function test_fluent_json(): void
{
    $response = $this->getJson('/users/1');

    $response
        ->assertJson(fn (AssertableJson $json) =>
            $json->where('id', 1)
                ->where('name', 'Victoria Faith')
                ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                ->whereNot('status', 'pending')
                ->missing('password')
                ->etc()
        );
}
```

#### Compreendendo o Método `etc`

No exemplo acima, você pode ter notado que invocamos o método `etc` no final da nossa cadeia de asserções. Esse método informa ao Laravel que pode haver outros atributos presentes no objeto JSON. Se o método `etc` não for usado, o teste falhará caso existam no objeto JSON outros atributos sobre os quais você não fez asserções.

A intenção por trás desse comportamento é proteger você contra a exposição involuntária de informações confidenciais nas suas respostas JSON, forçando você a fazer explicitamente uma asserção sobre o atributo ou a permitir explicitamente atributos adicionais por meio do método `etc`.

No entanto, você deve estar ciente de que não incluir o método `etc` na sua cadeia de asserções não garante que atributos adicionais não estejam sendo adicionados a arrays aninhados dentro do seu objeto JSON. O método `etc` apenas garante que nenhum atributo adicional exista no nível de aninhamento em que o método `etc` é invocado.

<a name="asserting-json-attribute-presence-and-absence"></a>
#### Afirmando Presença / Ausência de Atributos

Para afirmar que um atributo está presente ou ausente, você pode usar os métodos `has` e `missing`:

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->has('data')
        ->missing('message')
);
```

Além disso, os métodos `hasAll` e `missingAll` permitem afirmar a presença ou ausência de vários atributos simultaneamente:

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->hasAll(['status', 'data'])
        ->missingAll(['message', 'code'])
);
```

Você pode usar o método `hasAny` para determinar se pelo menos um atributo de uma determinada lista está presente:

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->has('status')
        ->hasAny('data', 'message', 'code')
);
```

<a name="asserting-against-json-collections"></a>
#### Afirmando Coleções JSON

Muitas vezes, a sua rota retornará uma resposta JSON que contém vários itens, como vários usuários:

```php
Route::get('/users', function () {
    return User::all();
});
```

Nessas situações, podemos usar o método `has` do objeto JSON fluente para fazer asserções sobre os usuários incluídos na resposta. Por exemplo, vamos afirmar que a resposta JSON contém três usuários. Em seguida, faremos algumas asserções sobre o primeiro usuário da coleção usando o método `first`. O método `first` aceita uma closure que recebe outra string JSON afirmável que podemos usar para fazer asserções sobre o primeiro objeto da coleção JSON:

```php
$response
    ->assertJson(fn (AssertableJson $json) =>
        $json->has(3)
            ->first(fn (AssertableJson $json) =>
                $json->where('id', 1)
                    ->where('name', 'Victoria Faith')
                    ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                    ->missing('password')
                    ->etc()
            )
    );
```

Se você quiser fazer as mesmas asserções sobre cada item de uma coleção JSON, pode usar o método `each`:

```php
$response
  ->assertJson(fn (AssertableJson $json) =>
      $json->has(3)
          ->each(fn (AssertableJson $json) =>
              $json->whereType('id', 'integer')
                  ->whereType('name', 'string')
                  ->whereType('email', 'string')
                  ->missing('password')
                  ->etc()
          )
  );
```

<a name="scoping-json-collection-assertions"></a>
#### Aplicando Escopo a Asserções de Coleções JSON

Às vezes, as rotas da sua aplicação retornarão coleções JSON atribuídas a chaves nomeadas:

```php
Route::get('/users', function () {
    return [
        'meta' => [...],
        'users' => User::all(),
    ];
});
```

Ao testar essas rotas, você pode usar o método `has` para fazer asserções sobre o número de itens na coleção. Além disso, você pode usar o método `has` para aplicar escopo a uma cadeia de asserções:

```php
$response
    ->assertJson(fn (AssertableJson $json) =>
        $json->has('meta')
            ->has('users', 3)
            ->has('users.0', fn (AssertableJson $json) =>
                $json->where('id', 1)
                    ->where('name', 'Victoria Faith')
                    ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                    ->missing('password')
                    ->etc()
            )
    );
```

No entanto, em vez de fazer duas chamadas separadas ao método `has` para fazer asserções sobre a coleção `users`, você pode fazer uma única chamada que fornece uma closure como seu terceiro parâmetro. Ao fazer isso, a closure será invocada automaticamente e delimitada ao primeiro item da coleção:

```php
$response
    ->assertJson(fn (AssertableJson $json) =>
        $json->has('meta')
            ->has('users', 3, fn (AssertableJson $json) =>
                $json->where('id', 1)
                    ->where('name', 'Victoria Faith')
                    ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                    ->missing('password')
                    ->etc()
            )
    );
```

<a name="asserting-json-types"></a>
#### Afirmando Tipos JSON

Você pode querer apenas afirmar que as propriedades na resposta JSON são de um determinado tipo. A classe `Illuminate\Testing\Fluent\AssertableJson` fornece os métodos `whereType` e `whereAllType` para fazer exatamente isso:

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->whereType('id', 'integer')
        ->whereAllType([
            'users.0.name' => 'string',
            'meta' => 'array'
        ])
);
```

Você pode especificar vários tipos usando o caractere `|`, ou passando um array de tipos como segundo parâmetro do método `whereType`. A asserção será bem-sucedida se o valor da resposta for qualquer um dos tipos listados:

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->whereType('name', 'string|null')
        ->whereType('id', ['string', 'integer'])
);
```

Os métodos `whereType` e `whereAllType` reconhecem os seguintes tipos: `string`, `integer`, `double`, `boolean`, `array` e `null`.

<a name="testing-file-uploads"></a>
## Testando Uploads de Arquivo

A classe `Illuminate\Http\UploadedFile` fornece um método `fake` que pode ser usado para gerar arquivos ou imagens fictícios para teste. Isso, combinado com o método `fake` da facade `Storage`, simplifica muito o teste de uploads de arquivo. Por exemplo, você pode combinar esses dois recursos para testar facilmente um formulário de upload de avatar:

```php tab=Pest
<?php

use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;

test('avatars can be uploaded', function () {
    Storage::fake('avatars');

    $file = UploadedFile::fake()->image('avatar.jpg');

    $response = $this->post('/avatar', [
        'avatar' => $file,
    ]);

    Storage::disk('avatars')->assertExists($file->hashName());
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_avatars_can_be_uploaded(): void
    {
        Storage::fake('avatars');

        $file = UploadedFile::fake()->image('avatar.jpg');

        $response = $this->post('/avatar', [
            'avatar' => $file,
        ]);

        Storage::disk('avatars')->assertExists($file->hashName());
    }
}
```

Se você quiser afirmar que um arquivo informado não existe, pode usar o método `assertMissing` fornecido pela facade `Storage`:

```php
Storage::fake('avatars');

// ...

Storage::disk('avatars')->assertMissing('missing.jpg');
```

<a name="fake-file-customization"></a>
#### Personalizando Arquivos Simulados

Ao criar arquivos usando o método `fake` fornecido pela classe `UploadedFile`, você pode especificar a largura, a altura e o tamanho da imagem (em kilobytes) para testar melhor as regras de validação da sua aplicação:

```php
UploadedFile::fake()->image('avatar.jpg', $width, $height)->size(100);
```

Além de criar imagens, você pode criar arquivos de qualquer outro tipo usando o método `create`:

```php
UploadedFile::fake()->create('document.pdf', $sizeInKilobytes);
```

Se necessário, você pode passar um argumento `$mimeType` ao método para definir explicitamente o tipo MIME que deve ser retornado pelo arquivo:

```php
UploadedFile::fake()->create(
    'document.pdf', $sizeInKilobytes, 'application/pdf'
);
```

<a name="testing-views"></a>
## Testando Views

O Laravel também permite renderizar uma view sem fazer uma requisição HTTP simulada para a aplicação. Para isso, você pode chamar o método `view` dentro do seu teste. O método `view` aceita o nome da view e um array opcional de dados. O método retorna uma instância de `Illuminate\Testing\TestView`, que oferece vários métodos para fazer asserções sobre o conteúdo da view de forma conveniente:

```php tab=Pest
<?php

test('a welcome view can be rendered', function () {
    $view = $this->view('welcome', ['name' => 'Taylor']);

    $view->assertSee('Taylor');
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_a_welcome_view_can_be_rendered(): void
    {
        $view = $this->view('welcome', ['name' => 'Taylor']);

        $view->assertSee('Taylor');
    }
}
```

A classe `TestView` fornece os seguintes métodos de asserção: `assertSee`, `assertSeeHtml`, `assertSeeHtmlInOrder`, `assertSeeInOrder`, `assertSeeText`, `assertSeeTextInOrder`, `assertDontSee`, `assertDontSeeHtml` e `assertDontSeeText`.

Se necessário, você pode obter o conteúdo bruto e renderizado da view convertendo a instância de `TestView` em uma string:

```php
$contents = (string) $this->view('welcome');
```

<a name="sharing-errors"></a>
#### Compartilhando Erros

Algumas views podem depender de erros compartilhados no [error bag global fornecido pelo Laravel](/docs/{{version}}/validation#quick-displaying-the-validation-errors). Para hidratar o error bag com mensagens de erro, você pode usar o método `withViewErrors`:

```php
$view = $this->withViewErrors([
    'name' => ['Please provide a valid name.']
])->view('form');

$view->assertSee('Please provide a valid name.');
```

<a name="rendering-blade-and-components"></a>
### Renderizando Blade e Componentes

Se necessário, você pode usar o método `blade` para avaliar e renderizar uma string [Blade](/docs/{{version}}/blade) bruta. Assim como o método `view`, o método `blade` retorna uma instância de `Illuminate\Testing\TestView`:

```php
$view = $this->blade(
    '<x-component :name="$name" />',
    ['name' => 'Taylor']
);

$view->assertSee('Taylor');
```

Você pode usar o método `component` para avaliar e renderizar um [componente Blade](/docs/{{version}}/blade#components). O método `component` retorna uma instância de `Illuminate\Testing\TestComponent`:

```php
$view = $this->component(Profile::class, ['name' => 'Taylor']);

$view->assertSee('Taylor');
```

<a name="caching-routes"></a>
## Cacheando Rotas

Antes de um teste ser executado, o Laravel inicializa uma nova instância da aplicação, incluindo a coleta de todas as rotas definidas. Se as suas aplicações tiverem muitos arquivos de rota, você pode adicionar a trait `Illuminate\Foundation\Testing\WithCachedRoutes` aos seus casos de teste. Nos testes que usam essa trait, as rotas são construídas uma vez e armazenadas em memória, o que significa que o processo de coleta de rotas é executado apenas uma vez para todos os testes da sua suíte:

```php tab=Pest
<?php

use App\Http\Controllers\UserController;
use Illuminate\Foundation\Testing\WithCachedRoutes;

pest()->use(WithCachedRoutes::class);

test('basic example', function () {
    $this->get(action([UserController::class, 'index']));

    // ...
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Http\Controllers\UserController;
use Illuminate\Foundation\Testing\WithCachedRoutes;
use Tests\TestCase;

class BasicTest extends TestCase
{
    use WithCachedRoutes;

    /**
     * A basic functional test example.
     */
    public function test_basic_example(): void
    {
        $response = $this->get(action([UserController::class, 'index']));

        // ...
    }
}
```

<a name="available-assertions"></a>
## Asserções Disponíveis

<a name="response-assertions"></a>
### Asserções de Resposta

A classe `Illuminate\Testing\TestResponse` do Laravel fornece uma variedade de métodos de asserção personalizados que você pode utilizar ao testar a sua aplicação. Essas asserções podem ser acessadas na resposta retornada pelos métodos de teste `json`, `get`, `post`, `put` e `delete`:

<style>
    .collection-method-list > p {
        columns: 14.4em 2; -moz-columns: 14.4em 2; -webkit-columns: 14.4em 2;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }
</style>

<div class="collection-method-list" markdown="1">

[assertAccepted](#assert-accepted)
[assertBadRequest](#assert-bad-request)
[assertClientError](#assert-client-error)
[assertConflict](#assert-conflict)
[assertCookie](#assert-cookie)
[assertCookieExpired](#assert-cookie-expired)
[assertCookieNotExpired](#assert-cookie-not-expired)
[assertCookieMissing](#assert-cookie-missing)
[assertCreated](#assert-created)
[assertDontSee](#assert-dont-see)
[assertDontSeeHtml](#assert-dont-see-html)
[assertDontSeeText](#assert-dont-see-text)
[assertDownload](#assert-download)
[assertExactJson](#assert-exact-json)
[assertExactJsonStructure](#assert-exact-json-structure)
[assertFailedDependency](#assert-failed-dependency)
[assertForbidden](#assert-forbidden)
[assertFound](#assert-found)
[assertGone](#assert-gone)
[assertHeader](#assert-header)
[assertHeaderContains](#assert-header-contains)
[assertHeaderMissing](#assert-header-missing)
[assertInternalServerError](#assert-internal-server-error)
[assertJson](#assert-json)
[assertJsonCount](#assert-json-count)
[assertJsonFragment](#assert-json-fragment)
[assertJsonIsArray](#assert-json-is-array)
[assertJsonIsObject](#assert-json-is-object)
[assertJsonMissing](#assert-json-missing)
[assertJsonMissingExact](#assert-json-missing-exact)
[assertJsonMissingValidationErrors](#assert-json-missing-validation-errors)
[assertJsonPath](#assert-json-path)
[assertJsonPaths](#assert-json-paths)
[assertJsonMissingPath](#assert-json-missing-path)
[assertJsonMissingPaths](#assert-json-missing-paths)
[assertJsonStructure](#assert-json-structure)
[assertJsonValidationErrors](#assert-json-validation-errors)
[assertJsonValidationErrorFor](#assert-json-validation-error-for)
[assertLocation](#assert-location)
[assertMethodNotAllowed](#assert-method-not-allowed)
[assertMovedPermanently](#assert-moved-permanently)
[assertContent](#assert-content)
[assertNoContent](#assert-no-content)
[assertStreamed](#assert-streamed)
[assertNotStreamed](#assert-not-streamed)
[assertStreamedContent](#assert-streamed-content)
[assertStreamedJsonContent](#assert-streamed-json-content)
[assertNotFound](#assert-not-found)
[assertOk](#assert-ok)
[assertPaymentRequired](#assert-payment-required)
[assertPlainCookie](#assert-plain-cookie)
[assertRedirect](#assert-redirect)
[assertRedirectBack](#assert-redirect-back)
[assertRedirectBackWithErrors](#assert-redirect-back-with-errors)
[assertRedirectBackWithoutErrors](#assert-redirect-back-without-errors)
[assertRedirectContains](#assert-redirect-contains)
[assertRedirectToAction](#assert-redirect-to-action)
[assertRedirectToRoute](#assert-redirect-to-route)
[assertRedirectToSignedRoute](#assert-redirect-to-signed-route)
[assertRequestTimeout](#assert-request-timeout)
[assertSee](#assert-see)
[assertSeeHtml](#assert-see-html)
[assertSeeHtmlInOrder](#assert-see-html-in-order)
[assertSeeInOrder](#assert-see-in-order)
[assertSeeText](#assert-see-text)
[assertSeeTextInOrder](#assert-see-text-in-order)
[assertServerError](#assert-server-error)
[assertServiceUnavailable](#assert-service-unavailable)
[assertSessionHas](#assert-session-has)
[assertSessionHasInput](#assert-session-has-input)
[assertSessionHasAll](#assert-session-has-all)
[assertSessionHasErrors](#assert-session-has-errors)
[assertSessionHasErrorsIn](#assert-session-has-errors-in)
[assertSessionHasNoErrors](#assert-session-has-no-errors)
[assertSessionDoesntHaveErrors](#assert-session-doesnt-have-errors)
[assertSessionMissing](#assert-session-missing)
[assertSessionMissingInput](#assert-session-missing-input)
[assertStatus](#assert-status)
[assertSuccessful](#assert-successful)
[assertTooManyRequests](#assert-too-many-requests)
[assertUnauthorized](#assert-unauthorized)
[assertUnprocessable](#assert-unprocessable)
[assertUnsupportedMediaType](#assert-unsupported-media-type)
[assertValid](#assert-valid)
[assertInvalid](#assert-invalid)
[assertViewHas](#assert-view-has)
[assertViewHasAll](#assert-view-has-all)
[assertViewIs](#assert-view-is)
[assertViewMissing](#assert-view-missing)

</div>

<a name="assert-accepted"></a>
#### assertAccepted

Afirme que a resposta tem um código de status HTTP 202 (Accepted):

```php
$response->assertAccepted();
```

<a name="assert-bad-request"></a>
#### assertBadRequest

Afirme que a resposta tem um código de status HTTP bad request (400):

```php
$response->assertBadRequest();
```

<a name="assert-client-error"></a>
#### assertClientError

Afirme que a resposta tem um código de status HTTP de erro do cliente (>= 400, < 500):

```php
$response->assertClientError();
```

<a name="assert-conflict"></a>
#### assertConflict

Afirme que a resposta tem um código de status HTTP conflict (409):

```php
$response->assertConflict();
```

<a name="assert-cookie"></a>
#### assertCookie

Afirme que a resposta contém o cookie informado:

```php
$response->assertCookie($cookieName, $value = null);
```

<a name="assert-cookie-expired"></a>
#### assertCookieExpired

Afirme que a resposta contém o cookie informado e que ele está expirado:

```php
$response->assertCookieExpired($cookieName);
```

<a name="assert-cookie-not-expired"></a>
#### assertCookieNotExpired

Afirme que a resposta contém o cookie informado e que ele não está expirado:

```php
$response->assertCookieNotExpired($cookieName);
```

<a name="assert-cookie-missing"></a>
#### assertCookieMissing

Afirme que a resposta não contém o cookie informado:

```php
$response->assertCookieMissing($cookieName);
```

<a name="assert-created"></a>
#### assertCreated

Afirme que a resposta tem um código de status HTTP 201:

```php
$response->assertCreated();
```

<a name="assert-dont-see"></a>
#### assertDontSee

Afirme que a string informada não está contida na resposta retornada pela aplicação. Essa asserção escapará automaticamente a string informada, a menos que você passe um segundo argumento `false`:

```php
$response->assertDontSee($value, $escape = true);
```

<a name="assert-dont-see-html"></a>
#### assertDontSeeHtml

Afirme que a string HTML informada não está contida na resposta retornada pela aplicação. Essa asserção é um alias de `assertDontSee` com seu argumento de escape definido como `false`:

```php
$response->assertDontSeeHtml($value);
```

<a name="assert-dont-see-text"></a>
#### assertDontSeeText

Afirme que a string informada não está contida no texto da resposta. Essa asserção escapará automaticamente a string informada, a menos que você passe um segundo argumento `false`. Este método passará o conteúdo da resposta para a função PHP `strip_tags` antes de fazer a asserção:

```php
$response->assertDontSeeText($value, $escape = true);
```

<a name="assert-download"></a>
#### assertDownload

Afirme que a resposta é um "download". Normalmente, isso significa que a rota invocada que retornou a resposta retornou uma resposta `Response::download`, `BinaryFileResponse` ou `Storage::download`:

```php
$response->assertDownload();
```

Se desejar, você pode afirmar que o arquivo baixável recebeu um determinado nome de arquivo:

```php
$response->assertDownload('image.jpg');
```

<a name="assert-exact-json"></a>
#### assertExactJson

Afirme que a resposta contém uma correspondência exata dos dados JSON informados:

```php
$response->assertExactJson(array $data);
```

<a name="assert-exact-json-structure"></a>
#### assertExactJsonStructure

Afirme que a resposta contém uma correspondência exata da estrutura JSON informada:

```php
$response->assertExactJsonStructure(array $data);
```

Este método é uma variante mais rigorosa de [assertJsonStructure](#assert-json-structure). Diferentemente de `assertJsonStructure`, este método falhará se a resposta contiver qualquer chave que não esteja explicitamente incluída na estrutura JSON esperada.

<a name="assert-failed-dependency"></a>
#### assertFailedDependency

Afirme que a resposta tem um código de status HTTP failed dependency (424):

```php
$response->assertFailedDependency();
```

<a name="assert-forbidden"></a>
#### assertForbidden

Afirme que a resposta tem um código de status HTTP forbidden (403):

```php
$response->assertForbidden();
```

<a name="assert-found"></a>
#### assertFound

Afirme que a resposta tem um código de status HTTP found (302):

```php
$response->assertFound();
```

<a name="assert-gone"></a>
#### assertGone

Afirme que a resposta tem um código de status HTTP gone (410):

```php
$response->assertGone();
```

<a name="assert-header"></a>
#### assertHeader

Afirme que o cabeçalho e o valor informados estão presentes na resposta:

```php
$response->assertHeader($headerName, $value = null);
```

<a name="assert-header-contains"></a>
#### assertHeaderContains

Afirme que o cabeçalho informado contém um determinado valor de substring:

```php
$response->assertHeaderContains($headerName, $value);
```

<a name="assert-header-missing"></a>
#### assertHeaderMissing

Afirme que o cabeçalho informado não está presente na resposta:

```php
$response->assertHeaderMissing($headerName);
```

<a name="assert-internal-server-error"></a>
#### assertInternalServerError

Afirme que a resposta tem um código de status HTTP "Internal Server Error" (500):

```php
$response->assertInternalServerError();
```

<a name="assert-json"></a>
#### assertJson

Afirme que a resposta contém os dados JSON informados:

```php
$response->assertJson(array $data, $strict = false);
```

O método `assertJson` converte a resposta em um array para verificar se o array informado existe dentro da resposta JSON retornada pela aplicação. Portanto, se houver outras propriedades na resposta JSON, este teste ainda passará, desde que o fragmento informado esteja presente.

<a name="assert-json-count"></a>
#### assertJsonCount

Afirme que o JSON da resposta tem um array com o número esperado de itens na chave informada:

```php
$response->assertJsonCount($count, $key = null);
```

<a name="assert-json-fragment"></a>
#### assertJsonFragment

Afirme que a resposta contém os dados JSON informados em qualquer lugar da resposta:

```php
Route::get('/users', function () {
    return [
        'users' => [
            [
                'name' => 'Taylor Otwell',
            ],
        ],
    ];
});

$response->assertJsonFragment(['name' => 'Taylor Otwell']);
```

<a name="assert-json-is-array"></a>
#### assertJsonIsArray

Afirme que o JSON da resposta é um array:

```php
$response->assertJsonIsArray();
```

<a name="assert-json-is-object"></a>
#### assertJsonIsObject

Afirme que o JSON da resposta é um objeto:

```php
$response->assertJsonIsObject();
```

<a name="assert-json-missing"></a>
#### assertJsonMissing

Afirme que a resposta não contém os dados JSON informados:

```php
$response->assertJsonMissing(array $data);
```

<a name="assert-json-missing-exact"></a>
#### assertJsonMissingExact

Afirme que a resposta não contém os dados JSON exatos:

```php
$response->assertJsonMissingExact(array $data);
```

<a name="assert-json-missing-validation-errors"></a>
#### assertJsonMissingValidationErrors

Afirme que a resposta não tem erros de validação JSON para as chaves informadas:

```php
$response->assertJsonMissingValidationErrors($keys);
```

> [!NOTE]
> O método mais genérico [assertValid](#assert-valid) pode ser usado para afirmar que uma resposta não tem erros de validação retornados como JSON **e** que nenhum erro foi enviado em flash para o armazenamento da sessão.

<a name="assert-json-path"></a>
#### assertJsonPath

Afirme que a resposta contém os dados informados no caminho especificado:

```php
$response->assertJsonPath($path, $expectedValue);
```

Por exemplo, se a seguinte resposta JSON for retornada pela sua aplicação:

```json
{
    "user": {
        "name": "Steve Schoger"
    }
}
```

Você pode afirmar que a propriedade `name` do objeto `user` corresponde a um valor informado assim:

```php
$response->assertJsonPath('user.name', 'Steve Schoger');
```

<a name="assert-json-paths"></a>
#### assertJsonPaths

Afirme que a resposta contém os dados informados nos caminhos especificados:

```php
$response->assertJsonPaths(array $paths);
```

Por exemplo, você pode afirmar vários valores dentro da resposta de uma vez:

```php
$response->assertJsonPaths([
    'user.name' => 'Steve Schoger',
    'user.email' => fn (string $email) => str($email)->endsWith('@laravel.com'),
]);
```

<a name="assert-json-missing-path"></a>
#### assertJsonMissingPath

Afirme que a resposta não contém o caminho informado:

```php
$response->assertJsonMissingPath($path);
```

Por exemplo, se a seguinte resposta JSON for retornada pela sua aplicação:

```json
{
    "user": {
        "name": "Steve Schoger"
    }
}
```

Você pode afirmar que ela não contém a propriedade `email` do objeto `user`:

```php
$response->assertJsonMissingPath('user.email');
```

<a name="assert-json-missing-paths"></a>
#### assertJsonMissingPaths

Afirme que a resposta não contém os caminhos informados:

```php
$response->assertJsonMissingPaths($paths);
```

Por exemplo, você pode afirmar que vários caminhos estão ausentes da resposta:

```php
$response->assertJsonMissingPaths([
    'user.email',
    'user.password',
]);
```

<a name="assert-json-structure"></a>
#### assertJsonStructure

Afirme que a resposta tem uma estrutura JSON informada:

```php
$response->assertJsonStructure(array $structure);
```

Por exemplo, se a resposta JSON retornada pela sua aplicação contiver os seguintes dados:

```json
{
    "user": {
        "name": "Steve Schoger"
    }
}
```

Você pode afirmar que a estrutura JSON corresponde às suas expectativas assim:

```php
$response->assertJsonStructure([
    'user' => [
        'name',
    ]
]);
```

Às vezes, as respostas JSON retornadas pela sua aplicação podem conter arrays de objetos:

```json
{
    "user": [
        {
            "name": "Steve Schoger",
            "age": 55,
            "location": "Earth"
        },
        {
            "name": "Mary Schoger",
            "age": 60,
            "location": "Earth"
        }
    ]
}
```

Nessa situação, você pode usar o caractere `*` para fazer asserções sobre a estrutura de todos os objetos no array:

```php
$response->assertJsonStructure([
    'user' => [
        '*' => [
             'name',
             'age',
             'location'
        ]
    ]
]);
```

<a name="assert-json-validation-errors"></a>
#### assertJsonValidationErrors

Afirme que a resposta tem os erros de validação JSON informados para as chaves informadas. Este método deve ser usado ao fazer asserções sobre respostas em que os erros de validação são retornados como uma estrutura JSON em vez de serem enviados em flash para a sessão:

```php
$response->assertJsonValidationErrors(array $data, $responseKey = 'errors');
```

> [!NOTE]
> O método mais genérico [assertInvalid](#assert-invalid) pode ser usado para afirmar que uma resposta tem erros de validação retornados como JSON **ou** que erros foram enviados em flash para o armazenamento da sessão.

<a name="assert-json-validation-error-for"></a>
#### assertJsonValidationErrorFor

Afirme que a resposta tem quaisquer erros de validação JSON para a chave informada:

```php
$response->assertJsonValidationErrorFor(string $key, $responseKey = 'errors');
```

<a name="assert-method-not-allowed"></a>
#### assertMethodNotAllowed

Afirme que a resposta tem um código de status HTTP method not allowed (405):

```php
$response->assertMethodNotAllowed();
```

<a name="assert-moved-permanently"></a>
#### assertMovedPermanently

Afirme que a resposta tem um código de status HTTP moved permanently (301):

```php
$response->assertMovedPermanently();
```

<a name="assert-location"></a>
#### assertLocation

Afirme que a resposta tem o valor de URI informado no cabeçalho `Location`:

```php
$response->assertLocation($uri);
```

<a name="assert-content"></a>
#### assertContent

Afirme que a string informada corresponde ao conteúdo da resposta:

```php
$response->assertContent($value);
```

<a name="assert-no-content"></a>
#### assertNoContent

Afirme que a resposta tem o código de status HTTP informado e nenhum conteúdo:

```php
$response->assertNoContent($status = 204);
```

<a name="assert-streamed"></a>
#### assertStreamed

Afirme que a resposta foi enviada em streaming:

```php
$response->assertStreamed();
```

<a name="assert-not-streamed"></a>
#### assertNotStreamed

Afirme que a resposta não foi uma resposta em streaming:

```php
$response->assertNotStreamed();
```

<a name="assert-streamed-content"></a>
#### assertStreamedContent

Afirme que a string informada corresponde ao conteúdo da resposta em streaming:

```php
$response->assertStreamedContent($value);
```

<a name="assert-streamed-json-content"></a>
#### assertStreamedJsonContent

Afirme que os dados informados correspondem ao conteúdo da resposta JSON em streaming:

```php
$response->assertStreamedJsonContent($value);
```

<a name="assert-not-found"></a>
#### assertNotFound

Afirme que a resposta tem um código de status HTTP not found (404):

```php
$response->assertNotFound();
```

<a name="assert-ok"></a>
#### assertOk

Afirme que a resposta tem um código de status HTTP 200:

```php
$response->assertOk();
```

<a name="assert-payment-required"></a>
#### assertPaymentRequired

Afirme que a resposta tem um código de status HTTP payment required (402):

```php
$response->assertPaymentRequired();
```

<a name="assert-plain-cookie"></a>
#### assertPlainCookie

Afirme que a resposta contém o cookie não criptografado informado:

```php
$response->assertPlainCookie($cookieName, $value = null);
```

<a name="assert-redirect"></a>
#### assertRedirect

Afirme que a resposta é um redirecionamento para o URI informado:

```php
$response->assertRedirect($uri = null);
```

<a name="assert-redirect-back"></a>
#### assertRedirectBack

Afirme se a resposta está redirecionando de volta para a página anterior:

```php
$response->assertRedirectBack();
```

<a name="assert-redirect-back-with-errors"></a>
#### assertRedirectBackWithErrors

Afirme se a resposta está redirecionando de volta para a página anterior e a [sessão tem os erros informados](#assert-session-has-errors):

```php
$response->assertRedirectBackWithErrors(
    array $keys = [], $format = null, $errorBag = 'default'
);
```

<a name="assert-redirect-back-without-errors"></a>
#### assertRedirectBackWithoutErrors

Afirme se a resposta está redirecionando de volta para a página anterior e a sessão não contém nenhuma mensagem de erro:

```php
$response->assertRedirectBackWithoutErrors();
```

<a name="assert-redirect-contains"></a>
#### assertRedirectContains

Afirme se a resposta está redirecionando para um URI que contém a string informada:

```php
$response->assertRedirectContains($string);
```

<a name="assert-redirect-to-action"></a>
#### assertRedirectToAction

Afirme que a resposta é um redirecionamento para a [ação do controlador](/docs/{{version}}/controllers) informada:

```php
$response->assertRedirectToAction($name, parameters: []);
```

<a name="assert-redirect-to-route"></a>
#### assertRedirectToRoute

Afirme que a resposta é um redirecionamento para a [rota nomeada](/docs/{{version}}/routing#named-routes) informada:

```php
$response->assertRedirectToRoute($name, $parameters = []);
```

<a name="assert-redirect-to-signed-route"></a>
#### assertRedirectToSignedRoute

Afirme que a resposta é um redirecionamento para a [rota assinada](/docs/{{version}}/urls#signed-urls) informada:

```php
$response->assertRedirectToSignedRoute($name = null, $parameters = []);
```

<a name="assert-request-timeout"></a>
#### assertRequestTimeout

Afirme que a resposta tem um código de status HTTP request timeout (408):

```php
$response->assertRequestTimeout();
```

<a name="assert-see"></a>
#### assertSee

Afirme que a string informada está contida na resposta. Essa asserção escapará automaticamente a string informada, a menos que você passe um segundo argumento `false`:

```php
$response->assertSee($value, $escape = true);
```

<a name="assert-see-html"></a>
#### assertSeeHtml

Afirme que a string HTML informada ou um array de strings HTML estão contidos na resposta. Essa asserção é um alias de `assertSee` com seu argumento de escape definido como `false`:

```php
$response->assertSeeHtml($value);
```

<a name="assert-see-html-in-order"></a>
#### assertSeeHtmlInOrder

Afirme que as strings HTML informadas estão contidas em ordem dentro da resposta. Essa asserção é um alias de `assertSeeInOrder` com seu argumento de escape definido como `false`:

```php
$response->assertSeeHtmlInOrder(array $values);
```

<a name="assert-see-in-order"></a>
#### assertSeeInOrder

Afirme que as strings informadas estão contidas em ordem dentro da resposta. Essa asserção escapará automaticamente as strings informadas, a menos que você passe um segundo argumento `false`:

```php
$response->assertSeeInOrder(array $values, $escape = true);
```

<a name="assert-see-text"></a>
#### assertSeeText

Afirme que a string informada está contida no texto da resposta. Essa asserção escapará automaticamente a string informada, a menos que você passe um segundo argumento `false`. O conteúdo da resposta será passado para a função PHP `strip_tags` antes de a asserção ser feita:

```php
$response->assertSeeText($value, $escape = true);
```

<a name="assert-see-text-in-order"></a>
#### assertSeeTextInOrder

Afirme que as strings informadas estão contidas em ordem dentro do texto da resposta. Essa asserção escapará automaticamente as strings informadas, a menos que você passe um segundo argumento `false`. O conteúdo da resposta será passado para a função PHP `strip_tags` antes de a asserção ser feita:

```php
$response->assertSeeTextInOrder(array $values, $escape = true);
```

<a name="assert-server-error"></a>
#### assertServerError

Afirme que a resposta tem um código de status HTTP de erro do servidor (>= 500, < 600):

```php
$response->assertServerError();
```

<a name="assert-service-unavailable"></a>
#### assertServiceUnavailable

Afirme que a resposta tem um código de status HTTP "Service Unavailable" (503):

```php
$response->assertServiceUnavailable();
```

<a name="assert-session-has"></a>
#### assertSessionHas

Afirme que a sessão contém um determinado dado:

```php
$response->assertSessionHas($key, $value = null);
```

Se necessário, uma closure pode ser fornecida como segundo argumento do método `assertSessionHas`. A asserção passará se a closure retornar `true`:

```php
$response->assertSessionHas($key, function (User $value) {
    return $value->name === 'Taylor Otwell';
});
```

<a name="assert-session-has-input"></a>
#### assertSessionHasInput

Afirme que a sessão tem um valor informado no [array de entrada em flash](/docs/{{version}}/responses#redirecting-with-flashed-session-data):

```php
$response->assertSessionHasInput($key, $value = null);
```

Se necessário, uma closure pode ser fornecida como segundo argumento do método `assertSessionHasInput`. A asserção passará se a closure retornar `true`:

```php
use Illuminate\Support\Facades\Crypt;

$response->assertSessionHasInput($key, function (string $value) {
    return Crypt::decryptString($value) === 'secret';
});
```

<a name="assert-session-has-all"></a>
#### assertSessionHasAll

Afirme que a sessão contém um array informado de pares chave / valor:

```php
$response->assertSessionHasAll(array $data);
```

Por exemplo, se a sessão da sua aplicação contiver as chaves `name` e `status`, você pode afirmar que ambas existem e têm os valores especificados assim:

```php
$response->assertSessionHasAll([
    'name' => 'Taylor Otwell',
    'status' => 'active',
]);
```

<a name="assert-session-has-errors"></a>
#### assertSessionHasErrors

Afirme que a sessão contém um erro para as `$keys` informadas. Se `$keys` for um array associativo, afirme que a sessão contém uma mensagem de erro específica (valor) para cada campo (chave). Este método deve ser usado ao testar rotas que enviam erros de validação em flash para a sessão em vez de retorná-los como uma estrutura JSON:

```php
$response->assertSessionHasErrors(
    array $keys = [], $format = null, $errorBag = 'default'
);
```

Por exemplo, para afirmar que os campos `name` e `email` têm mensagens de erro de validação que foram enviadas em flash para a sessão, você pode invocar o método `assertSessionHasErrors` assim:

```php
$response->assertSessionHasErrors(['name', 'email']);
```

Ou, você pode afirmar que um campo informado tem uma mensagem de erro de validação específica:

```php
$response->assertSessionHasErrors([
    'name' => 'The given name was invalid.'
]);
```

> [!NOTE]
> O método mais genérico [assertInvalid](#assert-invalid) pode ser usado para afirmar que uma resposta tem erros de validação retornados como JSON **ou** que erros foram enviados em flash para o armazenamento da sessão.

<a name="assert-session-has-errors-in"></a>
#### assertSessionHasErrorsIn

Afirme que a sessão contém um erro para as `$keys` informadas dentro de um [error bag](/docs/{{version}}/validation#named-error-bags) específico. Se `$keys` for um array associativo, afirme que a sessão contém uma mensagem de erro específica (valor) para cada campo (chave), dentro do error bag:

```php
$response->assertSessionHasErrorsIn($errorBag, $keys = [], $format = null);
```

<a name="assert-session-has-no-errors"></a>
#### assertSessionHasNoErrors

Afirme que a sessão não tem erros de validação:

```php
$response->assertSessionHasNoErrors();
```

<a name="assert-session-doesnt-have-errors"></a>
#### assertSessionDoesntHaveErrors

Afirme que a sessão não tem erros de validação para as chaves informadas:

```php
$response->assertSessionDoesntHaveErrors($keys = [], $format = null, $errorBag = 'default');
```

> [!NOTE]
> O método mais genérico [assertValid](#assert-valid) pode ser usado para afirmar que uma resposta não tem erros de validação retornados como JSON **e** que nenhum erro foi enviado em flash para o armazenamento da sessão.

<a name="assert-session-missing"></a>
#### assertSessionMissing

Afirme que a sessão não contém a chave informada:

```php
$response->assertSessionMissing($key);
```

<a name="assert-session-missing-input"></a>
#### assertSessionMissingInput

Afirme que a sessão está sem a chave de entrada informada no array de entrada em flash:

```php
$response->assertSessionMissingInput($key);
```

<a name="assert-status"></a>
#### assertStatus

Afirme que a resposta tem um código de status HTTP informado:

```php
$response->assertStatus($code);
```

<a name="assert-successful"></a>
#### assertSuccessful

Afirme que a resposta tem um código de status HTTP de sucesso (>= 200 e < 300):

```php
$response->assertSuccessful();
```

<a name="assert-too-many-requests"></a>
#### assertTooManyRequests

Afirme que a resposta tem um código de status HTTP too many requests (429):

```php
$response->assertTooManyRequests();
```

<a name="assert-unauthorized"></a>
#### assertUnauthorized

Afirme que a resposta tem um código de status HTTP unauthorized (401):

```php
$response->assertUnauthorized();
```

<a name="assert-unprocessable"></a>
#### assertUnprocessable

Afirme que a resposta tem um código de status HTTP unprocessable entity (422):

```php
$response->assertUnprocessable();
```

<a name="assert-unsupported-media-type"></a>
#### assertUnsupportedMediaType

Afirme que a resposta tem um código de status HTTP unsupported media type (415):

```php
$response->assertUnsupportedMediaType();
```

<a name="assert-valid"></a>
#### assertValid

Afirme que a resposta não tem erros de validação para as chaves informadas. Este método pode ser usado para fazer asserções sobre respostas em que os erros de validação são retornados como uma estrutura JSON ou em que os erros de validação foram enviados em flash para a sessão:

```php
// Assert that no validation errors are present...
$response->assertValid();

// Assert that the given keys do not have validation errors...
$response->assertValid(['name', 'email']);
```

<a name="assert-invalid"></a>
#### assertInvalid

Afirme que a resposta tem erros de validação para as chaves informadas. Este método pode ser usado para fazer asserções sobre respostas em que os erros de validação são retornados como uma estrutura JSON ou em que os erros de validação foram enviados em flash para a sessão:

```php
$response->assertInvalid(['name', 'email']);
```

Você também pode afirmar que uma chave informada tem uma mensagem de erro de validação específica. Ao fazer isso, você pode fornecer a mensagem inteira ou apenas uma pequena parte da mensagem:

```php
$response->assertInvalid([
    'name' => 'The name field is required.',
    'email' => 'valid email address',
]);
```

Se você quiser afirmar que os campos informados são os únicos campos com erros de validação, pode usar o método `assertOnlyInvalid`:

```php
$response->assertOnlyInvalid(['name', 'email']);
```

<a name="assert-view-has"></a>
#### assertViewHas

Afirme que a view da resposta contém um determinado dado:

```php
$response->assertViewHas($key, $value = null);
```

Passar uma closure como segundo argumento do método `assertViewHas` permitirá que você inspecione e faça asserções sobre um determinado dado da view:

```php
$response->assertViewHas('user', function (User $user) {
    return $user->name === 'Taylor';
});
```

Além disso, os dados da view podem ser acessados como variáveis de array na resposta, permitindo que você os inspecione com facilidade:

```php tab=Pest
expect($response['name'])->toBe('Taylor');
```

```php tab=PHPUnit
$this->assertEquals('Taylor', $response['name']);
```

<a name="assert-view-has-all"></a>
#### assertViewHasAll

Afirme que a view da resposta tem uma determinada lista de dados:

```php
$response->assertViewHasAll(array $data);
```

Este método pode ser usado para afirmar que a view simplesmente contém dados correspondentes às chaves informadas:

```php
$response->assertViewHasAll([
    'name',
    'email',
]);
```

Ou, você pode afirmar que os dados da view estão presentes e têm valores específicos:

```php
$response->assertViewHasAll([
    'name' => 'Taylor Otwell',
    'email' => 'taylor@example.com,',
]);
```

<a name="assert-view-is"></a>
#### assertViewIs

Afirme que a view informada foi retornada pela rota:

```php
$response->assertViewIs($value);
```

<a name="assert-view-missing"></a>
#### assertViewMissing

Afirme que a chave de dados informada não foi disponibilizada para a view retornada na resposta da aplicação:

```php
$response->assertViewMissing($key);
```

<a name="authentication-assertions"></a>
### Asserções de Autenticação

O Laravel também fornece uma variedade de asserções relacionadas à autenticação que você pode utilizar dentro dos testes de recurso da sua aplicação. Note que esses métodos são invocados na própria classe de teste e não na instância de `Illuminate\Testing\TestResponse` retornada por métodos como `get` e `post`.

<a name="assert-authenticated"></a>
#### assertAuthenticated

Afirme que um usuário está autenticado:

```php
$this->assertAuthenticated($guard = null);
```

<a name="assert-guest"></a>
#### assertGuest

Afirme que um usuário não está autenticado:

```php
$this->assertGuest($guard = null);
```

<a name="assert-authenticated-as"></a>
#### assertAuthenticatedAs

Afirme que um usuário específico está autenticado:

```php
$this->assertAuthenticatedAs($user, $guard = null);
```

<a name="validation-assertions"></a>
## Asserções de Validação

O Laravel fornece duas asserções principais relacionadas à validação que você pode usar para garantir que os dados fornecidos na sua requisição foram válidos ou inválidos.

<a name="validation-assert-valid"></a>
#### assertValid

Afirme que a resposta não tem erros de validação para as chaves informadas. Este método pode ser usado para fazer asserções sobre respostas em que os erros de validação são retornados como uma estrutura JSON ou em que os erros de validação foram enviados em flash para a sessão:

```php
// Assert that no validation errors are present...
$response->assertValid();

// Assert that the given keys do not have validation errors...
$response->assertValid(['name', 'email']);
```

<a name="validation-assert-invalid"></a>
#### assertInvalid

Afirme que a resposta tem erros de validação para as chaves informadas. Este método pode ser usado para fazer asserções sobre respostas em que os erros de validação são retornados como uma estrutura JSON ou em que os erros de validação foram enviados em flash para a sessão:

```php
$response->assertInvalid(['name', 'email']);
```

Você também pode afirmar que uma chave informada tem uma mensagem de erro de validação específica. Ao fazer isso, você pode fornecer a mensagem inteira ou apenas uma pequena parte da mensagem:

```php
$response->assertInvalid([
    'name' => 'The name field is required.',
    'email' => 'valid email address',
]);
```
