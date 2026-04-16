# Interoperabilidad de Pagos Inmediatos (Bre-B)
**Cliente:** Scotiabank Colpatria (via NTT DATA)
**Marco Regulatorio:** Circular Reglamentaria Externa DSP-465 - Banco de la República

### Descripción del Proyecto
Lideré el desarrollo backend para la integración del banco en el ecosistema **Bre-B**, el sistema nacional de interoperabilidad para pagos de bajo valor inmediatos en Colombia. El proyecto consistió en habilitar transacciones seguras, en tiempo real y bajo estándares internacionales, permitiendo el flujo entre diferentes Entidades Administradoras (EASPBVI).

### Desafíos Técnicos e Implementación

#### 1. Gestión de Directorios (Federado y Centralizado)
Implementé la lógica para el **Directorio Federado** institucional, permitiendo el registro, consulta, portabilidad y resolución de **Llaves** (ID, Teléfono, Correo e Identificadores Alfanuméricos).
- **Sincronización:** Uso de un `HttpAdapter` basado en **OpenFeign** para la comunicación REST/JSON con el **Directorio Centralizado** del Banco de la República, asegurando la actualización de llaves en tiempo real.
- **Persistencia Dinámica:** Implementación de un `SqlAdapter` con Hibernate para gestionar la estructura de llaves del Directorio Federado, cumpliendo con la estructura mínima exigida por la Circular (Cuadros 1 y 2).

#### 2. Mensajería Financiera Estándar ISO 20022
Adapté la capa de mensajería para soportar el estándar **ISO 20022**, fundamental para la interoperabilidad del sistema:
- **Flujos Transaccionales:** Implementación de mensajes `pacs.008` (Instrucción de crédito), `pacs.002` (Confirmación de pago) y `pacs.028` (Consulta de estado).
- **Mapeo de Datos:** Uso de **MapStruct** para la transformación de objetos de dominio interno hacia la estructura `Supplementary Data` y encabezados `HEAD.001` requeridos por el MOL (Mecanismo Operativo para la Liquidación).

#### 3. Procesamiento Asíncrono y Alta Disponibilidad
Para cumplir con la promesa de valor de **20 segundos por transacción** (SLA 99.5% de éxito):
- **JMS Architecture:** Utilicé **JMS Listeners** para el procesamiento concurrente de mensajes provenientes de la cámara de compensación, desacoplando la validación de riesgos de la liquidación final.
- **Marcas de Tiempo (Timestamps):** Implementación de control estricto de tiempos según el estándar **ISO 8601** (YYYY-MM-DDThh:mm:SS.sss), sincronizados con la Hora Legal de Colombia (INM) para la trazabilidad de los flujos de compensación.

#### 4. Flujos de Excepción y Reversión
Desarrollo de procesos automáticos de **Devolución Voluntaria** y **Reversión por Fraude/Falla Tecnológica** (Anexo 4 de la circular).
- Implementación de lógica para la liberación de llaves tras 5 días en "Pagos entre Personas" y liberación inmediata en "Pagos a Comercios".
- Gestión de estados transaccionales (`ACTC`, `RJCT`) integrados con un `ErrorHandler` centralizado para notificar errores al cliente en tiempo real.

### Stack Tecnológico
- **Java 17 / Spring Boot**
- **Arquitectura Hexagonal (Ports & Adapters)**
- **ISO 20022 & JSON API-REST**
- **JMS (ActiveMQ/IBM MQ)**
- **JUnit 5 / Mockito** (Pruebas unitarias para cobertura de flujos de excepción del Anexo 5).

### Impacto
- Cumplimiento total de las fases de implementación exigidas por el Banco de la República.
- Habilitación de transferencias interbancarias inmediatas procesadas en <20 segundos.
- Implementación de seguridad biométrica (BFF) integrada para la autorización de transacciones Bre-B.
