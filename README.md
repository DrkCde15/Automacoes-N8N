# Automações n8n

Repositório com exportações de fluxos de trabalho (workflows) do [n8n](https://n8n.io/), uma ferramenta de automação e integração low-code.

Cada arquivo `.json` pode ser importado diretamente no n8n via **Workflows → Import from File**.

## Workflows

### 1. Agente q consulta a FIPE (`Agente q consulta a FIPE.json`)

Agente conversacional que consulta a [API da Tabela FIPE](https://fipe.parallelum.com.br/) (via `fipe.parallelum.com.br/api/v2`) para obter informações de marcas, modelos e preços de veículos.

**Fluxo:**

```
Chat trigger → AI Agent → resposta
                 ├─ Google Gemini (modelo de linguagem)
                 ├─ Postgres Chat Memory (histórico da conversa)
                 └─ HTTP Request Tool (consulta à API FIPE)
```

- **Gatilho:** `When chat message received` (chat do n8n).
- **IA:** Google Gemini (PaLM API).
- **Memória:** Postgres, para manter o contexto entre mensagens.
- **Ferramenta:** requisição HTTP à API FIPE (`/api/v2/cars/brands`).

### 2. Whatsapp Automate (`Whatsapp Automate.json`)

Assistente para WhatsApp que recebe mensagens via webhook do [WAHA](https://waha.devlike.pro/), processa o texto com um agente de IA e responde ao remetente, marcando a mensagem como vista.

**Fluxo:**

```
Webhook (WAHA) → Edit Fields → Switch (evento = message) → AI Agent → Send Seen → Send Text
                                                  ├─ Google Gemini (modelo de linguagem)
                                                  └─ Redis Chat Memory (histórico por chatId, TTL 3600s)
```

- **Gatilho:** webhook `POST /webhook` recebendo eventos do WAHA.
- **Processamento:** extrai `session`, `chatId`, `pushName`, `message`, `event`, etc. e filtra apenas eventos do tipo `message`.
- **IA:** Google Gemini com prompt de assistente geral; memória Redis por conversa (10 mensagens de contexto).
- **Resposta:** mensagem de texto enviada de volta pelo WAHA, após marcar como vista.

> O arquivo contém `pinData` com um payload de teste capturado do WAHA. Veja a seção [Segurança](#segurança).

## Requisitos

- n8n (com os nós `n8n-nodes-langchain`, `n8n-nodes-base` e o nó community `n8n-nodes-waha` instalados).
- Credenciais configuradas na instância n8n:

| Workflow | Credenciais necessárias |
| --- | --- |
| Agente q consulta a FIPE | Google Gemini (PaLM) API, Postgres |
| Whatsapp Automate | Google Gemini (PaLM) API, Redis, WAHA API |

- Serviços externos: instância PostgreSQL, Redis, servidor WAHA e acesso à API FIPE.

## Como importar

1. No n8n, acesse **Workflows → Import from File**.
2. Selecione um dos arquivos `.json` desta pasta.
3. Após a importação, reassocie as credenciais (as referências originais são específicas da instância de origem).
4. Ajuste os parâmetros de conexão (URLs, chaves de sessão, etc.) conforme seu ambiente.
5. Ative o workflow quando estiver pronto.

> Os workflows são exportados com `active: false`. Eles precisam ser ativados manualmente após a importação.

## Estrutura

```
.
├── README.md
├── Agente q consulta a FIPE.json
└── Whatsapp Automate.json
```

## Segurança

Os arquivos exportados podem conter informações sensíveis da instância de origem, como:

- IDs e nomes de credenciais (as chaves/tokens **não** são exportados pelo n8n);
- `instanceId` e `webhookId`;
- `pinData` com um payload real de teste do WAHA, incluindo números de telefone e nome de participantes.

Antes de compartilhar publicamente, revise esses dados e remova o que não deseja expor. Nunca commite chaves de API ou tokens reais.
