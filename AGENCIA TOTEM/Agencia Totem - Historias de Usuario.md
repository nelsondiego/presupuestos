# Historias de Usuario Detalladas - Agencia de Viajes Tótem (MVP Interno)

Este documento presenta un desglose granular de las Historias de Usuario, diseñado para un equipo de 2 desarrolladores. Cada historia es una unidad de trabajo pequeña y entregable (Atomic User Stories).

---

## Épica 0: Configuración Inicial y DevOps

**Objetivo:** Establecer los cimientos técnicos del proyecto para permitir el desarrollo paralelo.

### US-00-A: Inicialización del Repositorio y Proyecto

**Como** desarrollador,
**Quiero** tener el repositorio de GitHub creado con el stack base (Next.js 15, Shadcn UI, Tailwind),
**Para** que todo el equipo trabaje sobre la misma base.

- **Criterios de Aceptación:**
  - Repositorio creado en GitHub `agencia-totem-mvp`.
  - Proyecto Next.js 15 inicializado con App Router.
  - Tailwind CSS v4 configurado.
  - Shadcn UI instalado con componentes base (Button, Input, Card).
  - Ramas `main` y `dev` protegidas.

### US-00-B: Configuración de Base de Datos (Drizzle + Cloudflare D1)

**Como** desarrollador backend,
**Quiero** tener Drizzle ORM configurado con Cloudflare D1 local y remoto,
**Para** empezar a crear esquemas de tablas.

- **Criterios de Aceptación:**
  - `drizzle-kit` y `drizzle-orm` instalados.
  - Archivo `wrangler.toml` configurado con la base de datos D1.
  - Script `npm run db:generate` y `npm run db:migrate` funcionando.
  - Conexión exitosa a D1 local (miniflare) y remota.

### US-00-C: Configuración de Reglas del Proyecto (Linting & AI)

**Como** líder técnico,
**Quiero** definir las reglas de linter y cursor/windsurf,
**Para** mantener la calidad y consistencia del código.

- **Criterios de Aceptación:**
  - ESLint y Prettier configurados.
  - Archivo `.cursorrules` o instrucciones para el asistente de IA con las convenciones del proyecto (Español, Server Actions, Zod).
  - Definición de estructura de carpetas (`src/app`, `src/components`, `src/lib`).

### US-00-D: Configuración de Cloudflare R2 (Storage)

**Como** desarrollador,
**Quiero** tener un bucket R2 configurado y las credenciales en `.env`,
**Para** poder desarrollar la subida de archivos.

- **Criterios de Aceptación:**
  - Bucket R2 creado en panel de Cloudflare.
  - Variables de entorno `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME` configuradas.
  - Función de utilidad (helper) para subir archivos probada.

---

## Épica 1: Gestión de Pasajeros (CRM)

### US-01: Listado y Búsqueda de Pasajeros

**Como** agente,
**Quiero** ver una lista de todos los pasajeros y poder buscar por nombre o DNI,
**Para** encontrar rápidamente a un cliente sin navegar página por página.

- **Criterios de Aceptación:**
  - Tabla con columnas: Nombre, DNI, Email, Teléfono, Acciones.
  - Barra de búsqueda que filtra en tiempo real (o al dar enter).
  - Paginación (10 resultados por página).

### US-02: Formulario de Alta de Pasajero

**Como** agente,
**Quiero** un formulario para registrar un nuevo pasajero,
**Para** guardarlo en la base de datos.

- **Criterios de Aceptación:**
  - Validación de campos obligatorios (Nombre, Apellido, DNI).
  - Validación de formato de Email.
  - Al guardar, redirigir al detalle del pasajero creado.

### US-03: Edición de Datos de Pasajero

**Como** agente,
**Quiero** poder modificar los datos de contacto o personales de un pasajero,
**Para** corregir errores o actualizar información (ej. cambio de teléfono).

- **Criterios de Aceptación:**
  - El formulario debe venir precargado con los datos actuales.
  - Botón "Guardar Cambios" que actualiza la DB.

### US-04: Subida de Documentos (Backend/Storage)

**Como** sistema,
**Quiero** recibir un archivo, guardarlo en Cloudflare R2 y devolver la URL,
**Para** que el frontend pueda vincularlo a un pasajero.

- **Criterios de Aceptación:**
  - Endpoint/Action que acepte `multipart/form-data`.
  - Validación de tipo de archivo (solo imágenes y PDF).
  - Validación de tamaño máximo (ej. 5MB).

### US-05: Interfaz de Documentos del Pasajero

**Como** agente,
**Quiero** ver los documentos cargados de un pasajero y poder agregar nuevos,
**Para** gestionar sus pasaportes y visas.

- **Criterios de Aceptación:**
  - Lista de documentos existentes con link para abrir/descargar.
  - Botón/Zona de carga para subir nuevos documentos.
  - Campo de fecha de vencimiento manual para cada documento subido.

