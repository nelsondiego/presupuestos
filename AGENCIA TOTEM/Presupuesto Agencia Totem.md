**Presupuesto**

---

**Cliente**: Bruno Peroni (Agencia Tótem)
**Fecha**: 4 de febrero de 2026

---

### **Sistema Integral de Gestión y Ventas para Agencia de Viajes (Tótem)**

### **1. Introducción: Profesionalizando la Gestión Turística**

Presentamos una propuesta para el desarrollo de una plataforma tecnológica a medida para **Agencia Tótem**, diseñada para transformar la gestión operativa actual basada en procesos manuales hacia un ecosistema digital robusto y centralizado. Este sistema no solo reemplazará las planillas de cálculo, sino que potenciará las ventas y la toma de decisiones estratégicas.

La solución se construirá sobre una arquitectura moderna y escalable (**Next.js sobre Cloudflare**), garantizando velocidad, seguridad y disponibilidad global. El núcleo del sistema integrará **Inteligencia Artificial (Gemini Flash 3)** para convertir los datos históricos en oportunidades de venta, ofreciendo análisis predictivos y alertas inteligentes que hoy son imposibles de obtener manualmente.

Esta plataforma está diseñada para crecer junto con la agencia, comenzando con la optimización interna (CRM y Finanzas) y expandiéndose hacia una presencia digital pública efectiva (Catálogo Web).

## **2. Nuestros Objetivos: Eficiencia y Visión de Negocio**

- **Centralizar la Información (CRM):** Eliminar la dispersión de datos. Tener una ficha única por pasajero con todo su historial, documentos y preferencias, accesible en segundos.
- **Optimizar el Proceso de Venta:** Crear un cotizador flexible que se adapte a la volatilidad de precios del mercado (aéreos vs terrestres) y permita generar propuestas profesionales rápidamente.
- **Control Financiero Real (Cash Flow):** Ir más allá del "ingreso/egreso". Implementar un sistema que calcule la rentabilidad real (Profit) por operación, separando costos de proveedores de los cobros al cliente y gestionando vencimientos de pagos.
- **Inteligencia de Negocio (BI):** Dejar de operar por intuición. Utilizar métricas claras y comparativas estacionales para saber qué vender y cuándo.
- **Presencia Web Estratégica:** Disponer de un catálogo online actualizado que sirva como vidriera digital, sin la complejidad operativa de una venta masiva automatizada por el momento.

## **3. Impacto Estratégico y Beneficios**

**Para la Agencia:**

- **Eficiencia Operativa:** Reducción drástica del tiempo administrativo (carga de datos, armado de presupuestos).
- **Fidelización del Cliente:** Anticiparse a las necesidades del cliente (alertas de vencimiento de pasaporte, ofertas basadas en viajes anteriores).
- **Seguridad Financiera:** Control exacto de márgenes de ganancia y fechas de pago a proveedores, evitando errores costosos.
- **Toma de Decisiones Basada en Datos:** Capacidad de comparar temporadas y detectar tendencias de demanda (consultas vs ventas) gracias a la IA.

## **4. Alcance del Proyecto (Esquema Funcional)**

El sistema se dividirá en módulos integrados:

### **A. Módulo de Gestión de Clientes (CRM)**

- **Base de Datos de Pasajeros:** Ficha completa con datos personales, pasaportes y preferencias.
- **Historial de Viajes:** Registro automático de destinos visitados y fechas.
- **Gestión Documental:** Carga de fotos/PDFs de pasaportes y visas en **Cloudflare R2**.
- **Alertas Inteligentes:** Sistema automático que avisa vencimientos de documentación antes de fechas críticas de viaje.

### **B. Módulo de Ventas y Cotizaciones**

- **Cotizador Flexible:** Herramienta para armar paquetes a medida (vuelo + hotel + servicios) con precios dinámicos.
- **Gestión de Estados:** Seguimiento de la venta (Consulta -> Cotizado -> Señado -> Emitido -> Concretado).
- **Integración con WhatsApp:** Generación de resúmenes de cotización formateados para envío rápido.
- **Generación de PDFs:** Creación automática de vouchers y presupuestos formales.

### **C. Módulo Administrativo y Financiero**

- **Estructura de Costos:** Desglose de Precio de Venta vs Costo Neto (Neto + Markup).
- **Cash Flow:** Calendario de pagos (ingresos de clientes) y obligaciones (pagos a operadores/hoteles).
- **Cálculo de Profit:** Reporte de ganancia real por expediente cerrado.

### **D. Módulo de Inteligencia de Negocios (IA & Analytics)**

- **Integración Gemini Flash 3:** Análisis de patrones de consulta y venta.
- **Dashboard de Métricas:** Comparativas interanuales (Ej: Enero 2025 vs Enero 2026).
- **Análisis de Demanda:** Registro de "Consultas No Concretadas" para identificar destinos potenciales.

### **E. Sitio Web (Catálogo Digital)**

- **Vidriera de Destinos:** Listado de paquetes y destinos destacados administrables desde el panel.
- **Sincronización:** Los productos cargados en el sistema interno se publican en la web con un clic.
- **Diseño Responsive:** Optimizado para móviles.

### **Infraestructura Tecnológica**

- **Cloudflare D1:** Base de datos SQL distribuida en el borde (Edge) para mínima latencia.
- **Cloudflare R2:** Almacenamiento económico y rápido para imágenes y documentos.
- **Serverless:** Sin servidores que mantener, escalado automático.

## **5. Tecnología Utilizada: Stack Moderno y Escalable**

Utilizaremos las tecnologías más avanzadas del ecosistema JavaScript/TypeScript:

- **Frontend & Backend:** Next.js 15 (App Router) - Ejecutándose con Server-Side Rendering (SSR) directamente en Cloudflare Workers (Edge).
- **Base de Datos:** Cloudflare D1 (SQLite) - Rendimiento extremo y bajo costo.
- **ORM:** Drizzle ORM - Para una interacción segura y tipada con la base de datos.
- **Almacenamiento:** Cloudflare R2 - Para guardar pasaportes, vouchers e imágenes de destinos.
- **Inteligencia Artificial:** Google Gemini Flash 3 - Para el procesamiento de datos y generación de insights.
- **Estilos & UI:** Tailwind CSS v4 + shadcn/ui - Componentes de diseño profesionales, accesibles y altamente personalizables.
- **Despliegue:** Cloudflare Workers - Infraestructura serverless global optimizada para Next.js en el Edge.

## **6. Fases del Proyecto: Plan de Trabajo**

1.  **Fase 1: Análisis y Diseño de Datos:** Definición del esquema de base de datos (Drizzle) y flujos de usuario.
2.  **Fase 2: Desarrollo del Núcleo (Core):** Configuración del proyecto, autenticación y gestión de usuarios.
3.  **Fase 3: Módulo CRM:** Desarrollo de la gestión de pasajeros y alertas documentales.
4.  **Fase 4: Módulo de Ventas y Finanzas:** Desarrollo del cotizador complejo y lógica financiera (Profit/Cashflow).
5.  **Fase 5: Catálogo Web Público:** Desarrollo del frontend para clientes y su integración con el CMS interno.
6.  **Fase 6: Integración de IA y Métricas:** Implementación de Gemini para reportes y dashboards.
7.  **Fase 7: Pruebas y Migración:** Importación de datos existentes (si es factible) y testing exhaustivo.
8.  **Fase 8: Despliegue y Capacitación:** Puesta en producción y entrenamiento al equipo de Tótem.

## **7. Estimación de Tiempos**

Estimación ajustada considerando el tamaño del proyecto y el uso de componentes preconstruidos (shadcn/ui).

| Fase                            | Horas Estimadas (Base) | Contingencia (20%) | Horas Totales |
| :------------------------------ | :--------------------- | :----------------- | :------------ |
| 1. Análisis y Diseño UX/DB      | 25                     | 5                  | 30            |
| 2. Setup Core & Auth            | 20                     | 4                  | 24            |
| 3. Desarrollo CRM & Docs        | 35                     | 7                  | 42            |
| 4. Ventas, Cotizador y Finanzas | 50                     | 10                 | 60            |
| 5. Web Pública (Catálogo)       | 30                     | 6                  | 36            |
| 6. IA (Gemini) & Analytics      | 15                     | 3                  | 18            |
| 7. QA, Testing y Ajustes        | 20                     | 4                  | 24            |
| 8. Despliegue Final             | 5                      | 1                  | 6             |
| **TOTAL**                       | **200**                | **40**             | **240 horas** |

**Tiempo estimado de desarrollo:** 2 a 3 meses.

## **8. Inversión Estimada**

### **Desarrollo Llave en Mano**

Inversión por el desarrollo completo del sistema según el alcance detallado.

- **Horas Totales Estimadas:** 240 horas
- **Tarifa por Hora:** $20 USD
- **Inversión Total:** **$4,800 USD**

## **9. Condiciones Comerciales**

- **Forma de Pago:** 50% al inicio del proyecto y 50% contra entrega final.
- **Moneda:** Dólares estadounidenses (USD) o Pesos Argentinos (ARS) al tipo de cambio oficial vendedor BNA del día de pago.
- **Validez:** 30 días.

## **10. Entregables Finales**

- Código fuente completo (Repositorio Git).
- Acceso administrativo total a la plataforma (Cloudflare).
- Garantía de funcionamiento por 3 meses post-lanzamiento.

---

**Diego Nelson**
diegonelson@3lineas.com
https://3lineas.com
(362) 4770039
