# Guia de Otimização e Soluções para Renderização Rápida (HyperFrames + Three.js + FFmpeg)

Este documento reúne todos os gargalos, bugs e soluções encontrados durante a geração e otimização dos vídeos **Why Story Shorts 3D** com **HyperFrames**, **Three.js** e **FFmpeg** em ambiente headless (CPU / SwiftShader).

---

## 1. Principais Gargalos de Velocidade na Geração Anterior

1. **Software WebGL (SwiftShader) sem GPU dedicada:**
   - Em containers headless, o Chrome usa renderização WebGL em CPU (`--use-angle=swiftshader`).
   - Cada `ReadPixels` + captura de frame (`1080×1920`) custava ~700–1000 ms por frame quando havia excesso de overdraw, sombras pesadas ou uploads de textura grandes.
2. **Mapas de sombra `2048×2048` em cenários amplos:**
   - Shadow maps de `2048×2048` aumentavam em 4× o custo de rasterização de profundidade por frame.
3. **Upload de Canvas 2D `1024×1280` por personagem a cada frame:**
   - `tex.needsUpdate = true` em texturas `1024×1280` enviava 4× mais pixels para o contexto WebGL do que o necessário.
4. **Cenas e objetos fora de câmera ainda ativos:**
   - Manter múltiplos mundos ou objetos repetidos sem `InstancedMesh` multiplicava os draw calls.
5. **Timeouts em comandos longos + Lock de renderização (`render.lock`):**
   - Tentar renderizar 30s (900 frames) de uma só vez excedia o timeout de 120–300s do shell.
   - Além disso, o HyperFrames usa um lock global por usuário (`/root/.cache/hyperframes/locks/render.lock`): se um processo anterior ficar preso ou em paralelo, o próximo comando fica aguardando o lock antes mesmo de começar a renderizar.

---

## 2. Soluções Implementadas para Renderização 3×–5× Mais Rápida

### A. Pipeline de Chunking Resumível (`render_pipeline.mjs`)
- **Divisão em chunks curtos (`CHUNK_SECONDS=3.0`):** cada chunk de 3 segundos (90 frames) renderiza em ~85–108s, ficando confortavelmente abaixo do timeout do shell.
- **Validação automática com `ffprobe`:** antes de renderizar qualquer chunk, o script verifica se `out/chunks/chunk_XXX.mp4` já existe, tem resolução `1080×1920` e duração válida. Se sim, pula (`[skip]`) sem perder trabalho anterior.
- **Concatenação lossless + Mux com FFmpeg:**
  - `ffmpeg -f concat -safe 0 -i list.txt -c copy raw_render.mp4` (instantâneo, sem re-encodar vídeo).
  - `ffmpeg -i raw_render.mp4 -i voiceover.mp3 -c:v copy -c:a aac -b:a 192k -movflags +faststart -shortest final_why_story_short.mp4`.

### B. Otimizações Arquiteturais no Three.js
1. **Single-Pass Rendering (Sem `EffectComposer`):**
   - Evitar `EffectComposer`, `BokehPass` e `UnrealBloomPass` em SwiftShader (que tornam o render 5×–10× mais lento).
   - Obter visual cinematográfico em **1 único pass** usando `THREE.FogExp2`, `MeshToonMaterial` com `DataTexture` de gradiente toon, cones de luz aditivos (`AdditiveBlending`) e outlines invertidos apenas em objetos principais.
2. **Active-Set Culling (1 mundo/grupo visível por vez):**
   - Apenas a cena (`cityAerial`, `town`, `house`, `lake`) do shot atual é renderizada em `renderFrame(t)`. Mundos inativos consomem **0 draw calls**.
3. **Shadow Maps `1024×1024` com Frustum Ajustado:**
   - Redução de `2048×2048` para `1024×1024` em todos os mundos (`town`, `house`, `lake`), com frustum justo ao palco ativo (`±7m` a `±15m`), tornando as sombras **4× mais rápidas** e mais nítidas.
   - Personagens usam discos rápidos de sombra de contato no chão em vez de `castShadow = true`.
4. **`THREE.InstancedMesh` para Objetos Repetidos:**
   - Na tomada aérea da cidade (`cityAerial`), prédios, telhados, janelas iluminadas e postes usam `InstancedMesh`, mantendo a cena inteira com pouquíssimos draw calls.
5. **Canvas de Personagem `512×640` com Escala Lógica `0.5`:**
   - `CANVAS_W = 512`, `CANVAS_H = 640`, usando `ctx.scale(0.5, 0.5)` para desenhar no espaço lógico `1024×1280`.
   - Mantém nitidez total em `1080×1920` enviando **4× menos pixels** para o WebGL por frame.
   - Apenas personagens presentes no shot atual são redesenhados (`tex.needsUpdate = true`).
6. **Pré-alocação de Vetores (`_camPos`, `_lookAt`):**
   - Evita garbage collection frame a frame dentro de `renderFrame(t)`.

---

## 3. Correções de Bugs Visuais e de Cinemática (Anatomia & Grounding)

1. **Pés sempre no chão (Zero-Float Grounding):**
   - Geometria com pivô na base: `geo.translate(0, CHAR_HEIGHT_M / 2, 0)`, garantindo que `y = 0` do mesh seja exatamente a sola dos pés (`mesh.position.set(x, surfaceY, z)`).
   - Billboard cilíndrico apenas no eixo Y (`rotation.set(0, Math.atan2(dx, dz), 0)`), **nunca** `lookAt(camera.position)` (que inclina o plano e faz os pés flutuarem ou entrarem no chão).
   - **Bug corrigido:** `CANVAS_W/H` estava em `1024×1280` enquanto `ctx.scale(0.5, 0.5)` encolhia o desenho para o quadrante superior (`0..512 × 0..640`), fazendo os personagens parecerem pela metade e flutuando ~0.9m acima da mesa. Alinhar `CANVAS_W = 512`, `CANVAS_H = 640` resolveu imediatamente.
2. **Pernas e Joelhos Corretos (Sem dobrar ao contrário / sem cruzar em X):**
   - Na cinemática inversa 2D (`solve2Bone`), com `+Y` para baixo, o joelho deve dobrar para **frente** na direção do rosto (`kneeBend = -dir` ao caminhar).
   - Em pose frontal parada (`facing === 'front'`), `kneeBendL = +1` e `kneeBendR = -1` com `hipY` quase estendido (`footBaseY - 291`), evitando que os joelhos cruzem em "X".
3. **Braços e Cotovelos Naturais (Sem braços invertidos):**
   - Cotovelos humanos dobram para **trás** (`elbowBend = dir`) ao caminhar/gesticular, e para fora apenas em `akimbo` e `cry`.
   - Em ações direcionais (`gesture`, `holdHand`), o braço frontal é escolhido dinamicamente conforme `dir` (`dir > 0` usa o braço direito, `dir < 0` usa o braço esquerdo), evitando que o braço de trás atravesse o peito.
   - Alvos das mãos relaxados (`shY + 206` em vez de `160`), evitando dobra aguda de 70° no cotovelo.
4. **QA Visual Obrigatório Antes do Render Completo:**
   - Sempre gerar 4–6 frames PNG (`out/qa/`) nos momentos críticos (tomada aérea, caminhada, escada, sala, close) antes de rodar os chunks completos. Essa checagem leva segundos e evita renderizar 30s com bugs visuais.
