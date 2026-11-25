# Para Emi — See You Again

Uma carta digital interativa e mobile-first, inspirada visual e musicalmente em **See You Again** (*Flower Boy*, Tyler, The Creator feat. Kali Uchis), feita para acompanhar uma carta física via QR Code.

## Destaques da experiência mobile

- **Carregamento instantâneo (sem build step):** CSS autoral otimizado sem compilador Tailwind em tempo de execução, textura de papel leve em tile estático e áudio sob demanda (`preload="metadata"`).
- **Dock de áudio na zona do polegar:** controle flutuante inferior respeitando `safe-area-inset-bottom`, barra de progresso da música em tempo real, sussurros da letra e abertura do Spotify em bottom sheet nativo (`<dialog>`).
- **Lente 20/20 Vision interativa:** foco óptico aproximado no brilho dos olhos (`foto-5-olhos.jpeg`) com controle deslizante nativo acessível e revelação de verso secreto.
- **Carrossel Polaroid 3D com swipe nativo:** galeria horizontal com `scroll-snap`, indicadores táteis e flip 3D em cada foto para ler as dedicatórias no verso.
- **Bilhetes dobrados e selo de memória:** abertura fluida com `<details>`/`<summary>`, micro-sons em Web Audio API e salvamento da data no navegador.

## Estrutura

- `index.html` — Experiência completa com o painel `CARTA_CONFIG` no topo do `<script>` para editar textos, fotos e bilhetes facilmente.
- `imprimir-qrcode.html` — Folha A4 pronta para impressão e recorte dos QR Codes decorados (3,5 cm, 4,5 cm e 5,5 cm).
- `see-you-again.mp3` — Áudio de fundo em loop iniciado ao abrir a carta.
- `foto-1-mesa3.jpeg`, `foto-2-refugio.jpeg`, `foto-3-calmaria.jpeg`, `foto-4-olhar.jpeg`, `foto-5-cumplicidade.jpeg` — Fotografias utilizadas no carrossel de Polaroids 3D.
- `foto-5-olhos.jpeg` — Recorte dedicado à lente interativa da seção *20/20 Vision*.

## Publicação (Netlify / GitHub Pages)

- **Netlify:** publique diretamente a pasta raiz do projeto (ex.: `https://emyyyy.netlify.app/`).
- **GitHub Pages:** em **Settings → Pages**, selecione **Deploy from a branch**, branch **`main`**, pasta **`/ (root)`**, e clique em **Save**.
