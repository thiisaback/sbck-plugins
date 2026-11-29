# {{NNN}} — {{nome do item}}

**Status:** rascunho

- **Tipo:** {{página ou componente}}
- **Arquivo principal:** {{`index.html`, `<nome>.html` ou `components/<nome>.html`}}
- **Feature sdd:** {{NNN ou "Não se aplica"}}

## Resumo

{{Uma linha: o que esta página entrega.}}

## Objetivo e público

- **Objetivo:** {{o que o usuário deve conseguir fazer ou entender aqui}}
- **Quem chega e de onde:** {{perfil do briefing, origem: menu, campanha, link}}
- **Próximo passo esperado:** {{CTA ou fluxo seguinte}}

## Estrutura

Seções na ordem em que aparecem.

| # | Seção | Conteúdo | Componentes |
|---|---|---|---|
| 1 | {{Hero}} | {{título, subtítulo, CTA, imagem — com o texto real ou a indicação de texto provisório}} | {{...}} |

## Componentes

- **Do design system:** {{lista}}
- **Novos compartilhados:** {{componentes que outras páginas também usam e que devem entrar no design system, ou "Nenhum"}}
- **Locais desta página:** {{lista, ou "Nenhum"}}

## Interações e animações

| Elemento | Gatilho | Comportamento | Movimento reduzido |
|---|---|---|---|
| {{...}} | {{clique, hover, scroll, carregamento}} | {{...}} | {{...}} |

## Dados e estados

- **Fonte:** {{endpoint e método, mock, ou "estático"}}
- **Campos usados:** {{campo → onde aparece, formato}}
- **Mock:** {{`data/mocks/<nome>.json` e o que contém, ou "Não se aplica"}}

| Estado | O que o usuário vê |
|---|---|
| Carregando | {{...}} |
| Vazio | {{...}} |
| Erro | {{...}} |
| Sucesso | {{...}} |

Se a página não tem dados dinâmicos, escreva "Não se aplica" na seção.

## Formulários e validação

| Campo | Tipo | Obrigatório | Regras | Mensagem de erro |
|---|---|---|---|---|
| {{...}} | {{...}} | {{sim/não}} | {{...}} | {{...}} |

- **Envio:** {{para onde, o que acontece no sucesso e na falha}}

Se não houver formulário, escreva "Não se aplica".

## Responsividade

{{O que muda em cada breakpoint: reorganização, itens ocultos, menu, tabelas.}}

## SEO

- **Title:** {{≤ 60 caracteres}}
- **Description:** {{≤ 160 caracteres}}
- **Indexável:** {{sim ou não}}
- **Dados estruturados:** {{tipo JSON-LD ou "Não se aplica"}}

## Acessibilidade

{{Pontos específicos desta página além do padrão WCAG 2.2 AA (gráficos, tabelas complexas, mídia), ou "Somente o padrão".}}

## Critérios de aceite

Verificação: **Revisão** (checada por `/frontend:review`) ou **Humana** (checada por você no navegador em `/frontend:accept`).

| ID | Critério | Verificação |
|---|---|---|
| CA-01 | **Dado** {{contexto}}, **quando** {{ação}}, **então** {{resultado}} | {{Revisão ou Humana}} |

## Arquivos

Arquivos que esta página cria e é a única a alterar.

- `{{nome}}.html`
- `css/pages/{{nome}}.css`
- `js/pages/{{nome}}.js`

## Fora do escopo

- {{o que esta página não inclui}}
