A continuación se visualiza un diagrama de los modelos de Seguridad que aplicamos:

## AES Security:

![Diagrama AES](https://github.com/garza3390/Proyecto4SOA/assets/37641342/641b7c71-6049-413a-8a29-73b3ade04560)

### Explicación del Diagrama:

**Frontend:**

* Pedir Recomendaciones del Menú: En las recomendaciones del menú los usuarios solicitan recomendaciones del menú. Esta funcionalidad no requiere cifrado, ya que los datos no son sensibles.
* Hacer Reservaciones: En cuanto a reservaciones, los usuarios pueden hacer y editar reservaciones, enviando datos sensibles como nombres, fechas y horas, que necesitan ser cifrados.
* Administrar Reservaciones: En el caso de administrar reservaciones, los administradores gestionan las reservaciones, lo que también implica el manejo de datos sensibles que deben ser descifrados.
* Login: Para el login, los datos, como las credenciales, son información sumamente sensibles para los usuarios y administradores, por lo tanto deben ser cifrados también.

**Backend:**

* Cifrado AES: El backend es el encargado de cifrar los datos sensibles de las reservaciones utilizando claves de cifrado antes de almacenar estos datos en la base de datos.
* Descifrado AES: Asimismo, el backend es también el encargado de descifrar los datos sensibles cuando es necesario acceder a ellos para operaciones de administración o visualización.

**Base de Datos:**

* Datos Cifrados: La base de datos almacena los datos de reservaciones y de login cifrados, asegurando que, en caso de una brecha de seguridad, los datos sensibles permanezcan protegidos.

**Gestión de Claves:**

* Las claves para el cifrado y descifrado de los datos se generan y almacenan de forma segura en el backend. Estas claves no se exponen al frontend ni se almacenan en la base de datos.

## JWT (JSON Web Token):

![Diagrama JWT](https://github.com/garza3390/Proyecto4SOA/assets/37641342/15949ee9-330d-49af-b1ab-47bc8400dc70)

### Explicación del Diagrama:

**Frontend:**

* Inicio de Sesión: Para el inicio de sesión los usuarios proporcionan sus credenciales (nombre de usuario y contraseña) al frontend, que luego los envía al backend.
* Token JWT: Una vez que el backend valida las credenciales, genera un JWT y lo envía de vuelta al frontend. Este token se almacena en el cliente (por ejemplo, en el almacenamiento local o en cookies).
* Solicitudes con JWT: Cada vez que el usuario realiza una solicitud para funcionalidades protegidas (hacer reservaciones, administrar reservaciones, pedir recomendaciones), el frontend incluye el JWT en los encabezados de la solicitud HTTP.

**Backend:**

* Validación de Credenciales: Al recibir las credenciales del usuario, el backend las valida contra la base de datos.
* Generación de JWT: Si las credenciales son correctas, el backend genera un JWT firmado con una clave secreta o un par de claves (privada y pública) y lo envía al frontend.
* Validación de JWT: Cada vez que recibe una solicitud con un JWT, el backend valida el token verificando su firma y su validez (expiración, integridad).
* Autorización: Basado en la información contenida en el JWT (como roles de usuario), el backend autoriza o deniega el acceso a la funcionalidad solicitada.

De esta forma, los datos dentro del JWT (como los roles de usuario) se utilizan para controlar el acceso a diferentes partes del sistema, asegurando que solo los usuarios autorizados puedan realizar ciertas acciones.