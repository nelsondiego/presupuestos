Para la unidad de negocio de **Expreso Tomas**, el objetivo es transformar un proceso que hoy es manual, lento y "por WhatsApp", en un embudo de ventas corporativo e institucional automatizado.

Aquí tienes las features específicas de la **web-tomas** y su integración con la **API (Gemini + Drizzle)**:

---

## 1. Cotizador Inteligente (Smart Lead Capture)

En lugar de un formulario estático, es una interfaz guiada que recopila datos críticos para que la IA pueda trabajar:

- **Selector de Tipo de Evento:** (Escolar, Traslado Corporativo, Evento Social, Turismo Privado). Esto define el "perfil de riesgo y tarifa".
- **Geocodificación con Google Maps:** El cliente ingresa origen y destino; el sistema calcula automáticamente la distancia () y el tiempo estimado.
- **Detalles de Carga:** Cantidad de pasajeros, tipo de unidad preferida (Sprinter o Micro) y si requiere chofer con pernocte.
- **Carga de Datos Fiscales:** Espacio para CUIT/Razón Social para agilizar la futura facturación.

---

## 2. Motor de Precios con Gemini 3 Flash

Esta es la feature que elimina tu trabajo administrativo:

- **Análisis de Cliente:** Gemini recibe la solicitud y aplica lógica de negocio:
- _Si es Escuela:_ Aplica tarifa con descuento social y verifica fechas de temporada baja.
- _Si es Empresa:_ Aplica tarifa corporativa con margen premium.

- **Cálculo de Viáticos:** La IA estima costos de peajes y comidas del chofer según la ruta detectada.
- **Generación de "Draft" de Presupuesto:** Crea un PDF proforma automático que queda en estado "Pendiente de Aprobación" en tu panel de Admin.

---

## 3. Panel de Confirmación y Pago (Client-Side)

Una vez que aprobás el precio en el Admin, el cliente accede a una URL única:

- **Aceptación de Presupuesto:** Botón legal para aceptar términos, condiciones y políticas de cancelación.
- **Pasarela de Pago Total:** Opción de pagar el **100% online** para congelar la fecha (vía tarjeta, transferencia o billetera virtual).
- **Gestión de Comprobantes:** El cliente puede descargar su factura o recibo de reserva directamente desde la web sin pedírtelo por mail.

---

## 4. Calendario de Disponibilidad Dinámica

- **Bloqueo Automático:** Al confirmarse el pago, la unidad se marca como "Ocupada" en el **Durable Object** de la flota.
- **Sincronización Multi-Marca:** Evita que un micro que se acaba de alquilar en Expreso Tomas pueda ser vendido para un viaje de Voodoo Travel en la misma fecha.
- **Visualización de Unidades:** Galería de fotos reales de la flota disponible (R2) para que el cliente vea exactamente qué vehículo está alquilando.

---

## 5. Seguimiento Post-Venta

- **Datos del Chofer:** 24 horas antes del servicio, la web muestra al cliente el nombre, foto y teléfono del chofer asignado (datos traídos de la DB).
- **Notificación de Inicio:** El cliente puede ver en la web cuando el chofer inició el servicio y por dónde viene (vía GPS del **Durable Object**).

---

## 6. Feedback y Re-Venta

- **Encuesta de Satisfacción:** Una vez finalizado el servicio (detectado por el GPS al volver a base), Gemini envía un link para calificar el servicio.
- **CRM de Alquileres:** El sistema guarda el historial. Si una empresa alquila todos los años para la misma fecha, Gemini le envía un aviso preventivo 30 días antes con una oferta especial.

---

### Beneficio Operativo Final

| Proceso Viejo                                                | Proceso con Expreso Tomas App                                |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| El cliente manda WhatsApp "Hola, ¿cuánto sale a Corrientes?" | El cliente completa el formulario y recibe el OK en minutos. |
| El dueño busca en Google Maps y calcula a mano.              | **Gemini** calcula km, peajes y sugiere el precio.           |
| El dueño anota en un cuaderno o Excel el viaje.              | El **Durable Object** bloquea la unidad automáticamente.     |
| El cliente debe avisar que ya transfirió la seña.            | La **API** detecta el pago y confirma la reserva sola.       |

¿Te gustaría que definamos ahora las features de **Voodoo Travel**, específicamente cómo Gemini maneja la gestión de las cuotas y los vencimientos?
