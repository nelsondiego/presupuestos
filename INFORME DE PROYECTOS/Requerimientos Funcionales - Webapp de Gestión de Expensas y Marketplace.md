# Requerimientos Funcionales \- Webapp de Gestión de Expensas y Marketplace

## 1\. Introducción y Visión General

### 1.1. Descripción del Sistema

La plataforma se concibe como una solución integral SaaS (Software as a Service) y Multi-tenant para la gestión eficiente de consorcios y edificios de propiedad horizontal. El sistema unifica la administración financiera y operativa de las expensas con un marketplace de proveedores de servicios, facilitando la interacción entre administradores, propietarios, inquilinos y prestadores de servicios.

**El sistema integra Inteligencia Artificial (Gemini Flash 3\) de manera transversal en todos sus módulos para automatizar tareas, predecir comportamientos y facilitar la toma de decisiones.**

### 1.2. Alcance

El sistema abarca:

- **Administración de Consorcios:** Gestión de unidades, expensas, fondos y comunicaciones con asistencia IA.  
- **Marketplace de Servicios:** Conexión directa con proveedores verificados y recomendados por IA.  
- **Gestión Financiera:** Procesamiento de pagos, conciliación inteligente y facturación automática.

### 1.3. Modelo de Negocio

El modelo se basa en un esquema transaccional:

- **Acceso Gratuito:** El uso de la plataforma es gratuito para los consorcios (administradores y vecinos).  
- **Monetización:** Se cobra una comisión (fee) por cada transacción de pago procesada a través de la plataforma (pago de expensas o pago a proveedores).

---

## 2\. Módulo de Gestión de Edificios (Multi-tenant)

Este módulo es el núcleo administrativo y debe soportar múltiples consorcios de forma aislada y segura.

### 2.1. Administración de Unidades

- Registro de departamentos, cocheras y bauleras.  
- Asignación de porcentuales/coeficientes para el cálculo de expensas.  
- Historial de ocupación por unidad.  
- **IA Integrada:**  
  - Predicción de vacancia de unidades basada en histórico.  
  - Detección automática de discrepancias en coeficientes.

### 2.2. Gestión de Usuarios

- **Propietarios:** Acceso a cuentas corrientes, votaciones y pagos.  
- **Inquilinos:** Acceso restringido a pagos y reservas (según permisos del propietario).  
- **Administradores:** Gestión total del consorcio asignado.  
- **Roles y Permisos:** Sistema granular de permisos (RBAC).  
- **IA Integrada:**  
  - Onboarding biométrico con validación de identidad facial.  
  - Detección de cuentas duplicadas o inactivas.

### 2.3. Gestión de Expensas

- Configuración de períodos fiscales y fechas de vencimiento (1er, 2do y 3er vencimiento).  
- **Cálculo Automático:** Distribución de gastos ordinarios y extraordinarios por coeficiente o metros cuadrados.  
- Generación masiva de liquidaciones de expensas.  
- **IA Integrada:**  
  - Auditoría automática de liquidaciones previas al envío para detectar errores de cálculo.  
  - Sugerencia de optimización de gastos recurrentes comparando con otros consorcios anónimos.

### 2.4. Fondos y Gastos

- Gestión de Fondos de Reserva separados de la cuenta operativa.  
- Registro de gastos extraordinarios con amortización en cuotas.  
- Historial completo de deudas y pagos por unidad funcional.  
- **IA Integrada:**  
  - Recomendaciones automáticas sobre el monto ideal del fondo de reserva ante imprevistos comunes.

### 2.5. Comunicación y Asistencia (IA)

- **Chatbot Asistente (Gemini Flash 3):** Asistente virtual 24/7 para vecinos capaz de responder consultas sobre reglamentos, saldo de cuenta, reservas y horarios de amenities.  
- **Clasificación Automática de Reclamos:** Análisis de texto/imágenes de los reclamos para asignarlos automáticamente (mantenimiento, administración, seguridad) y estimar severidad.  
- **Asistente de Redacción:** Ayuda a los administradores a redactar comunicados formales con tono adecuado y claridad.

