# Lumina LMS

**Plataforma de aprendizagem adaptativa com IA generativa, RAG e avaliações inteligentes.**

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript_5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_7-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma_6-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=google&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

> Software independente de tecnologia educacional (EdTech), com foco inicial em redes de computadores e no protocolo IPv6.

## Visão geral

O **Lumina LMS** (Learning Management System) é uma plataforma web que integra gestão de conteúdo educacional, inteligência artificial generativa e avaliações adaptativas para personalizar a experiência de aprendizagem.

A plataforma transforma documentos de referência em uma base de conhecimento consultável por meio de **Retrieval-Augmented Generation (RAG)**. A partir dessa base, gera módulos de estudo, questões contextualizadas e explicações personalizadas, ajustando a dificuldade das avaliações de acordo com o desempenho de cada usuário.

Seu domínio inicial é o ensino de redes de computadores, com ênfase em IPv6. A organização modular do software oferece uma base para futuras aplicações em outros domínios de conhecimento e treinamento técnico.

## Proposta de valor

O Lumina LMS foi concebido para enfrentar quatro limitações comuns em ambientes digitais de aprendizagem:

| Desafio | Abordagem do Lumina LMS |
| --- | --- |
| Conteúdo de estudo disperso ou desatualizado | Centralização de materiais de referência e geração de módulos contextualizados. |
| Avaliações com dificuldade fixa | Progressão dinâmica em função do desempenho individual. |
| Feedback limitado a acertos e erros | Explicações pedagógicas geradas em tempo real. |
| Respostas de IA sem fundamentação documental | Recuperação de trechos relevantes antes da geração de conteúdo, para mitigar o risco de alucinações. |

### Casos de uso

- Aprendizagem individual de redes de computadores e IPv6.
- Apoio a instrutores e professores na preparação de conteúdo e avaliações.
- Treinamentos técnicos estruturados a partir de materiais de referência.
- Potencial extensão a programas de capacitação profissional e educação corporativa, mediante adaptação e validação do produto.

## Funcionalidades

### Ambiente de aprendizagem

| Funcionalidade | Descrição |
| --- | --- |
| Quiz adaptativo | Avaliações com três níveis de dificuldade, ajustados conforme o desempenho do usuário. |
| Tutor inteligente | Explicações contextualizadas por IA, transmitidas via streaming após cada resposta. |
| Persistência de sessões | Retomada de avaliações com preservação de progresso, pontuação e dificuldade. |
| Módulos de estudo | Conteúdo gerado a partir dos documentos associados ao módulo. |

### Ambiente de gestão de conteúdo

| Funcionalidade | Descrição |
| --- | --- |
| Dashboard de gestão | Acompanhamento do desempenho dos alunos e métricas de utilização da IA, com acesso baseado em papéis. |
| Ingestão de documentos | Upload de PDFs e TXTs com processamento assíncrono por BullMQ. |
| Geração de conteúdo com RAG | Criação de módulos com contexto recuperado da base documental. |
| Geração de questões em lote | Criação de bancos de questões por meio do `BatchQuizGenerationService`. |
| Gestão de módulos | Criação, consulta, edição e exclusão de módulos de aprendizagem. |

A aplicação mantém os papéis técnicos `STUDENT` e `TEACHER` para separar as permissões de aprendizagem e gestão de conteúdo.

## Engenharia de inteligência artificial

### Pipeline de Retrieval-Augmented Generation (RAG)

O mecanismo RAG recupera informações da base documental antes de construir os prompts enviados ao modelo de linguagem. Essa abordagem permite contextualizar a geração sem depender exclusivamente do conhecimento interno do LLM.

```mermaid
flowchart TD
    A[Upload PDF ou TXT] --> B[Fila de ingestão BullMQ]
    B --> C[Extração de texto]
    C --> D[Chunking]
    D --> E[Embeddings OpenAI]
    E --> F[(PostgreSQL + pgvector)]
    G[Solicitação de geração] --> H[Busca vetorial]
    F --> H
    H --> I[Re-ranking opcional]
    I --> J[Prompt contextualizado]
    J --> K[LLM Router]
    K --> L[Conteúdo, questões e explicações]
```

