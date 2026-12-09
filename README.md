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

> Os arquivos foram publicados sem `pinData` e sem referências de credenciais. Veja a seção [Segurança](#segurança).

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
├── .env.example
├── Agente q consulta a FIPE.json
└── Whatsapp Automate.json
```

## Configuração com variáveis de ambiente

O arquivo `.env.example` lista variáveis que podem ser usadas nos workflows via expressões do n8n (`$env.NOME`), como a URL da API FIPE e o caminho do webhook. Ele é apenas um modelo: copie-o para `.env` no ambiente do n8n, carregue as variáveis no processo e ajuste os nós conforme necessário.

Credenciais não vão no `.env`: elas devem ser cadastradas no gerenciador de credenciais do n8n e associadas aos nós após a importação.

## Segurança

Antes da publicação, os JSONs passaram por uma limpeza que removeu:

- o `pinData` (payload de teste do WAHA com números de telefone e nomes de participantes);
- as referências de credenciais (`credentials`), que devem ser reassociadas no n8n;
- `instanceId`, `webhookId`, `versionId` e o ID original do workflow da instância de origem.

Nenhuma chave de API ou token estava presente nos arquivos — o n8n não exporta os segredos das credenciais. Ainda assim, nunca commite `.env` com valores reais: use apenas o `.env.example` versionado.
