# Especificación de Requerimientos Funcionales - Sistema Integral de Gestión para Federación Médica

## 1. Introducción y Visión General

### 1.1. Filosofía de Diseño y Descripción del Sistema

La plataforma evoluciona de ser un sistema de carga manual y dependiente ("Salud Total") a convertirse en el **"Sistema Operativo Integral de Gestión Médica y Administrativa"**. Se concibe como una solución moderna, automatizada y escalable para la gestión eficiente de la facturación médica, liquidaciones a profesionales y administración operativa de las unidades de negocio (Sanatorio, Casa Central y Emergencias).

El diseño del sistema prioriza la **automatización inteligente**, la eliminación del error humano mediante validaciones predictivas y la transparencia total hacia los profesionales médicos sobre el estado de sus facturaciones.

El sistema unifica la gestión administrativa de múltiples Obras Sociales con un módulo de productividad para el personal y un portal de autogestión para los médicos, facilitando la interacción entre la institución, los profesionales y las entidades financiadoras.

**El sistema integra tecnologías de automatización y predicción de manera transversal en todos sus módulos para agilizar la carga de datos, reducir rechazos y facilitar la toma de decisiones operativas.**

### 1.2. Alcance

El sistema abarca cuatro grandes verticales de gestión:

1.  **Gestión de Facturación y Liquidación Médica:** Automatización del ciclo completo de facturación, desde la admisión hasta la liquidación al profesional, con soporte multi-obra social.
2.  **Gestión Operativa y de Tareas:** Organización y distribución inteligente de tareas entre las distintas sedes (Sanatorio, Casa Central) y seguimiento de productividad del personal.
3.  **Portal del Profesional Médico:** Acceso transparente y en tiempo real al estado de facturación y liquidaciones.
4.  **Gestión del Conocimiento y Capacitación:** Plataforma interna para la formación continua del personal y reducción de la dependencia de proveedores externos.

Además de los módulos transversales:

- **Gestión de Emergencias:** Soporte específico para la nueva unidad de negocio.
- **Reportes y Business Intelligence:** Tableros de control para la toma de decisiones basada en datos.

### 1.3. Modelo de Negocio e Impacto

El sistema busca transformar la eficiencia operativa de la Federación Médica:

- **Reducción de Costos:** Minimización de errores de carga y débitos mediante automatización.
- **Eficiencia Operativa:** Aumento de la productividad del personal mediante objetivos medibles y herramientas ágiles.
- **Transparencia:** Fidelización de los profesionales médicos mediante acceso claro a su información financiera.
- **Servicio Continuo (SLA):** Garantía de actualizaciones tecnológicas constantes, seguridad proactiva y soporte técnico especializado, asegurando que la plataforma nunca quede obsoleta.

---

## 2. Módulo de Facturación y Auditoría Médica

Este módulo es el núcleo del sistema y debe soportar la complejidad de múltiples convenios y nomencladores de forma centralizada.

### 2.1. Automatización de Carga y Admisión

- **Ingreso de Datos Automatizado:** Integración con periféricos (escáneres, lectores de códigos de barras y QR) para la lectura rápida de credenciales, órdenes y bonos.
- **Carga Predictiva:** Sistema inteligente que sugiere códigos de prestación, diagnósticos y profesionales frecuentes basados en el historial y contexto, minimizando el tipeo manual.
- **Validación en Tiempo Real:** Verificación automática de reglas de negocio por Obra Social al momento de la carga para prevenir errores y futuros débitos.

### 2.2. Gestión Multi-Obra Social y Nomencladores

- **Reglas Configurables:** Motor de reglas flexible para gestionar múltiples convenios, Obras Sociales y Prepagas simultáneamente.
- **Gestión Centralizada de Códigos:** ABM (Alta, Baja, Modificación) unificado de códigos de prestaciones, permitiendo actualizaciones masivas o específicas sin depender de proveedores externos.
- **Detección de Cambios:** Alertas ante modificaciones en normas operativas de las Obras Sociales.

### 2.3. Auditoría y Procesamiento

- **Auditoría Pre-Facturación:** Validación automática de inconsistencias (ej. falta de firma, código incompatible con diagnóstico) antes del cierre de facturación.
- **Trazabilidad Total:** Registro detallado de quién cargó, modificó o auditó cada práctica médica.

---

## 3. Módulo de Gestión Operativa y Recursos Humanos

Herramientas para organizar el trabajo interno y medir la eficiencia de los equipos administrativos.

### 3.1. Organización y Distribución de Tareas

- **Gestión Multi-Sede:** Panel unificado para visualizar y asignar tareas específicas para Sanatorio, Casa Central y Emergencias.
- **Workflow de Tareas:** Asignación automática o manual de lotes de facturación, auditoría o reclamos a empleados específicos.
- **Balanceo de Carga:** Visualización de la carga de trabajo por empleado para evitar cuellos de botella.

### 3.2. Medición de Objetivos y Productividad

