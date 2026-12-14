# whisper-render

Servicio de transcripción (faster-whisper) listo para Render, compatible con el cliente node.

## Endpoints

- `GET /` — health + modelo cargado.
- `POST /api/transcribe`:
  - multipart `audio_file=<archivo>` (compatible con `pipeline-transcribe.mjs`), **o**
  - form `url=<video/x>` (flujo con yt-dlp + ffmpeg).
  - Respuesta JSON: `{"text": "..."}`.

## Deploy en Render

El Blueprint (`render.yaml`) usa **runtime Docker** y el `Dockerfile` fija Python 3.12:

1. En Render → New → Blueprint usá `render.yaml` (o New Web Service con
   **Runtime: Docker** apuntando al repo).
2. Primer boot descarga el modelo de HuggingFace (tarda unos minutos).
3. Base URL resultante, p. ej. `https://whisper-webservice.onrender.com`.

### Si el servicio se creó con runtime `Python 3`

Un log con `Using Python version 3.14.3 (default)` y
`Running build command 'pip install -r requirements.txt'` indica que Render está
usando su runtime nativo de Python, **no** el `Dockerfile`. Ese runtime ya incluye
`ffmpeg` (necesario para el endpoint `url=`), pero debe usar esta configuración:

- Build Command: `pip install -r requirements.txt`
- Start Command: `uvicorn main:app --host 0.0.0.0 --port $PORT --workers 1`
- `.python-version` fija Python 3.12 para que coincida con la imagen Docker.
- Las dependencias también están preparadas para Python 3.14: `av==15.1.0` y
  `faster-whisper==1.2.1` publican wheels compatibles, evitando compilar PyAV
  contra bibliotecas de FFmpeg que no existen en el runtime nativo.

Para volver al flujo Docker, en Render → Settings → Source → Edit cambiá el
**Runtime** a `Docker` (o sincronizá el Blueprint). Referencias:
[Python version](https://render.com/docs/python-version),
[native runtimes](https://render.com/docs/native-runtimes),
[Docker](https://render.com/docs/docker).

## Probar

```bash
curl -F "audio_file=@clip.mp3" https://<tu-servicio>.onrender.com/api/transcribe
```

## Pipeline node (cliente)

```powershell
$env:WHISPER_URL="https://<tu-servicio>.onrender.com/api/transcribe"
node pipeline-transcribe.mjs   # resumible: mp3 ya cacheados se re-transcriben solos
```

## Notas / rendimiento (plan Free: 0.1 CPU, 512 MB)

- `base` (default): ~74 MB RAM int8, ~1–3 min por clip de 1–2 min. Es lo más seguro para el plan Free.
- Si querés más precisión: cambia `WHISPER_MODEL=small` (~486 MB, lento en CPU Free).
- Los cold starts vuelven a descargar el modelo (sin disco persistente en Free).
- El pool de `media/audio/*.mp3` ya extraído por el pipeline local se reutiliza;
  solo se re-suben los que faltan transcribir.
