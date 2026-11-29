# Design system — {{nome do projeto}}

**Status:** rascunho

Styleguide navegável: [styleguide.html](styleguide.html). Tokens em `css/tokens.css`.

## Direção

- **Nome:** {{nome da direção escolhida}}
- **Conceito:** {{uma frase}}
- **Estilo base:** {{estilo do catálogo e o que foi adaptado}}
- **Por que serve ao briefing:** {{público, tom, referências}}
- **Origem:** {{direção A/B/C escolhida, combinação, ou design system existente em <caminho>}}

## Princípios

1. {{princípio de design que orienta decisões, ex.: "dados primeiro, marca na moldura"}}

## Cores

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `--color-bg` | {{...}} | {{...}} | {{...}} |

### Contraste verificado

| Par (texto / fundo) | Claro | Escuro | Mínimo |
|---|---|---|---|
| `--color-text` / `--color-bg` | {{ratio}} | {{ratio}} | 4.5:1 |

## Tipografia

- **Famílias:** {{display, texto, mono}} — {{origem: Google Fonts ou self-hosted}}
- **Escala:** {{razão}} — tokens `--text-xs` a `--text-4xl`

| Token | Tamanho | Uso |
|---|---|---|
| `--text-base` | {{...}} | {{...}} |

## Espaçamento, grid e breakpoints

{{Escala de espaçamento usada, container, grid e breakpoints (sm, md, lg, xl) com o que muda em cada um.}}

## Forma e profundidade

{{Raios, bordas e sombras (tokens e uso).}}

## Motion

- **Personalidade:** {{calm, crisp, expressive ou playful}}
- **Tokens:** {{durações e easings}}
- **Padrões:** {{reveals, hover, modais, skeletons... onde cada um é usado}}
- **Movimento reduzido:** {{o que acontece com cada padrão}}

## Iconografia e imagens

{{Conjunto de ícones, tamanho, traço; tratamento de imagens e ilustrações.}}

## Componentes

| Componente | Arquivos | Variantes | Estados | Teclado e ARIA |
|---|---|---|---|---|
| {{Botão}} | `css/components.css`, {{js}} | {{primário, secundário, ghost, perigo}} | {{default, hover, focus, active, disabled, loading}} | {{...}} |

## Shell e partials

| Partial | Arquivo | Conteúdo | Usado em |
|---|---|---|---|
| header | `partials/header.html` | {{...}} | {{todas as páginas}} |

## Tom de voz e microcopy

{{Regras e exemplos: botões, erros, estados vazios, confirmações.}}

## Bibliotecas

| Biblioteca | Versão | URL | Integrity | Páginas |
|---|---|---|---|---|
| {{...}} | {{...}} | {{...}} | {{hash ou "não calculado"}} | {{...}} |

Se nenhuma for usada, escreva "Nenhuma".

## Arquivos compartilhados

{{Lista dos arquivos do design system (tokens.css, base.css, layout.css, components.css, main.js, theme.js, components/, api/client.js, partials/) com uma linha sobre cada.}}
