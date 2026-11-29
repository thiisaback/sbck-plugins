# Briefing — {{nome do projeto}}

**Status:** rascunho

## Resumo

{{Uma ou duas frases: o que é o frontend, para quem e para quê.}}

## Produto e objetivos

- **Produto:** {{o que o produto ou serviço é}}
- **Problema:** {{o que o frontend resolve}}
- **Objetivos:** {{resultados esperados}}

| Métrica | Atual | Meta | Prazo | Como medir |
|---|---|---|---|---|
| {{...}} | {{valor de hoje}} | {{valor alvo}} | {{...}} | {{fonte do dado ou evento}} |

Se não houver métricas definidas, escreva o fato ("O usuário não definiu métricas de sucesso").

## Público

| Perfil | Contexto de uso | Necessidades | Dispositivo principal |
|---|---|---|---|
| {{...}} | {{onde, quando, com que frequência}} | {{...}} | {{mobile, desktop, ambos}} |

## Tipo de frontend

{{Landing page, site, dashboard, app web (CRUD), componentes avulsos ou combinação, com uma frase sobre cada.}}

## Mapa de páginas

| Nº | Item | Tipo | Objetivo | Acesso por |
|---|---|---|---|---|
| 001 | {{nome}} | página (início) | {{...}} | {{URL direta, menu, link de outra página}} |

## Fluxos principais

1. **{{nome do fluxo}}:** {{passo}} → {{passo}} → {{resultado}}

## Navegação

{{Estrutura do menu principal, rodapé, sidebar (apps e dashboards), itens e ordem.}}

## Conteúdo e idioma

- **Idioma da interface:** {{pt-BR por padrão}}
- **Conteúdo disponível:** {{textos, imagens, logos já existentes e onde estão}}
- **Conteúdo a criar:** {{o que o plugin deve redigir, com qual tom}}
- **Tom de voz:** {{formal, próximo, técnico, divertido... com exemplos}}

## Marca e direção visual

- **Cores da marca:** {{hex ou "não há"}}
- **Logo:** {{arquivo ou "não há"}}
- **Fontes da marca:** {{ou "não há"}}
- **Personalidade:** {{3 a 5 adjetivos}}
- **Referências:** {{URLs ou imagens, com o que agrada em cada uma}}
- **Evitar:** {{estilos, cores ou referências que não servem}}
- **Design system existente:** {{caminho dos tokens/CSS a seguir, ou "não há"}}
- **Tema padrão:** {{segue o sistema operacional, claro ou escuro}}

## Dados e integrações

- **Fonte dos dados:** {{API real, mocks ou conteúdo estático}}
- **API:** {{URL base, autenticação, endpoints usados, formato das respostas; ou "não há API ainda, usar mocks"}}
- **Outras integrações:** {{formulários (para onde enviam), mapas, vídeos, chat; ou "nenhuma"}}

## Dispositivos e navegadores

{{Dispositivos prioritários e navegadores-alvo. Padrão: últimas 2 versões dos navegadores evergreen, a partir de 320px de largura.}}

## SEO e analytics

- **Indexação:** {{sim (domínio, se já existe) ou não (noindex)}}
- **Analytics:** {{ferramenta e eventos, ou "não há"}}

## Acessibilidade

WCAG 2.2 nível AA. {{Necessidades adicionais do público, ou "Nenhuma além do padrão".}}

## Bibliotecas

{{Bibliotecas exigidas ou proibidas além da lista aprovada do plugin, com versão exata; ou "Somente a lista aprovada".}}

## Fora do escopo

- {{o que este frontend não inclui}}

## Integração com sdd

{{Referência a `.sdd/spec.md` e às features relacionadas, ou "Não se aplica".}}
