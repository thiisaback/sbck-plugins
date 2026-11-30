# Plano — Feature {{NNN}} — {{nome da feature}}

**Status:** rascunho

## Abordagem

{{Resumo da estratégia técnica em poucos parágrafos.}}

## Decisões técnicas

| Decisão | Alternativas consideradas | Justificativa |
|---|---|---|
| {{...}} | {{...}} | {{...}} |

## Componentes e arquitetura

{{Módulos e camadas, e como se relacionam. Sem listar arquivos: quem declara os arquivos de cada task é o `tasks.md`.}}

## Contratos compartilhados

Interfaces, tipos, esquemas de dados, rotas, nomes de campos de formulário, props de componentes e comportamentos de stubs de teste que mais de um componente ou task usa. Devem ser definidos, na forma exata, e fixados **antes** do trabalho paralelo (onda 0). É aqui que ficam os detalhes que as tasks citam em vez de copiar.

| Contrato | Forma exata | Onde fica |
|---|---|---|
| {{nome citável pelas tasks}} | {{assinatura, campos, props, formatos e valores de retorno, sem ambiguidade}} | {{caminho}} |

## Pré-requisitos de ambiente

Ferramentas que os comandos do plano exigem. O `/sdd:implement` confere cada uma antes da onda 0.

| Ferramenta | Verificação | Uso |
|---|---|---|
| {{...}} | {{comando que confirma a instalação, ex.: `<ferramenta> --version`}} | {{para que serve}} |

As ondas, a cobertura de requisitos e critérios de aceite e os arquivos de cada task ficam no `tasks.md` (colunas Onda, Cobre e Arquivos), não aqui.

## Estratégia de testes

{{Testes unitários por componente, testes de integração, dados de teste, e como os critérios de aceite de verificação Externa serão confirmados (meio entregue, pendência e responsável). Resumido, sem repetir os requisitos.}}

## Segurança

{{Autenticação, autorização, validação de entrada, segredos, políticas de acesso a dados.}}

## Riscos e pontos de atenção

| Risco | Mitigação |
|---|---|
| {{...}} | {{...}} |
