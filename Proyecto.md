Arquitectura del Software (Clases)
Usuario (Clase Abstracta): Define la estructura base de las personas en el sistema (id, nombre, correo, contrasena, rol). Implementa la interfaz Autenticable.

Doctor (Clase Hija): Especialización de Usuario. Añade el atributo único de especialidad.

Paciente (Clase Hija): Especialización de Usuario. Añade el atributo de historial clínico.

Cita (Clase Componente): Relaciona un objeto Doctor y un objeto Paciente, agregando atributos de fecha y hora.

GestorCitas (Clase Lógica): Implementa la interfaz Persistente. Contiene las colecciones de datos (ArrayList) y los métodos de lectura/escritura en archivos planos utilizando BufferedReader y PrintWriter.