| Parâmetro | Configuração documentada |
| --- | --- |
| Tamanho do chunk | 1.200 tokens |
| Sobreposição | 200 tokens |
| Modelo de embeddings | `text-embedding-3-small` |
| Dimensão vetorial | 1.536 |
| Índice vetorial | HNSW |
| Métrica de busca | Similaridade cosseno |
| Recuperação inicial | 20 chunks |
| Contexto final | 5 chunks |
| Re-ranking | Cohere (opcional) |

Na geração de módulos, os trechos recuperados são incorporados ao prompt junto a metadados de origem, seção e relevância. No quiz, o contexto é recuperado em função da questão e utilizado na geração das próximas perguntas.

O uso de RAG reduz a dependência do conhecimento interno dos modelos, mas não elimina a possibilidade de erros ou informações incorretas. Conteúdos técnicos gerados por IA devem ser revisados quando utilizados em contextos de avaliação ou capacitação formal.

### Motor de avaliações adaptativas

O motor de progressão v3.0 utiliza regras de negócio determinísticas para ajustar a dificuldade das questões, independentemente do modelo de linguagem.

| Evento | Comportamento |
| --- | --- |
| Resposta correta | Avança um nível, respeitando o limite máximo. |
| Primeiro erro no nível atual | Mantém a dificuldade para reforço. |
| Dois erros consecutivos no mesmo nível | Reduz um nível, respeitando o limite mínimo. |

```text
Q1  FÁCIL    → acerto → MÉDIO
Q2  MÉDIO    → erro   → MÉDIO
Q3  MÉDIO    → erro   → FÁCIL
Q4  FÁCIL    → acerto → MÉDIO
Q5  MÉDIO    → acerto → DIFÍCIL
```

Cada sessão contém 10 questões e tem seu estado persistido. A pontuação também conta com um serviço de cálculo por janela deslizante de quatro sessões.

### Tutor de IA em tempo real

Após a submissão de uma resposta, o serviço de explicações utiliza o contexto do módulo e os fragmentos relevantes da base documental para gerar feedback pedagógico em streaming. O objetivo é explicar o raciocínio associado à questão, não apenas indicar a resposta correta.

### Resiliência e eficiência da integração com IA

- Roteamento de solicitações entre Google Gemini e Groq/Llama, com fallback, retry e backoff exponencial.
- Cache em dois níveis: correspondência exata em Redis e similaridade semântica via pgvector (limiar documentado de 0,92).
- Processamento de documentos em filas assíncronas, separando a ingestão das solicitações interativas.
- Métricas de uso dos serviços de IA disponíveis no dashboard de gestão.

## Arquitetura

A aplicação utiliza uma arquitetura full-stack organizada em camadas de apresentação, serviços de domínio, integração com IA, persistência e processamento assíncrono.

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRONTEND                                 │
│  Next.js 16 (App Router) + React 19 + Tailwind CSS v4           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐       │
│  │  Área Pública│  │ Painel Aluno │  │ Dashboard Prof.  │       │
│  │  (Landing)   │  │ (Quiz + RAG) │  │ (CRUD + Upload)  │       │
│  └──────────────┘  └──────────────┘  └──────────────────┘       │
└────────────────────────────┬────────────────────────────────────┘
                             │ API Route Handlers
┌────────────────────────────┴────────────────────────────────────┐
│                        BACKEND                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Camada de Serviços (Services Layer)                     │   │
│  │  ┌────────────┐ ┌──────────────┐ ┌────────────────────┐  │   │
│  │  │ Generation │ │ Analytics    │ │ Learning           │  │   │
│  │  │ (IA + RAG) │ │ (Dashboards) │ │ (Quiz + Explain)   │  │   │
│  │  └────────────┘ └──────────────┘ └────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Camada de IA (LLM Router)                               │   │
│  │  Primário: Google Gemini 2.5 Flash                       │   │
│  │  Fallback: Groq (Llama 3.3 70B) — retry + backoff        │   │
│  └──────────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Camada RAG                                              │   │
│  │  Ingestão (BullMQ Worker) → Chunking → Embeddings        │   │
│  │  → pgvector (Busca Vetorial) → Reranker → Geração        │   │
│  └──────────────────────────────────────────────────────────┘   │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────┴────────────────────────────────────┐
│                     INFRAESTRUTURA                              │
│  ┌────────────────┐  ┌─────────────┐  ┌──────────────────────┐  │
│  │ PostgreSQL 16  │  │  Redis 7    │  │  Docker Compose      │  │
│  │ + pgvector     │  │  (Cache +   │  │  (Orquestração)      │  │
│  │ (Dados + Vet.) │  │   Filas)    │  │                      │  │
│  └────────────────┘  └─────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Componentes do pipeline RAG

