# Escopo do sbck-plugins

Escopo do projeto sbck-plugins.

## Marketplace

- `sbck-plugins` é o marketplace de plugins do Claude Code para desenvolvimento e dados.
- Repositório GitHub **privado**, monorepo: `.claude-plugin/marketplace.json` na raiz e plugins em `plugins/`.
- Um plugin por domínio, para instalar só o que cada projeto precisa.
- Tipos de componente previstos: skills, slash commands, subagents, hooks e MCP servers.
- Idioma: **plugin em inglês** (nomes, prompts internos, descrições). **Conteúdo gerado em pt-BR** (documentos, perguntas, relatórios, mensagens de commit).

### Roadmap de plugins

1. **`sdd`** — spec-driven development (v1).
2. **`frontend`** — geração de frontends em HTML, CSS e JavaScript com boas práticas de UX e acessibilidade (v1, foco atual).
3. Dados, relatórios e ETL.
4. Reuniões, comunicação e base de conhecimento.

## Plugin `sdd` (v1)

Funciona em projetos novos e existentes (a spec global pode ser gerada a partir do código).

### Fluxo

**Projeto (uma vez):** entrevista → `spec.md` global → validação humana (ajustes até aprovar).

**Por feature:**

1. Entrevista da feature.
2. `spec.md` da feature.
3. Validação humana (ajustes até aprovar).
4. `plan.md`, priorizando execução paralela por múltiplos agentes.
5. `tasks.md`, priorizando execução paralela por múltiplos agentes.
6. Validação humana de plan e tasks.
7. Implementação das tasks.
8. Testes unitários, segurança, padronização de código e conformidade com as specs global e da feature.
9. Revisão e atualização de toda a documentação.
10. Validação humana. Ajustes pequenos são feitos na hora; ajustes grandes geram a pergunta: alterar spec/plan/tasks agora ou deixar para uma feature futura.
11. Feature aprovada é movida para `archive/`.

### Specs

Os nomes de seção são padronizados entre os dois níveis.

- **Global (`.sdd/spec.md`):** Problema e contexto, Objetivos e métricas, Usuários, Solução proposta, Fora do escopo, Stack e arquitetura, Convenções e padrões, Requisitos não funcionais, Dependências, Glossário.
- **Feature (`spec.md`):** Resumo, Problema e contexto, Objetivos e métricas, Solução proposta, Requisitos funcionais (com prioridade Must/Should), Requisitos não funcionais, Critérios de aceite (coluna Verificação: Automática ou Externa), Fora do escopo, Dependências (inclui tracking e instrumentação).
- **Métricas:** `Métrica | Atual | Meta | Prazo | Como medir`. Dados nunca são inventados: o que o usuário não souber ou não tiver é registrado como fato na própria seção.
- **Sem seção de pontos em aberto nem de riscos.** Só entra na spec o que é útil aos agentes. Dúvidas pendentes bloqueiam o avanço: o `spec-writer` e o `plan-writer` não escrevem o documento enquanto faltar informação essencial e devolvem perguntas, que o command faz ao usuário até que todas estejam resolvidas.

### Commands (um por fase, com gate humano)

| Command | Cobre |
|---|---|
| `/sdd:init` | Entrevista do projeto e `spec.md` global |
| `/sdd:feature` | Entrevista da feature e `spec.md` da feature |
| `/sdd:plan` | `plan.md` e `tasks.md` |
| `/sdd:implement` | Implementação paralela (worktree por agente) |
| `/sdd:verify` | Verificações (testes, segurança, padrões, conformidade) e revisão de documentação |
| `/sdd:accept` | Validação humana, ajustes e arquivamento |

### Subagents

| Agent | Papel | Modelo | Esforço |
|---|---|---|---|
| `spec-writer` | Escreve spec global e spec da feature (as entrevistas ficam nos commands). Pergunta em vez de carregar dúvidas | `opus` | `high` |
| `plan-writer` | Escreve plan e tasks numa só execução, com paralelismo, pré-requisitos de ambiente, tasks curtas e poucas, e exploração do código limitada a um resumo recebido do command | `sonnet` | `high` |
| `implementer` | Executa uma task na própria worktree, com staging só dos arquivos declarados | `sonnet` | `medium` |
| `test-runner` | Testes unitários | `sonnet` | `medium` |
| `security-reviewer` | Segurança | `opus` | `high` |
| `standards-reviewer` | Padronização de código e de commits | `sonnet` | `medium` |
| `spec-conformance-reviewer` | Conformidade com as specs | `sonnet` | `high` |
| `docs-reviewer` | Revisão dos documentos do SDD e da documentação do projeto | `sonnet` | `high` |

