# Cloudflare Workflows: Ejecución Confiable de Múltiples Pasos

**Cloudflare Workflows** es un servicio diseñado para construir aplicaciones duraderas y de múltiples pasos (multi-step) sobre Cloudflare Workers. Permite encadenar tareas, reintentar automáticamente en caso de fallos y mantener el estado durante minutos, horas o incluso semanas, todo sin tener que administrar infraestructura ni servidores.

En la arquitectura tradicional (como un Worker o un endpoint de API), si un proceso largo falla a la mitad, pierdes todo el progreso. Con Workflows, cada paso se guarda de forma persistente. Si el paso 3 falla, el sistema lo reintenta automáticamente sin tener que volver a ejecutar el paso 1 y 2.

---

## 1. Características Principales

1. **Ejecución Duradera (Durable Execution):** Rompe operaciones complejas en "pasos" (`steps`). El estado y los resultados de cada paso se guardan automáticamente.
2. **Cero Timeouts (Sin límites de tiempo):** A diferencia de las peticiones HTTP tradicionales que mueren a los 30 segundos, un Workflow puede pausarse y vivir durante semanas.
3. **Pausas y Retrasos (Sleep):** Puedes programar un paso para que espere explícitamente (`step.sleep('24 hours')`) antes de continuar.
4. **Espera de Eventos Externos (Wait for Events):** Ideal para sistemas de aprobación manual ("Human-in-the-loop"). El flujo se pausa hasta que recibe una señal externa (ej. un webhook o el clic de un usuario).
5. **Reintentos Automáticos:** Si una API externa falla, el paso se reintenta automáticamente con *backoff* exponencial.

---

## 2. Casos de Uso Ideales

- **Pipelines de IA:** Extraer un documento, pasarlo por un LLM, esperar la revisión de un humano y luego guardarlo en una base de datos.
- **Onboarding de Usuarios (Lifecycle):** Enviar un email de bienvenida el día 1, esperar 3 días, enviar un tutorial, esperar 7 días, enviar oferta de suscripción.
- **Procesamiento de Datos Pesados:** Tareas ETL (Extraer, Transformar, Cargar) que toman mucho tiempo o dependen de APIs de terceros que suelen fallar.
- **Sistemas de Aprobación:** Flujos de publicación de contenido donde un editor debe revisar el texto antes de que se publique en vivo.

---

## 3. ¿Cómo se ve en el Código?

Un Workflow es una clase que extiende `WorkflowEntrypoint`. Se compone de pasos (`step.do()`) y esperas (`step.sleep()`, `step.waitForEvent()`).

### Ejemplo: Procesamiento de Imágenes con IA y Aprobación Humana

```typescript
import { WorkflowEntrypoint, WorkflowEvent, WorkflowStep } from "cloudflare:workers";

export class ImageProcessingWorkflow extends WorkflowEntrypoint {
  
  async run(event: WorkflowEvent, step: WorkflowStep) {
    
    // PASO 1: Descargar la imagen desde R2 (Almacenamiento)
    // Si falla, se reintenta solo este paso.
    const imageData = await step.do('fetch image', async () => {
      const object = await this.env.BUCKET.get(event.params.imageKey);
      return await object.arrayBuffer();
    });

    // PASO 2: Generar descripción usando Workers AI
    const description = await step.do('generate description', async () => {
      const imageArray = Array.from(new Uint8Array(imageData));
      return await this.env.AI.run('@cf/llava-hf/llava-1.5-7b-hf', {
        image: imageArray,
        prompt: 'Describe esta imagen en una oración',
        max_tokens: 50,
      });
    });

    // PASO 3: Pausar la ejecución hasta que un humano apruebe
    // El workflow se "duerme" sin consumir recursos (no te cobran por la espera)
    await step.waitForEvent('await approval', {
      event: 'approved',
      timeout: '24 hours', // Si no aprueban en 24h, el paso falla o avanza (según configures)
    });

    // PASO 4: Publicar la imagen y la descripción
    await step.do('publish', async () => {
      await this.env.DB.prepare(
        "INSERT INTO gallery (image, description) VALUES (?, ?)"
      ).bind(event.params.imageKey, description).run();
    });
    
  }
}
```

---

## 4. Diferencia con Durable Objects y Colas (Queues)

- **Cloudflare Queues (Colas):** Sirven para procesar mensajes de forma asíncrona uno por uno. No tienen noción de "pasos" ni de "estado" a lo largo del tiempo.
- **Durable Objects:** Son excelentes para mantener estado en memoria y sincronizar múltiples usuarios en tiempo real (ej. WebSockets). Pero si el código de un DO falla, no hay un mecanismo integrado para reintentar exactamente desde la línea 45 de tu código.
- **Workflows:** Están construidos *sobre* la infraestructura de los Durable Objects, pero te ofrecen un SDK declarativo para orquestar pasos, tiempos y reintentos sin que tengas que programar toda esa lógica a mano.

---

## 5. Precios y Disponibilidad

Cloudflare Workflows está disponible tanto en el plan Gratuito (Free) como en el de Pago (Paid). Al igual que el resto de los servicios serverless, **no pagas por el tiempo en el que el Workflow está pausado o "durmiendo"**. Solo pagas por los milisegundos de cómputo que consume cada `step.do()` mientras se ejecuta activamente.