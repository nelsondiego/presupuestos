# GestionNube POS — Informe Funcional

> **Propósito**: Documento de referencia funcional para agentes IA. Describe qué hace la aplicación, sus módulos, features implementadas, flujos de usuario y estado actual.

---

## 1. Descripción del Producto

**GestionNube POS** es un sistema de **Punto de Venta (POS) multi-tenant SaaS** diseñado para comercios minoristas en Argentina. Permite gestionar ventas, inventario, clientes, caja, usuarios y facturación electrónica desde una única plataforma web.

### Propuesta de Valor
- Sistema POS completo accesible desde cualquier navegador
- Multi-empresa: un usuario puede gestionar múltiples comercios
- Control de roles (dueño, gerente, cajero)
- Moneda: Pesos Argentinos (ARS)
- Preparado para integración con ARCA/AFIP (facturación electrónica)
- Preparado para integración con Mercado Pago

---

## 2. Roles y Permisos

El sistema implementa **3 roles** con RBAC:

| Rol | POS | Inventario | Clientes | Caja | Usuarios | Reportes | Config |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Owner** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Manager** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Cashier** | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |

---

## 3. Módulos y Features

### 3.1 🏠 Landing Page (`/`) — ✅ Implementada

Página pública con hero section, CTA "Probar Gratis", y 3 features destacadas (Facturación ARCA, Stock Inteligente, Pagos Integrados).

### 3.2 🔐 Autenticación — ✅ Completa

- **Registro** (`/register`): Crea usuario + tenant personal automáticamente. Rol: owner.
- **Login** (`/login`): Valida credenciales, verifica usuario activo, sesión JWT 7 días.
- **Cambio de contraseña forzado** (`/change-password`): Obligatorio cuando un admin resetea la contraseña.
- **Logout**: Elimina cookie, limpia estado, redirige a login.

### 3.3 📊 Dashboard (`/dashboard`) — ⚠️ Placeholder

3 tarjetas KPI con datos estáticos (Pasajeros Activos, Cotizaciones Pendientes, Ventas del Mes). **Pendiente**: conectar con datos reales.

### 3.4 🛒 Punto de Venta / POS (`/pos`) — ✅ Funcional

Interfaz dividida en dos paneles:

**Panel izquierdo — Catálogo:**
- Barra de búsqueda por nombre, SKU o código de barras
- Grilla de productos clickeables para agregar al carrito

**Panel derecho — Carrito:**
- Lista de ítems con +/- para ajustar cantidades
- Selector de cliente opcional
- Total calculado en tiempo real
- Persistencia en localStorage

**Flujo de cobro:**
1. Armar carrito → Presionar "Cobrar"
2. Seleccionar método de pago (efectivo / mercado_pago / mixto)
3. Confirmar → Se crea venta, se insertan ítems, se descuenta stock
4. **Requisito**: El cajero debe tener una caja abierta para poder vender

**Validaciones:**
- No se agrega producto sin stock
- No se excede el stock disponible
- No se puede vender sin caja abierta

### 3.5 📦 Inventario (`/inventory`) — ✅ CRUD Completo

- **Listado** en tabla (nombre, SKU, barcode, precio costo, precio venta, stock)
- **Crear producto**: SKU único por tenant, barcode opcional, precios en formato ARS
- **Editar producto**: Dialog pre-cargado
- **Precios**: Ingreso en formato argentino → almacenamiento en centavos

**Preparado en DB pero no implementado:**
- Variantes de producto (talle, color) → tabla `variants` existe
- Movimientos de inventario (entradas/salidas/ajustes) → tabla `inventory_transactions` existe
- Alertas de stock bajo, control multidepósito

### 3.6 💰 Caja y Tesorería (`/cash-register`) — ✅ Funcional

- **Abrir caja**: Ingreso de saldo inicial (sugiere saldo final de última caja cerrada)
- **Cerrar caja**: Registrar saldo final
- **Historial**: Tabla con todas las sesiones (estado, saldos, fechas)
- **Regla de negocio**: No se puede vender sin caja abierta

**Pendiente:**
- Movimientos de caja (ingresos/egresos manuales) → tabla `cash_movements` existe
- Diferencias de caja (esperado vs declarado)

### 3.7 👥 Clientes (`/customers`) — ✅ CRUD Completo

- **Listado**, **crear** y **editar** clientes
- Campos: nombre (obligatorio), email, CUIT/DNI, categoría fiscal
- Se pueden asociar a ventas desde el POS

### 3.8 👤 Usuarios (`/users`) — ✅ Completa (solo owner/manager)