Modelo e esforço ficam no frontmatter de cada agent. Os valores dos revisores foram ajustados num comparativo da verificação do projeto de teste (esforço baixo fez os revisores conferirem menos e perderem achados); os de `spec-writer`, `plan-writer` e `implementer` ainda não foram medidos. As variáveis `CLAUDE_CODE_SUBAGENT_MODEL` (com `_FORCE=1`) e `CLAUDE_CODE_EFFORT_LEVEL` sobrescrevem esses valores.

### Estrutura de `.sdd/` (no projeto que usa o SDD)

```
.sdd/
├── README.md              # roadmap: nº | nome | resumo de 1 linha | status (concluída/pendente)
├── spec.md                # spec global
├── features/
│   └── NNN-nome/          # features em execução ou futuras
│       ├── spec.md
│       ├── plan.md
│       └── tasks.md
└── archive/
    └── NNN-nome/          # features aceitas
```

### Git

- Uma branch por feature: `feat/NNN-nome`.
- Paralelismo por **git worktrees**, uma por agente: o `implementer` tem `isolation: worktree` no frontmatter. Cada agente cria a branch que o command indica (`sdd/NNN-TXX` para tasks, `sdd/NNN-fix-N` para correções, `sdd/NNN-ajuste-N` para ajustes), e o command a mescla na branch da feature e depois remove a worktree e a branch.
- Um commit por task concluída. Commits de bookkeeping (`docs(sdd)`) não levam `Task:`; correções do `verify` levam a `Task:` da task corrigida, quando houver.
- Tudo em `.sdd/` é commitado antes da implementação, porque as worktrees só enxergam arquivos commitados.
- A branch base fica registrada em `git config branch.feat/NNN-nome.sdd-base`, para o diff do `verify` e o merge do `accept`.
- Commits **semânticos em pt-BR**: tipo em inglês, descrição em pt-BR no imperativo. Ex.: `feat(clientes): adiciona cadastro de clientes`.
- **Sem `Co-Authored-By` e sem menção ao Claude** em commits ou PRs.
- O plugin não abre PR automaticamente na v1.

### Padrões assumidos

