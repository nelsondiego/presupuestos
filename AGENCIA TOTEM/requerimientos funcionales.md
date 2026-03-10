Aquí tienes el informe funcional basado en los requerimientos expresados por Bruno Peroni para su agencia de viajes, **Tótem**.

---

# Informe de Requerimientos Funcionales: Agencia de Viajes Tótem

**Cliente:** Bruno Peroni
**Agencia:** Tótem (Tótem EVT en Instagram)
**Objetivo Principal:** Profesionalizar la gestión de la agencia, migrando de una administración manual en Excel a un sistema de software robusto que centralice datos, ventas y métricas.

### 1. Gestión de Clientes (CRM)

El sistema debe reemplazar la tabla de Excel actual y permitir una gestión detallada de los pasajeros.

- **Base de Datos de Pasajeros:** Almacenamiento estructurado de datos personales (Nombre, Apellido, DNI, Fecha de Nacimiento) que actualmente se cargan manualmente.
- **Historial de Viajes:** El sistema debe registrar el historial del cliente: cuántas veces viajó, a qué destinos y en qué fechas (ej. "Juan Pérez viajó los últimos tres veranos"). Esto es vital para poder ofrecer nuevos paquetes proactivamente.
- **Gestión de Documentación:** Capacidad de cargar datos de pasaportes y fechas de vencimiento.
- **Sistema de Notificaciones:** Alertas automáticas para avisar al cliente sobre vencimientos de pasaportes (ej. avisar en julio si el pasaporte vence antes de un viaje en enero).

### 2. Gestión de Ventas y Cotizaciones

Debido a la naturaleza del negocio, el sistema debe adaptarse a un flujo de venta no estandarizado.

- **Flexibilidad en Cotizaciones:** La agencia no maneja salidas grupales preestablecidas ni stock fijo; las cotizaciones son individuales y "del momento". El sistema debe permitir cotizar viajes a medida.
- **Manejo de Fluctuación de Precios:** El sistema debe contemplar que los precios varían constantemente, especialmente los vuelos, que se congelan por plazos muy cortos, a diferencia de la hotelería que permite congelar precios con mayor anticipación.
- **Canales de Venta:** El sistema debe dar soporte a ventas que se concretan principalmente de forma presencial o por WhatsApp (el canal principal de cierre).

### 3. Administración y Finanzas (Cash Flow)

Se requiere un control exhaustivo de los ingresos y egresos por operación para superar el control básico actual ("entrada y salida").

- **Desglose de Operaciones:** Capacidad para registrar cuánto paga el pasajero y, separadamente, los costos de proveedores (pago al hotel, traslados, asistencia al viajero) para calcular la ganancia real (profit).
- **Control de Pagos:** Seguimiento de los plazos de pago, diferenciando entre pagos inmediatos (vuelos) y pagos diferidos (hotelería hasta 10 días antes del viaje).

### 4. Estadísticas y Métricas (Business Intelligence)

Bruno enfatizó la necesidad de "medir" para dejar de operar basándose solo en la memoria o la intuición.

- **Comparativa Estacional:** Capacidad de comparar el desempeño de ventas entre temporadas (ej. Enero de este año vs. Enero del año anterior) para identificar crecimiento o retroceso.
- **Análisis de Consultas (Demandas):** Registro no solo de lo que se vende, sino de lo que se _consulta_ (ej. destinos muy preguntados aunque no se concreten), para detectar tendencias y enfocar promociones.
- **Identificación de Fortalezas y Debilidades:** Métricas claras para saber qué épocas se vende más y en cuáles se está flojo (meses muertos).

### 5. Consideraciones sobre la Venta Online (Sitio Web)

Si bien se propuso un sitio web, existen limitaciones operativas actuales.

- **Sitio Web como Catálogo:** Se sugiere un sitio para mostrar disponibilidad y mantener la información actualizada, evitando la confusión de posts antiguos en Instagram.
- **Limitación de Venta Masiva:** Bruno aclaró que, al ser una agencia pequeña (2 personas), no tienen capacidad operativa para responder a un volumen masivo de consultas online automatizadas (ej. 20 consultas diarias). El crecimiento hacia la venta online total debe ser paulatino para no perder calidad de atención.

### 6. Próximos Pasos Técnicos

- Se enviará un presupuesto y propuestas visuales antes del viernes.
- Posible incorporación de Inteligencia Artificial para análisis de datos y alertas semanales sobre tendencias de clientes.
