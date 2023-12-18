# `Nombre del proyecto: decide-single-velazquez`

A continuación se sintetizaran distintos aspectos relacionados con el desarrollo del proyecto 

# Indicadores del proyecto

La siguiente tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

- Horas: número de horas empleadas en el proyecto
- Commits: solo contar los commits hechos por miembros del equipo, no los commits previos
- LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
- Test: solo contar los test realizados por el equipo nuevos
- Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
- Incremento: incremento funcional del que se ha hecho cargo el miembro del proyecto

(debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces)

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| --- | --- | --- | --- | --- | --- | --- |
| Diález Suárez, Daniel | HH | XX | YY | ZZ | II | Descripción breve |
| Escalante Ramos, María | HH | XX | YY | ZZ | II | Descripción breve |
| García Galocha, Rafael David | HH | XX | YY | ZZ | II | Descripción breve |
| García Sánchez-Hermosilla, Alejandro | HH | XX | YY | ZZ | II | Descripción breve |
| León Madroñal, Juan Carlos | HH | XX | YY | ZZ | II | Descripción breve |
| TOTAL | tHH | tXX | tYY | tZZ | tII | Descripción breve |


### Integración con otros equipos

Debido a que se trata de un proyecto single, el equipo no se ha integrado con ningún otro equipo.


### Resumen ejecutivo (800 palabras aproximadamente)

El proyecto EGC ha marcado un hito significativo en la mejora y modernización del módulo de autenticación de nuestra plataforma, introduciendo una serie de funcionalidades clave para optimizar la experiencia del usuario y reforzar la seguridad de las cuentas. Estas innovaciones, implementadas por distintos colaboradores, han sido cuidadosamente diseñadas para abordar diversos aspectos, desde la simplificación del registro hasta la introducción de capas adicionales de seguridad. 

- Registro y Perfil: 

La experiencia de registro se ha transformado con la introducción de un formulario eficiente que simplifica el proceso para los usuarios. Este cambio no solo agiliza la incorporación de nuevos miembros, sino que también mejora la accesibilidad. Además, la capacidad de gestionar y editar perfiles proporciona a los usuarios un mayor control sobre su información personal. La opción de eliminación de cuentas añade flexibilidad y autonomía a los usuarios, permitiéndoles gestionar su participación de manera más activa. La inclusión de términos y condiciones durante el registro no solo cumple con normativas, sino que también establece un marco claro para la interacción en nuestra plataforma, promoviendo la transparencia y la confianza. 

- Autenticación y Notificaciones: 

La seguridad en el acceso ha experimentado una mejora sustancial con la implementación de la autenticación por certificado digital. Este método no solo fortalece la protección de las cuentas, sino que también se alinea con estándares de seguridad modernos. La notificación por correo electrónico al iniciar sesión representa un paso adicional en la mejora de la seguridad y la visibilidad. Los usuarios ahora reciben alertas inmediatas sobre cualquier actividad en sus cuentas, permitiéndoles tomar medidas rápidas en caso de acceso no autorizado. El registro detallado de la actividad de inicio de sesión proporciona a los administradores una herramienta valiosa para monitorear y analizar patrones de acceso, mejorando la capacidad de respuesta y la seguridad general del sistema. 

- Gestión de Contraseñas y Seguridad: 

La gestión de contraseñas ha evolucionado con la implementación de la recuperación de contraseña mediante correo electrónico. Esta funcionalidad proporciona a los usuarios una solución eficaz en caso de olvido, mejorando la experiencia general y reduciendo las barreras de acceso. La introducción del cambio de contraseña obligatorio cada 7 días refuerza la seguridad de las cuentas, mitigando el riesgo asociado con contraseñas comprometidas. Esta medida proactiva no solo se alinea con las mejores prácticas de seguridad, sino que también posiciona a nuestra plataforma como un entorno comprometido con la protección de la información del usuario. 

