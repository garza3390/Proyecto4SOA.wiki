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

**Gestión de Claves: **

* Las claves para el cifrado y descifrado de los datos se generan y almacenan de forma segura en el backend. Estas claves no se exponen al frontend ni se almacenan en la base de datos.