- **Listado** con estado activo/inactivo
- **Crear usuario**: Contraseña autogenerada, rol asignable, `mustChangePassword: true`
- **Editar**: Nombre, email, rol
- **Resetear contraseña**: Nueva contraseña aleatoria + forzar cambio en próximo login
- **Activar/Desactivar**: Toggle sin eliminar registro

### 3.9 📈 Reportes (`/reports`) — ⚠️ KPIs Básicos (solo owner/manager)

4 tarjetas KPI implementadas:
- Facturación total (ventas completadas)
- Cantidad total de ventas
- Total de clientes
- Total de productos

**Pendiente**: Gráficos interactivos, filtros por fecha, exportación, productos más vendidos.

### 3.10 ⚙️ Configuración (`/settings`) — ⚠️ Básica (solo owner/manager)

- Editar nombre y CUIT de la empresa

**Pendiente**: Puntos de venta, integraciones de pago, plantillas de impresión, certificados fiscales.

### 3.11 🧾 Facturación ARCA (`/invoices`) — 🚧 Placeholder

Solo muestra UI placeholder. La tabla `invoices` existe en DB con campos: CAE, tipo de factura (A/B/C/M), número, estado.

**Pendiente**: Integración ARCA/AFIP, generación de CAE, impresión, notas de crédito.

### 3.12 💳 Billing SaaS — 🚧 Solo Schema

Tabla `billing_ledgers` en DB (mes, año, total ventas, fee 1%, estado). Sin implementación en UI.

---

## 4. Multi-Tenancy (Multi-Empresa)

- Cada usuario pertenece a uno o más tenants (empresas)
- Al registrarse se crea un tenant personal automáticamente
- **Switcher de tenant** en el header para cambiar entre empresas
- Todos los datos se filtran por el tenant activo en la sesión
- Cada tenant tiene sus propios: productos, ventas, clientes, usuarios, cajas, facturas

---

## 5. Navegación

### Sidebar (filtrada por rol)

| Grupo | Ítem | Ruta | Roles |
|---|---|---|---|
| Principal | Dashboard | `/dashboard` | Todos |
| Principal | Punto de Venta | `/pos` | Todos |
| Operaciones | Inventario | `/inventory` | Todos |
| Operaciones | Caja y Tesorería | `/cash-register` | Todos |
| Operaciones | Facturación | `/invoices` | Todos |
| Gestión | Clientes | `/customers` | Todos |
| Gestión | Usuarios | `/users` | Owner, Manager |
| Gestión | Reportes | `/reports` | Owner, Manager |
| Gestión | Configuración | `/settings` | Owner, Manager |

### Header
- Sidebar toggle, switcher de tenant, toggle de tema (claro/oscuro), menú de usuario

---

## 6. Flujos de Usuario Principales

### Primer uso (Registro → Primera venta)
```
Registro → Crear productos → Abrir caja → Vender en POS
```

### Cajero nuevo
```
Owner crea usuario cajero → Cajero hace login → Cambia contraseña → Abre caja → Vende
```

### Gestión diaria de caja
```
Abrir caja (saldo inicial) → Ventas del día → Cerrar caja (saldo final)
```

---

## 7. Resumen de Estado

| Módulo | Estado | Progreso |
|---|---|---|
| Landing Page | ✅ Completa | 100% |
| Autenticación | ✅ Completa | 100% |
| Gestión de Usuarios | ✅ Completa | 95% |
| Punto de Venta (POS) | ✅ Funcional | 90% |
| Gestión de Clientes | ✅ CRUD completo | 80% |
| Inventario | ✅ CRUD básico | 70% |
| Caja y Tesorería | ✅ Apertura/cierre | 60% |
| Reportes | ⚠️ KPIs básicos | 30% |
| Configuración | ⚠️ Básica | 20% |
| Dashboard | ⚠️ Placeholder | 15% |
| Facturación ARCA | 🚧 Placeholder | 5% |
| Variantes / Mov. inventario / Mov. caja | 🚧 Solo DB | 5% |
| Billing SaaS | 🚧 Solo DB | 5% |
| Integración Mercado Pago | 🚧 No iniciado | 0% |

---

## 8. Datos Clave

| Concepto | Valor |
|---|---|
| **Moneda** | ARS (Peso Argentino) |
| **Formato** | `$1.234,56` (es-AR) |
| **Almacenamiento** | Enteros en centavos |
| **Métodos de pago** | efectivo, mercado_pago, mixto |
| **Estados de venta** | completed, pending, voided |
| **Tipos de factura** | A, B, C, M |
| **Estados de factura** | pending, approved, rejected |
| **Roles** | owner, manager, cashier |
