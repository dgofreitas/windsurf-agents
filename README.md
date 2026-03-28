# Windsurf Agents – Multi-Agent Software Development Workflow

> **Sistema de agentes especializados para desenvolvimento de software com coordenação multi-agente, garantindo qualidade, segurança e rastreabilidade em todo o ciclo de desenvolvimento.**

---

<a name="indice"></a>

## 📑 Índice

| # | Seção | Descrição |
|---|-------|-----------|
| 1 | [📋 Visão Geral](#sec1) | Objetivo e princípios do workflow |
| 2 | [🔄 Fluxo Completo de Execução](#sec2) | Diagrama geral do pipeline |
| 3 | [🤖 Agentes – Resumo de Responsabilidades](#sec3) | Papéis dos agentes core e auxiliares |
| 4 | [🧭 Arquitetura de Routing Multi-Linguagem](#sec4) | Como a linguagem é detectada e os agentes selecionados |
| 5 | [📖 Detalhe de Cada Etapa](#sec5) | Entrada, saída e critérios por etapa |
| 6 | [🔁 Workflow Completo por Linguagem](#sec6) | Fluxo detalhado para Node.js, Python e C |
| 7 | [🚀 Exemplos de Prompts](#sec7) | Modelos de uso completo e individual |
| 8 | [⚙️ Execução Manual vs Automática](#sec8) | Modos de operação do fluxo |
| 9 | [⚠️ Regras Críticas](#sec9) | Quality gates e padrões unificados |
| 10 | [📁 Estrutura de Arquivos](#sec10) | Layout de diretórios e arquivos |
| 11 | [📊 Métricas e KPIs](#sec11) | Indicadores-chave de entrega e qualidade |
| 12 | [🔧 Troubleshooting](#sec12) | Qual agente acionar em cada situação |
| 13 | [📝 Changelog](#sec13) | Histórico de versões |
| 14 | [📄 Licença](#sec14) | Termos de uso |

---

<a name="sec1"></a>

## 📋 1. Visão Geral

Este sistema implementa um workflow completo de desenvolvimento de software usando **agentes especializados** que trabalham em conjunto para transformar requisitos de negócio em código de produção validado, testado e revisado. Suporta **Node.js**, **Python** e **C** com agentes específicos para cada linguagem.

### Princípios Fundamentais

- **Separação de Responsabilidades**: Cada agente tem um papel claro e específico
- **Quality Gates**: Validação obrigatória em cada etapa crítica
- **Rastreabilidade**: Todas as decisões e mudanças são documentadas
- **Paralelização Controlada**: Máximo de 2 agentes em paralelo
- **Cobertura ≥90%**: Padrão unificado de qualidade em todos os agentes
- **Testes Dedicados**: Agente especializado em testes no fluxo principal
- **Multi-Linguagem**: Agentes específicos para Node.js, Python e C com roteamento automático

[⬆️ Voltar ao Índice](#indice)

---

<a name="sec2"></a>

## 🔄 2. Fluxo Completo de Execução

```mermaid
flowchart TD
    A["User Request"] --> B["@pm | Story"]
    B --> AR["@architect | Detecta Linguagem + Framework"]
    AR --> C{"Code Analysis<br>necessário?"}
    C -->|"Sim (Node.js)"| CA1["@code-analyzer"]
    C -->|"Sim (Python)"| CA2["@code-analyzer-python"]
    C -->|"Sim (C)"| CA3["@code-analyzer-c"]
    C -->|"Não"| UX
    CA1 --> UX{"UI work?"}
    CA2 --> UX
    CA3 --> UX
    UX -->|"Sim"| UXD["@ux-designer | UX Spec"]
    UX -->|"Não"| D
    UXD --> D["@architect | Plano Técnico"]
    D --> E["@tech-lead | Coordenação"]
    E -->|"Node.js"| F1["@backend-developer"]
    E -->|"Python"| F2["@backend-developer-python"]
    E -->|"C"| F3["@backend-developer-c"]
    E -->|"React"| G1["@frontend-developer-react"]
    E -->|"Vue"| G2["@frontend-developer-vue"]
    E -->|"Angular"| G3["@frontend-developer-angular"]
    F1 --> H{"Test Engineer"}
    F2 --> H
    F3 --> H
    G1 --> H
    G2 --> H
    G3 --> H
    H -->|"Node.js"| TE1["@test-engineer"]
    H -->|"Python"| TE2["@pytest-tester"]
    H -->|"C"| TE3["@test-engineer-c"]
    TE1 --> I["@qa-analyst"]
    TE2 --> I
    TE3 --> I
    I --> J{"Code Review"}
    J -->|"Node.js"| CR1["@code-reviewer"]
    J -->|"Python"| CR2["@code-reviewer-python"]
    J -->|"C"| CR3["@code-reviewer-c"]
    CR1 --> K["@merge-request"]
    CR2 --> K
    CR3 --> K
    K --> L["Merge & Deploy"]
```

```mermaid
sequenceDiagram
    participant U as User
    participant PM as @pm
    participant AR as @architect
    participant CA as @code-analyzer
    participant UXD as @ux-designer
    participant TL as @tech-lead
    participant BD as @backend-developer
    participant FD as @frontend-developer-X
    participant TE as @test-engineer
    participant QA as @qa-analyst
    participant CR as @code-reviewer
    participant MR as @merge-request

    U->>PM: Solicita feature/bug
    PM-->>U: Story criada (STORY-XXX.md)
    U->>AR: Solicita plano técnico
    AR->>CA: Solicita code analysis (se necessário)
    CA-->>AR: STORY-XXX-code-analysis.md
    AR->>UXD: Solicita UX spec (se UI work)
    UXD-->>AR: STORY-XXX-ux-spec.md
    AR-->>TL: technical-analysis.md (linguagem + framework)
    TL->>BD: Delegar backend (language-specific)
    TL->>FD: Delegar frontend (framework-specific)
    par Execução paralela
        BD-->>TL: Código + testes unitários
        FD-->>TL: Código + testes unitários
    end
    TL->>TE: Solicita suíte completa (integration/E2E/flow)
    TE-->>TL: Resultados e cobertura ≥90%
    TL->>QA: Envia build + evidências
    QA-->>TL: QA Report
    TL->>CR: Submete para revisão
    CR-->>TL: Code Review Report
    TL->>MR: Monta PR com rastreabilidade
    MR-->>U: PR pronto para merge/deploy
```

[⬆️ Voltar ao Índice](#indice)

---

<a name="sec3"></a>

## 🤖 3. Agentes – Resumo de Responsabilidades

### Agentes Compartilhados (todas as linguagens)

| # | Agente | Arquivo | Papel |
|---|--------|---------|-------|
| 1 | `@pm` | `pm.md` | Cria User Stories com Critério de aceite |
| 2 | `@architect` | `architect.md` | Cria plano técnico e decomposição de tarefas |
| 3 | `@tech-lead` | `tech-lead.md` | Coordena execução e delega para agentes |
| 4 | `@ux-designer` | `ux-designer.md` | Cria especificações UX/UI para stories com frontend |
| 5 | `@frontend-developer` | `frontend-developer.md` | Implementa frontend (genérico/fallback) |
| 6 | `@qa-analyst` | `qa-analyst.md` | Valida Critério de aceite e qualidade |
| 7 | `@merge-request` | `merge-request.md` | Criação de MR/PR com rastreabilidade |
| 8 | `@doc-writer` | `doc-writer.md` | Documentação técnica |

### Agentes por Linguagem (Backend)

| Papel | Node.js | Python | C |
|-------|---------|--------|---|
| Code Analyzer | `@code-analyzer` | `@code-analyzer-python` | `@code-analyzer-c` |
| Backend Dev | `@backend-developer` | `@backend-developer-python` | `@backend-developer-c` |
| Test Engineer | `@test-engineer` | `@pytest-tester` | `@test-engineer-c` |
| Code Reviewer | `@code-reviewer` | `@code-reviewer-python` | `@code-reviewer-c` |
| Bug Fixer | `@bug-fixer-nodejs` | `@bug-fixer-python` | `@bug-fixer-c` |

### Agentes por Framework (Frontend)

| Framework | Agente | Arquivo | Especialização |
|-----------|--------|---------|---------------|
| React/Next.js | `@frontend-developer-react` | `frontend-developer-react.md` | React 18+, Next.js 14+, Zustand/Redux, shadcn/ui, Tailwind |
| Vue/Nuxt | `@frontend-developer-vue` | `frontend-developer-vue.md` | Vue 3+, Nuxt 3+, Pinia, Vuetify/PrimeVue, VueUse |
| Angular | `@frontend-developer-angular` | `frontend-developer-angular.md` | Angular 17+, NgRx, Angular Material, RxJS, Signals |
| Genérico | `@frontend-developer` | `frontend-developer.md` | Fallback para Svelte, outros ou multi-framework |

[⬆️ Voltar ao Índice](#indice)

---

<a name="sec4"></a>

## 🧭 4. Arquitetura de Routing Multi-Linguagem

O workflow utiliza **agentes genéricos de orquestração** (que coordenam processos) e **agentes especializados por linguagem/framework** (que produzem artefatos de código). Esta arquitetura segue o padrão de equipes reais: PM, Tech Lead e QA trabalham com múltiplas tecnologias, enquanto desenvolvedores e reviewers se especializam. Agentes de frontend são especializados **por framework** (React/Vue/Angular), e um **UX Designer** produz especificações de design antes da implementação.

### Por que Orquestradores são Genéricos?

| Agente | Papel | Produz código? | Conteúdo language-specific | Decisão |
|--------|-------|---------------|--------------------------|--------|
| `@architect` | Decompõe stories em tarefas e atribui agentes | ❌ Nunca | 6% (apenas tabela de routing) | **Genérico** — auto-detecta linguagem + framework |
| `@tech-lead` | Coordena execução, delega, valida qualidade | ❌ Nunca | 8% (routing + comandos de validação) | **Genérico** — recebe linguagem do architect |
| `@ux-designer` | Cria especificações UX/UI para frontend | ❌ Nunca | 0% (design tokens, não código) | **Genérico** — framework-agnostic |
| `@qa-analyst` | Valida critérios de aceite e executa testes | ❌ Nunca | 13% (comandos de teste) | **Genérico** — metodologia idêntica |

### Por que Implementadores são Especializados?

| Agente | Papel | Produz código? | Conteúdo language-specific | Decisão |
|--------|-------|---------------|--------------------------|--------|
| `@backend-developer-X` | Escreve código backend | ✅ 100% do output | 100% (frameworks, patterns, APIs) | **Especializado por linguagem** |
| `@frontend-developer-X` | Escreve código frontend | ✅ 100% do output | 100% (framework, state, testing) | **Especializado por framework** |
| `@code-reviewer-X` | Revisa código com critérios da linguagem | ❌ Mas avalia código | 100% (regras, vulnerabilidades) | **Especializado por linguagem** |
| `@test-engineer-X` | Escreve testes com frameworks da linguagem | ✅ 100% do output | 100% (frameworks, assertions) | **Especializado por linguagem** |
| `@bug-fixer-X` | Diagnostica e corrige bugs | ✅ 100% do output | 100% (debugging, patterns) | **Especializado por linguagem** |
| `@code-analyzer-X` | Analisa codebase para contexto técnico | ❌ Mas precisa entender deeply | 100% (parsers, patterns) | **Especializado por linguagem** |

### Como a Linguagem e o Framework são Detectados

O `@architect` (Etapa 2) detecta automaticamente a **linguagem backend** e o **framework frontend** do projeto:

**Detecção de Linguagem Backend:**

| Arquivo encontrado | Linguagem detectada | Agentes ativados |
|-------------------|--------------------|-----------------|
| `package.json`, `tsconfig.json`, `.eslintrc` | **Node.js** | `@code-analyzer`, `@backend-developer`, `@test-engineer`, `@code-reviewer`, `@bug-fixer-nodejs` |
| `pyproject.toml`, `requirements.txt`, `manage.py` | **Python** | `@code-analyzer-python`, `@backend-developer-python`, `@pytest-tester`, `@code-reviewer-python`, `@bug-fixer-python` |
| `CMakeLists.txt`, `Makefile`, `meson.build`, `*.c`/`*.h` | **C** | `@code-analyzer-c`, `@backend-developer-c`, `@test-engineer-c`, `@code-reviewer-c`, `@bug-fixer-c` |

**Detecção de Framework Frontend** (quando a story envolve UI):

| Indicador | Framework | Agente frontend |
|-----------|-----------|----------------|
| `react` em deps, `next.config.*`, `.jsx`/`.tsx` | **React** | `@frontend-developer-react` |
| `vue` em deps, `nuxt.config.*`, `.vue` files | **Vue** | `@frontend-developer-vue` |
| `angular.json`, `@angular/core` em deps | **Angular** | `@frontend-developer-angular` |
| Nenhum detectado / outro | **Genérico** | `@frontend-developer` |

### Fluxo de Decisão de Routing

```mermaid
flowchart LR
    A["@pm cria story"] --> B["@architect lê story"]
    B --> C{"Detectar linguagem<br>+ framework"}
    C -->|package.json| D["Node.js"]
    C -->|pyproject.toml| E["Python"]
    C -->|CMakeLists.txt| F["C"]
    D --> CA["Solicita @code-analyzer-X<br>(se necessário)"]
    E --> CA
    F --> CA
    CA --> UX{"UI work?"}
    UX -->|Sim| UXD["@ux-designer<br>cria UX spec"]
    UX -->|Não| G
    UXD --> FW{"Framework?"}
    FW -->|React| FR["@frontend-developer-react"]
    FW -->|Vue| FV["@frontend-developer-vue"]
    FW -->|Angular| FA["@frontend-developer-angular"]
    FR --> G["Cria technical-analysis.md<br>(linguagem + framework)"]
    FV --> G
    FA --> G
    G --> H["@tech-lead lê<br>technical-analysis.md"]
    H --> I["Usa tabela de routing<br>para selecionar agentes"]
    I --> J["Delega para agentes<br>corretos"]
```

**Propagação da linguagem, framework e integração**: O `@architect` detecta a linguagem backend, o framework frontend, e determina o **padrão de integração frontend-backend** (fullstack vs SPA, API client, auth flow, CORS/proxy). Solicita code analysis ao `@code-analyzer-X` e UX spec ao `@ux-designer` (quando necessário), e registra tudo no documento `STORY-XXX-technical-analysis.md`. O `@tech-lead` lê esse documento, usa as tabelas de routing para selecionar os agentes corretos, e **passa o padrão de integração ao frontend agent**. Os frontend agents leem o `technical-analysis.md` e seguem as integration guidelines para usar a API client, auth strategy e rendering mode corretos para a linguagem backend do projeto.

### Tabela Completa de Routing

| Etapa | Agente Genérico | Node.js | Python | C |
|-------|----------------|---------|--------|---|
| 1. Story | `@pm` | `@pm` | `@pm` | `@pm` |
| 2. Plano Técnico | `@architect` | `@architect` | `@architect` | `@architect` |
| 2a. Code Analysis | (solicitado pelo `@architect`) | `@code-analyzer` | `@code-analyzer-python` | `@code-analyzer-c` |
| 2b. UX Design | `@ux-designer` (se UI) | `@ux-designer` | `@ux-designer` | N/A |
| 3. Coordenação | `@tech-lead` | `@tech-lead` | `@tech-lead` | `@tech-lead` |
| 4. Backend | — | `@backend-developer` | `@backend-developer-python` | `@backend-developer-c` |
| 5. Frontend | (por framework detectado) | `@frontend-developer-react` / `vue` / `angular` | `@frontend-developer-react` / `vue` / `angular` | N/A |
| 6. Testes | — | `@test-engineer` | `@pytest-tester` | `@test-engineer-c` |
| 7. QA | `@qa-analyst` | `@qa-analyst` | `@qa-analyst` | `@qa-analyst` |
| 8. Review | — | `@code-reviewer` | `@code-reviewer-python` | `@code-reviewer-c` |
| 9. MR | `@merge-request` | `@merge-request` | `@merge-request` | `@merge-request` |

[⬆️ Voltar ao Índice](#indice)

---

<a name="sec5"></a>

## 📖 5. Detalhe de Cada Etapa

### Etapa 1: Definição de Requisitos (`@pm`)

**Entrada**: Requisito do usuário (feature request, bug report, ideia)  
**Saída**: `docs/stories/STORY-XXX.md`  
**Próximo passo**: `@architect`

O Product Manager transforma requisitos vagos em User Stories estruturadas com:
- Formato "Como/Eu quero/Para que"
- Critérios de aceite verificáveis (DADO-QUANDO-ENTÃO)
- Dependências, riscos e cenários de teste
- Definition of Done

### Etapa 2: Planejamento Técnico (`@architect`)

**Entrada**: User Story (`STORY-XXX.md`)  
**Saída**: `docs/stories/STORY-XXX-technical-analysis.md` (com linguagem + framework detectados)  
**Saída opcional**: `docs/stories/STORY-XXX-ux-spec.md` (se story envolve UI)  
**Próximo passo**: `@tech-lead`

O Architect é o **primeiro agente técnico** após o PM. Seu workflow interno:

1. Lê a story do `@pm`
2. **Detecta a linguagem backend** via build files (`package.json`, `pyproject.toml`, `CMakeLists.txt`)
3. **Detecta o framework frontend** (se a story envolve UI): React, Vue, Angular ou genérico
4. **Solicita code analysis** ao `@code-analyzer-X` da linguagem detectada (quando necessário):
   - **Node.js**: `@code-analyzer` — Express/Koa/Fastify/NestJS, TypeScript, ESLint patterns
   - **Python**: `@code-analyzer-python` — Django/FastAPI/Flask, Pydantic, ORM, imports, async
   - **C**: `@code-analyzer-c` — headers, build system, memory patterns, ABI, libraries
   - **Quando obrigatório**: features que modificam código existente, refactoring, mudanças arquiteturais
   - **Quando opcional**: bug fixes simples, features isoladas, documentação
5. **Solicita UX spec** ao `@ux-designer` (quando a story envolve UI):
   - Produz `STORY-XXX-ux-spec.md` com design tokens, component specs, responsive strategy, app-like patterns
   - **Quando obrigatório**: novas páginas, redesigns, features com interação complexa
   - **Quando opcional**: bug fixes visuais simples, ajustes de texto
6. Cria o plano técnico com: decomposição em tarefas atômicas, atribuição de agentes por linguagem + framework, ordem de execução, avaliação de riscos
7. Salva `STORY-XXX-technical-analysis.md` com linguagem E framework registrados
8. Delega ao `@tech-lead` com referências a todos os documentos

> ⚠️ **Architect NUNCA implementa código** — apenas analisa, planeja e delega.

### Etapa 3: Coordenação (`@tech-lead`)

**Entrada**: User Story + Technical Analysis + Code Analysis + UX Spec (se existir)  
**Saída**: Implementação completa coordenada

O Tech Lead executa o plano do Architect:
- Lê `technical-analysis.md` (que contém a linguagem + framework detectados)
- Cria branch e TODO list
- Delega backend para agentes por linguagem (Node.js/Python/C)
- Delega frontend para agentes por framework (React/Vue/Angular)
- Passa `STORY-XXX-ux-spec.md` para o frontend developer (se existir)
- Coordena execução paralela (máx. 2 agentes)
- Gerencia git workflow e commits
- Valida Definition of Done

### Etapa 4: Implementação (Backend / Frontend)

**Entrada**: Tarefas do Technical Analysis + UX Spec (frontend)  
**Saída**: Código implementado + testes unitários

**Backend** — o `@tech-lead` seleciona por linguagem:
- **Node.js**: `@backend-developer` (Jest, ESLint, TypeScript)
- **Python**: `@backend-developer-python` (pytest, Ruff, mypy)
- **C**: `@backend-developer-c` (Unity/CMocka, cppcheck, ASan/UBSan/Valgrind)

**Frontend** — o `@tech-lead` seleciona por framework:
- **React**: `@frontend-developer-react` (Next.js, Zustand/Redux, shadcn/ui, Tailwind, Vitest)
- **Vue**: `@frontend-developer-vue` (Nuxt, Pinia, Vuetify/PrimeVue, VueUse, Vitest)
- **Angular**: `@frontend-developer-angular` (Angular CLI, NgRx, Angular Material, RxJS, Jest/Karma)
- **Genérico**: `@frontend-developer` (fallback para Svelte, outros ou multi-framework)

Todos seguem: UX spec (se disponivel), testes obrigatórios (≥90% cobertura), responsive design, app-like UX, Implementation Report ao finalizar

### Etapa 5: Testes Dedicados (Test Engineer)

**Entrada**: Código implementado + Critério de aceite  
**Saída**: Suítes de testes completas

O `@tech-lead` seleciona o test engineer correto:
- **Node.js**: `@test-engineer` (Jest/Vitest, Supertest, Playwright)
- **Python**: `@pytest-tester` (pytest, httpx, pytest-cov, pytest-asyncio)
- **C**: `@test-engineer-c` (Unity/CMocka, gcov/lcov, ASan/UBSan/Valgrind)

Todos seguem: full suite execution, zero skipped tests, regression prevention, cobertura ≥90%

### Etapa 6: Validação QA (`@qa-analyst`)

**Entrada**: Código + testes + Critério de aceite  
**Saída**: QA Validation Report

O QA Analyst valida que tudo funciona:
- Detecta a linguagem via build files (redundância de segurança)
- Executa todos os testes automatizados com o comando correto (`yarn test` / `pytest` / `ctest`)
- Verifica cada critério de aceite (DADO-QUANDO-ENTÃO)
- Testes manuais de fluxos críticos
- Documenta falhas com severidade
- **Nunca modifica código** — apenas valida

### Etapa 7: Code Review

**Entrada**: Código + QA Report  
**Saída**: Code Review Report

O `@tech-lead` seleciona o reviewer correto:
- **Node.js**: `@code-reviewer` (ESLint, security, OWASP)
- **Python**: `@code-reviewer-python` (type safety, Ruff, Bandit, async correctness)
- **C**: `@code-reviewer-c` (memory safety, UB, buffer overflows, CWE Top 25)

Todos focam em: segurança, performance, maintainability, severidade (🔴🟡🟢), sugestões concretas

### Etapa 8: Merge Request (`@merge-request`)

**Entrada**: Todos os relatórios anteriores + git data  
**Saída**: PR/MR completo e pronto para merge

Cria um PR com rastreabilidade completa:
- Linkagem com a story
- Evidência de testes e cobertura
- Resumo de QA e Code Review
- Deployment notes e breaking changes

[⬆️ Voltar ao Índice](#indice)

---

<a name="sec6"></a>

## 🔁 6. Workflow Completo por Linguagem

### Node.js — Workflow Completo

```mermaid
sequenceDiagram
    participant U as User
    participant PM as @pm
    participant CA as @code-analyzer
    participant UXD as @ux-designer
    participant AR as @architect
    participant TL as @tech-lead
    participant BD as @backend-developer
    participant FD as @frontend-developer-X
    participant TE as @test-engineer
    participant QA as @qa-analyst
    participant CR as @code-reviewer
    participant MR as @merge-request

    U->>PM: Requisito de negócio
    PM-->>U: STORY-XXX.md
    AR->>CA: Solicita code analysis (Node.js)
    CA-->>AR: STORY-XXX-code-analysis.md
    AR->>UXD: Solicita UX spec (se UI work)
    UXD-->>AR: STORY-XXX-ux-spec.md
    AR-->>TL: technical-analysis.md (lang=nodejs, framework=react/vue/angular)
    TL->>BD: Delega backend (Express/Fastify)
    TL->>FD: Delega frontend (framework-specific + UX spec)
    par Paralelo (máx 2)
        BD-->>TL: Código + Jest unit tests
        FD-->>TL: Código + Vitest tests (app-like UX)
    end
    TL->>TE: Suíte completa (Jest/Supertest/Playwright)
    TE-->>TL: Cobertura ≥90%
    TL->>QA: yarn test --coverage
    QA-->>TL: QA Report
    TL->>CR: Review (ESLint, OWASP, TypeScript)
    CR-->>TL: Code Review Report
    TL->>MR: PR com rastreabilidade
    MR-->>U: PR pronto
```

**Agentes utilizados**: `@pm` → `@architect` (solicita `@code-analyzer` + `@ux-designer`) → `@tech-lead` → `@backend-developer` + `@frontend-developer-react`/`vue`/`angular` → `@test-engineer` → `@qa-analyst` → `@code-reviewer` → `@merge-request`

**Quality gates Node.js**: `yarn test --coverage` (≥90%), `yarn lint` (zero warnings), `yarn tsc --noEmit` (zero errors)

### Python — Workflow Completo

```mermaid
sequenceDiagram
    participant U as User
    participant PM as @pm
    participant CA as @code-analyzer-python
    participant UXD as @ux-designer
    participant AR as @architect
    participant TL as @tech-lead
    participant BD as @backend-developer-python
    participant FD as @frontend-developer-X
    participant TE as @pytest-tester
    participant QA as @qa-analyst
    participant CR as @code-reviewer-python
    participant MR as @merge-request

    U->>PM: Requisito de negócio
    PM-->>U: STORY-XXX.md
    AR->>CA: Solicita code analysis (Python)
    CA-->>AR: STORY-XXX-code-analysis.md
    AR->>UXD: Solicita UX spec (se UI work)
    UXD-->>AR: STORY-XXX-ux-spec.md
    AR-->>TL: technical-analysis.md (lang=python, framework=react/vue/angular)
    TL->>BD: Delega backend (FastAPI/Django/Flask)
    TL->>FD: Delega frontend (se UI, framework-specific)
    par Paralelo (máx 2)
        BD-->>TL: Código + pytest unit tests
        FD-->>TL: Código + Vitest tests (app-like UX)
    end
    TL->>TE: Suíte completa (pytest/httpx/pytest-asyncio)
    TE-->>TL: Cobertura ≥90%
    TL->>QA: pytest --cov
    QA-->>TL: QA Report
    TL->>CR: Review (Ruff, Bandit, mypy, async)
    CR-->>TL: Code Review Report
    TL->>MR: PR com rastreabilidade
    MR-->>U: PR pronto
```

**Agentes utilizados**: `@pm` → `@architect` (solicita `@code-analyzer-python` + `@ux-designer`) → `@tech-lead` → `@backend-developer-python` + `@frontend-developer-X` → `@pytest-tester` → `@qa-analyst` → `@code-reviewer-python` → `@merge-request`

**Quality gates Python**: `pytest --cov` (≥90%), `ruff check .` (zero warnings), `mypy .` (zero errors)

### C — Workflow Completo

```mermaid
sequenceDiagram
    participant U as User
    participant PM as @pm
    participant CA as @code-analyzer-c
    participant AR as @architect
    participant TL as @tech-lead
    participant BD as @backend-developer-c
    participant TE as @test-engineer-c
    participant QA as @qa-analyst
    participant CR as @code-reviewer-c
    participant MR as @merge-request

    U->>PM: Requisito de negócio
    PM-->>U: STORY-XXX.md
    AR->>CA: Solicita code analysis (C)
    CA-->>AR: STORY-XXX-code-analysis.md
    AR-->>TL: STORY-XXX-technical-analysis.md (lang=c)
    TL->>BD: Delega backend (C systems/libs)
    BD-->>TL: Código + Unity/CMocka unit tests
    TL->>TE: Suíte completa (Unity/CMocka + sanitizers)
    TE-->>TL: Cobertura ≥90% + ASan/UBSan/Valgrind clean
    TL->>QA: ctest + valgrind
    QA-->>TL: QA Report
    TL->>CR: Review (memory safety, UB, CWE Top 25)
    CR-->>TL: Code Review Report
    TL->>MR: PR com rastreabilidade
    MR-->>U: PR pronto
```

**Agentes utilizados**: `@pm` → `@architect` (solicita `@code-analyzer-c`) → `@tech-lead` → `@backend-developer-c` → `@test-engineer-c` → `@qa-analyst` → `@code-reviewer-c` → `@merge-request`

**Quality gates C**: `ctest` (≥90% gcov), `cppcheck --enable=all` + `clang-tidy` (zero warnings), `-Wall -Wextra -Werror -Wpedantic` (zero warnings), `-fsanitize=address,undefined` + `valgrind` (zero errors)

[⬆️ Voltar ao Índice](#indice)

---

<a name="sec7"></a>

## 🚀 7. Exemplos de Prompts

### 7.1 Fluxo Completo a partir do `@pm` (pipeline inteiro)

#### Genérico (language-agnostic — architect detecta tudo)

```text
@pm
Preciso implementar autenticação OAuth2 com login social (Google e GitHub).
O usuário deve poder criar conta e fazer login usando suas contas existentes.
Incluir refresh token e logout.

Após criar a story, execute automaticamente:
1. @architect para plano técnico
   - Detecta linguagem backend (Node.js/Python/C) via build files
   - Detecta framework frontend (React/Vue/Angular) via deps
   - Solicita @code-analyzer-X para análise de código existente
   - Solicita @ux-designer para UX spec (se UI work)
   - Determina padrão de integração frontend-backend
   - Salva technical-analysis.md com tudo acima
2. @tech-lead para coordenar implementação completa
3. @qa-analyst para validar Critério de aceite
4. @code-reviewer-X para revisão final
5. @merge-request para criar o PR
```

> 💡 Este é o prompt mais simples possível. O `@architect` detecta tudo automaticamente e o `@tech-lead` roteia para os agentes corretos.

#### Node.js — Com Frontend React

```text
@pm
Preciso implementar autenticação OAuth2 com login social (Google e GitHub)
no sistema Node.js/Express. O usuário deve poder criar conta e fazer login
usando suas contas existentes. Incluir refresh token, logout e UI de login.

Após criar a story, execute automaticamente:
1. @architect para plano técnico
   - Detecta Node.js → solicita @code-analyzer para análise
   - Detecta React → seleciona @frontend-developer-react
   - Solicita @ux-designer para UX spec da UI de login
   - Define integração: Node.js fullstack (shared types, NextAuth)
2. @tech-lead para coordenar
   - @backend-developer para OAuth endpoints (Express/Fastify)
   - @frontend-developer-react para UI de login (seguindo UX spec + integration pattern)
   - @test-engineer para testes completos (Jest/Vitest)
3. @qa-analyst para validar (usa yarn test)
4. @code-reviewer para revisão
5. @merge-request para criar o PR
```

#### Node.js — Sem Frontend (backend only)

```text
@pm
Preciso implementar uma API REST de gestão de inventário em Node.js.
CRUD de produtos com validação Zod, paginação, filtros e autenticação JWT.
Sem interface gráfica — apenas API.

Após criar a story, execute automaticamente:
1. @architect para plano técnico
   - Detecta Node.js → solicita @code-analyzer
   - Sem frontend detectado → pula UX e frontend agents
2. @tech-lead para coordenar
   - @backend-developer para API endpoints
   - @test-engineer para testes (unit + integration + E2E com Supertest)
3. @qa-analyst para validar
4. @code-reviewer para revisão
5. @merge-request para criar o PR
```

#### Python — Com Frontend Vue

```text
@pm
Preciso implementar um dashboard de analytics em FastAPI com frontend Vue.
O dashboard deve mostrar gráficos de vendas, filtros por período e exportação CSV.

Após criar a story, execute automaticamente:
1. @architect para plano técnico
   - Detecta Python → solicita @code-analyzer-python
   - Detecta Vue → seleciona @frontend-developer-vue
   - Solicita @ux-designer para UX spec do dashboard
   - Define integração: Python SPA (Vite proxy, CORS, openapi-typescript, JWT)
2. @tech-lead para coordenar
   - @backend-developer-python para API FastAPI
   - @frontend-developer-vue para dashboard UI (seguindo UX spec + integration pattern)
   - @pytest-tester para testes Python (pytest + httpx)
3. @qa-analyst para validar (usa pytest)
4. @code-reviewer-python para revisão
5. @merge-request para criar o PR
```

#### Python — Sem Frontend (backend only)

```text
@pm
Preciso implementar um serviço de processamento de filas com Celery e FastAPI.
Workers para envio de emails em batch, com retry policy e dead letter queue.
Apenas API e workers — sem interface gráfica.

Após criar a story, execute automaticamente:
1. @architect para plano técnico
   - Detecta Python → solicita @code-analyzer-python
   - Sem frontend → pula UX e frontend agents
2. @tech-lead para coordenar
   - @backend-developer-python para API + workers Celery
   - @pytest-tester para testes (unit + integration)
3. @qa-analyst para validar
4. @code-reviewer-python para revisão
5. @merge-request para criar o PR
```

#### C — Sem Frontend (systems programming)

```text
@pm
Preciso implementar um parser de protocolo binário em C com suporte
a JSON config (cJSON), logging estruturado e validação de checksums.

Após criar a story, execute automaticamente:
1. @architect para plano técnico
   - Detecta C → solicita @code-analyzer-c
   - C nunca tem frontend → pula UX e frontend agents
2. @tech-lead para coordenar
   - @backend-developer-c para parser + config loader
   - @test-engineer-c para testes (Unity/CMocka + sanitizers + Valgrind)
3. @qa-analyst para validar (usa ctest + valgrind)
4. @code-reviewer-c para revisão (memory safety, UB)
5. @merge-request para criar o PR
```

### 7.2 Fluxo Completo a partir do `@architect` (story já existe)

> Use quando a story do PM já foi criada e você quer iniciar o planejamento técnico.

#### Genérico

```text
@architect
Crie o plano técnico para STORY-123.
Story em docs/stories/STORY-123.md
Detecte a linguagem, framework e analise o código existente.
Salve o plano em docs/stories/STORY-123-technical-analysis.md

Após o plano, execute:
1. @tech-lead para coordenar implementação completa
2. @qa-analyst para validar
3. @code-reviewer-X para revisão
4. @merge-request para criar o PR
```

#### Node.js (com frontend Angular)

```text
@architect
Crie o plano técnico para STORY-200 (dashboard de métricas).
Story em docs/stories/STORY-200.md
Solicite @code-analyzer para análise do código Node.js existente.
Solicite @ux-designer para UX spec do dashboard.
Inclua o padrão de integração Node.js + Angular no technical-analysis.

Após o plano:
@tech-lead execute STORY-200 — implementação completa até o PR.
```

#### Python

```text
@architect
Crie o plano técnico para STORY-456 (API de usuários FastAPI).
Story em docs/stories/STORY-456.md
Solicite @code-analyzer-python para análise do código existente.
Sem frontend nesta story — apenas backend.

Após o plano:
@tech-lead execute STORY-456 — implementação completa até o PR.
```

#### C

```text
@architect
Crie o plano técnico para STORY-789 (parser de protocolo binário).
Story em docs/stories/STORY-789.md
Solicite @code-analyzer-c para análise do código C existente.

Após o plano:
@tech-lead execute STORY-789 — implementação completa até o PR.
```

### 7.3 Fluxo Completo via `@tech-lead` (plano técnico já existe)

```text
@tech-lead
Execute a story STORY-123.
Documentos disponíveis em docs/stories/.
Siga o fluxo completo: implementação → testes → QA → review → MR.
```

> O `@tech-lead` lê o `technical-analysis.md` do `@architect` onde linguagem, framework e integration pattern já estão registrados. Usa as tabelas de routing internas para delegar aos agentes corretos.

### 7.4 Uso Parcial — Backend Only (sem frontend)

> Para stories que envolvem apenas backend (API, serviços, workers) sem interface gráfica.

**Node.js — Backend only:**

```text
@backend-developer
Implemente os endpoints de OAuth conforme docs/stories/STORY-123-technical-analysis.md
Critério de aceite em docs/stories/STORY-123.md

Após implementar:
@test-engineer — testes completos (unit + integration + E2E com Supertest)
@qa-analyst — validar Critério de aceite
@code-reviewer — revisão de segurança e performance
```

**Python — Backend only:**

```text
@backend-developer-python
Implemente os endpoints de usuários em FastAPI conforme docs/stories/STORY-456-technical-analysis.md
Critério de aceite em docs/stories/STORY-456.md

Após implementar:
@pytest-tester — testes completos (unit + integration + E2E com httpx)
@qa-analyst — validar Critério de aceite
@code-reviewer-python — revisão de type safety e async correctness
```

**C — Backend only:**

```text
@backend-developer-c
Implemente o parser de protocolo conforme docs/stories/STORY-789-technical-analysis.md
Critério de aceite em docs/stories/STORY-789.md

Após implementar:
@test-engineer-c — testes completos (Unity/CMocka + sanitizers + Valgrind)
@qa-analyst — validar (ctest + valgrind)
@code-reviewer-c — revisão de memory safety e undefined behavior
```

### 7.5 Uso Parcial — Frontend Only (sem backend)

> Para stories que envolvem apenas mudanças de UI, sem alterações no backend.

**React/Next.js:**

```text
@frontend-developer-react
Implemente a UI de login social conforme docs/stories/STORY-123-technical-analysis.md
UX spec em docs/stories/STORY-123-ux-spec.md
Critério de aceite em docs/stories/STORY-123.md
Siga o integration pattern do technical-analysis (fullstack vs SPA, API client, auth).

Após implementar:
@test-engineer — testes de componentes (Vitest + React Testing Library)
@qa-analyst — validar Critério de aceite
@code-reviewer — revisão de acessibilidade e performance
```

**Vue/Nuxt:**

```text
@frontend-developer-vue
Implemente o dashboard de analytics conforme docs/stories/STORY-456-technical-analysis.md
UX spec em docs/stories/STORY-456-ux-spec.md
Critério de aceite em docs/stories/STORY-456.md
Siga o integration pattern do technical-analysis (SPA + proxy + CORS).

Após implementar:
@pytest-tester ou @test-engineer — testes de componentes (Vitest + Vue Test Utils)
@qa-analyst — validar Critério de aceite
@code-reviewer-python ou @code-reviewer — revisão
```

**Angular:**

```text
@frontend-developer-angular
Implemente o módulo de relatórios conforme docs/stories/STORY-789-technical-analysis.md
UX spec em docs/stories/STORY-789-ux-spec.md
Critério de aceite em docs/stories/STORY-789.md

Após implementar:
@test-engineer — testes de componentes (Jest/Karma + Angular TestBed)
@qa-analyst — validar Critério de aceite
@code-reviewer — revisão de acessibilidade e performance
```

### 7.6 Uso Parcial — QA Only (validação isolada)

> Para validar uma implementação já feita, sem executar o pipeline completo.

```text
@qa-analyst
Valide a implementação da STORY-123.
Critério de aceite em docs/stories/STORY-123.md
```

> O `@qa-analyst` é language-agnostic. Detecta a linguagem via build files e executa automaticamente:
> - **Node.js**: `yarn test` / `npm test`
> - **Python**: `pytest`
> - **C**: `ctest` + `valgrind`

**QA com contexto adicional:**

```text
@qa-analyst
Valide a implementação da STORY-456 (API de usuários FastAPI).
Critério de aceite em docs/stories/STORY-456.md
Technical analysis em docs/stories/STORY-456-technical-analysis.md
Verifique especialmente: validação Pydantic, auth JWT, paginação e filtros.
```

### 7.7 Uso Parcial — Tester Only (criar/executar testes)

> Para criar ou complementar testes de código já implementado.

**Node.js:**

```text
@test-engineer
Crie testes completos (unit, integration, E2E) para o módulo de OAuth em src/auth/.
Critério de aceite em docs/stories/STORY-123.md
Cobertura mínima: ≥90%. Zero testes skipped.
```

**Python:**

```text
@pytest-tester
Crie testes completos (unit, integration, E2E) para o módulo de usuários em app/users/.
Critério de aceite em docs/stories/STORY-456.md
Cobertura mínima: ≥90%. Use pytest + httpx/TestClient.
```

**C:**

```text
@test-engineer-c
Crie testes completos (unit, integration, sanitizers) para o parser em src/parser/.
Critério de aceite em docs/stories/STORY-789.md
Cobertura mínima: ≥90% (gcov). Valide com ASan, UBSan e Valgrind.
```

### 7.8 Referência Rápida — Agentes Individuais

> Prompts mínimos para uso direto de cada agente.

#### Agentes Genéricos (language-agnostic)

| Agente | Prompt mínimo |
|--------|---------------|
| `@pm` | `Crie a User Story para [feature]. Inclua Critério de aceite.` |
| `@architect` | `Crie o plano técnico para STORY-XXX. Story em docs/stories/STORY-XXX.md` |
| `@tech-lead` | `Execute STORY-XXX. Docs em docs/stories/. Fluxo completo até o PR.` |
| `@ux-designer` | `Crie a UX spec para STORY-XXX. Story em docs/stories/STORY-XXX.md` |
| `@qa-analyst` | `Valide STORY-XXX. Critério de aceite em docs/stories/STORY-XXX.md` |
| `@merge-request` | `Crie o PR para STORY-XXX. Docs em docs/stories/.` |

#### Code Analyzer (por linguagem)

| Linguagem | Prompt |
|-----------|--------|
| Node.js | `@code-analyzer Analise [módulo] em [path/] para STORY-XXX.` |
| Python | `@code-analyzer-python Analise [módulo] em [path/] para STORY-XXX.` |
| C | `@code-analyzer-c Analise [módulo] em [path/] para STORY-XXX.` |

#### Backend Developer (por linguagem)

| Linguagem | Prompt |
|-----------|--------|
| Node.js | `@backend-developer Implemente conforme docs/stories/STORY-XXX-technical-analysis.md` |
| Python | `@backend-developer-python Implemente conforme docs/stories/STORY-XXX-technical-analysis.md` |
| C | `@backend-developer-c Implemente conforme docs/stories/STORY-XXX-technical-analysis.md` |

#### Frontend Developer (por framework)

| Framework | Prompt |
|-----------|--------|
| React | `@frontend-developer-react Implemente conforme technical-analysis.md + ux-spec.md` |
| Vue | `@frontend-developer-vue Implemente conforme technical-analysis.md + ux-spec.md` |
| Angular | `@frontend-developer-angular Implemente conforme technical-analysis.md + ux-spec.md` |
| Outro | `@frontend-developer Implemente conforme technical-analysis.md + ux-spec.md` |

#### Test Engineer (por linguagem)

| Linguagem | Prompt |
|-----------|--------|
| Node.js | `@test-engineer Crie testes para [módulo]. Cobertura ≥90%.` |
| Python | `@pytest-tester Crie testes para [módulo]. Cobertura ≥90%.` |
| C | `@test-engineer-c Crie testes para [módulo]. Cobertura ≥90% + sanitizers.` |

#### Code Reviewer (por linguagem)

| Linguagem | Prompt |
|-----------|--------|
| Node.js | `@code-reviewer Revise branch feat/STORY-XXX. Foco: segurança + performance.` |
| Python | `@code-reviewer-python Revise branch feat/STORY-XXX. Foco: type safety + async.` |
| C | `@code-reviewer-c Revise branch feat/STORY-XXX. Foco: memory safety + UB.` |

#### Bug Fixer (por linguagem)

| Linguagem | Prompt |
|-----------|--------|
| Node.js | `@bug-fixer-nodejs [descrição do bug]. Logs: [colar]` |
| Python | `@bug-fixer-python [descrição do bug]. Traceback: [colar]` |
| C | `@bug-fixer-c [descrição do bug]. ASan/core dump: [colar]` |

[⬆️ Voltar ao Índice](#indice)

---

<a name="sec8"></a>

## ⚙️ 8. Execução Manual vs Automática

### Modo Automático (Recomendado)

Use o prompt completo acima que encadeia todos os agentes. O `@tech-lead` coordena automaticamente cada etapa, delegando para os agentes especializados na ordem correta.

**Vantagem**: Fluxo consistente, sem esquecimento de etapas.

### Modo Manual (Step-by-Step)

Execute cada agente individualmente na ordem do fluxo. Os agentes genéricos (🔵) são os mesmos para todas as linguagens; os especializados (🟠) variam:

| Passo | Node.js | Python | C |
|-------|---------|--------|---|
| 1 🔵 | `@pm` | `@pm` | `@pm` |
| 2 🔵 | `@architect` | `@architect` | `@architect` |
| 3 🔵 | `@tech-lead` | `@tech-lead` | `@tech-lead` |
| 4 🟠 | `@backend-developer` | `@backend-developer-python` | `@backend-developer-c` |
| 4b 🟠 | `@frontend-developer-react`/`vue`/`angular` | `@frontend-developer-react`/`vue`/`angular` | N/A |
| 5 🟠 | `@test-engineer` | `@pytest-tester` | `@test-engineer-c` |
| 6 🔵 | `@qa-analyst` | `@qa-analyst` | `@qa-analyst` |
| 7 🟠 | `@code-reviewer` | `@code-reviewer-python` | `@code-reviewer-c` |
| 8 🔵 | `@merge-request` | `@merge-request` | `@merge-request` |

> 💡 **Nota**: O `@architect` (passo 2) solicita internamente o `@code-analyzer-X` e o `@ux-designer` (se UI work) quando necessário. Se preferir, você pode chamá-los manualmente **antes** do architect para fornecer as análises como input.

**Vantagem**: Controle total sobre cada etapa, possibilidade de ajustar entre passos.

### Modo Híbrido

Execute o PM manualmente, depois delegue tudo ao Tech Lead:

```text
@pm
[requisito detalhado]
```

Após revisar a story criada:

```text
@tech-lead
Execute STORY-XXX. Todos os documentos estão em docs/stories/.
Fluxo completo até o PR.
```

[⬆️ Voltar ao Índice](#indice)

---

<a name="sec9"></a>

## ⚠️ 9. Regras Críticas

### Quality Gates Obrigatórios

1. **Nenhuma implementação sem Story** — toda mudança precisa de User Story do `@pm`
2. **Testes são obrigatórios** — `@test-engineer` valida cobertura ≥90%
3. **QA é obrigatório** — nenhum código vai para review sem `@qa-analyst`
4. **Code Review é obrigatório** — nenhum merge sem `@code-reviewer`
5. **Paralelização limitada** — máximo 2 agentes em paralelo

### Padrões Unificados

| Padrão | Valor |
|--------|-------|
| Cobertura mínima | ≥90% |
| Branch coverage | ≥85% |
| Testes skipped | 0 (proibido) |
| Critério de aceite | 100% validados |
| Commits | Atomic, Conventional Commits |

[⬆️ Voltar ao Índice](#indice)

---

<a name="sec10"></a>

## 📁 10. Estrutura de Arquivos

### Agentes Compartilhados

```text
agentes/
├── pm.md                    # Product Manager
├── architect.md             # Architect (detecta linguagem + framework)
├── tech-lead.md             # Tech Lead (coordenação multi-linguagem)
├── ux-designer.md           # UX Designer (specs de design para frontend)
├── frontend-developer.md    # Frontend Genérico (fallback)
├── qa-analyst.md            # QA Specialist (multi-linguagem)
├── merge-request.md         # MR/PR Creator
└── doc-writer.md            # Documentation Writer
```

### Agentes Frontend (por framework)

```text
agentes/
├── frontend-developer-react.md    # React/Next.js Specialist
├── frontend-developer-vue.md      # Vue/Nuxt Specialist
└── frontend-developer-angular.md  # Angular Specialist
```

### Agentes Node.js

```text
agentes/
├── code-analyzer.md         # Code Analyzer (Node.js)
├── backend-developer.md     # Backend Node.js
├── test-engineer.md         # Test Engineer (Jest/Vitest)
├── code-reviewer.md         # Code Reviewer (Node.js)
└── bug-fixer-nodejs.md      # Bug Fixer Node.js
```

### Agentes Python

```text
agentes/
├── code-analyzer-python.md      # Code Analyzer (Python)
├── backend-developer-python.md  # Backend Python (Django/FastAPI/Flask)
├── pytest-tester.md             # Test Engineer (pytest)
├── code-reviewer-python.md      # Code Reviewer (Python)
└── bug-fixer-python.md          # Bug Fixer Python
```

### Agentes C

```text
agentes/
├── code-analyzer-c.md       # Code Analyzer (C)
├── backend-developer-c.md   # Backend C (systems/servers/libs)
├── test-engineer-c.md       # Test Engineer (Unity/CMocka + sanitizers)
├── code-reviewer-c.md       # Code Reviewer (C)
└── bug-fixer-c.md           # Bug Fixer C
```

### Documentos de Story

```text
docs/stories/
├── STORY-XXX.md                        # Story do PM (business)
├── STORY-XXX-code-analysis.md          # Análise de código
├── STORY-XXX-ux-spec.md                # Especificação UX/UI (se UI work)
├── STORY-XXX-technical-analysis.md     # Análise técnica
└── STORY-XXX-implementation-report.md  # Relatório final
```

[⬆️ Voltar ao Índice](#indice)

---

<a name="sec11"></a>

## 📊 11. Métricas e KPIs

| Métrica | Descrição |
|---------|-----------|
| Lead Time | User Request → Deploy |
| Cycle Time | Story Ready → Merge |
| Quality Score | % de stories sem bugs em produção |
| Test Coverage | Média de cobertura (target: ≥90%) |
| Review Efficiency | Tempo médio de code review |
| First-Pass Rate | % de PRs aprovados na primeira review |

[⬆️ Voltar ao Índice](#indice)

---

<a name="sec12"></a>

## 🔧 12. Troubleshooting

### Agentes Genéricos (qualquer linguagem)

| Situação | Agente | Quando usar |
|----------|--------|-------------|
| Criar story | `@pm` | Sempre — primeiro passo de qualquer feature |
| Planejar execução técnica | `@architect` | Após story criada — detecta linguagem + framework automaticamente |
| Coordenar implementação | `@tech-lead` | Após plano técnico — roteia para agentes corretos |
| Criar UX spec | `@ux-designer` | Stories com UI — produz design tokens, component specs, responsive strategy |
| Validar qualidade | `@qa-analyst` | Após implementação — detecta linguagem via build files |
| Criar PR/MR | `@merge-request` | Após review aprovado |
| Implementar frontend | `@frontend-developer` | Fallback para frameworks não-React/Vue/Angular |
| Documentação técnica | `@doc-writer` | Quando necessário |

### Agentes por Linguagem (Backend)

| Situação | Node.js | Python | C |
|----------|---------|--------|---|
| Analisar código | `@code-analyzer` | `@code-analyzer-python` | `@code-analyzer-c` |
| Implementar backend | `@backend-developer` | `@backend-developer-python` | `@backend-developer-c` |
| Criar testes | `@test-engineer` | `@pytest-tester` | `@test-engineer-c` |
| Revisar código | `@code-reviewer` | `@code-reviewer-python` | `@code-reviewer-c` |
| Corrigir bug | `@bug-fixer-nodejs` | `@bug-fixer-python` | `@bug-fixer-c` |

### Agentes por Framework (Frontend)

| Situação | React | Vue | Angular |
|----------|-------|-----|--------|
| Implementar frontend | `@frontend-developer-react` | `@frontend-developer-vue` | `@frontend-developer-angular` |

### Dica: Como escolher o agente certo?

1. **Não sabe a linguagem?** → Use `@architect` — ele detecta linguagem + framework automaticamente
2. **Sabe a linguagem?** → Use o agente especializado diretamente (ex: `@backend-developer-python`)
3. **Quer o fluxo completo?** → Use `@pm` + `@tech-lead` — eles coordenam tudo
4. **Só quer corrigir um bug?** → Use `@bug-fixer-X` diretamente com logs/traceback
5. **Story com UI?** → Use `@ux-designer` para specs + `@frontend-developer-react`/`vue`/`angular` para implementação

[⬆️ Voltar ao Índice](#indice)

---

<a name="sec13"></a>

## 📝 13. Changelog

### v3.1.0 (2026-02-27)

- **NOVO**: `@ux-designer` – Agente de UX/UI Design que produz especificações de design (tokens, components, responsive, app-like patterns)
- **NOVO**: `@frontend-developer-react` – Frontend especializado para React 18+/Next.js 14+ (shadcn/ui, Zustand, Tailwind, Framer Motion)
- **NOVO**: `@frontend-developer-vue` – Frontend especializado para Vue 3+/Nuxt 3+ (Pinia, Vuetify/PrimeVue, VueUse)
- **NOVO**: `@frontend-developer-angular` – Frontend especializado para Angular 17+ (NgRx, Angular Material, Signals, RxJS)
- **UPDATE**: `@architect` – Detecção de framework frontend (React/Vue/Angular) + integração com `@ux-designer` + **guidelines de integração frontend-backend** (fullstack vs SPA, API client, auth, CORS)
- **UPDATE**: `@tech-lead` – Tabela de routing por framework frontend + propagação de integration pattern para frontend agents
- **UPDATE**: `@frontend-developer-react`, `vue`, `angular` – Leem integration guidelines do `technical-analysis.md` para adaptar API client, auth strategy e rendering mode à linguagem backend
- **UPDATE**: `@frontend-developer` – Reclassificado como fallback/genérico (Svelte, outros)
- **UPDATE**: Documentação atualizada com fluxos de UX design, routing por framework, integração frontend-backend, exemplos de prompts
- **UPDATE**: Novo documento de story: `STORY-XXX-ux-spec.md` para especificações de UX

### v3.0.0 (2026-02-26)

- **NOVO**: Suporte multi-linguagem completo: **Node.js**, **Python** e **C**
- **NOVO**: `@code-analyzer-python` – Code Analyzer especializado para Python
- **NOVO**: `@code-reviewer-python` – Code Reviewer especializado para Python
- **NOVO**: `@test-engineer-c` – Test Engineer especializado para C (Unity/CMocka + sanitizers)
- **UPDATE**: `@architect` – Roteamento automático de agentes por linguagem detectada
- **UPDATE**: `@tech-lead` – Detecção de linguagem e comandos de validação multi-linguagem
- **UPDATE**: `@qa-analyst` – Comandos de teste multi-linguagem (yarn/pytest/ctest/valgrind)
- **UPDATE**: Documentação completa com arquitetura de routing, workflows por linguagem, exemplos detalhados de cada agente
- Agentes C previamente criados: `@code-analyzer-c`, `@code-reviewer-c`, `@bug-fixer-c`, `@backend-developer-c`
- Agentes Python previamente existentes: `@backend-developer-python`, `@bug-fixer-python`, `@pytest-tester`

### v2.0.0 (2025-02-25)

- **BREAKING**: Renomeado `@tech-lead-orchestrator` → `@architect`
- **BREAKING**: Renomeado `@techlead` → `@tech-lead`
- **NOVO**: `@test-engineer` unificado (merge de `jest-tester` + `test-engineer`)
- **NOVO**: `@test-engineer` integrado no fluxo principal (entre implementação e QA)
- **NOVO**: `@merge-request` integrado no fluxo principal (após code review)
- **FIX**: Padronizado threshold de cobertura para ≥90% em todos os agentes
- **FIX**: Removido conteúdo projeto-específico do `code-analyzer`
- **FIX**: Removida duplicação de PR template entre `tech-lead` e `@merge-request`
- **FIX**: Todos os agentes abaixo de 10.000 caracteres
- **FIX**: Referências cruzadas entre agentes corrigidas e completas
- Documentação completa com exemplos de prompts
- Guia de execução manual, automática e híbrida

### v1.2.0 (2025-12-30)

- Agente `@code-analyzer` para análise de código existente
- Criação automática de documentos técnicos
- Separação entre PM story e Technical analysis

### v1.1.0 (2025-12-29)

- Corrigido fluxo do tech-lead-orchestrator
- Documentação completa do sistema

### v1.0.0 (Initial)

- Sistema inicial de 7 agentes
- Workflow completo de desenvolvimento

[⬆️ Voltar ao Índice](#indice)

---

<a name="sec14"></a>

## 📄 14. Licença

Uso interno – Digitro Tecnologia

---

**Versão:** 3.0.0  
**Última atualização:** 2026-02-26  
**Mantido por:** Diogo Freitas

[⬆️ Voltar ao Índice](#indice)
