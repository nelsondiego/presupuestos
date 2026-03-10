La **App de Choferes** es el punto de contacto crítico entre el mundo físico y digital. Al ser **Offline-First**, garantiza que la operación no se detenga en la ruta, y al estar integrada con el **Scanner USB-OTG**, profesionaliza el ascenso de pasajeros.

Aquí tienes las features detalladas:

---

## 1. Módulo de Autenticación y Despacho

- **Login por Legajo/Pin:** Acceso rápido para el chofer asignado.
- **Selección de Servicio:** El chofer elige qué está por iniciar:
- _Línea (Bermejo Bus)_: Selecciona horario y sentido (Ej: Resistencia -> Las Palmas).
- _Turismo (Voodoo)_: Selecciona el evento asignado.
- _Alquiler (Tomas)_: Selecciona el servicio de alquiler aprobado.

- **Sincronización de Salida:** Descarga automática de la lista de pasajeros y tokens de validación de **D1** a la base local **SQLite** (vía API Hono).

---

## 2. Validación de Pasajeros (Scanner Mode)

Esta es la feature principal, optimizada para velocidad:

- **Integración con Scanner USB-OTG:** La App escucha el evento del lector físico. No requiere abrir la cámara.
- **Validación Offline:** Cruza el QR escaneado con la base local instantáneamente.
- **Feedback Visual y Sonoro:**
- **Verde + Bip:** Pasajero autorizado.
- **Rojo + Alerta:** "Ticket ya usado", "Viaje Incorrecto" o "Saldo Pendiente" (en el caso de Voodoo).

- **Contador en Tiempo Real:** Muestra `Pasajeros a bordo / Capacidad total` de la unidad.

---

## 3. Venta a Bordo (Anti-Efectivo)

Para pasajeros que suben en paradas intermedias sin ticket previo:

- **Generación de QR Interoperable:** El chofer selecciona el destino, la App genera un QR dinámico en pantalla.
- **Cobro Digital:** El pasajero escanea con su billetera virtual (Mercado Pago, MODO, etc.).
- **Emisión de Comprobante:** Registro de la venta en la memoria local para ser sincronizada luego con el **Durable Object**.

---

## 4. Telemetría y Estado de Unidad (GPS Live)

- **Emisor de Ubicación:** Envía coordenadas GPS cada X segundos mediante **WebSockets** al **Durable Object** en Cloudflare (cuando hay señal).
- **Estado de Tráfico/Demoras:** Botón rápido para informar: _"Corte de ruta"_, _"Desvío"_ o _"Pinchadura"_. Esto actualiza automáticamente el mapa en `web-bermejo`.

---

## 5. Módulo de Gastos y Auditoría (IA Gemini)

- **Registro de Combustible:**
- Captura de foto del ticket de la estación de servicio.
- Ingreso de Kilometraje actual.
- Envío a **R2** (en background). Gemini en la API procesará la imagen para extraer litros y precio.

- **Registro de Peajes/Varios:** Carga de fotos de comprobantes de gastos en ruta.

---

## 6. Hoja de Ruta Digital

- **Lista de Ascenso:** Listado de pasajeros que deben subir en cada localidad/parada.
- **Contacto de Emergencia:** Botón de llamada directa a la base (Vedia 474) o servicios de emergencia.
- **Cierre de Turno:** Resumen final del viaje: Total pasajeros, total ventas digitales y total km. Sincronización final forzada al detectar Wi-Fi en base.

---

### Especificaciones Técnicas de la App:

| Feature                | Tecnología                                                            |
| ---------------------- | --------------------------------------------------------------------- |
| **Persistencia Local** | SQLite (Estructura espejo de D1 para validación).                     |
| **Comunicación**       | tRPC (Query/Mutation) y WebSockets (para el GPS al DO).               |
| **Hardware**           | Soporte para `HID Keyboard Device` (Scanner USB).                     |
| **Sincronización**     | `Background Sync API` para subir datos de R2 y D1 al recuperar señal. |

**¿Te gustaría que definamos ahora la lógica de "Sincronización Diferida" (cómo la App decide qué datos enviar primero al recuperar señal)?**