---

## 3\. Módulo de Proveedores y Marketplace

Espacio donde los consorcios encuentran y contratan servicios.

### 3.1. Registro y Verificación

- Onboarding de proveedores con carga obligatoria de documentación (CUIT, Seguros, Matrículas).  
- Proceso de validación administrativa.  
- **IA Integrada (Validación Documental):**  
  - Uso de visión computacional para extraer datos de seguros y matrículas.  
  - Validación automática de fechas de vencimiento y autenticidad de documentos.  
  - Scoring predictivo de confiabilidad inicial basado en datos públicos.

### 3.2. Catálogo de Servicios

- Categorización (Plomería, Electricidad, Seguridad, Limpieza, Gasista, etc.).  
- Fichas de servicio con descripción, fotos y specs.  
- **IA Integrada:**  
  - Generación automática de descripciones atractivas de servicios para proveedores.  
  - Sugerencia de precios de mercado para servicios estándar.

### 3.3. Reputación

- Sistema de **Calificaciones y Reseñas** exclusivo para consorcios que contrataron el servicio.  
- Métricas de cumplimiento de plazos y presupuesto.  
- **IA Integrada:**  
  - Análisis de sentimiento de las reseñas para detectar problemas recurrentes no explícitos.  
  - Detección de reseñas falsas o spam.

### 3.4. Comparación y Matching (IA)

- Herramienta para comparar proveedores lado a lado.  
- **Matching Inteligente:** Recomendación proactiva de proveedores basada en la descripción del problema reportado por el administrador (ej: "Hay una mancha de humedad" \-\> sugiere plomeros especialistas en filtraciones).  
- **Traducción Automática:** Traducción en tiempo real de consultas y respuestas para comunidades multilingües.

---

## 4\. Sistema de Presupuestos

Flujo de trabajo para la contratación transparente de servicios.

### 4.1. Solicitud de Presupuesto

- Solicitudes abiertas o directas.  
- Inclusión de fotos y descripción.  
- **IA Integrada (Generador de RFP):**  
  - Redacción automática de solicitudes de presupuesto detalladas (RFP) a partir de una breve descripción de voz o texto y fotos del problema.

### 4.2. Respuesta y Negociación

- Propuestas con desglose de costos y plazos.  
- Chat contextual.  
- **IA Integrada:**  
  - **Bot Negociador (Opcional):** Agente que puede consultar automáticamente disponibilidad o pedir descuentos estándar a proveedores pre-seleccionados.

### 4.3. Workflow de Aprobación

- Flujo de autorización configurable.  
- **IA Integrada (Normalización):**  
  - Análisis de presupuestos en diferentes formatos (PDF, Excel, Foto) para extraer ítems.  
  - Generación de tabla comparativa estandarizada ("manzanas con manzanas") destacando diferencias clave.

### 4.4. Historial

- Registro inmutable de presupuestos.  
- **IA Integrada:**  
  - Predicción de desviación de costos basada en el historial del proveedor seleccionado.

---

## 5\. Sistema de Pagos y Facturación

Integración profunda con MercadoPago y sistema contable.

### 5.1. Pasarela de Pagos (MercadoPago)

- Procesamiento de flujos de dinero.  
- Split de pagos automático.  
- **IA Integrada:**  
  - Detección de fraude transaccional en tiempo real.

### 5.2. Cobranza de Expensas

- Botón de pago (QR, Tarjeta, Débito).  
- Comprobantes automáticos.  
- Conciliación en tiempo real.  
- **IA Integrada (Cobranza Inteligente):**  
  - **Smart Nudging:** Envío de recordatorios personalizados en el momento y canal más efectivo para cada propietario moroso.  
  - Predicción de probabilidad de pago para el mes corriente.

