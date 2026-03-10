Este informe resume la **Arquitectura Funcional Definitiva** para el ecosistema digital de **Expreso Tomas**, **Bermejo Bus** y **Voodoo Travel**. Este documento servirá como base técnica y funcional para la solicitud de presupuesto, priorizando la automatización mediante IA, la eliminación del manejo de efectivo y la gestión de flota en tiempo real.

### 1. Visión General: "Un Cerebro, Tres Caras"

El sistema se basa en un **único motor centralizado (API)** que gestiona la base de datos y la inteligencia de negocio, alimentando tres interfaces web diferenciadas para el público y herramientas operativas para el personal.

- **Objetivo Estratégico:** Lograr "WhatsApp Cero" (derivación automática a la plataforma) y "Efectivo Mínimo" (pagos 100% digitales y bancarizados).
- **Tecnología Core:** Cloudflare Workers (para latencia cero en Argentina), **Gemini 3 Flash** (IA para administración y auditoría) y **Durable Objects** (para GPS y estado de unidades en vivo).

---

### 2. Ecosistema de Aplicaciones (Frontend Next.js en Workers)

Cada unidad de negocio contará con su propia Web (desplegada en Workers para SSR) que consume la API central mediante _Service Bindings_.

#### **A. Web Expreso Tomas (Alquiler de Unidades)**

- **Cotizador Inteligente con IA:** El cliente completa un formulario (tipo de evento, destino, pasajeros). Gemini 3 Flash analiza si es un evento social, escolar o corporativo y genera un borrador de presupuesto con margen ajustado automáticamente.
- **Conversión de Reserva:** El cliente recibe un link de pago por el 100% del presupuesto. Al impactar el pago, el sistema bloquea automáticamente la unidad en el calendario maestro.

#### **B. Web Bermejo Bus (Línea Interurbana)**

- **Buscador y Venta Online:** Selección de tramos y horarios con emisión de **Ticket QR**.
- **Mapa "Bus-Live":** Seguimiento GPS en tiempo real para que el usuario sepa por dónde viene el colectivo, eliminando consultas telefónicas.

#### **C. Web Voodoo Travel (Turismo y Eventos)**

- **E-commerce de Experiencias:** Venta de paquetes cerrados (ej. Argentina vs. Venezuela) con selección de adicionales y gestión de cupos automáticos.
- **Gestión de Financiación Propia:** Panel de usuario para pagar cuotas mensuales. El **QR de abordaje se activa solo cuando el saldo es $0**.

#### **D. Web Admin (Dashboard del Dueño)**

- **Centro de Mando:** Visualización de ingresos consolidados, mapa de flota en vivo y aprobación de presupuestos de alquiler con un clic.
- **Alertas de IA:** Notificaciones sobre inconsistencias de combustible o clientes morosos.

---

### 3. El Motor Central (API Hono + IA + DB)

Ubicada en `apps/api`, esta capa gestiona la lógica pesada sin salir de la red de Cloudflare.

- **Gemini 3 Flash (IA Administrativa):**
  - **Auditoría de Combustible:** Procesa fotos de tickets (OCR) y los cruza con los kilómetros recorridos registrados por el GPS para detectar fraudes.
  - **Concierge:** Chatbot en las webs que resuelve dudas sobre horarios y equipaje basándose en datos reales.
- **Durable Objects (Gemelo Digital):** Cada colectivo tiene un objeto en la nube que guarda su ubicación, velocidad y ocupación en tiempo real, garantizando consistencia absoluta y evitando el _overbooking_.
- **Cloudflare D1 y R2:** Persistencia de datos SQL (Drizzle) y almacenamiento de documentos/fotos.

---

### 4. Operación en Ruta (App Chofer - React Native)

Aplicación independiente diseñada para el trabajo en campo con lógica **Offline-First**.

- **Hardware Integrado:** Conexión vía **USB/OTG a un escáner QR físico**. El chofer valida pasajeros de forma instantánea sin usar la cámara del celular, incluso sin señal.
- **Validación Local:** La app descarga la lista de pasajeros antes de salir y valida los tickets localmente. Al recuperar señal, sincroniza los datos con el Durable Object.
- **Venta a Bordo Digital:** Si un pasajero sube en ruta, el chofer genera un QR de pago (Mercado Pago/MODO) en la tablet. El dinero ingresa directo a la empresa y el chofer no toca efectivo.
- **Control de Activos:** Registro obligatorio de kilometraje y foto del ticket de combustible al cargar.

---

### 5. Resumen de Flujo Crítico para Presupuesto

1.  **Venta:** El cliente autogestiona su compra o presupuesto en las webs.
2.  **Cobro:** El sistema utiliza pasarelas integradas (Mercado Pago, transferencias, tarjetas). No se aceptan señas manuales fuera del sistema.
3.  **Ejecución:** El chofer valida con escáner físico (Offline-First). La IA audita los gastos de ruta automáticamente.
4.  **Control:** El dueño supervisa la rentabilidad neta y la ubicación de la flota desde un solo panel, sin intervenir en la operación diaria.
