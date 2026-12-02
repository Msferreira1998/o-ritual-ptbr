# Projeto

## História e motivação

Deadlock, jogo da Valve, não tem dublagem em português do Brasil. O Ritual PT-BR
nasce para oferecer essa dublagem como mod de fã, produzido com auxílio de IA,
e aberto para que a comunidade possa corrigir, adaptar e derivar o trabalho.

## Finalidade

Entregar um addon instalável no Deadlock que substitui as falas originais por
falas dubladas em PT-BR, acompanhado de tudo o que é necessário para outra
pessoa reconstruí-lo ou modificá-lo.

## Pessoas e contexto de uso

- Jogadores brasileiros que instalam o addon para jogar com dublagem PT-BR.
- Pessoas que fazem fork do projeto para ajustar traduções, trocar falas ou
  criar variantes do mod.

## Capacidades principais

- Traduções e glossário de termos do jogo (heróis, itens, habilidades)
  versionados em texto.
- Manifesto de falas que liga cada ID de fala ao arquivo de áudio, ao hash e
  ao texto traduzido.
- Script de build que valida o manifesto contra o pacote de áudio e monta o
  addon (VPK).
- Publicação do addon e do pacote de áudio em GitHub Releases.

## Limites

- Este repositório não contém as ferramentas de produção (extração,
  transcrição, tradução automática, geração de voz, revisão). Elas ficam em
  repositório privado separado, e somente seus resultados entram aqui.
- Áudios não são versionados no Git; são distribuídos como pacote em cada
  Release (ver `.specsfy/RULES.md`).
- Os assets originais do jogo pertencem à Valve e não são cobertos pela
  licença MIT do projeto.

## Contexto técnico

Script de build em Python 3.12+ com testes em pytest, ainda sem manifest no
repositório. Detalhes verificáveis ficam em `.specsfy/STACK.md` e
`.specsfy/DATABASE.md`.
