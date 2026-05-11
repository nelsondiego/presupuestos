# Firestore sube de nivel: Llevando el poder de la búsqueda y los JOINs a NoSQL

**Descripción:** Con soporte para búsqueda de texto completo, joins y consultas geoespaciales, Firestore está listo para satisfacer todas las necesidades de consulta de tu aplicación.

**Fuente:** [https://firebase.blog/posts/2026/04/firestore-pipelines-ga](https://firebase.blog/posts/2026/04/firestore-pipelines-ga)

---

[Firebase](https://firebase.google.com/)
- [Productos](https://firebase.google.com/products-build)
- [Casos de uso](https://firebase.google.com/use-cases)
- [Precios](https://firebase.google.com/pricing)
- [Documentación](https://firebase.google.com/docs)
- [Soporte](https://firebase.google.com/support)

## [El Blog de Firebase](https://firebase.blog/)

## Firestore sube de nivel: Llevando el poder de la búsqueda y los JOINs a NoSQL

En noviembre del año pasado, anunciamos las [operaciones de tubería (pipeline operations)](https://firebase.blog/posts/2026/01/firestore-enterprise-pipeline-operations/) en la edición enterprise de Firestore en vista previa pública. Este lanzamiento acercó la configurabilidad y las capacidades de consulta de Firestore a las capacidades de las bases de datos relacionales como PostgreSQL, al tiempo que maximizaba el modelo de datos NoSQL de Firestore, su arquitectura serverless diferenciada, la sincronización en tiempo real integrada y las consultas fuera de línea integradas. Por ejemplo, este lanzamiento brindó a los desarrolladores un control granular sobre cuándo crear un índice para mejorar el rendimiento, así como la capacidad de crear consultas complejas de múltiples etapas que antes no eran posibles en Firestore. En Next, las operaciones de tubería pasaron a disponibilidad general (GA), y con ello estamos agregando varias consultas importantes muy solicitadas: búsqueda de texto completo, consultas geoespaciales, capacidades de JOIN a través de subconsultas y manipulación de datos.

Firestore ahora ofrece soporte nativo para la búsqueda de texto completo, lo que permite utilizar una sintaxis de consulta de búsqueda familiar, similar a la de google.com, para recuperar documentos relevantes de Firestore. A diferencia de las consultas tradicionales, las consultas de búsqueda utilizan índices de texto especiales que dividen en tokens los campos de su documento. Estos índices se utilizan luego para realizar una búsqueda de relevancia utilizando los mejores modelos de su clase de Google, y se agrega una puntuación de relevancia de búsqueda a los documentos devueltos, lo que le permite ordenar los documentos por relevancia. Como ejemplo, supongamos que es el CTO de una empresa y desea una base de datos interna de habilidades de agentes verificadas para proporcionar a los empleados por razones de seguridad. Su modelo de datos podría verse así:

```json
{
  "skill": {
    "name": "generate-docs",
    "description": "Generar documentación de referencia a partir de proyectos compatibles de Android, NodeJS e iOS.",
    "skillMD": "El texto completo de skill.md",
    "repo": "https://interal-git-service/skills/generate-docs"
  },
  "platforms": ["macOS", "linux"],
  "agents": ["gemini-cli"],
  "tags": ["codegen", "documentation"]
}
```

Desea que las habilidades de sus agentes sean descubribles tanto a través de una página de inicio de mercado navegable por humanos como a través de otra habilidad de agente para encontrar e instalar habilidades. Puede combinar la búsqueda de Firestore con otros filtros de tubería para producir una lista estrecha de resultados clasificados por relevancia:

```javascript
const result = await execute(
  db.pipeline().collection('skills')
    // Ejecutar la búsqueda de texto completo. Esto debe ocurrir antes que otras etapas de la tubería.
    .search({
      // Ejemplo de consulta: "\"iOS\" docs generation"
      query: query,
      // Agregar la puntuación de relevancia al documento para su clasificación posterior.
      addFields: [
        score().as('score'),
      ]
    })
    // Reducir los resultados solo a lo que el usuario puede usar.
    .where(field('agents').arrayContains('gemini-cli'))
    .where(field('platforms').arrayContains(targetPlatform))
    // Ordenar por puntuación de relevancia.
    .sort(field('score').descending())
);
```

La búsqueda nativa de texto completo de Firestore ofrece una serie de beneficios sobre los proveedores de búsqueda de terceros o incluso la solución de búsqueda nativa de PostgreSQL. Además, le permite ejecutar consultas de búsqueda junto con otras etapas de la tubería, manejando automáticamente sinónimos, errores ortográficos e incluso idiomas de búsqueda difíciles de manejar como el chino tradicional de forma natural y sin ningún complemento. También utiliza una sintaxis de búsqueda familiar que se siente similar a la sintaxis de búsqueda de google.com, lo que significa que no necesita transformar mucho la entrada del usuario antes de pasarla a Firestore. En este caso, combinar la etapa de búsqueda de Firestore con los otros dos filtros `where` le permitiría tanto ordenar por relevancia según el contenido de `skills.md` como filtrar solo las habilidades compatibles con el entorno local de su usuario.

#### Consultas geoespaciales
También hemos agregado consultas geoespaciales para que pueda crear aplicaciones conscientes de la ubicación. Por ejemplo, puede consultar coordenadas geográficas por proximidad del usuario, ordenándolas por su distancia a una ubicación especificada:

```javascript
// Encontrar restaurantes con "waffles" en el menú, pero ordenar los resultados
// solo por distancia a un punto de consulta.
firestore.pipeline().collection('restaurants')
  .search({
    query: field('menu').matches('waffles'),
    sort: field('location')
      .geoDistance(new GeoPoint(38.989177, -107.065076))
      .ascending()
  });
```

### Búsqueda de texto completo y consultas geoespaciales (en vista previa pública)
Dado que estas son nuevas características importantes, están disponibles en vista previa mientras que el resto de las tuberías están en GA (Disponibilidad General).

### Subconsultas: Joins, pero mejor
Con el lanzamiento de GA en Next, hemos agregado una función llamada subconsultas, que le permite escribir consultas que combinan dos tuberías arbitrarias en una sola tubería. Esto significa que, por ejemplo, si tiene una colección de restaurantes y una subcolección de reseñas:

```json
// Restaurante
{
  "id": "some_id",
  "name": "Pastry Location",
  // ...
  // Reseña (subcolección)
  {
    "value": 5,
    "body": "Un lugar de repostería que debes visitar."
    // ...
  }
}
```

Podría escribir una consulta para agregar la calificación promedio de cada restaurante en un solo campo por restaurante:

```javascript
db.pipeline().collection('restaurants')
  .addFields(
    subcollection('reviews')
      .aggregate(average(field('rating')).as('result'))
      // Convertir la subconsulta en un valor escalar en la consulta principal.
      .toScalarExpression()
      .as('average_rating')
  );
```

También puede usar esta función para unir (join) documentos de colecciones separadas dentro de una tubería realizando una subconsulta a la colección que desea unir y luego pasándola como un mapa al documento de la colección de la consulta principal, por ejemplo, si desea mostrar una vista previa de las reseñas de un restaurante debajo de una miniatura del restaurante:

```javascript
db.pipeline().collection('restaurants')
  .addFields(
    subcollection('reviews')
      .aggregate(
        average('rating').as('avg_rating'),
        count().as('reviews')
      )
      .toScalarExpression()
      .as('review_summary')
  );
```

El documento resultante se vería así:

```json
{
  "id": "some_id",
  "name": "Pastry Location",
  "review_summary": {
    "rating": 4.7,
    "reviews": 298
  }
}
```

### Lenguaje de manipulación de datos (DML)
¿Alguna vez ha escrito una consulta de tubería de Firestore y ha decidido que quería canalizar la salida de esa consulta hacia algún tipo de operación de actualización? Tal vez esté creando una aplicación de búsqueda de restaurantes y desee agregar categorías de alimentos a su aplicación, lo que requiere que complete un nuevo campo en todos los documentos que aún no lo tienen definido. Ahora puede hacer esto directamente dentro de Firestore.

```javascript
const snapshot = await db.pipeline()
  .collection('restaurants')
  .where(field('category').exists().not())
  .addFields(constant('uncategorized').as('category'))
  .update()
  .execute();
```

DML es un conjunto de etapas de tubería que le permiten realizar actualizaciones y eliminaciones, por lo que ahora puede realizar ajustes granulares en su base de datos completamente dentro de Firestore utilizando las expresivas operaciones de tubería para describir exactamente qué documentos deben verse afectados. Llamar a la función `update()` fusionará el campo agregado de nuevo en el documento, persistiendo el valor agregado por `addFields()`. Junto con la verificación `exists()`, este código agrega campos condicionalmente solo si no existen. Como muestra este ejemplo, combinar DML con otras operaciones de tubería es una forma efectiva de actualizar colecciones enteras de documentos dentro de Firestore sin tener que configurar una Cloud Function u otro servicio externo.

DML se lanzó la semana pasada con actualizaciones y eliminaciones, y próximamente se incorporarán inserciones y transacciones.

Después de muchos años de espera y muchas palabras sobre las actualizaciones de los componentes internos de Firestore, las consultas que ha estado solicitando desde el lanzamiento finalmente están aquí para que las use. Con estos cambios, hemos logrado un hito importante al llevar a Firestore a la paridad de funciones de consulta con otras bases de datos relacionales importantes como PostgreSQL. Ahora, cuando elija una base de datos para su nuevo proyecto, ya no tendrá que preocuparse de que las consultas de Firestore no admitan una función de la aplicación que desee crear.

Gracias por su paciencia y esperamos que siga disfrutando de Firestore. Como siempre, puede leer más sobre la búsqueda, DML y las subconsultas, así como nuestra guía de inicio en la documentación de Firebase.

#### Categorías
- [Cloud Firestore](https://firebase.blog/category/cloud-firestore)
- [Firestore](https://firebase.blog/category/firestore)

##### Tabla de Contenidos
- [Búsqueda de texto completo y consultas geoespaciales (en vista previa pública)](#búsqueda-de-texto-completo-y-consultas-geoespaciales-en-vista-previa-pública)
- [Consultas geoespaciales](#consultas-geoespaciales)
- [Subconsultas: Joins, pero mejor](#subconsultas-joins-pero-mejor)
- [Lenguaje de manipulación de datos (DML)](#lenguaje-de-manipulación-de-datos-dml)
- [¿Qué sigue para Firestore?](#qué-sigue-para-firestore)

[Volver al inicio](https://firebase.blog/)
