Cómo compilar y generar el FAT JAR ejecutable:
Abra una terminal de comandos (CMD) y diríjase a la raíz del proyecto.

Ejecute el comando de compilación de Maven: mvn clean package.

Una vez terminado, ingrese a la carpeta /target generada en el directorio.

El archivo portable estará listo bajo el nombre SistemadeCitasMedicas-1.0-SNAPSHOT.jar. Puede ejecutarse en cualquier computadora con el comando: java -jar NombreDelArchivo.jar.