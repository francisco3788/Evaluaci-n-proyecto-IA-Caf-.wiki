## Seguridad
| **ID**  | **Requisito No Funcional** | **Descripción** |
|---------|----------------------------|----------------|
| **RNF01** | Protección de Datos Locales | La aplicación no debe almacenar imágenes capturadas de manera permanente sin consentimiento explícito del usuario. |
| **RNF02** | Procesamiento Local Seguro | La inferencia del modelo debe ejecutarse completamente en el dispositivo, evitando transmisión de datos a servidores externos. |
| **RNF03** | Permisos Controlados | La aplicación solo debe solicitar permisos estrictamente necesarios (cámara y almacenamiento temporal). |


## Escalabilidad
| **ID**  | **Requisito No Funcional** | **Descripción** |
|---------|----------------------------|----------------|
| **RNF04** | Escalabilidad del Modelo | La arquitectura del sistema debe permitir reemplazar o actualizar el modelo de IA sin modificar la estructura principal de la aplicación. |
| **RNF05** | Extensibilidad de Clases | La arquitectura debe permitir reemplazar el modelo actual por una versión multiclase sin modificar la interfaz principal. |

## Rendimiento
| **ID**  | **Requisito No Funcional** | **Descripción** |
|---------|----------------------------|----------------|
| **RNF06** | Tiempo de Respuesta | El tiempo desde la captura hasta la visualización del resultado no debe exceder 2 segundos en un dispositivo Android de gama media. |
| **RNF07** | Tamaño del Modelo | El modelo integrado no debe superar los 15 MB tras la cuantización. |
| **RNF08** | Uso de Recursos | Durante la inferencia, el uso de CPU no debe provocar bloqueos, sobrecalentamiento perceptible ni cierre inesperado de la aplicación. |


## Disponibilidad
| **ID**  | **Requisito No Funcional** | **Descripción** |
|---------|----------------------------|----------------|
| **RNF09** | Operación Offline | El sistema debe funcionar completamente sin conexión a internet. |
| **RNF10** | Estabilidad | La aplicación no debe cerrarse inesperadamente durante el flujo normal de captura e inferencia. |


## Usabilidad
| **ID**  | **Requisito No Funcional** | **Descripción** |
|---------|----------------------------|----------------|
| **RNF11** | Claridad del Resultado | El resultado debe mostrarse con alto contraste y tamaño de fuente adecuado para lectura en exteriores. |
| **RNF12** | Flujo Simplificado | El proceso captura → análisis → resultado no debe requerir más de dos interacciones principales. |

## Compatibilidad
| **ID**  | **Requisito No Funcional** | **Descripción** |
|---------|----------------------------|----------------|
| **RNF13** | Compatibilidad Android | La aplicación debe ejecutarse correctamente en dispositivos con Android 9 o superior. |
| **RNF14** | Tamaño de Aplicación | El tamaño total del APK no debe superar 40 MB. |


## Mantenimiento
| **ID**  | **Requisito No Funcional** | **Descripción** |
|---------|----------------------------|----------------|
| **RNF15** | Modularidad | El modelo de IA debe estar desacoplado de la lógica de interfaz para permitir actualizaciones futuras. |
| **RNF16** | Documentación Técnica | El sistema debe contar con documentación técnica que describa arquitectura, modelo y flujo de datos para facilitar mantenimiento posterior. |