- **Metas Individuales y Grupales:** Configuración de objetivos de rendimiento (ej. cantidad de trámites procesados por día/hora).
- **Tablero de Control de Desempeño:** Monitoreo en tiempo real del cumplimiento de objetivos por usuario y sector.
- **Incentivos:** Base de datos para cálculo de premios por productividad (si aplica).

### 3.3. Capacitación y Gestión del Conocimiento (LMS)

- **Plataforma de E-Learning Integrada:** Módulo para crear, alojar y distribuir cursos de capacitación sobre normas de facturación y uso del sistema.
- **Funcionalidad "Train-the-Trainer":** Herramientas para que usuarios expertos (Key Users) creen contenido rápido (videos, guías) para capacitar a nuevos ingresos o pares.
- **Base de Conocimiento (Wiki):** Repositorio buscable de normas operativas de Obras Sociales y procedimientos internos, actualizado colaborativamente.

---

## 4. Portal del Profesional Médico

Interfaz web y móvil para que los médicos consulten su actividad y cobros, eliminando la incertidumbre y consultas presenciales.

### 4.1. Transparencia en Liquidaciones

- **Estado de Facturación en Tiempo Real:** Visualización del ciclo de vida de cada práctica presentada (Ingresada, Auditada, Facturada, Cobrada, Liquidada).
- **Detalle de Débitos:** Explicación clara de motivos de débito y estado de refacturaciones.
- **Cuenta Corriente:** Acceso al historial completo de movimientos, pagos y saldos pendientes.

### 4.2. Documentación Digital

- **Liquidaciones Descargables:** Generación automática de comprobantes de liquidación en PDF.
- **Comprobantes Impositivos:** Acceso a retenciones y constancias fiscales.

---

## 5. Módulo de Emergencias

Soporte específico para la nueva unidad de negocio de la institución.

### 5.1. Gestión de Despacho y Atención

- **Registro de Incidentes:** Carga rápida de solicitudes de servicio de emergencia.
- **Integración con Facturación:** Derivación automática de las atenciones de emergencia al circuito de facturación correspondiente según la cobertura del paciente.

---

## 6. Requerimientos Técnicos

### 6.1. Arquitectura y Modelo de Servicio

- **Modelo de Partner Tecnológico (SaaS Gestionado):** La Federación delega la complejidad técnica en el proveedor, quien asume la responsabilidad de la infraestructura, mantenimiento y seguridad. Esto genera una dependencia estratégica positiva, donde el valor radica en la **garantía de evolución continua, actualizaciones automáticas y soporte especializado**, liberando a la Federación de la carga operativa de TI.
- **Web-Based:** Acceso 100% vía navegador web, sin instalaciones complejas en puestos de trabajo, facilitando el uso en múltiples sedes.
- **Interoperabilidad:** APIs abiertas para integración futura con otros sistemas (Laboratorio, Imágenes, ERP Contable).

### 6.2. Infraestructura y Despliegue

- **Alta Disponibilidad:** Arquitectura redundante para garantizar operación 24/7, crítica para Sanatorio y Emergencias.
- **Escalabilidad:** Capacidad de crecimiento horizontal para soportar nuevas unidades de negocio sin degradación de performance.

---

## 7. Requerimientos de Seguridad

### 7.1. Control de Acceso y Auditoría

- **Roles y Permisos Granulares (RBAC):** Definición estricta de qué puede ver y hacer cada perfil (Administrativo, Auditor, Médico, Gerencia).
- **Log de Auditoría Inmutable:** Registro de todas las acciones críticas (quién modificó una facturación, quién autorizó un pago), esencial para el control interno.

### 7.2. Protección de Datos

- **Cumplimiento Normativo:** Adhesión a la Ley de Protección de Datos Personales (LPDP) y estándares de seguridad de la información de salud.
- **Resguardo de Información:** Backups automáticos y encriptación de datos sensibles.

---

## 8. Criterios de Aceptación

### 8.1. Eficiencia y Usabilidad

- **Reducción de Tiempos de Carga:** El proceso de carga de un trámite estándar debe ser al menos un 50% más rápido que en el sistema actual ("Salud Total").
- **Curva de Aprendizaje:** Un usuario nuevo debe poder operar las funciones básicas con menos de 8 horas de capacitación (facilitado por el módulo de LMS).

### 8.2. Performance

- **Respuesta del Sistema:** Tiempos de carga de pantallas inferiores a 2 segundos.
- **Procesamiento Masivo:** Capacidad de procesar cierres de facturación mensuales sin interrumpir la operación diaria.

---

## 9. Entregables del Proyecto

1.  **Código Fuente:** Disponible bajo acuerdo de escaso (software escrow) para garantía de continuidad.
2.  **Servicio de Gestión Integral:** Acceso a la plataforma en modalidad SaaS.
3.  **Documentación Técnica y Funcional:** Manuales de arquitectura, despliegue y usuario.
4.  **Plan de Migración de Datos:** Estrategia segura para migrar la historia clínica y administrativa desde "Salud Total".
5.  **Capacitación Inicial:** Talleres para formadores internos ("Train the Trainer").
