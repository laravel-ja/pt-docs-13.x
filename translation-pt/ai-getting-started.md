# AI: Primeiros Passos

- [Introdução](#ai-introduction)
- [Adicionando IA a uma Aplicação Existente](#adding-ai-to-an-existing-application)
- [Criando um Novo Agente](#building-a-new-agent)

<a name="ai-introduction"></a>
## Introdução

O Laravel oferece pacotes first-party para incorporar IA às suas aplicações, seja adicionando um único recurso de IA a uma aplicação existente ou criando um agente independente do zero. Cada pacote cuida de uma parte do trabalho, e você pode usá-los sozinhos ou combinados:

<div class="content-list" markdown="1">

- [Laravel AI SDK](/docs/{{version}}/ai-sdk) fornece uma API unificada para providers de IA como OpenAI, Anthropic e Gemini. Use-o para criar agentes e suas ferramentas, gerar imagens, transcrever áudio, criar embeddings e muito mais.
- [Laravel Converse](/docs/{{version}}/converse) conecta seus agentes ao Slack, Telegram, GitHub, Microsoft Teams e ao chat web nas próprias páginas da sua aplicação.
- [Laravel MCP](/docs/{{version}}/mcp) permite que clientes de IA, como ChatGPT e Claude, interajam com sua aplicação e permite que seus agentes chamem ferramentas em servidores MCP externos.
- [Laravel Boost](/docs/{{version}}/boost) oferece diretrizes, documentação e ferramentas do Laravel a agentes de codificação com IA, como Claude Code e Cursor, para que escrevam código Laravel preciso.

</div>

O ponto de partida depende de você estar adicionando IA a uma aplicação existente ou criando um novo agente.

<a name="adding-ai-to-an-existing-application"></a>
## Adicionando IA a uma Aplicação Existente

Comece com o [AI SDK](/docs/{{version}}/ai-sdk) quando quiser adicionar IA a uma aplicação Laravel existente. Ele oferece tudo o que você precisa para chamar modelos a partir do seu código PHP, seja resumindo documentos, classificando tickets de suporte ou respondendo a perguntas com base nos seus próprios dados.

Quando quiser que os usuários conversem com seus agentes no Slack, Telegram, GitHub, Microsoft Teams ou em um widget de chat nas suas próprias páginas, adicione o [Laravel Converse](/docs/{{version}}/converse). O Converse é opcional, então você pode instalá-lo sempre que precisar de integrações de chat.

Para permitir que clientes de IA, como ChatGPT e Claude, leiam os dados da sua aplicação ou realizem ações em nome dos seus usuários, adicione o [Laravel MCP](/docs/{{version}}/mcp). Ele permite expor partes da sua aplicação como ferramentas, recursos e prompts que os clientes MCP podem chamar. Ele também funciona na direção contrária: seus agentes podem [conectar-se a servidores MCP externos](/docs/{{version}}/mcp#client), como GitHub ou Linear, e usar as ferramentas que esses servidores fornecem.

<a name="building-a-new-agent"></a>
## Criando um Novo Agente

Se você estiver criando um novo agente, comece com o [Agent Kit](/docs/{{version}}/agent-kit). O Agent Kit é um kit inicial do Laravel que já vem com o AI SDK, o Converse, o Laravel MCP e o Laravel Boost instalados e integrados. A memória da conversa, o roteamento de webhooks e o processamento em fila já estão configurados, então você pode criar uma aplicação com um único comando e começar a escrever seu agente imediatamente.

O Agent Kit não inclui frontend web nem autenticação de usuários. Se você quer que os usuários conversem com seu agente nas próprias páginas da sua aplicação, comece a partir de um dos [kits iniciais](/docs/{{version}}/starter-kits) full-stack do Laravel e adicione em vez disso o AI SDK e o Converse.
