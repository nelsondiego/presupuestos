El **Dashboard General (`web-admin`)** es el panel de control central desde donde supervisas las tres marcas. Está diseñado para ser un **Centro de Mando** que prioriza la toma de decisiones basada en datos reales, eliminando la necesidad de llamadas o mensajes de WhatsApp.

Aquí tienes las features detalladas desglosadas por módulos:

---

## 1. Monitor de Flota en Tiempo Real (GPS Hub)

Gracias a los **Durable Objects**, esta sección es una vista viva de la calle.

- **Mapa Global:** Visualización de todas las unidades (Sprinters, Minibuses, Doble Piso) moviéndose en tiempo real.
- **Telemetría por Unidad:** Al cliquear un micro, ves: velocidad actual, chofer asignado, cantidad de pasajeros a bordo y nivel de cumplimiento del horario (si es línea).
- **Alertas de Desvío:** Notificación automática si una unidad se sale de la ruta programada o se detiene por más de X minutos en un lugar no previsto.

---

## 2. Centro de Presupuestos IA (Expreso Tomas)

El lugar donde Gemini 3 Flash te ahorra el trabajo administrativo.

- **Bandeja de Entrada de Solicitudes:** Listado de pedidos de presupuesto entrantes.
- **Asistente de Cotización Gemini:** Cada pedido incluye una "Sugerencia de la IA" que detalla:
- Costo estimado de operación (KM + Combustible + Viáticos).
- Precio sugerido según el perfil del cliente (Jardín, Empresa, Particular).

- **Editor y Despachador:** Botón para ajustar el precio final y enviar el link de pago al cliente con un clic.
- **Tracking de Conversión:** Gráfico que muestra cuántos presupuestos se enviaron vs. cuántos se pagaron.

---

## 3. Control de Recaudación y Finanzas (Cero Efectivo)

Sustituye la planilla de Excel y el arqueo de caja manual.

- **Ingresos Consolidados:** Reporte diario/semanal de ventas desglosado por:
- Marca (Bermejo, Voodoo, Tomas).
- Pasarela de Pago (Mercado Pago, Tarjetas, Transferencias).

- **Conciliación Automática:** El sistema cruza las ventas registradas en **D1** con los ingresos reportados por la API de pagos.
- **Gestor de Morosos (Voodoo):** Listado de pasajeros con cuotas pendientes. Botón para enviar recordatorios de pago masivos (vía mail/notificación interna).

---

## 4. Auditoría de Gastos con IA (Módulo R2)

Aquí es donde controlas que no haya fugas de dinero.

- **Panel de Tickets de Combustible:** Galería de fotos enviadas por los choferes desde la App.
- **Validación Gemini:** La IA marca en **Rojo** los tickets sospechosos:
- Si los litros cargados no coinciden con los KM recorridos por GPS.
- Si el ticket es de una fecha distinta o una estación no autorizada.

- **Reporte de Rentabilidad por Unidad:** Cálculo neto de cuánto dinero generó cada micro restando sus gastos operativos.

---

## 5. Calendario Maestro de Operaciones

El motor que evita el solapamiento de servicios.

- **Grilla de Disponibilidad:** Vista estilo "Gantt" de todas las unidades.
- **Asignación de Servicios:** Arrastrar y soltar una unidad a un viaje de Voodoo o a un alquiler de Tomas. El sistema bloquea automáticamente esa unidad para que no aparezca disponible en el cotizador.
- **Mantenimiento Preventivo:** Alertas para sacar unidades de servicio por cambio de aceite, cubiertas o técnica (VTV).

---

## 6. Configuración y Soporte IA

- **Editor de Horarios (Bermejo Bus):** Cambiar frecuencias o paradas que se reflejan al instante en la web del cliente.
- **Knowledge Base para Gemini:** Espacio para cargar PDFs o textos con "Reglas de la Empresa" para que el chatbot de las webs responda siempre alineado a tu política.
- **Logs de Choferes:** Historial de inicios de sesión, ventas en ruta y reportes de incidentes.

---

### Resumen Técnico para el Dueño

| Feature                | Tecnología Detrás            | Beneficio                                        |
| ---------------------- | ---------------------------- | ------------------------------------------------ |
| **Mapa Vivo**          | Durable Objects + WebSockets | Información sin delay.                           |
| **Precios IA**         | Gemini 3 Flash               | Cotización en segundos, no horas.                |
| **Control de Gastos**  | Gemini + R2 + Drizzle        | Detectás robos o excesos de consumo al instante. |
| **Seguridad de Datos** | Service Bindings             | Nadie externo puede acceder a tu Dashboard.      |

Este Dashboard es tu **única fuente de verdad**. Si no está en el Dashboard, no pasó.

**¿Querés que definamos qué métricas (KPIs) te gustaría ver primero apenas abrís la App de Admin (ej: Total recaudado hoy, micros en ruta, presupuestos pendientes)?**
