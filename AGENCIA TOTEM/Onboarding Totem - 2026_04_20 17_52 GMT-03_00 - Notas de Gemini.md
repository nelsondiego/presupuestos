# 📝 Las notas

abr 20, 2026

## Onboarding Totem

Invitado [Diego Nelson](mailto:diegonelson@3lineas.com) [totemevt@outlook.com](mailto:totemevt@outlook.com) [Jorge Wingeyer](mailto:jorgewingeyer@3lineas.com) [romidebenedetti@hotmail.com](mailto:romidebenedetti@hotmail.com)

Archivos adjuntos [Onboarding Totem](https://calendar.google.com/calendar/event?eid=M2ZjZGowdThyMHJjZWFpczRvYWp1NTR0ZWMgZGllZ29uZWxzb25AM2xpbmVhcy5jb20)

Registros de la reunión [Transcripción](https://docs.google.com/document/d/16x8uADIyVo4WqBSDyC7v9XEIqmWkifLH3ltvYLmprFM/edit?usp=drive_web&tab=t.efw7tbm8a6mk) 

### Resumen

Revisión de garantía de sistema y funcionalidad con nuevo usuario, con énfasis en la carga automática de egresos y requerimientos de nuevos módulos de historial de cotizaciones y flujo de caja.

**Garantía y Sistema React**  
Se confirmó una garantía de 3 meses para la implementación de "cambios grandes" del sistema, limitando las modificaciones posteriores a correcciones. El desarrollo futuro se mantendrá en React, ya que la tecnología Swift para Android se considera muy básica.

**Carga de Expedientes y Ganancias**  
Se demostró el proceso para generar expedientes al marcar una cotización como "ganada", aunque se detectó un fallo al no cargar el egreso automáticamente para calcular la ganancia neta. Se decidió revisar si el último cambio del sistema se subió correctamente para resolver el problema de la carga automática.

**Requerimientos de Funcionalidad Adicional**  
Se añadieron 3 nuevos requerimientos: un historial de variaciones de precios de cotizaciones, la posibilidad de cargar fotos de pasaporte de pasajeros y un módulo de flujo de caja para registrar movimientos diarios. Se confirmó que el sistema ya permite discriminar comisiones solo para usuarios con rol de "agentes".

### Próximos pasos

- [ ] \[Jorge Wingeyer\] Reparar Alambrado: Ver cómo atar los alambres rotos del lapacho caído.

- [ ] \[Diego Nelson\] Revisar Carga Egreso: Revisar por qué el sistema no cargó automáticamente el egreso del expediente.

- [ ] \[Jorge Wingeyer\] Revisar Carga Egreso: Revisar en la configuración si se subió el último cambio para la carga automática de egresos.

- [ ] \[El grupo\] Agregar Historial Precios: Implementar función para llevar historial de variación de precio y registrar cotizaciones no cerradas.

- [ ] \[El grupo\] Habilitar Subida Pasaporte: Permitir subir foto de la página del pasaporte al cargar datos de pasajeros.

- [ ] \[El grupo\] Crear Pestaña Flujo: Crear una pestaña de Cash Flow para registrar movimientos diarios de caja, gastos internos y entradas/salidas con descripción.

- [ ] \[bruno peroni\] Realizar Pago Mensual: Hacer la transferencia del primer pago mensual del servicio.

- [ ] \[Jorge Wingeyer\] Emitir Factura Total: Crear la factura por el monto total del sistema al cliente, decidiendo si será en una o dos cuotas.

- [ ] \[Diego Nelson\] Contactar Intendente: Recibir número de contacto de Jorge para escribirle al intendente sobre ideas a desarrollar.

- [ ] \[Diego Nelson\] Limpiar Base Datos: Eliminar el expediente 1 y los datos de prueba de la base de datos.

- [ ] \[Diego Nelson\] Probar Mercado Pago: Coordinar con Jorge para probar Mercado Pago en producción en Turbo Report.

- [ ] \[Diego Nelson\] Contactar Prospecto: Hablar con Gastón/Gonzalo para evaluar interés. Organizar una reunión de análisis de requerimientos si confirma necesidad.

- [ ] \[Jorge Wingeyer\] Revisar Documentos: Mirar archivos subidos, posiblemente sobre el sistema Socialítico o diagramas de arquitectura.

- [ ] \[Diego Nelson\] Verificar Webhook: Revisar la documentación de la API deportiva para confirmar si tiene funcionalidad de webhook para notificaciones en tiempo real.

### Detalles

* **Discusión sobre el Clima y Daños de Tornado**: Jorge Wingeyer y Diego Nelson comentaron sobre el clima inestable y los efectos de un tornado ocurrido la semana pasada, que causó daños significativos, incluyendo la caída de torres de electricidad, techos de casas, y árboles en la propiedad de Jorge Wingeyer. También mencionaron un tsunami en Japón, del cual Jorge Wingeyer no estaba al tanto ([00:00:00](#00:00:00)).

* **Reunión con Posible Invitado**: Se mencionó que una persona intentaría unirse a la reunión si su agenda lo permitía, debido a complicaciones con sus dependientes ([00:02:22](#00:02:22)). El propósito de su incorporación sería que puedan familiarizarse con el sistema ([00:03:51](#00:03:51)).

* **Política de Garantía y Cambios del Sistema**: Diego Nelson confirmó que se ofrece una garantía de tres meses para realizar "cambios grandes" en el sistema, como la adición de nuevos módulos. Después de ese período, las modificaciones se limitarán a correcciones o arreglos de fallas ([00:03:51](#00:03:51)).

* **Discusión sobre la Plataforma de Distribución de Aplicaciones**: Diego Nelson expresó la urgencia de subir una aplicación, probablemente la versión \*app\* de su página, y mencionó la necesidad de pagar las tarifas de publicación para Google y Apple ([00:03:51](#00:03:51)). Esto se debe a que no desean perder los $25 asociados a la plataforma de Google ([00:05:05](#00:05:05)).

* **Planes Futuros para el Desarrollo de Aplicaciones**: Se discutió brevemente la posibilidad de usar Swift para programar en Android, pero se determinó que la tecnología es todavía "muy básica" ([00:05:05](#00:05:05)). Por ahora, se mantendrán trabajando con React ([00:06:24](#00:06:24)).

* **Problemas de Conexión y Bienvenida a Bruno Peroni**: Hubo dificultades iniciales con la conexión del invitado, Bruno Peroni ([00:06:24](#00:06:24)). Jorge Wingeyer y Diego Nelson lo recibieron, y se mencionó que el clima en la zona de Bruno Peroni también había estado difícil ([00:12:30](#00:12:30)).

* **Proceso de Generación de Expedientes**: Bruno Peroni consultó cómo cargar un nuevo expediente, ya que no sabía cómo hacerlo. Jorge Wingeyer explicó que el expediente se genera automáticamente después de que una cotización se crea, se envía al cliente, y luego se marca como "ganada" ([00:12:30](#00:12:30)). Diego Nelson demostró el proceso, confirmando que al marcar una cotización como "ganada", aparece la opción de "ir al expediente" ([00:13:49](#00:13:49)).

* **Dificultad en la Discriminación de Costos y Ganancias**: Bruno Peroni reportó un problema en la sección de finanzas del expediente, notando que, aunque se registra el costo y el precio de venta, el sistema no discrimina claramente el costo neto para calcular la ganancia ([00:13:49](#00:13:49)). Jorge Wingeyer y Diego Nelson notaron que el egreso no se cargó automáticamente como estaba previsto ([00:16:54](#00:16:54)).

* **Revisión de Carga Automática de Egresos**: Jorge Wingeyer explicó que la intención es que los egresos se carguen automáticamente en el expediente una vez que la cotización se marca como "ganada," quedando en estado pendiente hasta que el usuario confirme el pago al proveedor. Se acordó que Diego Nelson y Jorge Wingeyer revisarían si el último cambio del sistema se había subido correctamente ([00:16:54](#00:16:54)).

* **Registro Manual de Egresos y Solicitud de Historial de Cotizaciones**: Bruno Peroni puede registrar el egreso manualmente si el sistema no lo hace automáticamente. Además, solicitó una funcionalidad para registrar el historial de variaciones de precios en las cotizaciones, ya que los clientes a menudo vuelven a cotizar semanas después y los precios cambian ([00:18:10](#00:18:10)).

* **Requerimiento para Visualizar Variación de Precios**: Bruno Peroni aclaró que le interesa ver el historial de precios y también la variación de precios, ya sea en monto o porcentaje, para poder gestionar mejor las ventas, especialmente cuando el mercado fluctúa ([00:20:41](#00:20:41)). Se acordó que este historial y la variación de precios se agregarían al sistema ([00:21:54](#00:21:54)).

* **Requerimiento de Múltiples Usuarios con un Solo Correo de Agencia**: Bruno Peroni consultó si era posible tener dos usuarios diferentes (para elles y un compañero, Gerardo) con el mismo correo electrónico de la agencia. Diego Nelson explicó que, para la identificación del sistema, se requieren correos diferentes, pero estos podrían ser ficticios o personales, ya que es un requisito interno ([00:21:54](#00:21:54)).

* **Implementación de Comisiones por Usuario**: Se confirmó que el sistema ya tiene la funcionalidad de discriminar comisiones por usuario, funcionando correctamente en las pruebas realizadas ([00:23:05](#00:23:05)). Jorge Wingeyer aclaró que la comisión solo se calcula para quienes tienen el rol de "agentes" ([00:23:56](#00:23:56)).

* **Requerimiento para Subir Fotos de Pasaporte**: Bruno Peroni solicitó la funcionalidad de poder cargar la foto del pasaporte de los pasajeros. Esto les permitiría verificar que los datos se ingresaron correctamente y facilitaría adjuntar los documentos para reservas específicas, como los \*tours\* de Europa, que requieren este archivo ([00:23:56](#00:23:56)).

* **Solicitud de Módulo de Control de Caja (Cash Flow)**: Bruno Peroni planteó la necesidad de un control de caja o \*cash flow\* que les permita registrar movimientos diarios que no son necesariamente ventas, como el pago de comisiones o gastos personales relacionados con la agencia, con el fin de llevar un registro simple de entradas y salidas. Se propuso crear una nueva pestaña de \*cash flow\* para registrar estos movimientos con un nombre, fecha, monto y descripción, permitiendo la posibilidad de subir un recibo o \*ticket\* ([00:25:04](#00:25:04)) ([00:27:40](#00:27:40)).

* **Aclaración sobre la Imagen del Pasaporte**: Diego Nelson preguntó si se necesitaba subir una o dos caras del pasaporte. Bruno Peroni aclaró que solo se necesita subir la página que contiene la foto y la imagen ([00:29:03](#00:29:03)).

* **Revisión de Funciones Adicionales y Uso Futuro**: Bruno Peroni indicó que el sistema le parecía muy fácil de manejar, y que no había investigado a fondo la función de subir \*vouchers\* o los documentos, ya que solo había realizado una venta reciente. Mencionó que espera utilizar el sistema de manera más completa en el futuro cercano, cuando cierre paquetes con varias personas ([00:30:18](#00:30:18)).

* **\*\*Visualización de \*Check-ins\* y Alertas de Cumpleaños\*\***: Jorge Wingeyer y Diego Nelson mostraron a Bruno Peroni el \*dashboard\* del sistema ([00:31:37](#00:31:37)). Explicaron que allí se muestran los \*check-ins\* próximos de los clientes (dentro de las 24 horas), lo que sirve como una alerta fácil de ver ([00:32:59](#00:32:59)). También destacaron la función de alertas para cumpleaños de pasajeros, la cual Bruno Peroni ya había visto ([00:34:07](#00:34:07)).

* **Configuración de Comisiones y Base de Cálculo**: Diego Nelson mostró la sección de configuración, donde se establece el porcentaje de comisión y la base de cálculo de la misma. Se puede elegir si se calcula sobre expedientes ganados, todos los expedientes, o solo sobre dinero realmente ingresado ([00:34:07](#00:34:07)).

* **Visualización de Ganancias Netas y Facturación**: Se demostró dónde se muestra la ganancia neta dentro del expediente, calculada después de que se registra el egreso ([00:35:12](#00:35:12)). También se indicó que la facturación se gestiona directamente desde la parte inferior del expediente ([00:36:27](#00:36:27)).

* **Dudas sobre el Egreso y la Carga Automática**: Bruno Peroni confirmó que le faltaba ingresar el egreso de forma manual en el caso particular que estaban revisando. A pesar de que el sistema está diseñado para cargarlos automáticamente en estado pendiente cuando el expediente es "ganado", se acordó revisar por qué no funcionó en ese caso específico ([00:36:27](#00:36:27)).

* **Inicio del Pago Mensual y Facturación del Sistema**: Bruno Peroni consultó si el pago mensual del servicio comenzaba a correr desde la fecha de inicio o después del período de prueba. Diego Nelson confirmó que el cobro inicia desde la fecha en que se inició el servicio. Jorge Wingeyer preguntó a Bruno Peroni cómo deseaba la factura del sistema, ofreciendo la opción de una factura total o dividida en dos meses ([00:38:58](#00:38:58)).

* **Compromisos de Mantenimiento y Cambios Futuros**: Diego Nelson reiteró que, según el presupuesto, se tienen tres meses para realizar cambios grandes, como la nueva pestaña de \*cash flow\*. Después de este tiempo, los servicios se limitarán a correcciones, mantenimiento y actualizaciones de dependencias, y los cambios grandes se presupuestarán por separado ([00:40:03](#00:40:03)).

* **Pruebas Internas de Carga Automática de Egresos y Limpieza de Datos**: Una vez que Bruno Peroni se desconectó, Diego Nelson y Jorge Wingeyer confirmaron que, al crear una cotización de prueba y marcarla como ganada, el egreso se cargó automáticamente en estado pendiente ([00:37:21](#00:37:21)). También se identificó que la base de datos de Bruno Peroni contenía datos de prueba (incluyendo expedientes viejos y comisiones de Jorge Wingeyer) que debían ser eliminados ([00:43:51](#00:43:51)).

* **Discusión sobre un Nuevo Cliente Potencial (Alcalde)**: Jorge Wingeyer recordó a Diego Nelson la tarea de contactar a un alcalde que necesitaba desarrollar ideas, proporcionándole el número de contacto ([00:45:40](#00:45:40)). Diego Nelson aceptó la tarea y se comunicará pronto ([00:47:29](#00:47:29)).

* **Estado de Proyectos y Pruebas de Integración**: Diego Nelson finalizó mencionando que ya completó la transición del \*chamo\* a Turbo Report y que pronto contactará a Jorge Wingeyer para probar la integración con Mercado Pago en producción ([00:56:46](#00:56:46)).

* **Discusión sobre el sistema Cham y Gestión Nu**: Diego Nelson expresó su deseo de finalizar el trabajo en el sistema Cham para luego cerrar Gestión Nu, indicando que el trabajo para Cham está casi completo. La primera versión de Cham se lanzará sin la función de facturación de ARCA, y se trabajará en esta funcionalidad una vez que el sistema esté en línea. Jorge Wingeyer mencionó que ya le había mostrado el sistema a un usuario, a quien le explicó que sirve para cerrar ventas ([00:58:33](#00:58:33)).

* **Detalles técnicos y funcionalidad de Cham**: Se discutieron las funcionalidades que faltaban en el sistema Cham antes de su lanzamiento, como la capacidad de armar un carrito y agregar un usuario para la facturación. Diego Nelson confirmó que el sistema ya cuenta con la apertura de caja y otras funciones básicas ([00:59:47](#00:59:47)). También se mencionó la posibilidad de usarlo para ofrecer servicios de reparación y para la gestión de sueldos ([00:58:33](#00:58:33)) ([01:01:02](#01:01:02)).

* **Estrategia para contactar a potenciales clientes municipales**: Jorge Wingeyer animó a Diego Nelson a contactar a Gastón, un potencial cliente, para organizar una reunión y analizar sus requerimientos, sugiriendo que el contacto podría abrir oportunidades en otras localidades ([00:59:47](#00:59:47)). Diego Nelson expresó la esperanza de que el sistema pueda servir para cobrar impuestos, tasas o servicios, lo cual facilitaría la venta a otras municipalidades ([01:01:02](#01:01:02)).

* **Desarrollo del generador de sueldos (sistema anterior)**: Diego Nelson describió que el sistema generador de sueldos ya realizado era relativamente simple, requiriendo solo la introducción de lo cobrado, los adicionales y las deducciones para calcular el sueldo. Este sistema se había desarrollado con Laravel e instalado en un servidor local utilizando XAMPP, accesible mediante IP para otras computadoras ([01:02:21](#01:02:21)).

* **Recuerdos sobre el aprendizaje de programación**: Los participantes recordaron la época en que desarrollaron un sistema de ingreso para eventos en el área de vivienda, un sistema que fue muy eficiente al inscribir una gran cantidad de personas por minuto ([01:02:21](#01:02:21)). Diego Nelson también rememoró las dificultades iniciales para aprender conceptos como Ajax con JQuery, y cómo su aprendizaje se basó en libros de PHP5 y una versión para principiantes de PHP ([01:03:38](#01:03:38)).

* **Acuerdos para futuras revisiones y logística**: Se acordó revisar el material pendiente, incluyendo documentos de arquitectura, el miércoles por la tarde, ya que Jorge Wingeyer no está disponible los viernes debido a posibles viajes al interior. Jorge Wingeyer mencionó que tendrá dificultades para empezar con la documentación de arquitectura, y Diego Nelson sugirió usar herramientas como Notebook LM o subir la carpeta a algún servicio para facilitar la gestión de los documentos ([01:05:23](#01:05:23)).

* **Situación personal y anécdotas del auto y la familia**: Jorge Wingeyer compartió que está sin su auto debido a un conflicto entre el taller y el perito, donde cada uno dice estar esperando al otro para proceder con las reparaciones ([01:06:50](#01:06:50)). Diego Nelson mencionó que su familia está por adoptar un nuevo perrito de raza Chihuahua. Además, discutieron sobre el gusto de la familia de Diego Nelson por las apuestas en el casino, aunque ellas no gastan grandes cantidades de dinero ([01:08:15](#01:08:15)).

* **Propuesta de crear una plataforma de juegos para la lotería**: Jorge Wingeyer propuso desarrollar una plataforma de juegos para venderla a la lotería, la cual podría generar un porcentaje de las ganancias ([01:09:33](#01:09:33)). Diego Nelson sugirió que esto sería viable y que la estrategia para los juegos de tragamonedas se basa en recuperar lo pagado antes de volver a pagar ([01:10:50](#01:10:50)). Los participantes estimaron que un 15% de la recaudación por juegos sería un buen margen ([01:12:36](#01:12:36)).

* **Análisis de otras ideas de sistemas rentables**: Se mencionó la posibilidad de desarrollar un sistema para escuelas privadas, que podría generar ingresos significativos cobrando una tarifa por alumno ([01:13:45](#01:13:45)). Diego Nelson citó como ejemplo el sistema Santillana, que incluye libros y una plataforma online, cuyo costo adicional por alumno puede ascender a 120.000 pesos ([01:14:56](#01:14:56)).

* **Consideración de una plataforma de apuestas deportivas**: Diego Nelson propuso crear una plataforma de apuestas deportivas utilizando una API que ya tiene datos de la liga argentina, como Sport.io ([01:19:35](#01:19:35)). Sugirieron que la plataforma podría ofrecer resultados en tiempo real por una tarifa, superando la experiencia de buscar datos en Google ([01:21:25](#01:21:25)). También se mencionó la posibilidad de usar la plataforma para generar notas o resúmenes de partidos usando inteligencia artificial y \*scrapear\* diarios ([01:22:47](#01:22:47)).

* **Análisis de costos y viabilidad técnica de la API deportiva**: Se revisaron los planes de la API de deportes, destacando que el plan más económico ofrece 7.500 \*requests\* por día, suficiente para unos 83 partidos, y que un plan intermedio permitiría cubrir una gran cantidad de eventos ([01:24:16](#01:24:16)). El ideal sería usar un \*webhook\* que notifique en tiempo real cuando hay un gol, pero no estaban seguros si la API ofrecía esa funcionalidad ([01:25:46](#01:25:46)).

*Revisa las notas de Gemini para asegurarte de que sean precisas. [Obtén sugerencias y descubre cómo Gemini toma notas](https://support.google.com/meet/answer/14754931)*

*Cómo es la calidad de **estas notas específicas?** [Responde una breve encuesta](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ODK_7Q0VG-RXMe_Nu5L6DxITOAIIigIgABgFCA&detailid=standard&screenshot=false) para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.*

# 📖 Transcripción

20 abr 2026

## Onboarding Totem \- Transcripción

### 00:00:00 {#00:00:00}

   
**Diego Nelson:** Ok.  
**Jorge Wingeyer:** ¿Qué onda, Pachi?  
**Diego Nelson:** ¿Qué onda, George?  
**Jorge Wingeyer:** ¿Me cambiaste de enlace?  
**Diego Nelson:** Sí, pues porque si no si no le iba iba invitar a nuestra meting estas  
**Jorge Wingeyer:** Ah, claro.  
**Diego Nelson:** me  
**Jorge Wingeyer:** Eh, bueno, acá esperando haciendo tiempo. El clima loco, ¿eh? Mira que se quiso limpiar ahora un rato. Sí.  
**Diego Nelson:** pasó el tsunami o no.  
**Jorge Wingeyer:** ¿Qué tsunami?  
**Diego Nelson:** No sé, Japón hay un  
**Jorge Wingeyer:** Ah, no sabía nada.  
**Diego Nelson:** tsunami.  
**Jorge Wingeyer:** Ayer me espí a buscar ropa al quincho, al terrenito y ahí y ahí pude ver todo lo desastre que hizo el tornado, boludo.  
**Diego Nelson:** Pasó un tornado,  
**Jorge Wingeyer:** Bien popular. Pasó un tornado. Sí, la semana pasada con la tormenta toda.  
**Diego Nelson:** eh.  
**Jorge Wingeyer:** Sabía que hubo un tornado. Eh, tumbó la viste las torres de electricidad esas de hierro gigante.  
**Diego Nelson:** Aha.  
**Jorge Wingeyer:** Bueno, nueve de esas dobló como papel la A ver si tengo la foto.  
**Diego Nelson:** Oh.  
**Jorge Wingeyer:** Después adentro del loteo, eh, dos casas se le volaron los techos, le entró toda agua, se le arruinó todas las cosas que tenían adentro.  
   
 

### 00:02:22 {#00:02:22}

   
**Jorge Wingeyer:** perdieron todos.  
**Diego Nelson:** Sí. Sí.  
**Jorge Wingeyer:** Eh, un quincho que era ahí de madera desapareció y en mi casa eh tumbó un árbol de pomelo, me rompió una rama grande de un pino que cayó ahí sobre la entrada de la galería donde vos pusiste música la última vez. Bueno,  
**Diego Nelson:** Aha.  
**Jorge Wingeyer:** ahí después me hizo volar todas las macetas. Obviamente la silla me la encontré deparramada por todo el patio y cayó, tumbó un lapacho que cayó sobre mi alambrado y me rompió todo, me rompió todo, todo el tejido, cortó todos los alambres, todo.  
**Diego Nelson:** Qué la pacho j\*\*\*\*\*,  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** ¿eh?  
**Jorge Wingeyer:** Así que voy a tener que no sé cómo voy a tener que ver cómo atar el los alambre eso.  
**Diego Nelson:** Loco,  
**Jorge Wingeyer:** Sí. Y bueno, adentro de la casa había agua.  
**Diego Nelson:** agua loca.  
**Jorge Wingeyer:** Sí. Después de una semana casi había agua todavía dentro.  
**Diego Nelson:** Estuvo lindo. Entonces, ahora  
**Jorge Wingeyer:** Fuerte. S va a entrar la  
**Diego Nelson:** bien.  
**Jorge Wingeyer:** chica esta  
**Diego Nelson:** Eh,  
**Jorge Wingeyer:** también  
**Diego Nelson:** si podía iba a entrar. Si si si encontraba un hueco ahí porque se le se lo se le  
   
 

### 00:03:51 {#00:03:51}

   
**Jorge Wingeyer:** en su agenda.  
**Diego Nelson:** complica con la con las bendis.  
**Jorge Wingeyer:** La Bendy son dos. Ay. Ah, vale.  
**Diego Nelson:** dije que se suma ya para que para que vaya viendo un  
**Jorge Wingeyer:** Y sí, está bien.  
**Diego Nelson:** poco.  
**Jorge Wingeyer:** E escucha, ¿qué pasa si solicita modificar algo? Cambiar, corregir algo se le hace no más.  
**Diego Nelson:** Y sí, le pasamos tr meses de garantía. Sí, sí,  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** eso van a ser tipo, bueno, hay que hacer tipo cambios grandes, digamos,  
**Jorge Wingeyer:** sí. Tipo módulos nuevos,  
**Diego Nelson:** y Claro.  
**Jorge Wingeyer:** digamos.  
**Diego Nelson:** Y después de después de eso ya el otro es tipo arreglar cosas, ¿no?  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** Cosas que fallan.  
**Jorge Wingeyer:** sí, sí, sí. Estamos  
**Diego Nelson:** Sí, sí.  
**Jorge Wingeyer:** e  
**Diego Nelson:** Para que puede ver que que haya habido una mala interpretación de de lo que nos pasó, digamos.  
**Jorge Wingeyer:** y sí, obviamente, o sea, pudo haber mal interpretado Gemini,  
**Diego Nelson:** Don don  
**Jorge Wingeyer:** don Google.  
**Diego Nelson:** Google, boludo, tengo que subir una app urgente,  
**Jorge Wingeyer:** Y subiste a cualquier,  
   
 

### 00:05:05 {#00:05:05}

   
**Diego Nelson:** bro.  
**Jorge Wingeyer:** pedirle ahí a que te arme un  
**Diego Nelson:** Y eso y eso no estoy por subir la la app de de mía,  
**Jorge Wingeyer:** snake  
**Diego Nelson:** digamos, de mi página en versión app.  
**Jorge Wingeyer:** inversión app.  
**Diego Nelson:** Ahí le pongo ahí ya subí un par de setas ahí para que pueda tipo escuchar digamos  
**Jorge Wingeyer:** Está bien,  
**Diego Nelson:** online rápido así ya porque si no voy a  
**Jorge Wingeyer:** me parece bien. Si querés seguir escuchando,  
**Diego Nelson:** perderle  
**Jorge Wingeyer:** si querés seguir escuchando, suscribite. Sí,  
**Diego Nelson:** estaría y queres escuchar en alta  
**Jorge Wingeyer:** bro. Aquí está  
**Diego Nelson:** calidad qué bueno es  
**Jorge Wingeyer:** claro.  
**Diego Nelson:** despuésa que te iba a  
**Jorge Wingeyer:** La idea. ¿Qué hacías?  
**Diego Nelson:** Sí, porque si no voy a perder la los $25, ¿verdad? Maldito Google. Cara arrugada.  
**Jorge Wingeyer:** C.  
**Diego Nelson:** Después faltaría pagar la de Apple. está sonciando, pero para publicar en Android ya tenemos  
**Jorge Wingeyer:** Bien, bien, bien, bien, bien. Eh, ¿cuál era el que Swift? Ahí está.  
   
 

### 00:06:24 {#00:06:24}

   
**Jorge Wingeyer:** Swift era el que se podía empezar a programar en Android también ahora de a poquito.  
**Diego Nelson:** en C podía empezar a programar. para Andre, no Andre, para Andre,  
**Jorge Wingeyer:** Claro. Para Andre.  
**Diego Nelson:** pero todavía está mu verde todavía muy básico.  
**Jorge Wingeyer:** Le falta un poco.  
**Diego Nelson:** Hay que seguir no más con con  
**Jorge Wingeyer:** React.  
**Diego Nelson:** Reco.  
**Jorge Wingeyer:** Está bien. Ay, bro, creo que me estoy por ir al baño antes que llegue el otro. Falta un minuto.  
**Diego Nelson:** Casate, loco.  
**Jorge Wingeyer:** Estoy tomando mucho mate y agua. Cuando estoy en la oficina tomo mucho de mucho líquido.  
**Diego Nelson:** Te digo yo, no.  
**Jorge Wingeyer:** Ah, I'm back.  
**Diego Nelson:** Ya te salió ahí la queriendo ingresar porque no sé qué me hizo acá. Se meceró. No le pude aceptado.  
**Jorge Wingeyer:** A ver,  
**Diego Nelson:** No,  
**Jorge Wingeyer:** dos personas más invitadas, pero no aparece todavía. Bruno chatear con este invitado  
**Diego Nelson:** a mí me salió acá recién la notificación y de que hice, no sé qué  
**Jorge Wingeyer:** dice.  
**Diego Nelson:** hice.  
**Jorge Wingeyer:** Me sale está en línea.  
**Diego Nelson:** Solo nos  
**Jorge Wingeyer:** Romina de Ah,  
   
 

### 00:09:01

   
**Diego Nelson:** matamos.  
**Jorge Wingeyer:** no, Romina de Benedetti es la que me aparecía el cartelito para  
**Diego Nelson:** Sí,  
**Jorge Wingeyer:** chatear.  
**Diego Nelson:** que ingrese de vuelta. Escúchame, E permitivosa,  
**Jorge Wingeyer:** ¿Cómo? Eh,  
**Diego Nelson:** transmitivos.  
**Jorge Wingeyer:** no, bro, mi computadora se cuelga todo. Ya está colgada, de hecho.  
**Diego Nelson:** Ay, hola. Escucha,  
**Jorge Wingeyer:** Eh,  
**Diego Nelson:** habla, hablá y yo voy metiendo si te trabajo,  
**Jorge Wingeyer:** bueno,  
**Diego Nelson:** ¿eh?  
**Jorge Wingeyer:** dale.  
**Diego Nelson:** ¿Qué onda? Ahí las metí. Yo también. ¿Qué onda,  
**Jorge Wingeyer:** Tirse.  
**Diego Nelson:** loco?  
**Jorge Wingeyer:** ¿Qué onda, bro? ¿Será que él tiene problema o nosotros?  
**Diego Nelson:** Eh, yo calculo que puede llegar a ser, él tiene correo de de Hotmail, ¿no? de capaz puede ser eso, ¿no?  
**Jorge Wingeyer:** Pero él ingresó la semana pasada, la última vez con  
**Diego Nelson:** Sí, sí, sí, sí. Viste, pero puede falchar. Pare de sufrir. Pare de sufrir. Ay, me pide permiso para compartir poronga.  
   
 

### 00:12:30 {#00:12:30}

   
**Jorge Wingeyer:** Hola, Bruno.  
**bruno peroni:** Buenas, buenas. Hola.  
**Jorge Wingeyer:** ¿Cómo estás? ¿Tal bien?  
**bruno peroni:** Todo bien, todo bien por suerte ustedes.  
**Jorge Wingeyer:** Me alegro. Entonces, ojalá siga así. Anduvo la lluvia por aqu lados.  
**bruno peroni:** Sí, sí, estuvo, estuvo duro, che. Estuvo duro duro.  
**Jorge Wingeyer:** Igual acá que está queriendo,  
**bruno peroni:** Nada así.  
**Jorge Wingeyer:** no sé, salir el solo, qué quiere hacer, pero está medio loco el clima. ¿Pudiste ver algo del  
**bruno peroni:** Sí, sí, sí pude ver.  
**Jorge Wingeyer:** sistema?  
**bruno peroni:** Eh, estuve cargando nuevos pasajeros. Eh, estuve viendo y hubo un par de cositas que no las pude hacer, ¿sí? eh que me quedaron pendientes. Y el tema es lo siguiente. Lo que no puedo hacer es el tema de del expediente. Sí,  
**Diego Nelson:** Ok.  
**bruno peroni:** porque yo eh no sé cómo cargar un expediente nuevo.  
**Jorge Wingeyer:** El expediente nuevo se genera automáticamente. O sea, vos creá una cotización,  
**bruno peroni:** Sí.  
**Jorge Wingeyer:** una vez que la creas, que vos le vas cargándolos al el aéreo, el hotel, el eso la la asistencia viajero, transporte, todo eso, eh,  
   
 

### 00:13:49 {#00:13:49}

   
**bruno peroni:** Voilà.  
**Jorge Wingeyer:** se lo envías al al cliente, una vez que te lo acepta, vos ahí lo marcas como ganada. A ver, acá Diego está ahí.  
**Diego Nelson:** Sí, ahí te mostrando vez, eh, Bruno. Acá tengo una una copitación creada, tipoamos un vuelo cualquiera. Eh, creo tengo el orina. Sí, esto. Eh, eh,  
**Jorge Wingeyer:** No te va porque la fecha de vuelta es anterior a la de  
**Diego Nelson:** sí, me mandó  
**Jorge Wingeyer:** salida  
**Diego Nelson:** cualquiera.  
**Jorge Wingeyer:** con 2019\.  
**Diego Nelson:** No, per 2019\. Bien. Eh, una vez que está creada toda la cotización, todos los datos que vos tengas acá, cuando vos le das eh ganada, ahí automáticamente acá te aparece ir al expediente y ahí ya te llegó al expediente.  
**bruno peroni:** dijeron. Sí, hasta ahí llegué. Eso lo hice. Sí. Eh, el tema es que, por ejemplo, yo en el expediente eh yo tengo eh puse el costo, ¿sí? Eh, y puse la venta, el precio de ventas, pero no me discrimina, digamos. Eh, ahí me aparece en el verde, me aparece total cobrado, ¿sí?  
**Diego Nelson:** Aha.  
   
 

### 00:15:20

   
**bruno peroni:** En finanzas y después eh no me aparece el costo de no pude filtrarlo el costo de lo que me sale el la venta, o sea, lo que me salió el neto, digamos.  
**Diego Nelson:** A ver,  
**Jorge Wingeyer:** A ver si no te estoy entendiendo,  
**Diego Nelson:** es  
**bruno peroni:** ustedes poder entrar al  
**Jorge Wingeyer:** eh. Eh,  
**bruno peroni:** mío.  
**Jorge Wingeyer:** sí, vos tenés que dar compartir pantalla n más acá  
**Diego Nelson:** eh compartir.  
**bruno peroni:** Bueno, para  
**Jorge Wingeyer:** abajo,  
**bruno peroni:** qué  
**Jorge Wingeyer:** al lado de la carita.  
**bruno peroni:** compartir pantalla. Sí, ese justo ese es una venta que hice el otro día.  
**Jorge Wingeyer:** Bien.  
**bruno peroni:** Sí. Eh,  
**Diego Nelson:** Mhm.  
**bruno peroni:** donde yo pongo eh, a ver, pongo lo que vale, sí, lo que le cobré $640, pero cuando eh acá puse el costo que es  
**Diego Nelson:** Mhm.  
**bruno peroni:** 536,62, en ese caso, ¿dónde me figura las la ganancia, digámoslo así?  
**Jorge Wingeyer:** Bien, ahí abajo, si vos te fijas un poquito más, bajas, bajá, bajá.  
**bruno peroni:** Sí.  
**Jorge Wingeyer:** Acá debería aparecerte el movimiento financiero. Se te debería ver, capaz que no se subió la última versión.  
   
 

### 00:16:54 {#00:16:54}

   
**Jorge Wingeyer:** Puede ser, Diego. Acá se te debería haber aparecido automáticamente el haber cargado automáticamente  
**Diego Nelson:** No.  
**Jorge Wingeyer:** el eh tu tu costo, lo que vos pagastamos al proveedor para que te  
**bruno peroni:** No,  
**Diego Nelson:** No,  
**Jorge Wingeyer:** aparezca.  
**Diego Nelson:** pero registraste el egreso que pagaste al  
**bruno peroni:** eh,  
**Jorge Wingeyer:** No pasa que lo que yo te digo,  
**bruno peroni:** no.  
**Jorge Wingeyer:** eso se carga automáticamente.  
**Diego Nelson:** proveedor.  
**Jorge Wingeyer:** Yo lo puse para que lo carga automático. Una vez que pone ganada la cotización, se le cargan automáticamente los egresos y él después tiene que cambiar en estado apagado no más cuando le paga al proveedor.  
**Diego Nelson:** Voy a revisar cre  
**Jorge Wingeyer:** Sí, porque eso te Diego eh, perdón, Bruno, eso te debería haber cargado. Ese fue un último cambio que se hizo a último momento, que una vez que vos eh la cotización pasa estado ganada ahí en en el expediente se te cargan automáticamente todos los los pagos que vos deberías hacer que quedan pendiente hasta que vos le asignes que ya pagaste al proveedor ahí. Por eso no lo estás viendo, pero debería debería cargarse solo. En este caso que bueno, no se cargó solo.  
   
 

### 00:18:10 {#00:18:10}

   
**Jorge Wingeyer:** Si vos bajas un poco más la pantalla,  
**Diego Nelson:** Bien.  
**bruno peroni:** Sí.  
**Jorge Wingeyer:** eh lo podés registrar de forma manual, igual en poner registrar egreso, pero la idea era que se te cargue solo automáticamente.  
**bruno peroni:** Bien.  
**Jorge Wingeyer:** Vamos a revisar si no se subió el último cambio.  
**bruno peroni:** Eh,  
**Jorge Wingeyer:** Es muy probable que haya pasado eso no más.  
**Diego Nelson:** S. Ya no tengo nada cambios para mandar limpiando.  
**Jorge Wingeyer:** Voy a revisar yo entonces en los míos.  
**Diego Nelson:** Sí.  
**bruno peroni:** yo lo que quiero consultar es cómo hago para en estas en  
**Jorge Wingeyer:** Sí.  
**bruno peroni:** las en las cotizaciones, digamos. ¿Cómo hago para saber la lo que yo coticé y lo que yo cerré, digamos? O sea, por ahí quiero registrar, pasé tal tal presupuesto, pero ese no lo cerré, no cerré la venta. ¿Cómo hago para registrarlo también para tenerlo?  
**Jorge Wingeyer:** en el caso de que, perdón, eh, quedó perdida o la pod que vos modificas el precio para A ver,  
**bruno peroni:** O sea, yo a vos te paso hoy un presupuesto de Puntacana para julio. Pasaron dos semanas. Vos no cerr no me cerraste.  
**Jorge Wingeyer:** sí.  
   
 

### 00:19:25

   
**bruno peroni:** Yo no cerré la venta,  
**Diego Nelson:** Oh.  
**bruno peroni:** el pasajero vuelve a aparecer y me dice, "Mira, ahora sí voy. Yo tengo que recotizarle de nuevo.  
**Jorge Wingeyer:** Claro,  
**bruno peroni:** Eso lo puedo cargar para saber qué le había pasado antes  
**Jorge Wingeyer:** claro. Es eh sí. Ah, bueno, si eso no, ese caso no lo contemplamos, eh, sí lo podés volver a modificar al precio, pero no te el sistema así como está hoy no no no te va no te va a marcar el historial si vos modificaste el precio, si vos subís de vuelta un poquito la pantalla.  
**bruno peroni:** Sí.  
**Jorge Wingeyer:** Ahí está. pones en cotización, eh, no, perdón, andar expediente y eh abrí el expediente que estábamos mirando. Fíjate que ahí en finanzas dice origen, cotización dos. Si es escrito ahí,  
**bruno peroni:** Sí.  
**Jorge Wingeyer:** te va a mandar de vuelta la cotización, la puedes cambiar,  
**bruno peroni:** Mhm.  
**Jorge Wingeyer:** ponerla en estado borrador nuevamente el de ganada a borrador ahí en estado.  
**bruno peroni:** Acá  
**Jorge Wingeyer:** Eh, pones en borrador y te va a permitir editarla de vuelta,  
**bruno peroni:** sí.  
   
 

### 00:20:41 {#00:20:41}

   
**Jorge Wingeyer:** pero si no te va a registrar el cambio de precio. Podríamos podríamos ver  
**bruno peroni:** Perfecto, perfecto. Sí. Eh, a mí me interesa, o sea, me interesaría ver si si podemos llevar eso historial, porque a veces la gente me aparece eh no no cierra el toque y tengo que pasarle dos o tres veces el el mismo presupuesto. Como dependiendo la fecha, como se acerca julio siempre en julio de un día para el otro puede variar. Entonces, como para tener referencia de cuánto varió, lo que yo le había pasado anterior a ahora, digamos.  
**Diego Nelson:** Bien, bien, bien, bien. E, ¿cómo es? ¿Queréis también que se que se muestre la variación ahí en los precios que el total o eso  
**bruno peroni:** Sí,  
**Diego Nelson:** o solamente la historial?  
**bruno peroni:** sí, sí, porque a veces eh a lo que voy con esto principalmente por ahí es eh no sé, el vuelo me cambió $100 y yo compenso con lo que le estaba ganando para  
**Diego Nelson:** Mhm.  
**bruno peroni:** cerrarlo sí o sí, decirle sí, sí está igual, gano un poco menos, pero lo cierro ya. Eh, bueno, a ver si la diferencia es bastante. Mirá,  
**Diego Nelson:** Mhm.  
**bruno peroni:** ya son 500 horas diferentes a lo que te había pasado el viernes pasado.  
   
 

### 00:21:54 {#00:21:54}

   
**bruno peroni:** Sí. Entonces, por ahí es eso lo que me interesa saber  
**Diego Nelson:** Mira.  
**bruno peroni:** y sí,  
**Diego Nelson:** y y el tipo el porcentaje de diferencia también.  
**bruno peroni:** sí, sí. O el porcentaje o el monto con que me cualquiera de las dos está bien y no hay ningún problema.  
**Diego Nelson:** Okay, bien,  
**bruno peroni:** Me sirve,  
**Diego Nelson:** bien. Está  
**Jorge Wingeyer:** Sí, se lo se lo agrega,  
**bruno peroni:** ¿eh?  
**Jorge Wingeyer:** no hay problema.  
**bruno peroni:** Bueno, ese por un lado.  
**Diego Nelson:** perfecto.  
**bruno peroni:** Después hay un par el tema de nosotros acá en la oficina somos dos personas, eh, y yo quería saber si pues se puede con el mismo correo, porque la agencia tiene un solo correo, digamos, tener dos usuarios diferentes, o sea, saber qué cotización hice yo y saber qué cotización hizo Gerardo, que es el otro chico que trabaja acá. Pero hay un solo correo de la oficina, digamos.  
**Diego Nelson:** Sí, para levantar usuarios sí o sí tienen que ser distintos. Eso no se puede no se puede digamos eh si no cómo lo vamos a identificar digamos. ¿Se entiende? Si o sí necesitamos que si ponemos el mismo correo sea el sistema, ¿no? Primero no más saber cuál de los dos estás frente a la computadora.  
   
 

### 00:23:05 {#00:23:05}

   
**bruno peroni:** Claro.  
**Diego Nelson:** Sí o sí tienen que ser un correo, pero igual es es algo interno no más, así que es para identificarlo.  
**Jorge Wingeyer:** usar un correo ficticio, digamos.  
**Diego Nelson:** Sí, sí. No, no, o sea, no se envía ningún correo ni nada,  
**bruno peroni:** Bien.  
**Diego Nelson:** digamos.  
**bruno peroni:** Eh, entonces ahí en ese caso lo que le digo es que ponga el suyo personal, por ejemplo, y arranque con otro  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** Sí,  
**Jorge Wingeyer:** O sí, sí. Puedes el personal o si quieres usar,  
**Diego Nelson:** sí.  
**bruno peroni:** usuario.  
**Jorge Wingeyer:** si no quiere usar el personal, le puede ofrecer que ponga, no sé, ventas@totem.com, no sé, por darte un ejemplo. Eso ya lo lo pueden manejar  
**bruno peroni:** Porque claro,  
**Jorge Wingeyer:** ustedes.  
**bruno peroni:** en realidad porque eso va de la mano con una de las funciones que le había pedido, que es la discriminación de la de la de las comisiones, digamos,  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** Sí.  
**bruno peroni:** que que vi que está, vi que figura, pero justamente me surgió este esta pregunta, digamos, del usuario nuevo para para que  
**Diego Nelson:** Sí, sí, sí, sí, sí, sí. Bueno, sí, sí, eso está funcionando,  
   
 

### 00:23:56 {#00:23:56}

   
**bruno peroni:** generalmente  
**Diego Nelson:** o sea, hicimos las pruebas con distintos usuarios y funciona así, o sea, discrimina por usuario.  
**Jorge Wingeyer:** Sí.  
**bruno peroni:** perfecto.  
**Jorge Wingeyer:** Este, a vos no más no te una aclaración por la duda, a vos no te va no te cobra comisión, o sea, no te marca una comisión, solamente lo que tienen el rol de agentes.  
**bruno peroni:** Bien, perfecto, perfecto. E bueno, después hay otra cosa que a mí me serviría un montón es que en cuando yo cargo los pasajeros, ¿sí? eh que bueno estuve viendo y y me sirve toda la información que hay. Eh, me me sería muy útil que me permitas eh cargarle el la foto del pasaporte. ¿Sí? ¿Por qué? Porque, por ejemplo, o sea, yo pongo mi eh completo los datos,  
**Diego Nelson:** Mhm.  
**bruno peroni:** pongo la foto, el pasaporte, eh primero me sirve para controlar que yo haya escrito bien en la base de datos. Sí, por ahí hay algunos más complicados,  
**Diego Nelson:** Mhm.  
**bruno peroni:** eh, y segundo, hay reservas, por ejemplo, lo que es los tour de Europa, que te piden que adjuntes la foto del pasaporte. Entonces, que tú la puedas tener en el archivo y descargar directamente para subirla por mail a cuando tenga que tomar una  
   
 

### 00:25:04 {#00:25:04}

   
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** Bien,  
**bruno peroni:** reserva.  
**Jorge Wingeyer:** perfecto.  
**Diego Nelson:** okay,  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** perfecto.  
**Jorge Wingeyer:** sí, sí.  
**Diego Nelson:** Sí, no hay problema en  
**bruno peroni:** Bien, bien. Y bueno,  
**Diego Nelson:** eso.  
**bruno peroni:** el tema de e no sé si yo no lo encontré o no está el tema del cash flow, ¿sí? del movimiento eh diario de caja  
**Jorge Wingeyer:** Es, bueno, diario, ¿no? Bueno, te figura en finanzas. Eh,  
**bruno peroni:** Ok.  
**Jorge Wingeyer:** no sé si revisaste, eso es el los movimientos de lo que van de los que van haciendo la la los pagos de los clientes y los y, o sea, vos los cobros que vos le hac a los clientes y los pagos que vos emitís a los No sé si sería eso o por ahí es otra cosa lo que estás necesitando.  
**bruno peroni:** Sí. Eh, yo eh lo que estoy necesitando es yo, a ver, e yo, por ejemplo, prácticamente el único movimiento administrativo que hago eh todos los  
**Jorge Wingeyer:** No.  
**bruno peroni:** días eh tiene que ver con ciertos gastos, o sea, hoy un pasajero me entregó $000, a veces lo pago al otro día o a veces pasan dos o tres semanas que que recién los deposito a los $,000.  
   
 

### 00:26:25

   
**bruno peroni:** Entonces yo eh voy llevando, voy a ingresar a $,000,  
**Diego Nelson:** Hm.  
**bruno peroni:** pero la salida capaz que es el mes que viene de esos  
**Jorge Wingeyer:** Bien, eso en expedientes.  
**bruno peroni:** $,000.  
**Jorge Wingeyer:** Si yo te vas a expedientes, así como registraste el pago de de este de Nora que vi que tenía,  
**bruno peroni:** Sí.  
**Jorge Wingeyer:** vos bajas y bajas, bajas y ahí en registrar el ingreso, vos registras el ingreso de de lo que te pagó y vos le pones te permite poner la fecha.  
**bruno peroni:** Dilan.  
**Jorge Wingeyer:** del de el día que fue y el y ahí se  
**bruno peroni:** Eh,  
**Jorge Wingeyer:** genera le puedes generar una factura incluso si quieres esa mismo,  
**Diego Nelson:** Vale.  
**Jorge Wingeyer:** que te dice la fecha del pago y eso te te impacta en  
**bruno peroni:** bien, bien,  
**Jorge Wingeyer:** finanzas.  
**bruno peroni:** bien. Sí, yo eh también te estoy con este tema de de del movimiento diario porque hay cosas de la agencia que que yo registro, como es el, por ejemplo, no sé, el pago de mis tarjetas personales, ¿sí? que lo registro como movimiento de la empresa, o sea, el sueldo, las comisiones, o sea, todo lo voy registrando de hay ciertas cosas que registro, ¿sí?  
   
 

### 00:27:40 {#00:27:40}

   
**bruno peroni:** eh que no es una venta, porque por ejemplo en este caso una eh pagarle yo no sé comisiones al al vendedor no es una venta. No sé cómo registrar eso, por ejemplo.  
**Diego Nelson:** Claro. Sí, sí, entiendo. Eh, sí, ahí, Jorge, vamos a tener que hacer una una pestaña nueva, digamos, de cash flow, digamos, y hacer como un historial de todo los  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** movimientos.  
**Jorge Wingeyer:** sí. Sí, habría que ver cómo se registra ese ese egreso  
**Diego Nelson:** Eh, sí, no, no es complicado. Se le da un nombre y una fecha y y el monto y ya se  
**Jorge Wingeyer:** y el motor.  
**Diego Nelson:** registra una descripción también y si quieres subir por ahí algún ticket, algo también. Vamos a ver.  
**bruno peroni:** Eh, sí,  
**Jorge Wingeyer:** Bien.  
**bruno peroni:** yo porque por ejemplo, perdón que los interrumpa, eh, Eh, o sea, yo la verdad que que bueno, uno de los motivos por el cual decidí contratar este es porque soy muy básico en el control, digamos, ¿sí? O sea,  
**Diego Nelson:** Hm.  
**bruno peroni:** usando lo el el quejito de de de barrio, me manejo así. Entonces, eh por ahí yo tengo todos los meses eh más o menos comparando con los meses anteriores de gastos y y entradas.  
   
 

### 00:29:03 {#00:29:03}

   
**bruno peroni:** Sí. O sea, bien simple. es eh entrada,  
**Diego Nelson:** Mhm.  
**bruno peroni:** salida y el concepto de lo que es. Me manejo así amo con una tabla de de tres columnas.  
**Jorge Wingeyer:** Sería un debe haber saldo más o menos una cosa.  
**bruno peroni:** Sí, sí, sí, algo así. Sí. Eh, y a mí me sirve mucho,  
**Diego Nelson:** M.  
**bruno peroni:** o sea, primero porque me acostumbré a manejarme así y segundo porque hay ciertas cosas que sí, como te digo, temiones, sueldos, eh ahí tengo una tarjeta que es exclusiva de la de la agencia que es para los equipajes y todo, o sea, esas cosas que no son ventas, pero que se termina tengo que registrarlas,  
**Diego Nelson:** Sí, sí,  
**bruno peroni:** digamos.  
**Jorge Wingeyer:** Claro.  
**Diego Nelson:** son son gastos.  
**Jorge Wingeyer:** Bien, perfecto.  
**Diego Nelson:** Bien, perfecto. Sí, te te hago te hago una consulta ahí volviendo un poquito con el tema de la de la imagen del pasaporte. Eh, solamente una carilla o necesita subir dos carillas.  
**bruno peroni:** No,  
**Diego Nelson:** No sé cómo cómo  
**bruno peroni:** siempre es una sola, siempre es la la única la única página de la foto porque es la que eh  
**Diego Nelson:** sola.  
**bruno peroni:** incluso a veces, por ejemplo, o sea, eh se ve borrosa, o sea, yo la pido, no, pero solamente es la una foto que es la la de la imagen donde está la la foto y esa página solamente es la única que me  
   
 

### 00:30:18 {#00:30:18}

   
**Diego Nelson:** Okay, okay, okay.  
**bruno peroni:** sirve.  
**Jorge Wingeyer:** Perfecto. ¿Qué más? Eh, no, bueno, por lo otro creo que bueno,  
**Diego Nelson:** Perfecto.  
**Jorge Wingeyer:** el la subida de voucher, eso también no sé no sé si tuviste oportunidad de probarlo,  
**bruno peroni:** No,  
**Jorge Wingeyer:** que son los documentos que vos subís ahí.  
**bruno peroni:** no, no.  
**Jorge Wingeyer:** Básicamente lo que vos subís son justamente los vouchers que que se le entrega a los pasajeros, eh, es reservas aéreos,  
**bruno peroni:** Eh eh bueno, todo eso justo eh no lo hice porque bueno, te digo, esta venta de de Nora fue lo único que que apareció en este tiempo,  
**Jorge Wingeyer:** Eh,  
**bruno peroni:** eh pero sí, ahora estoy estoy para para probar ciertas cosas que que hasta ahora no había no había podido hacerlo, ¿eh? Pero sí, como viene bastante tranquilo por ahora, mucho detalle no tuve. Creo que la semana que viene o finales de esta ya va a ser un poco más porque tengo un par de cositas ahí que a ver si las cierro o no la cierro donde voy a tener eh voy a tener la utilización más plena de todo,  
**Diego Nelson:** Mhm.  
**bruno peroni:** digamos, porque sí ya ya implica paquetes de varias personas que que están ahí y creo que las voy a cerrar, así que creo que esta esta semana va a ser voy a terminar de usar todas las opciones o voy a terminar de de investigar todo lo que lo que ocurre, digamos.  
   
 

### 00:31:37 {#00:31:37}

   
**Jorge Wingeyer:** Sí, bien, perfecto. Estoy pensando a ver si me queda algo por explicar.  
**Diego Nelson:** Sí, de de la parte reporte por ahí,  
**Jorge Wingeyer:** No, la parte a ver que voy a entrar acá al mío, que no me acuerdo bien la vista.  
**Diego Nelson:** No.  
**Jorge Wingeyer:** No tenía mucho, mucho más. Estos son lo un reporte de los últimos 6 meses que tenés de los movimientos que tuviste los últimos 6 meses abajo de todo con lo que le deberías pagar según  
**bruno peroni:** Mhm.  
**Jorge Wingeyer:** según la comisión de cada empleado. Acá te vaando cuando alguien haga una venta,  
**bruno peroni:** Ahá.  
**Jorge Wingeyer:** la comisión que le correspondería como para que vos lo tenga más más fácil de más fácil de acceso. Por ahí no lo tengo. Mirás n más ahí.  
**bruno peroni:** Perfecto, perfecto. E sí, bueno, era básicamente eso, eso porque después lo todo lo otro que que investigué me pareció superfácil de manejarlo y y a lo que yo voy,  
**Jorge Wingeyer:** Bien.  
**bruno peroni:** digamos, que que que tampoco soy un eh alguien que realiza un millón de controles, sino que que estoy mejorando esto y entonces mientras más fácil es, mejor me pareció. Y bueno, fue superfácil cargar los datos, el tema de cómo figura la información y cómo lo ves Me quedó supermodo hacerlo.  
   
 

### 00:32:59 {#00:32:59}

   
**Jorge Wingeyer:** Bien. Eh, yo te voy a pedir eh para mostrarte una por ahí que son detalles no más que tienen el sistema que eh si Diego puede compartir su pantalla que vi que tenía un vuelo hoy próximo  
**bruno peroni:** Mhm.  
**Jorge Wingeyer:** a salir para que para que vos, Bruno, lo puedas ver como cómo lo poder ver de forma fácil. En el dashboard vi que tenías Diego,  
**Diego Nelson:** Bueno,  
**Jorge Wingeyer:** fíjate que ahí arriba te aparece eh los checkins que que tenés ese día, que el que tus clientes tienen ese día. Entonces, vos le puedes avisar, o sea, dentro de las 24 horas te va a aparecer ya a vos el checking,  
**Diego Nelson:** que  
**Jorge Wingeyer:** por ejemplo, en este caso de Juan López que tiene que ir de 6 a Miami. Entonces, vos le puedes avisar, eh, Juan, no te olvides, hacer tu chequino. No sé si se lo hac vos, pero es una un detallecito ahí para que vos lo tengas de fácil visualización.  
**bruno peroni:** Bien, bien. Eso es en el  
**Jorge Wingeyer:** Es en el dashw.  
**Diego Nelson:** en el dashboard. Sí,  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** sí, sí.  
**bruno peroni:** dashboard.  
**Diego Nelson:** como como una pequeña alerta de que te que te p Sí,  
   
 

### 00:34:07 {#00:34:07}

   
**Jorge Wingeyer:** alerta. Eh, lo mismo que habías pedido también, perdón, Diego, en el que habías pedido las alertas para los cumpleaños.  
**Diego Nelson:** ya  
**bruno peroni:** Sí, sí, sí.  
**Jorge Wingeyer:** Acá lo tené en el recuadro este  
**bruno peroni:** Lo vi, lo vi. todos los pasajeros que había cargado.  
**Jorge Wingeyer:** también.  
**bruno peroni:** Justo el viernes me salió el cumpleaños, así que la verdad que que si lo vi ahí lo aparecía eso.  
**Jorge Wingeyer:** Bien, perfecto.  
**Diego Nelson:** bien. Eh, bueno, después no sé si viste esta parte de configuración. E acá, acá en esto le poner el porcentaje que va que va a ser de comisión, cuánto le va a pagar.  
**bruno peroni:** Mhm.  
**Diego Nelson:** Y esto acá, ¿cómo se va a pagar? Si se va a pagar solamente los expedientes que ya están ganados, si va a ser sobre todos los expedientes, incluido cotización y todo eso, o sea, o solamente sobre dinero real ingresado, o sea, únicamente entró esta plata por más que haya expedientes cerrados.  
**bruno peroni:** Ah, bien, bien, perfecto, perfecto. Eh, si, eso no lo eso no lo había visto. E bien,  
**Diego Nelson:** Sí, sí, es la base de cálculo.  
**bruno peroni:** perfecto.  
   
 

### 00:35:12 {#00:35:12}

   
**Diego Nelson:** ¿Cómo calcula este 15% después  
**Jorge Wingeyer:** Claro, en base lo que vos selecciones ahí te va a calcular el el 15,  
**Diego Nelson:** de  
**Jorge Wingeyer:** el porcentaje que vos pongas ahí.  
**bruno peroni:** Bien, bien, bien, bien.  
**Diego Nelson:** mira acá tengo un ejemplo de comisión acá al  
**bruno peroni:** Perfecto.  
**Diego Nelson:** final? Este está con el 15%.  
**bruno peroni:** Bien, bien, bien, bien. Eh, sí, sí, sí, eso había visto,  
**Diego Nelson:** Factura.  
**bruno peroni:** había visto como lo de cargar eh me sirve que pueda irdeando de acuerdo al expediente porque dependiendo de lo que se vende es la comisión también y eso eso lo vi. Eh, está bueno. Así que porque no todas las ventas llevan el mismo el mismo porcentaje de comisión.  
**Diego Nelson:** Mira, esto esto es lo que vos quería ver, por ejemplo, lo de la ganancia. Está cobrado, pagado. Está esto lo que ingresó, esto lo que egresó y acá te pone la ganancia igual que acá arriba, ¿ves?  
**bruno peroni:** Perfecto. Sí, sí,  
**Diego Nelson:** Y después, bueno, las facturas también si generan factura.  
**bruno peroni:** sí,  
**Diego Nelson:** Bueno, ¿cuál factura? Acá hay factura sin cobrar, por  
**bruno peroni:** bien.  
   
 

### 00:36:27 {#00:36:27}

   
**Diego Nelson:** ejemplo.  
**bruno peroni:** Eh, sí, factura. justamente tengo que hacer esta semana tengo que hacer dos, así que todavía no hice ninguna, eh, así que bueno, esa parte no la había visto, pero directamente desde el expediente lo  
**Jorge Wingeyer:** Claro. Sí, sí.  
**Diego Nelson:** Sí, sí. A ver si tengo.  
**Jorge Wingeyer:** Abajo de todo tenés la parte de factura y vos podés ir cargando las facturas que vaya que vayas haciendo.  
**bruno peroni:** hago.  
**Diego Nelson:** Bueno, acá está acá tengo un movimiento. Acá tengo un egreso que se pagó de los niños argentino, un vuelo. ¿Y cuánto le cobraste al cliente?  
**bruno peroni:** Bien.  
**Diego Nelson:** Y acá está el detalle. Bien. Acá está la ganancia. Esto lo que vos preguntabas la ganancia, pero se hace después que vos pusiste un  
**bruno peroni:** Perfecto, perfecto.  
**Diego Nelson:** egreso.  
**bruno peroni:** Entonces, eh esto era lo que me estaba faltando en el otro, poner el egreso manual,  
**Jorge Wingeyer:** Sí.  
**bruno peroni:** digamos, de de  
**Jorge Wingeyer:** Sí, hay que ver, hay que ver, digamos, por qué no no te cargó solo,  
**Diego Nelson:** Claro.  
**Jorge Wingeyer:** si hay una versión desactualizada o qué pasó,  
   
 

### 00:37:21 {#00:37:21}

   
**bruno peroni:** de  
**Jorge Wingeyer:** pero pero te lo debería haber traído solo.  
**Diego Nelson:** Sí, igual para mí, para que sea correcto, debería ser tipo manual porque es eh plata que sale, digamos, no es no es no es un supuesto que va a salir,  
**Jorge Wingeyer:** como quedan. No, no, no, por eso se cargan. Yo le había puesto para que se carguen justamente de forma automática,  
**Diego Nelson:** digamos.  
**Jorge Wingeyer:** pero en estado pendiente y vos le das el lo cambias el estado apagado, digamos, cuando cuando hagas el pago efectivo.  
**Diego Nelson:** Cabro, cabrón.  
**Jorge Wingeyer:** A ver, no, no sé si tenemos uno en estado borrador, Diego. de créale  
**Diego Nelson:** enter  
**Jorge Wingeyer:** algo.  
**Diego Nelson:** Eh,  
**Jorge Wingeyer:** le pasaje a ganada expediente y ahí te Sí,  
**Diego Nelson:** sí,  
**Jorge Wingeyer:** ahí se carga solo y te queda en estado  
**Diego Nelson:** sí,  
**Jorge Wingeyer:** pendiente.  
**Diego Nelson:** ahí se cargó.  
**Jorge Wingeyer:** Bien. Sí, hay que ver. Capaz que no se subió n más o no sé qué habrá  
**Diego Nelson:** Sí, sí, sí.  
**Jorge Wingeyer:** pasado.  
**Diego Nelson:** E sí, vamos a revisar. ¿Qué pasó?  
**Jorge Wingeyer:** Bien.  
   
 

### 00:38:58 {#00:38:58}

   
**Jorge Wingeyer:** Eh, no sé si ten alguna duda, Bruno.  
**bruno peroni:** Eh, no, no era e era eso y ah me el tema de del pago mensual, digamos. Eh, quería saber si empezó a correr desde este o es después que finalice el periodo de  
**Diego Nelson:** Eh, no,  
**bruno peroni:** prueba.  
**Diego Nelson:** no es sobre de este sobre la fecha esa de que arrancamos  
**bruno peroni:** Bien, perfecto.  
**Diego Nelson:** hasta la próxima fecha.  
**bruno peroni:** Ese no lo había pagado, así que ahora lo lo hago la transferencia de  
**Jorge Wingeyer:** Sí. Bruno, te consulto.  
**bruno peroni:** eso.  
**Jorge Wingeyer:** Yo todavía no te hice la factura. Te hago la factura por el total del sistema.  
**bruno peroni:** Sí, sí, sí, sí. Eh,  
**Jorge Wingeyer:** Se me estaba olvidando de consultarte todos estos días y me  
**bruno peroni:** yo no yo con respecto al tema de facturas, eh,  
**Jorge Wingeyer:** acordé.  
**bruno peroni:** o me haces una sola del monto total o me hacés mitad y mitad para el mes que viene. Eso como vos te quede cómodo, a mí no me no me representa ninguna diferencia, digamos. Por ahí si a vos te sirve hacerlo todo un mes, lo hacemos. Y si te sirve hacer mitad un mes y mitad otro, cero problema.  
   
 

### 00:40:03 {#00:40:03}

   
**Jorge Wingeyer:** Bien, perfecto. Buenísimo, Bruno. Gracias. Eh, yo no tengo más, creo que más  
**Diego Nelson:** Sí, sí, sí. No sé, no sé si te queda alguna otra  
**Jorge Wingeyer:** nada.  
**bruno peroni:** Verdad que que que ahora todo bien y como les digo,  
**Diego Nelson:** duda.  
**bruno peroni:** esta semana posiblemente investiga absolutamente todo. Tengo creo que voy a tener más movimiento que la semana pasada y que estos días, así que ya voy a ver cualquier otra cosita para para poder consultarles,  
**Diego Nelson:** Sí.  
**bruno peroni:** pero hasta ahora es todo lo que tenía en dud.  
**Jorge Wingeyer:** Perfecto. Bueno, igual nosotros te quedamos atento también a a cualquier cosita que te surja, digamos, con el con el uso que cuando empiezas a utilizar más seguido con con las características. Eh, quedamos  
**Diego Nelson:** Sí, sí, sí, sí. Eh, ahí, bueno,  
**Jorge Wingeyer:** atentos.  
**Diego Nelson:** según lo lo el presupuesto te pasé, tenés tr meses, digamos, para hacer cambios grandes. Hm. como por ejemplo esta la nueva pestaña esta de cash flow, por ejemplo. Después de eso ya nos limitamos ya después de los tres meses ya sería eh correcciones, digamos, o pequeños cambios, digamos, y de mantenimiento y esas cosas, actualizaciones por ahí.  
   
 

### 00:41:12

   
**Diego Nelson:** Bueno,  
**Jorge Wingeyer:** Mantenimiento.  
**Diego Nelson:** el software se va actualizando las dependencias, entonces hay que actualizarlo también y esas cosas. E y ya si quiere hacer cambios grandes, bueno, ahí sí se se vuelve a a presupuestar esa parte.  
**bruno peroni:** Perfecto, perfecto. Clarísimo,  
**Jorge Wingeyer:** Perfecto.  
**bruno peroni:** clarísimo.  
**Jorge Wingeyer:** Eh, bueno, Bruno, entonces quedamos atentos a cualquier inquietud que  
**Diego Nelson:** Bien,  
**Jorge Wingeyer:** tengas a  
**bruno peroni:** Perfecto. Muchísimas gracias, muy amable como siempre.  
**Diego Nelson:** graciaso.  
**Jorge Wingeyer:** vos.  
**bruno peroni:** Chicos,  
**Diego Nelson:** Nos vemos.  
**bruno peroni:** nos vemos.  
**Diego Nelson:** Chao.  
**Jorge Wingeyer:** Excelente.  
**Diego Nelson:** Este sistema no tiene errores, ¿verdad? Creo que es el primero que hacemos sin  
**Jorge Wingeyer:** Sí que faltaron cositas. No,  
**Diego Nelson:** errores.  
**Jorge Wingeyer:** hay que ver eso que habrá pasado. No se habrá actualizado algo. ¿Está seguro que no se habrá mandado a no habrá mandado quedó en def no más?  
**Diego Nelson:** No, si no tengo, no tengo nada. Está todo merchado. Devi y están juntos. Ahí te paso una capturita.  
**Jorge Wingeyer:** Porque al al yo le puse así porque para que para que sea si no se olvid por lo menos te aparece  
   
 

### 00:42:30

   
**Diego Nelson:** Vamos,  
**Jorge Wingeyer:** se da.  
**Diego Nelson:** vamos nosotros podemos entrar al sistema. Bueno, qué hizo pendiente  
**Jorge Wingeyer:** Mhm.  
**Diego Nelson:** compartía,  
**Jorge Wingeyer:** ¿Qué tal? Te confundías y entrabas al de él sin querer, ¿eh? Te confundí.  
**Diego Nelson:** deberíamos poder entrar. ¿Qué cargó acá? Cargo un vuelo.  
**Jorge Wingeyer:** Ponele, cambiale a borrador y Ah, nada que ver. Subile.  
**Diego Nelson:** No tiene no tiene un proveedor asignado. Ah, no,  
**Jorge Wingeyer:** No, no, no, porque este es pago,  
**Diego Nelson:** este es cobra.  
**Jorge Wingeyer:** ¿eh? O sea, él cobró.  
**Diego Nelson:** Claro, este es cobra. No es, no es, no es, no es pago. Activarse tendría  
**Jorge Wingeyer:** Claro, por eso se se le no le creó automáticamente el el lo que él debería  
**Diego Nelson:** que  
**Jorge Wingeyer:** pagar, que sería ese monto.  
**Diego Nelson:** sí,  
**Jorge Wingeyer:** Si vos le  
**Diego Nelson:** si no si no este un lindo caso para meter un WF,  
**Jorge Wingeyer:** cambias,  
**Diego Nelson:** ¿no? Es que justamente el Wflow es para eso, digamos, para hacer estas cosas así de movimiento de tarasca.  
   
 

### 00:43:51 {#00:43:51}

   
**Diego Nelson:** Y a ver, el otro de acá tiene  
**Jorge Wingeyer:** no tiene nada.  
**Diego Nelson:** uno pendiente y tiene un voto  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** encima soy yo el que vendió.  
**Jorge Wingeyer:** Ay, este está claro. Él no le limpiaste la base. Ah, no, claro, registró 3500 lo la concitación.  
**Diego Nelson:** Ya, hice yo. Acá está hay que limpiarle la base de todo,  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** estas cositas.  
**Jorge Wingeyer:** eso no te qui eso lo vi con se me cuando él estaba mostrando el sistema.  
**Diego Nelson:** 13 13  
**Jorge Wingeyer:** Sí, por la fecha. Este, no sabía si decir, preguntarte ahí o o ahora eh,  
**Diego Nelson:** 14  
**Jorge Wingeyer:** si él que cargue ya todo con los datos reales o que lo o lo que lo pruebe y después se leía,  
**Diego Nelson:** igual yo le voy a eliminar este Expediente número uno.  
**Jorge Wingeyer:** eh,  
**Diego Nelson:** Bueno, comisiona Jorgito o no.  
**Jorge Wingeyer:** Ah, sí, que sacar eso. Era urgente. Ya mismo. Si puedes  
**Diego Nelson:** Y no te cambio,  
**Jorge Wingeyer:** sacarlo,  
**Diego Nelson:** te cambio el rol porque si te  
**Jorge Wingeyer:** eh,  
   
 

### 00:45:40 {#00:45:40}

   
**Diego Nelson:** saca no puedo ingresar cambiar el rol  
**Jorge Wingeyer:** no, ya mismo digo,  
**Diego Nelson:** más.  
**Jorge Wingeyer:** sacar ese movimiento, digamos, ese ese esa cotización, ese expediente.  
**Diego Nelson:** Es que no no hay no hay una cotización, o sea, vos aparecí porque te habré cambiado el rol a coso a como gente, por eso aparece con cero.  
**Jorge Wingeyer:** Ah, bien. Sí,  
**Diego Nelson:** Este este sistema no tiene errores,  
**Jorge Wingeyer:** pero che lindo trabajar con  
**Diego Nelson:** ¿verdad?  
**Jorge Wingeyer:** este tipo de gente, bro, que que entiende, que acepta, que está dispuesto a pagar, digamos,  
**Diego Nelson:** Sí,  
**Jorge Wingeyer:** que tiene madores historia.  
**Diego Nelson:** así es  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** lindo.  
**Jorge Wingeyer:** hablando dispuesto a pagar ya le decir a Ch que pasó con con el  
**Diego Nelson:** Sí, acá está.  
**Jorge Wingeyer:** intendente.  
**Diego Nelson:** Admin. A ver, ¿dónde estabas? ¿Dónde está? Finanzas. Listo,  
**Jorge Wingeyer:** Bien.  
**Diego Nelson:** desapareciste.  
**Jorge Wingeyer:** Qué raro. Entonces, bro, ¿por qué no le  
**Diego Nelson:** Sí,  
**Jorge Wingeyer:** dice que Chobo? que los llame, bro. A mí me da una vergüenza.  
   
 

### 00:47:29 {#00:47:29}

   
**Jorge Wingeyer:** ¿Vos te animado a hablarle? Te paso el contacto.  
**Diego Nelson:** Sí, te pido por  
**Jorge Wingeyer:** Decirle, eh, hola,  
**Diego Nelson:** WhatsApp.  
**Jorge Wingeyer:** soy eh Marcelo Cimacho y me pasó tu número y me comentó que tenías un par de ideas que necesitabas desarrollar.  
**Diego Nelson:** Sí,  
**Jorge Wingeyer:** ¿En qué te podemosar?  
**Diego Nelson:** sí, sí, sí,  
**Jorge Wingeyer:** Te reenvío el número.  
**Diego Nelson:** sí. pasarme. Yo  
**Jorge Wingeyer:** A ver, para qué dice. Sí, boludo.  
**Diego Nelson:** mañana.  
**Jorge Wingeyer:** Mandar un mensaje. Mandale un mensaje y decirle que vos que tu contacto que yo te dije que que le escribas. Vos escribirle y el te va a decir que lo que quieres. Vamos. Dale,  
**Diego Nelson:** Sí,  
**Jorge Wingeyer:** no  
**Diego Nelson:** mandar.  
**Jorge Wingeyer:** más.  
**Diego Nelson:** Muy bien. Anda lindo el sistemita  
**Jorge Wingeyer:** Rápido,  
**Diego Nelson:** este.  
**Jorge Wingeyer:** anda, rápido, rápido. A ver dónde está el  
**Diego Nelson:** Uh, mirá, mira, mira este pasajero.  
**Jorge Wingeyer:** contacto.  
**Diego Nelson:** Hay que hay que pagar  
**Jorge Wingeyer:** Ahora te mando el contacto.  
   
 

### 00:48:36

   
**Diego Nelson:** ahora.  
**Jorge Wingeyer:** Reenviar Die con el sol. Ay, tiene toda la base de datos trucha o son de  
**Diego Nelson:** Mm.  
**Jorge Wingeyer:** verdad.  
**Diego Nelson:** No, son de verdad le habrá puesto  
**Jorge Wingeyer:** Uy, que se tomó el trabajo el  
**Diego Nelson:** al  
**Jorge Wingeyer:** empleado.  
**Diego Nelson:** empleado.  
**Jorge Wingeyer:** Mira, capitanich captinich se  
**Diego Nelson:** Cetin otro Draco,  
**Jorge Wingeyer:** parece.  
**Diego Nelson:** Vertui. Estos son todos apellidos con plata.  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** Procop típico del interior.  
**Jorge Wingeyer:** Son todos gente de plata campo.  
**Diego Nelson:** Típico apellido interior como como Winer. Winker mira  
**Jorge Wingeyer:** Dip.  
**Diego Nelson:** para acá.  
**Jorge Wingeyer:** Sí, la mujer Lili, la  
**Diego Nelson:** Salvo Salvi.  
**Jorge Wingeyer:** hermana.  
**Diego Nelson:** Procopi cu Procopi ya no Procopi vamos sacarle todos los números de teléfono.  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** Un solo le puso. No podemos.  
**Jorge Wingeyer:** No puedo  
**Diego Nelson:** Yo no más puse,  
**Jorge Wingeyer:** matar.  
**Diego Nelson:** yo no más puse un mail truch. Uy, mira, este, hay que poner, hay que fondo. E ese me faltó,  
**Jorge Wingeyer:** Se  
**Diego Nelson:** pero quedó lindo.  
**Jorge Wingeyer:** me  
   
 

### 00:50:30

   
**Diego Nelson:** Diseño integral queura el oscuro, azul Z.  
**Jorge Wingeyer:** quedó muy bueno, muy bueno.  
**Diego Nelson:** Si si le pegué con el Ah, mira, ahí me quedó. Fíjate el cuando carga el esqueleton de la tablita tiene borde, ¿verdad? Así que no si le estoy usando el látigo ese de CL para que no  
**Jorge Wingeyer:** ¿Cómo? ¿Cómo se usa ese?  
**Diego Nelson:** sé está bueno esto. No quisiera nada. Que desaparecen acá  
**Jorge Wingeyer:** Sí. Es en la pantalla no le escribí o le tené  
**Diego Nelson:** donde no acá donde estás transmitiendo esa o sea ten que estar moverte de uno al  
**Jorge Wingeyer:** que  
**Diego Nelson:** otro para estar haciendo la presentación.  
**Jorge Wingeyer:** Ah,  
**Diego Nelson:** O sea,  
**Jorge Wingeyer:** le haces click y redondeas,  
**Diego Nelson:** acá en acá acá en el mismo en el  
**Jorge Wingeyer:** digamos, y te  
**Diego Nelson:** mismo no volver a la página,  
**Jorge Wingeyer:** Ah,  
**Diego Nelson:** ¿no?  
**Jorge Wingeyer:** no te Sí,  
**Diego Nelson:** Bolígrafo. A veces no desaparece bolígrafo.  
**Jorge Wingeyer:** pero pero tenes que poner el bolígrafo o O solo te toma.  
**Diego Nelson:** No ten que poner bolígrafo.  
**Jorge Wingeyer:** No.  
**Diego Nelson:** Varios cambi el color.  
**Jorge Wingeyer:** Ah, mira.  
   
 

### 00:52:00

   
**Diego Nelson:** El otro era tinta que desaparece. Este tinta que desaparece. pegatinas. Cuadro de texto, nota adhesiva, líneas y formas, rectángulo. Esto, añeri.  
**Jorge Wingeyer:** Quedó lindo el atajo rápido  
**Diego Nelson:** Sí, la verdad que sí. Borrar todo. Goma de borrar. permitir que otros hagan anotaciones, no dejar de anotar,  
**Jorge Wingeyer:** A ver, ponele, ponele a ver.  
**Diego Nelson:** pero bueno te quién Jorge. Si estamos en control, pero ese no se hecho nada.  
**Jorge Wingeyer:** de borrar. A ver, líneas y forma pegatina bolígrafo. Yo no tengo tinta de borrar.  
**Diego Nelson:** Cinta que  
**Jorge Wingeyer:** No tengo color,  
**Diego Nelson:** desaparece.  
**Jorge Wingeyer:** líneas y formas. Nota adhesiva, cuadro de texto, bolígrafo y pegatinas.  
**Diego Nelson:** Ah, entre bolígrafo y cuadro tacto acá pinta que desaparece.  
**Jorge Wingeyer:** Sí. No, a mí no me aparece  
**Diego Nelson:** Sí, capaz que todavía no viste que esto es por usuario,  
**Jorge Wingeyer:** por  
**Diego Nelson:** ¿viste?  
**Jorge Wingeyer:** usuario.  
**Diego Nelson:** Que te va actualizando. Si viste el que me actualizó a mí el mercado pago de internet,  
**Jorge Wingeyer:** Sí.  
   
 

### 00:53:42

   
**Diego Nelson:** tengo una interfaz nueva super copa  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** cloud.  
**Jorge Wingeyer:** este, vamos a hacer esto. Cambiecito no más y  
**Diego Nelson:** Sí, tenía hasta mañana a las 10 de la mañana para  
**Jorge Wingeyer:** chao.  
**Diego Nelson:** hacerlo  
**Jorge Wingeyer:** Voso, el que tiene token, moro. Past dulce, bro. Lo sí, yo lo hago. Eh, le agrego una tabla nueva y historial.  
**Diego Nelson:** bueno hay que ver Ahora lo las anotaciones, la transcripción.  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** Jimy está tomando notas. Ponle al día. Esto es nuevo. Ah, ya un resumen de lo hablado hasta ahora. O sea, te salió el juego a mí no  
**Jorge Wingeyer:** sí, tengo. Presentamos el historial de conversaciones.  
**Diego Nelson:** más.  
**Jorge Wingeyer:** A partir de ahora podrás ver y reanudar tus conversaciones guardadas en la sección historial. Qué cheto,  
**Diego Nelson:** Mira, asistencia y clima.  
**Jorge Wingeyer:** boludo.  
**Diego Nelson:** El primer tema que hablamos del clima. Segundo tema, garantía del sistema.  
**Jorge Wingeyer:** A mí no me sale eso. A mí me sale temas principales de la reunión, expediente y cálculo de ganancias, historial de variación de precio, múltiples usuarios y comisiones.  
   
 

### 00:55:20

   
**Jorge Wingeyer:** ¿Viste que él habló? Él habló, él habló de que no todas las ventas tienen la misma comisión.  
**Diego Nelson:** Bueno, después le preguntamos si quiere modificar eso. Igual acá me hizo bastante largo los requerimientos,  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** ¿eh? Porque después me pone revisión y funcionario sistema con Bruno Peroni. Creación de expedientes. Se aclaró que el expediente se genera automáticamente como la década ganada. registrar ganancia y costo. Uno consultó porque no se mostraban ganancias netas. Jorge le explicó historial de cotizaciones, requerimiento de cambio, me puso entre entre paréntesis múltiples usuarios, subida de foto de pasaporte, requerimiento de cambio, también me lo marcó control de caja, cash flow requerimiento de cambio, también me lo puso. Otras funciones se destacaron las alert en el bueno asuntos administrativos. Eh, Bruno confirmó que el pago mensual del servicio comienza desde la fecha que inició el servicio, no después del periodo de prueba. Jorge consultó si debería emitir una sola factura para  
**Jorge Wingeyer:** Tí hacer en dos s,  
**Diego Nelson:** eso.  
**Jorge Wingeyer:** bro. Este uno este medio otro el otro. Si no más reventado, bro.  
**Diego Nelson:** Eh, y si igual te va reventado,  
**Jorge Wingeyer:** No, pero si este va a ser el, o sea, hasta ahora este el único grande.  
   
 

### 00:56:46 {#00:56:46}

   
**Diego Nelson:** ¿no?  
**Jorge Wingeyer:** Si vamos a tener otro ahí, sí, porque la la teoría que estamos que estoy es la la más baja. Cinco creo que son 5 6 millones no más al año.  
**Diego Nelson:** Piense.  
**Jorge Wingeyer:** 15\.  
**Diego Nelson:** Sí, estoy mirando.  
**Jorge Wingeyer:** Bueno,  
**Diego Nelson:** Sí, sí, sí.  
**Jorge Wingeyer:** bien.  
**Diego Nelson:** Aumentó. Si la la más alta es 110 millones.  
**Jorge Wingeyer:** C  
**Diego Nelson:** la antes de ir a hacer una una  
**Jorge Wingeyer:** R  
**Diego Nelson:** sa que se ha pasado, pasamos a la sada derecho. Chao.  
**Jorge Wingeyer:** beneficios.  
**Diego Nelson:** asado o si no el pasa que el simplificado porque ahorita está el centrificado ahora de ganancia el nuevo también está  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** bueno no te puedes pasar nada más de un millón de dólares por año.  
**Jorge Wingeyer:** Vamos a tener un problema ahí nosotros, boludo.  
**Diego Nelson:** Por eso. Pegamos el salto a la sas más. Chao.  
**Jorge Wingeyer:** Y  
**Diego Nelson:** Eh,  
**Jorge Wingeyer:** bueno,  
**Diego Nelson:** bueno, ya terminé la la de pasar el chamo ya a a Turbo Report, así que seguramente mañana te estoy te voy a estar j\*\*\*\*\*\*\* para probar Mercado Pago en producción. E mañana seguro te voy a estar j\*\*\*\*\*\*\* para probar mercado pago en producción en chamo  
   
 

### 00:58:33 {#00:58:33}

   
**Jorge Wingeyer:** Ah, en cuál  
**Diego Nelson:** ya. Sí, sí,  
**Jorge Wingeyer:** bien,  
**Diego Nelson:** ya la quiero sacar ya mañana ya la quiero terminar.  
**Jorge Wingeyer:** le estuve mostrando ese a a Leo, uno de los que usa el sistema. Entré a la página y le estuve mostrando,  
**Diego Nelson:** Eh,  
**Jorge Wingeyer:** me preguntó para qué era. Y este para poder cerrar venta, le dije. Sí,  
**Diego Nelson:** chamador  
**Jorge Wingeyer:** así que tú sirve. Y cómo es, no tenés que pagar no más y te da unos tokens y lo  
**Diego Nelson:** y sí ofrecer eh en casa  
**Jorge Wingeyer:** usar  
**Diego Nelson:** también ofrecer, bro, para que para arreglar los la virer es también ese también está disponible para usar  
**Jorge Wingeyer:** y tamb. Ah,  
**Diego Nelson:** está  
**Jorge Wingeyer:** mira.  
**Diego Nelson:** funcionando.  
**Jorge Wingeyer:** el otro, el gestión nu que estaba que no  
**Diego Nelson:** Y por eso quiero terminar en Cham y y ahí cerrar el G.  
**Jorge Wingeyer:** quedó.  
**Diego Nelson:** Sí, sí, se quedaba poquito, no queda mucho. Eh, obviamente esta es la primera versión va a salir sin sin el sin la facturación de enarca derecho. Y ahí una vez que está online, ahí recién empezamos a trabajar la facturación de ARC.  
   
 

### 00:59:47 {#00:59:47}

   
**Jorge Wingeyer:** Sí, sí, sí. No, eso no es lo de menos  
**Diego Nelson:** Sí, sí, me me faltaba algunas voz eh como es por  
**Jorge Wingeyer:** este  
**Diego Nelson:** ejemplo eh cuando se cuando cuando armar un carrito, por ejemplo, agregar el usuario, ya que quede ya para la para la facturación después esas cositas, ¿viste?  
**Jorge Wingeyer:** bien.  
**Diego Nelson:** Pero sí estaba tenía apertura de caja y todo eso.  
**Jorge Wingeyer:** Excelente. Sí, vi que le estaba que le habías agregado eso. Estuve viendo.  
**Diego Nelson:** Sí,  
**Jorge Wingeyer:** E, ¿qué más? No, bueno,  
**Diego Nelson:** sí,  
**Jorge Wingeyer:** mañana va a ser un gran día, Diego, porque vos le vas a hablar al Gastón este. Gastón, creo que se llama, el que te pasé.  
**Diego Nelson:** mientras sea bastante todavía.  
**Jorge Wingeyer:** y Gonza, no, Gonza, se llama Gonzalo, este, y él va a decir,  
**Diego Nelson:** 11  
**Jorge Wingeyer:** "Sí, estoy necesitando esto, ¿cómo podemos hacer?" Y le decir, "Vamos a organizar una M y analizamos tu requerimiento." Si  
**Diego Nelson:** y te van a salir tantos millones de dólares.  
**Jorge Wingeyer:** nos conseguí otras otras localidades, podemos que sí.  
   
 

### 01:01:02 {#01:01:02}

   
**Diego Nelson:** que que sí entre entre los del partido se habla.  
**Jorge Wingeyer:** Sí, sí, sí. Yo mira, estoy usando este lo van a decir.  
**Diego Nelson:** Bueno,  
**Jorge Wingeyer:** Mand el mensaje ahora, boludo. Per tiempo pja ahí el tema del sistema ya no lo hagáis entregaría. ¿Escuchaste que le mandes ya? Dice  
**Diego Nelson:** cabrón. Tenemos ser respetuoso con el horario.  
**Jorge Wingeyer:** así.  
**Diego Nelson:** Mand mañana mañana. Eh, ¿cómo es? Creo que te iba a subir.  
**Jorge Wingeyer:** Bien.  
**Diego Nelson:** Ya se me fue. Ah, sí. Eh, ojalá que sea un sistema para cobrar impuestos, ¿no? O para cobrar tas, esas cosas, servicios y esas,  
**Jorge Wingeyer:** Ojalá que sí.  
**Diego Nelson:** ¿no?  
**Jorge Wingeyer:** Entonces ahí le sacaba un una tajada.  
**Diego Nelson:** Y aparte aparte es más fácil para vender para las otras  
**Jorge Wingeyer:** Así le sacab  
**Diego Nelson:** municipalidades. Hay que ofrecerle todo.  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** Generador. Bueno, el que ya había hecho era generador de de sueldo, ¿no? abajo y ese es  
**Jorge Wingeyer:** Sí, sí, sí, sí, sí.  
   
 

### 01:02:21 {#01:02:21}

   
**Diego Nelson:** es ese si es generador de sueldo ese les puedo ahí le puedo pedir data a la flaca porque ella hacía ella le tiraba suorigual una pavada poner tipo lo que cobraron  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** después los adicionales y y las deducciones y chao. Listo, ya está el sueldo hecho.  
**Jorge Wingeyer:** esos configuran cuáles son las deducciones y todo  
**Diego Nelson:** Claro. Eh, sí, sí.  
**Jorge Wingeyer:** eso.  
**Diego Nelson:** Después te va dependiendo y te va poniendo reglas, digamos, de tu cargo y todas esas horas,  
**Jorge Wingeyer:** Claro.  
**Diego Nelson:** ¿viste? Le había hecho con en Arabel, me acuerdo,  
**Jorge Wingeyer:** Clarinetes.  
**Diego Nelson:** y le había instalado en Sam ahí en una de las computadoras que que funcionaba como un servidor, ¿viste? y ponía la IP a las otras computadoras y le pó cable como hacíamos en  
**Jorge Wingeyer:** Mhm.  
**Diego Nelson:** vivienda cuando acabo hicimos el el sistema este de de ingreso, ¿no? De para los actos, ¿no? que era para registrarse la gente, ¿no?  
**Jorge Wingeyer:** El BL, el sistemito para los BL.  
**Diego Nelson:** Qué lindo que estaba sistemita ese andaba  
**Jorge Wingeyer:** Ah, cheto,  
**Diego Nelson:** rendo aprendiéndole eso sobre la  
**Jorge Wingeyer:** chetardo, buenardo.  
   
 

### 01:03:38 {#01:03:38}

   
**Diego Nelson:** marcha.  
**Jorge Wingeyer:** Y bueno, pero salió.  
**Diego Nelson:** Pero impresionante como la cantidad de gente que inscribía por por minuto. And ese Juerio  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** a Ay, qué loco. Qué tiempo. Lo lo me acuerdo con lo que me costó aprender el concepto de Ajax con JQU al comienzo. Todo yo estoy con  
**Jorge Wingeyer:** No existía la idea.  
**Diego Nelson:** el con forum con ese aprendido. Ese me explicó re bien. No, ya no se había nada cero estaba cuando arranqué, no sé, ya no se había un poquito de algoritmo no más con que había dado con con bueno algoritmo proveedo, ¿no?  
**Jorge Wingeyer:** algoritmos y estructuras de datos.  
**Diego Nelson:** Pero después sí había agarrado tenía libro de de PHP5, me había comprado el libro de PHP5, la revista atada. Espectacular el libro, pero el libro ya te te era como que vos ya estabas sabiendo PHP4.  
**Jorge Wingeyer:** Claro.  
**Diego Nelson:** Entonces y bueno, entonces saqué encontré PHP for Dumi, una fiel a mi vieja, lo imprimido, ¿no? Chao. Le estudié de eso.  
**Jorge Wingeyer:** Ah, bueno, de las 7\. Bueno,  
**Diego Nelson:** Gracias.  
**Jorge Wingeyer:** voy a proceder,  
**Diego Nelson:** Eh, escucha, ¿qué o no?  
   
 

### 01:05:23 {#01:05:23}

   
**Jorge Wingeyer:** eh.  
**Diego Nelson:** Te quedan en tintera  
**Jorge Wingeyer:** No,  
**Diego Nelson:** socialítico.  
**Jorge Wingeyer:** ese. Bueno, tengo que mirar todavía no vi lo que subiste.  
**Diego Nelson:** ¿Lo vemos el miércoles o lo vemos el viernes?  
**Jorge Wingeyer:** Miércoles, capache.  
**Diego Nelson:** Miércoles tarde.  
**Jorge Wingeyer:** Sí, así no tiramos tanto y nos perdemos  
**Diego Nelson:** Sí, miércoles,  
**Jorge Wingeyer:** tanto.  
**Diego Nelson:** pero tarde porque tipo a las 6 llevar enano y después lo llev la casa la 730 7:30 8 por  
**Jorge Wingeyer:** No hay problema, no hay ni un problema.  
**Diego Nelson:** ahí  
**Jorge Wingeyer:** Viernes no te digo porque yo por ahí viajo al interior los viernes y por ahí no estoy. Se me complica. Voy a estar en ruta.  
**Diego Nelson:** de viajar.  
**Jorge Wingeyer:** Bueno, es así no más. Tengo que juntar plata ahora  
**Diego Nelson:** Yo también yo estoy por por matar una paloma  
**Jorge Wingeyer:** en el acá están los  
**Diego Nelson:** para comer.  
**Jorge Wingeyer:** documentos socialístico, arquitectura.  
**Diego Nelson:** Si eso  
**Jorge Wingeyer:** Me va me va a costar,  
**Diego Nelson:** eh  
**Jorge Wingeyer:** digo, arrancar con esto,  
**Diego Nelson:** no último hacerte una eh yo lo que suelo hacer,  
**Jorge Wingeyer:** ¿eh?  
   
 

### 01:06:50 {#01:06:50}

   
**Diego Nelson:** por ejemplo, una o c\*\*\*\* todo en notebook LM y ya vas  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** haciendo preguntas y le decí necesito hacer esta parte y y si no directamente yo me eh cargaba una carpetita en no sé en entrada y no sé cuál está usando ahora y sí ahí que te que te el  
**Jorge Wingeyer:** Sí, sí, eso sí,  
**Diego Nelson:** documento.  
**Jorge Wingeyer:** sí. No, sí, el lo el diagrama estoy pensando de la base de datos.  
**Diego Nelson:** Sí, por eso no tampoco tampoco te loco porque sea muy revisando eso,  
**Jorge Wingeyer:** Sí, sí, seguro. Así que bueno, eh,  
**Diego Nelson:** pero  
**Jorge Wingeyer:** eso es todo. Las 7 de la tarde voy a proceder a retirarme para ir a mi casa, o sea, la casa de mis viejos.  
**Diego Nelson:** viejos  
**Jorge Wingeyer:** Sí. Eh,  
**Diego Nelson:** sigu  
**Jorge Wingeyer:** no están acá, pero estoy viendo ahí, pues no tengo auto  
**Diego Nelson:** el auto.  
**Jorge Wingeyer:** y hoy hablé con el taller y me dijo que está esperando el perito. Y el perito la semana pasada me dijo que estaba esperando al taller, así que no sé quién miente. El del taller me dice, "Yo estoy esperando el perito, no más las novedades del perito que me tiene que mandar los respuestos. El perrito me dice que está esperando el detalle a la gente del taller de la gente del  
   
 

### 01:08:15 {#01:08:15}

   
**Jorge Wingeyer:** taller. Así que  
**Diego Nelson:** Hablando hablando de perito, me dijo que van a tener un nuevo perrito.  
**Jorge Wingeyer:** no ya le buscaron reemplazo  
**Diego Nelson:** Sí.  
**Jorge Wingeyer:** ya.  
**Diego Nelson:** Eh, pasa que mi vieja viajaron eh, se fueron entre el río ahorita a vagar y y ahí mi cuñada junto con  
**Jorge Wingeyer:** Mhm.  
**Diego Nelson:** con consiguió una que vendía chipsu. Ellos tenían chipsu antes. Bueno, ya le pasaron y ya. Bueno, ya mi hija ya se embaló porque mi hija andaba diciendo que quería uno, un perrito. Pu entretiene con el perro, ¿no?  
**Jorge Wingeyer:** Sí, lo hace  
**Diego Nelson:** Sí. compañía, ¿viste? Eh,  
**Jorge Wingeyer:** compañía.  
**Diego Nelson:** y bueno, y mi hijo no quería saberme nada porque no porque yo soy el que le va a tener que sacar y que y aparte que vamos a gastar a mi ejo codito, ¿viste?  
**Jorge Wingeyer:** Sí, sí, sí.  
**Diego Nelson:** La plata tiene y pagar por el perro no le cuesta nada, ¿viste? Pero es codita, ¿viste? Eh,  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** y bueno, y mi hijo siempre se dan el uno de sus de sus sus motivos de viaje se van al casino, ¿no?  
   
 

### 01:09:33 {#01:09:33}

   
**Jorge Wingeyer:** Le gusta la timba.  
**Diego Nelson:** Son timberos, se van tipo entretenendo, o sea, no gastan tipo gran cantidad. Mi eja ya tiene tipo un monto que lo usa siempre, digamos,  
**Jorge Wingeyer:** Ah,  
**Diego Nelson:** un monto que va que va ganando y perdiendo y lo tiene ahí normalmente lo guarda para eso.  
**Jorge Wingeyer:** sí, está  
**Diego Nelson:** Pero ponerle que gasta, no sé, 50,000 pesos más de eso no no gastará viste.  
**Jorge Wingeyer:** bien.  
**Diego Nelson:** No quiero que gaste 50,000 pesos tampoco, ¿viste? Eh, aparte tiene suerte mi hija, ¿no? Va y gana el pozo otra vez. Otra vez anterior van y juegan las  
**Jorge Wingeyer:** Otra vez.  
**Diego Nelson:** maquinitas  
**Jorge Wingeyer:** de laad.  
**Diego Nelson:** pasar el rato, per tiempo. R se van  
**Jorge Wingeyer:** Será muy difícil crear uno de esos jueguitos, bro,  
**Diego Nelson:** ahí.  
**Jorge Wingeyer:** o sea, toda una plataforma de esos jueguitos o ya o ya existen y vos tenés que consumirl más los juegos.  
**Diego Nelson:** ¿Quer un juego?  
**Jorge Wingeyer:** No quiero venderle a la lotería una plataforma de juego.  
**Diego Nelson:** y hagamos lo que sí necesitamos diseño.  
**Jorge Wingeyer:** Stitch. Y ahora Cloud tiene Cloud Design.  
   
 

### 01:10:50 {#01:10:50}

   
**Diego Nelson:** Sí, podemos hacer tranquilamente. Le ponemos la estrategia de de los pocas que que una  
**Jorge Wingeyer:** Este,  
**Diego Nelson:** vez que una máquina paga, después tiene que recuperar todo hasta volver a pagar. Tragamon son una vez que paga tiene que recuperar lo que  
**Jorge Wingeyer:** sí,  
**Diego Nelson:** pagó.  
**Jorge Wingeyer:** sí, sí, sí, sí. Lo sé, lo sé, lo sé, lo sé. Te pagan el pero lo loco que te pagan el 90%. Sí, pues hay una hay una ley, algo así,  
**Diego Nelson:** pasaron  
**Jorge Wingeyer:** no sé bien cómo es, pero te pagan te dice cuándo te tiene que pagar una configuración ya estándar.  
**Diego Nelson:** que pero sí poder hacerlo y lo vemos tu idea.  
**Jorge Wingeyer:** Sí, sí, sí, sí. Bueno, Dieín,  
**Diego Nelson:** Sería una papa porque ahí tenemos quear por conexión de juegoo  
**Jorge Wingeyer:** creo que es que sí, Oli,  
**Diego Nelson:** mucho.  
**Jorge Wingeyer:** es así, es un porcentaje de la recaudación eso.  
**Diego Nelson:** 90% de la reprodución cobramos. No sé, no sé si habrá un legal ahí de cuánto cobrado. Ha, de creiones.  
**Jorge Wingeyer:** Eh, no, vos le vos le vos le planteas llega un acuerdo, digamos, normalmente entre entre la lotería y la, por ejemplo, como en los casinos, el antes era un monto fijo, cuando se dieron cuenta que no era negocio, o sea, se hizo por monto fijo al principio del contrato, pero porque era una transfubiada entre entre los que hicieron el coso.  
   
 

### 01:12:36 {#01:12:36}

   
**Jorge Wingeyer:** Ahora se venció el contrato y se hace un par de años se venció y lo lo armaron de vuelta a la concesión, pero la pusieron por porcentaje. Este, tanto porcentaje de la recaudación viene para, o sea, va para la empresa y el otro porcentaje para la Eh,  
**Diego Nelson:** No sé menos cuánto cuánto  
**Jorge Wingeyer:** nada,  
**Diego Nelson:** porcentaje  
**Jorge Wingeyer:** tengo que buscar, pero pero con  
**Diego Nelson:** yo con 15 Está  
**Jorge Wingeyer:** L 15,  
**Diego Nelson:** bien.  
**Jorge Wingeyer:** no, el 15% de lo que se recauda ahí es No, no, no saben que gastar la plata.  
**Diego Nelson:** Por eso te digo yo con 15 estoy, boludo. Porque yo sé, se acordaste que yo seguido.  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** Yo sé cuánt cuántas platas le  
**Jorge Wingeyer:** este,  
**Diego Nelson:** lotería.  
**Jorge Wingeyer:** así que de la recreación de los juegos de las máquinas,  
**Diego Nelson:** Sí, sí. No,  
**Jorge Wingeyer:** tío.  
**Diego Nelson:** porque de las quiniñelas impresionante la cantidad de guita que entras por medio, la quiniñela no más si tenía el gráfico que mostraba todo,  
**Jorge Wingeyer:** Y que sí, no, no,  
**Diego Nelson:** ¿no?  
**Jorge Wingeyer:** no es absurdo la cantidad de dineros, ya son billones.  
   
 

### 01:13:45 {#01:13:45}

   
**Diego Nelson:** trillones son, no son trillones  
**Jorge Wingeyer:** Y ahora este año, el año han pasado, hasta el año pasado eran billones. Est, hay que ver este año cómo va, pero cierto, el año pasado era  
**Diego Nelson:** Sí, sí,  
**Jorge Wingeyer:** billones,  
**Diego Nelson:** sí. Que yo con con el 15 estoyón.  
**Jorge Wingeyer:** así que  
**Diego Nelson:** Tengo que ver también el de la escuela.  
**Jorge Wingeyer:** bueno,  
**Diego Nelson:** Ese está bueno. El de la escuela está muy bueno. Jo. No sé si enganchamos eseón. Escuelas privadas n más.  
**Jorge Wingeyer:** sí.  
**Diego Nelson:** Escuelas privadas n más. algo así en billones también cobrándole 1000 pesitos por cada alumno a los padres.  
**Jorge Wingeyer:** Ni lo van a sentir en la cuota.  
**Diego Nelson:** No es que no le o sea se lo cobrás por la plataforma directamente por usar la plataforma independientemente si paga la cuota o no. No me importa si paga la cuota también.  
**Jorge Wingeyer:** Decí por el monto de lo que son las cuotas tipo 1 pesitos más no insignificante.  
**Diego Nelson:** Ah, sí, obviamente, obviamente. Pero a ver,  
**Jorge Wingeyer:** ¿Quién me  
**Diego Nelson:** nosotros nosotros eh,  
**Jorge Wingeyer:** da?  
   
 

### 01:14:56 {#01:14:56}

   
**Diego Nelson:** por ejemplo, el sistema Santillana ese que le dieron los libros y qué s yo, salió como 120 lucas adicional.  
**Jorge Wingeyer:** ¿Cuál es el sistema santidad?  
**Diego Nelson:** Viste los libros,  
**Jorge Wingeyer:** de la de la libre  
**Diego Nelson:** Santillana. libro. Bueno, tiene una plataforma online también y todo el conjunto,  
**Jorge Wingeyer:** santidade.  
**Diego Nelson:** la plataforma más los libros para el año, le mandaron todos los libros en una cajita todos los libros. Se no salió 120 lucas o no  
**Jorge Wingeyer:** Sí. Ah, bueno,  
**Diego Nelson:** sumar 120 lucas por cada alumno de la escuela.  
**Jorge Wingeyer:** caga risa. Vi no mucho,  
**Diego Nelson:** Y los libros, esos vos mirar los libros todos los libros queeron más de 20 en la sal de  
**Jorge Wingeyer:** ¿eh?  
**Diego Nelson:** costo debe salir 10 15 el resto todo  
**Jorge Wingeyer:** Que sí, sí.  
**Diego Nelson:** ganitos  
**Jorge Wingeyer:** Encima eso sale a rolete, bro. Tienen costo prácticamente por la cantidad.  
**Diego Nelson:** así finitos.  
**Jorge Wingeyer:** Sí, sí, sí, sí, sí. Yo me acuerdo de la  
**Diego Nelson:** Tres libritos son así, tipo, uno,  
**Jorge Wingeyer:** santidad.  
   
 

### 01:16:12

   
**Diego Nelson:** uno para lengua, el otro para matemática y el otro el otro que son es un fichero que se van arrancando así las fichas y se van completando. Bueno, escucha.  
**Jorge Wingeyer:** Está  
**Diego Nelson:** Bueno, pensate pensate entonces tu idea de de de  
**Jorge Wingeyer:** decime.  
**Diego Nelson:** Quiñela.  
**Jorge Wingeyer:** Sí, sí, sí, sí. Quiero, quiero desplazarlo a internet. Pasa que algo ya bast ya muy posicionado, pero se lo puede con una buena propuesta.  
**Diego Nelson:** Una buena propuesta analizar, interver primero, ¿no?  
**Jorge Wingeyer:** Es que ya la conozco a internet, pero yo no me no me puedo crear cuenta nada más en internet.  
**Diego Nelson:** Bueno, pero sabemos menos cómo es, sea cuáles son los efectos y todo  
**Jorge Wingeyer:** Eh, te voy a pasar la página  
**Diego Nelson:** eso.  
**Jorge Wingeyer:** intervanta, ¿no? Cuidado cuando la abras porque te puede lastimar los ojos.  
**Diego Nelson:** Ah, lo que  
**Jorge Wingeyer:** No, yo te aviso.  
**Diego Nelson:** hón,  
**Jorge Wingeyer:** El que aviso no traiciona.  
**Diego Nelson:** no es pedo, no. ¿Por qué me pasa algo pedo? No, volví a la broón.  
**Jorge Wingeyer:** Vino muy feo.  
**Diego Nelson:** Póker dinero son todos juegos extranjeros.  
   
 

### 01:17:56

   
**Jorge Wingeyer:** Sí, por eso creo que de existir un una plataforma donde vos consumís no más y nosotros le deberíamos hacer la visual, consumir, ver cuáles son esas plataformas que te venden el juego y usarlo.  
**Diego Nelson:** No podemos podemos es lo que tiene de nuevo este Cloudfar, digamos, viste los los work dinámicos, ¿viste? ¿Alcanzaste a ver eso?  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** Que va generando código ahí sobre la marcha ahí en el crea el código, lo ejecuta en el Walker y después se muere.  
**Jorge Wingeyer:** ¿Y  
**Diego Nelson:** Por ejemplo, vos necesitas parar un un un Excel, por ejemplo, crea el código para parar el Excel, lo para, guarda los datos en la base de datos y después se muere el código.  
**Jorge Wingeyer:** para qué se se lo utilizaría, digamos? No se me ocurre.  
**Diego Nelson:** Cosas que podemos hacer que creen ahí en el momento, ¿no? Como juegos. Estoy pensando en en el  
**Jorge Wingeyer:** It's  
**Diego Nelson:** momento. Sí, pero tiene los nombres en mi ingreso. Esto no es acá. Encima quiero entrar modo demo y no te deja.  
**Jorge Wingeyer:** No te deja hacer nada, bro. No te deja entrar a ningún lado. Ah, debe ser porque no está registrado.  
   
 

### 01:19:35 {#01:19:35}

   
**Diego Nelson:** Pero si yo le doy acá, si me pone jugar por dinero,  
**Jorge Wingeyer:** Capaz  
**Diego Nelson:** si lo prest me tiene que dar para registrarme. No mucha bronca me da este bar, así que lleg hasta la mitad. Qué bronca que me  
**Jorge Wingeyer:** muy fea la página.  
**Diego Nelson:** da.  
**Jorge Wingeyer:** Modo demo. ¿Qué onda, bro? No sé qué onda. Igual yo no me puedo crear la cuenta, no me puedo registrar porque está en la base de datos mi mi mi, o sea, en la base de datos están mis datos para que los empleados de lotería no puedan jugar. Sí que bueno, sí.  
**Diego Nelson:** Apuesta deportiva. Che, si no hagamos hagamos algo de de apuesta o no. Puesta deportiva.  
**Jorge Wingeyer:** Bueno,  
**Diego Nelson:** Yo estuve mirándola una API el otro día estuve mirando una API de deportes que y tenía toda la liga de Argentina a polvo te pasé a Sport. Ya se tiene toda la liga eh y sí,  
**Jorge Wingeyer:** punto io  
**Diego Nelson:** sí tiene toda la liga argentina y tiene muchos y tiene muchos deportes también.  
**Jorge Wingeyer:** fútbol basketball  
**Diego Nelson:** Podemos hacer un sitio de deportes,  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** y que la gente pague dó por tener los  
   
 

### 01:21:25 {#01:21:25}

   
**Jorge Wingeyer:** sí.  
**Diego Nelson:** resultados en el momento, en tiempo real. Si no,  
**Jorge Wingeyer:** Como si no te como si no te lo est dando Google.  
**Diego Nelson:** si no.  
**Jorge Wingeyer:** Ya, eso digamos.  
**Diego Nelson:** Bueno, pero vos sabes cómo es la gente, ¿no? Una cosa, una cosa es tener los datos diferidos y otra cosa tener en tiempo real todos juntos. Una cosa que vos estés preguntando a Google por cada partido, otra cosa que vos ent y veas que están todos los partidos ahí.  
**Jorge Wingeyer:** Es que Google a mí, por ejemplo, cuando juega Boca ya me avisa, está jugando, o sea, yo no tengo abierto nada. Ya me avisa acá me sale una notificación, está jugando Boca, quiere ver los resultados igual haces clic y te queda como corriendo en segundo plano. Por más que tengas bloqueada la pantalla, te va tirando los resultados, aparece ahí y cuando hacen gold te aparece sin sin que tengas abierto el Google,  
**Diego Nelson:** Algo así hay que hacer.  
**Jorge Wingeyer:** digamos nada.  
**Diego Nelson:** Algo así hay que hacer.  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** ¿Cómo es igual vos? Porque mira es, pero después tenes gente como mi hermano que se mira todos los partidos que existen en el mundo.  
**Jorge Wingeyer:** No, yo no miro,  
   
 

### 01:22:47 {#01:22:47}

   
**Diego Nelson:** Claro, por eso  
**Jorge Wingeyer:** pero como busqué una vez busqué una vez los resultados de Boca, ya sé que no sé qué hizo y ya guardó y ahora cada vez que hay un partido de boca me notifica y ya me aparece en la  
**Diego Nelson:** Claro, claro.  
**Jorge Wingeyer:** pantalla.  
**Diego Nelson:** Viste, pero vos miras ese no. Si vos miras aquellos partidos de, no sé, de África con India,  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** por ejemplo, cosas así de que mira mi hermano, no va a estar preguntando por Google cada vez que cada partido que hay. Nada, entrar y mirar todos los partidos que tenéis disponibles.  
**Jorge Wingeyer:** Una sola.  
**Diego Nelson:** Pero esto también tiene eh podemos podemos esclapiar notas y esas cosas también y meter también ahí hacer nuestras propias notas. Podemos escrapar el diario le y toda esa bola y usarla para que generen las notas.  
**Jorge Wingeyer:** Mm. Nota generada por ya.  
**Diego Nelson:** Resumen,  
**Jorge Wingeyer:** Resumen. Ahí está eso. Resumen  
**Diego Nelson:** resumen que me chado  
**Jorge Wingeyer:** generado.  
**Diego Nelson:** picha.  
**Jorge Wingeyer:** Pero esa es la página horrible de internet, muy  
**Diego Nelson:** Mira, mira, tiene casi toda la Copa Argentina  
**Jorge Wingeyer:** fea.  
**Diego Nelson:** ahora paso la tiene casi toda la Copa Argentina.  
   
 

### 01:24:16 {#01:24:16}

   
**Diego Nelson:** No sé qué son todas estas cosas,  
**Jorge Wingeyer:** Sí, sí,  
**Diego Nelson:** pero yo sé que hay gente que se sabe todo esas cosas.  
**Jorge Wingeyer:** sí.  
**Diego Nelson:** Yo no entiendo cómo seentor o si no lo  
**Jorge Wingeyer:** Yo tampoco no tengo ni  
**Diego Nelson:** tipo el gol que hizo fulanito en el año tanto en tal partido contra tal  
**Jorge Wingeyer:** idea.  
**Diego Nelson:** equipo y es tu match para mí es. Pero bueno, por eso hay gente que le gusta, por eso mueve tanta plata esto, ¿no?  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** Esto es algo que podemos hacer y esta total esta le pegamos nosotros con con un worker  
**Jorge Wingeyer:** olvidate.  
**Diego Nelson:** ahí una sola vez de bro y que guarde nuestra base de datos. Chao. Estaban los precios esta v\*\*\*\*. Gracias. un un mes, 7500 request por día sobra, bro.  
**Jorge Wingeyer:** Voy  
**Diego Nelson:** Y sí,  
**Jorge Wingeyer:** sin,  
**Diego Nelson:** si vos buscas una sola vez el dato,  
**Jorge Wingeyer:** pero lo ten que buscar cada rato cuando está corriendo el partido.  
**Diego Nelson:** y bueno, me plan 950,000 request por día.  
**Jorge Wingeyer:** No sé si me parecen mucho. 150,000 R coins.  
**Diego Nelson:** por día.  
   
 

### 01:25:46 {#01:25:46}

   
**Jorge Wingeyer:** Sí, pero tengo, por todos los partidos que está viendo en el momento por minuto o  
**Diego Nelson:** Y bueno, pero ponerle ponerle cada por minuto son  
**Jorge Wingeyer:** por Sí.  
**Diego Nelson:** 90 por partido. 150000\. A ver, 1500.000 dividido 90 puede 1666 partidos por día.  
**Jorge Wingeyer:** Sí. Bueno, está bien.  
**Diego Nelson:** Y a ver, el de 7500 dividido  
**Jorge Wingeyer:** Entonces,  
**Diego Nelson:** 90 son 83 partidos por día y hay un intermedio de 75000 que sale 29 y ese  
**Jorge Wingeyer:** 7500 cada 30 segundos incluso le puedes meter.  
**Diego Nelson:** 833 partidos puede de  
**Jorge Wingeyer:** O si no le ponemos un webcook ahí que vaya escuchando cuando cuando cambia algo,  
**Diego Nelson:** y va.  
**Jorge Wingeyer:** pum, que te traiga en el momento y chao. Cuando cambia cuando cambia el estado hay un  
**Diego Nelson:** Es que eso no no me acuerdo si tenía es que ese sería el  
**Jorge Wingeyer:** gol.  
**Diego Nelson:** ideal, digamos, pero no sé si tiene web hook y tiene un plan gratis 100 request por día un partido ahí.  
**Jorge Wingeyer:** Un partidito, el más importante, el de Argentina para el mundial.  
**Diego Nelson:** Real time data provider.  
   
 

### 01:27:28

   
**Diego Nelson:** Eh, voy a mirar bien a ver si si hay si hay cómo es un hhook ahí que tire el golcito. Tam.  
**Jorge Wingeyer:** Sí, ese sería el ideal. Edward 45 minutos que espere 15 y que arranque de vuelta. Claro. Sí. Pero pierde. Tiki tiki tiki tiki tiki tiki y  
**Diego Nelson:** FIFA World Cup 2026 guía de cómo usar la data con API  
**Jorge Wingeyer:** 22\.  
**Diego Nelson:** Sport. El blog acá explica todo cómo hacer ya tu aplicación.  
**Jorge Wingeyer:** de apuestas de fútbol.  
**Diego Nelson:** Desuesta de fútbol ilegales para que alambre la la Lara.  
**Jorge Wingeyer:** Sí, sabe cómo se puede de  
**Diego Nelson:** Todavía sigue diciendo que hay que hay que cerrar los sitios,  
**Jorge Wingeyer:** sí va. No sé si cerrar pero sí  
**Diego Nelson:** prohibirlos, bloquearlos.  
**Jorge Wingeyer:** bloquear. Pasa que tienen un concepto,  
**Diego Nelson:** ¿Qué? No te entendí  
**Jorge Wingeyer:** ¿me entienden el concepto? No es bloquear,  
**Diego Nelson:** nada.  
**Jorge Wingeyer:** sino es hacer un acuerdo para que porque la lotería necesita recaudar plata, v tener que acordar con eso tanto porcentaje y le permitís operar en saco legalmente.  
**Diego Nelson:** Y y los p\*\*\*\*\*\*\* que se encarguen los  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** padres.  
**Jorge Wingeyer:** Pero bueno, che, bueno, y están por ser y medio. Me voy yendo, broudo.  
**Diego Nelson:** Bueno, ahí te ves.  
**Jorge Wingeyer:** Nos nos comunicamos. Va a estar largo el resumen este ahora,  
**Diego Nelson:** Dale.  
**Jorge Wingeyer:** bro.  
**Diego Nelson:** ¿Qué? Sí, pero igual le pedimos resumen del resumen. Sacamos lo importante, ¿no?  
**Jorge Wingeyer:** Lo importante, no la pagamos después que se fue  
**Diego Nelson:** Eliminarí eliminarlo a  
**Jorge Wingeyer:** Bruno.  
**Diego Nelson:** Jorge.  
**Jorge Wingeyer:** Bueno, listo. Cau.  
**Diego Nelson:** C.  
   
 

### La transcripción finalizó después de 01:32:09

*Esta transcripción editable se ha generado por ordenador y puede contener errores. Los usuarios también pueden cambiar el texto después de que se haya generado.*