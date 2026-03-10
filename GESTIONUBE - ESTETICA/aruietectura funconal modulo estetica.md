Aquí tienes la propuesta de arquitectura funcional para el nuevo módulo de "GestioNube - Estética", estructurada para facilitar la estimación de horas y el armado del presupuesto.

He separado los requisitos en **Núcleo Funcional (Core)** y **Opcionales**, basándome en lo discutido en la reunión y la nota de voz de Giulia.

### Arquitectura Funcional: Módulo Estética

El sistema funcionará como un aplicativo separado (Módulo de Punto de Venta y Gestión) que se sincroniza con el sistema principal ("Gestión Nueve") para la facturación fiscal, manteniendo la base de datos operativa de la estética independiente para no saturar la principal.

---

#### 1. NÚCLEO FUNCIONAL (CORE)

_Este es el alcance base necesario para que la clínica opere según los requerimientos mínimos viables._

**A. Gestión de Turnos y Agenda (Multi-Recurso)**

- **Calendario Interactivo:** Visualización de agenda diaria/semanal.
- **Simultaneidad:** Capacidad de agendar múltiples servicios en el mismo horario (ej. una consulta médica, una sesión de masajes y una cámara hiperbárica ocurriendo a la vez con distintos profesionales).
- **Asignación:** Vinculación del turno a un profesional y/o servicio específico.

**B. Gestión de Clientes y Tratamientos (CRM)**

- **Base de Datos de Clientes:** Alta, baja y modificación de fichas de clientes.
- **Historial y Seguimiento:** Registro de sesiones realizadas.
- **Gestión de "Packs":** Funcionalidad crítica solicitada por Giulia. El sistema debe permitir vender un pack (ej. "10 sesiones de cámara hiperbárica") e ir descontando las sesiones a medida que el cliente las consume a lo largo del tiempo (ej. en 6 meses).

**C. Punto de Venta (POS) y Facturación**

- **Registro de Ventas:** Interfaz para cobrar servicios y productos.
- **Integración de Cobros:** Posibilidad de vincular con terminales de Mercado Pago para cobros con tarjeta/QR.
- **Lógica de Facturación Fiscal (Integración API):**
  - El módulo genera la venta.
  - Envía la solicitud a "Gestión Nueve" vía API.
  - "Gestión Nueve" se comunica con ARCA (AFIP) para timbrar la factura.
  - Devuelve la confirmación al módulo de estética.
  - _Nota:_ Debe permitir registrar ventas en "negro" (sin facturar) si es necesario, pero con la capacidad de facturar vinculada.

**D. Inventario y Productos**

- **Control de Stock:** Gestión de inventario para "bienes de cambio" (ej. cremas que se venden) e insumos internos.
- **Movimientos:** Entradas y salidas de productos.

**E. Gestión de Compras y Gastos**

- **Registro de Gastos Operativos:** Carga de gastos del local como luz, internet, servicio de limpieza (lavado de toallas), impuestos y alquiler.
- **Gestión de Proveedores:** Base de datos básica de proveedores.

**F. Seguridad y Roles**

- **Roles Jerárquicos:**
  - **Usuario Contador/Admin:** Se crea en el sistema principal y tiene acceso total al módulo.
  - **Usuario Operador/Colaborador:** Usuarios creados _dentro_ del módulo de estética (empleados) que solo ven la agenda y ventas, sin acceso al sistema contable principal.

---

#### 2. OPCIONALES (Add-ons)

_Estos ítems se deben presupuestar por separado para que el cliente decida si incluirlos o no._

**A. Portal Web de Autogestión de Turnos**

- **Sitio Web para Clientes:** Una interfaz web pública donde los clientes finales pueden ver la disponibilidad y reservar sus propios turnos sin llamar por teléfono o escribir por WhatsApp.
- **Sincronización:** Los turnos reservados en la web se bloquean automáticamente en la agenda del sistema.
- _Justificación:_ Giulia mencionó que el cliente quiere "modernizar y digitalizar", y Diego propuso esto explícitamente como un opcional.

---

#### 3. Notas para el Presupuesto

- **Modelo de Negocio:** Se debe presupuestar como una **Licencia de pago único** por el desarrollo de este módulo, más el abono mensual habitual que ya pagan por el sistema "Gestión Nueve".
- **Tiempos Estimados:** Diego estimó preliminarmente entre **2 semanas y un mes** de desarrollo, dependiendo de la profundidad de la lógica.
- **Integración:** La integración es vía API con el sistema existente; no se requiere refactorizar el sistema viejo, solo conectarlo.
