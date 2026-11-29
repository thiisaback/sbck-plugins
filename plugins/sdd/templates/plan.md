# Plano — Feature {{NNN}} — {{nome da feature}}

**Status:** rascunho

## Abordagem

{{Resumo da estratégia técnica em poucos parágrafos.}}

## Decisões técnicas

| Decisão | Alternativas consideradas | Justificativa |
|---|---|---|
| {{...}} | {{...}} | {{...}} |

## Componentes e arquitetura

{{Módulos, camadas e arquivos que serão criados ou alterados, e como se relacionam.}}

## Contratos compartilhados

Interfaces, tipos, esquemas de dados e rotas que mais de um componente usa. Devem ser definidos e fixados **antes** do trabalho paralelo (onda 0).

| Contrato | Descrição | Onde fica |
|---|---|---|
| {{...}} | {{...}} | {{caminho}} |

## Pré-requisitos de ambiente

Ferramentas que os comandos do plano exigem. O `/sdd:implement` confere cada uma antes da onda 0.

| Ferramenta | Verificação | Uso |
|---|---|---|
| {{...}} | {{comando que confirma a instalação, ex.: `<ferramenta> --version`}} | {{para que serve}} |

## Estratégia de paralelização

- **Onda 0 — fundações:** {{contratos, migrações, configuração}}
- **Onda 1 — trabalho independente:** {{blocos que podem rodar em paralelo e por que não colidem}}
- **Onda 2 — integração:** {{o que depende das ondas anteriores}}
- **Pontos de sincronização:** {{onde as branches das tasks são mescladas e validadas}}

## Cobertura dos requisitos

| Requisito | Componente | Onda |
|---|---|---|
| RF-01 | {{...}} | {{...}} |
| RNF-01 | {{...}} | {{...}} |
| CA-01 | {{teste ou meio de verificação}} | {{...}} |

## Estratégia de testes

{{Testes unitários por componente, testes de integração, dados de teste, como cada critério de aceite será verificado.}}

## Segurança

{{Autenticação, autorização, validação de entrada, segredos, políticas de acesso a dados.}}

## Riscos e pontos de atenção

| Risco | Mitigação |
|---|---|
| {{...}} | {{...}} |