- Administración de Usuarios: 

La eficiencia en la administración de usuarios ha mejorado con la introducción del registro mediante correo electrónico. Esta opción simplifica y agiliza el proceso de creación de perfiles, facilitando la gestión operativa. Los administradores ahora cuentan con una herramienta eficaz para visualizar cambios en los perfiles de usuarios, mejorando la supervisión y gestión general de la plataforma. Esta funcionalidad no solo aumenta la capacidad de respuesta ante problemas de seguridad, sino que también optimiza la eficiencia operativa. 

- Seguridad de la Cuenta: 

La seguridad de las cuentas ha experimentado un impulso sustancial con la implementación de la autenticación de doble factor (2FA). Esta capa adicional de seguridad no solo fortalece la protección de las cuentas contra accesos no autorizados, sino que también se alinea con las prácticas modernas de autenticación. La capacidad de bloquear cuentas en respuesta a actividades sospechosas agrega una salvaguarda crucial contra posibles amenazas. Esta funcionalidad proactiva garantiza la seguridad continua de las cuentas y la integridad de la plataforma. 

En resumen, el proyecto EGC ha transformado significativamente el módulo de autenticación, posicionando nuestra plataforma en la vanguardia de la seguridad y la experiencia del usuario. Estas funcionalidades no solo cumplen con las expectativas actuales, sino que también sientan las bases para futuras innovaciones en la gestión de usuarios y la seguridad en línea. La colaboración de diferentes equipos ha dado como resultado un conjunto coherente de mejoras que, en conjunto, fortalecen la posición de nuestra plataforma como un entorno seguro y accesible para todos los usuarios. 

 
### Descripción del sistema (1.500 palabras aproximadamente)

Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

La transformación llevada a cabo en el proyecto EGC ha marcado un hito significativo en la evolución de nuestra plataforma, redefiniendo su arquitectura y funcionalidad con un enfoque destacado en la modernización y el reforzamiento de la seguridad. Desde una perspectiva funcional y arquitectónica, el sistema desarrollado ha sido diseñado de manera minuciosa para abordar desafíos específicos, mejorando sustancialmente tanto la experiencia del usuario como la integridad del sistema. 

 

Cabe destacar que este tipo de funcionalidades añadidas se llevan a cabo en este proyecto como una producción de línea base, esto es debido a que gracias a la base recibida de decide, nosotros hemos podido realizar cambios en una funcionalidad. 

 

El núcleo de esta metamorfosis reside en el Módulo de Autenticación, una pieza fundamental que gestiona todos los aspectos relacionados con el acceso y la seguridad de las cuentas de usuario. En un esfuerzo por elevar la seguridad a un nivel superior, se introdujo la Autenticación por Certificado Digital. Este método avanzado no solo agrega una capa adicional de protección, sino que también refleja el compromiso con estándares de seguridad modernos. 

 

Un componente clave que ha experimentado una revitalización significativa es la Gestión de Usuarios. Más allá de las funciones básicas de creación y eliminación de perfiles, se ha implementado una Recuperación de Contraseña por Correo Electrónico, ofreciendo a los usuarios una solución segura y eficiente en caso de olvido de la contraseña. La introducción de un Cambio de Contraseña Obligatorio Periódico cada 7 días añade una capa adicional de seguridad, mitigando riesgos asociados con contraseñas comprometidas y elevando los estándares de seguridad. 

 

En el ámbito del Registro y Perfil de Usuario, se ha buscado no solo optimizar la eficiencia sino también mejorar la experiencia del usuario. Un Formulario de Registro Mejorado ha sido implementado, simplificando el proceso de creación de cuentas y eliminando posibles obstáculos en la incorporación de nuevos usuarios. La capacidad de Eliminar Cuentas brinda a los usuarios un mayor control sobre su participación, contribuyendo a una experiencia más personalizada y autónoma. 

 

