# Kokoro-narracion-claude
🎙️ Skill para Claude que permite generar audios y narraciones en español (WAV y MP3) usando Kokoro ONNX, esquivando el bloqueo de Hugging Face.
# kokoro-narracion

Skill para Claude que genera narraciones en audio en español (WAV y MP3) con
[Kokoro TTS](https://github.com/hexgrad/kokoro), usando la variante
[kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx).

## ¿Qué problema resuelve?

El paquete oficial `kokoro` descarga su modelo desde Hugging Face. En entornos
donde ese dominio está bloqueado, la instalación y la generación fallan. Esta skill
usa `kokoro-onnx` y descarga los modelos desde GitHub Releases, que suele estar
permitido, para generar audio sin depender de Hugging Face.

## Cómo funciona

1. Instala `kokoro-onnx` y `soundfile` con pip.
2. Descarga dos archivos desde GitHub: el modelo (`kokoro-v1.0.onnx`, unos 325 MB)
   y las voces (`voices-v1.0.bin`).
3. Genera el audio con una de las voces en español y lo guarda como WAV.
4. Si se pide, lo convierte a MP3 con `ffmpeg`.
5. Entrega los archivos al usuario.

### Voces disponibles

| Voz        | Descripción                     |
|------------|----------------------------------|
| `em_alex`  | Masculina, estándar              |
| `em_santa` | Masculina grave, narrativa       |
| `ef_dora`  | Femenina, natural                |

## Instalación en Claude

1. Descarga `kokoro-narracion.zip`.
2. Ve a **Settings > Capabilities > Skills** (confirma esta ruta en tu versión de la app).
3. Sube el archivo `.zip` y activa la skill.
4. Asegúrate de que el acceso a internet esté activado en el entorno de ejecución (ver siguiente sección).

## Requisitos de red

La skill necesita acceso saliente a estos dominios:

| Dominio                              | Para qué                                                   |
|--------------------------------------|------------------------------------------------------------|
| `github.com`                         | Descarga de los modelos desde GitHub Releases              |
| `release-assets.githubusercontent.com` | Destino de la redirección de los archivos de release     |
| `pypi.org`                           | Instalación de `kokoro-onnx` y `soundfile`                 |
| `files.pythonhosted.org`             | Descarga de los paquetes de PyPI                           |

Estos cuatro dominios son los que se usaron en las pruebas. La redirección de
GitHub a `release-assets.githubusercontent.com` fue confirmada por el comportamiento
real de la descarga.

**No es necesario** `huggingface.co` ni `cdn-lfs.huggingface.co`.

Para activar el acceso, agrega los dominios anteriores en la configuración de red
del entorno de ejecución. Si la sesión ya estaba abierta, inicia una nueva para que
el cambio tome efecto.

## Dependencias

| Dependencia      | Cómo se obtiene                   | Obligatoria |
|------------------|------------------------------------|-------------|
| Python 3         | Entorno de ejecución               | Sí          |
| `kokoro-onnx`    | `pip install kokoro-onnx`          | Sí          |
| `soundfile`      | `pip install soundfile`            | Sí          |
| `numpy`          | Se instala como dependencia        | Sí          |
| `curl`           | Preinstalado en el entorno         | Sí          |
| `ffmpeg`         | Preinstalado en el entorno         | Solo para MP3 |

Si pip falla por falta de espacio (`No space left on device`), limpia con
`pip cache purge` y borra archivos temporales antes de reintentar.

## Ejemplos de prompts

Una vez instalada la skill, puedes pedirle a Claude cosas como:

- "Narra este texto con la voz em_alex: [tu texto]"
- "Genera un audio en MP3 con la voz em_santa para este guion: [guion]"
- "Haz una narración femenina con ef_dora a velocidad lenta (0.9) de este párrafo: [párrafo]"
- "Convierte este texto en un audio para mi video, en WAV y en MP3: [texto]"
- "Genera la voz en off de estas tres frases, una por archivo: [frases]"

## Créditos y licencias

- Kokoro TTS: [hexgrad/kokoro](https://github.com/hexgrad/kokoro)
- kokoro-onnx: [thewh1teagle/kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx)

Revisa las licencias de Kokoro y de los modelos antes de redistribuir o usar
los audios en proyectos comerciales.