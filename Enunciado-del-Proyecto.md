## Mika Za: Renta de vivienda por días - Gestión de clientes
-------------
### Introducción
MiKa Za es una empresa que busca incursionar en el mercado del alquiler de inmuebles por días. La empresa quiere ofrecer una plataforma online que facilite a los usuarios la búsqueda, reserva y pago de alquileres de inmuebles de forma segura, eficiente y con una experiencia de usuario excepcional. 

### Objetivo
El objetivo de este proyecto es desarrollar una aplicación web que satisfaga las necesidades de los usuarios que buscan alquilar un inmueble. La aplicación debe ser fácil de usar, intuitiva y segura, y debe ofrecer una amplia gama de funcionalidades para que la experiencia de alquiler sea lo más satisfactoria posible para ambas partes.

### Descripción de funcionalidades
La empresa requiere para su plataforma la funcionalidad de búsqueda de inmuebles con los filtros: Ciudad, zona, precio por persona (dependiendo el inmueble habrá un máximo de personas por habitación), si se desean huéspedes adicionales se cobrará un valor adicional, fecha de entrada y salida, número de personas (adultos y niños), tipo de alojamiento (apartamento, casa, habitación, etc.) y servicios adicionales (wifi, aire acondicionado, piscina, etc.), para que luego de hecha la búsqueda presente los resultados en donde por cada inmueble se aprecie información general como: las fotos del inmueble, una descripción corta, ubicación, precio por noche, valor total de la reserva, calificación del inmueble y del anfitrión. Una vez se seleccione el inmueble, el cliente será redirigido a la página principal del inmueble en donde se observará información más específica y amplia: todas las fotos del inmueble, descripción detallada del anfitrión con logros (si los tiene), descripción detallada del inmueble (demás servicios adicionales entre los cuales algunos podrán tener un costo extra) y un cuadro para confirmar la fecha de reserva. También debe tener un cuadro de comprobación de disponibilidad en donde posteriormente se realizará la reserva.

Al precio total de la reserva se le adicionará un 10% que corresponderá a los servicios prestados por la plataforma.

Para poder realizar la reserva el usuario debe estar registrado en la plataforma, en caso de no estarlo en la página de la reserva se deberá pedir el inicio de sesión (en donde se pedirá correo y contraseña) o en su defecto el registro del usuario (en donde se pedirán los datos: Nombres, apellidos, tipo de identificación, número de identificación, correo y teléfono), se enviará un correo de confirmación en el cual se encontrará un link de activación de cuenta, posterior a la activación el usuario ya podrá iniciar sesión normalmente.

Al usuario iniciar sesión deberá tener la opción de acceder a la pantalla de perfil donde encontrará opciones de edición de perfil, historial de reservas, calificación de la experiencia, lista de favoritos con los inmuebles que más le interesan al usuario.

Una vez el usuario esté autenticado y en la página del inmueble que desea alquilar podrá iniciar el proceso de reserva del inmueble en donde deberá confirmar la fecha de ingreso y salida, hora de llegada, huéspedes, método de pago (PSE), y finalizar el proceso de reserva haciendo el pago del cual será notificado mediante correo con los datos de reserva y de pago.

La empresa necesita que la cancelación de reservas se maneje de la siguiente manera: 

* Cuando se cancela la reserva antes de las 24h de la hora de la llegada de los huéspedes se devolverá el 100% del dinero.
- Cuando se cancela la reserva entre las 24h y las 12h antes de la hora de llegada de los huéspedes se devolverá el 80% del dinero.
+ Cuando se cancela la reserva entre las 12h y la hora de llegada de los huéspedes se devolverá el 60% del dinero.

Por la parte del funcionario quien manejará la aplicación administrativamente, requiere obtener un reporte de los inmuebles más pedidos por ciudad

