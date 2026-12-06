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