| Etapa | Serviço | Descrição |
| :--- | :--- | :--- |
| Ingestão | `IngestionService` | Recebe o upload e enfileira o processamento |
| Processamento | Worker BullMQ | Parsing, chunking e geração de embeddings |
| Armazenamento Vetorial | `VectorStore` (pgvector) | Indexa e busca chunks por similaridade |
| Geração com RAG | `ModuleContentRagService` | Gera conteúdo final ancorado nos documentos |
| Prévia sem RAG | `ModuleContentPreviewService` | Gera prévia do conteúdo (sem fontes) |
| Contexto de Quiz | `QuizContextService` | Recupera chunks relevantes para a questão |

## Stack tecnológica

| Camada | Tecnologia | Propósito |
| :--- | :--- | :--- |
| **Framework Web** | Next.js 16 (App Router) + React 19 + TypeScript 5 | Renderização, roteamento e tipagem estática |
| **Estilização** | Tailwind CSS v4 + shadcn/ui + Radix UI | Design system moderno e acessível |
| **Banco de Dados** | PostgreSQL 16 + pgvector | Dados relacionais + busca vetorial |
| **ORM** | Prisma 6 | Mapeamento objeto-relacional e migrations |
| **Autenticação** | NextAuth v5 (beta) — JWT + RBAC | Controle de acesso por papéis (STUDENT/TEACHER) |
| **IA Primária** | Google Gemini (`gemini-2.5-flash`) | Geração de conteúdo, questões e explicações |
| **IA Fallback** | Groq (`llama-3.3-70b-versatile`) | Fallback com retry e backoff exponencial |
| **Embeddings** | OpenAI (`text-embedding-3-small`, 1536d) | Vetorização semântica dos documentos |
| **Fila Assíncrona** | BullMQ + Redis 7 | Processamento de PDFs em background |
| **Cache Semântico** | Redis (hash exato) + pgvector (cosine ≥ 0.92) | Cache de respostas da IA em dois níveis |
| **Parsing de Documentos** | pdf-parse + tiktoken | Extração de texto e contagem de tokens |
| **Validação** | Zod 4 | Validação de schemas em tempo de execução |

## Segurança e integridade de dados

A arquitetura inclui os seguintes controles de segurança e integridade:

| Mecanismo | Descrição |
| :--- | :--- |
| **RBAC** | `requireRole("TEACHER")` em rotas de professor; `requireUser()` nas de aluno. |
| **Validação Zod** | Entradas de API são validadas por schemas Zod antes do processamento. |
| **Anti-Trapaça** | O gabarito (`correctOptionIndex`) nunca é enviado ao cliente — a verificação ocorre no servidor. |
| **Anti-TOCTOU** | `updateMany({ where: { studentAnswer: null } })` protege contra submissões duplicadas por questão. |
| **Sessão Única** | Índice parcial único `QuizSession_active_unique` no PostgreSQL restringe a uma sessão ativa por aluno/módulo. |
| **Rate Limiting** | Sliding window no Redis com membro único por requisição (sem subcontagem). |
| **Senhas** | Hasheadas com bcrypt (10 rounds). Mínimo de 8 caracteres exigido. |
| **Erros Seguros** | Mensagens ao cliente são genéricas; detalhes técnicos são registrados apenas no logger do servidor. |
| **Idempotência** | Mecanismo de lock via Redis reduz o risco de processamento duplicado em operações críticas. |

