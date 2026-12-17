# `core_libs::tracker`
Biblioteca C++ para tracking de objetos mediante OpenCV. Incluye los backends
CSRT, KCF y MOSSE, una fuente de frames basada en 
## Recorrido exacto de los frames
### Elección de fuente
En `test_tracker.cpp`, el argumento `camera` abre `/dev/video1` a 1280×720 y 50 fps; cualquier otro argumento se trata como ruta de archivo. Si no se pasa argumento, usa `F-22RaptorDemo2023_1080p.mp4` —relativa al directorio desde el que se ejecuta—. La selección está en `test_tracker.cpp`.
### Captura
Las factorías de `gstreamer_frame_source.cpp` construyen una fuente `IFrameSource` que encapsula `cv::VideoCapture` con el backend GStreamer (`CAP_GSTREAMER`). El archivo usa `filesrc → decodebin → nvvidconv → videoconvert → BGR → appsink`; la cámara, `v4l2src → YUY2 → videoconvert → BGR → appsink`. Ambas pipelines limitan la cola con `max-buffers=1 drop=true`, por lo que pueden descartar frames atrasados.
### Entrega al tracker
`test_tracker.cpp` lee cada frame en un `cv::Mat`, omite los vacíos y lo pasa a `engine.processFrame(frame)`. El motor, en `tracking_engine.cpp`, procesa ese frame; no abre archivos ni cámaras por sí mismo.

En resumen: `test_tracker` elige y lee la fuente; `/core_libs/tracker` recibe los frames ya capturados.
