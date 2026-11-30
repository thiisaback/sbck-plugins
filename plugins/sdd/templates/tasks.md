# Tasks — Feature {{NNN}} — {{nome da feature}}

**Status:** rascunho

## Resumo das ondas

| Onda | Tasks | Observação |
|---|---|---|
| 0 | {{NNN-T01, NNN-T02}} | {{fundações}} |
| 1 | {{NNN-T03, NNN-T04, NNN-T05}} | {{paralelas entre si}} |
| 2 | {{NNN-T06}} | {{integração}} |

Regras: tasks da mesma onda não dependem entre si e não tocam os mesmos arquivos. Uma onda só começa quando a anterior termina e é mesclada.

Status possíveis: `pendente`, `concluído` e `bloqueado`. O `/sdd:implement` os atualiza em dois lugares, sempre juntos: na coluna Status da tabela "Tasks" e na linha Status da tabela de cada task em "Detalhamento". Uma task bloqueada recebe, na tabela do seu detalhamento, a linha `Bloqueio` com o motivo.

## Tasks

| ID | Título | Status | Onda | Depende de | Cobre | Arquivos |
|---|---|---|---|---|---|---|
| {{NNN}}-T01 | {{título}} | pendente | 0 | — | {{RF-01, CA-01}} | {{caminhos criados ou alterados}} |
| {{NNN}}-T02 | {{título}} | pendente | 1 | {{NNN-T01}} | {{...}} | {{...}} |

## Detalhamento

### {{NNN}}-T01 — {{título}}

| Campo | Detalhe |
|---|---|
| Status | pendente |
| Descrição | {{o que fazer, com detalhe suficiente para um agente executar sem contexto adicional}} |
| Conclusão | {{como verificar que está pronta, incluindo os testes que devem passar}} |

### {{NNN}}-T02 — {{título}}

| Campo | Detalhe |
|---|---|
| Status | pendente |
| Descrição | {{...}} |
| Conclusão | {{...}} |
