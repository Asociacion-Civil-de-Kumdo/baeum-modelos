# Modelos de Geulssi

Modelos que la app **Geulssi** (글씨, para aprender coreano) descarga para funcionar sin conexión.

## fonemas_int8.onnx — evaluación de pronunciación coreana

Reconoce fonemas coreanos (set MFA) a partir de audio de 16 kHz. La app lo usa para marcar
qué sonido se pronunció mal (puntaje GOP por sonido).

| | |
|---|---|
| Archivo | `fonemas_int8.onnx` (en [Releases](../../releases)) |
| Tamaño | 317378381 bytes |
| SHA-256 | `7415e731b3564542e5f3d46815394ddc7a5e7248d71e5bca523a1f81fbf3c51f` |
| Entrada | `audio`: float32 [1, n], 16 kHz mono, normalizado (media 0, varianza 1) |
| Salida | `logits`: [1, t, 45] |

**Origen:** es el modelo
[slplab/wav2vec2-xls-r-300m_phone-mfa_korean](https://huggingface.co/slplab/wav2vec2-xls-r-300m_phone-mfa_korean)
(SNU Spoken Language Processing Lab, licencia Apache 2.0), basado en
[facebook/wav2vec2-xls-r-300m](https://huggingface.co/facebook/wav2vec2-xls-r-300m) (Apache 2.0).

**Cambios respecto del original:** exportado a ONNX (opset 17) y cuantizado a int8
(cuantización dinámica de ONNX Runtime). Los pesos no se reentrenaron.

Licencia: Apache 2.0 (ver `LICENSE`). Publicado por la Asociación Civil de Kumdo.
