# Actas

Graba una reunión con un cliente, transcríbela en tu propio ordenador y saca el acta en minutos.

Pensada para despachos y asesorías: la grabación y la transcripción no salen del equipo. Solo si pides el acta a Claude se envía el texto transcrito a la API de Anthropic, con tu propia clave.

## Qué hace

1. **Graba** desde el micrófono o **importa** un audio (MP3, M4A, WAV, OGG o WEBM).
2. **Transcribe en el navegador** con Whisper (Transformers.js en un *worker*). Tres modelos a elegir:
   - Rápido: Whisper base (~80 MB)
   - Recomendado: Whisper small (~250 MB)
   - Máxima calidad: Whisper large v3 turbo (~1 GB, necesita tarjeta gráfica)
3. **Ordena quién habla**: Claude atribuye cada intervención (Asesor, Cliente u otra persona) sin resumir ni quitar nada.
4. **Redacta el acta**: resumen, plazos, tareas con responsable y fecha, y dudas pendientes de confirmar. No inventa datos: lo que no consta lo marca como pendiente.
5. **Responde preguntas** sobre la reunión («¿qué fecha dijo para el despido?»). Si la respuesta no está en la reunión, lo dice.
6. **Exporta** a Markdown, Word, PDF (imprimir), correo o el audio original.

## Privacidad

| Qué | Dónde se queda |
|---|---|
| Audio y reuniones | IndexedDB del navegador, en tu equipo |
| Transcripción | Se hace en local con Whisper; el modelo se descarga una vez |
| Ajustes y clave de API | `localStorage` del navegador |
| Acta, interlocutores y preguntas | Se envía la transcripción a la API de Anthropic **solo** al pulsar esas opciones |

Sin clave de API la aplicación sigue sirviendo para grabar y transcribir.

## Cómo usarla

Necesitas [Node.js](https://nodejs.org/) 20 o superior.

```bash
node serve.mjs
```

y abre <http://localhost:4410>. En Windows basta con hacer doble clic en `Abrir Actas.cmd`.

> El micrófono y la transcripción solo funcionan desde `http://localhost` (o HTTPS), no abriendo `index.html` como archivo.

Después, en **Ajustes**, elige el modelo de Whisper y, si quieres usar Claude, pega tu clave de Anthropic y elige el modelo (Opus, Sonnet o Haiku).

## Cómo está hecha

HTML, CSS y JavaScript sin *frameworks* ni paso de compilación. Es una PWA que se puede instalar y abre sin conexión: grabar funciona *offline*, transcribir necesita el modelo ya descargado y el acta necesita internet.

```
index.html            interfaz
js/app.js             vistas y navegación
js/recorder.js        grabación
js/transcribe.js      preparación del audio (16 kHz, mono)
js/whisper-worker.js  Whisper en un worker
js/ai.js              llamadas a Claude (streaming y salida estructurada)
js/export.js          Markdown, Word, PDF y correo
js/store.js           IndexedDB y ajustes
serve.mjs             servidor local mínimo
sw.js                 caché para uso sin conexión
```

---

Hecha por [Pablo Alarcón Agulló](https://github.com/pabloalarconagullo), Graduado Social. Más herramientas laborales en [graduadosocialred.es](https://graduadosocialred.es).
