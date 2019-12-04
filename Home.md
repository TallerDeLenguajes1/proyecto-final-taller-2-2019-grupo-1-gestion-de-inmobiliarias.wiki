# Sistema Informático de Gestión de Inmuebles
***


### Autores: Orso, Augusto
###          Penalba Arnau, Juan Carlos
###          Sanagua, María Tatiana


***

### Introducción

Se desea crear una aplicación que permita gestionar inmuebles que se encuentran a la venta o alquiler, ya sea a través de alguna inmobiliaria o dueño  particular del mismo. El sistema debe poder publicar los detalles y precio de distintos tipos de propiedades, y para aquellos clientes interesados en alquilar/comprar algún inmueble se le debe proveer la información de contacto asociada a dicho inmueble.

El sistema de gestión administra propiedades de distinto tipo y de cada una se guardan distintos datos. Los tipos de propiedades son: terrenos, propiedades en construcción y propiedades habitables. De todas se debe indicar la superficie, la dirección, el estado (en alquiler, en venta o no disponible) y el precio, de las propiedades se debe indicar cantidad de habitaciones, baños, cocheras, suites que tiene o tendrá. De las propiedades en construcción se debe indicar en qué etapa de la construcción está y la fecha en que estará habitable. Además se almacena los datos de contacto (mail, teléfono, dirección). Si el contacto es una inmobiliaria se almacena además su sitio web. De los dueños particulares se almacena los horarios en los que se pueden realizar consultas sobre la propiedad. Dada una propiedad se debe poder listar toda la información asociada a ella. El precio de una propiedad varía si el contacto de la propiedad es una inmobiliaria. En ese caso se debe calcular el precio como el precio de venta más el porcentaje que cobra la misma. El sistema almacena también la información de los posibles clientes (nombre, mail, teléfono).
Desarrollo del sistema

***

### La aplicación cuenta con las siguientes ventanas:

_Principal Logueo:_ donde un usuario podrá ingresar a su cuenta (si ya posee una) a través de su dirección de email y contraseña, de coincidir los datos con la base de datos se dará un mensaje de bienvenida y pasará a otra ventana. O podrá registrarse como un nuevo usuario mediante el botón “Registrarse”.

_Registro:_ si un usuario desea registrarse por primera vez al hacer click en el botón registrarse se abrirá una ventana de registro donde podrá elegir si se trata de un “Cliente” o de un “Propietario”.

_Registro Cliente:_ si el usuario se registra como cliente se abrirá otra ventana donde pedirá los datos de dicho usuario email, contraseña, nombre, apellido, dirección y teléfono. Al elegir registrarse los datos se guardarán automáticamente en la base de datos correspondiente.

_Registro Propietario:_ si el usuario debe registrarse como propietario de inmuebles se abre una ventana donde podrá elegir si es una Inmobiliaria o un Dueño particular.

_Registro Dueño:_ un propietario al registrarse como dueño de un inmueble deberá completar los datos en la ventana de registro, email, contraseña, nombre y apellido, dirección, teléfono y horario en que se lo podrá contactar. Al hacer click en registrarme los datos se guardarán en la base de datos dueño.

_Registro Inmobiliaria:_ un propietario al registrarse como inmobiliaria deberá completar los datos en la ventana de registro, email, contraseña, nombre, dirección, teléfono y sitio web de la inmobiliaria. Al hacer click en registrarme los datos se guardarán en la base de datos inmobiliaria.

_Principal Contacto:_ una vez que accede el usuario como propietario (ya sea inmobiliaria o dueño) se abre una ventana que contiene una lista de los inmuebles que tiene ese propietario con todas sus características. El propietario podrá ser capaz de modificar sus datos a través del botón “Modificar mis datos”, podrá agregar un nuevo inmueble a su lista, modificar las características de algún inmueble de su lista, eliminar un inmueble de su lista y mostrar los detalles de un inmueble, podrá también exportar a un archivo de Excel su lista de inmuebles y salir de la ventana actual.

_Modificar Duenio:_ al elegir la opción de modificar los datos del propietario (dependiendo si se trata de Dueño o inmobiliaria) se abre una ventana donde se cargan los datos existentes del mismo y se pueden modificar los campos que se necesiten. Una vez modificados se guardan los nuevos cambios en la base de datos correspondiente.

_Modificar inmobiliaria:_ al elegir la opción de modificar los datos del propietario (dependiendo si se trata de Dueño o inmobiliaria) se abre una ventana donde se cargan los datos existentes del mismo y se pueden modificar los campos que se necesiten. Una vez modificados se guardan los nuevos cambios en la base de datos correspondiente.

_Elegir tipo Inmueble:_ si se selecciona la opción de agregar un nuevo inmueble se abre una ventana para decidir si el inmueble será un Terreno o una Propiedad.

