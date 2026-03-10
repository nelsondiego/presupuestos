# Diseño de Base de Datos - Agencia Tótem

**Tecnología:** Cloudflare D1 (SQLite)
**ORM:** Drizzle ORM

Este documento describe el esquema de base de datos relacional diseñado para soportar los procesos operativos de la agencia.

---

## Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    %% Relaciones
    User ||--o{ Quote : creates
    Customer ||--o{ Quote : requests
    Customer ||--o{ CustomerDocument : has
    Quote ||--|{ QuoteItem : contains
    Quote ||--|| File : becomes
    File ||--o{ Transaction : generates
    Supplier ||--o{ QuoteItem : provides
    Supplier ||--o{ Transaction : receives_payment

    %% Definición de Tablas
    User {
        int id PK
        string name
        string email
        string role "admin, agent"
        date created_at
    }

    Customer {
        int id PK
        string first_name
        string last_name
        string dni
        string passport_number
        date passport_expiry
        string email
        string phone
        text notes
        date created_at
    }

    CustomerDocument {
        int id PK
        int customer_id FK
        string type "passport, visa, dni"
        string file_url "R2 URL"
        date expiry_date
        date uploaded_at
    }

    Quote {
        int id PK
        int customer_id FK
        int user_id FK
        string status "draft, sent, won, lost"
        float total_amount
        string currency "USD, ARS"
        date created_at
        date valid_until
        text internal_notes
    }

    QuoteItem {
        int id PK
        int quote_id FK
        int supplier_id FK
        string type "flight, hotel, transfer, assistance"
        string description
        float cost_price
        float sales_price
    }

    File {
        int id PK
        int quote_id FK "Unique - 1:1 with Quote"
        string status "in_process, confirmed, closed"
        date start_date
        date end_date
        float profit_amount
        date created_at
    }

    Supplier {
        int id PK
        string name
        string contact_info
        string category "airline, hotel, wholesaler"
    }

    Transaction {
        int id PK
        int file_id FK
        int supplier_id FK "Nullable (only for outcomes)"
        string type "income, outcome"
        float amount
        string currency "USD, ARS"
        date due_date
        string status "pending, paid"
        string description
        date created_at
    }
```

---

## Diccionario de Datos

### 1. User (Usuarios)
Usuarios internos del sistema (Agentes de viaje y Administradores).
*   `role`: Define permisos. `admin` tiene acceso total, `agent` opera el día a día.

### 2. Customer (Pasajeros)
Entidad central. Almacena la información de los clientes.
*   `passport_expiry`: Campo crítico para el sistema de alertas.
*   `notes`: Espacio libre para preferencias (comida, asientos, etc.).

### 3. CustomerDocument (Documentación)
Almacena referencias a los archivos físicos digitalizados.
*   `file_url`: URL pública/firmada del archivo alojado en **Cloudflare R2**.
*   `expiry_date`: Fecha específica de vencimiento de ese documento (independiente del pasaporte principal, ej. Visas).

### 4. Quote (Cotizaciones)
Cabecera de una propuesta comercial.
*   `status`:
    *   `draft`: Borrador, no enviada.
    *   `sent`: Enviada al cliente (PDF generado).
    *   `won`: Venta cerrada (Genera un `File`).
    *   `lost`: El cliente no compró.
*   `valid_until`: Fecha límite de validez de los precios (crítico por fluctuación de vuelos).

### 5. QuoteItem (Ítems de Cotización)
Detalle línea por línea de la cotización. Permite saber el margen real por servicio.
*   `supplier_id`: Quién provee este servicio específico.
*   `cost_price`: Cuánto le cuesta a la agencia (Neto).
*   `sales_price`: A cuánto se le vende al pasajero (Venta).
*   **Margen:** Se calcula como `sales_price - cost_price`.

### 6. File (Expedientes)
Representa un "Viaje Confirmado". Se crea automáticamente cuando una `Quote` pasa a estado `won`.
*   Agrupa toda la operación logística y financiera post-venta.
*   `profit_amount`: Campo calculado o actualizado periódicamente con la ganancia real final.

### 7. Supplier (Proveedores)
Base de datos de operadores mayoristas, aerolíneas, hoteles, etc.
*   Necesario para asignar los costos y saber a quién pagar.

### 8. Transaction (Movimientos Financieros)
Registro de flujo de caja (Cash Flow).
*   **Ingresos (`type: income`):** Pagos del `Customer` a la agencia.
*   **Egresos (`type: outcome`):** Pagos de la agencia al `Supplier`.
*   `file_id`: Vincula el movimiento a un viaje específico para calcular rentabilidad.
*   `due_date`: Fecha de vencimiento del pago (para el calendario de pagos).