### 5.3. Pago a Proveedores

- Pagos a través de la plataforma.  
- Facturación electrónica (integración ARCA).  
- **IA Integrada (Lectura de Facturas OCR):**  
  - Extracción automática de datos de facturas (CAE, Importe, Fecha) para la carga de gastos sin intervención manual.  
  - Validación de consistencia fiscal del proveedor ante ARCA antes del pago.

### 5.4. Monetización y Finanzas

- Cálculo automático de fees.  
- **IA Integrada (Análisis Financiero):**  
  - **Detección de Anomalías:** Alertas ante pagos inusuales, duplicados o desviaciones significativas respecto al histórico.  
  - **Cashflow Forecasting:** Proyección de flujo de caja del consorcio para los próximos 6 meses.

---

## 6\. Generador de Informes y Reportes

### 6.1. Para Propietarios

- Estado de cuenta detallado.  
- **IA Integrada:**  
  - Explicación simplificada de gastos complejos ("¿Por qué subieron mis expensas este mes?").

### 6.2. Para Administradores (Dashboard)

- Reportes de morosidad, balance, gastos y servicios.  
- **IA Integrada:**  
  - **Data Storytelling:** Generación automática de un resumen narrativo mensual ("Este mes el gasto principal fue la reparación del ascensor, lo que impactó un 15% en las expensas...").  
  - **Predicción de Gastos:** Estimación de aumentos futuros (inflación \+ estacionalidad) para planificación presupuestaria.

### 6.3. Interfaz de Consulta (IA)

- **Consultas en Lenguaje Natural:** Posibilidad de pedir reportes complejos hablando (ej: "Muéstrame una gráfica comparativa del gasto de luz de los últimos 2 inviernos").

---

## 7\. Requerimientos Técnicos

### 7.1. Arquitectura

- **Multi-tenant:** Aislamiento lógico de datos.  
- **Frontend:** Responsive Mobile-first.  
- **Motor de IA:** Integración profunda con **Google Gemini Flash 3** vía API para todas las funcionalidades de automatización, análisis y generación de contenido.

### 7.2. Cumplimiento y Datos

- Cumplimiento LPDP.  
- Auditoría completa.  
- **IA Integrada:**  
  - Anonimización automática de datos personales en datasets utilizados para entrenamiento o estadísticas globales.

### 7.3. Infraestructura

- Backups diarios.  
- API REST.  
- Soporte Multi-idioma (i18n).

---

## 8\. Requerimientos de Seguridad

### 8.1. Acceso

- 2FA Obligatorio.  
- **IA Integrada (UBA):**  
  - **User Behavior Analytics:** Detección de comportamientos anómalos en cuentas de administradores (ej: descarga masiva de datos en horario inusual) para bloquear accesos preventivamente.

### 8.2. Datos

- Encriptación AES-256 y TLS 1.3.  
- Segregación estricta.

### 8.3. Cumplimiento Financiero

- Cumplimiento PCI DSS.

---

## 9\. Criterios de Aceptación

### 9.1. Performance

- Pagos procesados en \< 3 segundos.  
- Reportes generados en \< 30 segundos.  
- **Respuestas de IA en \< 2 segundos** (usando modelo Gemini Flash 3 para baja latencia).  
- Soporte \> 1000 transacciones simultáneas.

### 9.2. Disponibilidad

- SLA 99.5%.

### 9.3. Usabilidad

- Máximo 2 clics para acciones principales.  
- Interfaz intuitiva.  
- Tasa de resolución automática del Chatbot \> 70% de las consultas comunes.

---

## 10\. Entregables del Proyecto

1. **Código Fuente:** Repositorio completo.  
2. **Documentación Técnica:** Arquitectura, datos, API y **Prompts de Sistema** para los agentes de IA.  
3. **Manuales de Usuario:** Administradores, Propietarios, Proveedores.  
4. **Plan de Implementación:** Despliegue y migración.  
5. **SLA.**