- Numeração de features sequencial com três dígitos, nunca reutilizada.
- Status do roadmap: apenas `pendente` e `concluída`.
- Tasks em formato de tabela (ID, título, status, onda, dependências, cobertura, arquivos), com uma tabela de detalhamento por task (status, descrição e conclusão).
- Status das tasks: `pendente`, `concluído` e `bloqueado`, atualizados juntos na tabela geral e na tabela de detalhamento da task (a task bloqueada ganha uma linha `Bloqueio`).
- Encadeamento: depois de cada gate aprovado (e, no `implement` e no `verify`, quando o resultado está limpo), o command aciona o próximo pelo Skill tool, sem o usuário digitar. A cadeia é `init` → `feature` → `plan` → `implement` → `verify` → `accept`. Os gates de spec, plano e tasks são mensagens no chat (o command avisa que o documento foi criado e pede a revisão), não janelas de opções; a aprovação já autoriza o commit, feito em seguida sem perguntar.
- O `accept` abre com um resumo curto do que foi desenvolvido e, quando a feature é executável, oferece rodá-la localmente antes da validação.
- Ajustes no `accept` são tratados em lote e por tamanho: triviais o próprio orquestrador faz direto na branch da feature (sem agente, worktree nem branch); pequenos vão para `implementer` em paralelo quando os arquivos são disjuntos; grandes são perguntados juntos. Re-verificação por escopo: só os testes dos arquivos alterados a cada lote, suíte completa e `docs-reviewer` uma vez antes de arquivar, e, nos ajustes grandes, só os verificadores que o delta exige.
- Custo do plan e das tasks: o command monta um resumo do código (stack, estrutura, arquivos que a feature toca) e chama o `plan-writer` uma vez (`plan-and-tasks`); ele lê só as specs, devolve dúvidas antes de explorar o código, lê apenas os arquivos da feature e é continuado com `SendMessage` para respostas e ajustes, que ele faz com edições pontuais. O plan não repete cobertura, ondas nem lista de arquivos (ficam no `tasks.md`), e cada task remete a requisitos e contratos do plano em vez de copiá-los (descrição de até ~10 linhas). O plan traz os contratos na forma exata; não há meta de número de tasks, só um teto de tamanho (uma preocupação, até ~12 arquivos), e a Conclusão de cada task tem de ser verificável na própria worktree (testes que dependem de páginas de outra task vão para uma onda posterior). Esses dois últimos pontos vieram de uma avaliação cega em que a primeira versão enxuta perdeu qualidade.
- `/sdd:feature` aceita `[NNN-]nome` como sugestão provisória; número e nome são confirmados depois da entrevista e só então a pasta e a linha do roadmap são criadas.
- O plano lista os pré-requisitos de ambiente (ferramentas e comando de verificação) e o `/sdd:implement` os confere antes da onda 0.
- Decisões sobre comportamento observável que a spec não define viram pergunta (`[spec]`) e, se mudarem a spec, ela volta ao gate. O plano só decide escolhas técnicas sem efeito observável.
- Commits de merge das branches `sdd/` (tasks, correções e ajustes) não contam na regra de um commit por task; os de task levam `Task: NNN-TXX`.
- Se `.sdd/spec.md` já existir, `/sdd:init` oferece revisar em vez de sobrescrever.

### Fora da v1

Hooks, MCP servers, abertura automática de PR.

## Plugin `frontend` (v1)

Gera frontends profissionais e dinâmicos (landing pages e sites, dashboards, apps CRUD e componentes avulsos) e cuida das boas práticas de UX e acessibilidade. Funciona sozinho; se o projeto tiver `.sdd/`, usa a spec global e as features como fonte.

### Decisões

- **Stack do código gerado:** HTML, CSS e JavaScript vanilla, sem build, com módulos ES. Bibliotecas de terceiros só de uma lista aprovada (GSAP, Chart.js, DOMPurify, Leaflet, SortableJS e Google Fonts), via CDN e com versão exata. Ícones Lucide copiados como SVG inline. Frameworks de UI e de CSS (React, Vue, Alpine, Bootstrap, Tailwind) e jQuery são proibidos.
- **Execução:** servidor estático local (`npx serve frontend`, `python -m http.server` ou Live Server). Abrir o HTML com duplo clique (`file://`) não é suportado.
- **Dinâmico** significa interações e animações, e tema claro/escuro. Os dados vêm de uma API real quando houver, por uma camada de fetch com mocks como fallback.
- **Identidade visual:** vem de uma entrevista de marca, de referências (URLs e imagens) ou de um design system existente. Sem design system existente, o plugin gera 3 direções (segura, elevada, ousada) como protótipos interativos e navegáveis num visualizador. Ele tem botões para trocar entre as páginas do site, um modo `Comparar` que põe 2 direções lado a lado (empilhadas no celular), uma largura `Celular` e a troca de tema. O usuário escolhe ou combina, e o protótipo escolhido vira a referência de layout para o `/frontend:build`. A página é publicada como Artifact do Claude (privado, com link) quando a sessão tem a ferramenta de artefatos. Sem ela, é aberta localmente pelo servidor estático. Por isso o `directions.html` é autocontido e segue o contrato de página de artefato.
- **UX:** heurísticas de Nielsen, fluxos e arquitetura de informação, hierarquia e conteúdo, responsividade mobile-first, e os estados carregando/vazio/erro/sucesso obrigatórios.
- **Acessibilidade:** WCAG 2.2 AA, como regra de geração e como verificação.
- **Conhecimento de design:** referências próprias do plugin (estilos, cores, tipografia, layout, motion, componentes, UX, acessibilidade, performance/SEO, bibliotecas), na skill `frontend-guidelines`, sem depender de skills de terceiros.
- **Verificação:** os agentes revisores sempre rodam, lendo o código. `html-validate` e Lighthouse são reforço opcional, via `npx` e com autorização do usuário, quando há Node (e, para o Lighthouse, Chrome). O relatório indica a origem de cada achado (`ferramenta:<nome>` ou `estática`).
- **Paralelismo:** um agente por página, sem git worktrees. Cada página só altera os arquivos que a spec declara. Os arquivos compartilhados (tokens, CSS base, componentes, partials, cliente de API) pertencem ao `design-director` e nunca são alterados enquanto os geradores de página rodam.
- **Shell:** header, nav, footer e sidebar são partials HTML canônicos, copiados literalmente em cada página entre marcadores `<!-- partial:nome -->`. Assim o conteúdo fica no HTML (melhor para SEO e sem flash), sem precisar de build.

