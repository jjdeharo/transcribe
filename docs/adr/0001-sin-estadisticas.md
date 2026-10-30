# 1. Transcribe no recoge estadísticas de uso

Fecha: 2026-10-30 · Estado: aceptado

## Contexto

Desde la versión 0.1.0 (abril de 2026), Transcribe avisaba de cada visita a un contador propio en bilateria.org (`track.php`, por JSONP), como mucho una vez por navegador cada 30 minutos. Con el aviso iba la página de procedencia. No usaba cookies ni guardaba la IP; el código estaba en `src/lib/analytics.ts` y la configuración, en tres etiquetas `meta` de `index.html`. Los archivos de audio y vídeo nunca salían del navegador.

La evaluación con la rúbrica VCER de la guía «Vibe coding responsable» puntúa con 0 el punto de datos personales si el recurso lleva analítica, sea propia o ajena. Además, la página de procedencia puede delatar el aula virtual o la plataforma desde la que se abre la herramienta.

## Decisión

En la versión 0.1.8 se retira toda la analítica: el módulo `src/lib/analytics.ts`, su llamada en `src/main.tsx` y las etiquetas `meta` `analytics-endpoint`, `analytics-stats-url` y `analytics-site-id` de `index.html`. El README describe ahora las únicas comunicaciones de la aplicación: la descarga de los modelos Whisper desde Hugging Face y de `ffmpeg.wasm` desde jsDelivr.

## Alternativas descartadas

- **Mantener el contador propio.** Aunque no usaba cookies ni guardaba la IP, seguía enviando la página de procedencia, y la rúbrica VCER puntúa con 0 cualquier analítica.

## Consecuencias

- Ya no hay cifras de uso de Transcribe.
- Los datos del contador en el alojamiento de IONOS (`/app/estadistica/transcribe/`) se archivan y se borran del servidor aparte.
- En los navegadores que ya la usaban queda la clave `analytics:last-visit:transcribe` en `localStorage`, que ya no se lee ni se envía.
