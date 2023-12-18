# `Nombre del proyecto: decide-single-velazquez`

- [Indicadores del proyecto](#indicadores-del-proyecto)
    + [Integración con otros equipos](#integraci-n-con-otros-equipos)
    + [Resumen ejecutivo (800 palabras aproximadamente)](#resumen-ejecutivo--800-palabras-aproximadamente-)
    + [Descripción del sistema (1.500 palabras aproximadamente)](#descripci-n-del-sistema--1500-palabras-aproximadamente-)
    + [Visión global del proceso de desarrollo (1.500 palabras aproximadamente)](#visi-n-global-del-proceso-de-desarrollo--1500-palabras-aproximadamente-)
    + [Entorno de desarrollo (800 palabras aproximadamente)](#entorno-de-desarrollo--800-palabras-aproximadamente-)
    + [Ejercicio de propuesta de cambio](#ejercicio-de-propuesta-de-cambio)
    + [Conclusiones y trabajo futuro](#conclusiones-y-trabajo-futuro)
      - [Trabajo Futuro](#trabajo-futuro)

A continuación se sintetizaran distintos aspectos relacionados con el desarrollo del proyecto 

# Indicadores del proyecto

La siguiente tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

- Horas: número de horas empleadas en el pro### ## # ## yecto
- Commits: solo contar los commits hechos por miembros del equipo, no los commits previos
- LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
- Test: solo contar los test realizados por el equipo nuevos
- Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
- Incremento: incremento funcional del que se ha hecho cargo el miembro del proyecto

(debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces)

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| --- | --- | --- | --- | --- | --- | --- |
| García Galocha, Rafael David | 61 | 39 | 437 | 6 | 6 | Ha añadido la funcionalidad de recuperar contraseña y cambio de contraseña periódico |
| García Sánchez-Hermosilla, Alejandro | 62 | 92 | 19661 | 7 | 13 | Ha añadido la funcionalidad de 2FA para el login y el bloqueo de cuenta |
| León Madroñal, Juan Carlos | 62 | 50 | 976 | 7 | 7 | Ha añadido la funcionalidad de login con certificado digital, aviso por email de inicio de sesión y registro de inicios de sesión |
| TOTAL | 185 | 181 | 21074| 20 | 26 | Funcionalidades de autenticación y seguridad |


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


### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

El proyecto EGC ha sido un viaje integral en el desarrollo de software, marcado por una metodología ágil, colaboración interdisciplinaria y la implementación de tecnologías avanzadas para lograr un ciclo de desarrollo eficiente y sostenible. Desde la concepción de la idea hasta la implementación en producción, cada fase del proceso ha sido gestionada con atención a las mejores prácticas y la adopción de herramientas modernas. 

La metodología ágil ha sido fundamental en la conducción del equipo a lo largo del ciclo de desarrollo. La flexibilidad y la capacidad de respuesta a los cambios han sido posibles gracias a la adopción de metodologías ágiles. La colaboración estrecha entre los equipos de desarrollo, operaciones y calidad ha sido clave. La comunicación constante y la retroalimentación han permitido ajustes ágiles, asegurando que el producto evolucione de acuerdo con las necesidades cambiantes del usuario y del sistema. 

En cuanto a las herramientas utilizadas, Git ha sido el pilar fundamental del control de versiones. Este sistema ha permitido el desarrollo concurrente y la gestión eficiente de ramas, lo que facilita la implementación de nuevas funcionalidades sin afectar el código principal. Render ha destacado como la plataforma de despliegue elegida, brindando una implementación continua y la gestión de entornos de producción y pruebas de manera sencilla y eficaz. 

La adopción de Docker ha simplificado significativamente la gestión de entornos y la implementación del sistema. La encapsulación de aplicaciones y dependencias en contenedores ha proporcionado portabilidad y coherencia en diferentes entornos, agilizando el proceso de desarrollo y despliegue. Además, Vagrant ha sido instrumental para la gestión de máquinas virtuales, asegurando entornos de desarrollo coherentes para todo el equipo mediante la creación y configuración automatizada de máquinas virtuales. 

En cuanto a la persistencia de datos, PostgreSQL ha sido la elección para la gestión eficiente de la información crítica. Su robustez y capacidades avanzadas han respaldado el almacenamiento y la recuperación de datos de manera segura y eficiente. En el ámbito del desarrollo web, Django 4.1 con Python 3.10 ha sido el marco de trabajo elegido, proporcionando una estructura sólida y herramientas integradas que aceleran el desarrollo y aseguran la coherencia del código. 

El proceso de prueba ha sido integral para garantizar la calidad del sistema. Selenium ha sido utilizado para pruebas de interfaz de usuario, asegurando la funcionalidad y la usabilidad del sistema. Locust, por otro lado, ha sido instrumental para evaluar el rendimiento y la escalabilidad del sistema bajo cargas simuladas, brindando información valiosa sobre el comportamiento del sistema en situaciones de carga. 

La seguridad del sistema ha sido reforzada mediante el uso de herramientas externas para la implementación de la autenticación de doble factor (2FA). Esta capa adicional de protección ha sido esencial para salvaguardar las cuentas de usuario y garantizar la integridad del sistema. 

En el contexto de este enfoque integral del desarrollo, consideremos un ejemplo de cambio propuesto al sistema: la implementación de un sistema de "Notificaciones en Tiempo Real". Ante la creciente necesidad de proporcionar a los usuarios información instantánea sobre eventos críticos en la plataforma, se propone esta funcionalidad para mejorar la comunicación y la interactividad. 

La planificación de este cambio implicaría definir los objetivos específicos de las notificaciones en tiempo real, determinar la tecnología a utilizar y estimar el tiempo necesario para su implementación. El equipo de desarrollo se embarcaría en la fase de desarrollo, creando las funciones necesarias y asegurándose de integrarlas sin afectar la funcionalidad existente. 

La fase de pruebas sería esencial, abarcando tanto pruebas unitarias como pruebas de integración. Garantizar que las notificaciones funcionen sin problemas y no afecten negativamente otras partes del sistema sería prioritario. Posteriormente, el despliegue en un entorno de pruebas permitiría validar el correcto funcionamiento de las notificaciones en tiempo real en condiciones casi reales. 

Los usuarios, o equipos de prueba designados, validarían la nueva funcionalidad, proporcionando retroalimentación valiosa. Los ajustes y mejoras se realizarían según sea necesario, asegurando que la funcionalidad cumpla con las expectativas y necesidades del usuario. Finalmente, la versión validada se desplegaría en el entorno de producción, utilizando herramientas como Docker y Render para garantizar una implementación segura y sin interrupciones del servicio. 

La monitorización continua sería clave para evaluar el rendimiento en tiempo real. Herramientas de monitorización proporcionarían datos sobre el comportamiento del sistema con las nuevas notificaciones en tiempo real, permitiendo ajustes y mejoras continúas basadas en la retroalimentación recibida. 

En conclusión, el proceso de desarrollo en el proyecto EGC se ha destacado por su enfoque integral, incorporando metodologías ágiles, colaboración estrecha y el uso de herramientas avanzadas. Este enfoque ha permitido la implementación exitosa de funcionalidades innovadoras y la adaptación continua a las necesidades cambiantes del usuario y del sistema. La combinación de herramientas como Git, Docker, Vagrant, y tecnologías como PostgreSQL y Django ha creado un entorno eficiente y sostenible para el desarrollo de software de alta calidad. 


### Entorno de desarrollo (800 palabras aproximadamente)

El entorno de desarrollo en el proyecto EGC ha sido cuidadosamente orquestado para establecer una plataforma eficiente y uniforme que permita el éxito colaborativo del equipo. En este proceso, Git ha desempeñado un papel central como sistema de control de versiones, específicamente utilizando la versión 2.33.0. La instalación de Git se lleva a cabo mediante la ejecución de los comandos sudo apt update y sudo apt install git, asegurando así la coherencia en el seguimiento y gestión de las versiones del código fuente a lo largo del proyecto. 

Python 3.10 ha sido la piedra angular del desarrollo, y para gestionar las dependencias y garantizar un aislamiento efectivo, se ha optado por el uso de entornos virtuales. La creación y activación de estos entornos se logran mediante comandos específicos, proporcionando a cada miembro del equipo un espacio de trabajo independiente y libre de conflictos de dependencias. 

En el ámbito del desarrollo backend, Django 4.1 ha sido el marco de trabajo seleccionado. La versión específica se ha registrado en el archivo requirements.txt, una herramienta fundamental para la gestión de dependencias. La instalación de las dependencias se ejecuta de manera sencilla con el comando pip install -r requirements.txt, asegurando que todos los desarrolladores tengan una configuración consistente y completa del entorno de desarrollo. 

El proyecto ha incorporado pruebas de interfaz de usuario mediante Selenium, una herramienta fundamental para garantizar la funcionalidad y la usabilidad del sistema. La versión específica de Selenium, al igual que otras dependencias, está registrada en el archivo de requisitos y se instala de manera coherente con las demás dependencias del proyecto. 

La evaluación del rendimiento y la escalabilidad del sistema ha sido posible gracias a la inclusión de Locust. Esta herramienta, también gestionada en el archivo requirements.txt, ha permitido simular cargas y evaluar la respuesta del sistema bajo condiciones simuladas. La instalación y gestión de Locust se integran de manera eficiente en el proceso de desarrollo. 

La persistencia de datos se ha abordado utilizando PostgreSQL en su versión 14. La instalación de PostgreSQL se realiza mediante comandos específicos del sistema, asegurando una gestión eficiente de la información crítica del proyecto. Además, herramientas externas utilizadas para la implementación de la autenticación de doble factor (2FA) se gestionan de manera similar en el archivo de requisitos, garantizando una implementación coherente y sin problemas. 

El corazón de la coherencia en el entorno de desarrollo radica en el archivo requirements.txt. Este archivo detalla todas las dependencias y sus versiones específicas, permitiendo una fácil replicación y configuración del entorno en todas las estaciones de trabajo del equipo. La creación de un entorno virtual y la instalación de dependencias se realizan mediante comandos simples, garantizando que cada miembro del equipo trabaje con la misma base de código y las mismas dependencias. 

En un entorno donde diferentes proyectos pueden requerir dependencias específicas, la gestión de entornos virtuales se convierte en una práctica esencial. Cada proyecto tiene su propio entorno virtual, lo que significa que las dependencias no interfieren entre sí, asegurando una experiencia de desarrollo sin conflictos. 

En conclusión, la configuración del entorno de desarrollo en el proyecto EGC ha sido una amalgama de versiones específicas, el archivo requirements.txt y la implementación de entornos virtuales de Python. Este enfoque integral garantiza una experiencia de desarrollo uniforme y sin complicaciones para todos los miembros del equipo, facilitando la colaboración efectiva y el éxito continuo del proyecto en todas sus fases. 

 

### Ejercicio de propuesta de cambio

Con el objetivo de ilustrar un proceso de cambio en el sistema, vamos a proponer la implementación de una funcionalidad adicional para mejorar la seguridad. En este caso, la propuesta será: Integración de Autenticación Biométrica. 

Los pasos a seguir son los siguientes: 

1.- Creación de Issue en GitHub: 

* Crear una nueva Issue en GitHub utilizando la plantilla Feature para documentar y asignar la tarea 

2.- Rellenar Plantilla de la Issue: 

* Completar todos los campos de la plantilla Feature para proporcionar claras instrucciones a la persona asignada. 

3.- Creación de la Rama: 

* Crear una nueva rama, partiendo de develop, con el nombre feature/autenticacion-biometrica 

4.- Desarrollo en un Entorno de Desarrollo: 

* Trabajar en la nueva rama utilizando un entorno de desarrollo, nosotros usamos VSCode 

* Modificar o añadir los archivos necesarios en el módulo de Autenticación para incorporar las funciones de autenticación biométrica 

5.- Commits con Formato Adecuado: 

* Realizar commits con el formato correcto, por ejemplo: git commit –m "feat: implementado autenticacion biometrica". 

6.- Pruebas Unitarias: 

* Realizar pruebas unitarias para asegurar la funcionalidad antes de subir los cambios a develop, acompañadas de commits específicos, por ejemplo: git commit –m "test: bio auth unit tests". 

7.- Pull Request en GitHub: 

* Crear una pull request desde GitHub para que otro miembro del equipo revise y apruebe los cambios. 

8.- Revisión y Aprobación: 

* La pull request será revisada por otro miembro del equipo, quien la aprobará si todo está en orden 

### Conclusiones y trabajo futuro
El proyecto EGC ha sido un hito clave en la evolución de nuestra plataforma, concentrándose en la modernización y fortalecimiento del módulo de autenticación. A lo largo de este proceso, hemos alcanzado mejoras significativas en la experiencia del usuario y la seguridad de las cuentas. La colaboración efectiva entre los miembros del equipo ha sido fundamental para el éxito del proyecto, facilitando la implementación de nuevas funcionalidades y la optimización de procesos existentes.

La adopción de metodologías ágiles ha demostrado ser esencial para la gestión eficiente del ciclo de desarrollo. La gestión de incidencias (mediante issues de GitHub) ha permitido al equipo responder de manera efectiva a los cambios y requisitos emergentes. La implementación de herramientas modernas como Git y Docker ha contribuido a un entorno de desarrollo coherente y sostenible. El uso de GitHub Actions para integración continua (CI) ha permitido la detección temprana de errores, asegurando la calidad del código antes de la fusión en la rama principal. La automatización del proceso de despliegue (CD) también usando GitHub Actions ha garantizando despliegues consistentes y seguros en entornos de producción (Render).

En resumen, el proyecto EGC ha alcanzado sus objetivos al mejorar la funcionalidad y adoptar prácticas modernas de desarrollo. La combinación de metodologías ágiles, herramientas de CI/CD, y una gestión efectiva de incidencias ha fortalecido nuestra capacidad para ofrecer una experiencia segura y eficiente a nuestros usuarios. La plataforma está ahora preparada para enfrentar futuros desafíos, y las propuestas de mejora identificadas aseguran que sigamos siendo líderes en seguridad y adaptabilidad.

#### Trabajo Futuro

A pesar de los logros alcanzados en el proyecto EGC, reconocemos que la mejora continua es esencial en un entorno digital en constante evolución. Algunas áreas que podrían ser consideradas para futuras mejoras incluyen:

1.  **Integración de Autenticación Multifactor (MFA):** Expandir las opciones de autenticación multifactor, como el uso de aplicaciones de autenticación móvil, para ofrecer a los usuarios más opciones y fortalecer aún más la seguridad.
    
2.  **Implementación de Auditoría de Seguridad:** Desarrollar un sistema de auditoría que registre y monitorice eventos de seguridad relevantes, proporcionando una visión detallada de la actividad del sistema.
    
3.  **Refuerzo de Políticas de Contraseña:** Mejorar las políticas de contraseñas, como la longitud mínima y la complejidad, para garantizar contraseñas más robustas y resistentes a ataques.
    
4.  **Exploración de Tecnologías Emergentes:** Mantenerse al tanto de las tecnologías emergentes en autenticación y seguridad para evaluar su aplicabilidad y beneficios potenciales para la plataforma.
    
5.  **Diseño Responsive**: Mejorar el estilo de la web para que los usuarios puedan disfrutar de una buena UX también en dispositivos móviles.

Estas propuestas de mejora, combinadas con la gestión eficiente de incidencias, CI/CD robusto y una atención continua a las mejores prácticas, consolidarían aún más nuestra posición como líderes en seguridad y eficiencia. La agilidad del equipo y la capacidad para adaptarse a las nuevas.


