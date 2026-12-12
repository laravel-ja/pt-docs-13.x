# Desenvolvimento Assistido por IA

 - [Introdução](#introduction)
    - [Por que usar o Laravel para Desenvolvimento com IA?](#why-laravel-for-ai-development)
 - [Laravel Boost](#laravel-boost)
    - [Instalação](#installation)
    - [Ferramentas Disponíveis](#available-tools)
    - [Diretrizes de IA](#ai-guidelines)
    - [Agent Skills](#agent-skills)
    - [Busca na Documentação](#documentation-search)
    - [Integração com Agentes](#agents-integration)

<a name="introduction"></a>
## Introdução

O Laravel está em uma posição única para ser o melhor framework para desenvolvimento assistido por IA e desenvolvimento agêntico. A ascensão de agentes de codificação com IA como [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [OpenCode](https://opencode.ai), [Cursor](https://cursor.com) e [GitHub Copilot](https://github.com/features/copilot) transformou a forma como os desenvolvedores escrevem código. Essas ferramentas podem gerar recursos inteiros, depurar problemas complexos e refatorar código em uma velocidade sem precedentes - mas sua eficácia depende muito de quão bem elas entendem sua base de código.

<a name="why-laravel-for-ai-development"></a>
### Por que usar o Laravel para Desenvolvimento com IA?

As convenções opinativas e a estrutura bem definida do Laravel o tornam um framework ideal para desenvolvimento assistido por IA. Quando você pede a um agente de IA para adicionar um controlador, ele sabe exatamente onde colocá-lo. Quando você precisa de uma nova migração, as convenções de nomenclatura e os locais dos arquivos são previsíveis. Essa consistência elimina o esforço de adivinhação que costuma atrapalhar ferramentas de IA em frameworks mais flexíveis.

Além da organização de arquivos, a sintaxe expressiva e a documentação abrangente do Laravel oferecem aos agentes de IA o contexto necessário para gerar código preciso e idiomático. Recursos como relacionamentos do Eloquent, requisições de formulário e middleware seguem padrões que os agentes conseguem entender e replicar de forma confiável. O resultado é código gerado por IA que parece ter sido escrito por um desenvolvedor Laravel experiente, e não montado a partir de trechos genéricos de PHP.

<a name="laravel-boost"></a>
## Laravel Boost

[Laravel Boost](https://github.com/laravel/boost) encurta a distância entre agentes de codificação com IA e sua aplicação Laravel. O Boost é um servidor MCP (Model Context Protocol) equipado com mais de 15 ferramentas especializadas que fornecem aos agentes de IA um conhecimento profundo da estrutura, do banco de dados, das rotas e de outros aspectos da sua aplicação. Quando você instala o Boost, seu agente de IA se transforma de um assistente de código de uso geral em um especialista em Laravel que entende sua aplicação específica.

O Boost oferece três capacidades principais: um conjunto de ferramentas MCP para inspecionar e interagir com sua aplicação, diretrizes de IA combináveis criadas especificamente para o ecossistema Laravel e uma poderosa API de documentação contendo mais de 17.000 itens de conhecimento específicos do Laravel.

<a name="installation"></a>
### Instalação

O Boost pode ser instalado em aplicações Laravel 10, 11, 12 e 13 executando PHP 8.1 ou superior. Para começar, instale o Boost como uma dependência de desenvolvimento:

```shell
composer require laravel/boost --dev
```

Depois de instalado, execute o instalador interativo:

```shell
php artisan boost:install
```

O instalador detectará automaticamente sua IDE e seus agentes de IA, permitindo que você selecione as integrações que fazem sentido para o seu projeto. O Boost gerará os arquivos de configuração necessários, como `.mcp.json` para editores compatíveis com MCP e arquivos de diretrizes para contexto de IA.

> [!NOTE]
> Arquivos de configuração gerados, como `.mcp.json`, `CLAUDE.md` e `boost.json`, podem ser adicionados com segurança ao seu `.gitignore` se você preferir que cada desenvolvedor configure seu próprio ambiente.

<a name="available-tools"></a>
### Ferramentas Disponíveis

O Boost expõe um conjunto abrangente de ferramentas aos agentes de IA por meio do Model Context Protocol. Essas ferramentas permitem que os agentes entendam profundamente sua aplicação Laravel e interajam com ela:

<div class="content-list" markdown="1">

- **Inspeção da Aplicação** - Consulte suas versões do PHP e do Laravel, liste os pacotes instalados e inspecione a configuração e as variáveis de ambiente da sua aplicação.
- **Ferramentas de Banco de Dados** - Inspecione o esquema do seu banco de dados, execute consultas somente leitura e entenda a estrutura dos seus dados sem sair da conversa.
- **Inspeção de Rotas** - Liste todas as rotas registradas com seus middleware, controladores e parâmetros.
- **Comandos do Artisan** - Descubra os comandos do Artisan disponíveis e seus argumentos, permitindo que os agentes sugiram e executem os comandos certos para sua tarefa.
- **Análise de Logs** - Leia e analise os arquivos de log da sua aplicação para ajudar a depurar problemas.
- **Logs do Navegador** - Acesse logs e erros do console do navegador ao desenvolver com as ferramentas de frontend do Laravel.
- **Integração com o Tinker** - Execute código PHP no contexto da sua aplicação por meio do Laravel Tinker, permitindo que os agentes testem hipóteses e verifiquem o comportamento.
- **Busca na Documentação** - Pesquise na documentação do ecossistema Laravel com resultados adaptados às versões dos seus pacotes instalados.

</div>

<a name="ai-guidelines"></a>
### Diretrizes de IA

O Boost inclui um conjunto abrangente de diretrizes de IA criadas especificamente para o ecossistema Laravel. Essas diretrizes ensinam os agentes de IA a escrever código Laravel idiomático, seguir as convenções do framework e evitar armadilhas comuns. As diretrizes são combináveis e sensíveis à versão, o que significa que os agentes recebem instruções apropriadas para suas versões exatas de pacotes.

Diretrizes estão disponíveis para o próprio Laravel e para mais de 16 pacotes no ecossistema Laravel, incluindo:

<div class="content-list" markdown="1">

- Livewire (2.x, 3.x e 4.x)
- Inertia.js (variantes React, Svelte e Vue)
- Tailwind CSS (3.x e 4.x)
- Filament (3.x e 4.x)
- PHPUnit
- Pest PHP
- Laravel Pint
- E muito mais

</div>

Quando você executa `boost:install`, o Boost detecta automaticamente quais pacotes sua aplicação usa e monta as diretrizes relevantes nos arquivos de contexto de IA do seu projeto.

<a name="agent-skills"></a>
### Agent Skills

[Agent Skills](https://agentskills.io/home) são módulos leves e direcionados de conhecimento que os agentes podem ativar sob demanda ao trabalhar em domínios específicos. Diferentemente das diretrizes, que são carregadas antecipadamente, as skills permitem carregar padrões detalhados e práticas recomendadas apenas quando relevantes, reduzindo o excesso de contexto e melhorando a relevância do código gerado por IA.

Skills estão disponíveis para pacotes populares do Laravel, como Livewire, Inertia, Tailwind CSS, Pest e outros. Quando você executa `boost:install` e seleciona skills como um recurso, elas são instaladas automaticamente com base nos pacotes detectados no seu `composer.json`.

<a name="documentation-search"></a>
### Busca na Documentação

O Boost inclui uma poderosa API de documentação que dá aos agentes de IA acesso a mais de 17.000 itens da documentação do ecossistema Laravel. Diferentemente das buscas genéricas na web, essa documentação é indexada, vetorizada e filtrada para corresponder exatamente às versões dos seus pacotes.

Quando um agente precisa entender como um recurso funciona, ele pode pesquisar na API de documentação do Boost e receber informações precisas e específicas da versão. Isso elimina o problema comum de agentes de IA sugerirem métodos obsoletos ou sintaxe de versões mais antigas do framework.

<a name="agents-integration"></a>
### Integração com Agentes

O Boost se integra a IDEs e ferramentas de IA populares que oferecem suporte ao Model Context Protocol. Para obter instruções detalhadas de configuração para Cursor, Claude Code, Codex, Gemini CLI, GitHub Copilot e Junie, consulte a seção [Configure Seus Agentes](/docs/{{version}}/boost#set-up-your-agents) da documentação do Boost.
