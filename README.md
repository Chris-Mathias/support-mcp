# Suporte MCP

Assistente de suporte técnico com IA. Ajuda atendentes de suporte de nível 1 a responder dúvidas
sobre os sistemas dos clientes consultando, em linguagem natural, a **documentação em PDF** e o
**código-fonte no GitLab** de cada projeto, por meio do [Model Context Protocol](https://modelcontextprotocol.io).

Projeto desenvolvido no estágio supervisionado do curso de Ciência da Computação da UNIJUÍ (2026).

![Interface de chat do assistente](docs/img/chat.png)

## O problema

Uma empresa que desenvolve sistemas sob medida para vários clientes acaba com bases de código,
regras de negócio e documentações muito diferentes entre si. O suporte de nível 1 nem sempre tem
o conhecimento técnico para interpretar um erro ou localizar uma regra, e muitas dúvidas acabam
escaladas para os desenvolvedores.

O Suporte MCP dá ao atendente um chat por projeto: o modelo de linguagem decide quais ferramentas
usar (ler a árvore do repositório, buscar um trecho de código, abrir um documento) e responde com
base no conteúdo real daquele projeto.

## Funcionalidades

- **Projetos isolados**: cada projeto tem seus documentos, sua integração com o GitLab e seu histórico de conversas.
- **Documentos em PDF**: upload, extração de texto em um worker separado e divisão em trechos pesquisáveis.
- **Integração com GitLab** por projeto, com o token de acesso guardado criptografado.
- **Chat com streaming** (Server-Sent Events), histórico de sessões e título automático da conversa.
- **10 ferramentas MCP** para navegar em repositórios e documentos (tabela abaixo).
- **Segurança**: isolamento por projeto, sessão assinada, limites de requisição e recusa de perguntas fora do escopo e de tentativas de prompt injection.

## Arquitetura

![Arquitetura da solução](docs/img/arquitetura.png)

1. O atendente envia a pergunta pela interface web.
2. A API monta o contexto da conversa e chama o modelo (OpenAI) com as ferramentas disponíveis.
3. Quando o modelo pede uma ferramenta, o `llm-tool-runtime` da API a executa no servidor MCP,
   **injetando o `projectId` da sessão**: o modelo nunca escolhe de qual projeto lê os dados.
4. O ciclo se repete até o modelo ter informação suficiente, e a resposta volta ao navegador via SSE.

### Ferramentas MCP

| Repositório (GitLab) | Documentos (PDF) |
| --- | --- |
| `list_repository_tree` | `list_project_documents` |
| `get_repository_overview` | `get_document_overview` |
| `search_repository_content` | `search_document_content` |
| `read_file_excerpt` | `read_document_excerpt` |
| `read_full_file` | `read_full_document` |

### Segurança

- Tokens do GitLab criptografados com **AES-256-GCM**.
- Sessão por cookie assinada com **HMAC-SHA256** e com expiração.
- **Rate limiting** global e por rota sensível (chamadas ao modelo e uploads).
- Instruções de sistema que restringem o assistente ao projeto e recusam prompt injection,
  seguindo as recomendações do OWASP Top 10 para aplicações com LLM.

## Stack

| Camada | Tecnologias |
| --- | --- |
| Interface | React 19, Vite, Tailwind CSS 4, TypeScript |
| API | Node.js, Fastify 5, Zod, OpenAI SDK |
| Servidor MCP | `@modelcontextprotocol/sdk`, cliente GitLab próprio |
| Dados | PostgreSQL 16, Prisma ORM |
| Testes | Vitest (API, servidor MCP e interface) |
| Infra | Docker, Docker Compose, nginx |

### Modelo de dados

- `Project` → `ChatSession` → `ChatMessage`
- `Project` → `GitlabIntegration`
- `Project` → `ProjectDocument` → `ProjectDocumentChunk`

## Estrutura

```text
.
├── apps/
│   ├── api/          # API Fastify: auth, chat, documentos, GitLab, LLM e projetos
│   ├── mcp-server/   # Servidor MCP com as ferramentas de repositório e documentos
│   └── web/          # Interface React/Vite
├── infra/
│   ├── compose/      # Banco local para desenvolvimento
│   └── docker/       # Dockerfiles, entrypoint e nginx
├── prisma/           # Schema e migrations
└── docker-compose.coolify.yml
```

## Rodando localmente

**Pré-requisitos:** Node 22+, npm 10+ e Docker.

```bash
# 1. Banco (PostgreSQL 16 em localhost:5433)
docker compose -f infra/compose/local-db.yml up -d

# 2. Variáveis de ambiente
cp .env.example .env

# 3. Dependências e migrations
npm install
npx prisma migrate dev

# 4. API (localhost:3333) e interface (localhost:5173)
npm run dev
```

No `.env`, preencha pelo menos:

| Variável | Descrição |
| --- | --- |
| `DATABASE_URL` | Conexão com o PostgreSQL |
| `LLM_API_KEY` / `LLM_MODEL` | Chave e modelo da OpenAI (`LLM_TITLE_MODEL` opcional, para os títulos) |
| `SESSION_SECRET` / `ENCRYPTION_KEY` | Chaves de 32 bytes em hexadecimal, geradas separadamente |
| `APP_PASSWORD` | Senha de acesso à aplicação |
| `ALLOWED_ORIGINS` | Origem do frontend (CORS) |

Para gerar as chaves:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Os limites de requisição (`RATE_LIMIT_*`) e a retenção de sessões (`SESSION_RETENTION_DAYS`) têm
valores padrão; veja o `.env.example`.

### Testes

```bash
npm test
```

## Deploy

O `docker-compose.coolify.yml` sobe a API e a interface (nginx servindo o frontend e fazendo proxy
de `/api/*`). As migrations do Prisma rodam automaticamente na inicialização da API. Basta
configurar as mesmas variáveis do `.env` no ambiente de deploy, com `ALLOWED_ORIGINS` apontando
para a URL pública.

## Autor

**Christian Mathias Michelson** · [github.com/Chris-Mathias](https://github.com/Chris-Mathias)
