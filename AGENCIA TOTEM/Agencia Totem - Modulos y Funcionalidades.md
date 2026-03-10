# Definición de Módulos y Funcionalidades - Agencia de Viajes Tótem (MVP Interno)

Este documento detalla la estructura modular del sistema, especificando el nombre que tendrá cada sección en el menú de navegación y expandiendo las funcionalidades clave para cubrir las necesidades operativas de la agencia, **ajustándose estrictamente al presupuesto aprobado del MVP Interno**.

> **Nota:** Se ha eliminado el Módulo Web Público y las integraciones complejas de IA, enfocándose exclusivamente en la gestión interna (Intranet).

---

## 1. Módulo de Gestión de Clientes (CRM)

**Nombre en el Menú:** `Pasajeros`

Reemplazo directo de la "Base de Datos" en Excel. Su objetivo es centralizar datos para agilizar la carga y consulta.

### Funcionalidades Detalladas:

- **Ficha de Pasajero Simplificada:**
  - **Datos Personales:** Nombre, Apellido, DNI, Pasaporte, Fecha de Nacimiento, Nacionalidad.
  - **Datos de Contacto:** Teléfono (WhatsApp) y Email.
  - **Historial Básico:** Visualización rápida de viajes pasados (registrados en el sistema).

- **Gestión Documental (Cloudflare R2):**
  - **Carga de Documentos:** Subida simple de fotos/PDFs de Pasaportes y DNI.
  - **Control de Vencimientos:** Campo de fecha de vencimiento de pasaporte con alerta visual (semáforo) en el listado de pasajeros.

---

## 2. Módulo de Ventas y Cotizaciones

**Nombre en el Menú:** `Cotizaciones`

Herramienta interna para agilizar el armado de propuestas y su envío manual por WhatsApp.

### Funcionalidades Detalladas:

- **Cotizador Manual Estructurado:**
  - **Carga de Ítems:** Formulario para ingresar manualmente costos de Vuelos, Hoteles, Traslados y Asistencia.
  - **Cálculo de Precio de Venta:** Campo para definir el margen o fee de agencia sobre los costos netos.
  - **Notas Internas:** Espacio para anotar condiciones de tarifas (ej. "Vuelo se congela hoy").

- **Generación de PDF:**
  - **Exportación:** Botón para generar un PDF limpio y profesional con el logo de Tótem y el detalle de la cotización para enviar al cliente.
  - **Sin Automatización de Envío:** El envío se realiza manualmente por el agente (descargar PDF -> enviar por WhatsApp).

- **Estado de Cotizaciones (Kanban Simple):**
  - Tablero con estados básicos: `A Cotizar`, `Enviada`, `Cerrada (Vendida)`, `Perdida`.

---

## 3. Módulo de Operaciones y Reservas

**Nombre en el Menú:** `Expedientes`

Gestión de la venta confirmada (Cerrada).

### Funcionalidades Detalladas:

- **Gestión del Expediente:**
  - Vinculación de la Cotización ganada a un Expediente.
  - **Carga de Comprobantes:** Posibilidad de subir los vouchers de reserva confirmados (PDFs o imágenes) para tenerlos organizados por viaje.
  - **Estado del Expediente:** `En Proceso`, `Confirmado`, `Finalizado`.

---

## 4. Módulo de Administración y Finanzas

**Nombre en el Menú:** `Finanzas`

Control real de ingresos y egresos para reemplazar las planillas de "entrada y salida".

### Funcionalidades Detalladas:

- **Registro de Operaciones (Cash Flow):**
  - **Ingresos:** Registro manual de pagos recibidos del cliente (Fecha, Monto, Moneda).
  - **Egresos:** Registro manual de pagos realizados a proveedores (Fecha, Monto, Proveedor).

- **Cálculo de Rentabilidad (Profit):**
  - Desglose automático por expediente: `Total Cobrado - Total Pagado = Ganancia Real`.
  - Visualización simple de la rentabilidad por operación.

- **Calendario de Pagos:**
  - Listado cronológico de vencimientos de pagos a proveedores (para no olvidar pagar un hotel o aéreo).
  - Listado de saldos pendientes de cobro a clientes.

---

## 5. Módulo de Reportes (Básico)

**Nombre en el Menú:** `Reportes`

Métricas esenciales para medir el crecimiento, sin complejidad de BI avanzado.

### Funcionalidades Detalladas:

- **Comparativa de Ventas:**
  - Gráfico de barras simple: Ventas del mes actual vs. mismo mes año anterior (una vez que haya datos históricos).
- **Volumen de Ventas:** Total vendido en USD/ARS por mes.

---

## 6. Configuración

**Nombre en el Menú:** `Configuración`

- **Gestión de Usuarios:** Alta y baja de usuarios internos (Agentes).
- **Datos de la Agencia:** Configuración del logo y datos de contacto que aparecen en el PDF de cotización.

---

## 7. Diseño de Base de Datos (Cloudflare D1)

A continuación se presenta el esquema relacional tentativo para la base de datos SQLite en D1.

> **Instrucciones:** Puedes copiar el siguiente bloque de código y pegarlo directamente en [Excalidraw](https://excalidraw.com/) (usando la función "Mermaid to Excalidraw") para visualizar el diagrama.

```mermaid
erDiagram
    %% Relaciones entre Entidades
    User ||--o{ Quote : creates
    Customer ||--o{ Quote : requests
    Customer ||--o{ CustomerDocument : has
    Quote ||--|{ QuoteItem : contains
    Quote ||--|| File : becomes
    File ||--o{ Transaction : generates
    Supplier ||--o{ QuoteItem : provides
    Supplier ||--o{ Transaction : receives_payment
```

### Descripción de las Entidades

- **User (Usuario):** Representa a los agentes o administradores que utilizan el sistema (ej. Bruno, Diego). Tienen acceso mediante credenciales y pueden gestionar el resto de las entidades.
- **Customer (Pasajero/Cliente):** La persona que solicita un viaje. Almacena datos personales, de contacto y notas generales. Es la entidad central del CRM.
- **CustomerDocument (Documentación):** Archivos adjuntos relacionados con un pasajero específico, principalmente pasaportes, visas o DNI, junto con sus fechas de vencimiento para las alertas.
- **Quote (Cotización/Presupuesto):** Representa una propuesta comercial enviada a un cliente. Contiene el estado de la venta (Borrador, Enviada, Ganada, Perdida) y la validez de la oferta.
- **QuoteItem (Ítem de Cotización):** Cada uno de los servicios individuales que componen una cotización (un vuelo, un hotel, un traslado). Permite desglosar costos y precios de venta por servicio.
- **File (Expediente):** Se crea automáticamente cuando una Cotización se "Gana" (se vende). Representa el viaje confirmado y agrupa toda la operación logística y financiera.
- **Supplier (Proveedor):** Empresas externas que prestan los servicios (Aerolíneas, Cadenas Hoteleras, Mayoristas). Se vinculan a los ítems para saber a quién se le debe pagar.
- **Transaction (Transacción):** Movimiento de dinero real. Puede ser un **Ingreso** (cobro al cliente) o un **Egreso** (pago al proveedor). Es fundamental para el módulo de Finanzas y el cálculo de rentabilidad.
