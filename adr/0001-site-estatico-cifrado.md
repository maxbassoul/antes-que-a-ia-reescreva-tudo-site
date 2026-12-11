# ADR-0001: Site estático cifrado com entrega de chave por cadastro

Status: aceita. Registrada retroativamente em 2026-12-11.

## Contexto
A área do leitor é hospedada no GitHub Pages, a partir de um repositório
público, e não deve expor o texto do livro em aberto.

## Decisão
Páginas, posts e dados vão em um único pacote (`docs/cofre.json`),
comprimido com gzip e cifrado com AES-256-GCM. Um Google Apps Script
entrega a chave depois de conferir o código do livro e registrar nome,
e-mail e consentimento.

## Consequências
- Não há servidor próprio para operar.
- Quem recebe a chave consegue lê-la no navegador: o controle é uma
  barreira de acesso, não proteção contra cópia.
- O código do livro é compartilhado entre os leitores. O autor aceita acesso
  amplo: o objetivo é divulgar o material.

## Alternativas
Esta ADR não registra alternativas avaliadas na época.
