# Perfil de interação do Specsfy

Este arquivo guarda somente o nível de conhecimento e as respostas confirmadas
durante o setup. Ele orienta a forma da conversa e não substitui `PROJECT.md`,
`STACK.md`, `RULES.md`, `DATABASE.md`, `INTERFACE.md`, `DESIGNSYSTEM.MD` ou uma
spec.

## Nível de conhecimento

| Campo | Valor |
| --- | --- |
| Nível atual | experiente |
| Fonte da confirmação | Resposta da pessoa no setup (Pergunta 1, opção 3) |
| Última confirmação | 2026-12-02 |

Valores permitidos: `iniciante`, `intermediário` e `experiente`.

## Respostas confirmadas

Registre somente respostas dadas pela pessoa ou declarações inequívocas já
presentes nas fontes lidas. Não registre segredos, tokens, senhas ou dados de
produção.

| Área | Pergunta ou assunto | Resposta normalizada | Fonte | Confirmado em |
| --- | --- | --- | --- | --- |
| Produto | Objetivo | Mod de dublagem em PT-BR para o jogo Deadlock, produzido com auxílio de IA | Conversa inicial com a pessoa | 2026-12-02 |
| Produto | Abertura do código | O mod é open source; os mini projetos que otimizam o fluxo de produção são fechados e ficam em repositório separado | Conversa inicial com a pessoa | 2026-12-02 |
| Produto | Licença | MIT para código, glossário e traduções autorais; assets do jogo pertencem à Valve e ficam fora da licença | Escolha da pessoa no setup | 2026-12-02 |
| Repositório | Hospedagem | GitHub público `Msferreira1998/o-ritual-ptbr`, branch `main` | Escolha da pessoa no setup | 2026-12-02 |
| Produto | Conteúdo do repositório público | O mod em si é open source para qualquer pessoa poder fazer fork e modificar como quiser; o repositório público contém tudo o que compõe o mod, e somente as ferramentas do fluxo de produção ficam fechadas | Resposta da pessoa no setup (Pergunta 2, texto livre) | 2026-12-02 |
| Distribuição | Versionamento dos áudios PT-BR | Áudios ficam fora do Git e são publicados como pacote em cada GitHub Release; o repositório guarda traduções, glossário, manifesto (ID da fala → arquivo → hash → texto) e script de build | Resposta da pessoa no setup (Pergunta 3, opção 3, após recomendação) | 2026-12-02 |
| Stack | Linguagem do script de build | Python 3.12+, testes com pytest | Resposta da pessoa no setup (Pergunta 4, opção 1) | 2026-12-02 |
| Metodologia | Framework | Specsfy 0.41.4 | Pedido da pessoa | 2026-12-02 |

## Uso pelo setup

- Antes de perguntar, leia este arquivo, a conversa atual e os contextos do
  projeto disponíveis.
- Uma resposta já registrada ou explicitamente declarada em outra fonte não
  volta a ser perguntada.
- Se fontes divergirem, pergunte apenas para resolver a divergência e registre
  a nova fonte e o alcance da resposta.
