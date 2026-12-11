# AGENTS.md: site do livro

## Regras
- Nunca versione `conteudo/`, `_previa/` nem a chave do site.
- Edite em `web/`; `docs/` é saída de `tools/montar.py`.
- `web/js/` e `docs/js/` precisam ficar iguais (o CI confere).
- Mudanças no cadastro (`apps-script/Code.gs`) preservam o consentimento.
- Decisões de arquitetura vão para `adr/`.

## Precedência
Se este arquivo e o código discordarem, siga o código e
aponte a inconsistência.
