<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, viewport-fit=cover">
  <title>Control RC por Tonos</title>
  <style>
    * {
      box-sizing: border-box;
      touch-action: manipulation;
      user-select: none;
      -webkit-user-select: none;
    }
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #0d0e12;
      color: #ffffff;
      margin: 0;
      padding: 10px;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
    }

    /* Chasis del Control Remoto */
    .rc-controller {
      width: 100%;
      max-width: 850px;
      height: 100%;
      max-height: 380px;
      background: linear-gradient(145deg, #1f232a, #14171c);
      border: 3px solid #2d323d;
      border-radius: 40px;
      box-shadow: inset 0 2px 5px rgba(255,255,255,0.05), 0 10px 30px rgba(0,0,0,0.8);
      display: grid;
      grid-template-columns: 1fr 180px 1fr;
      align-items: center;
      padding: 20px 30px;
      gap: 15px;
      position: relative;
    }

    /* Panel Central (Encendido y Tono Perpetuo) */
    .center-panel {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 15px;
      background: #121418;
      padding: 15px;
      border-radius: 20px;
      border: 1px solid #2a2e38;
      box-shadow: inset 0 0 10px rgba(0,0,0,0.5);
    }
    .brand-title {
      font-size: 14px;
      font-weight: 800;
      letter-spacing: 2px;
      color: #8a94a6;
      text-transform: uppercase;
    }
    
    /* Botón Tono Perpetuo / Mantenimiento */
    .btn-perpetuo {
      width: 100%;
      background: linear-gradient(180deg, #d32f2f, #9a0007);
      color: white;
      border: 2px solid #ff6659;
      padding: 12px 8px;
      font-size: 11px;
      font-weight: bold;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(211, 47, 47, 0.4);
      cursor: pointer;
      text-transform: uppercase;
      letter-spacing: 1px;
      transition: all 0.2s;
    }
    .btn-perpetuo.activo {
      background: linear-gradient(180deg, #388e3c, #1b5e20);
      border-color: #66bb6a;
      box-shadow: 0 0 15px rgba(76, 175, 80, 0.6);
    }

    /* Controles de Tracción (Izquierda - Avanzar / Retroceder) */
    .control-group-vertical {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 15px;
      width: 100%;
    }

    /* Controles de Dirección (Derecha - Izquierda / Derecha) */
    .control-group-horizontal {
      display: flex;
      flex-direction: row;
      justify-content: center;
      align-items: center;
      gap: 15px;
      width: 100%;
    }

    /* Botones Estilo Mando RC */
    .btn-rc {
      background: linear-gradient(145deg, #2c313c, #1e222a);
      border: 2px solid #3e4452;
      color: #e0e6ed;
      font-size: 16px;
      font-weight: bold;
      border-radius: 16px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      box-shadow: 0 6px 0 #14161b, 0 8px 15px rgba(0,0,0,0.5);
      cursor: pointer;
      transition: transform 0.05s, box-shadow 0.05s;
    }
    
    .btn-rc:active, .btn-rc.presionado {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #14161b, 0 3px 8px rgba(0,0,0,0.8);
      background: linear-gradient(145deg, #007acc, #005999);
      border-color: #33a6ff;
      color: #ffffff;
    }

    /* Tamaños específicos */
    .btn-vertical {
      width: 140px;
      height: 90px;
    }
    .btn-horizontal {
      width: 110px;
      height: 110px;
    }

    .freq-tag {
      font-size: 10px;
      opacity: 0.6;
      margin-top: 4px;
    }

    /* Indicador Orientación Pantalla */
    @media (orientation: portrait) {
      body::before {
        content: "🔄 Gira tu celular a modo Horizontal";
        position: fixed;
        top: 0; left: 0; right: 0; bottom: 0;
        background: #0d0e12;
        z-index: 9999;
        display: flex;
        justify-content: center;
        align-items: center;
        font-size: 20px;
        font-weight: bold;
        color: #ff9800;
        text-align: center;
        padding: 20px;
      }
    }
  </style>
</head>
<body>

  <div class="rc-controller">
    
    <!-- LADO IZQUIERDO: Avanzar / Retroceder -->
    <div class="control-group-vertical">
      <button class="btn-rc btn-vertical" data-freq="300">
        ▲ AVANZAR
        <span class="freq-tag">300 Hz</span>
      </button>
      <button class="btn-rc btn-vertical" data-freq="600">
        ▼ RETROCEDER
        <span class="freq-tag">600 Hz</span>
      </button>
    </div>

    <!-- CENTRO: Tono Perpetuo y Marca -->
    <div class="center-panel">
      <div class="brand-title">RC TONE CTRL</div>
      <button id="btnPerpetuo" class="btn-perpetuo">
        TONO CONTINUO<br>(3000 Hz): OFF
      </button>
    </div>

    <!-- LADO DERECHO: Izquierda / Derecha -->
    <div class="control-group-horizontal">
      <button class="btn-rc btn-horizontal" data-freq="1200">
        ◀ IZQ
        <span class="freq-tag">1200 Hz</span>
      </button>
      <button class="btn-rc btn-horizontal" data-freq="2400">
        DER ▶
        <span class="freq-tag">2400 Hz</span>
      </button>
    </div>

  </div>

  <script>
    let audioCtx = null;
    let osciladorPerpetuo = null;
    let gainPerpetuo = null;
    let perpetuoActivo = false;
    const osciladoresActivos = {};

    // Inicializar Contexto de Audio
    function initAudio() {
      if (!audioCtx) {
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      }
      if (audioCtx.state === 'suspended') {
        audioCtx.resume();
      }
    }

    // Encender un tono
    function encenderTono(id, freq) {
      initAudio();
      if (osciladoresActivos[id]) return;

      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();

      osc.type = 'sine'; // Onda senoidal pura
      osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
      gain.gain.setValueAtTime(0.4, audioCtx.currentTime); // Volumen óptimo

      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();

      osciladoresActivos[id] = { osc, gain };
    }

    // Apagar un tono
    function apagarTono(id) {
      if (osciladoresActivos[id]) {
        osciladoresActivos[id].osc.stop();
        osciladoresActivos[id].osc.disconnect();
        delete osciladoresActivos[id];
      }
    }

    // Eventos Táctiles para los Botones de Dirección/Tracción
    document.querySelectorAll('.btn-rc').forEach(btn => {
      const freq = parseFloat(btn.dataset.freq);
      const id = 'btn_' + freq;

      // Eventos para Celular (Táctil)
      btn.addEventListener('touchstart', (e) => {
        e.preventDefault();
        btn.classList.add('presionado');
        encenderTono(id, freq);
      });

      btn.addEventListener('touchend', (e) => {
        e.preventDefault();
        btn.classList.remove('presionado');
        apagarTono(id);
      });

      // Eventos para prueba con Ratón
      btn.addEventListener('mousedown', () => {
        btn.classList.add('presionado');
        encenderTono(id, freq);
      });
      btn.addEventListener('mouseup', () => {
        btn.classList.remove('presionado');
        apagarTono(id);
      });
    });

    // Control del Tono Perpetuo (3000 Hz)
    const btnPerpetuo = document.getElementById('btnPerpetuo');

    btnPerpetuo.addEventListener('click', () => {
      initAudio();

      if (!perpetuoActivo) {
        osciladorPerpetuo = audioCtx.createOscillator();
        gainPerpetuo = audioCtx.createGain();

        osciladorPerpetuo.type = 'sine';
        osciladorPerpetuo.frequency.setValueAtTime(3000, audioCtx.currentTime); // 3000 Hz Fijo
        gainPerpetuo.gain.setValueAtTime(0.3, audioCtx.currentTime);

        osciladorPerpetuo.connect(gainPerpetuo);
        gainPerpetuo.connect(audioCtx.destination);

        osciladorPerpetuo.start();
        perpetuoActivo = true;

        btnPerpetuo.innerHTML = "TONO CONTINUO<br>(3000 Hz): ON";
        btnPerpetuo.classList.add('activo');
      } else {
        if (osciladorPerpetuo) {
          osciladorPerpetuo.stop();
          osciladorPerpetuo.disconnect();
          osciladorPerpetuo = null;
        }
        perpetuoActivo = false;

        btnPerpetuo.innerHTML = "TONO CONTINUO<br>(3000 Hz): OFF";
        btnPerpetuo.classList.remove('activo');
      }
    });
  </script>
</body>
</html>

