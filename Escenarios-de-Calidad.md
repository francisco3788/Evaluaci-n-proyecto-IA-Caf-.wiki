| ID:ESC01 | Compatibilidad | Versión | 1.0 |
|----------|---------------|---------|-----|
| Fuente | Estímulo | Artefacto | Ambiente |
| Usuario con dispositivo Android | Instala y ejecuta la aplicación en Android 9 o superior | APK de la aplicación | Diferentes dispositivos Android de gama media |

**Respuesta** | **Medida de la Respuesta**
-- | --
La aplicación inicia correctamente y permite realizar el flujo completo. | El flujo captura → análisis → resultado se ejecuta sin errores en Android 9+.
---
| ID:ESC02 | Mantenimiento | Versión | 1.0 |
|----------|--------------|---------|-----|
| Fuente | Estímulo | Artefacto | Ambiente |
| Desarrollador | Se requiere actualizar el modelo por una nueva versión entrenada | Módulo de inferencia TFLite | Proceso de actualización |

**Respuesta** | **Medida de la Respuesta**
-- | --
El modelo puede reemplazarse sin modificar la lógica de interfaz. | La actualización se realiza sustituyendo únicamente el archivo .tflite y etiquetas asociadas.
---
| ID:ESC03 | Usabilidad | Versión | 1.0 |
|----------|-----------|---------|-----|
| Fuente | Estímulo | Artefacto | Ambiente |
| Usuario con baja experiencia tecnológica | Abre la aplicación y realiza su primer análisis | Interfaz principal y flujo de captura | Condiciones normales de campo (luz exterior) |

**Respuesta** | **Medida de la Respuesta**
-- | --
El usuario comprende el propósito y completa el análisis sin asistencia. | El usuario finaliza un análisis en menos de 30 segundos sin ayuda externa.
---
