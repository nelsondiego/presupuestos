# Especificación de Requerimientos Funcionales - Sistema Operativo de Gestión de Consorcios y Propiedades

## 1. Introducción y Visión General

### 1.1. Filosofía de Diseño y Descripción del Sistema

La plataforma evoluciona de ser una herramienta administrativa a convertirse en el **"Sistema Operativo del Consorcio y la Propiedad"**. Se concibe como una solución integral SaaS (Software as a Service) y Multi-tenant para la gestión eficiente, democrática y transparente de consorcios, así como para la administración profesional de alquileres y propiedades privadas por parte de inmobiliarias y dueños directos.

El diseño del sistema no se basa en pantallas estáticas, sino en **"Eventos y Decisiones"**. Su objetivo central es garantizar la trazabilidad real de cada acción, la democratización mediante el voto directo de los usuarios y la eliminación de la dependencia de la memoria o discrecionalidad del administrador.

El sistema unifica la administración financiera y operativa de expensas y alquileres con un marketplace de proveedores de servicios y administradores, facilitando la interacción entre administradores, inmobiliarias, propietarios, inquilinos y prestadores de servicios.

**El sistema integra Inteligencia Artificial (Gemini Flash 3) de manera transversal en todos sus módulos para automatizar tareas, predecir comportamientos y facilitar la toma de decisiones.**

### 1.2. Alcance

El sistema abarca dos grandes verticales de gestión:

1.  **Administración de Consorcios:** Gestión de edificios, unidades, expensas, fondos y comunicaciones comunitarias.
2.  **Gestión de Alquileres y Propiedades (Proptech):** Herramientas para inmobiliarias y propietarios privados para administrar contratos de alquiler, cobros y mantenimiento de unidades individuales, independientemente de si el edificio usa el sistema de consorcios.

Además de los módulos transversales:

- **Gobernanza Democrática:** Herramientas para votación y transparencia.
- **Marketplace de Servicios y Administradores:** Conexión directa con proveedores verificados.
- **Gestión Financiera:** Procesamiento de pagos, conciliación inteligente y facturación automática.
- **Ciclo de Vida del Edificio:** Gestión proactiva del mantenimiento.

### 1.3. Modelo de Negocio

El modelo se basa en un esquema transaccional escalable:

- **Acceso Gratuito:** El uso de la plataforma es gratuito para la gestión operativa (administradores, inmobiliarias y vecinos).
- **Monetización:** Se cobra una comisión (fee) por cada transacción de pago procesada a través de la plataforma (pago de expensas, alquileres o pago a proveedores).

---

## 2. Módulo de Gestión de Edificios (Consorcios)

Este módulo es el núcleo administrativo para la Propiedad Horizontal y debe soportar múltiples consorcios de forma aislada.

### 2.1. Administración de Unidades

- **Registro Dimensional Detallado:** Incorporación de dimensiones precisas y ubicación técnica (piso/letra) de cada unidad para el cálculo exacto de impuestos y coeficientes de expensas.
- Asignación de porcentuales/coeficientes para el cálculo de expensas.
- Historial de ocupación por unidad.
- **IA Integrada:**
  - Predicción de vacancia de unidades basada en histórico.
  - Detección automática de discrepancias en coeficientes.

### 2.2. Gestión de Usuarios (Consorcio)

- **Propietarios:** Acceso a cuentas corrientes, votaciones y pagos.
- **Inquilinos:** Acceso restringido a pagos y reservas.
- **Administradores:** Gestión total del consorcio asignado.
- **Roles y Permisos:** Sistema granular de permisos (RBAC).
- **IA Integrada:**
  - Onboarding biométrico con validación de identidad facial.
  - Detección de cuentas duplicadas o inactivas.

### 2.3. Gestión de Expensas

- Configuración de períodos fiscales y fechas de vencimiento.
- **Cálculo Automático:** Distribución de gastos ordinarios y extraordinarios.
- Generación masiva de liquidaciones.
- **IA Integrada:**
  - Auditoría automática de liquidaciones previas al envío.
  - Sugerencia de optimización de gastos recurrentes.

### 2.4. Fondos y Gastos

- Gestión de Fondos de Reserva separados.
- Registro de gastos extraordinarios con amortización.
- Historial de deudas y pagos.
- **IA Integrada:**
  - Recomendaciones automáticas sobre el fondo de reserva ideal.