## Estrutura do repositório

```
src/
├── app/
│   ├── (public)/auth/              # Login e registro de usuários
│   ├── (admin)/dashboard/          # Dashboard do professor (RBAC)
│   ├── (student)/                  # Quiz e módulos do aluno
│   └── api/                        # Route Handlers (endpoints da API)
├── services/
│   ├── ai/                         # LLM Router (Gemini + Groq, fallback simétrico)
│   ├── generation/                 # Serviços de geração por IA
│   │   ├── batch-quiz-generation.service.ts
│   │   ├── quiz-question-generation.service.ts
│   │   ├── explanation-generation.service.ts
│   │   ├── module-content-preview.service.ts     # Prévia sem RAG
│   │   └── module-content-rag.service.ts         # Geração final com RAG
│   ├── analytics/                  # Dashboards e métricas
│   ├── learning/                   # Submissão de quiz e explicações
│   ├── quiz-progression.service.ts # Algoritmo adaptativo v3.0
│   ├── score.service.ts            # Nota por janela deslizante (4 sessões)
│   └── student-activity-log.service.ts  # Logs de comportamento
├── repositories/                   # Camada de acesso ao banco de dados
├── lib/
│   ├── auth-guard.ts               # requireUser(), requireRole()
│   ├── env.ts                      # Variáveis validadas com Zod
│   ├── redis.ts                    # Singleton Redis (ioredis)
│   ├── prisma.ts                   # Singleton Prisma client
│   ├── semantic-cache.ts           # Cache semântico (Redis + pgvector)
│   ├── rate-limit.ts               # Sliding window Redis
│   └── rag/                        # Pipeline RAG completo
│       ├── core/                   # Vector store, chunking, embeddings
│       ├── services/               # Ingestão e contexto de quiz
│       └── jobs/                   # Workers BullMQ (processamento async)
├── components/
│   ├── ui/                         # Primitivos shadcn/ui
│   └── admin/                      # Componentes do painel do professor
└── types/                          # Tipos compartilhados TypeScript

prisma/
├── schema.prisma                   # 13 modelos (User, Module, QuizSession, etc.)
└── migrations/                     # Migrations SQL (pgvector, índices parciais)
```

## Instalação e execução local

### Pré-requisitos

- **Node.js** em versão compatível com Next.js 16 (consulte também os requisitos do `package.json`)
- **Docker** e **Docker Compose**
- Chaves de API: Google Gemini, Groq e OpenAI (embeddings)
- Chave da Cohere, caso o re-ranking seja utilizado

### 1. Clonar o repositório

```bash
git clone https://github.com/Gabrielz11/networking-quiz-platform.git
cd networking-quiz-platform
```

### 2. Configurar variáveis de ambiente

Copie o arquivo de exemplo e preencha com suas chaves:

```bash
cp .env.example .env
```

As principais variáveis são:

```env
# Banco de Dados
DATABASE_URL="postgresql://admin:<senha-local>@localhost:5432/lumina_lms?schema=public"

# Autenticação
NEXTAUTH_SECRET="<gere com: openssl rand -base64 32>"
NEXTAUTH_URL="http://localhost:3000"
TEACHER_REGISTRATION_KEY="<chave secreta para registro de professores>"

# Redis
REDIS_URL="redis://localhost:6379"

# Provedores de IA
GEMINI_API_KEY="..."
GEMINI_MODEL="gemini-2.5-flash"
GROQ_API_KEY="..."
REASONING_FALLBACK_MODEL="llama-3.3-70b-versatile"

# Embeddings
OPENAI_API_KEY="..."
EMBEDDING_PROVIDER="openai"
EMBEDDING_MODEL="text-embedding-3-small"

# Pipeline RAG
RAG_CHUNK_SIZE="1200"
RAG_CHUNK_OVERLAP="200"
RAG_RETRIEVAL_LIMIT="20"
RAG_FINAL_CONTEXT_LIMIT="5"
UPLOAD_DIR="./storage/uploads"

# Reranker (opcional)
COHERE_API_KEY="..."
```

### 3. Instalar e executar

