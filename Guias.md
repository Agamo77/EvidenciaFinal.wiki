

Crear un JAR ejecutable con el programa Dr.Manager:

1) Desde el repositorio https://github.com/Agamo77/EvidenciaFinal accede al branch "master" y descarga todos los archivos.java a tu computadora en un directorio nuevo. Deberan de ser 6: Citas.java, Doctores.java, Main.java, Pacientes.java, SistemaDeGestion.java y Usuario.java.

2) Abre una ventana CMD en el directorio donde residen los archivos .java del proyecto y ejecuta el siguiente comando:

javac -d bin *.java

Esto creara una carpeta bin en el directorio y agregara archivos .class. No cierres la ventana de CMD.

3) Al haber compilado el codigo, para crear el archivo JAR, en la misma ventana de CMD en la que compilaste el codigo, ejecuta el siguiente comando:

jar cvfe drmanager.jar Main -C bin .

Este comando creara el archivo JAR especificando que el archivo se llamara "drmanager.jar", que la clase principal se llama Main y que debe utilizar los archivos .class localizados en la carpeta bin del directorio.

4) Para ejecutar el programa, desde la misma ventana de CMD ejecuta el siguiente comando:

java -jar drmanager.jar

5) Una vez ejecutado, el programa solicitara un usuario y contrasena. Al ser el primer arranque del programa puedes utilizar las credenciales de administrador: 

USUARIO: administrador
CONTRASENA: administrador