### US-06: Cálculo y Visualización de Alertas

**Como** agente,
**Quiero** ver un ícono de alerta si un pasaporte vence en menos de 6 meses,
**Para** advertir al pasajero.

- **Criterios de Aceptación:**
  - Lógica que compare `fecha_vencimiento` vs `fecha_actual`.
  - Visualización de alerta roja (< 3 meses) o amarilla (< 6 meses) en la lista de pasajeros.

### US-21: Carga de Foto de Pasaporte de Pasajeros

**Como** agente,
**Quiero** poder cargar y visualizar específicamente la foto de la página principal del pasaporte de los pasajeros,
**Para** verificar que los datos ingresados sean correctos y facilitar la adjunción en reservas internacionales.

- **Criterios de Aceptación:**
  - Opción específica para cargar la "Foto del Pasaporte".
  - Previsualización clara de la imagen cargada para validación de datos.
  - Almacenamiento seguro en el bucket R2 y vinculación al pasajero.

---

## Épica 2: Gestión de Cotizaciones (Ventas)

### US-07: Creación de Cotización (Cabecera)

**Como** agente,
**Quiero** iniciar una cotización seleccionando un cliente y una moneda,
**Para** comenzar el proceso de venta.

- **Criterios de Aceptación:**
  - Buscador de clientes (Select con autocompletado).
  - Selector de Moneda (USD/ARS).
  - Se crea el registro en la DB con estado `Draft`.

### US-08: Agregar Vuelo a Cotización

**Como** agente,
**Quiero** agregar un ítem de tipo "Vuelo" con sus detalles,
**Para** incluir el aéreo en el presupuesto.

- **Criterios de Aceptación:**
  - Campos específicos: Aerolínea, Ruta, Fecha Ida/Vuelta.
  - Campos financieros: Costo Neto, Precio Venta.

### US-09: Agregar Hotel a Cotización

**Como** agente,
**Quiero** agregar un ítem de tipo "Hotel" con sus detalles,
**Para** incluir el alojamiento en el presupuesto.

- **Criterios de Aceptación:**
  - Campos específicos: Nombre Hotel, Tipo Habitación, Check-in/out.
  - Campos financieros: Costo Neto, Precio Venta.

### US-10: Cálculo de Totales de Cotización

**Como** sistema,
**Quiero** sumar automáticamente todos los ítems de una cotización,
**Para** mostrar el total a pagar actualizado.

- **Criterios de Aceptación:**
  - Suma de `precio_venta` de todos los ítems.
  - El total se actualiza en pantalla cada vez que se agrega/borra un ítem.

### US-11: Generación de PDF de Cotización (Diseño)

**Como** agente,
**Quiero** que el sistema genere un PDF con el diseño institucional,
**Para** presentar una propuesta profesional.

- **Criterios de Aceptación:**
  - El PDF debe incluir: Logo, Datos Cliente, Lista de Servicios (descripción y fechas), Total, Notas de Validez.
  - NO debe mostrar los costos netos ni proveedores.

### US-12: Gestión de Estados (Workflow)

**Como** agente,
**Quiero** cambiar el estado de la cotización (Borrador -> Enviada -> Ganada),
**Para** reflejar el progreso de la negociación.

- **Criterios de Aceptación:**
  - Selector de estado visible.
  - Restricción: No se puede editar una cotización "Ganada".

### US-22: Historial de Variaciones de Precios en Cotizaciones

**Como** agente,
**Quiero** poder ver un historial de las variaciones de precios al recotizar un viaje a un cliente,
**Para** saber la diferencia (en monto o porcentaje) respecto al presupuesto enviado anteriormente y gestionar mejor la venta.

- **Criterios de Aceptación:**
  - Al modificar una cotización (ej. de Borrador a Enviada, o viceversa), guardar un registro histórico del precio anterior.
  - Mostrar visualmente la diferencia de precios (aumento o disminución) en monto y/o porcentaje en la interfaz de la cotización.
  - Permitir consultar el historial de montos presupuestados.

---

## Épica 3: Operaciones y Expedientes

### US-13: Creación Automática de Expediente

**Como** sistema,
**Quiero** generar un expediente cuando una cotización pasa a estado "Ganada",
**Para** evitar la doble carga de datos.

- **Criterios de Aceptación:**
  - Trigger: Al actualizar `quote.status = 'won'`, crear registro en `files`.
  - Copiar ID de cliente y ID de cotización.

### US-14: Detalle de Expediente

**Como** agente,
**Quiero** ver una pantalla con el resumen del viaje confirmado,
**Para** gestionar la operación.

- **Criterios de Aceptación:**
  - Mostrar datos del cliente y de la cotización original.
  - Mostrar estado del expediente (`En Proceso`, `Finalizado`).

### US-15: Subida de Vouchers (Operativo)

**Como** agente,
**Quiero** adjuntar los PDFs de confirmación (Vouchers) al expediente,
**Para** centralizar la documentación de viaje.

