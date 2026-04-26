# Cloudflare Workers AI: Inteligencia Artificial en el Edge

**Workers AI** es la plataforma de Inteligencia Artificial de Cloudflare. Permite a los desarrolladores ejecutar modelos de *Machine Learning* e IA generativa directamente en la red global de Cloudflare (en el Edge), utilizando GPUs sin servidor (serverless).

El gran atractivo de esta plataforma es que **elimina por completo la necesidad de gestionar infraestructura**. No tienes que provisionar servidores con GPUs, no pagas por instancias inactivas y no tienes que lidiar con contenedores complejos. Todo se ejecuta bajo demanda.

---

## 1. Características Principales

1. **Serverless GPU:** Las inferencias se ejecutan en GPUs distribuidas en los centros de datos de Cloudflare. Solo pagas por lo que consumes (por token o por ejecución), sin costos fijos.
2. **Catálogo Open Source:** Cloudflare no entrena sus propios modelos, sino que aloja los modelos *open-source* más populares y potentes del mercado (Llama 3, Mistral, Qwen, Whisper, Stable Diffusion, etc.).
3. **Latencia Global:** Al estar en la red de Cloudflare, las inferencias se ejecutan en el centro de datos más cercano al usuario que hace la petición, reduciendo la latencia de red.
4. **Integración Nativa:** Funciona de manera fluida con Cloudflare Workers, Pages, Durable Objects, D1 (base de datos) y Vectorize (base de datos vectorial).

---

## 2. Tipos de Tareas (Modelos Disponibles)

Workers AI ofrece modelos preconfigurados para múltiples dominios:

### A. Generación de Texto (LLMs)
Modelos de lenguaje grande para chats, resúmenes, traducción y análisis.
- **Modelos destacados:** `@cf/meta/llama-3-8b-instruct`, `@cf/mistral/mistral-7b-instruct-v0.1`, `@cf/qwen/qwen1.5-14b-chat-awq`.
- Soportan streaming (respuestas enviadas palabra por palabra).

### B. Generación de Imágenes (Text-to-Image)
Creación de imágenes a partir de descripciones de texto.
- **Modelos destacados:** `@cf/stabilityai/stable-diffusion-xl-base-1.0`, `@cf/bytedance/stable-diffusion-xl-lightning`.

### C. Audio a Texto (Speech Recognition)
Transcripción de audio (voz) a texto.
- **Modelo destacado:** `@cf/openai/whisper`.

### D. Embeddings de Texto
Convierte texto en vectores matemáticos (números). Es la pieza fundamental para hacer búsqueda semántica (RAG) combinada con bases de datos vectoriales como **Vectorize**.
- **Modelo destacado:** `@cf/baai/bge-large-en-v1.5`.

### E. Visión por Computadora
Clasificación de imágenes y detección de objetos.
- **Modelos destacados:** `@cf/microsoft/resnet-50` (clasificación).

---

## 3. ¿Cómo se usa en el código?

Al igual que D1, R2 o KV, Workers AI se expone a tu aplicación a través de un **Binding** en tu archivo de configuración `wrangler.jsonc`.

### Configuración (`wrangler.jsonc`)
```json
{
  "name": "mi-app-ia",
  "ai": {
    "binding": "AI"
  }
}
```

### Ejemplo en un Worker (Next.js Route Handler / API)

Puedes llamar a cualquier modelo con una simple línea de código: `env.AI.run(...)`.

```typescript
import { getRequestContext } from "@cloudflare/next-on-pages"; // o @opennextjs/cloudflare

export const runtime = "edge";

export async function POST(request: Request) {
  // 1. Obtenemos el texto del usuario
  const { prompt } = await request.json();
  
  // 2. Obtenemos el binding de IA
  const env = getRequestContext().env;

  // 3. Ejecutamos el modelo de generación de texto (Llama 3)
  const response = await env.AI.run("@cf/meta/llama-3-8b-instruct", {
    messages: [
      { role: "system", content: "Eres un asistente de viajes experto y amable." },
      { role: "user", content: prompt }
    ]
  });

  // 4. Devolvemos la respuesta
  return Response.json({ respuesta: response.response });
}
```

---

## 4. Ecosistema de IA en Cloudflare

Workers AI no trabaja solo. Es parte de un ecosistema más amplio diseñado para crear aplicaciones de IA completas (Full-stack AI):

- **Vectorize:** Es la base de datos vectorial de Cloudflare. Usas Workers AI para generar "embeddings" de tus documentos, los guardas en Vectorize, y luego puedes buscar qué documento se parece más a la pregunta del usuario.
- **AI Gateway:** Un proxy que te permite enrutar tus peticiones de IA (ya sea a Workers AI, OpenAI, Anthropic, etc.). Te da analíticas, métricas de costos, *caching* (para no pagar por la misma pregunta dos veces) y *rate limiting*.
- **Cloudflare Agents:** (Explicado en el documento anterior). Usa Workers AI y Durable Objects para darle memoria, autonomía y herramientas a la IA.

---

## 5. Precios y Límites

- **Plan Gratuito:** Cloudflare ofrece un límite diario muy generoso en el plan gratuito para que puedas prototipar e investigar sin poner tarjeta de crédito. Los límites se miden en "operaciones" o "neuronas" (dependiendo del tamaño del modelo).
- **Plan de Pago (Workers Paid):** Se cobra bajo el modelo de *Pay-as-you-go*. Se calcula en base a la cantidad de inferencias o la cantidad de tokens (palabras) de entrada y salida, lo cual suele ser significativamente más económico que tener instancias dedicadas en AWS o GCP.