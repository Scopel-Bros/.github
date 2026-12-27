# Padrão dos repositórios

## QA
- Sistema com cliente: branch da issue → milestone/vX.Y.Z → qa → main → produção à mão.
- Sistema interno e base: branch da issue → milestone/vX.Y.Z → main → tag.
- Biblioteca, site e protótipo: branch → main (tag só nas bibliotecas).

## Milestones
- O nome é a versão (vX.Y.Z). O segundo número muda com funcionalidade nova e o terceiro com correção.
- A descrição diz o que dá para fazer ao final.
- Repositório com versões tem uma milestone Backlog, sempre aberta.
- Data de entrega só quando existe prazo de verdade.
- A milestone fecha quando a versão está na main e a tag foi criada.

## Issues
- Título começa com o verbo e diz o resultado.
- Tipo: Feature, Bug ou Task.
- Milestone: a versão em que entra, ou Backlog.
- Texto: Objetivo, O que fazer e Como testar.
- A issue fica aberta até passar no teste.
- Em repositório que serve de base para outros, o commit fecha a issue com Closes dono/repositório#12.
