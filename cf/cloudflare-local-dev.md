# Entorno de Desarrollo Local: Service Bindings y Durable Objects en Cloudflare

Cuando construyes aplicaciones complejas (como un proyecto en Next.js con OpenNext), es una excelente práctica de arquitectura separar responsabilidades en diferentes microservicios. Por ejemplo, puedes tener tu proyecto principal (Worker A) y otro Worker completamente distinto (Worker B) dedicado exclusivamente a manejar **Durable Objects (DO)**, bases de datos, o autenticación.

Para que estos Workers se comuniquen entre sí de manera ultra rápida (en el mismo hilo del servidor), sin latencia de red y sin exponer el servicio B a internet público, Cloudflare utiliza **Service Bindings**.

A continuación, se explica cómo configurar y levantar este entorno en tu máquina local.

---

## 1. Arquitectura del Entorno

- **Worker B (Servicio / DO):** Un proyecto aislado que aloja la lógica pesada o el Durable Object. Exporta métodos públicos que pueden ser llamados por otros.
- **Worker A (Tu App Next.js):** El proyecto principal que se conecta al Worker B a través de una variable de entorno vinculada (Service Binding).

---

## 2. Configurando el Worker Secundario (Worker B)

Primero, configuras el Worker que actuará como servicio. Supongamos que se llama `do-service`.

**`wrangler.jsonc` (Worker B)**

```json
{
  "name": "do-service",
  "main": "./src/index.ts"
}
```

**`src/index.ts` (Worker B)**
Puedes exponer métodos directamente usando **RPC** (Remote Procedure Call) extendiendo `WorkerEntrypoint`:

```typescript
import { WorkerEntrypoint } from "cloudflare:workers";

export default class DoService extends WorkerEntrypoint {
  // Un método público que el Worker A podrá llamar directamente
  async processData(data: any) {
    // Aquí podrías interactuar con tu Durable Object localmente
    return { success: true, processed: data };
  }

  // fetch es requerido por ahora, aunque devuelvas 404 si solo usas RPC
  async fetch() {
    return new Response("Not found", { status: 404 });
  }
}
```

---

## 3. Configurando el Worker Principal (Worker A)

En tu proyecto principal, debes declarar explícitamente que tienes permiso para hablar con el `do-service`.

**`wrangler.jsonc` (Worker A)**

```json
{
  "name": "totem-agency",
  "services": [
    {
      "binding": "DO_SERVICE",
      "service": "do-service"
    }
  ]
}
```

**Llamando al servicio desde tu código (Next.js / Worker A)**

```typescript
// Gracias a RPC, llamas al método como si fuera una clase local
const result = await env.DO_SERVICE.processData({ id: 123 });
```

---

## 4. Ejecución en Local (El secreto de `wrangler dev`)

El soporte local para Service Bindings funciona de manera automática, pero **requiere que ejecutes una instancia separada de Wrangler para cada Worker en distintas terminales**.

**Paso 1:** Abre tu primera terminal, navega a la carpeta del Worker secundario y levántalo.

```bash
cd path/to/do-service
npx wrangler dev
```

**Paso 2:** Abre una **segunda terminal**, navega a tu proyecto principal y levántalo.

```bash
cd path/to/totem-agency
npx wrangler dev
```

### ¿Cómo saber si funcionó?

Al iniciar el Worker A (en la segunda terminal), Wrangler escaneará los procesos locales buscando el Worker B. En la consola verás un mensaje confirmando la conexión:

```text
Your worker has access to the following bindings:
- Services:
  - DO_SERVICE: do-service [connected]
```

Si por alguna razón olvidaste levantar la primera terminal, Wrangler te avisará que no está conectado:

```text
  - DO_SERVICE: do-service [not connected]
```

---

## Notas Importantes sobre el Desarrollo Local

1. **Asincronía Obligatoria:** La API de Service Bindings es asíncrona. Siempre debes usar `await` al llamar a métodos del Worker B. Si no lo haces, el Worker B se terminará prematuramente antes de terminar su tarea.
2. **Independencia:** Cada vez que hagas un cambio en el Worker B, su proceso de `wrangler dev` se reiniciará automáticamente de forma independiente a tu proyecto de Next.js, lo que hace que el flujo de trabajo sea muy ágil.
3. **CORS y Red:** Al usar Service Bindings vía RPC, te saltas por completo las complicaciones de CORS, tokens de API HTTP o enrutamientos de red locales, ya que la comunicación ocurre directamente en la memoria del entorno de ejecución de Cloudflare (workerd).
