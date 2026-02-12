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
| ID:ESC03 | Usabilidad | Versión | 1.0 |
|----------|-----------|---------|-----|
| Fuente | Estímulo | Artefacto | Ambiente |
| Usuario con baja experiencia tecnológica | Abre la aplicación y realiza su primer análisis | Interfaz principal y flujo de captura | Condiciones normales de campo (luz exterior) |


**Respuesta** | **Medida de la Respuesta**
-- | --
El usuario comprende el propósito y completa el análisis sin asistencia. | El usuario finaliza un análisis en menos de 30 segundos sin ayuda externa.
| ID:ESC04 | Disponibilidad | Versión | 1.0 |
|----------|---------------|---------|-----|
| Fuente | Estímulo | Artefacto | Ambiente |
| Usuario en zona rural | Activa modo avión y ejecuta un análisis | Aplicación móvil | Sin conectividad |


**Respuesta** | **Medida de la Respuesta**
-- | --
El sistema procesa la imagen correctamente. | El análisis se completa sin errores relacionados con red.
| ID:ESC05 | Rendimiento | Versión | 1.0 |
|----------|------------|---------|-----|
| Fuente | Estímulo | Artefacto | Ambiente |
| Usuario | Captura una imagen para análisis | Modelo de inferencia local | Dispositivo Android gama media |


**Respuesta** | **Medida de la Respuesta**
-- | --
El sistema procesa y muestra el resultado. | Tiempo total ≤ 2 segundos.
| ID:ESC06 | Escalabilidad | Versión | 1.0 |
|----------|---------------|---------|-----|
| Fuente | Estímulo | Artefacto | Ambiente |
| Equipo de desarrollo | Se desea incorporar nuevas clases (otras enfermedades) | Arquitectura del modelo y clasificación | Evolución futura del sistema |


**Respuesta** | **Medida de la Respuesta**
-- | --
El sistema permite integrar un modelo multiclase. | La actualización requiere modificar únicamente el modelo y etiquetas.
| ID:ESC07 | Seguridad | Versión | 1.0 |
|----------|-----------|---------|-----|
| Fuente | Estímulo | Artefacto | Ambiente |
| Usuario | Captura una imagen | Módulo de almacenamiento temporal | Operación normal |


**Respuesta** | **Medida de la Respuesta**
-- | --
La imagen no se almacena permanentemente ni se transmite. | No se detecta almacenamiento persistente ni tráfico saliente.
| ID:ESC08 | Calidad Algorítmica | Versión | 1.0 |
|----------|--------------------|---------|-----|
| Fuente | Estímulo | Artefacto | Ambiente |
| Dataset de prueba independiente | Evaluación del modelo entrenado | Modelo de clasificación binaria | Fase de validación técnica |


**Respuesta** | **Medida de la Respuesta**
-- | --
El modelo clasifica correctamente las imágenes. | F1-score ≥ 0.80 y Recall ≥ 0.80 en conjunto de prueba.
| ID:ESC09 | Robustez | Versión | 1.0 |
|----------|----------|---------|-----|
| Fuente | Estímulo | Artefacto | Ambiente |
| Usuario | Captura imagen borrosa o mal encuadrada | Módulo de preprocesamiento | Operación normal |


**Respuesta** | **Medida de la Respuesta**
-- | --
El sistema muestra un mensaje sin cerrarse. | La aplicación permanece estable y permite reintentar.