- **Criterios de Aceptación:**
  - Similar a la subida de documentos de pasajero, pero asociado al `file_id`.
  - Permitir etiquetar el archivo (ej. "Voucher Aéreo", "Voucher Hotel").

---

## Épica 4: Administración y Finanzas

### US-16: Registrar Ingreso (Cobro)

**Como** administrativo,
**Quiero** registrar que el cliente pagó X monto,
**Para** actualizar su cuenta corriente.

- **Criterios de Aceptación:**
  - Formulario: Fecha, Monto, Moneda, Concepto.
  - El sistema suma este monto al "Total Cobrado" del expediente.

### US-17: Registrar Egreso (Pago a Proveedor)

**Como** administrativo,
**Quiero** registrar un pago a un proveedor,
**Para** controlar los costos.

- **Criterios de Aceptación:**
  - Formulario: Fecha, Monto, Moneda, Proveedor (Seleccionable).
  - El sistema suma este monto al "Total Pagado" del expediente.

### US-18: Visualización de Rentabilidad en Tiempo Real

**Como** dueño,
**Quiero** ver el indicador de ganancia (`Profit`) en el expediente,
**Para** saber si la operación es rentable.

- **Criterios de Aceptación:**
  - Calculo: `(Total Cotizado) - (Suma de Egresos reales + Costos estimados pendientes)`.
  - Mostrar monto en verde si es positivo.

### US-19: Listado de Cuentas por Pagar

**Como** administrativo,
**Quiero** una lista de todos los pagos pendientes a proveedores ordenados por fecha,
**Para** evitar vencimientos.

- **Criterios de Aceptación:**
  - Lista filtrada por `tipo = egreso` y `estado = pendiente`.
  - Orden ascendente por `fecha_vencimiento`.

### US-23.1: Vista General de Flujo de Caja (Tablero de Cash Flow)

**Como** administrativo,
**Quiero** ver una pantalla dedicada al Cash Flow con una tabla que muestre entradas, salidas y el concepto de cada movimiento,
**Para** tener un panorama claro y rápido del estado general de la caja de la empresa (debe, haber y saldo).

- **Criterios de Aceptación:**
  - Nueva sección/página "Cash Flow" independiente de los expedientes.
  - Tabla principal con columnas: Fecha, Concepto, Categoría, Ingreso (Haber), Egreso (Debe), Saldo y Acciones.
  - Mostrar un resumen numérico superior con: Total Ingresos, Total Egresos y Saldo Actual del mes en curso.

### US-23.2: Registro Manual de Movimientos de Caja

**Como** administrativo,
**Quiero** un formulario para registrar manualmente movimientos diarios que no están ligados a expedientes (ej. sueldos, comisiones, tarjeta de la agencia),
**Para** mantener actualizada la caja con todos los gastos y entradas operativos.

- **Criterios de Aceptación:**
  - Botón "Nuevo Movimiento" que abre un modal o formulario.
  - Campos obligatorios: Tipo (Ingreso/Egreso), Concepto/Nombre, Monto, Fecha.
  - Campo opcional: Descripción detallada.
  - Al guardar, el movimiento debe impactar automáticamente en el saldo de la Vista General.

### US-23.3: Gestión de Comprobantes en Movimientos

**Como** administrativo,
**Quiero** poder subir una imagen o PDF de un recibo o ticket al momento de registrar un movimiento,
**Para** respaldar el gasto o ingreso y tener la documentación centralizada.

- **Criterios de Aceptación:**
  - En el formulario de "Nuevo Movimiento", incluir un área para arrastrar/subir un archivo (upload).
  - Almacenamiento seguro del comprobante (integración con Cloudflare R2).
  - En la tabla de la vista general, mostrar un ícono (link) si el movimiento tiene un comprobante adjunto, permitiendo visualizarlo o descargarlo.

### US-23.4: Categorización y Filtros de Cash Flow

**Como** administrativo,
**Quiero** poder asignar categorías a los movimientos y filtrarlos por fecha o tipo,
**Para** poder comparar gastos (ej. comisiones vs sueldos) y analizar meses anteriores de forma detallada.

- **Criterios de Aceptación:**
  - Menú desplegable para seleccionar o crear una categoría al registrar un movimiento.
  - Selector de rango de fechas en la pantalla de Cash Flow para ver movimientos y calcular el saldo de meses anteriores.
  - Filtros rápidos para listar solo "Ingresos" o solo "Egresos" en la tabla.

---

## Épica 5: Reportes

### US-20: Dashboard de Ventas

**Como** dueño,
**Quiero** ver un gráfico con la facturación de los últimos 6 meses,
**Para** analizar la tendencia.

- **Criterios de Aceptación:**
  - Consulta a la DB que agrupe ventas (cotizaciones ganadas) por mes.
  - Visualización en gráfico de barras.
