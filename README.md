# SYNC LED PIXEL — LED Planner

Planejador de telas de LED que roda no navegador: escolha de gabinetes, geometria (plana, côncava, convexa, arco, cilindro), mistura 500×500 + 500×1000, resultados (resolução, área, proporção), planta com numeração e cabeamento por porta, vista 3D e modo Pro com várias telas.

- **Site:** https://jeffersonnotario-sys.github.io/sync-led-pixel/
- `index.html` — o app completo (um único arquivo, publicado pelo GitHub Pages).
- `led-planner.html` — a mesma versão no formato usado no artifact do Claude.

Os projetos ficam salvos no navegador de cada pessoa (localStorage). Use **JSON** e **Importar** para levar um projeto de um computador para outro.

## Instalar como app (PWA)

- **Android (Chrome):** abra o site e toque em **Instalar app** (no topo da página ou no menu ⋮ → *Instalar app*).
- **Windows / Mac (Chrome ou Edge):** clique em **Instalar app** no topo ou no ícone de instalar na barra de endereço.
- **iPhone / iPad (Safari):** Compartilhar → **Adicionar à Tela de Início**.

Depois da primeira visita o app abre mesmo sem internet. Ao mudar o app, aumente `VERSION` em `sw.js` para os apps instalados baixarem a versão nova.
