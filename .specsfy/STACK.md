# Stack do sistema

Documente tecnologias estruturais e a evidência executável que confirma cada
uma. Preserve decisões humanas nas seções livres deste arquivo.

## Inventário detectado

<!-- specsfy:stack:start -->
| Camada | Tecnologia | Evidência |
| --- | --- | --- |
| Framework | A confirmar | Nenhum manifest reconhecido |
<!-- specsfy:stack:end -->

## Decisões e observações do projeto

Acrescente aqui escolhas, restrições e contexto que não podem ser inferidos dos
manifests.

- **Linguagem do build:** Python 3.12+, testes com pytest. Fonte: escolha da
  pessoa no setup (2026-12-02, `.specsfy/USER-PROFILE.md`).
- **Distribuição:** addon VPK e pacote de áudio publicados em GitHub Releases.
  Fonte: escolha da pessoa no setup (2026-12-02).

### Pendências de stack

| Item | Fonte inspecionada | O que falta |
| --- | --- | --- |
| Manifest Python (`pyproject.toml`) | Raiz do repositório, sem manifests (`specsfy context inspect`) | Criar na primeira spec de implementação do build |
| Ferramentas Source 2 para compilar `.vsnd` e montar VPK | Nenhuma fonte no repositório | Pesquisar e decidir na spec do build (compilador de recursos e empacotador VPK compatíveis com Deadlock) |
