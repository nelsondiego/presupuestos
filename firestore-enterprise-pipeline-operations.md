# Revelando las operaciones de tubería (Pipeline operations) de Firestore

**Descripción:** Con un nuevo motor de consulta avanzado y nuevos métodos de consulta en los SDK, Firestore es más potente que nunca.

**Fuente:** [https://firebase.blog/posts/2026/01/firestore-enterprise-pipeline-operations/](https://firebase.blog/posts/2026/01/firestore-enterprise-pipeline-operations/)

---

[Firebase](https://firebase.google.com/)
- [Productos](https://firebase.google.com/products-build)
- [Casos de uso](https://firebase.google.com/use-cases)
- [Precios](https://firebase.google.com/pricing)
- [Documentación](https://firebase.google.com/docs)
- [Soporte](https://firebase.google.com/support)

## [El Blog de Firebase](https://firebase.blog/)

## Revelando las operaciones de tubería de Firestore

Hoy, en colaboración con Google Cloud, presentamos una evolución significativa para Firestore que le ofrece un motor de consulta completamente reinventado, diseñado para una expresividad y potencia máximas. Junto con las nuevas operaciones de tubería (Pipeline operations) de Firestore, este motor de consulta avanzado presenta más de cien nuevas capacidades de consulta impulsadas por los últimos avances dentro de la [edición Enterprise de Firestore](https://firebase.google.com/docs/firestore/enterprise/overview-enterprise-edition-modes). Ahora puede crear aplicaciones aún más complejas y eficientes sin dejar de contar con la sincronización en tiempo real, el almacenamiento en caché fuera de línea y la ayuda de codificación impulsada por IA que tanto le gusta.

Para introducir las operaciones de tubería, revisamos por completo el motor de consulta de Firestore Enterprise para ofrecerle más capacidad de consulta y flexibilidad, algo que ha solicitado durante mucho tiempo. Este nuevo motor de consulta nos sitúa en paridad de funciones con otras bases de datos NoSQL importantes y también nos permite añadir más funciones de consulta enriquecidas.

A partir de hoy, puede encadenar múltiples etapas dentro de una consulta para realizar tareas como agregaciones arbitrarias, operaciones de mapeo y coincidencia de cadenas mediante expresiones regulares. Puede ejecutar consultas en las que los índices sean opcionales, lo que le da un control total sobre cuándo desea crear índices para mejorar el rendimiento de la consulta. Para darle una idea de lo que ahora es posible, aquí tiene un ejemplo:

*Nota: Este ejemplo asume que está familiarizado con el [modelo de datos](https://firebase.google.com/docs/firestore/data-model) y los [métodos de consulta](https://firebase.google.com/docs/firestore/query-data/queries) de Firestore.*

Suponga que tiene una aplicación para compartir recetas de comida y permite etiquetas (tags) definidas por el usuario en las recetas. Podría representar una receta como un documento con algunos campos para datos esenciales, como el texto de la propia receta. Dado que una etiqueta puede representarse simplemente con una cadena, podría añadir etiquetas directamente al documento de la receta como un array de cadenas:

```json
{
  "title": "Mi receta",
  "instructions": "Cocinar los ingredientes",
  "authorId": "ID_De_Algun_Autor",
  "tags": ["fácil", "alto en proteínas", "bajo en carbohidratos"],
  "...": "..."
}
```

Si está familiarizado con Firestore, sabe cómo escribir una consulta para buscar todas las recetas que contienen una etiqueta determinada. Pero, ¿qué pasa si quiere presentar una lista de las etiquetas de búsqueda sugeridas más populares para el usuario? Anteriormente, no había forma de extraer los datos del array de este documento y agregarlos dentro de una consulta. Tenía que mantener los metadatos de las etiquetas en otro lugar de su base de datos y mantenerlos actualizados.

Con las operaciones de tubería en la edición Enterprise de Firestore, podemos desanidar (unnest) el array y seleccionar las etiquetas más populares para sugerirlas al usuario. Aquí se muestra cómo hacer precisamente eso en JavaScript:

```javascript
// Obtener 10 etiquetas ordenadas por las más populares.
const snapshot = await db.pipeline()
  // Comenzando con la colección de documentos de recetas:
  .collection("recipes")
  // Desanidar cada etiqueta dentro del array `tags` en su propio documento.
  .unnest(field("tags").as("tagName"))
  // Contar el número de instancias de cada etiqueta en todas las recetas y
  // consolidar los documentos que comparten un `tagName` en un solo documento
  // por `tagName`.
  .aggregate({
    accumulators: [countAll().as("tagCount")],
    groups: ["tagName"]
  })
  // Ordenar las etiquetas resultantes por su conteo.
  .sort(field("tagCount").descending())
  // Limitar los resultados de la consulta a solo las diez mejores etiquetas.
  .limit(10)
  .execute();
```

Los ejemplos de esta publicación muestran la sintaxis para el SDK de administración de Node.js, pero puede encontrar la sintaxis para otros lenguajes y plataformas [en la documentación](https://firebase.google.com/docs/firestore/pipelines/get-started-with-pipelines#syntax).

Firestore encarna ahora lo mejor de ambos mundos, permitiéndole elegir entre la sencilla garantía de rendimiento de la edición Standard y la nueva y más potente edición Enterprise.

### Operaciones de tubería (Pipeline operations)

Las operaciones de tubería son un conjunto de APIs integradas en los SDK de Firestore que permiten a los desarrolladores describir transformaciones dentro de Firestore que se componen de etapas, expresiones y funciones. Al igual que en un lenguaje de programación, las etapas y expresiones pueden combinarse de casi cualquier forma, siempre que los tipos de datos sean correctos. Esto mejora enormemente las capacidades de las consultas de la edición Standard. Puede probar las operaciones de tubería inmediatamente actualizando sus SDK de cliente a la versión más reciente y conectando su cliente a una base de datos de la edición Enterprise de Firestore (necesitará crear una nueva base de datos). Tras la actualización, puede convertir las consultas existentes en operaciones de tubería:

```javascript
// Consulta existente
const query = db.collection("recipes").where("authorId", "==", user.id);

// Convertir la consulta en una tubería (pipeline)
const pipeline = db.pipeline.createFrom(query);
```

Y entonces podrá empezar a trabajar inmediatamente con las nuevas operaciones de tubería.

```javascript
// A partir del fragmento anterior
const pipeline = db.pipeline.createFrom(query);
const snapshot = pipeline
  .where(field("rating").greaterThan(4))
  .execute();
```

Hemos añadido más de cien nuevas funciones de consulta en esta actualización y estamos trabajando en más, así que permanezca atento a las novedades. Puede ver la lista completa de nuevas funciones en la [documentación](https://firebase.google.com/docs/firestore/enterprise/pipelines-overview). Las operaciones de tubería ya están disponibles en Android, iOS, web y los SDK de administración, y llegarán pronto a Flutter, Unity y C++.

#### Indexación y rendimiento de escritura

La edición Enterprise de Firestore no indexa las colecciones por defecto, ni requiere que una colección esté indexada para poder ser consultada. Para los desarrolladores veteranos de Firestore, esto significa que la edición Enterprise será generalmente más eficiente al escribir datos e incurrirá en menores costes de almacenamiento. La consulta de colecciones grandes no indexadas será lenta, por lo que Firestore ofrece herramientas de análisis de consultas como [Query Explain](https://firebase.google.com/docs/firestore/enterprise/query-explain) y [Query Insights](https://firebase.google.com/docs/firestore/enterprise/query-insights) para ayudarle a identificar cuellos de botella de rendimiento en sus consultas para que pueda crear solo los índices que su aplicación realmente necesita.

La edición Enterprise también admite [índices dispersos, no dispersos](https://firebase.google.com/docs/firestore/enterprise/index-overview#index_density) e [índices únicos](https://firebase.google.com/docs/firestore/enterprise/index-overview#unique_indexes), útiles para aplicar comportamientos de colección así como para mejorar el rendimiento de las consultas.

### ¿Debería usar la edición Enterprise?

A pesar de su nombre, la edición Enterprise de Firestore es para todos. Puede crear una base de datos de edición Enterprise a través de la consola de Firebase y empezar con una generosa capa gratuita igual que en la edición Standard. Al elegir entre las dos, hay un par de diferencias significativas:

- La edición Enterprise de Firestore combina escrituras y eliminaciones, simplemente como operaciones de escritura. También incluye un nivel gratuito para las operaciones de escritura. Esto significa que a menudo sacará más provecho del nivel gratuito cuando cree prototipos en la edición Enterprise, especialmente en comparación con la edición Standard, a menos que realice un número perfectamente igual de eliminaciones y escrituras que no sean eliminaciones.
- La edición Enterprise factura por fragmentos de datos (data chunks) para las operaciones de lectura y escritura, por lo que si tiene documentos pequeños generalmente se le facturará menos. Consulte la [guía de precios](https://cloud.google.com/firestore/enterprise/pricing) para obtener más detalles.
- La edición Enterprise le deja a usted a cargo de los índices de su base de datos, lo que significa que no creará automáticamente índices de campo único para usted como lo hace la edición Standard. Esto repercute tanto en el rendimiento como en el precio: las colecciones no indexadas pueden ser más caras y lentas de consultar.
- Y, por supuesto, la edición Enterprise admite operaciones de tubería.

### ¿Cómo adopto esto en mi aplicación Firestore existente?

Puede utilizar el [servicio de importación y exportación](https://firebase.google.com/docs/firestore/enterprise/export-import) de Firestore para migrar sus datos de una base de datos de edición Standard existente a una nueva base de datos de edición Enterprise. Tenga en cuenta que tendrá que volver a crear sus índices y reglas de seguridad en la nueva base de datos, y cualquier versión existente de las aplicaciones cliente que apunten a la antigua base de datos seguirán leyendo y escribiendo en la antigua base de datos.

Una vez creada la base de datos de edición Enterprise, todo lo que tiene que hacer es actualizar su SDK al SDK de Firestore más reciente e inicializarlo con el nombre de la base de datos que creó anteriormente.

```javascript
const db = new Firestore({
  projectId: "tu-id-de-proyecto",
  databaseId: "tu-nueva-base-de-datos-enterprise"
});
```

### ¿Puedo quedarme en la edición Standard para siempre?

¡Sí! La edición Standard no va a desaparecer. Los métodos de consulta de los SDK con los que está familiarizado también seguirán estando disponibles, por lo que no necesitará migrar su código en el futuro. Sin embargo, las operaciones de tubería darán lugar a un error de servidor si se ejecutan contra una base de datos de edición Standard.

### ¿Qué es lo siguiente?

Independientemente de la etapa del ciclo de vida de desarrollo de la aplicación en la que se encuentre, la edición Enterprise de Firestore está lista en vista previa pública para todas sus necesidades de base de datos. Eche un vistazo a la nueva [documentación](https://firebase.google.com/docs/firestore/enterprise/pipelines-overview) para empezar y, si tiene algún comentario, puede ponerse en contacto con nosotros [aquí](https://firebase.uservoice.com/forums/948424-general?category_id=464890) o en los rastreadores de problemas de los repositorios de GitHub para los SDK de Firestore.

#### Categorías
- [Firestore](https://firebase.blog/category/firestore)
- [Cloud Firestore](https://firebase.blog/category/cloud-firestore)

##### Tabla de Contenidos
- [Con un nuevo motor de consulta llegan nuevas capacidades de consulta](#con-un-nuevo-motor-de-consulta-llegan-nuevas-capacidades-de-consulta)
- [Operaciones de tubería (Pipeline operations)](#operaciones-de-tubería-pipeline-operations)
- [Indexación y rendimiento de escritura](#indexación-y-rendimiento-de-escritura)
- [¿Debería usar la edición Enterprise?](#debería-usar-la-edición-enterprise)
- [¿Cómo adopto esto en mi aplicación Firestore existente?](#cómo-adopto-esto-en-mi-aplicación-firestore-existente)
- [¿Puedo quedarme en la edición Standard para siempre?](#puedo-quedarme-en-la-edición-standard-para-siempre)
- [¿Qué es lo siguiente?](#qué-es-lo-siguiente)

[Volver al inicio](https://firebase.blog/)
