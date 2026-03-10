# 📝 Las notas

18 feb 2026

## GestioNube \- Estetica

Invitados [gcasave@hotmail.com](mailto:gcasave@hotmail.com) [Diego Nelson](mailto:diegonelson@3lineas.com) [Jorge Wingeyer](mailto:jorgewingeyer@3lineas.com)

Archivos adjuntos [GestioNube - Estetica](https://www.google.com/calendar/event?eid=NnVxOTdwM2hldTE4YWdmNDc4MWRuczFxZHEgam9yZ2V3aW5nZXllckAzbGluZWFzLmNvbQ) 

Registros de la reunión [Transcripción](?tab=t.ejc01zynfbrl) 

### Resumen

Diego Nelson, Jorge Wingeyer, y Giulia Casavecchia discutieron extensamente la creación de un módulo de aplicación separado para la estética, que se enfocaría en la gestión de turnos, clientes e inventario, con la finalidad de alimentar y sincronizar con el sistema de gestión principal. Además, Diego Nelson y Jorge Wingeyer revisaron problemas técnicos en la interfaz de usuario, errores de paginación y fallos en la migración del sistema de facturación antiguo al nuevo. Los participantes definieron los requisitos para el nuevo módulo de estética, incluyendo la gestión de múltiples servicios por turno y la base de datos de clientes, y Diego Nelson se comprometió a enviar el presupuesto y tiempos de implementación estimados.

### Detalles

* **Gestión de Cuentas y Transferencias**: Diego Nelson y Jorge Wingeyer revisaron la configuración de la cuenta y los detalles de las transferencias, con Jorge Wingeyer mencionando que tenía varias cosas incompletas en su sistema. También revisaron el CBU y un borrador pendiente, mientras Jorge Wingeyer notó un error relacionado con la transferencia a otra persona ([00:00:00](#00:00:00)).

* **Mejoras y Problemas en la Interfaz de Usuario**: Jorge Wingeyer expresó su deseo de mejorar la interfaz de usuario, especialmente notando que al buscar proveedores y no encontrarlos, el sistema borra el campo de búsqueda sin permitir limpiar o refinar. Además, Jorge Wingeyer mencionó que tienen que resolver un error de paginación donde la página se refresca y vuelve a cargar al intentar ir a la página dos, lo cual elimina el estado de la consulta (query pad) ([00:02:14](#00:02:14)).

* **Problemas Técnicos y Cache**: Se discutió un problema técnico donde Jorge Wingeyer experimenta un error 500 debido al tamaño de la memoria (memory size) en su máquina de desarrollo, que atribuye a un posible problema de caché ([00:03:21](#00:03:21)). Diego Nelson observó que la lentitud en la carga del dashboard se debía a un problema de desarrollo, y sugirió que, una vez cargado, debería ser rápido ([00:06:02](#00:06:02)).

* **Problemas con el Sistema Antiguo y Nuevo de Facturación**: Jorge Wingeyer reveló que tuvo un gran problema al migrar facturas del sistema antiguo al nuevo, ya que en el sistema antiguo el descuento no se reflejaba correctamente en el total a pagar, lo que generó pagos menores. El nuevo sistema tampoco calculaba bien, y Jorge Wingeyer tuvo que ajustar transacciones para evitar problemas financieros ([00:04:32](#00:04:32)).

* **Resumen de Cuenta y Ajuste de Micrófono**: Jorge Wingeyer mencionó que estaba arreglando el resumen de cuenta, ya que los números no cuadraban antes y ahora parecen estar cerrando mejor. También se discutió un problema con la calidad del audio de Jorge Wingeyer, que Diego Nelson notó, y se resolvió cambiando la fuente del micrófono en Google Meet para usar el micrófono de su computadora en lugar de los auriculares virtuales ([00:07:19](#00:07:19)).

* **Llegada de Giulia Casavecchia y Problemas de Conexión**: Giulia Casavecchia se unió a la reunión, disculpándose por los problemas técnicos de audio que estaba teniendo, los cuales atribuyó a un problema de configuración o permisos en su computadora ([00:08:47](#00:08:47)). Jorge Wingeyer y Diego Nelson saludaron a Giulia Casavecchia, quien les comentó que la sesión le había servido para habilitar sus configuraciones ([00:12:33](#00:12:33)).

* **Propuesta de Módulo para Estética**: Jorge Wingeyer y Diego Nelson presentaron a Giulia Casavecchia la propuesta de desarrollar un módulo de aplicación distinto y separado para la estética, ya que el sistema de gestión actual es demasiado grande y no está tan orientado a la gestión de turnos de un centro de estética ([00:12:33](#00:12:33)). Este nuevo módulo serviría como punto de venta, gestión de turnos y clientes, y se sincronizaría y alimentaría al sistema de gestión principal ([00:13:20](#00:13:20)).

* **Facturación, Sincronización, y Modelo de Licencia**: Se aclaró que el nuevo módulo de estética se pagaría con una licencia de una sola vez y después el mensual del otro sistema ([00:14:45](#00:14:45)). El nuevo módulo podría incluir un punto de venta (como el TPV de Mercado Pago) para hacer los cobros directamente, y estaría vinculado con AFIP ([00:15:45](#00:15:45)). Giulia Casavecchia es una consultora y no lleva la contabilidad, pero enfatizó la necesidad de organizar la facturación de sus clientes ([00:14:45](#00:14:45)).

* **Requisitos del Módulo de Estética**: Se definieron los requisitos del nuevo módulo, incluyendo la gestión de turnos que debe permitir múltiples servicios en un solo horario, ya que pueden haber varios profesionales y servicios activos simultáneamente ([00:17:54](#00:17:54)). El módulo también debe manejar el inventario de productos (como cremas) y, lo más importante, la base de datos de clientes y la gestión de gastos (impuestos, servicios) ([00:18:39](#00:18:39)).

* **Presupuesto y Tiempos de Implementación**: Diego Nelson se comprometió a enviar el presupuesto para el nuevo módulo al día siguiente después de realizar un análisis, el cual determinará los tiempos de desarrollo ([00:19:24](#00:19:24)). Se estimó que la implementación podría tomar entre dos semanas y un mes, dependiendo del análisis detallado ([00:20:16](#00:20:16)).

* **Gestión de Turnos y Opcionales Digitales**: Se discutió la forma actual de gestionar los turnos (vía WhatsApp, redes y presencial) y la documentación manual en Excels, que es propensa a errores. Diego Nelson propuso incluir como opcional en el presupuesto la posibilidad de un sitio web para que los clientes gestionen sus propios turnos, a lo que Giulia Casavecchia se mostró abierta ya que sus clientes buscan modernizar y digitalizar ([00:20:16](#00:20:16)).

* **Integración Técnica del Módulo y Flujo de Datos**: Se decidió que el nuevo módulo de punto de venta generaría la información de ventas, la cual se enviaría a "Gestión Nueve" (GT) para generar la factura a través de la API. El nuevo sistema se enfocará en la gestión de turnos para que no interfiera con la base de datos principal, y la integración será simple ([00:22:04](#00:22:04)).

* **Roles de Usuario y Acceso a Sistemas**: Se discutió cómo gestionar los accesos, acordando que el usuario del contador se crearía en Gestión Nueve. Cuando se adicione el nuevo módulo de estética, se implementarán mecanismos para que el usuario creado en Gestión Nueve pueda ingresar y luego crear otros usuarios y roles (como los de tipo empleado o colaborador) que solo tendrán acceso al módulo de estética ([00:26:06](#00:26:06)).

* **Finanzas y Seguimiento de Proyectos**: Se revisó un saldo y la necesidad de transferir dinero, descontando dos cargos de un servicio en dólares ([00:27:15](#00:27:15)). Además, se discutió la necesidad de avanzar en otros proyectos, como el de campañas políticas (socialítico) y el de consorcios, una vez que se termine de pulir el módulo de estética ([00:39:10](#00:39:10)).

* **Planificación de Proyectos Futuros**: Se reafirmó la importancia de terminar el módulo de estética, que será el inicio para ofrecer el servicio a otros centros ([00:23:36](#00:23:36)). Para avanzar con "Socialítico" y el de "Consorcium", Jorge Wingeyer solicitó que se defina la plantilla de diseño y los módulos requeridos, lo cual requerirá una reunión presencial para definir el alcance ([00:40:45](#00:40:45)).

* **Estrategia de Precios y Retención de Clientes**: Se discutió la estrategia de precios para el nuevo módulo, acordando un precio de licencia que permita revenderlo a varios clientes, manteniendo un presupuesto ajustado para atraerlos y evitar que lo abandonen. Se decidió que la licencia será esencialmente de por vida, y que la exportación de datos sería un servicio muy costoso, para asegurar la retención de clientes ([00:23:36](#00:23:36)) ([00:42:13](#00:42:13)).

* **Seguimiento de Errores y Desarrollo Pendiente**: Jorge Wingeyer se comprometió a seguir trabajando en la corrección de errores, particularmente los de paginación y el buscador, que afectan tanto a la vista de clientes como a la de proveedores ([00:43:08](#00:43:08)). Diego Nelson acordó revisar y agregar las notas de la reunión a los requerimientos de desarrollo ([00:24:40](#00:24:40)).

### Pasos siguientes recomendados

- [ ] Diego Nelson hará un análisis para determinar los tiempos de desarrollo del módulo de estética, incluyendo la opción de un sitio web para la gestión de turnos como un opcional en el presupuesto.  
- [ ] Diego Nelson y Jorge Wingeyer enviarán la propuesta de presupuesto detallada a Giulia Casavecchia mañana.  
- [ ] Diego Nelson agregará las notas y generará los requerimientos para el módulo de estética en base a la información de la reunión.  
- [ ] Jorge Wingeyer tiene que ver el tema de la plata, descontar los $17.37 dólares y transferir el resto a Diego Nelson.  
- [ ] Jorge Wingeyer debe seguir con los errores de paginación y del buscador en la sección de clientes y proveedores.

*Revisa las notas de Gemini para asegurarte de que sean correctas. [Obtén consejos y descubre cómo toma notas Gemini](https://support.google.com/meet/answer/14754931)*

*Danos tu opinión sobre el uso de Gemini para tomar notas en una [breve encuesta.](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8rXCK5eRfrkO_GaHuhynDxITOAIIigIgABgFCA&detailid=standard)*

# 📖 Transcripción

18 feb 2026

## GestioNube \- Estetica \- Transcripción

### 00:00:00 {#00:00:00}

   
**Diego Nelson:** esa. Ah.  
**Jorge Wingeyer:** Eh, ¿cómo veo acá el el boludo?  
**Diego Nelson:** Eh, compartir.  
**Jorge Wingeyer:** Ahí te comparto  
**Diego Nelson:** Eh,  
**Jorge Wingeyer:** completa  
**Diego Nelson:** eh, eh eh.  
**Jorge Wingeyer:** por acá. No  
**Diego Nelson:** Dale,  
**Jorge Wingeyer:** tiene,  
**Diego Nelson:** dale a transferir el botón azul que está a la derecha ahí donde dice Ah,  
**Jorge Wingeyer:** no pu este ah para pasa que este este es para transferir yo a  
**Diego Nelson:** no, no, claro, no. Sí, sí, sí,  
**Jorge Wingeyer:** otra persona.  
**Diego Nelson:** sí. No,  
**Jorge Wingeyer:** Tiene que ser mis cuentos  
**Diego Nelson:** entonces eh a ver si no  
**Jorge Wingeyer:** acáero  
**Diego Nelson:** no no si no andá a a ver andar tu dinero primero.  
**Jorge Wingeyer:** ya está. Ah, no, acá, acá tiene Sí, entiendo.  
**Diego Nelson:** Ingres en toarios.  
**Jorge Wingeyer:** alias eh este le  
**Diego Nelson:** Ahí está. Ahí está el CB.  
**Jorge Wingeyer:** pasar  
**Diego Nelson:** Eh, me dejaste en borrador ahí, qué malo.  
**Jorge Wingeyer:** pero en la parte tendría que aparecer Tengo muchas cosas incompletas, me di cuenta. La concha de madre.  
**Diego Nelson:** y hacer esto.  
**Jorge Wingeyer:** En fin.  
   
 

### 00:02:14 {#00:02:14}

   
**Jorge Wingeyer:** Sí, pasa que va saliendo ahí sobre el pucho, eh. Este, mira, quiero mejorar. ¿Qué prom le puedo tirar para que lo haga la vida? Por ejemplo, yo busco algo, tac, tac, tac, y no hay proveedores, pero me borra el coso, no puedo limpiar ni nada.  
**Diego Nelson:** Tengo que la es una pagada,  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** pero sí,  
**Jorge Wingeyer:** una pavadita en cliente en probadores. Pasa este,  
**Diego Nelson:** sí, sí,  
**Jorge Wingeyer:** bueno, viste eso que Julia está con sin luz,  
**Diego Nelson:** sí.  
**Jorge Wingeyer:** así que le dije que la esperamos hasta las 8 que cualquier cosa que me avise.  
**Diego Nelson:** Bueno,  
**Jorge Wingeyer:** Este,  
**Diego Nelson:** el que va el que va a estar contento Luciano,  
**Jorge Wingeyer:** ¿qué te iba a decir?  
**Diego Nelson:** ¿no?  
**Jorge Wingeyer:** Porque leita bien todo apurado.  
**Diego Nelson:** Eh, no, porque está lo puse a mirar dibujito.  
**Jorge Wingeyer:** Ah, una horita entera para disfrutar de la tele.  
**Diego Nelson:** No es hora de de  
**Jorge Wingeyer:** No, sí.  
**Diego Nelson:** telepon.  
**Jorge Wingeyer:** Ah, mira, este otro tengo el cuando quiero ir a página  
**Diego Nelson:** A,  
**Jorge Wingeyer:** dos,  
   
 

### 00:03:21 {#00:03:21}

   
**Diego Nelson:** espera. Sí.  
**Jorge Wingeyer:** mira,  
**Diego Nelson:** A ver.  
**Jorge Wingeyer:** sigue como que me refresca y me vuelve de vuelta. Sí,  
**Diego Nelson:** Sí. Ah,  
**Jorge Wingeyer:** tiene un refresh  
**Diego Nelson:** ese ese ya había resuelto, no me acuerdo en cuál,  
**Jorge Wingeyer:** ahí  
**Diego Nelson:** pero sí está está borrando el el pad el  
**Jorge Wingeyer:** el estado,  
**Diego Nelson:** query pad.  
**Jorge Wingeyer:** digamos. Ajá.  
**Diego Nelson:** Sí.  
**Jorge Wingeyer:** E cosa que a mí en debe ser un problema de caché que yo tengo porque a mí no me abre dashboard en esta error  
**Diego Nelson:** Bueno, el tallo y que qué  
**Jorge Wingeyer:** 500 al memory size,  
**Diego Nelson:** er  
**Jorge Wingeyer:** pero en esta. Pero si yo voy a la otra pestaña, a un incógnito.  
**Diego Nelson:** el mismo  
**Jorge Wingeyer:** Sí, no,  
**Diego Nelson:** usuario.  
**Jorge Wingeyer:** es otro usuario. Es otro otro tenal. Otro tenal. Puede ser por la información.  
**Diego Nelson:** Y pues a ver, prueba con otro tema. Prueba con el mismo tema.  
**Jorge Wingeyer:** A ver, eh, ¿cómo era acá? Cerar sesión. metí una pata gigante con el entre el sistema viejo y el nuevo.  
   
 

### 00:04:32 {#00:04:32}

   
**Jorge Wingeyer:** Te cuento a vos no más. Te cuento a vos no más que metí una una metí la pata grande con el sistema viejo y el nuevo. O sea, en el viejo las facturas ellos no se dieron cuenta.  
**Diego Nelson:** Eh  
**Jorge Wingeyer:** Las facturas cuando tenía un descuento,  
**Diego Nelson:** eh  
**Jorge Wingeyer:** el total a pagar le figuraba de menos. Entonces, entonces cuando pagaba pagaba menos y ahora el sistema este no calcula bien y  
**Diego Nelson:** claro, porque Ahora se hace todo todos los cálculos ahí en  
**Jorge Wingeyer:** dos. Sí.  
**Diego Nelson:** vivo.  
**Jorge Wingeyer:** llevar 12,000ones de pesos menos el le estaría debiendo. Este, acomodé acomodé ahí las transacciones para que para zpar,  
**Diego Nelson:** Híjole.  
**Jorge Wingeyer:** boludo. Pero pero si se pone el minucioso salta la ficha.  
**Diego Nelson:** Sí.  
**Jorge Wingeyer:** Este ahí este salió.  
**Diego Nelson:** Sí, un tema de datos. ten a volver a otra vez al el al  
**Jorge Wingeyer:** Sí, es la low side que creo que vos pusiste un máximo  
**Diego Nelson:** Bra.  
**Jorge Wingeyer:** ahí tope que vos lee creo para cuando compa nada que ver eso.  
**Diego Nelson:** No,  
**Jorge Wingeyer:** En producción.  
   
 

### 00:06:02 {#00:06:02}

   
**Jorge Wingeyer:** En producción sale bien.  
**Diego Nelson:** con el mismo usuario.  
**Jorge Wingeyer:** Sí. O bueno, sí en producción. producción no pruebo, pero en el de sí que el mismo la misma maquinita peor te porque está particionada tiene los dos sistemas  
**Diego Nelson:** Dero.  
**Jorge Wingeyer:** corriendo. Creo que sale bien mi máquina no más.  
**Diego Nelson:** está haciendo algo porque está leyendo mucho. Ah,  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** no, este depr. Por eso tardamente.  
**Jorge Wingeyer:** Ah,  
**Diego Nelson:** Fíjate,  
**Jorge Wingeyer:** sí,  
**Diego Nelson:** si volver ahora y y volver al dashboard que va a cargar rápido. Claro, pues ya está ya está ya está creado  
**Jorge Wingeyer:** cachó.  
**Diego Nelson:** el el coso.  
**Jorge Wingeyer:** Y este quiero arreglar e no sé si será por el SSR,  
**Diego Nelson:** Ya vist.  
**Jorge Wingeyer:** pero acá qué sé yo, Matesa, me como que me carga toda la página. Quiero que se recargue este no  
**Diego Nelson:** Sí, hay que verlo mejor.  
**Jorge Wingeyer:** más.  
**Diego Nelson:** También tiene un fetch eso, ¿no? Porque el dash también tenía fetch ahí, no sé, dice acá la  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** m\*\*\*\*\*.  
**Jorge Wingeyer:** este, pero sí.  
   
 

### 00:07:19 {#00:07:19}

   
**Jorge Wingeyer:** Bueno, ya estoy arreglando eso que un bardo el resumen de cuenta. Ahora por lo menos cierran algunos números que no cerrara nada. Desastre. Le figura bien 499\. Este le figuraba con un saldo a favor de 500,000 pesos. No sé que hay nada que hay. Son 500es porque claro, tomaba, ¿no? Deudor, eran saldos deudor.  
**Diego Nelson:** Ch con qué micrófono esto.  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** Te escucho distinto.  
**Jorge Wingeyer:** estoy con los auriculares. ¿Me escuchaba más feo?  
**Diego Nelson:** Te escucho más feo. Ocho  
**Jorge Wingeyer:** Ay, para que me confundí de Me escucha más cómodo.  
**Diego Nelson:** más feo. Te escucho más cómodo. Te escucho siempre.  
**Jorge Wingeyer:** A ver, audio espacial no disponible. No sé, che. Está normal.  
**Diego Nelson:** Ay, si no poner el micrófono del  
**Jorge Wingeyer:** Compo, eh, ¿cómo sería  
**Diego Nelson:** abajo,  
**Jorge Wingeyer:** eso?  
**Diego Nelson:** abajo donde está el microfonito. Tiene una flechita al lado ahí.  
**Jorge Wingeyer:** No, espérate los auriculares.  
   
 

### 00:08:47 {#00:08:47}

   
**Diego Nelson:** No, no. En el Google Map.  
**Jorge Wingeyer:** Ah.  
**Diego Nelson:** Le cambiar el micrófono en vez de que tome los virtuales. Tome de la mac ahí.  
**Jorge Wingeyer:** A ver.  
**Diego Nelson:** Ahí te tomó del iPhone.  
**Jorge Wingeyer:** Ah, ¿qué onda ahí?  
**Diego Nelson:** Ahí se escucha mejor.  
**Jorge Wingeyer:** Ahí apareció Yulia. A ver si están.  
**Diego Nelson:** Será pand  
**Jorge Wingeyer:** Ah, sí. ¿Cómo dejo compartir? Dejar representar o le puedo  
**Diego Nelson:** Es  
**Jorge Wingeyer:** aceptar ahí. ¿Cómo es? Hola, Julia. Ah. Hola.  
**Diego Nelson:** No funcionó.  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** No se escucha. con notas. Ah, ya le pusiste  
**Jorge Wingeyer:** Ahí,  
**Diego Nelson:** acá.  
**Jorge Wingeyer:** ahí se escucha.  
**Giulia Casavecchia:** Ahí está todo problemas tengo yo.  
**Jorge Wingeyer:** Sí. ¿Qué tal, Julia? ¿Cómo estás? Buenas tardes. No, no pasa nada. Suele pasar.  
**Giulia Casavecchia:** algo de la configuración de la computadora.  
**Jorge Wingeyer:** Sí, los permisos seguramente siempre pasan,  
   
 

### 00:12:33 {#00:12:33}

   
**Giulia Casavecchia:** Sí, algo.  
**Jorge Wingeyer:** así que bueno,  
**Giulia Casavecchia:** Bueno, me vino bien,  
**Jorge Wingeyer:** nada.  
**Giulia Casavecchia:** me vino bien ya para que quede  
**Jorge Wingeyer:** Sí, creo que bueno,  
**Giulia Casavecchia:** habilitado.  
**Jorge Wingeyer:** nos habremos cursado algún algunas veces con con Chobi nosotros, así que me conocés. Jorge,  
**Giulia Casavecchia:** Sí, algún cumpleaños.  
**Jorge Wingeyer:** sí,  
**Giulia Casavecchia:** ¿No te acordas de mí?  
**Jorge Wingeyer:** sí, sí, sí, sí, me acuerdo, me acuerdo. Este es Diego, Diego Nelson, mi socio con los que trabajamos.  
**Giulia Casavecchia:** ¿Cómo  
**Diego Nelson:** Ha.  
**Jorge Wingeyer:** Este,  
**Giulia Casavecchia:** estás?  
**Jorge Wingeyer:** y nada, eh, le pasé la propuesta a Diego, estuvimos charlando un poquito sobre lo que vos me comentaste y estuvimos pensando  
**Giulia Casavecchia:** Mm,  
**Jorge Wingeyer:** porque en realidad el sistema este es como muy grande. No sé si lo estuviste viendo o te había mostrado algo show y creo que entiendo que sí.  
**Giulia Casavecchia:** me mostró algo. Sí.  
**Jorge Wingeyer:** este no está tan orientado estética, más que nada por el tema de los turnos y eso.  
   
 

### 00:13:20 {#00:13:20}

   
**Jorge Wingeyer:** Entonces, estuvimos viendo de de hacer un módulo eh para que puedas seguir  
**Giulia Casavecchia:** Mhm.  
**Jorge Wingeyer:** trabajando con el sistema que viste y aparte tengas la la parte esta del para la estética de gestión de turnos, de llevar un poquito mejor los clientes con ellos. Así que ahí Diego que por ahí se expresa un poco mejor,  
**Giulia Casavecchia:** Bien.  
**Jorge Wingeyer:** es más técnico, te va a poder explicar eh la  
**Diego Nelson:** Sí.  
**Jorge Wingeyer:** propuesta.  
**Diego Nelson:** Eh, en basado cuando en el audio que le mandaste ahí a Jorge, eh, si la propuesta es hacer un módulo, o sea, hacer tipo un aplicativo distinto para la estética,  
**Giulia Casavecchia:** Sí.  
**Diego Nelson:** que lo manejen como una especie de punto de venta, que manejen los turnos, los clientes, todo ahí y eso a su vez alimenta este otro sistema, el de gestión nu básicamente sería eso.  
**Giulia Casavecchia:** Bien.  
**Diego Nelson:** e eh cómo es eh va a estar todo sincronizado. Los dos sistemas se van a sincronizar entre sí, se van a alimentar entre sí. E y bueno, el en cuanto al ahí al presupuesto va a ser, bueno, esto hay que presupuestarlo, digamos,  
**Giulia Casavecchia:** Mhm.  
**Diego Nelson:** como módulo aparte y después se paga el mensual del otro sistema como como siempre  
   
 

### 00:14:45 {#00:14:45}

   
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** digamos.  
**Jorge Wingeyer:** el sería el se paga la como una especie de suscripción por el uso de de este modulito que se paga  
**Giulia Casavecchia:** Bien,  
**Jorge Wingeyer:** una sola vez y después tener Sí.  
**Diego Nelson:** Claro, sí, es como una como una licencia que pagaría por este módulo.  
**Jorge Wingeyer:** Y después, bueno, tenés el mensual. La consulta es,  
**Giulia Casavecchia:** bien.  
**Jorge Wingeyer:** yo quiero saber el tema de la facturación, ¿la vas a llevar vos? ¿La van la vas a llevar desde el punto de venta?  
**Giulia Casavecchia:** Yo lo único que le hago es una consultoría porque ellos eh empezaron hace muy poquito, hace unos meses, ahora en octubre y están como muy desorganizados. Entonces ellos son, ellos se dedican a la parte estética, o sea, hacen eh operaciones, pero ahora abrieron esto como eh anexo, digamos, una clínica anexa y ahí está lo que hacen, o sea, tienen, no sé, quinesiólogos y demás que se dedican más a lo a lo estético, pero ahí en en la clínica ellos hacen cirugías estéticas, el marido es anestesiólogo, o sea, se dedican a la profesión. Ay, chicos, espérenme que me están cagando timbrando.  
   
 

### 00:15:45 {#00:15:45}

   
**Jorge Wingeyer:** Dí  
**Giulia Casavecchia:** Perdón, perdón, perdón. Eh, bueno,  
**Jorge Wingeyer:** problema.  
**Giulia Casavecchia:** les decía que yo lo único que le hago a estos chicos es como una consultoría para decirle, "Bueno, esto es lo que tienen para mejorar la parte eh más financiera, digamos. Eh, ellos llevan su contabilidad con su contador aparte y demás, pero sí la idea es organizarlo porque hoy por hoy no están ni facturando, imagínate. O sea, eh, yo no sé si va a facturar en cabeza de ella o del marido, pero sí tienen que tienen que empezar a facturar, o sea, eso tendría que estar vinculado con  
**Jorge Wingeyer:** Sí, sí, sí. El bueno,  
**Giulia Casavecchia:** AFIP.  
**Jorge Wingeyer:** el sistema este está, por eso te preguntaba,  
**Diego Nelson:** Ev.  
**Jorge Wingeyer:** el sistema este está vinculado con con Arca, eh,  
**Giulia Casavecchia:** Mhm.  
**Jorge Wingeyer:** pero justamente preguntaba por el tema de hacer cuando se hace el módulo, si el módulo también lo anexábamos a Arca o se iba a llevar toda esa parte desde el mismo sistema de gestión nubes.  
**Diego Nelson:** Claro, claro.  
**Giulia Casavecchia:** Tendría que estar  
**Diego Nelson:** Pasa que en Claro, en el módulo podemos poner eh,  
   
 

### 00:17:02

   
**Giulia Casavecchia:** vinculado.  
**Diego Nelson:** por ejemplo, podemos poner el el post de Mercado Pago, por ejemplo,  
**Giulia Casavecchia:** Ah,  
**Diego Nelson:** para que hagan los cobros desde ahí directamente,  
**Giulia Casavecchia:** buenísimo.  
**Diego Nelson:** o sea, que funcione como punto de  
**Giulia Casavecchia:** Bien. Sí, sí, sí.  
**Diego Nelson:** venta.  
**Giulia Casavecchia:** Eh, me gusta esto que me dicen. Así yo también cuando les pase el presupuesto les aclaro todas esas cosas a ellos.  
**Diego Nelson:** Sí, sí. Va a estar todo en su foto. Está  
**Jorge Wingeyer:** Va a estar va a estar todo bien detallado.  
**Giulia Casavecchia:** Buenísimo, buenísimo.  
**Jorge Wingeyer:** Sí. Entonces, bien el Claro.  
**Giulia Casavecchia:** Bien.  
**Jorge Wingeyer:** Yo yo pensé que vos le llevabas la parte contable también.  
**Giulia Casavecchia:** No, no, no, no,  
**Jorge Wingeyer:** Bien, bien,  
**Giulia Casavecchia:** no.  
**Jorge Wingeyer:** ¿no? Bueno, entonces en ese caso sí se sería una gestión medio que completa sobre el sobre este modulito específico de de la estética.  
**Giulia Casavecchia:** Lo único que por ahí no sé si te dije es el tema este de gestión de turnos, que ellos por ahí a la vez a la par pueden tener dos o tres servicios prestándose en simultáneo,  
   
 

### 00:17:54 {#00:17:54}

   
**Jorge Wingeyer:** en el mismo en el mismo  
**Giulia Casavecchia:** como que en un solo horario no es que va a estar una un solo servicio,  
**Jorge Wingeyer:** horario.  
**Giulia Casavecchia:** o sea, tienen como varios servicios que se van prestando en simultánea, o sea, que sea una algo de poner turnos que se pueda, no sé,  
**Jorge Wingeyer:** No,  
**Giulia Casavecchia:** No es superponer porque no va a ser de Claro.  
**Jorge Wingeyer:** sí, no, claro, no se superpone, pero eh son porque son distintos servicios eh en el mismo horario,  
**Giulia Casavecchia:** Exacto.  
**Jorge Wingeyer:** digamos, sí, lo van a prestar distintos  
**Giulia Casavecchia:** Exacto. Pueden estar puede estar la doctora haciendo una consulta y a la vez la una la masajista  
**Jorge Wingeyer:** profesionales.  
**Giulia Casavecchia:** y la cámara hiperbárica activa,  
**Diego Nelson:** Mhm.  
**Giulia Casavecchia:** o sea, cosas en  
**Jorge Wingeyer:** Bien. Sí, sí,  
**Giulia Casavecchia:** simultáneo.  
**Jorge Wingeyer:** sí. Está bien. Perfecto. Eh, ¿qué  
**Giulia Casavecchia:** Pero bueno, y lo otro es eh venden algunos productos,  
**Jorge Wingeyer:** más?  
**Giulia Casavecchia:** algunas cremas, pero el fuerte es la prestación de servicios, o sea,  
   
 

### 00:18:39 {#00:18:39}

   
**Jorge Wingeyer:** Bien.  
**Giulia Casavecchia:** también tenía que tener la parte de stock de lo que es cremas, ponerle inventario de bienes de cambio y pero el fuerte está en la venta de los servicios que  
**Jorge Wingeyer:** de servicio.  
**Giulia Casavecchia:** hace.  
**Jorge Wingeyer:** Bien, bien,  
**Giulia Casavecchia:** Eso,  
**Jorge Wingeyer:** bien.  
**Giulia Casavecchia:** qué sé yo, lo básico, digamos.  
**Jorge Wingeyer:** Sí,  
**Giulia Casavecchia:** Y bueno, obviamente lo de ventas,  
**Jorge Wingeyer:** está.  
**Giulia Casavecchia:** eh, base de datos de clientes,  
**Jorge Wingeyer:** ¿Y proveedores que tienen manejan o no?  
**Giulia Casavecchia:** ¿cómo?  
**Jorge Wingeyer:** Los manejan proveedores también todo o no van a ser Sí,  
**Giulia Casavecchia:** Eh, sí, tienen algunos tienen tienen. Sí, sí, sí. Probedores también.  
**Jorge Wingeyer:** eso va a ser chiquit bien.  
**Giulia Casavecchia:** Sí. Y bueno,  
**Jorge Wingeyer:** Eh,  
**Giulia Casavecchia:** lo que es gastos podríamos meterlos ahí también como para que quede todo junto, o sea,  
**Jorge Wingeyer:** gasto les sería servicio de impuestos,  
**Diego Nelson:** Aha.  
**Giulia Casavecchia:** impuestos.  
**Jorge Wingeyer:** servicio de luz, alquiler,  
**Giulia Casavecchia:** Sí, los que lavan las toallas,  
   
 

### 00:19:24 {#00:19:24}

   
**Jorge Wingeyer:** esas cosas de internet.  
**Giulia Casavecchia:** los que le limpian el  
**Jorge Wingeyer:** Bien,  
**Giulia Casavecchia:** piso.  
**Jorge Wingeyer:** perfecto. Esta sí,  
**Diego Nelson:** Mhm.  
**Jorge Wingeyer:** sí. Bueno, viste todas esas cosas por ahí no la no las teníamos tan claras y está bien  
**Giulia Casavecchia:** Sí.  
**Jorge Wingeyer:** Ah.  
**Giulia Casavecchia:** ¿Ustedes más o menos cuándo pueden pasarme un un presupuesto? Así yo después coordino con ellos una una reunioncita, así les doy la propuesta. Y eh no sé si ustedes qué tiempo tienen para hacer esta implementación. y demás o cómo cómo laburan con esto.  
**Diego Nelson:** Bien, eh presupuesto te lo pasamos mañana.  
**Giulia Casavecchia:** Ah,  
**Diego Nelson:** Eh ya hacemos el análisis,  
**Giulia Casavecchia:** bien.  
**Diego Nelson:** qué sé yo. Ahí cuando se hace el análisis ahí se va a determinar los tiempos, tiempo de desarrollo, o sea, en en horas humanas,  
**Giulia Casavecchia:** Sí, sí,  
**Diego Nelson:** digamos.  
**Giulia Casavecchia:** sí.  
**Diego Nelson:** ¿Cuánto lleva?  
**Giulia Casavecchia:** Obvio, obvio.  
**Diego Nelson:** Así que va a estar todo detallado ahí. Después del análisis te puedo estimar,  
**Giulia Casavecchia:** Buenísimo.  
   
 

### 00:20:16 {#00:20:16}

   
**Diego Nelson:** pero puede ser como puede ser dos semanas como puede ser un mes, no sé,  
**Giulia Casavecchia:** Claro.  
**Diego Nelson:** después va a salir del  
**Giulia Casavecchia:** Mm. Bien.  
**Jorge Wingeyer:** Te consulto,  
**Diego Nelson:** análisis.  
**Jorge Wingeyer:** Julia, eh, la gestión de turnos,  
**Giulia Casavecchia:** Sí,  
**Jorge Wingeyer:** ¿cómo lo llevan vía telefónica por WhatsApp no más? o tienen al algo,  
**Giulia Casavecchia:** sí.  
**Jorge Wingeyer:** algún sitio  
**Giulia Casavecchia:** Si lo hacen por WhatsApp, por redes y bueno, presencialmente, pero todo lo que llevan es son Excels, Excels, muy manual, muy sujeto a errores,  
**Jorge Wingeyer:** Claro. Sí. Perfecto.  
**Giulia Casavecchia:** digamos,  
**Diego Nelson:** están abiertos a hacer algún tipo de de sitio web como para que la gente gestione su propio turno?  
**Giulia Casavecchia:** y yo creo que podría ser, sí, o sea, no no se los planteé, pero ellos están interesados en en como modernizar digitalizar  
**Diego Nelson:** Claro,  
**Giulia Casavecchia:** todo también.  
**Diego Nelson:** claro. Podemos ponerlo como un opcional, digamos, dentro del  
**Giulia Casavecchia:** Sí, sí, sí, sí, sí,  
**Jorge Wingeyer:** Bien.  
**Giulia Casavecchia:** sí.  
**Jorge Wingeyer:** Sí.  
   
 

### 00:21:07

   
**Diego Nelson:** presupuesto.  
**Jorge Wingeyer:** Este,  
**Giulia Casavecchia:** Buenísimo.  
**Jorge Wingeyer:** bueno, yo creo que no tengo muchas más dudas. Sí, por eso te decía medio cortita, era porque teníamos algunas duditas chiquitas no más que yo por los dados me vine a mi  
**Giulia Casavecchia:** Yo justo otra vez sin luz dije, "No puede ser."  
**Jorge Wingeyer:** trabajo que tengo el grupo electrógeno para para asegurarme por las dudas con esto, pues con estos caldos.  
**Diego Nelson:** Solo  
**Jorge Wingeyer:** Sí, sí, sí, sí, sí.  
**Diego Nelson:** nos.  
**Jorge Wingeyer:** Así que bueno, Yulia, eso es todo. Ahora vamos trabajar con el presupuesto y te mandamos algo. Este, seguramente mañana está. Muchas gracias, muy amable por tu tiempo.  
**Diego Nelson:** Gracias.  
**Jorge Wingeyer:** Listo.  
**Diego Nelson:** Chao.  
**Jorge Wingeyer:** Chao.  
**Diego Nelson:** Chao.  
**Jorge Wingeyer:** Chao.  
**Diego Nelson:** Un car un  
**Jorge Wingeyer:** Le pregunté lo del turno. Eh, no te quería decir nada,  
**Diego Nelson:** caramelito.  
**Jorge Wingeyer:** D porque ya la conocía dos. Eh, le pregunté lo de los turnos porque estaba pensando en gestión turno.  
**Diego Nelson:** Eh,  
**Jorge Wingeyer:** No.  
**Diego Nelson:** sí.  
   
 

### 00:22:04 {#00:22:04}

   
**Diego Nelson:** N. Este es más simple. El gestión turno es más complejo, más más elaborado, más tiene otras cosas que esto no va a tener como como la generación de ella, ¿no? Que toda esa bola no. Este es resimple.  
**Jorge Wingeyer:** Bien,  
**Diego Nelson:** Este es un calendario más la parte de los turnos es la más  
**Jorge Wingeyer:** bien. Sí. No,  
**Diego Nelson:** fácil.  
**Jorge Wingeyer:** por eso el este cuando me empezó a hablar de turno dije, "Acá podemos meter el tuyo, pero pero no es muy  
**Diego Nelson:** Sí, sí. No, no, pero ese ya está hecho ya.  
**Jorge Wingeyer:** grande."  
**Diego Nelson:** Sí, ya está hecho para un nicho específico, no es no es para esto.  
**Jorge Wingeyer:** Bien.  
**Diego Nelson:** Yo inicialmente si lo pensé a ver si lo incluí después dije nada directamente con los médicos e porque si no se empieza a crecer demasiado.  
**Jorge Wingeyer:** Bien, este, ¿cómo armamos esto? Hacemos, seguimos, seguimos igual, hacemos un modulito porque la verdad que por si no va a ser muy engorroso de vuelta hacer todo el todo el tema de lo que es integración con arca.  
**Diego Nelson:** No, no, eso que facture directamente se cuando a ver esto Cuando cuando el punto de venta genere una venta y se y se tengan que generar una factura, la factura esa la se vaya a gestión nu y gestión nueve a través con la API va a generar una factura y va a devolver al sistema.  
   
 

### 00:23:36 {#00:23:36}

   
**Diego Nelson:** No vamos a volver,  
**Jorge Wingeyer:** Ah.  
**Diego Nelson:** ¿entendés? nos vamos a hacer,  
**Jorge Wingeyer:** Ah. Sí.  
**Diego Nelson:** nos vamos a volver integrar en este sistema eh no este ahí lo  
**Jorge Wingeyer:** Bien.  
**Diego Nelson:** que tiene que tener este es la gestión de los turnos y eso digamos ese que para que no para que no hagan ruido en la otra base de datos, ¿entendés?  
**Jorge Wingeyer:** Bien, perfecto. Este, ay, me da miedito, pero sí voy a decir que es simple esa integración de AP,  
**Diego Nelson:** No tenga miedo.  
**Jorge Wingeyer:** ¿no? Entonces, este es un módulo resimple, eh, clientes  
**Diego Nelson:** Sí, es un Sí,  
**Jorge Wingeyer:** proveedores.  
**Diego Nelson:** sí. clientes, proveedores, turnos, o sea, un punto de eso básicamente un punto y en gestiones,  
**Jorge Wingeyer:** Sí, está.  
**Diego Nelson:** básicamente y después de esto ya se lo puedo ya ofrecer a todas las estéticas.  
**Jorge Wingeyer:** Es que sí. Este y bueno,  
**Diego Nelson:** Después hacemos marketpetic y lo vendemos  
**Jorge Wingeyer:** hay que avanzar. Olvídate que se que se sumen todo.  
**Diego Nelson:** a  
**Jorge Wingeyer:** Hay un par de estéticas ahí que puedo llegar a conseguir.  
   
 

### 00:24:40 {#00:24:40}

   
**Diego Nelson:** Sí, si estética ahí por todos lados, ¿no?  
**Jorge Wingeyer:** Pasé dulce.  
**Diego Nelson:** Sí. Encima y eso eso acá después si te vas a los barrios hay cada estética chiquitita, boludo, en los barrios.  
**Jorge Wingeyer:** Sí, sí,  
**Diego Nelson:** Yo me acuerdo una que estaba ahí cerca de la casa de mi  
**Jorge Wingeyer:** sí.  
**Diego Nelson:** viejo y era una casa, la alquilaron  
**Jorge Wingeyer:** Y es que sí hacen estética en cualquier lado.  
**Diego Nelson:** y  
**Jorge Wingeyer:** Escucha, ¿qué presupuestos? Bueno, vos este yo lo único que te pido que no no mates con el presupuesto porque la idea  
**Diego Nelson:** le pongo 20 20 la hora.  
**Jorge Wingeyer:** este porque qué s yo para poder revenderlo, digamos, este tiene que ser un momento que podamos venderlo a varios como una suscripción, no suscripción, sino la la la  
**Diego Nelson:** Eh,  
**Jorge Wingeyer:** licencia, digamos.  
**Diego Nelson:** la licencia, sí, la licencia del módulo.  
**Jorge Wingeyer:** Igual tampoco va a hacer mucho trabajo, bro. Si el formulario no más son tres formularios.  
**Diego Nelson:** tiene su tiene su su poquito lógica llevar por lo menos dos semanas fácil su temita de lógica también o sea es  
**Jorge Wingeyer:** Bien.  
**Diego Nelson:** fácil pero a ver tiene su lógica, pero no es lógica compleja como la de gestión V, por ejemplo.  
   
 

### 00:26:06 {#00:26:06}

   
**Jorge Wingeyer:** Sí, tiene la este, así que bueno, vamos a avanzar. Yo creo que esto va a salirón si no nos  
**Diego Nelson:** Sí, sí, ya, ya. Sí.  
**Jorge Wingeyer:** desubicamos.  
**Diego Nelson:** Eh, voy a poner ahora esto de las notas. A ver, acá la nota está tomando el otro audio. Y bueno, yo ya el otro día se había hecho los requerimientos.  
**Jorge Wingeyer:** Sí, sí.  
**Diego Nelson:** Voy a volver, voy a agregar estas notas y voy y voy a volver a a generar requerimiento en base a eso  
**Jorge Wingeyer:** Ellos no  
**Diego Nelson:** al eh  
**Jorge Wingeyer:** van a tener acceso entonces al sistema de gestión nube contador,  
**Diego Nelson:** contador puede tener.  
**Jorge Wingeyer:** digamos. Bien.  
**Diego Nelson:** Sí, sí, sí, sí. El contador sí. E sí, sí. Y también también ten hay que tener en cuenta que tenemos que darle acceso a tipo empleado y esa onda  
**Jorge Wingeyer:** Eso tiene los eh Sí,  
**Diego Nelson:** colaborador.  
**Jorge Wingeyer:** eso se maneja por roles  
**Diego Nelson:** Sí, sí, pero en ese en ese módulo,  
**Jorge Wingeyer:** Claro. A través del módulo eh vos creas el rol contador con L y vas acceder  
**Diego Nelson:** Claro, claro.  
**Jorge Wingeyer:** a Sí.  
   
 

### 00:27:15 {#00:27:15}

   
**Diego Nelson:** va a manejar a base de datos de ese módulo,  
**Jorge Wingeyer:** O sea,  
**Diego Nelson:** ¿entendés?  
**Jorge Wingeyer:** vos vos generarías el creu desde el módulo, le das los permisos y ahí va a entrar a vive en el módulo,  
**Diego Nelson:** Y pero vive en el módulo. Vive en el módulo.  
**Jorge Wingeyer:** pero va a poder tener pero va a poder acceder desde va a haber que cambiar toda la lógica de gestión nube  
**Diego Nelson:** Mm.  
**Jorge Wingeyer:** de  
**Diego Nelson:** No, no, no.  
**Jorge Wingeyer:** login.  
**Diego Nelson:** el la persona que vos agregas ahí en el en el módulo no tiene acceso a GT.  
**Jorge Wingeyer:** Ah, se le crea un usuario en gestión nue al contador,  
**Diego Nelson:** Claro, son No, no, no, no.  
**Jorge Wingeyer:** te digo yo.  
**Diego Nelson:** Al contador le crear el usuario G. ese usuario que se crea gestion automáticamente al al adicionar el módulo, vamos a tener que poner algunos mecanismos para meterle el módulo de este puede usar este módulo. Ese usuario que se crea en gestión va a poder ingresar al módulo y ahí crear otros usuarios que van a usar el módulo.  
**Jorge Wingeyer:** Bien, bien, bien, bien. Este,  
**Diego Nelson:** De última le podemos ofrecer también que paguen en cuota con tarjeta y guardamos el link  
**Jorge Wingeyer:** y sí, y sí,  
**Diego Nelson:** de  
   
 

### 00:28:31

   
**Jorge Wingeyer:** sí, sí, sí. Este, de una. A ver si quiero ver si de la plata.  
**Diego Nelson:** si mandame porque estoy 9000 pesos todo lo que me queda.  
**Jorge Wingeyer:** Y está en la está ahí en la en la en la o sea, vos ten acceso a la cuenta, así que retirar n más este nada más retirar todo.  
**Diego Nelson:** Sí,  
**Jorge Wingeyer:** Hay que descontar no más lo del lo del Sí,  
**Diego Nelson:** no sé cuánto por eso. A ver.  
**Jorge Wingeyer:** tengo que ver acá te digo para miró que viste que me cobró dos veces. Dos cositas en realidad son no dos veces eh  
**Diego Nelson:** dos  
**Jorge Wingeyer:** histórico.  
**Diego Nelson:** veces.  
**Jorge Wingeyer:** Lara del forger 12 y y 5 con37 son 17 con37 dólares.  
**Diego Nelson:** 7 con 37\.  
**Jorge Wingeyer:** Deberíamos comprar un después cuando tengamos más plata acá comprar algunos. Pasa que mercado pago muy caro el dólar, bro, para comprarla acá.  
**Diego Nelson:** No, no hay que comprar en coso.  
**Jorge Wingeyer:** Sí, sí, en otro lado.  
**Diego Nelson:** en  
**Jorge Wingeyer:** Sí, no, yo por ahí compro en en naranja,  
**Diego Nelson:** el  
**Jorge Wingeyer:** a veces compro en Brubank, a veces compro en el hipotecario, está muy barato, suele estar el dólar.  
   
 

### 00:29:54

   
**Jorge Wingeyer:** Si ponerle el oficial está 1415, el hipotecario lo tiene a 1416\. Este, así que  
**Diego Nelson:** No me acuerdo. No me acuerdo con con qué.  
**Jorge Wingeyer:** bueno,  
**Diego Nelson:** ¿Con qué entré yo?  
**Jorge Wingeyer:** habrá entrado con el de tres líneas, pero  
**Diego Nelson:** Me dice que no.  
**Jorge Wingeyer:** capaz.  
**Diego Nelson:** Ahí intenté entrar con esta línea y me dice que no.  
**Jorge Wingeyer:** Bueno, pero vos tenés las credenciales, todo en el Igual yo te aviso cuando cuando deposita y te transfiero.  
**Diego Nelson:** Sí, mandame nada más.  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** me dice que no  
**Jorge Wingeyer:** Este este Jorge  
**Diego Nelson:** existeña.  
**Jorge Wingeyer:** Winger@lineas está con esa Jorge Wing @liña  
**Diego Nelson:** No, pero te acordas que vos me habías agregado.  
**Jorge Wingeyer:** dice.  
**Diego Nelson:** A ver, voy a probar con  
**Jorge Wingeyer:** No,  
**Diego Nelson:** Jorge.  
**Jorge Wingeyer:** yo te agregué como pero no se podía. Eso sí pudimos. Sí, si vos hiciste la integración.  
**Diego Nelson:** Sí, sí, por eso probar con Diego L.  
**Jorge Wingeyer:** ¿Cómo sería eso?  
**Diego Nelson:** Bueno,  
**Jorge Wingeyer:** Te comparto mi pantalla y vemos a ver si  
   
 

### 00:31:03

   
**Diego Nelson:** espera, esper, espera, espera. Voy a probar  
**Jorge Wingeyer:** encontramos  
**Diego Nelson:** con pasa que  
**Jorge Wingeyer:** a colaboradores acá. Ver. Sí. Diegonelson@gmail.com.  
**Diego Nelson:** con Gmail Diego Nelson.  
**Jorge Wingeyer:** dieelson@gmail.com.  
**Diego Nelson:** Ah, ahí está. Entonces  
**Jorge Wingeyer:** Vamos.  
**Diego Nelson:** ese aí contraseñ loco este coso. A ver, mandamos mail. No quiero, no me acuerdo la contraseña, así que mandamos mail. Ahí está entrando George de las yo sé para qué te da la opción de ingresar con Google y después te pide contraseña.  
**Jorge Wingeyer:** Che, eh, está linda la Julia, está linda. Las flacas que te gustan así,  
**Diego Nelson:** ¿Estás o no?  
**Jorge Wingeyer:** ¿eh? No sé, che, no sé, la verdad, eh.  
**Diego Nelson:** Buenas, buenas gomas tenía  
**Jorge Wingeyer:** Sí, sí. Este, ¿qué te iba a decir? Bueno, voy a seguir trabajando en esto, bro. Esta cosa, bro.  
**Diego Nelson:** Bueno, esta cosa no quiere entrar.  
**Jorge Wingeyer:** Este, bueno, pero no importa, Tony bien, tengan descuento los 17 este  
   
 

### 00:33:19

   
**Diego Nelson:** Dale. ¿Cuántos serían?  
**Jorge Wingeyer:** y el dólar  
**Diego Nelson:** 17\.  
**Jorge Wingeyer:** de creo está abajo.  
**Diego Nelson:** Está bajando. Bueno, para esto, para esto conviene, pero después para cobrarnos.  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** Dó 1420  
**Jorge Wingeyer:** 1420\.  
**Diego Nelson:** 1435\.  
**Jorge Wingeyer:** Ah, claro, yo me entré al dolarito. Sí, bueno, está bien mejor porque de ahí me debitan. Entonces le compro ya.  
**Diego Nelson:** 1435 1435 \*  
**Jorge Wingeyer:** Ah.  
**Diego Nelson:** 17 24,395  
**Jorge Wingeyer:** Bien, la diferencia es acá.  
**Diego Nelson:** C  
**Jorge Wingeyer:** Te voy a te voy a ceder todo el toda mi ganancia, mi parte hasta que te acomodes,  
**Diego Nelson:** 24395ele 400  
**Jorge Wingeyer:** Dieguín.  
**Diego Nelson:** 2400\. Gracias Ch.  
**Jorge Wingeyer:** Te voy a hacer hasta que te acomodes, mi estimado. No quiero que caigas en la pobreza.  
**Diego Nelson:** Esta pobreza que no se  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** quita.  
**Jorge Wingeyer:** este es nuestro  
**Diego Nelson:** Estuve mirando mucho,  
**Jorge Wingeyer:** año.  
**Diego Nelson:** mucho hype de de astrología.  
   
 

### 00:34:42

   
**Diego Nelson:** Eh, sí, es el año, es el año libre.  
**Jorge Wingeyer:** Bien. Sí, a mí yo igual muchos de eso no les creo porque también dicen yo todo lo que miro dicen este el año de Capricornio después de no sé como 800 años en la luna, en Mercurio, por fin salió y este es el año y yo obviamente que yo veo así, acomodo todo para que sí porque está no está yendo bien,  
**Diego Nelson:** Claro, claro, claro, claro.  
**Jorge Wingeyer:** estamos teniendo clientes así que pero sí es nuestro año.  
**Diego Nelson:** Sí, sí. Eh, pero o sea, es raro que todos estén coincidiendo lo mismo. Es el tema.  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** Cuando cuando todos te dicen lo mismo, bueno, ya como una  
**Jorge Wingeyer:** es que sí,  
**Diego Nelson:** tendencia,  
**Jorge Wingeyer:** che. ¿Cuándo se revolvía vacaciones este el de Thomas? Expreso Thomas.  
**Diego Nelson:** no sé, mañana le voy escribir en el grupo.  
**Jorge Wingeyer:** Este,  
**Diego Nelson:** Me parece que se está durmiendo el chavón.  
**Jorge Wingeyer:** sí. o sacó algo, otra cosa.  
**Diego Nelson:** Él él todavía no se está dando cuenta que nosotros dos vamos a tener que trabajar 6 meses.  
**Jorge Wingeyer:** Es que sí,  
   
 

### 00:35:50

   
**Diego Nelson:** No se está dando cuenta de eso.  
**Jorge Wingeyer:** igual está  
**Diego Nelson:** Mañana le pegetada el grupo.  
**Jorge Wingeyer:** bien. Este es que  
**Diego Nelson:** se mueva, bro. Tienen que hacer ir a hablar n más con la gente,  
**Jorge Wingeyer:** sí  
**Diego Nelson:** bro, y después cobrado, ¿no?  
**Jorge Wingeyer:** no deja de compartir tando recurso al  
**Diego Nelson:** Así. Sí, así esito. Estamos este año va a ser.  
**Jorge Wingeyer:** pedo.  
**Diego Nelson:** Es más, a mí me dijo que que este año va a ser tanto tanto de dinero como en el amor me dijo.  
**Jorge Wingeyer:** Y bueno, está arrancando.  
**Diego Nelson:** El amor está arrancando,  
**Jorge Wingeyer:** Escucha,  
**Diego Nelson:** así que  
**Jorge Wingeyer:** no te volví a escribir así en escondidita.  
**Diego Nelson:** eh ayer ayer estuvimos orando un ratito, pero que está de vacaciones que está en la casa ahí,  
**Jorge Wingeyer:** Sí, el otro y sí me encanta porque está  
**Diego Nelson:** ahí se complica la clandestinidad.  
**Jorge Wingeyer:** subiendo una cantidad impresionante de historias en Instagram, boludo.  
**Diego Nelson:** Ah, sí, no, porque me cansé de estar compartiendo así de mandar tipo individual. Ahora descubrí que puedo mandar ahí. Si quieren miren ahí, si no no miren, chao.  
   
 

### 00:37:04

   
**Jorge Wingeyer:** Chao.  
**Diego Nelson:** Únanse todo, ¿no?  
**Jorge Wingeyer:** Está  
**Diego Nelson:** Hay hay una hay una que viene,  
**Jorge Wingeyer:** bien.  
**Diego Nelson:** ¿eh? Sí, seguro, ¿viste? Porque viste vi que viste todas mientras estabas ocupado  
**Jorge Wingeyer:** No, yo le paso, le pongo así, tac, tac, tac, tac.  
**Diego Nelson:** hoy.  
**Jorge Wingeyer:** Voy apretando y donde veo donde donde una me aparece la imagen que me impacta la ahí la dejo. Si no voy tac tac tac tac sacando no porque me molesta  
**Diego Nelson:** Sí. Bueno, bueno, ya ya creo que ya ya se fue la que había publicado ayer, digamos,  
**Jorge Wingeyer:** el  
**Diego Nelson:** de de cómo cómo hacer el año de Libra, que era con la manito así, o sea, mi tipo mi estado para, o sea, mi forma de contestar todo este año va a ser listo  
**Jorge Wingeyer:** éxito.  
**Diego Nelson:** y sigo con mi vida. Así que andá anda preparándote.  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** Escúchame,  
**Jorge Wingeyer:** Eh, bro, no no no están así,  
**Diego Nelson:** escúchame.  
**Jorge Wingeyer:** bro, que que tenemos que hacer cosas,  
**Diego Nelson:** No, no, no,  
**Jorge Wingeyer:** bro. Tengo que  
**Diego Nelson:** no sabes que a lo que a los que están  
   
 

### 00:38:01

   
**Jorge Wingeyer:** laurar  
**Diego Nelson:** conmigo, yo le doy le doy ficha resto dedito. Sí, así como le hice a Pupi, ¿viste?  
**Jorge Wingeyer:** éxitos.  
**Diego Nelson:** Así como le hice a Pupi. Así dedito.  
**Jorge Wingeyer:** Seach este no  
**Diego Nelson:** Se escuchame. Sabes que estaba pensando,  
**Jorge Wingeyer:** est  
**Diego Nelson:** te eh sí te escribí, pero al final vos no me diste mucha bola. Que el otro día,  
**Jorge Wingeyer:** cuándo  
**Diego Nelson:** bro. Eh, o no sé si viste, capaz que viste, no, pero no me contestaste y fuimos con las No, no, no.  
**Jorge Wingeyer:** en Instagram.  
**Diego Nelson:** en el en el WhatsApp que que estoy hablando con la con la Romi, que pensamos igual tenemos el mismo tipo de cerebro,  
**Jorge Wingeyer:** Sí, sí, me dijiste.  
**Diego Nelson:** así que  
**Jorge Wingeyer:** Sí, no, le leí eh leí y no sé, no te respondía eso. Sí,  
**Diego Nelson:** no me ignorante la alta  
**Jorge Wingeyer:** me acuerdo que me dijiste tienen tienen el mismo, ¿cómo era que usaste la palabra?  
**Diego Nelson:** capacidad, la misma alta  
**Jorge Wingeyer:** El esaú sabes que este eso es un para mí es un es un autismo que tiene un nombre que es cuando son muy inteligentes, digamos,  
   
 

### 00:39:10 {#00:39:10}

   
**Diego Nelson:** Alta capacidad se llama.  
**Jorge Wingeyer:** eh tienes ese Sí, puede  
**Diego Nelson:** Este, yo en teoría,  
**Jorge Wingeyer:** S.  
**Diego Nelson:** según Gemini, lo mío es TDAH más alta capacidad que en combinación se llama doble excepcionalidad. se llama en combinación y es como que el como que mi TH va más como internamente porque la alta capacidad es tan rápida que más cara para fuera, como para afuera como que me muestro normal, ¿entendés? Es rarísimo.  
**Jorge Wingeyer:** Mm.  
**Diego Nelson:** Bueno, aparentemente ella está con la misma en la misma condición. Lo que yo estaba pensando es que si ella se suma después, agarrate, Jorge. Vamos.  
**Jorge Wingeyer:** Y bueno, mientras mientras a mí me laburen y me respondan, yo soy work da este yo la verdad que  
**Diego Nelson:** En realidad,  
**Jorge Wingeyer:** hagan lo que quieran  
**Diego Nelson:** mientras todos respondamos, porque tambén vos sos pero hace mucho hace mucho que venimo.  
**Jorge Wingeyer:** mientras por eso no me Y sí, bueno, pero lo que pasa que nos concretamos Por ejemplo, ahora eh yo ayer estuve con quién estuve hablando ayer, antes deayer. Ah, ayer el No, antes de ayer eh estuve hablando con una chica que el novio es medio de familia,  
**Diego Nelson:** Hm.  
**Jorge Wingeyer:** eh, no sé el apellido, te miento, si te digo, pero es medio de familia, son medio políticos todos, eh, del palo radical.  
   
 

### 00:40:45 {#00:40:45}

   
**Jorge Wingeyer:** Y ahí yo le tiré, mirada ahora para la para la elección estamos trabajando ahí con con un amigo en un sistemita  
**Diego Nelson:** Mhm.  
**Jorge Wingeyer:** que es para para las campañas políticas que tiene todo esto. Le estuve comentando así también tenemos que reactivar todas esas cosas. Está bien. Yo, por ejemplo, yo ahora estoy reloco con esto porque quiero terminar deirlo,  
**Diego Nelson:** Por eso, por eso hay que terminar esto. Una vez que terminamos esto, escucha.  
**Jorge Wingeyer:** pero hay que sacar esos proyectos que que pueden, capaz que capaz que no funcionan, pero si si funcionan se las pega, se pega en el palo, bro, y salimos.  
**Diego Nelson:** Sí, sí, por eso.  
**Jorge Wingeyer:** Vamos a estar  
**Diego Nelson:** Sí, por eso e est menos planeando un poco por arriba termin de pulir esto que está faltando todos estos pequeños errores que hay acá en Gón.  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** empezar a ser eh eh socialítico y empezar a hacer el otro, el de consorcium.  
**Jorge Wingeyer:** Mhm.  
**Diego Nelson:** Ese es muy bueno también.  
**Jorge Wingeyer:** Sí.  
**Diego Nelson:** Ahí como es bueno poner a trabajar a la chica esta tiró muy buen montón de cosas que nos falta ahí. Hay que explotar. hasta que  
**Jorge Wingeyer:** Es que sí, hasta que explote.  
   
 

### 00:42:13 {#00:42:13}

   
**Jorge Wingeyer:** Escuchad.  
**Diego Nelson:** explote.  
**Jorge Wingeyer:** Bueno, así que no por eso última, cuando yo lo único que necesito para arrancar, por ejemplo, con socialítico, que vos me hagas la plantilla, por así decirlo, el todo lo que es el diseño del layout. y me diga, "Escucha, Jorge, hay que hacer este módulo, este módulo, este módulo,  
**Diego Nelson:** Bueno,  
**Jorge Wingeyer:** este módulo.  
**Diego Nelson:** por eso tenemos que tenemos que reunirnos a definir  
**Jorge Wingeyer:** Le meto eso no necesito para arrancar.  
**Diego Nelson:** eso porque son varios varios módulos por  
**Jorge Wingeyer:** Sí,  
**Diego Nelson:** eso va a tener que venir un día  
**Jorge Wingeyer:** sí,  
**Diego Nelson:** y bueno después que terminemos  
**Jorge Wingeyer:** sí. Eso es lo de menos. Me voy. Este,  
**Diego Nelson:** con Pero así como hicimos  
**Jorge Wingeyer:** sí. Este,  
**Diego Nelson:** con gestión nos sentamos acá en la pizarra y empezamos acá eso mismo tenemos que  
**Jorge Wingeyer:** y bueno,  
**Diego Nelson:** hacer.  
**Jorge Wingeyer:** así es que sí. Este y bueno, nada, vamos a vamos a meterle ficha, no más a terminar. ¿Qué te parece con este? ¿Qué sé yo qué me parece ahora?  
**Diego Nelson:** Sí, bro.  
   
 

### 00:43:08 {#00:43:08}

   
**Diego Nelson:** Yo necesito tarasca, así que hay que meter a todo, a todo, a todo.  
**Jorge Wingeyer:** Todo, todo, todo.  
**Diego Nelson:** Nada.  
**Jorge Wingeyer:** Eh, bueno, te dejo, eh, metele el presupuestito ese arm  
**Diego Nelson:** Mhm. ¿Qué me encargado de  
**Jorge Wingeyer:** y vamos a tratar de no liquidarlo no más porque a mí me interesa  
**Diego Nelson:** eso?  
**Jorge Wingeyer:** atraparlos, engancharlos y tenerlos reen si quieren dejar van a perder toda la info, así que tipo que casi por  
**Diego Nelson:** Sí, sí, nunca la vamos a poner.  
**Jorge Wingeyer:** vida y sí.  
**Diego Nelson:** Si ni siquiera la info le cobramos parte. La exportación te sale más caro que la licencia.  
**Jorge Wingeyer:** Este este así  
**Diego Nelson:** La exportación de tus datos sale más caro que la licencia.  
**Jorge Wingeyer:** que así que sí, por eso para mí lo porque aparte bien le das los datos, pero ¿y qué van a hacer? No,  
**Diego Nelson:** Sí, se la da, se la da.  
**Jorge Wingeyer:** van a tener que buscar un alguien que que van a tener que no van a poder hacer nada  
**Diego Nelson:** Ah, se la mandar le mandar una copia del SQL y  
**Jorge Wingeyer:** en sí un CCBo que es  
**Diego Nelson:** arreglate.  
**Jorge Wingeyer:** separado por coma. Sí, hace 28 millones de páginas,  
   
 

### 00:44:20

   
**Diego Nelson:** Sí, no, pero pasa que un CSB lo pueden levantar en un Excel.  
**Jorge Wingeyer:** broudo.  
**Diego Nelson:** Mejor un Jason.  
**Jorge Wingeyer:** Se lo mandé J. Acá está tu  
**Diego Nelson:** Eh,  
**Jorge Wingeyer:** dato.  
**Diego Nelson:** eso eh vamos vamos a meterle en CL más cosa no gastar más plata en tu cuenta de metemos ahí.  
**Jorge Wingeyer:** Sí, sí, sí, sí. Eh,  
**Diego Nelson:** Pos  
**Jorge Wingeyer:** sí. Que bueno. Este, voy a voy a seguir con estos errores. V hacer lo de eso, lo del lo  
**Diego Nelson:** entre hoy y mañana.  
**Jorge Wingeyer:** de la paginación. Sí, mañana será está con con Lucho este la paginación y el buscador ese  
**Diego Nelson:** Sí,  
**Jorge Wingeyer:** horrilo. En los dos, tanto en cliente como proveedores. Pasa lo  
**Diego Nelson:** probar. Sí,  
**Jorge Wingeyer:** mismo.  
**Diego Nelson:** estoy haciendo ayuno de 24 horas.  
**Jorge Wingeyer:** ¿Qué está haciendo?  
**Diego Nelson:** Ayuno de 24 horas.  
**Jorge Wingeyer:** Ah, ayuno de 24\. Estoy haciendo yo de 24 horas.  
**Diego Nelson:** Sí,  
**Jorge Wingeyer:** No entendía que  
**Diego Nelson:** sí, sí. Justo alejé el micrófono,  
**Jorge Wingeyer:** ayuno.  
**Diego Nelson:** ¿eh? Sí, ya hoy, hoy, hoy arranqué el tercero. No, bien. Le  
**Jorge Wingeyer:** ¿Y en qué vamos a hacer?  
**Diego Nelson:** meté,  
**Jorge Wingeyer:** 24 horas y y después que comés y después 24 horas de  
**Diego Nelson:** ¿no? Eh, 24 horas lo hacé.  
**Jorge Wingeyer:** vuelta.  
**Diego Nelson:** dos veces por semana, pero no, no todos los días es mucho.  
**Jorge Wingeyer:** Ah, a ver. Sí, por eso,  
**Diego Nelson:** Después el reto de los días hago el reto de los días le hago a Jun Intermitente no más como  
**Jorge Wingeyer:** por eso  
**Diego Nelson:** venía haciendo, ¿viste?  
**Jorge Wingeyer:** pregunte.  
**Diego Nelson:** Sí, ya. A ver, de 16 a 24 son eh 8 horas más tampoco es mucho, pero sí le meté agüita con sal tranca.  
   
 

### La transcripción finalizó después de 00:46:38

*Esta transcripción editable se ha generado por ordenador y puede contener errores. Los usuarios también pueden cambiar el texto después de que se haya generado.*