# Guía de Hono RPC: Tipado Seguro de Extremo a Extremo

Hono RPC es una de las características más potentes de Hono. Te permite compartir tipos entre tu servidor (Cloudflare Worker) y tu cliente (React/TanStack Start) sin necesidad de generar código (como tRPC) ni de escribir interfaces manuales duplicadas.

---

## 🚀 ¿Cómo funciona?

A diferencia de otras soluciones, Hono RPC utiliza la inferencia de tipos de TypeScript. Exportas el **tipo** de tu aplicación desde el servidor y lo importas en el cliente. El cliente usa un `hc` (Hono Client) que conoce todas tus rutas, métodos, parámetros y respuestas.

---

## 🛠️ Paso 1: Configuración en el Servidor (Worker)

En tu `index.ts` del proyecto `workers-chamuia`, debes encadenar tus rutas y exportar el tipo del `app`.

```typescript
// workers-chamuia/src/index.ts
import { Hono } from 'hono'
import { z } from 'zod'
import { zValidator } from '@hono/zod-validator'

const app = new Hono()
  .post(
    '/buy-plan',
    zValidator(
      'json',
      z.object({
        planId: z.string(),
        tokens: z.number(),
      })
    ),
    async (c) => {
      const { planId, tokens } = c.req.valid('json')
      // ... lógica de negocio ...
      return c.json({
        success: true,
        message: '¡Plan adquirido con éxito!',
      })
    }
  )

// CRÍTICO: Exportar solo el tipo para el cliente
export type AppType = typeof app
export default app
```

---

## 🛠️ Paso 2: Consumo en el Cliente (Next.js / TanStack Start)

En tu frontend, configuras el cliente RPC importando únicamente el tipo. No se importa el código del servidor, por lo que no aumenta el tamaño de tu bundle.

```typescript
// web-chamu/src/lib/api.ts
import { hc } from 'hono/client'
import type { AppType } from '../../../workers-chamuia/src/index'

// Creamos el cliente tipado
export const api = hc<AppType>('https://tu-worker.workers.dev/')
```

### Usando el cliente en un componente o acción:

```typescript
// Ejemplo en una función de servidor o componente
const res = await api['buy-plan'].$post({
  json: {
    planId: 'pro-monthly',
    tokens: 1000,
  },
})

const data = await res.json()
console.log(data.message) // "¡Plan adquirido con éxito!" (Tipado al 100%)
```

---

## 🔥 Beneficios Clave

1. **Zero Code Generation**: No hay pasos de compilación extra. Si cambias un campo en el Worker, el Frontend te marcará el error de TypeScript al instante.
2. **Autocompletado Total**: Gracias a la inferencia de tipos, el cliente `api` te sugerirá las rutas y métodos disponibles.
3. **Validación con Zod**: Al usar `zValidator`, Hono RPC sabe exactamente qué forma debe tener el `json`, `query` o `param` que envías desde el cliente.
4. **Ligero**: El cliente `hc` es extremadamente pequeño y no arrastra dependencias del servidor al frontend.

---

## 💡 Recomendaciones para la Migración

- **Modularidad**: Usa `app.route('/users', usersApp)` para organizar tu API. Hono RPC mantendrá el anidamiento de tipos (ej: `api.users.profile.$get()`).
- **Nomenclatura**: Nota el uso de `$` (ej: `$get`, `$post`). Es la convención de Hono para distinguir los métodos RPC de las rutas de la aplicación.
- **Tipado de Respuestas**: Asegúrate de devolver siempre `c.json()` en el servidor para que el cliente pueda inferir la estructura de la respuesta.

---

> [!TIP]
> **¿Por qué es mejor que tRPC para Cloudflare?**
> Hono nace para el Edge. Es más rápido, tiene menos dependencias y su sintaxis es idéntica a la de una API REST estándar, lo que facilita enormemente la depuración con herramientas como Postman si fuera necesario.
