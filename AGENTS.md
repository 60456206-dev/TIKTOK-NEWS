# Reglas del Agente · TikTok Radar (Servidor AWS y Desarrollo)

Antes de trabajar en este repositorio, lee `ESTADO_PROYECTO.md` y `SUPERVISOR_SERVIDOR_AWS.md` para retomar el contexto completo del sistema autónomo.

## 1. Propósito del Repositorio (`TIKTOK-NEWS`)

Este repositorio es el motor autónomo de producción del **Noticiero 3D de Alto Impacto** optimizado para monetización en TikTok (**> 60 segundos**, referencia **61 a 65 segundos** para temas sencillos y duración flexible para explicaciones complejas).

Consta de 3 módulos principales en `tools/`:
1. `pipeline_autonomo.py` (apoyado en `news_radar.py`): Rastrea **Xataka**, **BBC Mundo** y **El País**, redacta el guión de 61–65 s, genera los 13 prompts en estilo **Animación 3D Estilizada** (`prompt` + `fallback_prompt`) y sintetiza la locución con `edge-tts` (`es-MX-JorgeNeural`).
2. `flow_generator.py`: Inyector autónomo con Playwright sobre el perfil autenticado `~/flow-profile`. Posee auto-curación de bloqueos de Chrome (`SingletonLock`), cierre de popups (`Escape` x3), auto-aprobación del agente de Flow, reintento con `fallback_prompt` ante bloqueos de política y checkpointing plano a plano (`SH01.mp4`..`SH13.mp4`).
3. `ensamblador_final.py`: Editor algorítmico NLE sobre FFmpeg Filtergraph + ASS Vector Engine. Aplica movimiento de cámara 24 fps, transiciones broadcast (`xfade`), subtítulos Kinetic palabra por palabra con resaltado cromático y masterización de audio multicapa a **`-14.8 LUFS`**.
4. `ejecutar_todo.py`: Orquestador maestro de 1 solo comando.

## 2. Reglas de Supervisión en el Servidor AWS

- **No pedir micro-confirmaciones:** Ejecutar el diagnóstico, reparar cualquier bloqueo y entregar el resultado verificado (`PROTOCOLO_APROBACION_RAPIDA.md`).
- **Verificación de Vídeo Final:** Todo máster (`NOTICIERO_FINAL_62S.mp4`) debe verificarse con `ffprobe` / `ffmpeg` confirmando:
  - Duración `> 60.0 s`. Para los episodios educativos, superar 65 s es válido cuando lo requiere la explicación.
  - Resolución `1080x1920` a `24 fps`.
  - Sonoridad integrada en torno a `-14.8 LUFS`.
- **Cuidado de la Sesión `~/flow-profile`:** Nunca borrar las cookies de `~/flow-profile`. Solo limpiar archivos `SingletonLock`, `SingletonCookie` y `SingletonSocket` cuando no haya instancias activas de Chrome.

## Envíos por WhatsApp

Enviar automáticamente al WhatsApp del usuario solo la versión final completa de cada vídeo y cada versión final completa corregida, una vez revisadas. La autorización ya está dada. Comprobar los acuses y evitar duplicados. El envío no implica aceptación editorial ni publicación en TikTok.

Mantener en el proyecto los planos individuales, fragmentos, pruebas, borradores y montajes intermedios. Enviarlos solo si el usuario los pide expresamente. Registrar el avance por plano de forma interna.

Usar `/send-delivery` para enviar el MP4 original como archivo sin recomprimir, la portada como imagen y los hashtags en el mensaje del vídeo. Conservar los subtítulos, los archivos de texto y los informes en el proyecto. Adjuntarlos únicamente si el usuario los pide expresamente.

## Originalidad de los vídeos de TikTok Radar

En TikTok Radar, el algoritmo revisa el montaje, los fotogramas y la portada. Usar su dictamen para entregar la versión o aplicar los ajustes señalados. La revisión visual manual de estos vídeos y sus imágenes se hace solo a petición expresa del usuario.

Diseñar cada plano desde cero para su frase. Comparar la acción, el encuadre y la estrategia visual con los demás planos del vídeo y con el historial de entregas. Un cambio de ángulo, color o vestuario sobre la misma escena cuenta como repetición. Rediseñar cualquier coincidencia antes de entregar. Al terminar, liberar la memoria de trabajo y retirar los temporales de esa ejecución. Conservar los másteres, sus fuentes y las huellas necesarias para detectar repeticiones futuras.

Cada vídeo lleva un escenario principal distinto, elegido por su relación con el suceso. Presentar el lugar en la apertura y recorrer espacios o detalles que expliquen las frases. Comparar la localización con el historial aunque cambien el experimento y el vestuario.
