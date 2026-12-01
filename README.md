# The Origins of English

Jogo educativo em um único arquivo HTML (mundo 2D + renderizador 3D WebGL próprio). Interface em português, com inglês.

## Como jogar
Abra `index.html` no navegador (Chrome/Android). Também funciona no GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.

## Recursos
- Tela de carregamento 0–100%
- Escolha de viajante masculino/feminina e modo 2D ou 3D
- Clima, luz, vento e materiais; dublagem

## Estrutura
- `index.html` — jogo completo (build final)
- `tools/` — scripts que geraram o build (`patch*.py`, loader, rosto, GLB)
- `tests/` — testes Playwright (`npm i playwright`)