### 2.5. Comunicación y Asistencia

- **Chatbot Asistente (Gemini Flash 3):** Asistente virtual 24/7 para vecinos.
- **Centro de Ayuda Humano (Call of Help):** Soporte humano accesible desde la app para casos complejos.
- **Clasificación Automática de Reclamos:** Análisis de texto/imágenes para asignación automática.
- **Asistente de Redacción:** Ayuda para comunicados formales.

### 2.6. Gobernanza Democrática y Resolución de Conflictos

- **Votación de Reparaciones Críticas:** Sistema de mediación para problemas entre unidades. Intimación, notificación y votación del consorcio si no hay respuesta, con prorrateo de costos.
- **Notificaciones de Gestión Transparente:** Emisión inmutable de notificaciones ante cada reclamo, gasto o decisión operativa.

---

## 3. Módulo de Gestión de Alquileres y Propiedades (Inmobiliarias y Particulares)

Este nuevo módulo permite a **Inmobiliarias** y **Propietarios Privados** gestionar sus carteras de alquiler de forma profesional e independiente del consorcio.

### 3.1. Gestión de Contratos de Alquiler

- **Registro de Contratos:** Carga de contratos con fechas de inicio, fin y condiciones.
- **Actualización Automática de Precios:** Configuración de índices de ajuste (ICL, IPC, CAC) con actualización automática del canon locativo según la periodicidad pactada.
- **Alertas de Vencimiento:** Notificaciones automáticas a inquilinos y propietarios sobre renovaciones o finalizaciones.
- **Gestión de Garantes y Seguros:** Registro de garantías y seguros de caución asociados al contrato.

### 3.2. Cobranza de Alquileres

- **Generación Automática de Cupones:** Emisión mensual del cupón de pago de alquiler.
- **Liquidación a Propietarios:** Split de pagos automático (descontando comisión de inmobiliaria si aplica) y transferencia a la cuenta del propietario.
- **Gestión de Morosidad:** Seguimiento automático de pagos atrasados con cálculo de intereses punitorios configurables.

### 3.3. Mantenimiento de la Propiedad (Unidad Funcional)

- **Gestión de Reparaciones Internas:** Canal exclusivo para que el inquilino reporte problemas dentro de la unidad (ej. calefón roto) directamente al propietario o inmobiliaria, sin pasar por el consorcio (salvo que corresponda).
- **Historial de la Unidad:** Registro de todas las reparaciones y mejoras realizadas en la propiedad a lo largo del tiempo.
- **Conexión con Marketplace:** Posibilidad de contratar proveedores verificados del sistema para reparaciones privadas.

### 3.4. Dashboard para Inmobiliarias

- **Visión Multi-Propiedad:** Panel de control unificado para gestionar cientos de propiedades simultáneamente.
- **Estado de Cartera:** Indicadores de ocupación, morosidad y rentabilidad de la cartera administrada.
- **IA Integrada:**
  - **Scoring de Inquilinos:** Evaluación del comportamiento de pago y cuidado de la propiedad para futuras referencias.
  - **Estimación de Valor de Alquiler:** Sugerencia de precio de mercado basado en características de la unidad y zona.

---

## 4. Módulo de Proveedores y Marketplace

Espacio unificado donde consorcios, inmobiliarias y particulares encuentran y contratan servicios.

### 4.1. Registro y Verificación

- Onboarding de proveedores con documentación obligatoria.
- **Exigencia de Seguro de Caución:** Obligatorio para todos los proveedores contratados a través de la plataforma, eliminando responsabilidad solidaria.
- **IA Integrada:** Validación documental automática (visión computacional).

### 4.2. Catálogo de Servicios

- Categorización y fichas de servicio.
- **IA Integrada:** Generación de descripciones y sugerencia de precios.

### 4.3. Reputación

- **Calificaciones y Reseñas:** Exclusivo para quienes contrataron.
- **IA Integrada:** Análisis de sentimiento y detección de spam.

### 4.4. Comparación y Matching (IA)

- Comparación lado a lado.
- **Matching Inteligente:** Recomendación proactiva basada en el problema.
- **Traducción Automática:** Para comunidades multilingües.

### 4.5. Marketplace de Administradores (Booking de Admins)

- **Red de Administración:** Marketplace de administradores y empresas de gestión.
- Búsqueda, comparación y contratación directa.

---

## 5. Sistema de Presupuestos

