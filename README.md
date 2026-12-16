# LivLap — Asistente de Video Laparoscópico con Inteligencia Artificial

> **Repositorio público de presentación y documentación técnica.**  
> El código fuente, los pesos entrenados y los datasets internos se mantienen en un repositorio privado (`OrbanLucas/livlap`).

**Autores / Desarrollo Técnico:** **Lucas Daniel Orban** (`OrbanLucas`) y **Marcelo Franco**  
**Período de desarrollo:** 2023 – 2026

---

<p align="center">
  <img src="assets/LivLap_prototype.jpg" alt="LivLap Hardware Prototype — NVIDIA Jetson AGX Orin" width="320" />
  &nbsp;&nbsp;&nbsp;
  <img src="assets/LivLap_Blueprint_1.jpg" alt="LivLap Hardware Blueprint" width="320" />
</p>

---

## Descripción General

**LivLap** es un sistema de asistencia visual en tiempo real para cirugía laparoscópica y endoscópica impulsado por visión por computadora e inteligencia artificial embebida. Diseñado para ejecutarse directamente en el borde (**NVIDIA Jetson AGX Orin** y estaciones Windows con GPU NVIDIA CUDA), proporciona detección y segmentación de estructuras anatómicas e instrumental quirúrgico con baja latencia y una interfaz táctil optimizada para pantallas compactas (`1024x600` / `1224x600`).

---

## Capacidades Técnicas

- **Inferencia en Tiempo Real en Edge AI:** Modelos de detección y segmentación de instancias (**YOLOv8 / YOLO11**) con exportación automatizada y benchmarking en **NVIDIA TensorRT (FP32 / FP16 / INT8)** sobre **Jetson AGX Orin**.
- **Arquitectura Desacoplada:** Interfaz táctil declarativa en **PySide6 / QML** desacoplada de un motor de video multihilo (`QThread` + OpenCV `V4L2` / `DSHOW`) para mantener fluidez de interfaz bajo carga continua.
- **Grabación Asincrónica sin Bloqueos:** Escritura en disco en hilo dedicado con cola acotada para preservar FPS en pantalla.
- **Control Visual Dinámico:** Personalización de colores por estructura anatómica en vivo con contraste automático de etiquetas.
- **Pipeline de Benchmarking de Estrés:** Medición automatizada de FPS sostenidos, latencia (`p50 / p95 / p99`), deriva térmica, cuello de botella GPU vs OpenCV y eficiencia energética (`FPS/W` vía `tegrastats`).

---

## Módulos y Líneas de Desarrollo (2023–2026)

| Año | Hito Técnico |
|---|---|
| **2023** | Primeros prototipos de análisis de video quirúrgico con visión por computadora en Python. |
| **2024** | Modelos de detección y segmentación para colecistectomía laparoscópica (arteria cística, conducto cístico, visión crítica de seguridad) y primer modelo de segmentación de anatomía de hernia inguinal (septiembre 2024). |
| **2025** | Modelos avanzados con arquitectura **YOLO11m-seg** para paredes inguinales / hernia TAPP (ligamento de Cooper, vasos epigástricos, conducto deferente, cordón, ligamento redondo), cirugía bariátrica, vesícula y simulador de vía aérea; aplicación de escritorio completa en PySide6/QML y prototipo físico en Jetson. |
| **2026** | Optimización táctil para NVIDIA Jetson AGX Orin, empaquetado de producción, pipeline automatizado de benchmark TensorRT FP16/INT8 y hoja de ruta de migración a modelos/datasets abiertos (`DSAD` CC BY 4.0, `MONAI` Apache 2.0). |

---

## Arquitectura Simplificada

```text
Cámara Laparoscópica (V4L2 / DSHOW) / Video
                 │
                 ▼
   VideoWorker (Hilo Dedicado Python)
   ├── Inferencia GPU (PyTorch FP16 / TensorRT FP16-INT8)
   ├── Renderizado de Máscaras y Etiquetas (OpenCV)
   └── Cola Asincrónica ──▶ Grabador MP4 en Segundo Plano
                 │
                 ▼
   LiveImageProvider (QQuickImageProvider)
                 │
                 ▼
   Interfaz Táctil PySide6 / QML (1024x600 / 1224x600)
```

---

## Registro Público de Existencia y Trazabilidad Criptográfica

Los hashes `SHA-256` públicos de los checkpoints entrenados y del manifiesto privado de trazabilidad técnica (2023–2026) están asentados en [PROVENANCE_PUBLIC_PROOF.md](PROVENANCE_PUBLIC_PROOF.md) sin exponer código fuente, datos clínicos ni archivos propietarios.

---

## Licencia y Contacto

Copyright © 2023–2026 **Lucas Daniel Orban** y **Marcelo Franco**. Todos los derechos reservados. Ver [LICENSE](LICENSE).  
Para consultas técnicas, colaboraciones o acceso al repositorio privado, contactar vía GitHub ([@OrbanLucas](https://github.com/OrbanLucas)).
