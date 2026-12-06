# Video Chapters Blackbox — `video.mp4` → chapters YouTube

**Fecha:** 2026-12-06 · **Origen:** sesión opencode + investigación 10+ fuentes web
**Objetivo:** caja negra local: recibe cualquier video local (con/sin voz, animación, gameplay, tutorial) y devuelve `.txt` formato YouTube chapters, con saltos >15s y relevantes (no la misma acción repetida).
**GPU actual:** GTX 1060 6GB · RAM 31GB → usar Qwen2.5-VL **3B** en LM Studio (7B no cabe).

## 1. Contrato caja negra

```
Entrada: /ruta/video.mp4 (cualquier duración, con/sin audio)
Salida: chapters.txt
00:00 Intro / título real
00:42 Título sección (3-7 palabras, keywords, <=45 chars)
...
Reglas YouTube: primero 00:00, >=3 chapters, orden ascendente, gap >=10s, MM:SS o HH:MM:SS.
Densidad: 10min → 4-5, 60min → 8-15, nunca 1/min.
```

## 2. Pipeline completo (6 fases)

```
0. PROBE (determinista, <0.5s)
   ffprobe: duración, fps, ¿pista audio? volumedetect > -50dB?
   SI audio → faster-whisper muestra 30s → ¿palabras/min > 20?
     SI → SPEECH-DOMINANT / NO → VISUAL+AUDIO

1. SEGMENTACIÓN paralela (determinista, 4 workers concurrentes)
   +--> scenedetect detect-content t=27 (base HSV Hue/Sat/Lum)
   +--> histograma Y / hash perceptual (robusto luz/compresión)
   +--> blackdetect + threshold (fundidos a negro)
   +--> silencedetect / Silero VAD gap>0.8s (fronteras naturales)
   Rama por tipo:
     acción/animación/movimiento → detect-adaptive t=3.0, min-content-val 15
     resto → detect-content t=27 + blackdetect
   Merge: visual + silencio coinciden ±0.5s = confianza alta.
   Comandos:
   scenedetect -i video.mp4 -s stats.csv detect-content --threshold 27 --min-scene-len 15s list-scenes
   scenedetect -i video.mp4 detect-adaptive --threshold 3.0 --min-content-val 15 list-scenes
   ffmpeg -i video.mp4 -vf "select='gt(scene,0.35)'" -vsync vfr scene_%04d.jpg
   ffmpeg -i video.mp4 -vf "scdet=t=10,metadata=print" -f null - 2> scenes.log

2. FILTRADO determinista
   - min_scene_len 15s (garantiza saltos >15s), fusiona <10s con vecina
   - descarta clusters densos <2s (flashes, whip-pans, disolves)
   - si >10 escenas → top-8 por score scdet + siempre 00:00
   - mueve boundary al silencio más cercano ±2s (no cortar palabra)

3. FUSIÓN SEMÁNTICA (AI)
   - CLIP embeddings shots vecinos, sim >0.85 → fusiona (plano/contraplano = 1 escena)
   - mismo speaker/lugar/tópico transcript → fusiona
   - completitud narrativa: no cortar pregunta→respuesta, claim→gráfico, operación multi-paso
   - job viewer: ¿alguien saltaría directo aquí? si no, pertenece al anterior

4. CAPTION paralelo (AI, solo 5-8 frames)
   - frame al 40% de cada escena a 640p (evita fundido borde)
   - ffmpeg -ss HH:MM:SS -i video.mp4 -vframes 1 -vf scale=640:-1 frame.jpg
   - 8 captions independientes en paralelo (API) / secuencial en 3B local
   - faster-whisper base/small corre en paralelo (CPU) con Qwen (GPU)
   - Qwen2.5-VL 3B Q4_K_M + mmproj-f16 en LM Studio (http://localhost:1234/v1)

5. TITULADO LLM
   - input: captions + transcript + timestamps → output solo chapters
   - estilo tabla de contenido, keywords SEO, no headlines ("Precios y planes" no "La buena parte")

6. FORMATEO determinista + validación densidad
```

## 3. Qué es determinista vs AI

Determinista (Rust/Go/C++/ffmpeg/OpenCV, CPU, <5s):
histograma/HSV/hash/scdet/blackdetect/silence/RMS, min 15s, merge, top-8, validación YouTube, extracción frames.

AI (solo donde aporta):
CLIP sim, topic change, audio events (PANNs/YAMNet), Whisper, VLM caption (Qwen2.5-VL 3B), LLM títulos.

Híbrido: determinista propone 20-30 cortes → AI fusiona a 5-8.

## 4. Heurísticas editores (resumen)

shot ≠ escena ≠ chapter. Chapter solo si cambia propósito viewer (otro verbo/sustantivo).
Visual: HSV >27, adaptativo para movimiento, histograma Y vs luz, hash vs compresión, blackdetect fades.
Audio confirma, no decide: silencio/VAD, cambio música/energía, speech→nonspeech.
Semántica: CLIP >0.85, continuidad, completitud, job viewer, títulos 3-7 palabras.

## 5. Estado GPU y modelos

GTX 1060 6GB: 7B Q4 (~8-10GB con mmproj) NO cabe → 3B Q4 (~5-6GB) SÍ.
LM Studio: buscar qwen2.5-vl, bajar modelo + mmproj-model-f16.gguf, icono ojo amarillo = visión activa, mínimo v0.3.10+, contexto 2048-4096, resize <1024px.
Alternativa barata: Gemini Flash ~100 tokens/seg (~$0.006/min).

## 6. Investigación (fuentes)

VidChapters-7M 49% speech+visual, 26% speech-only, 14% estructura, 3% visual-only, 3% audio-only.
Chapter-Llama CVPR25: texto+Whisper+captions+LLama-3.1-8B, speech-based frame selection 10 frames, 45.3 F1.
ARC-Chapter Tencent Qwen2.5-VL, modality dropout, output Simple Chapters.
Tools: mcp-video-analyzer, BrightWayAI, VideoHighlighter, byjlw/video-analyzer, Mixpeek, Opus, OpenCorpo Video API (€0.05/min, 20min/análisis), FastPix, Mux Robots, Bumpups, Musely, Audo, ScreenApp.
Caja negra lista: `python inference.py video.mp4` (Chapter-Llama), ARC-Chapter API (no_vid/no_asr flags).
