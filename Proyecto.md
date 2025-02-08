![diagrama de clases](https://github.com/user-attachments/assets/bbc31a69-37b7-4243-9357-e79f128c2b7e)
![DIAGRAMA DE FLUJO](https://github.com/user-attachments/assets/786afab1-21a6-4eab-a4fb-89c7b3d6d9c2)

Para este proyecto implementamos 6 clases:

Doctores: Es la clase que nos permite gestionar nuestros doctores. Incluye los atributos Id, nombre y especialidad.
Pacientes: Es la clase que gestiona nuestros pacientes. Incluye los atributos Id y nombre
Citas: Gestiona las citas que registraremos en el programa. Incluye los atributos id, fecha, motivo de consulta, nombre del doctor y nombre de paciente.
Usuario: Gestiona los usuarios que tendran acceso a la aplicacion. Cuenta con los atributos nombre de usuario y contrasena.

SistemaDeGestion: Esta clase es el nucleo logico del programa. Aqui tenemos los atributos de lista de los nombres de los doctores, pacientes, citas y usuarios. Ademas de esto tambien tenemos atributos que nos ayudan a generar los archivos .csv y la creacion de la carpeta db donde se crearan los archivos.
Esta clase cuenta con los siguientes metodos:

* verificarYCrearArchivos: Este metodo valida si la carpeta "db" existe. Si no la crea.
* crearArchivoSiNoExiste: Crea el archivo .csv necesario si no lo encuentra
* cargarUsuarios: carga los usuarios desde el archivo CSV
* guardarUsuario: Guarda el usuario en el archivo CSV
* verificarUsuario: Valida que las credenciales que se ingresan existen en el archivo usuarios.csv. Ademas, valida que si se entra a la aplicacion con el usuario "administrador" se le de acceso.
* agregarUsuario: Agrega usuarios nuevos a la lista
* agregarDoctor: Agrega doctores nuevos a la lista
* generarIdUnicoDoctores: Genera un ID unico al crear un nuevo doctor
* guardarDoctores: Guarda la informacion del doctor en el CSV
* cargarDoctores: Carga la informacion de los doctores del CSV
* agregarPaciente: Agrega un nuevo paciente a la lista
* guardarPacientes: Guarda la informacion del paciente en el CSV
* cargarPacientes: Carga la informacion de los pacientes del CSV
* agregarCita: Agrega una cita a la lista de citas
* generarIdUnicoCitas: Genera un ID unico para la cita que se este creando
* buscarIdPorNombreDoctor: Busca el ID de un doctor con su nombre
* buscarIdPorNombrePaciente: Busca el ID de un paciente con su nombre
* guardarCitas: Guarda la cita en el CSV
* cargarCitas: Carga las citas desde el CSV
* mostrarCitas: Muestra las citas en el CSV
* mostrarDoctores: Muestra los doctores en el CSV
*mostrarPacientes: Muestra los pacientes en el csv
