Estas son algunas de las apps desarrolladas por los alumnos:

### Conversor de Moneda
> La funcionalidad principal de la aplicación consiste en realizar la conversión de un determinado monto de dinero en una moneda de origen a una moneda de destino, como así también mostrar las cotizaciones de las monedas más importantes en Peso Argentino. El núcleo de estas operaciones funciona a través de un servicio web localizado en http://www.webservicex.net/ws/WSDetails.aspx?CATID=2&WSID=10 
> Con respecto a las características del programa, este cuenta con dos activitys principales, el conversor propiamente dicho (que funciona a manera de calculadora) y otra que se encarga de mostrar las cotizaciones en peso Argentino de las monedas más importantes, teniendo en cuenta las que se consideran (9) en la web del Banco Nación. Ambas activitys funcionan a partir del sevicio web, pero la de cotizaciones almacena la información en el file system local (mediante archivos), lo que permite contar con información medianamente actualizada aunque no se disponga de conexión a red o internet en el momento de ejecutar la aplicación.
> Con respecto al funcionamiento, el servicio permite obtener la cotización entre 151 monedas/divisas y trabaja a partir de una URL en donde se deben especificar los parámetros necesarios, esta URL devuelve un archivo XML que en la aplicación es parseado mediante un HandlerXML (SAX) para obtener el resultado de la cotización. 
> El acceso al servicio se realiza en un hilo en segundo plano mediante el empleo de AsyncTask, para evitar el bloqueo de la interface principal en el momento de obtener la cotización.
> Otras características son el uso preferencias de usuario para almacenar las selecciones del mismo, localización completa en Español e Inglés y el manejo de visualización portrait/landscape en caso de rotación del dispositivo.

Autor: Ezequiel Luis Santangelo
### ChecklistForPlanes
> La aplicación gestionará los checklists necesarios para comprobar el procedimiento ante un vuelo. 
> Estos checklists dependerán del tipo de avión e instancia (pre vuelo, vuelo, etc) y se permitirá guardar los chequeos.
> La aplicación estará basada en una aplicación existente llamada Cessna Checklist 172, a la cual se le añadirán algunas mejoras: posibilidad de reiniciar el checklist, guardar ante una interrupción, validaciones relativas al orden de los items.

Autores: Pablo Vizzi, Nazareno Gallizio
### Soccer stats
> La idea es que el usuario elija un país o liga, luego un equipo y le traiga los últimos resultados. A partir de ahí se podrá navegar con el historial de partidos, la clasificación, etc. Cuando lo desee podrá cambiar de país, liga y equipo.
> Las consultas se harán a una API que devolverá el resultado en formato XML o Japón. Estoy analizando la información que la API puede proveer y ampliar el alcance de la aplicación.
> Las pruebas que estuve haciendo pruebas con un sdk mínimo de 4y un target / máximo de 19.

Autor: Leandro Ibarra
### Toma de lectura medidores de agua
> Es una aplicacion que se utiliza para tomar la lectura de consumo de agua mes a mes de los usuarios de la Cooperativa de Agua de Roldán. En dicha aplicacion, se importara el listado de usuarios provenientes del sistema global de la cooperativa, con sus datos necesarios y su ultima medicion ordenados por ruta, la cual corresponde a las calles y sus alturas. El lector ingresara los datos de la medicion seleccionando previamente la rua que trabajara. Una vez terminado el proceso, la aplicacion debe ser capaz de exportar los datos recopilados a una pc en un formato a definir para poder ser importados al sistema global.

Autores: Jeremias Osuna, Gonzalo Lanati, Alejandro Santangelo
### La Optica App
> Consultar a la base de datos listado de armazones en stock y sus precios, las fichas de los clientes y el estado de los sobres que se envian a los laboratorios.

Autor: Romanazzi Joaquin, Simioni Nicolas
### Que día de la Semana
> "La Aplicación consiste, en mostrar al usuario una Fecha aleatoria, y pedirle la selección un día de la Semana (Domingo, Lunes, Martes...). 
> Los puntos obtenidos, dependen de la cercanía de la Selección con el número real, y de la Dificultad seleccionada. Y, si la diferencia es la máxima posible, el usuario pierde una de sus vidas, de un total de cinco.
> 
> Las diferentes dificultades están dadas por el Rango de fechas que puede llegar a tocar. Desde más/menos un mes en el nivel principiante, hasta más/menos 100 años, para el nivel Experto.
> 
> Con respecto al uso compartido de la Aplicación, la misma contara con manejo de Perfiles, pudiendo seleccionar cada uno, distintas preferencias."

Autor: Matías Pili
### Ziper Movil
> "Aplicación móvil para médicos que atienden pacientes a domicilios.
> Los datos de las atenciones a realizar se sincronizan contra un servidor web.
> Alcance:
> 1. Listado de domicilios a realizar
> 2. Información relativa al paciente a visitar (Licencias anteriores y datos personales)
> 3. Formulario de la atención (patología detectada, tipo de alta de la licencia, fecha hasta, observaciones, etc...)
> 4. Sincronización (envía domicilios realizados y recibe nuevos domicilios y actualiza las tablas auxiliares)"

