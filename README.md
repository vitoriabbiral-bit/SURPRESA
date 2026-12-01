# SURPRESA
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Por Toda Minha Vida — Jogo das Palavras</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600&family=Cormorant+Garamond:ital,wght@0,500;0,600;1,400&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-paper: #e6e5e0;
      --bg-card: #ecebe6;
      --ink: #6e6c67;
      --ink-soft: #87847e;
      --box-border: #7a7872;
      --box-bg: rgba(255, 255, 255, 0.45);
      --box-focus: #4f6d5d;
      --accent-sage: #5d8a72;
      --accent-terracotta: #c87b55;
      --accent-gold: #c9a258;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      background-color: #d6d4ce;
      font-family: 'Cinzel', Georgia, serif;
      color: var(--ink);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      overflow-x: hidden;
    }

    /* Folha vertical estilo convite/poema */
    .sheet {
      position: relative;
      width: 100%;
      max-width: 560px;
      min-height: 100vh;
      background:
        radial-gradient(circle at 20% 10%, rgba(255,255,255,0.45), transparent 45%),
        radial-gradient(circle at 85% 35%, rgba(255,255,255,0.35), transparent 50%),
        var(--bg-paper);
      box-shadow: 0 18px 50px rgba(35, 34, 30, 0.16);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding-bottom: 18px;
    }

    /* Topo com nuvens e balão bordados */
    .top-scene {
      position: relative;
      width: 100%;
      height: 175px;
      pointer-events: none;
      user-select: none;
    }

    .cloud-left {
      position: absolute;
      top: 4px;
      left: -26px;
      width: 245px;
      height: auto;
      filter: drop-shadow(0 4px 6px rgba(60, 55, 45, 0.12));
    }

    .cloud-right {
      position: absolute;
      top: 8px;
      right: -28px;
      width: 245px;
      height: auto;
      filter: drop-shadow(0 4px 6px rgba(60, 55, 45, 0.12));
    }

    .balloon-top {
      position: absolute;
      top: 12px;
      left: 50%;
      transform: translateX(-52%);
      width: 96px;
      height: auto;
      filter: drop-shadow(0 5px 8px rgba(45, 55, 48, 0.16));
    }

    .balloon-side {
      position: absolute;
      right: 14px;
      top: 635px;
      width: 92px;
      height: auto;
      opacity: 0.96;
      pointer-events: none;
      user-select: none;
      filter: drop-shadow(0 5px 8px rgba(45, 55, 48, 0.15));
      z-index: 2;
    }

    /* Corpo do poema com quadradinhos */
    .poem-container {
      position: relative;
      z-index: 3;
      width: 100%;
      padding: 6px 20px 24px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 20px;
      text-align: center;
      letter-spacing: 0.08em;
    }

    .stanza {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 5px;
      line-height: 1.32;
      font-size: clamp(0.76rem, 2.3vw, 0.92rem);
      font-weight: 400;
    }

    .line {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 5px;
    }

    .word-text {
      text-transform: uppercase;
      color: var(--ink);
    }

    .boxes-group {
      display: inline-flex;
      align-items: center;
      gap: 3px;
      vertical-align: middle;
    }

    .char-box {
      position: relative;
      width: 17px;
      height: 20px;
      border: 1.25px solid var(--box-border);
      background-color: var(--box-bg);
      text-align: center;
      font-family: 'Cinzel', Georgia, serif;
      font-size: 0.78rem;
      font-weight: 600;
      color: #3d3c38;
      text-transform: uppercase;
      outline: none;
      border-radius: 1px;
      transition: border-color 0.15s ease, background-color 0.15s ease, transform 0.12s ease;
      caret-color: var(--box-focus);
    }

    .char-box:focus {
      border-color: var(--box-focus);
      background-color: rgba(255, 255, 255, 0.92);
      transform: translateY(-1px);
      box-shadow: 0 0 0 2px rgba(79, 109, 93, 0.18);
    }

    .char-box.filled {
      background-color: rgba(255, 255, 255, 0.72);
    }

    /* Pequeno número no canto superior esquerdo do quadradinho */
    .box-num {
      position: absolute;
      top: 0.5px;
      left: 1.5px;
      font-family: sans-serif;
      font-size: 6.2px;
      line-height: 1;
      font-weight: 700;
      color: var(--ink-soft);
      pointer-events: none;
      user-select: none;
    }

    .char-box.has-num {
      padding-top: 4px;
      font-size: 0.72rem;
    }

    /* Bloco final "POR TODA MINHA VIDA" */
    .final-block {
      margin-top: 8px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
    }

    .final-title {
      font-size: clamp(0.78rem, 2.3vw, 0.94rem);
      letter-spacing: 0.1em;
      color: var(--ink);
    }

    .final-boxes {
      display: flex;
      gap: 5px;
    }

    .final-box {
      width: 24px;
      height: 27px;
      border-width: 1.4px;
      font-size: 0.9rem;
    }

    .final-box.has-num {
      padding-top: 5px;
      font-size: 0.85rem;
    }

    .final-boxes .box-num {
      font-size: 7px;
      top: 1px;
      left: 2px;
    }

    /* Botão discreto para limpar */
    .actions {
      margin-top: 6px;
      display: flex;
      gap: 10px;
      z-index: 4;
    }

    .btn-clear {
      background: rgba(255, 255, 255, 0.55);
      border: 1px solid rgba(110, 108, 103, 0.45);
      color: var(--ink);
      font-family: 'Cinzel', Georgia, serif;
      font-size: 0.68rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      padding: 6px 14px;
      border-radius: 999px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .btn-clear:hover {
      background: rgba(255, 255, 255, 0.9);
      border-color: var(--box-focus);
      color: #2f3b34;
    }

    /* Cenário inferior com carrossel estilo bordado */
    .bottom-scene {
      position: relative;
      width: 100%;
      margin-top: 8px;
      pointer-events: none;
      user-select: none;
      line-height: 0;
    }

    .carousel-svg {
      width: 100%;
      height: auto;
      display: block;
    }

    @media (max-width: 440px) {
      .char-box {
        width: 14px;
        height: 17px;
        font-size: 0.68rem;
      }
      .char-box.has-num {
        padding-top: 3px;
        font-size: 0.62rem;
      }
      .box-num {
        font-size: 5.5px;
      }
      .final-box {
        width: 21px;
        height: 24px;
      }
      .balloon-side {
        width: 72px;
        top: 575px;
        right: 6px;
      }
      .cloud-left, .cloud-right {
        width: 185px;
      }
    }
  </style>
</head>
<body>
  <main class="sheet">
    <!-- Padrões SVG reutilizáveis de ponto/miçanga para efeito bordado -->
    <svg width="0" height="0" style="position:absolute" aria-hidden="true">
      <defs>
        <!-- Nuvem bordada em creme/pérola -->
        <g id="embroidery-cloud">
          <path d="M36 96 C16 96, 8 81, 14 66 C8 54, 16 38, 32 38 C36 20, 56 12, 73 21 C85 11, 108 14, 117 29 C133 25, 149 36, 148 53 C162 58, 166 77, 155 89 C149 95, 140 96, 130 96 Z"
                fill="#e7dec9" stroke="#b9ad95" stroke-width="2.5" stroke-dasharray="3 2.5" stroke-linecap="round"/>
          <!-- Pontos de bordado internos -->
          <g fill="none" stroke="#c8bc9f" stroke-width="2" stroke-dasharray="2 3.5" stroke-linecap="round">
            <path d="M28 74 C36 62, 54 62, 64 74"/>
            <path d="M52 46 C64 34, 86 34, 98 46"/>
            <path d="M84 72 C96 58, 118 58, 130 72"/>
            <path d="M38 86 C65 82, 105 82, 134 86"/>
          </g>
          <!-- Estrelinhas bordadas -->
          <g stroke="#cfc4ac" stroke-width="1.6" stroke-linecap="round">
            <line x1="75" y1="54" x2="75" y2="66"/>
            <line x1="69" y1="60" x2="81" y2="60"/>
            <line x1="71" y1="56" x2="79" y2="64"/>
            <line x1="79" y1="56" x2="71" y2="64"/>
          </g>
        </g>

        <!-- Balão em ponto cruz / miçangas verde e terracota -->
        <g id="embroidery-balloon">
          <!-- Cesta embaixo -->
          <rect x="38" y="84" width="14" height="10" rx="1.5" fill="#b99063" stroke="#7c5b38" stroke-width="1.6" stroke-dasharray="2 1.5"/>
          <line x1="41" y1="74" x2="41" y2="84" stroke="#8b6b46" stroke-width="1.2" stroke-dasharray="2 2"/>
          <line x1="49" y1="74" x2="49" y2="84" stroke="#8b6b46" stroke-width="1.2" stroke-dasharray="2 2"/>
          <!-- Corpo do balão -->
          <path d="M45 8 C21 8, 11 28, 16 48 C20 62, 34 70, 38 75 L52 75 C56 70, 70 62, 74 48 C79 28, 69 8, 45 8 Z"
                fill="#5c8d76" stroke="#3c6351" stroke-width="2" stroke-dasharray="2.5 2"/>
          <!-- Faixas verticais em terracota/areia bordadas -->
          <path d="M33 9 C25 26, 26 52, 39 75" fill="none" stroke="#d4835a" stroke-width="8.5" stroke-dasharray="3 2.2" opacity="0.92"/>
          <path d="M57 9 C65 26, 64 52, 51 75" fill="none" stroke="#d4835a" stroke-width="8.5" stroke-dasharray="3 2.2" opacity="0.92"/>
          <path d="M45 8 L45 75" fill="none" stroke="#eadcc2" stroke-width="5.5" stroke-dasharray="2.5 2.5" opacity="0.88"/>
          <!-- Pontinhos estilo miçanga sobre o balão -->
          <g fill="#f5efe2" opacity="0.75">
            <circle cx="24" cy="28" r="1.3"/><circle cx="30" cy="22" r="1.3"/><circle cx="60" cy="22" r="1.3"/><circle cx="66" cy="28" r="1.3"/>
            <circle cx="22" cy="40" r="1.3"/><circle cx="68" cy="40" r="1.3"/><circle cx="28" cy="52" r="1.3"/><circle cx="62" cy="52" r="1.3"/>
          </g>
        </g>
      </defs>
    </svg>

    <!-- Topo: duas nuvens e um balão central -->
    <header class="top-scene" aria-hidden="true">
      <svg class="cloud-left" viewBox="0 0 175 112">
        <use href="#embroidery-cloud"/>
      </svg>
      <svg class="balloon-top" viewBox="0 0 90 102">
        <use href="#embroidery-balloon"/>
      </svg>
      <svg class="cloud-right" viewBox="0 0 175 112">
        <use href="#embroidery-cloud"/>
      </svg>
    </header>

    <!-- Balão decorativo lateral direito -->
    <svg class="balloon-side" viewBox="0 0 90 102" aria-hidden="true">
      <use href="#embroidery-balloon"/>
    </svg>

    <!-- Conteúdo principal com os quadradinhos -->
    <section class="poem-container" id="gameBoard" aria-label="Jogo de palavras">
      <!-- 1 -->
      <div class="stanza">
        <div class="line" data-boxes="8">
          <span class="word-text">TANTO TEMPO A</span>
        </div>
        <div class="line">
          <span class="word-text">SEU SORRISO, GOSTO E OLHAR</span>
        </div>
        <div class="line">
          <span class="word-text">SE PARECE AO MEU?</span>
        </div>
      </div>

      <!-- 2 -->
      <div class="stanza">
        <div class="line" data-boxes="7">
          <span class="word-text">PENSO SÓ EM</span>
        </div>
        <div class="line">
          <span class="word-text">FINALMENTE TE CHAMAR</span>
        </div>
        <div class="line">
          <span class="word-text">PELO NOME, O SEU</span>
        </div>
      </div>

      <!-- 3 -->
      <div class="stanza">
        <div class="line" data-boxes="4">
          <span class="word-text">TRANSFORMA MINHA</span>
        </div>
        <div class="line">
          <span class="word-text">DEIXA DA SUA COR</span>
        </div>
      </div>

      <!-- 4 -->
      <div class="stanza">
        <div class="line">
          <span class="word-text">TE SINTO EM CORES VIVAS</span>
        </div>
        <div class="line" data-boxes="4">
          <span class="word-text">OU AZUL, QUAL FOR</span>
        </div>
      </div>

      <!-- 5 -->
      <div class="stanza">
        <div class="line" data-boxes="6">
          <span class="word-text">EU</span>
          <span class="word-text">COM VOCÊ</span>
        </div>
        <div class="line">
          <span class="word-text">CLAMEI SÓ PRA VER</span>
        </div>
        <div class="line">
          <span class="word-text">VOCÊ DE PERTO</span>
        </div>
      </div>

      <!-- 6 -->
      <div class="stanza">
        <div class="line" data-boxes="4">
          <span class="word-text">SINTA O MEU</span>
          <span class="word-text">ENGRANDECER</span>
        </div>
        <div class="line">
          <span class="word-text">A CADA VENTO</span>
        </div>
        <div class="line" data-boxes="11">
          <span class="word-text">BATIDA</span>
        </div>
        <div class="line">
          <span class="word-text">VOCÊ</span>
        </div>
      </div>

      <!-- 7 -->
      <div class="stanza">
        <div class="line" data-boxes="12">
          <span class="word-text">FAZ O MEU AMOR</span>
        </div>
      </div>

      <!-- 8 -->
      <div class="stanza">
        <div class="line" data-boxes="3">
          <span class="word-text">A</span>
          <span class="word-text">SE VAI</span>
        </div>
        <div class="line">
          <span class="word-text">AMOR ME TRAZ</span>
        </div>
        <div class="line">
          <span class="word-text">MEU ANJO</span>
        </div>
        <div class="line">
          <span class="word-text">TE ESPEREI</span>
        </div>
      </div>

      <!-- 9: MEU BOM com 5 quadradinhos -->
      <div class="stanza">
        <div class="line" data-boxes="5">
          <span class="word-text">MEU BOM</span>
        </div>
        <div class="line">
          <span class="word-text">ENCONTRO PAZ</span>
        </div>
        <div class="line">
          <span class="word-text">MEU ANJO</span>
        </div>
        <div class="line">
          <span class="word-text">TE ESPEREI</span>
        </div>
      </div>

      <!-- Final: POR TODA MINHA VIDA com 4 quadradinhos numerados (1 a 4) -->
      <div class="final-block">
        <div class="final-title">POR TODA MINHA VIDA</div>
        <div class="final-boxes" id="finalBoxes"></div>
      </div>

      <div class="actions">
        <button type="button" class="btn-clear" id="clearBtn">Limpar tudo</button>
      </div>
    </section>

    <!-- Cenário inferior: vila e carrossel estilo bordado -->
    <footer class="bottom-scene" aria-hidden="true">
      <svg class="carousel-svg" viewBox="0 0 560 220" xmlns="http://www.w3.org/2000/svg">
        <!-- Gramado / colina bordada -->
        <path d="M0 175 Q 110 155, 230 172 T 560 166 L 560 220 L 0 220 Z" fill="#5b7352"/>
        <path d="M0 184 Q 140 168, 290 182 T 560 178 L 560 220 L 0 220 Z" fill="#465d3f" stroke="#8aa37c" stroke-width="1.5" stroke-dasharray="3 3"/>

        <!-- Pontos de grama bordada -->
        <g stroke="#b8cf9c" stroke-width="1.6" stroke-linecap="round">
          <path d="M35 196 L32 188 M35 196 L35 186 M35 196 L38 189"/>
          <path d="M125 202 L122 194 M125 202 L125 192 M125 202 L128 195"/>
          <path d="M265 198 L262 190 M265 198 L265 188 M265 198 L268 191"/>
          <path d="M410 203 L407 195 M410 203 L410 193 M410 203 L413 196"/>
          <path d="M510 195 L507 187 M510 195 L510 185 M510 195 L513 188"/>
        </g>

        <!-- Casa / palacete à esquerda -->
        <g stroke="#6c624d" stroke-width="1.5" stroke-dasharray="2.5 2">
          <rect x="22" y="72" width="118" height="102" fill="#e6dcc3"/>
          <polygon points="16,72 81,34 146,72" fill="#9c8c6f"/>
          <!-- Janelas -->
          <rect x="38" y="88" width="18" height="26" rx="8" fill="#5e6b73"/>
          <rect x="72" y="88" width="18" height="26" rx="8" fill="#5e6b73"/>
          <rect x="106" y="88" width="18" height="26" rx="8" fill="#5e6b73"/>
          <rect x="38" y="130" width="18" height="28" fill="#6b5b47"/>
          <rect x="72" y="130" width="18" height="28" fill="#6b5b47"/>
          <rect x="106" y="130" width="18" height="28" fill="#6b5b47"/>
        </g>

        <!-- Pavilhão central -->
        <g stroke="#78684b" stroke-width="1.5" stroke-dasharray="2.5 2">
          <rect x="148" y="96" width="118" height="78" fill="#efe7d2"/>
          <path d="M140 96 Q 207 42 274 96 Z" fill="#c7a96b"/>
          <line x1="166" y1="96" x2="166" y2="174" stroke="#9e8962" stroke-width="3"/>
          <line x1="193" y1="96" x2="193" y2="174" stroke="#9e8962" stroke-width="3"/>
          <line x1="221" y1="96" x2="221" y2="174" stroke="#9e8962" stroke-width="3"/>
          <line x1="248" y1="96" x2="248" y2="174" stroke="#9e8962" stroke-width="3"/>
        </g>

        <!-- Carrossel principal à direita -->
        <g stroke="#6c563b" stroke-width="1.5" stroke-dasharray="2.5 2">
          <!-- Base do carrossel -->
          <rect x="272" y="164" width="192" height="14" rx="3" fill="#b88b54"/>
          <!-- Colunas e detalhes -->
          <line x1="292" y1="96" x2="292" y2="164" stroke="#d8b982" stroke-width="3"/>
          <line x1="330" y1="96" x2="330" y2="164" stroke="#d8b982" stroke-width="3"/>
          <line x1="368" y1="96" x2="368" y2="164" stroke="#d8b982" stroke-width="3"/>
          <line x1="406" y1="96" x2="406" y2="164" stroke="#d8b982" stroke-width="3"/>
          <line x1="444" y1="96" x2="444" y2="164" stroke="#d8b982" stroke-width="3"/>

          <!-- Cavalinhos bordados -->
          <g fill="#f3ebd8">
            <ellipse cx="311" cy="134" rx="11" ry="6"/>
            <path d="M319 131 L324 122 L328 124 L323 133 Z"/>
            <ellipse cx="349" cy="124" rx="11" ry="6"/>
            <path d="M357 121 L362 112 L366 114 L361 123 Z"/>
            <ellipse cx="387" cy="136" rx="11" ry="6"/>
            <path d="M395 133 L400 124 L404 126 L399 135 Z"/>
            <ellipse cx="425" cy="126" rx="11" ry="6"/>
            <path d="M433 123 L438 114 L442 116 L437 125 Z"/>
          </g>

          <!-- Cúpula do carrossel -->
          <path d="M266 96 Q 368 42 470 96 Z" fill="#8f6243"/>
          <path d="M282 96 Q 368 56 454 96 Z" fill="#cfa25c"/>
          <line x1="368" y1="36" x2="368" y2="56" stroke="#d9b466" stroke-width="3"/>
        </g>

        <!-- Árvores / ciprestes bordados -->
        <g fill="#3f5b3c" stroke="#6c8c64" stroke-width="1.4" stroke-dasharray="2.5 2">
          <ellipse cx="484" cy="136" rx="15" ry="44"/>
          <ellipse cx="512" cy="124" rx="18" ry="56"/>
          <ellipse cx="540" cy="134" rx="16" ry="46"/>
        </g>
      </svg>
    </footer>
  </main>

  <script>
    (function () {
      const board = document.getElementById('gameBoard');
      const finalBoxesContainer = document.getElementById('finalBoxes');
      const clearBtn = document.getElementById('clearBtn');

      let runningNumber = 1;

      function createCharBox({ number = null, isFinal = false } = {}) {
        const wrapper = document.createElement('span');
        wrapper.className = 'boxes-group';

        const input = document.createElement('input');
        input.type = 'text';
        input.maxLength = 1;
        input.autocomplete = 'off';
        input.autocapitalize = 'characters';
        input.spellcheck = false;
        input.inputMode = 'text';
        input.className = 'char-box' + (isFinal ? ' final-box' : '') + (number ? ' has-num' : '');
        input.setAttribute('aria-label', number ? `Quadradinho ${number}` : 'Quadradinho de letra');

        if (number) {
          const numSpan = document.createElement('span');
          numSpan.className = 'box-num';
          numSpan.textContent = number;
          wrapper.appendChild(numSpan);
        }

        wrapper.appendChild(input);
        return { wrapper, input };
      }

      // Gera os quadradinhos numerados nas linhas marcadas com data-boxes
      board.querySelectorAll('.line[data-boxes]').forEach((line) => {
        const count = parseInt(line.getAttribute('data-boxes'), 10);
        const group = document.createElement('span');
        group.className = 'boxes-group';

        for (let i = 0; i < count; i++) {
          const { wrapper } = createCharBox({ number: runningNumber++ });
          group.appendChild(wrapper);
        }

        const words = line.querySelectorAll('.word-text');
        if (words.length >= 2) {
          words[0].insertAdjacentElement('afterend', group);
        } else {
          line.appendChild(group);
        }
      });

      // Gera os 4 quadradinhos finais (1 a 4) em "POR TODA MINHA VIDA"
      for (let i = 1; i <= 4; i++) {
        const { wrapper } = createCharBox({ number: i, isFinal: true });
        finalBoxesContainer.appendChild(wrapper);
      }

      // Navegação fluida entre quadradinhos
      const allInputs = Array.from(document.querySelectorAll('.char-box'));

      allInputs.forEach((input, idx) => {
        input.addEventListener('input', (e) => {
          const val = e.target.value.replace(/[^a-zA-ZÀ-ÿ]/g, '').toUpperCase();
          e.target.value = val.slice(-1);
          e.target.classList.toggle('filled', Boolean(e.target.value));

          if (e.target.value && idx < allInputs.length - 1) {
            allInputs[idx + 1].focus();
          }
        });

        input.addEventListener('keydown', (e) => {
          if (e.key === 'Backspace') {
            if (!input.value && idx > 0) {
              allInputs[idx - 1].value = '';
              allInputs[idx - 1].classList.remove('filled');
              allInputs[idx - 1].focus();
            } else {
              input.value = '';
              input.classList.remove('filled');
            }
          } else if (e.key === 'ArrowLeft' && idx > 0) {
            e.preventDefault();
            allInputs[idx - 1].focus();
          } else if (e.key === 'ArrowRight' && idx < allInputs.length - 1) {
            e.preventDefault();
            allInputs[idx + 1].focus();
          }
        });
      });

      clearBtn.addEventListener('click', () => {
        allInputs.forEach((inp) => {
          inp.value = '';
          inp.classList.remove('filled');
        });
        if (allInputs[0]) allInputs[0].focus();
      });
    })();
  </script>
</body>
</html>