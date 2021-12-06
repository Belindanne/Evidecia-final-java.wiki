**ACERCA DEL PROYECTO**

***
Este proyecto fue diseñado como una solución a el caso planteado en la evidencia final de curso cuyo desarrollo inicio de manera conceptual desde los primeros avances, la codificación del proyecto implicó realizar cambios a las estructuras conceptuales que fueron desarrolladas en los avances para poder establecer una relación correcta entre concepto y código. 

_El proyecto cumple con la función de dar de alta a Pacientes, Médicos y crear Citas  basándose en un entorno que asimila un consultorio._

* Para la codificación de este proyecto se emplearon herramientas de creación de listas y arreglos, creación y lectura de archivos, manejo de excepciones, scanner e inputs de información que sea ingresada por el usuario. Las clases establecidas mantenían una relación con las variables creadas dentro de sí mismas para poder ser ejecutadas desde la rama principal del proyecto.
* La información que sea almacenada en la lista de cada proceso mantendrá un formato Jason dentro de su impresión en un documento de texto.

**DIAGRAMAS DEL PROYECTO**

***
![DIAGRAMA FLUJO](![diagrama de flujo evidencia](https://user-images.githubusercontent.com/91292743/144768901-cc3d9733-7270-49b4-9d31-855f8cdd02e9.png))*
![DIAGRAMA CLASES](![EVIDENCIA (1)](https://user-images.githubusercontent.com/91292743/144776902-b0d692bd-6cce-4d3f-9d0d-9f2f5b03d176.png))
**INTERPRETACIÓN DE CLASES**

***
**Clase MAIN: Clase principal del programa en donde se establecen los métodos necesarios para crear pacientes, medicos y citas implementando las variables designadas en sus respectivas clases.**

VARIABLES DE LA CLASE: 
* Arreglos: List<Usuario>usuarios, List<Paciente>pacientes,List<Medico>medicos,List<Cita>citas.

MÉTODOS DE LA CLASE:
* usuarios_Cargados(): listado y arreglo de datos de usuarios almacenados para validar el inicio a sesión.
* validar_datos(): confirmar si los datos ingresados por el usuario son correctos.
* menu():después de confirmar que el usuario ingresado sea el correcto se redirigirá al menú principal que mostrará las opciones de selección de actividad a realizar.
* crear_Paciente(): ingreso de datos en un listado de arreglos para creación de paciente.
* guardar_Paciente(): almacenamiento de datos y transformación de los mismos en formato JASON para ser guardados en documento de texto.
* cargar_Paciente(): asignación de formatos JASON, carga de datos.
* crear_Medico(): ingreso de datos en un listado de arreglos para creación de un medico.
* guardar_Medico(): almacenamiento de datos y transformación de los mismos en formato JASON para ser guardados en documento de texto.
* cargar_Medico(): asignación de formatos JASON, carga de datos.
* crear_Cita(): ingreso de datos en un listado de arreglos para creación de una cita.
* guardar_Cita(): almacenamiento de datos y transformación de los mismos en formato JASON para ser guardados en documento de texto.
* cargar_Cita(): asignación de formatos JASON, carga de datos.
***

**Clase PACIENTE: SubClase del programa en donde se definen las variables referentes a la dada de alta de pacientes.**

VARIABLES DE LA CLASE: 
* nombre_paciente, id_paciente, area, id_medico, id_cita.

MÉTODOS DE LA CLASE:
* Paciente(): constructor de las variables definidas en la clase.
* toString(): asignación de cadena String para su impresión dentro de arreglos que involucren las variables de la clase.
* getNombre_Paciente(): toma de datos asignados dentro de la variable nombre_paciente.
* setNombre_Paciente(): asignación de datos a variable nombre_paciente.
* getArea(): toma de datos asignados dentro de la variable area.
* setArea(): asignación de datos a variable area.
* getId_Cita(): toma de datos asignados dentro de la variable id_cita.
* setId_Cita(): asignación de datos a variable id_cita.
* getId_Medico(): toma de datos asignados dentro de la variable id_medico.
* setId_Medico(): asignación de datos a variable id_medico.
* getId_Paciente(): toma de datos asignados dentro de la variable id_paciente.
* setId_Paciente(): asignación de datos a variable id_paciente.
***


**Clase MEDICO: SubClase del programa en donde se definen las variables referentes a la dada de alta de médicos.**

VARIABLES DE LA CLASE: 
* nombre_medico, id_medico, especialidad.

MÉTODOS DE LA CLASE:
* Medico(): constructor de las variables definidas en la clase.
* toString(): asignación de cadena String para su impresión dentro de arreglos que involucren las variables de la clase.
* getNombre_Medico(): toma de datos asignados dentro de la variable nombre_medico.
* setNombre_Medico(): asignación de datos a variable nombre_medico.
* getId_Medico(): toma de datos asignados dentro de la variable id_medico.
* setId_Medico(): asignación de datos a variable id_medico.
* getEspecialidad(): toma de datos asignados dentro de la variable especialidad.
* setEspecialidad(): asignación de datos a variable especialidad.
***

**Clase CITA: SubClase del programa en donde se definen las variables referentes a la dada de alta de citas.**

VARIABLES DE LA CLASE: 
* id_cita, motivo_cita, fecha_cita, id_medico, id_paciente.

MÉTODOS DE LA CLASE:
* Cita(): constructor de las variables definidas en la clase.
* toString(): asignación de cadena String para su impresión dentro de arreglos que involucren las variables de la clase.
* getId_Cita(): toma de datos asignados dentro de la variable id_cita.
* setId_Cita(): asignación de datos a variable id_cita.
* getMotivo_cita(): toma de datos asignados dentro de la variable motivo_cita.
* setMotivo_cita(): asignación de datos a variable motivo_cita.
* getFecha_cita(): toma de datos asignados dentro de la variable fecha_cita.
* setFecha_cita(): asignación de datos a variable fecha_cita.
* getId_Medico(): toma de datos asignados dentro de la variable id_medico.
* setId_Medico(): asignación de datos a variable id_medico.
* getId_Paciente(): toma de datos asignados dentro de la variable id_paciente.
* setId_Paciente(): asignación de datos a variable id_paciente.
***


**Clase USUARIO: SubClase del programa en donde se definen las variables referentes a la comprobación de usuarios para el inicio de sesión.**
VARIABLES DE LA CLASE: 
* nombre_usuario, id_usuario, password.

MÉTODOS DE LA CLASE:
* Usuario(): constructor de las variables definidas en la clase.

* getNombre_usuario(): toma de datos asignados dentro de la variable nombre_usuario.
* setNombre_usuario(): asignación de datos a variable nombre_usuario.
* getId_usuario(): toma de datos asignados dentro de la variable id_usuario.
* setId_usuario(): asignación de datos a variable id_usuario.
* getPassword(): toma de datos asignados dentro de la variable password.
* setPassword(): asignación de datos a variable password.

