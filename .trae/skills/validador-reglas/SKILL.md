---
name: "validador-reglas"
description: "Valida que los presupuestos generados cumplan con las reglas de negocio, estructura y stack tecnológico del proyecto."
---

# Validador de Reglas del Proyecto

Esta skill sirve para revisar y validar que cualquier contenido generado (especialmente presupuestos) cumpla con las directrices estrictas del proyecto.

## Reglas Obligatorias

### 1. Neuroventas y Comunicación
- **Beneficio Emocional**: Verificar que no se vendan características técnicas sin un beneficio emocional asociado.
- **Dolor/Alivio**: Confirmar que se aborde el "dolor" del cliente y se presente la solución como alivio.
- **Gatillos Mentales**: Buscar uso de Autoridad, Escasez y Contraste.

### 2. Estructura del Documento
El presupuesto DEBE tener este orden exacto:
1.  Encabezado (Cliente, Fecha).
2.  Título de Impacto.
3.  Introducción (Storytelling).
4.  Objetivos Claros.
5.  Impacto Estratégico (Gerencia vs. Usuarios).
6.  Alcance Funcional.
7.  Tecnología.
8.  Plan de Trabajo.
9.  Inversión (Opciones A y B).
10. Cierre y Firma.

### 3. Stack Tecnológico Fijo
Verificar que se proponga SIEMPRE:
- **Framework**: Next.js 16.
- **Infraestructura**: Cloudflare Workers.
- **Base de Datos**: Cloudflare D1 + Drizzle ORM.
- **Almacenamiento**: Cloudflare R2.
- **Estilos**: Tailwind CSS v4.
- **IA**: Google Gemini Flash 3.

### 4. Reglas Comerciales
- **Moneda**: USD.
- **Modelos**: Opción A (Pago único) y Opción B (SaaS/Mensual).
- **Garantía**: 3 meses mínimo.

### 5. Formato
- Markdown limpio.
- Español Neutro/Profesional.

## Instrucciones de Validación
Al revisar un texto, reportar:
- **Cumplimiento**: Si cumple todas las reglas.
- **Desviaciones**: Qué reglas se violaron y sugerencia de corrección.
