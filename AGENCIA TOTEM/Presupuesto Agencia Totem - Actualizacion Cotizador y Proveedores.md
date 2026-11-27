# Presupuesto: Actualización de Sistema — Cotizador Múltiple y Gestión de Proveedores

**Cliente**: Bruno Peroni (Agencia Tótem)
**Fecha**: 26 de noviembre de 2026
**Modalidad**: Pago único

---

### **Actualización Funcional — Sistema de Gestión Interna (Agencia Tótem)**

### **1. Introducción**

Esta propuesta detalla el alcance y la inversión correspondiente a la actualización realizada sobre el sistema de gestión interna de **Agencia Tótem**.

Las mejoras implementadas tienen como objetivo agilizar el armado de viajes combinados con múltiples servicios, mejorar la presentación visual de las cotizaciones (tanto en pantalla como en el PDF para el pasajero) e incorporar un módulo dedicado para administrar y centralizar el catálogo de proveedores con control de permisos.

---

### **2. Alcance de la Actualización (Funcionalidades Implementadas)**

#### **A. Carga Múltiple en Todos los Servicios de una Cotización**

_Evolución del cotizador para soportar viajes combinados y múltiples tramos._

- **Soporte Multi-servicio:** Posibilidad de cargar varios **Hoteles, Vuelos, Traslados y Asistencias** dentro de una misma cotización, con datos completos, Costo Neto y Precio de Venta individual por ítem.
- **Buscador por Rubro:** Sugerencia inmediata de hasta 5 proveedores disponibles por categoría al abrir cada servicio, con filtrado por nombre y agregado automático.
- **Selector Inteligente de Aeropuertos (Vuelos):** Búsqueda por ciudad o código IATA, lista de aeropuertos frecuentes, formato estandarizado (`Origen → Destino`) y sugerencia automática del destino anterior al sumar nuevos tramos.
- **Calendario Visual con Validaciones:** Selección de fechas con prevención de errores (bloqueo de salidas/vueltas anteriores al inicio) y sugerencia automática de fecha de entrada en hoteles consecutivos.
- **Tarjetas Editables y Totales Automáticos:** Cálculo en tiempo real de Costo Neto Total y Precio de Venta Total, con ítems compactados en tarjetas editables y eliminables (con confirmación de borrado).
- **Pagos Individuales por Proveedor en el Expediente:** Al aprobar una cotización y pasarla a expediente, el sistema genera automáticamente un movimiento de pago pendiente por cada proveedor individual (cada hotel, vuelo, traslado y asistencia con su costo correspondiente), e incorpora el botón **Sincronizar Proveedores** para actualizar pagos pendientes en expedientes existentes sin alterar pagos ya abonados.
- **Alertas y Reportes Compatibles:** Adaptación de alertas de check-in en el panel principal, reportes de viajeros del mes e historial de viajes del pasajero para mostrar todos los vuelos, hoteles y fechas cargados sin perder información anterior.

#### **B. Mejoras de Presentación en Pantalla y PDF**

_Cotizaciones más claras y profesionales para el pasajero y el equipo de ventas._

- **Diseño en Dos Líneas:** Reestructuración tanto en la vista en pantalla como en el PDF descargable (detalle del servicio arriba y fechas limpias debajo: IN/OUT, IDA/VUELTA, FECHA, DESDE/HASTA).
- **Limpieza Visual:** Eliminación de nombres y textos duplicados en cada fila.
- **Botones Inteligentes de Edición Rápida:** Cambio dinámico de los botones superiores (`Editar Vuelo`, `Editar Hotel`, `Editar Traslado`, `Editar Asistencia`) para modificar o agregar servicios en un clic.

#### **C. Nueva Sección de Administración de Proveedores (Solo Administradores)**

_Control centralizado del catálogo para evitar duplicados y proteger el historial._

- **Acceso por Roles:** Nueva sección **Proveedores** en el menú de Administración, visible y accesible únicamente para usuarios Administradores.
- **Catálogo Paginado y Filtros Persistentes:** Tabla con paginación, contador de resultados, filtros por categoría (Aerolíneas, Hoteles, Mayoristas, Traslados, Asistencia y Otros) y buscador por nombre o contacto que mantiene el estado al recargar o navegar hacia atrás.
- **Alta, Edición y Baja Segura:** Gestión completa de proveedores con protección referencial (impide eliminar proveedores ya utilizados en cotizaciones o movimientos financieros).
- **Prevención de Duplicados:** Restricción de creación exclusiva para administradores, manteniendo la búsqueda y selección libre para vendedores.

---

### **3. Desglose de Horas**

Aplicando una tarifa preferencial de cliente habitual sobre la tarifa estándar del presupuesto inicial:

| Ítem      | Descripción                                                                | Horas       |
| :-------- | :------------------------------------------------------------------------- | :---------- |
| 1         | Carga múltiple de servicios, selector IATA, pagos por proveedor y compatibilidad | 2.5         |
| 2         | Rediseño de vista de cotización, botones rápidos y formato de PDF          | 1           |
| 3         | Módulo de Administración de Proveedores (CRUD, roles, filtros y seguridad) | 1.5         |
| 4         | Pruebas de regresión, migración y despliegue a producción                  | 1           |
| **TOTAL** |                                                                            | **6 horas** |

---

### **4. Inversión Total**

- **Horas Totales:** 6 horas
- **Tarifa por Hora:** $15 USD _(tarifa preferencial — 25% de descuento sobre la tarifa habitual de $20 USD)_
- **Inversión Total:** **$90 USD**

---

### **5. Condiciones Comerciales**

- **Forma de Pago:** Pago único del 100% ($90 USD).
- **Estado:** Funcionalidades ya desarrolladas, probadas y desplegadas en producción.
- **Garantía:** Cobertura sobre errores de programación derivados de esta actualización.

---

**Diego Nelson**
diegonelson@3lineas.com
