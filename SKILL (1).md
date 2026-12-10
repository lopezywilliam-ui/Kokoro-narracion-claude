---
name: kokoro-narracion
description: Genera narración en audio (WAV y MP3) en español con Kokoro TTS usando la variante kokoro-onnx, descargando los modelos desde GitHub. Úsala cuando el usuario pida narrar un texto, generar una voz en off, convertir texto a audio con Kokoro o producir audio para videos.
---

# Narración con Kokoro TTS (kokoro-onnx)

Esta skill genera audio en español con Kokoro. Usa `kokoro-onnx`, no el paquete `kokoro`, porque el paquete `kokoro` necesita descargar el modelo desde Hugging Face, y en algunos entornos ese dominio está bloqueado.

## Voces en español

- `em_alex`: masculina, estándar
- `em_santa`: masculina grave, narrativa
- `ef_dora`: femenina, natural

Pasa la voz en el parámetro `voice`. Idioma: `lang="es"`.

## Procedimiento

1. **Dependencias.** Ejecuta:
   ```bash
   pip install -q kokoro-onnx soundfile --break-system-packages
   ```
   Si el disco está lleno y pip falla con `No space left on device`, limpia con `pip cache purge` y borra archivos temporales en `/home/claude`, luego reintenta.

2. **Modelos.** Descarga los dos archivos desde GitHub (no desde Hugging Face). El modelo pesa unos 325 MB, así que usa un timeout amplio:
   ```bash
   curl -sSL -m 200 -o kokoro-v1.0.onnx https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/kokoro-v1.0.onnx
   curl -sSL -m 100 -o voices-v1.0.bin https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/voices-v1.0.bin
   ```
   Antes de generar, confirma que ambos archivos existen y tienen tamaño razonable (el `.onnx` debe ser de unos 325 MB). Si no existen, no sigas.

3. **Generación.** Crea un script de Python:
   ```python
   import numpy as np
   import soundfile as sf
   from kokoro_onnx import Kokoro

   kokoro = Kokoro("kokoro-v1.0.onnx", "voices-v1.0.bin")
   texto = "AQUÍ_EL_TEXTO"
   samples, sr = kokoro.create(texto, voice="em_alex", speed=1.0, lang="es")
   sf.write("/mnt/user-data/outputs/narracion.wav", samples, sr)
   ```
   - `speed` va de `0.85` (pausado) a `1.15` (dinámico). El valor por defecto es `1.0`.
   - Para textos largos, divídelos en párrafos o frases, genera cada parte por separado y únelas con `numpy.concatenate` antes de guardar.

4. **MP3.** Si el usuario lo quiere en MP3:
   ```bash
   ffmpeg -y -loglevel error -i /mnt/user-data/outputs/narracion.wav /mnt/user-data/outputs/narracion.mp3
   ```

5. **Entrega.** Presenta los archivos con `present_files` y resume en una o dos frases qué se generó y con qué voz.

## Problemas frecuentes

- **`huggingface.co` no se resuelve o la descarga falla:** no uses el paquete `kokoro` ni `misaki[es]` (el extra `es` no existe). Usa la descarga desde GitHub del paso 2.
- **Disco lleno:** `df -h` para revisar, luego `pip cache purge`.
- **El `.onnx` o el `.bin` no existen después de `curl`:** revisa la conexión a `github.com`. Si falla, avisa al usuario en lugar de improvisar otra fuente.
- **Audio vacío o muy corto:** revisa que el texto no esté vacío y que el script imprima la duración.

## Qué no hacer

- No inventes una voz que no esté en la lista.
- No des por hecho que el audio está listo si el script falló. Muestra el error y di qué paso falló.