```bash
# Instalar dependências
npm install

# Subir PostgreSQL (com pgvector) + Redis via Docker
npm run db:up

# Aplicar migrations do banco de dados
npx prisma migrate dev

# Gerar o Prisma client
npx prisma generate

# Iniciar o servidor de desenvolvimento
npm run dev
```

Em outro terminal, inicie o worker responsável pelo processamento assíncrono dos documentos:

```bash
npm run worker
```

A aplicação estará disponível em [http://localhost:3000](http://localhost:3000).

> Os valores acima são exemplos para desenvolvimento local. Não reutilize credenciais de exemplo em produção e não versione o arquivo `.env`.

### Comandos úteis

| Comando | Descrição |
| :--- | :--- |
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Gera o build de produção |
| `npm run lint` | Executa o ESLint |
| `npm run db:up` | Sobe PostgreSQL + Redis (Docker) |
| `npm run db:down` | Para os containers Docker |
| `npm run worker` | Inicia o worker BullMQ (processamento de PDFs) |
| `npx prisma studio` | Abre a interface visual do banco de dados |
| `npx prisma migrate dev` | Aplica migrations pendentes |

## Endpoints da API

| Rota | Método | Auth | Descrição |
| :--- | :--- | :--- | :--- |
| `/api/auth/register` | POST | — | Registro de usuário (aluno ou professor com chave) |
| `/api/quiz/session/start` | POST | Aluno | Cria ou retoma sessão de quiz |
| `/api/quiz/generate-question` | POST | Aluno | Gera próxima questão adaptativa (RAG + IA) |
| `/api/quiz/answer` | POST | Aluno | Submete resposta (atômico, anti-TOCTOU) |
| `/api/quiz/session/cleanup` | POST | Não especificada | Remove sessões antigas |
| `/api/explain` | POST | Aluno | Streaming de explicação pedagógica |
| `/api/generate-questions` | POST | Professor | Gera banco de questões por IA |
| `/api/generate-content` | POST | Professor | Gera prévia de conteúdo (sem RAG) |
| `/api/modules/[id]/generate-content-rag` | POST | Professor | Gera conteúdo final com RAG |
| `/api/modules/[id]/sources` | GET/POST | Professor | Lista/upload de arquivos RAG |
| `/api/modules/[id]/sources/[fid]/process` | POST | Professor | Dispara pipeline de ingestão |
| `/api/dashboard/students` | GET | Professor | Analytics de desempenho dos alunos |
| `/api/dashboard/ai-metrics` | GET | Professor | Métricas de uso da IA |
| `/api/dashboard/analytics` | GET | Professor | Estatísticas gerais da plataforma |

## Considerações para implantação

As instruções deste README descrevem a execução local. Antes de uma implantação em produção, é necessário avaliar a configuração de autenticação, autorização de endpoints administrativos e de manutenção, gestão de segredos, limites de upload, backups, persistência de arquivos, observabilidade, custos dos provedores de IA e tratamento de dados dos usuários.

A disponibilidade dos modelos e os requisitos de runtime devem ser conferidos de acordo com a configuração do repositório e dos respectivos provedores. A existência de fallback entre modelos não representa, por si só, uma garantia de alta disponibilidade da aplicação.

## Roadmap

Possíveis evoluções do produto, ainda não apresentadas como funcionalidades disponíveis:

- Expansão para outros domínios de conhecimento e trilhas de aprendizagem.
- Avaliação sistemática da qualidade da recuperação e da geração de conteúdo.
- Ampliação de testes automatizados, observabilidade e métricas operacionais.
- Preparação de infraestrutura e documentação para implantação em produção.
- Evolução de relatórios de aprendizagem e ferramentas de gestão de conteúdo.

## Licença e uso

A licença de distribuição do software ainda não está especificada neste README. Consulte os termos aplicáveis ao repositório antes de utilizar, modificar ou redistribuir o código.

## Autor

**Gabriel Aires** — Desenvolvimento de software independente, 2026.

[GitHub](https://github.com/Gabrielz11) · [Repositório do projeto](https://github.com/Gabrielz11/networking-quiz-platform)