Autor: Javier Bonfanti
### Fast Order Pizza
> "Esta aplicacion consiste en realizar pedidos de pizzas a un local determinado.
> Su funcionalidad principal va a ser la de poder realizar uno o varios pedidos, a traves de una UI, donde tendra un formulario de opciones para seleccionar, junto con un cuadro de detalles adicionales. Una vez llenado el formulario, podra realizar el pedido con un boton, y luego se le mostrará en otra UI los datos ingresados  para verificar que el pedido sea correcto, junto con el tiempo minimo de espera del pedido, y podra realizar  el ""commit"" del mismo con un boton que registre el pedido en la base de datos de la pizzeria.
> Dentro de la UI principal para realizar el pedido, va a tener una lista desplegable con las pizzas disponibles del local, las cuales seran traidas de una base de datos propia de la pizzeria.
> Tambien contará con otra UI donde se pueden realizar reclamos, donde se podra ingresar el nombre de la persona que haya realizado el pedido anteriormente,validando si el tiempo minimo de espera ha transcurrido para poder realizar el reclamo (obteniendo el reclamo anterior desde la base de datos), y se podra ingresar los comentarios extras sobre el reclamo. En caso de no haber pasado el tiempo minimo de espera, se lo rediccionara a otra UI donde tenga los datos del pedido, con la hora que fue realizado."

Autor: Franco Esmores
### Easy Gourmet
> "Desarrollar una aplicación nativa para Android que busque recetas a partir de los ingredientes que el usuario  tiene para cocinar.
> Para ello, el usuario deberá ingresar en la pantalla principal los ingredientes que posee y pulsar un botón para comenzar una búsqueda. Luego el sistema devolverá una lista de recetas que contengan dichos ingredientes en las cuales puede hacer click y pasar al modo ‘vista’ de la receta. En dicho modo se podrá ver de forma detallada la lista de los ingredientes y la preparación paso a paso. 
> La recetas estarán ya alojadas en una base de datos SQLite integrada a la aplicación. "

Autor: Bruno Sabetta, Martin Lopez
### Control de cigarrillos
> "La aplicación consiste en un contador de los cigarrillos que fuma una persona, lo que permite llevar un control de dicho consumo.
> Al ingresar a la aplicación se puede pulsar sobre un botón, indicando que ha fumado un cigarrillo. En un base de datos se almacena el día y la hora del cigarrillo fumado.
> El usuario podrá solicitar informes del consumo diario, semanal, mensual y anual.
> Esta aplicación tal vez sirva de motivación para dejar de fumar o al menos disminuir el consumo de cigarrillos."

Autor: Luciano Fortunato
### CineMovil - Cartelera de cine
> 

Autor: Juan Manuel García
### GeadConsorcio
> "Alcance: 
> El sistema permitirá consultar el listado de proveedores de o los consorcios que el usuario tenga permitido consultar. Además permitirá llamar por teléfono haciendo click sobre el proveedor.
> 
> Funcionalidad:
> El app se identificará en el sistema GEAD a través de un WebService enviando Id de Android y Teléfono, recibirá un Token para identificarse para las consultas de datos.
> 
> Si tiene conexión el sistema se actualizará al inicio de la app. Consultará los consorcios y los proveedores de cada consorcio. Recibirá solo la información que GEAD considere que puede ver.
> 
> Si no tiene conexión, pero alguna vez la tuvo y se descargaron datos, el usuario podrá presionar el botón Proveedor y consultar la lista de proveedores y teléfono de los mismos.
> "

Autor: Fernando Cesar Chiola, Alejandro Cordo
### Budget Tracker
> Budget Tracker es una idea para una aplicación que almacene de una forma segura, fácil de usar y elegante para el usuario, los gastos que realiza día a día, pudiendo registrar la forma de pago, descripción y monto sin necesidad de ingresar información sensible. La idea es facilitar el control de gastos que se realizan en efectivo, o en tarjeta, ya sea débito o crédito, en una cuota o en muchas cuotas. El usuario podrá ver los gastos realizados hasta el momento, y fácilmente controlar el resumen de las tarjetas que se utilizaron para pagar. Otra característica, será la de ingresar el presupuesto mensual al comienzo del mes, y poder alertar al usuario en caso de que la proyección de gastos sea negativa o riesgosa. Se podrá comparar fácilmente los precios de los bienes comprados a través del tiempo y medir la inflación. Se podrán exportar el detalle de los gastos para poder integrarlo con otras herramientas.

Autor: Alejandro Zucca
### Digalo con emoticones
> "El software está orientado al entretenimiento para un jugador o para un enfrentamiento entre 2 personas. La aplicación consiste en la presentación al jugador de una serie de imágenes pequeñas denominadas “emoticones”, las cuales combinadas representan una oración. El jugador que primero acierte la frase gana la partida.
> Soportará:
> * Cuentas de usuario, con estadísticas;
> * Servicio en segundo plano que notifique cuando alguien desafía al jugador;
> * Posibilidad de aportar nuevas oraciones, con sus correspondientes secuencia de “emoticones”, por parte de los usuarios;
> * Adecuación de la GUI de acuerdo a la orientación del dispositivo.
> "

Autor: Perren Esteban