La Seguridad de la Cuenta ha sido un área de enfoque integral en este proyecto. La implementación de la Autenticación de Doble Factor (2FA) proporciona una capa adicional de protección durante el proceso de inicio de sesión, elevando significativamente la seguridad de las cuentas. La capacidad de Bloquear Cuentas en respuesta a actividades sospechosas no solo agrega una salvaguarda crucial contra accesos no autorizados, sino que también demuestra una capacidad proactiva para enfrentar posibles amenazas de seguridad. 

 

La interconexión entre los distintos subsistemas se ha diseñado cuidadosamente para asegurar la eficiencia operativa y la colaboración armoniosa. El Módulo de Autenticación actúa como un punto central, interactuando estrechamente con la Gestión de Usuarios, el Registro y Perfil de Usuario, y la Seguridad de la Cuenta. Esta integración coherente crea una experiencia de usuario unificada y fortalece la seguridad general del sistema. 

 

Los cambios implementados en el proyecto EGC han sido profundos y diversificados, abarcando tanto mejoras técnicas como una transformación palpable en la experiencia del usuario. La modernización de la autenticación, la gestión de cuentas y las notificaciones no solo cumplen con los estándares actuales, sino que también posicionan nuestra plataforma como líder en adaptabilidad y seguridad. 

 

Esta evolución del sistema no solo se traduce en mejoras técnicas, sino que también tiene un impacto tangible en la experiencia del usuario. La modernización de la autenticación, la gestión de cuentas y las notificaciones contribuyen colectivamente a un entorno más seguro y amigable para nuestros usuarios. Esta evolución refleja nuestro compromiso constante con la seguridad y la adaptabilidad en un panorama digital en constante evolución. 

La integración con los otros subsistemas se ha llevado a cabo mediante el uso de un Dashboard general donde se pueden visualizar las votaciones en las que estas en el censo y a raíz de eso puedes seleccionar tu opción preferida para realizar el voto. Esto implica que la función base para votar se sigue manteniendo y solo se ha añadido una forma nueva de votar para las personas que quieran usar las alternativas proporcionadas en el módulo de autenticación. 

Las funcionalidades desarrolladas en este proyecto por cada persona han sido: 

 
Daniel Diañez Suarez: 

-> Consultar y editar perfil. 

-> Eliminar usuario. 

-> Términos y condiciones. 

Juan Carlos León Madroñal: 

-> Autenticación por certificado digital 

-> Notificación email al iniciar sesión 

-> Registro actividad inicio sesión 

Rafa David García Galocha: 

-> Recuperar la contraseña olvidada mediante correo electrónico 

-> Cambio de contraseña obligatorio periódico  

María Escalante Ramos: 

-> Registro de usuarios con email 

-> Vista de cambios en los perfiles de usuarios para admin 

Alejandro García Sánchez Hermosilla: 

-> Autenticación doble factor (QR o Enlace) 

-> Bloqueo de cuenta a los varios intentos de inicio de sesión erróneos 

-> Formulario de registro. 
 

En conclusión, el proyecto EGC ha llevado a cabo una transformación profunda, fortaleciendo la posición de nuestra plataforma como un entorno seguro y eficiente. La colaboración interdisciplinaria ha resultado en cambios que no solo cumplen con las expectativas actuales, sino que también sientan las bases para futuras innovaciones en la gestión de usuarios y la seguridad en línea. La evolución continua de nuestro sistema es un testimonio de nuestro compromiso con la excelencia y la seguridad en el servicio que ofrecemos a nuestros usuarios. La implementación de estas mejoras no solo garantiza la seguridad de los datos de nuestros usuarios, sino que también establece un estándar para la industria en cuanto a funcionalidad y experiencia del usuario. 


### Entorno de desarrollo (800 palabras aproximadamente)

Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí.

### Ejercicio de propuesta de cambio

Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

### Conclusiones y trabajo futuro

Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega

