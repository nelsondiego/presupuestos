# Presupuesto: Sistema de Gestión Interna (MVP)

**Cliente**: Bruno Peroni (Agencia Tótem)
**Fecha**: 4 de febrero de 2026

---

### **Sistema de Gestión Operativa para Agencia de Viajes (MVP Interno)**

### **1. Introducción: Foco en la Eficiencia Interna**

Esta propuesta presenta una versión optimizada y esencial del sistema de gestión para **Agencia Tótem**, enfocada exclusivamente en resolver los problemas operativos internos críticos.

El objetivo es eliminar el uso de planillas de cálculo, centralizar la información de clientes y finanzas, y agilizar el proceso de cotización, **prescindiendo del sitio web público y funciones complejas de cara al usuario final** para reducir significativamente la inversión inicial.

### **2. Alcance del Proyecto (Funcionalidades Fundamentales)**

El sistema será una aplicación web de uso interno (Intranet) accesible solo por el equipo de la agencia.

#### **A. Módulo de Gestión de Clientes (CRM)**

_Reemplazo directo de la "Base de Datos" en Excel._

- **Ficha de Pasajero:** Registro centralizado de datos personales (Pasaportes, DNI, Fechas de nacimiento).
- **Gestión Documental:** Carga simple de fotos/PDFs de pasaportes en la nube (Cloudflare R2) para acceso rápido.
- **Historial Básico:** Visualización rápida de viajes pasados del cliente.
- **Alertas de Vencimiento:** Notificación visual sobre pasaportes próximos a vencer.

#### **B. Módulo de Ventas y Cotizaciones (Interno)**

_Herramienta para agilizar el armado de propuestas._

- **Cotizador Manual Estructurado:** Formulario para cargar costos de aéreos, hoteles y servicios, y calcular el precio de venta final aplicando márgenes definidos.
- **Generación de PDF:** Exportación de la cotización a un documento PDF limpio y profesional para enviar por WhatsApp/Mail manualmente.
- **Estados de Venta:** Tablero simple para ver en qué estado está cada cliente (A cotizar, Cotizado, Cerrado).

#### **C. Módulo Administrativo y Financiero**

_Control real de ingresos y egresos._

- **Registro de Operaciones:** Carga de ventas concretadas.
- **Cálculo de Rentabilidad (Profit):** Desglose automático de [Precio Venta - Costo Proveedor = Ganancia Neta].
- **Calendario de Pagos:** Listado de fechas de pago a proveedores y cobros pendientes a clientes.

### **3. Tecnología Utilizada**

Mantendremos la arquitectura moderna para asegurar velocidad y bajos costos fijos de mantenimiento, pero sin los componentes de la web pública.

- **Frontend/Backend:** Next.js 15 (App Router).
- **Base de Datos:** Cloudflare D1 (SQLite) - Costo casi nulo.
- **Almacenamiento:** Cloudflare R2 - Para documentos.
- **Infraestructura:** Cloudflare Workers (Serverless).

### **4. Plan de Trabajo Simplificado**

1.  **Configuración y Base de Datos:** Setup del proyecto y esquema de datos.
2.  **Desarrollo CRM:** Altas, bajas y modificaciones de clientes y documentos.
3.  **Desarrollo Cotizador y Finanzas:** Lógica de precios, generación de PDF y reportes financieros básicos.
4.  **Despliegue y Pruebas:** Puesta en producción y verificación.

### **5. Estimación de Tiempos y Costos (Reducido)**

Al eliminar el sitio web público, las integraciones complejas de IA y la automatización de marketing, reducimos drásticamente las horas de desarrollo.

| Fase      | Descripción                          | Horas Estimadas |
| :-------- | :----------------------------------- | :-------------- |
| 1         | Setup Inicial, Auth y Base de Datos  | 25              |
| 2         | Módulo CRM y Documentos              | 30              |
| 3         | Módulo Ventas (Cotizador) y Finanzas | 45              |
| 4         | Testing y Despliegue                 | 10              |
| **TOTAL** |                                      | **110 horas**   |

### **6. Inversión Total**

- **Horas Totales:** 110 horas
- **Tarifa por Hora:** $20 USD
- **Inversión Total:** **$2,200 USD**
  _(Reducción del 54% respecto al presupuesto original de $4,800)_

### **7. Condiciones Comerciales**

- **Forma de Pago:** 50% al inicio y 50% contra entrega.
- **Plazo de Entrega:** Aproximadamente 5 a 6 semanas.
- **Garantía:** 3 meses de soporte sobre errores de programación.

---

**Diego Nelson**
diegonelson@3lineas.com
