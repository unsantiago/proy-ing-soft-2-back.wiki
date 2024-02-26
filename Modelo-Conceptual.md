



<p align="center">
  <img src="https://github.com/unsantiago/proy-ing-soft-2/blob/main/wiki/Modelo_Conceptual.png" alt="Modelo Conceptual 1">
</p>

<p align="center">
  Modelo Conceptual 1 - Desarrollado por Santiago Prieto
</p>

| Concepto        | Descripción          | Observaciones  |
| :-----: |-------------| -----|
| `usuario` | Representa a los usuarios que utilizan la plataforma para buscar y reservar inmuebles. Tiene atributos como nombre, apellido, correo electrónico, contraseña, tipo de identificación, número de identificación etc. |  |
| `reporteusuario` | Esta entidad está relacionada con el usuario y almacena información como historial de reservas, lista de lugares favoritos, calificaciones de experiencias, etc. |  |
| `inmueble` | Representa los distintos inmuebles disponibles para alquilar. Contiene atributos como dirección, precio por noche, número de habitaciones, capacidad máxima de personas, etc. |  |
| `reserva` | Representa una reserva realizada por un usuario para un inmueble específico. Tiene atributos como fecha de entrada, fecha de salida, número de huéspedes, estado de la reserva (confirmada, cancelada, pendiente), etc. |  |
| `pago` | Representa la información relacionada con el pago de una reserva, como el método de pago utilizado, el monto total, estado del pago, etc. |  |
| `ciudad` | Representa las ciudades donde se encuentran los inmuebles disponibles. Contiene atributos como nombre de la ciudad, código postal, etc. |  |
| `servicioadicional` | Representa los servicios adicionales que pueden ofrecer los inmuebles, como wifi, aire acondicionado, piscina, etc. |  |
| `anfitrión` | Representa a la persona que ofrece el inmueble en alquiler. Tiene atributos como nombre, descripción, logros, etc. |  |
| `cancelación` | Representa las políticas de cancelación de reserva y de devolución de dinero. |  |
| `funcionario` | Representa a los usuarios con roles administrativos en el sistema, tiene atributos como nombre, apellido, cargo, nivel de acceso, etc. |  |
| `reporte` | Representa los reportes que se pueden generar para el funcionario administrativo, como el reporte de inmuebles más pedidos por ciudad. |  |
| `usuario - reporteusuario` | Un Usuario puede tener un reporte asociado donde puede observar su lista de reservas, inmuebles favoritos, etc. |  |
| `usuario - reserva` | Un Usuario puede realizar varias Reservas. |  |
| `reserva - inmueble` | Una Reserva está asociada a un Inmueble. |  |
| `inmueble - servicio_adicional` | Un Inmueble puede tener varios Servicios Adicionales. |  |
| `inmueble - anfitrión` | Un Inmueble está asociado a un Anfitrión. |  |
| `anfitrión - inmueble` | Un Anfitrión puede tener varios Inmuebles. |  |
| `reserva - pago` | Una Reserva está asociada a un Pago. |  |
| `pago - reserva` | Un Pago está asociado a una Reserva. |  |
| `reporte - funcionario` | Un Reporte es generado por un Funcionario. |  |
| `funcionario - reporte` | Un Funcionario puede generar varios Reportes. |  |
| `inmueble - ciudad` | Un Inmueble está asociado a una Ciudad. |  |



-------------------------------------

<p align="center">
  <img src="https://github.com/unsantiago/proy-ing-soft-2/blob/main/wiki/class-diagram.png" alt="Modelo Conceptual 2">
</p>

<p align="center">
Modelo Conceptual 2 - Desarrollado por Mónica Gallego
</p>

| Concepto        | Descripción          | Observaciones  |
| :-----: |-------------| -----|
| `usuario` | Muestra listado de usuarios que utilizan la aplicación para buscar y reservar inmuebles. Tiene atributos como nombre, apellido, Nacionalidad, tipo de identificación, UsuarioID (número de identificación) y Foto de Perfil. |  |
| `inmueble` | Representa los distintos inmuebles disponibles para alquilar. Contiene atributos como InmuebleID, Descripcion, PrecioNoche, MaxPersonas, Calificacion, Ubicacion, CiudadID |  |
| `reserva` | Representa una reserva realizada por un usuario para un inmueble específico. Tiene atributos como ReservaID, fecha de entrada, fecha de salida, hora de llegada, cantidad de huéspedes, estado de la reserva (confirmada, cancelada, pendiente) y el pago total |  |
| `ciudad` | Representa las ciudades donde se encuentran los inmuebles disponibles. Contiene atributos como nombre de la ciudad y el identificador de la ciudad  |  |
| `servicio` | Representa los servicios adicionales que pueden ofrecer los inmuebles, como wifi, aire acondicionado, piscina, etc. Contiene atributos como el identificador del servicio y el nombre del servicio |  |
| `cancelación` | Representa las políticas de los mootivos de cancelación y el monto a devolver al Usuario. Tiene atributos como PoliticaID, tiempo de cancelación y porcentaje de reembolso |  |