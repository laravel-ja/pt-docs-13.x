# Ciclo de Vida da Requisição

- [Introdução](#introduction)
- [Visão Geral do Ciclo de Vida](#lifecycle-overview)
    - [Primeiros Passos](#first-steps)
    - [Kernels HTTP / Console](#http-console-kernels)
    - [Service Providers](#service-providers)
    - [Roteamento](#routing)
    - [Finalização](#finishing-up)
- [Foco nos Service Providers](#focus-on-service-providers)

<a name="introduction"></a>
## Introdução

Ao usar qualquer ferramenta no "mundo real", você se sente mais confiante quando entende como essa ferramenta funciona. O desenvolvimento de aplicações não é diferente. Quando você entende como suas ferramentas de desenvolvimento funcionam, você se sente mais confortável e confiante ao usá-las.

O objetivo deste documento é oferecer uma visão geral boa e de alto nível de como o framework Laravel funciona. Ao conhecer melhor o framework como um todo, tudo parece menos "mágico" e você terá mais confiança para construir suas aplicações. Se você não entender todos os termos de imediato, não desanime! Apenas tente ter uma compreensão básica do que está acontecendo, e seu conhecimento crescerá conforme você explora outras seções da documentação.

<a name="lifecycle-overview"></a>
## Visão Geral do Ciclo de Vida

<a name="first-steps"></a>
### Primeiros Passos

O ponto de entrada de todas as requisições para uma aplicação Laravel é o arquivo `public/index.php`. Todas as requisições são direcionadas a esse arquivo pela configuração do seu servidor web (Apache / Nginx). O arquivo `index.php` não contém muito código. Em vez disso, ele é um ponto de partida para carregar o restante do framework.

O arquivo `index.php` carrega a definição do autoloader gerada pelo Composer e, em seguida, recupera uma instância da aplicação Laravel a partir de `bootstrap/app.php`. A primeira ação realizada pelo próprio Laravel é criar uma instância da aplicação / [service container](/docs/{{version}}/container).

<a name="http-console-kernels"></a>
### Kernels HTTP / Console

Em seguida, a requisição recebida é enviada ao kernel HTTP ou ao kernel de console, usando os métodos `handleRequest` ou `handleCommand` da instância da aplicação, dependendo do tipo de requisição que entra na aplicação. Esses dois kernels servem como o local central por onde todas as requisições passam. Por enquanto, vamos nos concentrar apenas no kernel HTTP, que é uma instância de `Illuminate\Foundation\Http\Kernel`.

O kernel HTTP define um array de `bootstrappers` que serão executados antes que a requisição seja executada. Esses bootstrappers configuram o tratamento de erros, configuram o logging, [detectam o ambiente da aplicação](/docs/{{version}}/configuration#environment-configuration) e executam outras tarefas que precisam ser feitas antes que a requisição seja realmente tratada. Normalmente, essas classes cuidam da configuração interna do Laravel, com a qual você não precisa se preocupar.

O kernel HTTP também é responsável por passar a requisição pela pilha de middleware da aplicação. Esses middleware cuidam da leitura e escrita da [sessão HTTP](/docs/{{version}}/session), da determinação se a aplicação está em modo de manutenção, da [verificação do token CSRF](/docs/{{version}}/csrf) e muito mais. Falaremos mais sobre isso em breve.

A assinatura do método `handle` do kernel HTTP é bastante simples: ele recebe uma `Request` e retorna uma `Response`. Pense no kernel como uma grande caixa-preta que representa toda a sua aplicação. Alimente-o com requisições HTTP e ele retornará respostas HTTP.

<a name="service-providers"></a>
### Service Providers

Uma das ações de inicialização mais importantes do kernel é carregar os [service providers](/docs/{{version}}/providers) da sua aplicação. Os service providers são responsáveis por inicializar todos os vários componentes do framework, como os componentes de banco de dados, fila, validação e roteamento.

O Laravel percorrerá essa lista de providers e instanciará cada um deles. Depois de instanciar os providers, o método `register` será chamado em todos os providers. Em seguida, depois que todos os providers tiverem sido registrados, o método `boot` será chamado em cada provider. Isso permite que os service providers dependam de todos os bindings do container estarem registrados e disponíveis no momento em que seu método `boot` for executado.

Essencialmente, todo recurso principal oferecido pelo Laravel é inicializado e configurado por um service provider. Como eles inicializam e configuram tantos recursos oferecidos pelo framework, os service providers são o aspecto mais importante de todo o processo de inicialização do Laravel.

Embora o framework use internamente dezenas de service providers, você também tem a opção de criar os seus próprios. Você pode encontrar uma lista dos service providers definidos pelo usuário ou de terceiros que sua aplicação está usando no arquivo `bootstrap/providers.php`.

<a name="routing"></a>
### Roteamento

Depois que a aplicação tiver sido inicializada e todos os service providers tiverem sido registrados, a `Request` será entregue ao roteador para despacho. O roteador despachará a requisição para uma rota ou controlador, além de executar qualquer middleware específico da rota.

Os middleware fornecem um mecanismo conveniente para filtrar ou examinar requisições HTTP que entram na sua aplicação. Por exemplo, o Laravel inclui um middleware que verifica se o usuário da sua aplicação está autenticado. Se o usuário não estiver autenticado, o middleware redirecionará o usuário para a tela de login. No entanto, se o usuário estiver autenticado, o middleware permitirá que a requisição continue avançando dentro da aplicação. Alguns middleware são atribuídos a todas as rotas dentro da aplicação, como `PreventRequestsDuringMaintenance`, enquanto outros são atribuídos apenas a rotas ou grupos de rotas específicos. Você pode saber mais sobre middleware lendo a documentação completa de [middleware](/docs/{{version}}/middleware).

Se a requisição passar por todos os middleware atribuídos à rota correspondente, o método da rota ou do controlador será executado e a resposta retornada pelo método da rota ou do controlador será enviada de volta pela cadeia de middleware da rota.

<a name="finishing-up"></a>
### Finalização

Depois que o método da rota ou do controlador retorna uma resposta, a resposta volta a percorrer os middleware da rota, dando à aplicação a chance de modificar ou examinar a resposta de saída.

Finalmente, depois que a resposta percorre os middleware de volta, o método `handle` do kernel HTTP retorna o objeto de resposta ao `handleRequest` da instância da aplicação, e esse método chama o método `send` na resposta retornada. O método `send` envia o conteúdo da resposta ao navegador web do usuário. Agora concluímos nossa jornada pelo ciclo de vida completo da requisição no Laravel!

<a name="focus-on-service-providers"></a>
## Foco nos Service Providers

Os service providers são realmente a chave para inicializar uma aplicação Laravel. A instância da aplicação é criada, os service providers são registrados e a requisição é entregue à aplicação inicializada. É realmente simples assim!

Ter um domínio firme de como uma aplicação Laravel é construída e inicializada por meio de service providers é muito valioso. Os service providers definidos pelo usuário da sua aplicação ficam armazenados no diretório `app/Providers`.

Por padrão, o `AppServiceProvider` é bastante vazio. Esse provider é um ótimo lugar para adicionar a inicialização da sua aplicação e os bindings do service container. Para aplicações grandes, você pode querer criar vários service providers, cada um com uma inicialização mais granular para serviços específicos usados pela sua aplicação.