### Fluxo

| Command | Cobre | Gate |
|---|---|---|
| `/frontend:brief` | Entrevista de produto, público, mapa de páginas, fluxos, conteúdo, marca, dados → `briefing.md` e roadmap | Briefing |
| `/frontend:design` | 3 direções em `directions.html`, publicadas como Artifact ou abertas localmente → escolha → design system, arquivos compartilhados e `styleguide.html` | Escolha da direção e design system |
| `/frontend:build` | Entrevista e spec de cada página → extensão do design system se preciso → geração paralela | Specs das páginas e páginas geradas |
| `/frontend:review` | Ferramentas opcionais + `code-reviewer`, `ux-reviewer` e `a11y-reviewer` em paralelo → correções até não restar `bloqueante`/`alta` (máximo de 3 rodadas) | — |
| `/frontend:accept` | Validação no navegador. Ajustes pequenos são feitos na hora; ajustes grandes geram a pergunta: alterar agora ou deixar para depois. Itens aceitos ficam `concluída` | Aceite |

### Subagents

| Agent | Papel | Modelo | Esforço |
|---|---|---|---|
| `brief-writer` | Escreve o briefing e as specs de página (as entrevistas ficam nos commands). Pergunta em vez de carregar dúvidas | `opus` | `high` |
| `design-director` | Direções visuais, design system, arquivos compartilhados, styleguide e correções compartilhadas | `opus` | `high` |
| `page-builder` | Gera uma página ou componente, só nos arquivos declarados | `sonnet` | `high` |
| `code-reviewer` | HTML, CSS, JS, segurança, performance e SEO | `sonnet` | `medium` |
| `ux-reviewer` | Conformidade com as specs, fluxos, heurísticas, estados, conteúdo e responsividade | `opus` | `high` |
| `a11y-reviewer` | WCAG 2.2 AA, com cálculo de contraste nos dois temas | `sonnet` | `high` |

Os valores de modelo e esforço ainda não foram medidos num projeto de teste.

### Estrutura no projeto que usa o plugin

```
frontend/
├── index.html, <nome>.html, components/<nome>.html
├── partials/                      # shell canônico
├── css/{tokens,base,layout,components}.css, css/pages/<nome>.css
├── js/{main,theme}.js, js/components/, js/api/, js/pages/<nome>.js
├── data/mocks/, assets/
└── docs/                          # documentos de trabalho, não vão para produção
    ├── README.md                  # roadmap: nº | item | tipo | resumo | status
    ├── briefing.md
    ├── design-system.md
    ├── directions.html
    ├── styleguide.html
    └── pages/NNN-nome.md          # spec de cada página ou componente
```

### Padrões assumidos

- Numeração de 3 dígitos compartilhada por páginas e componentes, nunca reutilizada. Status do roadmap: `pendente` e `concluída`. Status dos documentos: `rascunho` e `aprovado`.
- Idioma da interface definido no briefing, com pt-BR como padrão.
- Commits só com autorização do usuário: um por página ou componente, com staging apenas dos arquivos dela, seguindo as mesmas regras de commit do `sdd` (semânticos em pt-BR, sem `Co-Authored-By` e sem menção ao Claude).
- O plugin `frontend` nunca altera `.sdd/`.

### Fora da v1

Screenshots e revisão visual automatizada no navegador (Playwright), hooks, MCP servers, deploy, abertura automática de PR.
