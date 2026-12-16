# Certificado Público de Trazabilidad Criptográfica (`SHA-256`) — LivLap

Este archivo publica **compromisos criptográficos (`SHA-256`)** correspondientes al desarrollo técnico del proyecto **LivLap** (**Lucas Daniel Orban** y **Marcelo Franco**, 2023–2026). Permite verificar de forma independiente la existencia e integridad de los artefactos archivados en el repositorio privado (`OrbanLucas/livlap`) sin exponer código fuente propietario, modelos binarios ni datos clínicos.

---

## 1. Hashes Raíz del Manifiesto Privado (265 artefactos indexados)

| Artefacto del Dossier Privado | Algoritmo | Hash `SHA-256` |
|---|---|---|
| `docs/provenance/PROVENANCE_MANIFEST.json` | SHA-256 | `b03663623fbf94614a85eb193309ed0dfa3f396f12cb951295e8cf93915b6a39` |
| `docs/provenance/SHA256SUMS.txt` | SHA-256 | `f2306c7ca718cf09b5f9f5324bf05959e6195f0c8cd7428326ec48ce92b10d06` |

---

## 2. Checkpoints Entrenados (Metadatos Internos de Entrenamiento y `SHA-256`)

| Fecha de Entrenamiento (Metadato interno `.pt`) | Módulo / Tarea | Arquitectura / Versión | Métrica mAP50 (Box / Mask) | `SHA-256` Completo |
|---|---|---|---|---|
| `2024-03-14` | Detección Vesícula (CVS / Arteria / Conducto) | YOLOv8n (`detect`, `8.0.196`) | `0.9544` / — | `8fd5b41e31862a05329eb103ca5da8368d1aa978a883b931757fff4f09d941af` |
| `2024-05-29` | Segmentación Vesícula (v1) | YOLOv8s-seg (`segment`, `8.0.196`) | `0.7625` / `0.7559` | `595c42862a2f199190dd3eb8f358362898c7d265e7a64828814a81f898993c31` |
| `2024-09-12` | Segmentación Hernia Inguinal (v1, 19 estructuras) | YOLOv8n-seg (`segment`, `8.2.92`) | `0.5286` / `0.5203` | `d2f3d383bfcc634ba8bc897a6f9294eac3923c00b791fff8a4967d60ac7a99d6` |
| `2025-02-21` | Segmentación Bariátrica (v1) | YOLOv8n-seg (`segment`, `8.3.68`) | `0.9950` / `0.9950` | `f45e23bb07f5f9f4fa1dff60e880f2cf964065976a7ce5943d5c407d7f6624ad` |
| `2025-05-07` | Segmentación Bariátrica (v2) | YOLO11m-seg (`segment`, `8.3.68`) | `0.7406` / `0.7424` | `09cb85e4deed843c48063a3f90e9144ed6b39b15a64fb00069f41659ed12a56f` |
| `2025-05-21` | Segmentación Paredes Inguinales / Hernia TAPP (v2, 5 estructuras) | YOLO11m-seg (`segment`, `8.3.141`) | `0.9745` / `0.9709` | `e54a288908e7d0b0ee231d582e74ba1faf2d21251aae20213e96192f3b1c55b9` |
| `2025-06-18` | Segmentación Vesícula (v2) | YOLO11m-seg (`segment`, `8.3.68`) | `0.9829` / `0.9725` | `d9e5900bd61ce76354544a2539bb8cd798c44f499dcf879b3e73a6476195a8e0` |
| `2025-08-05` | Segmentación Simulador Vía Aérea / Broncoscopía | YOLO11m-seg (`segment`, `8.3.68`) | `0.8297` / `0.7998` | `314606a93729e148cc3c183f8a53434fbdb75d6d630230f73c0756866109c6a3` |

---

*Sellado públicamente mediante commit firmado por servidor GitHub en `OrbanLucas/livlap-overview`.*
