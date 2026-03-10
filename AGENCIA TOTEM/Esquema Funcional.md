# Esquema Funcional y Técnico: Sistema Agencia Tótem

Este documento detalla la arquitectura, el modelo de datos y los flujos funcionales del sistema propuesto, basado en el stack tecnológico **Next.js + Cloudflare + Drizzle + Gemini**.

## 1. Arquitectura del Sistema

El sistema seguirá una arquitectura **Serverless / Edge** para garantizar baja latencia y alta escalabilidad.

- **Frontend & App Logic:** Next.js 15 (App Router) con SSR.
- **Hosting:** Cloudflare Workers (Ejecución integral de la aplicación en el Edge).
- **Componentes UI:** shadcn/ui (Basado en Radix UI y Tailwind CSS).
- **Base de Datos:** Cloudflare D1 (SQLite distribuido).
- **ORM:** Drizzle ORM (Gestión de esquemas y consultas tipadas).
- **Almacenamiento de Archivos:** Cloudflare R2 (Pasaportes, Vouchers, Imágenes de Destinos).
- **Inteligencia Artificial:** Google Gemini Flash 3 (Procesamiento de lenguaje natural y análisis de datos).

---

## 2. Módulos Funcionales

### A. CRM & Gestión de Pasajeros (Customer Relationship Management)

**Objetivo:** Centralizar la información de los clientes y automatizar el seguimiento.

- **Ficha de Cliente:**
  - Datos personales (Nombre, DNI, Fecha Nacimiento).
  - Documentación: Carga de fotos de pasaportes/visas (alojados en R2).
  - Preferencias: Asiento ventana/pasillo, comidas especiales, alergias.
- **Motor de Alertas (Cron Jobs en Cloudflare Workers):**
  - Ejecución diaria automática.
  - Verifica fechas de vencimiento de pasaportes.
  - Verifica cumpleaños.
  - Genera notificaciones para el agente (Dashboard) o envía emails automáticos al cliente.

### B. Motor de Cotizaciones y Ventas

**Objetivo:** Agilizar la creación de presupuestos complejos con precios volátiles.

- **Constructor de Cotizaciones:**
  - Selección de Cliente.
  - Agregado de Items: Vuelos, Hoteles, Traslados, Asistencia.
  - **Cálculo de Precios:**
    - _Costo Neto:_ Lo que se paga al proveedor.
    - _Markup/Comisión:_ Porcentaje o monto fijo de ganancia.
    - _Impuestos:_ Percepción AFIP, Impuesto PAIS, etc. (Configurables).
    - _Precio Final:_ Total para el cliente.
- **Generación de Entregables:**
  - **PDF Automático:** Generación de presupuestos en PDF con diseño institucional.
  - **Link Web:** Versión web de la cotización para enviar por WhatsApp (permite traquear si el cliente la abrió).

### C. Administración y Finanzas (Cash Flow)

**Objetivo:** Controlar la rentabilidad real y los flujos de dinero.

- **Registro de Operaciones (Expedientes):** Una vez aprobada la cotización, se convierte en Expediente.
- **Cuentas Corrientes:**
  - _Clientes:_ Pagos recibidos, saldos pendientes.
  - _Proveedores:_ Pagos realizados a operadores, fechas límite de pago (para congelar precio).
- **Cálculo de Profit:** Reporte automático de ganancia por expediente (Venta - Costo).

### D. Funcionalidades de Inteligencia Artificial (IA con Gemini)

**Objetivo:** Transformar datos en estrategia y automatizar análisis complejos.

- **Análisis de Tendencias y Demandas:**
  - El sistema enviará datos anonimizados de consultas y ventas a Gemini.
  - _Prompt Ejemplo:_ "Analiza las consultas del último mes. Identifica qué destinos tuvieron alta demanda pero baja conversión (muchas consultas, pocas ventas) y sugiere posibles causas."
- **Alertas Semanales Automáticas:**
  - Reporte proactivo enviado al Dashboard cada lunes.
  - Detecta patrones de rechazo (ej: "El 40% de los rechazos en Caribe son por precio de aéreos").
- **Asistente de Contenido:**
  - Sugerencia automática de descripciones atractivas para las cotizaciones basadas en el destino.
- **Flujo de Trabajo (Backend):**
  1. **Recolección:** Cloudflare D1 agrupa cotizaciones/rechazos.
  2. **Procesamiento:** Cloudflare Workers envía JSON a Gemini Flash 3.
  3. **Inferencia:** Gemini analiza patrones vs históricos.
  4. **Acción:** Se guarda la "Insight" en DB y se notifica al agente.

---

## 3. Modelo de Datos Tentativo (Esquema Drizzle)

A continuación, un borrador técnico de las tablas principales en la base de datos D1.

```typescript
// schema.ts

// Usuarios del sistema (Agentes)
export const users = sqliteTable("users", {
  id: text("id").primaryKey(),
  name: text("name").notNull(),
  email: text("email").notNull().unique(),
  role: text("role").default("agent"), // admin, agent
});

// Clientes / Pasajeros
export const customers = sqliteTable("customers", {
  id: text("id").primaryKey(),
  firstName: text("first_name").notNull(),
  lastName: text("last_name").notNull(),
  passportNumber: text("passport_number"),
  passportExpiry: integer("passport_expiry", { mode: "timestamp" }), // Para alertas
  phone: text("phone"),
  email: text("email"),
});

// Proveedores (Operadores, Hoteles)
export const suppliers = sqliteTable("suppliers", {
  id: text("id").primaryKey(),
  name: text("name").notNull(),
  category: text("category"), // airline, hotel, operator
});

// Cotizaciones (Cabecera)
export const quotes = sqliteTable("quotes", {
  id: text("id").primaryKey(),
  customerId: text("customer_id").references(() => customers.id),
  status: text("status").default("draft"), // draft, sent, approved, rejected
  totalCost: real("total_cost"),
  totalSale: real("total_sale"),
  createdAt: integer("created_at", { mode: "timestamp" }),
});

// Items de la Cotización (Detalle)
export const quoteItems = sqliteTable("quote_items", {
  id: text("id").primaryKey(),
  quoteId: text("quote_id").references(() => quotes.id),
  supplierId: text("supplier_id").references(() => suppliers.id),
  description: text("description").notNull(), // Ej: "Vuelo AR1234 EZE-MIA"
  costPrice: real("cost_price").notNull(),
  salePrice: real("sale_price").notNull(),
  dateService: integer("date_service", { mode: "timestamp" }),
});

// Pagos (Cash Flow)
export const payments = sqliteTable("payments", {
  id: text("id").primaryKey(),
  quoteId: text("quote_id").references(() => quotes.id),
  type: text("type").notNull(), // 'income' (cobro a cliente) o 'outcome' (pago a proveedor)
  amount: real("amount").notNull(),
  currency: text("currency").default("USD"),
  dateScheduled: integer("date_scheduled", { mode: "timestamp" }), // Vencimiento
  datePaid: integer("date_paid", { mode: "timestamp" }), // Fecha real de pago
  status: text("status").default("pending"), // pending, paid, overdue
});
```

## 4. Integración Web (Catálogo)

- El sitio web público será una extensión del sistema.
- **Sincronización:** Al marcar un paquete como "Publicar en Web" en el panel administrativo, Next.js renderizará (SSR) la página del catálogo con los datos más recientes desde D1.
- **Rendimiento:** Las imágenes se servirán desde Cloudflare R2 optimizadas automáticamente.
