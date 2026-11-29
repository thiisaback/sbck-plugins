# Feature {{NNN}} — {{nome da feature}}

**Status:** rascunho

## Resumo

{{Uma linha: o que a feature entrega.}}

## Problema e contexto

- **Problema:** {{qual dor esta feature resolve e para quem}}
- **Contexto:** {{por que existe agora, dados de linha de base quando houver, e como se conecta à spec global}}

## Objetivos e métricas

**Objetivos:** {{resultados esperados com a feature, em uma ou duas frases}}

| Métrica | Atual | Meta | Prazo | Como medir |
|---|---|---|---|---|
| {{...}} | {{valor de hoje}} | {{valor alvo}} | {{...}} | {{fonte do dado ou evento de tracking}} |

Se a feature não tem métrica de resultado própria, escreva "Não se aplica" e indique qual métrica da spec global ela sustenta.

## Solução proposta

{{O que a feature faz e como resolve o problema, em termos de comportamento e experiência. Os detalhes de implementação ficam no plano.}}

## Requisitos funcionais

Prioridade: **Must** (essencial), **Should** (desejável, entra se houver capacidade).

| ID | Prioridade | Requisito |
|---|---|---|
| RF-01 | Must | {{...}} |
| RF-02 | Should | {{...}} |

## Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF-01 | {{...}} |

## Critérios de aceite

Cada critério deve ser verificável. Verificação: **Automática** (coberta por teste) ou **Externa** (depende de algo fora do código, como CI ou revisão humana; descreva como e por quem no próprio critério).

| ID | Cobre | Verificação | Critério |
|---|---|---|---|
| CA-01 | RF-01 | Automática | **Dado** {{contexto}}, **quando** {{ação}}, **então** {{resultado}} |

## Fora do escopo

- {{o que esta feature não inclui}}

## Dependências

- **Depende de:** {{features ou serviços, ou "Nenhuma"}}
- **Tracking e instrumentação:** {{eventos a implementar para medir as métricas, ou "Não se aplica"}}
