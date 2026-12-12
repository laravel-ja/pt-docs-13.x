# Criptografia

- [Introdução](#introduction)
- [Configuração](#configuration)
    - [Rotação Gradual das Chaves de Criptografia](#gracefully-rotating-encryption-keys)
- [Usando o Encrypter](#using-the-encrypter)

<a name="introduction"></a>
## Introdução

Os serviços de criptografia do Laravel fornecem uma interface simples e conveniente para criptografar e descriptografar textos por meio do OpenSSL usando a criptografia AES-256 e AES-128. Todos os valores criptografados do Laravel são assinados usando um código de autenticação de mensagem (MAC) para que seu valor subjacente não possa ser modificado ou adulterado após a criptografia.

<a name="configuration"></a>
## Configuração

Antes de usar o encrypter do Laravel, você deve definir a opção de configuração `key` no arquivo de configuração `config/app.php`. Esse valor de configuração é determinado pela variável de ambiente `APP_KEY`. Você deve usar o comando `php artisan key:generate` para gerar o valor dessa variável, já que o comando `key:generate` usará o gerador seguro de bytes aleatórios do PHP para criar uma chave criptograficamente segura para sua aplicação. Normalmente, o valor da variável de ambiente `APP_KEY` será gerado para você durante a [instalação do Laravel](/docs/{{version}}/installation).

<a name="gracefully-rotating-encryption-keys"></a>
### Rotação Gradual das Chaves de Criptografia

Se você alterar a chave de criptografia da sua aplicação, todas as sessões de usuários autenticados serão desconectadas da sua aplicação. Isso ocorre porque todos os cookies, incluindo os cookies de sessão, são criptografados pelo Laravel. Além disso, não será mais possível descriptografar nenhum dado que tenha sido criptografado com sua chave de criptografia anterior.

Para mitigar esse problema, o Laravel permite listar suas chaves de criptografia anteriores na variável de ambiente `APP_PREVIOUS_KEYS` da sua aplicação. Essa variável pode conter uma lista separada por vírgulas de todas as suas chaves de criptografia anteriores:

```ini
APP_KEY="base64:J63qRTDLub5NuZvP+kb8YIorGS6qFYHKVo6u7179stY="
APP_PREVIOUS_KEYS="base64:2nLsGFGzyoae2ax3EF2Lyq/hH6QghBGLIq5uL+Gp8/w="
```

Quando você define essa variável de ambiente, o Laravel sempre usará a chave de criptografia "atual" ao criptografar valores. No entanto, ao descriptografar valores, o Laravel primeiro tentará a chave atual e, se a descriptografia falhar com a chave atual, o Laravel tentará todas as chaves anteriores até que uma delas consiga descriptografar o valor.

Essa abordagem de descriptografia gradual permite que os usuários continuem usando sua aplicação sem interrupção, mesmo se sua chave de criptografia for rotacionada.

<a name="using-the-encrypter"></a>
## Usando o Encrypter

<a name="encrypting-a-value"></a>
#### Criptografando um Valor

Você pode criptografar um valor usando o método `encryptString` fornecido pela facade `Crypt`. Todos os valores criptografados são criptografados usando o OpenSSL e a cifra AES-256-CBC. Além disso, todos os valores criptografados são assinados com um código de autenticação de mensagem (MAC). O código de autenticação de mensagem integrado impedirá a descriptografia de quaisquer valores que tenham sido adulterados por usuários mal-intencionados:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Crypt;

class DigitalOceanTokenController extends Controller
{
    /**
     * Store a DigitalOcean API token for the user.
     */
    public function store(Request $request): RedirectResponse
    {
        $request->user()->fill([
            'token' => Crypt::encryptString($request->token),
        ])->save();

        return redirect('/secrets');
    }
}
```

<a name="decrypting-a-value"></a>
#### Descriptografando um Valor

Você pode descriptografar valores usando o método `decryptString` fornecido pela facade `Crypt`. Se o valor não puder ser descriptografado corretamente, como quando o código de autenticação de mensagem for inválido, uma `Illuminate\Contracts\Encryption\DecryptException` será lançada:

```php
use Illuminate\Contracts\Encryption\DecryptException;
use Illuminate\Support\Facades\Crypt;

try {
    $decrypted = Crypt::decryptString($encryptedValue);
} catch (DecryptException $e) {
    // ...
}
```
