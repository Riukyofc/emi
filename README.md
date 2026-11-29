# Sobre Caracóis & Aquarela

Uma experiência poética interativa e mobile-first construída ao redor do poema sobre caracóis, com tela de carregamento coreografada, transição atmosférica do grafite-pó para a aquarela interativa e micro-interações táteis.

## Destaques da experiência

- **Tela de carregamento do caracol:** ilustração em SVG estilo giz deslizando de `00%` a `100%` sobre um rastro sinuoso que muda de grafite para aquarela, com espiral da concha desenhada ao vivo e botão *"Pular"*.
- **Arco visual em 3 atos:**
  1. **O nó e o pó:** fio desenhado em forma de nó, versos em *masked line reveal*, partículas de poeira e barquinho de papel navegando com o scroll.
  2. **Em aquarela:** atmosfera que floresce em manchas suaves de cor e tela interativa de pintura em aquarela com o dedo (*touch-friendly*, paleta de cores e opção de limpar/espalhar).
  3. **O caracol e você:** pausa contemplativa, caracol ilustrado interativo (`caracol-ilustracao.jpg`) que reage ao toque, revelação em dois tempos de *"...ou em você."* e pausa guiada de respiração (*"Pensar no caracol"*).
- **Performance mobile-first:** CSS autoral sem build step nem CDN de Tailwind, textura de papel em tile estático, barra de progresso via CSS Scroll-Driven Animations (`animation-timeline: scroll()`) com fallback em JS, micro-sons opcionais via Web Audio API e Lenis ativado apenas em desktop.

## Estrutura principal

- `index.html` — Experiência completa com o painel `POEMA_CONFIG` no topo do `<script>` para personalizar frases do preloader, sussurros do caracol, cores ou assinatura opcional.
- `musica-fundo.mp3` — Trilha sonora de fundo em loop extraída do áudio enviado.
- `caracol-ilustracao.jpg` — Ilustração do caracol utilizada no Ato III.