Flujo de contratación transparente para consorcios y particulares.

### 5.1. Solicitud de Presupuesto

- Solicitudes abiertas o directas.
- **Licitaciones Democráticas (Consorcios):** Obligatoriedad de licitación con voto de usuarios y mínimo 2 oferentes para obras mayores.
- **IA Integrada:** Generador automático de RFP a partir de fotos/audio.

### 5.2. Respuesta y Negociación

- Propuestas detalladas y chat contextual.
- **IA Integrada:** Bot Negociador (Opcional).

### 5.3. Workflow de Aprobación

- Flujo de autorización configurable.
- **IA Integrada:** Normalización y comparación de presupuestos ("manzanas con manzanas").

### 5.4. Historial

- Registro inmutable.
- **IA Integrada:** Predicción de desviación de costos.

---

## 6. Sistema de Pagos y Facturación

Integración con MercadoPago y sistema contable.

### 6.1. Pasarela de Pagos (MercadoPago)

- Procesamiento de expensas y alquileres.
- Split de pagos automático (Administración / Consorcio / Inmobiliaria / Propietario).
- **IA Integrada:** Detección de fraude.

### 6.2. Cobranza Inteligente

- Botón de pago y conciliación real-time.
- **IA Integrada:** Smart Nudging y predicción de pago.

### 6.3. Pago a Proveedores

- Pagos y facturación electrónica (ARCA).
- **IA Integrada:** Lectura OCR de facturas y validación fiscal.

### 6.4. Monetización y Finanzas

- Cálculo automático de fees.
- **IA Integrada:** Detección de anomalías y Cashflow Forecasting.

---

## 7. Generador de Informes y Reportes

### 7.1. Para Propietarios e Inquilinos

- Estado de cuenta y recibos de alquiler/expensas.
- **IA Integrada:** Explicación simplificada de gastos.

### 7.2. Para Administradores e Inmobiliarias

- Dashboard de gestión, morosidad y balance.
- **IA Integrada:** Data Storytelling y predicción de gastos/rentabilidad.

### 7.3. Interfaz de Consulta (IA)

- **Consultas en Lenguaje Natural:** Reportes a demanda mediante voz o texto.

### 7.4. Ciclo de Vida del Edificio y Mantenimiento Preventivo

- **Historial de Mantenimiento Reutilizable:** Registro inmutable de la antigüedad de estructuras e instalaciones.
- **IA Integrada:** Previsión de mantenimientos y prorrateo automático de costos futuros.

---

## 8. Requerimientos Técnicos

### 8.1. Arquitectura

- **Multi-tenant:** Aislamiento lógico de datos.
- **Frontend:** Responsive Mobile-first.
- **Motor de IA:** Integración profunda con **Google Gemini Flash 3**.

### 8.2. Cumplimiento y Datos

- Cumplimiento LPDP.
- Auditoría completa.
- **IA Integrada:** Anonimización automática de datos.

### 8.3. Infraestructura

- Backups diarios.
- API REST.
- Soporte Multi-idioma.

---

## 9. Requerimientos de Seguridad

### 9.1. Acceso

- 2FA Obligatorio.
- **IA Integrada (UBA):** Detección de comportamientos anómalos.

### 9.2. Datos

- Encriptación AES-256 y TLS 1.3.
- Segregación estricta.

### 9.3. Cumplimiento Financiero

- Cumplimiento PCI DSS.

---

## 10. Criterios de Aceptación

### 10.1. Performance

- Pagos < 3 seg.
- Reportes < 30 seg.
- Respuestas IA < 2 seg (Gemini Flash 3).
- Soporte > 1000 transacciones simultáneas.

### 10.2. Disponibilidad

- SLA 99.5%.

### 10.3. Usabilidad

- Máximo 2 clics acciones principales.
- Resolución Chatbot > 70%.

---

## 11. Entregables del Proyecto

1. **Código Fuente:** Repositorio completo.
2. **Documentación Técnica:** Arquitectura, datos, API y **Prompts de Sistema**.
3. **Manuales de Usuario:** Administradores, Inmobiliarias, Propietarios, Proveedores.
4. **Plan de Implementación:** Despliegue y migración.
5. **SLA.**
_Nota: Estas horas son adicionales al desarrollo del núcleo del sistema (Gestión de Consorcios, Expensas, Pagos y Chatbot Básico)._
