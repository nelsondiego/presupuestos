Para **Bermejo Bus** (Línea Interurbana), el enfoque principal es la **eficiencia masiva** y la **reducción de la incertidumbre** del pasajero. La idea es que la plataforma funcione como una "estación de autogestión" que elimine las filas en boletería y las llamadas preguntando "por dónde viene el micro".

Aquí tienes las features detalladas de la **web-bermejo** (Next.js Worker):

---

## 1. Buscador de Trayectos e Interconectividad

- **Selección de Tramos:** Filtro dinámico por Origen/Destino (ej. Resistencia - Las Palmas - La Leonesa - Vedia).
- **Grilla de Horarios SSR:** Carga instantánea de las próximas salidas. Next.js renderiza los horarios según el día de la semana (Lunes-Viernes vs. Sábados/Domingos/Feriados).
- **Disponibilidad en Tiempo Real:** Integración con la base de datos **D1** para mostrar cuántos asientos quedan libres en cada servicio antes de que el usuario haga clic.

---

## 2. Mapa "Bus-Live" (Seguimiento Real-Time)

Esta es la feature estrella para eliminar consultas por WhatsApp:

- **Visualización GPS:** Conexión directa mediante tRPC al **Durable Object** de la unidad asignada al servicio. El pasajero ve el icono del micro moviéndose sobre el mapa.
- **Tiempo Estimado de Arribo (ETA):** Basado en la posición actual y la velocidad reportada por la App del Chofer, el sistema estima cuántos minutos faltan para que llegue a la parada del usuario.
- **Alertas de Servicio:** Banner informativo sobre retrasos, desvíos por lluvia o cortes de ruta, gestionado desde el Panel de Admin.

---

## 3. Venta Express y Ticket Digital

- **Selección de Asiento:** Mapa interactivo del colectivo (Sprinter vs. Unidades mayores) para elegir ubicación.
- **Pasarela de Pago Integrada:** Pago del 100% del pasaje con confirmación inmediata.
- **Ticket QR Dinámico:** Al finalizar la compra, el sistema genera un QR único almacenado en **D1**.
- _Anti-Fraude:_ El QR contiene un token firmado que solo la App del Chofer puede validar localmente.

- **Opción "Subo y Pago":** Información sobre el **QR de Pago a bordo** para aquellos que no compraron online, fomentando el uso de billeteras virtuales sobre el efectivo.

---

## 4. Asistente de Viaje Gemini (IA Contextual)

Un widget de chat inteligente que no solo responde texto, sino que consulta datos:

- **Consulta de Frecuencias:** _"¿Cuál es el último micro que sale hoy a Vedia?"_. Gemini consulta los horarios en D1 y responde.
- **Estado de Unidad:** _"¿Por dónde viene el que salió a las 18:00?"_. Gemini consulta el **Durable Object** y responde con la ubicación exacta (ej: "Está pasando por el control de Gendarmería").
- **Políticas de Equipaje/Precios:** Responde dudas sobre costos de bultos o viajes con mascotas basándose en la base de conocimiento cargada.

---

## 5. Portal de Boletería (Punto de Venta Físico)

Una sección especial de la web (protegida por login) para los empleados en las terminales:

- **Emisión Rápida:** Interfaz optimizada para vender pasajes en ventanilla en segundos.
- **Cobro Híbrido:** Permite registrar pagos en efectivo en la terminal, pero emite el mismo **Ticket QR digital** que llega al celular del pasajero.
- **Cierre de Caja:** Reporte automático de ventas de boletería para la conciliación en el Dashboard General.

---

## 6. Abono Frecuente (Fidelización)

- **Billetera Bermejo:** Opción para que pasajeros recurrentes (docentes, empleados públicos) carguen saldo en la plataforma y compren pasajes con descuento.
- **Gestión de Beneficios:** Validación automática de descuentos para estudiantes o jubilados mediante la subida de certificados que **Gemini** valida (OCR) en segundos.

---

### Impacto en la Operación:

| Antes de la Plataforma                                     | Con Bermejo Bus App                                                  |
| ---------------------------------------------------------- | -------------------------------------------------------------------- |
| El pasajero espera en la ruta sin saber si el micro pasó.  | El pasajero mira el **Mapa Live** y sale a la parada justo a tiempo. |
| El chofer maneja efectivo y da cambio (lento y peligroso). | El pasajero sube, escanea su QR en el **Lector USB** y pasa.         |
| Consultas constantes por WhatsApp sobre horarios.          | El **Asistente Gemini** resuelve el 95% de las dudas en la web.      |

¿Qué te parece este esquema para Bermejo? Si estás conforme, ¿querés que cerremos con los features de **Voodoo Travel** para completar las tres marcas?
