# <!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Para Litzyy</title>
  <style>
    /* Reinicio básico y configuración general */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      background: radial-gradient(circle at top, #281b36 0%, #120d1d 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-family: system-ui, -apple-system, sans-serif;
      color: #fff;
      overflow: hidden;
      padding: 20px;
      user-select: none;
    }

    /* Globo de diálogo superior con las frases de disculpa */
    .bubble {
      min-height: 54px;
      max-width: 90vw;
      background: #fff8e7;
      color: #2b1810;
      border: 3px solid #e0a82e;
      border-radius: 22px;
      padding: 12px 22px;
      font-size: 1.25rem;
      font-weight: 700;
      text-align: center;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.35);
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 18px;
      opacity: 0;
      transform: translateY(8px) scale(0.95);
      transition: opacity 0.25s ease, transform 0.25s ease;
    }

    .bubble.show {
      opacity: 1;
      transform: translateY(0) scale(1);
    }

    /* Escenario central del personaje y controles */
    .stage {
      position: relative;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }

    /* Botón invisible envolvente para tocar o hacer clic en Harry */
    #harry-btn {
      background: none;
      border: none;
      cursor: pointer;
      padding: 8px;
      border-radius: 24px;
      transition: transform 0.18s ease;
      outline: none;
      -webkit-tap-highlight-color: transparent;
    }

    #harry-btn:hover {
      transform: scale(1.04);
    }

    #harry-btn:active {
      transform: scale(0.94);
    }

    .harry-svg {
      width: min(290px, 72vw);
      height: auto;
      display: block;
      filter: drop-shadow(0 12px 24px rgba(0, 0, 0, 0.45));
    }

    /* Elementos flotantes (corazones, chispas y destellos) */
    .floating-item {
      position: fixed;
      pointer-events: none;
      font-size: 1.5rem;
      animation: floatUp 1.4s ease-out forwards;
      z-index: 50;
    }

    @keyframes floatUp {
      0% {
        opacity: 1;
        transform: translate(-50%, -50%) scale(0.6) rotate(0deg);
      }
      100% {
        opacity: 0;
        transform: translate(-50%, -170px) scale(1.35) rotate(18deg);
      }
    }

    /* Botón de confirmación del pinki pomis */
    #pinky-btn {
      margin-top: 20px;
      display: none;
      background: linear-gradient(135deg, #ff7eb3, #ff4d8d);
      color: #fff;
      border: 2px solid #ffd166;
      border-radius: 999px;
      padding: 12px 26px;
      font-size: 1.1rem;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 8px 20px rgba(255, 77, 141, 0.4);
      transition: transform 0.2s ease;
    }

    #pinky-btn:hover {
      transform: scale(1.06);
    }

    #pinky-btn.visible {
      display: inline-block;
      animation: popIn 0.35s ease;
    }

    @keyframes popIn {
      0% { transform: scale(0.7); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }
  </style>
</head>
<body>

  <!-- Globo de texto donde aparecen las frases al tocar a Harry -->
  <div class="bubble" id="speech-bubble"></div>

  <div class="stage">
    <!-- Personaje chibi estilo sticker de Harry Potter en SVG -->
    <button id="harry-btn" aria-label="Tocar a Harry">
      <svg class="harry-svg" viewBox="0 0 320 380" xmlns="http://www.w3.org/2000/svg">
        <!-- Contorno dorado exterior tipo sticker -->
        <path
          d="M160 16
             C98 16, 54 54, 48 112
             C32 118, 22 134, 26 152
             L58 228
             C50 236, 48 248, 56 258
             C62 266, 74 268, 84 262
             L94 252
             L94 316
             C94 328, 102 336, 114 336
             L114 352
             C104 354, 98 360, 98 368
             L148 368
             C152 368, 155 365, 155 360
             L155 336
             L165 336
             L165 360
             C165 365, 168 368, 172 368
             L222 368
             C222 360, 216 354, 206 352
             L206 336
             C218 336, 226 328, 226 316
             L226 244
             C254 236, 274 206, 274 166
             C274 148, 268 130, 258 114
             C254 56, 214 16, 160 16 Z"
          fill="#e5b93c"
          stroke="#e5b93c"
          stroke-width="18"
          stroke-linejoin="round"
        />

        <!-- Varita mágica levantada a la izquierda -->
        <g id="wand-group" transform="rotate(0 82 242)">
          <path
            d="M84 244 L34 134 L42 130 L92 240 Z"
            fill="#8b5a2b"
            stroke="#1f140e"
            stroke-width="5"
            stroke-linejoin="round"
          />
          <polygon
            points="58,184 64,181 67,188 61,191"
            fill="#6d441e"
            stroke="#1f140e"
            stroke-width="3"
          />
        </g>

        <!-- Piernas y zapatos -->
        <rect x="118" y="314" width="32" height="22" rx="4" fill="#3a2826" stroke="#1f140e" stroke-width="5" />
        <rect x="170" y="314" width="32" height="22" rx="4" fill="#3a2826" stroke="#1f140e" stroke-width="5" />
        <path d="M108 356 Q108 336 128 336 L148 336 L148 358 L108 358 Z" fill="#1f1a24" stroke="#1f140e" stroke-width="5" stroke-linejoin="round" />
        <path d="M172 336 L192 336 Q212 336 212 356 L212 358 L172 358 Z" fill="#1f1a24" stroke="#1f140e" stroke-width="5" stroke-linejoin="round" />

        <!-- Túnica negra con escudo dorado -->
        <path
          d="M102 224 L218 224 L224 316 L96 316 Z"
          fill="#1b1b1f"
          stroke="#1f140e"
          stroke-width="5.5"
          stroke-linejoin="round"
        />
        <polygon points="148,224 172,224 160,250" fill="#d9dee5" stroke="#1f140e" stroke-width="4" stroke-linejoin="round" />
        <path
          d="M182 252 L200 252 L200 266 Q200 275 191 278 Q182 275 182 266 Z"
          fill="#e5b93c"
          stroke="#1f140e"
          stroke-width="4"
          stroke-linejoin="round"
        />

        <!-- Brazos -->
        <path
          d="M106 232 L76 248 L88 266 L116 252 Z"
          fill="#1b1b1f"
          stroke="#1f140e"
          stroke-width="5"
          stroke-linejoin="round"
        />
        <circle cx="78" cy="252" r="11" fill="#f7cbb5" stroke="#1f140e" stroke-width="5" />

        <path
          d="M214 232 L238 246 L228 266 L206 254 Z"
          fill="#1b1b1f"
          stroke="#1f140e"
          stroke-width="5"
          stroke-linejoin="round"
        />
        <circle cx="228" cy="258" r="10" fill="#f7cbb5" stroke="#1f140e" stroke-width="5" />

        <!-- Bufanda de Gryffindor roja y dorada -->
        <path
          d="M104 206 Q160 220 216 206 L216 230 Q160 242 104 230 Z"
          fill="#d93829"
          stroke="#1f140e"
          stroke-width="5"
          stroke-linejoin="round"
        />
        <rect x="128" y="210" width="22" height="23" fill="#e5b93c" stroke="#1f140e" stroke-width="4" />
        <rect x="174" y="210" width="22" height="23" fill="#e5b93c" stroke="#1f140e" stroke-width="4" />

        <path
          d="M126 228 L156 228 L156 286 L126 286 Z"
          fill="#d93829"
          stroke="#1f140e"
          stroke-width="5"
          stroke-linejoin="round"
        />
        <rect x="128" y="242" width="26" height="18" fill="#e5b93c" stroke="#1f140e" stroke-width="3.5" />
        <rect x="128" y="268" width="26" height="16" fill="#e5b93c" stroke="#1f140e" stroke-width="3.5" />

        <!-- Cabeza chibi -->
        <path
          d="M64 138
             C64 76, 104 42, 160 42
             C216 42, 256 76, 256 138
             C256 186, 218 214, 160 214
             C102 214, 64 186, 64 138 Z"
          fill="#f7cbb5"
          stroke="#1f140e"
          stroke-width="6"
        />

        <!-- Cicatriz de rayo naranja en la frente -->
        <polyline
          points="106,96 116,104 108,112 117,120"
          fill="none"
          stroke="#f39c4a"
          stroke-width="5"
          stroke-linecap="round"
          stroke-linejoin="round"
        />

        <!-- Cejas, ojos y lentes redondos grandes -->
        <line x1="106" y1="128" x2="136" y2="132" stroke="#5a3821" stroke-width="6" stroke-linecap="round" />
        <line x1="184" y1="132" x2="214" y2="128" stroke="#5a3821" stroke-width="6" stroke-linecap="round" />

        <circle cx="122" cy="154" r="13" fill="#1f140e" />
        <circle cx="198" cy="154" r="13" fill="#1f140e" />
        <circle cx="118" cy="150" r="4" fill="#ffffff" />
        <circle cx="194" cy="150" r="4" fill="#ffffff" />

        <circle cx="122" cy="154" r="30" fill="none" stroke="#1f140e" stroke-width="6" />
        <circle cx="198" cy="154" r="30" fill="none" stroke="#1f140e" stroke-width="6" />
        <line x1="152" y1="154" x2="168" y2="154" stroke="#1f140e" stroke-width="6" />
        <line x1="65" y1="150" x2="92" y2="153" stroke="#1f140e" stroke-width="5" />
        <line x1="228" y1="153" x2="255" y2="150" stroke="#1f140e" stroke-width="5" />

        <!-- Boca -->
        <path
          d="M150 182 Q160 192 170 182"
          fill="none"
          stroke="#1f140e"
          stroke-width="5"
          stroke-linecap="round"
        />

        <!-- Cabello castaño despeinado -->
        <path
          d="M62 146
             C52 84, 92 26, 160 26
             C228 26, 268 84, 258 146
             C252 128, 244 114, 236 106
             L226 128
             L204 102
             L184 128
             L162 96
             L142 128
             L118 98
             L96 124
             L82 104
             C74 116, 68 130, 62 146 Z"
          fill="#6b4423"
          stroke="#1f140e"
          stroke-width="6"
          stroke-linejoin="round"
        />
      </svg>
    </button>

    <!-- Botón de confirmación al llegar a la última frase -->
    <button id="pinky-btn">🤙 ¡Sí, pinki pomis! 💖</button>
  </div>

  <script>
    try {
      // Secuencia exacta de frases al tocar o hacer clic sobre Harry
      const phrases = [
        "perodonnn",
        "te quieroo mi litzyy",
        "te extrañooo",
        "te quiero millones",
        "pinki pomis??"
      ];

      let index = 0;
      const harryBtn = document.getElementById("harry-btn");
      const bubble = document.getElementById("speech-bubble");
      const wandGroup = document.getElementById("wand-group");
      const pinkyBtn = document.getElementById("pinky-btn");

      // Lanza chispas, corazones y destellos flotantes en pantalla
      function spawnSparkles(x, y, count = 7) {
        const icons = ["💖", "✨", "💛", "🪄", "💕"];
        for (let i = 0; i < count; i++) {
          const el = document.createElement("span");
          el.className = "floating-item";
          el.textContent = icons[Math.floor(Math.random() * icons.length)];
          const offsetX = (Math.random() - 0.5) * 180;
          const offsetY = (Math.random() - 0.5) * 120;
          el.style.left = `${x + offsetX}px`;
          el.style.top = `${y + offsetY}px`;
          document.body.appendChild(el);
          setTimeout(() => el.remove(), 1400);
        }
      }

      // Anima el movimiento de la varita mágica
      function waveWand() {
        wandGroup.setAttribute("transform", "rotate(-16 82 242)");
        setTimeout(() => {
          wandGroup.setAttribute("transform", "rotate(8 82 242)");
        }, 140);
        setTimeout(() => {
          wandGroup.setAttribute("transform", "rotate(0 82 242)");
        }, 280);
      }

      // Interacción al tocar o hacer clic sobre Harry
      harryBtn.addEventListener("click", (e) => {
        const currentPhrase = phrases[index % phrases.length];
        bubble.textContent = currentPhrase;
        bubble.classList.add("show");

        waveWand();

        const rect = harryBtn.getBoundingClientRect();
        const cx = e.clientX || rect.left + rect.width / 2;
        const cy = e.clientY || rect.top + rect.height / 2;
        spawnSparkles(cx, cy, 7);

        if (index >= phrases.length - 1) {
          pinkyBtn.classList.add("visible");
        }

        index++;
      });

      // Confirmación al pulsar "¡Sí, pinki pomis! 💖"
      pinkyBtn.addEventListener("click", (e) => {
        bubble.textContent = "pinki pomis sellado 💖✨";
        bubble.classList.add("show");
        waveWand();

        const rect = pinkyBtn.getBoundingClientRect();
        const cx = e.clientX || rect.left + rect.width / 2;
        const cy = e.clientY || rect.top + rect.height / 2;
        spawnSparkles(cx, cy, 22);
      });
    } catch (error) {
      console.error("Error en la interacción:", error);
    }
  </script>
</body>
</html>
