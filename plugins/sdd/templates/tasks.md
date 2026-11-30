# Tasks — Feature {{NNN}} — {{nome da feature}}

**Status:** rascunho

## Resumo das ondas

| Onda | Tasks | Observação |
|---|---|---|
| 0 | {{NNN-T01, NNN-T02}} | {{fundações}} |
| 1 | {{NNN-T03, NNN-T04, NNN-T05}} | {{paralelas entre si}} |
| 2 | {{NNN-T06}} | {{integração}} |

**Pontos de sincronização:** {{onde as branches das tasks são mescladas e validadas}}

Regras: tasks da mesma onda não dependem entre si e não tocam os mesmos arquivos. Uma onda só começa quando a anterior termina e é mesclada.

Status possíveis: `pendente`, `concluído` e `bloqueado`. O `/sdd:implement` os atualiza em dois lugares, sempre juntos: na coluna Status da tabela "Tasks" e na linha Status da tabela de cada task em "Detalhamento". Uma task bloqueada recebe, na tabela do seu detalhamento, a linha `Bloqueio` com o motivo.

## Tasks

| ID | Título | Status | Onda | Depende de | Cobre | Arquivos |
|---|---|---|---|---|---|---|
| {{NNN}}-T01 | {{título}} | pendente | 0 | — | {{RF-01, RNF-01, CA-01}} | {{caminhos criados ou alterados}} |
| {{NNN}}-T02 | {{título}} | pendente | 1 | {{NNN-T01}} | {{...}} | {{...}} |

## Detalhamento

### {{NNN}}-T01 — {{título}}

| Campo | Detalhe |
|---|---|
| Status | pendente |
| Descrição | {{o que é específico desta task, em até ~10 linhas, incluindo toda decisão que o implementador teria de adivinhar; remeta a requisitos (RF-01), contratos do plano e arquivos existentes em vez de copiá-los}} |
| Conclusão | {{testes ou verificações que devem passar, em 1 ou 2 linhas, executáveis só com esta task e as de ondas anteriores já mescladas}} |

### {{NNN}}-T02 — {{título}}

| Campo | Detalhe |
|---|---|
| Status | pendente |
| Descrição | {{...}} |
| Conclusão | {{...}} |