_Crear Terreno:_ al elegir la opción de Terreno se abre la ventana crear terreno donde se pedirán los datos del mismo nombre, dirección, superficie, precio, estado (se puede elegir entre “En venta” o “No disponible”). Una vez cargados los datos del terreno se guardarán en la base de datos correspondiente. Si en la ventana principal contacto se selecciona un inmueble que es de tipo Terreno de la lista y se hace click en la opción de “Modificar” se abre la misma ventana crear terreno que muestra los datos existentes del mismo para poder modificarlos de ser necesario.

_Crear Propiedad:_ al elegir la opción de Propiedad se abre la ventana crear propiedad donde se pedirán los datos de la misma nombre, dirección, superficie, precio, cantidad de baños, cantidad de habitaciones, cantidad de cocheras, cantidad de suites, condición (donde se puede elegir entre “En construcción” o “Habitable”), fecha en que estará habitable y estado (se puede elegir entre “En venta”, “Alquiler” o “No disponible”). Una vez cargados los datos de la propiedad se guardarán en la base de datos correspondiente. Si en la ventana principal contacto se selecciona un inmueble de la lista que es de tipo propiedad y se hace click en la opción de “Modificar” se abre la misma ventana crear propiedad que muestra los datos existentes de la misma para poder modificarlos de ser necesario.

_Principal Cliente:_ el cliente puede ser capaz de Modificar sus datos, mostrar los datos de un inmueble en particular, elegir que filtros desea para un inmueble (los inmuebles que aparecerán en la lista de inmuebles serán aquellos a los que se les aplicó algún filtro específico como por ejemplo buscar inmuebles por rango de precios, por tipo o por superficie). Podrá también agregar inmuebles a una lista de interés o quitarlos de dicha lista. Podrá exportar a un archivo Excel tanto la lista de inmuebles con filtro como la lista de su interés.

_Modificar Cliente:_ al elegir la opción de modificar mis datos se abre una ventana donde se cargan los datos existentes del cliente y se pueden modificar los campos que se necesiten. Una vez modificados se guardan los nuevos cambios en la base de datos correspondiente.

_Mostrar Inmueble:_ si se selecciona en la ventana principal cliente de la lista de inmuebles un inmueble y se hace click en el botón mostrar detalles se abrirá una nueva ventana donde se mostrará el inmueble seleccionado con todas sus características.

***

### Funcionalidades


•Control de campos llenos: en todas las ventanas que requieran completar campos se hace un control para que todos los campos estén llenos con el tipo de dato correcto, en caso contrario se muestra un mensaje de alerta que dice “Faltan campos”.

•Limpieza de campos: en las ventanas de registro de clientes, de propietarios, creación de terrenos, creación de propiedades donde pide rellenar con datos, una vez realizado el registro mediante el botón registrar/crear, ésos datos se borran de los casilleros para evitar redundancia en los registros y facilitar crear,con los campos vacios, un nuevo usuario, terreno, etc.

•Botón Cancelar: todas las ventanas cuentan con un botón para cancelar la operación y cerrar la ventana actual.

•Try catch: los métodos que trabajan con base de datos cuentan con la función de Excepción try catch, si pueden conectar con la base de datos realizan una acción específica (ingresar datos, modificar datos, seleccionar datos de la base de datos, etc), en caso contrario muestran un mensaje de que hubo un error. 

•Manejo de base de datos: métodos para conectar y desconectar con la base de datos, métodos para ingresar datos, modificar datos, borrar datos, etc. Creamos un proyecto Acceso a datos cuyas clases son las encargadas de hacer las consultas a la base de datos dependiendo del tipo de objeto. Usamos el motor de base de datos MySql ya que es una herramienta gratuita y open source que nos brinda la empresa Oracle.

•Exportar hacia archivo Excel: los usuarios podrán exportar a un archivo Excel la información de los inmuebles de su lista. Mediante un cuadro de diálogo podrá elegir la ruta y el nombre del archivo. Esto e hizo usando la librería SaveFileDialog que se encuentra en el espacio de nombre Forms que viene incorporado con el Framework usado. Decidimos exportar desde un data grid ya que este tiene un formato parecido al de Excel que nos facilitó realizar una copia de los datos y guardarlos en un archivo .xls (extensión de Excel).

•Aplicación de Nlog: se utiliza la librería Nlog para registrar eventos de la aplicación e ir guardando información de la misma. Por ejemplo en la ventana de logueo se guarda con fecha y hora los usuarios que se loguearon satisfactoriamente y aquellos que pusieron mal un campo, esto lo utilizamos como mecanismo de defensa para saber si alguien intento ingresar probando contraseñas al azar. Otro uso de Nlog fue para registrar en un archivo de texto los errores capturados en los try catch.

•Acción de la tecla Enter: en la ventana de logueo, una vez ingresados los campos, apretando la tecla enter se acciona el evento click del botón ingresar.

•Foco: cuando se abre la ventana de logueo el foco se coloca en el primer casillero para empezar a escribir.

•Instalador: nos da la funcionalidad de crear un instalador para que sea portable la aplicación para sistemas operativos windows.