<html>
<body>
<!--StartFragment--><h1><span>Actores y sus acciones</span></h1><h2><span>1. Introducción</span></h2><p class="isSelectedEnd"><span>En BowlingPro, los actores representan los diferentes tipos de usuarios que interactúan con el sistema. Cada actor cuenta con un conjunto de acciones y funcionalidades de acuerdo con su rol dentro de la aplicación.</span></p><p class="isSelectedEnd"><span>La identificación de los actores y sus acciones permite establecer las responsabilidades de cada usuario y sirve como base para la definición de los casos de uso y el diseño de los diagramas UML del sistema.</span></p><p class="isSelectedEnd"><span>BowlingPro contempla tres actores principales:</span></p><ul data-spread="false"><li><strong><span>Jugador en formación</span></strong></li><li><strong><span>Entrenador</span></strong></li><li><strong><span>Administrador</span></strong></li></ul><div contenteditable="false"><hr></div><h2><span>2. Jugador en formación</span></h2><p class="isSelectedEnd"><span>El </span><strong><span>jugador en formación</span></strong><span> es el usuario principal de BowlingPro. Utiliza la aplicación como herramienta de apoyo para su aprendizaje y entrenamiento, permitiéndole desarrollar sus habilidades de bowling, registrar su desempeño y realizar seguimiento de su progreso.</span></p><h3><span>Acciones principales</span></h3>

Acción | Descripción
-- | --
Registrarse | Crear una cuenta en BowlingPro proporcionando la información requerida por el sistema.
Iniciar sesión | Acceder a la aplicación mediante sus credenciales registradas.
Consultar su perfil | Consultar su información personal, nivel actual, progreso, historial y estadísticas.
Aprender mediante lecciones | Acceder a contenidos educativos organizados según su nivel de aprendizaje.
Registrar partidas | Registrar los resultados de sus partidas y los lanzamientos realizados.
Consultar estadísticas | Visualizar información estadística relacionada con su desempeño en las partidas.
Realizar ejercicios | Completar ejercicios y actividades correspondientes a su proceso de entrenamiento.
Consultar retos y logros | Consultar los retos disponibles, su progreso y los logros o insignias obtenidos.
Consultar reglamento y glosario | Consultar información sobre las reglas del bowling y los términos utilizados en este deporte.
Consultar retroalimentación | Consultar los comentarios, observaciones y recomendaciones realizadas por su entrenador.
Comunicarse con su entrenador | Utilizar los medios disponibles en la aplicación para establecer comunicación con su entrenador.
Recibir notificaciones | Recibir avisos relacionados con entrenamientos, actividades, logros, retroalimentación y recomendaciones.

<h2><span>3. Entrenador</span></h2><p class="isSelectedEnd"><span>El </span><strong><span>entrenador</span></strong><span> es el usuario encargado de realizar el seguimiento y acompañamiento de los jugadores que se encuentran bajo su responsabilidad. Utiliza BowlingPro para consultar su desempeño, gestionar sus planes de entrenamiento y proporcionar retroalimentación.</span></p><h3><span>Acciones principales</span></h3>

Acción | Descripción
-- | --
Registrarse | Crear una cuenta de entrenador en la aplicación mediante la información requerida.
Iniciar sesión | Acceder al sistema utilizando sus credenciales registradas.
Gestionar perfil | Consultar y actualizar la información correspondiente a su perfil.
Consultar jugadores asignados | Consultar los jugadores que pertenecen a su grupo o se encuentran bajo su responsabilidad.
Consultar progreso, estadísticas e historial | Revisar el progreso, las estadísticas y el historial de partidas de los jugadores asignados.
Registrar retroalimentación | Registrar comentarios, observaciones y recomendaciones sobre el desempeño de los jugadores.
Comunicarse con los jugadores | Mantener comunicación con los jugadores asignados mediante los medios disponibles en la aplicación.

<blockquote><p><strong><span>Restricción:</span></strong><span> el entrenador únicamente podrá consultar información de los jugadores que se encuentren asignados a su grupo, de acuerdo con la regla de negocio </span><strong><span>RN-05</span></strong><span>.</span></p></blockquote><!--EndFragment-->

<!--StartFragment--><h2><span>4. Administrador</span></h2><p class="isSelectedEnd"><span>El </span><strong><span>administrador</span></strong><span> es el actor responsable de realizar tareas de gestión dentro del sistema. Sus funciones están relacionadas principalmente con la administración de las cuentas de los usuarios y del contenido educativo disponible en BowlingPro.</span></p><h3><span>Acciones principales</span></h3>

Acción | Descripción
-- | --
Iniciar sesión | Acceder al sistema mediante sus credenciales de administrador.
Gestionar cuentas | Administrar las cuentas de los jugadores y entrenadores registrados en la aplicación, de acuerdo con los permisos establecidos.
Gestionar contenido educativo | Crear, modificar y eliminar módulos, lecciones y demás contenidos educativos disponibles en la aplicación.

<blockquote><p class="isSelectedEnd"><strong><span>Restricción:</span></strong><span> únicamente el administrador podrá crear, modificar o eliminar el contenido educativo de BowlingPro, de acuerdo con la regla de negocio </span><strong><span>RN-06</span></strong><span>.</span></p></blockquote><div contenteditable="false"><hr></div><h2></h2><!--EndFragment-->

<h2><span>5. Relación entre actores y funcionalidades</span></h2>

Las acciones anteriores representan las funcionalidades principales asociadas a cada actor. Algunas de estas acciones pueden descomponerse en funcionalidades más específicas dentro de los casos de uso.

Por ejemplo, la acción “Aprender mediante lecciones” puede involucrar diferentes funcionalidades relacionadas con los módulos, recursos y evaluaciones de aprendizaje. De igual manera, “Consultar estadísticas” puede incluir diferentes formas de visualizar el rendimiento del jugador.

Esta organización permite mantener una visión general de las responsabilidades de cada actor, mientras que los diagramas de casos de uso presentan con mayor detalle las interacciones entre los actores y el sistema.

<h2><span>6. Relación con los diagramas UML</span></h2><p class="isSelectedEnd"><span>La identificación de los actores y sus acciones constituye la base para la elaboración de los diagramas UML de BowlingPro.</span></p><p class="isSelectedEnd"><span>Las acciones principales serán representadas y detalladas mediante los </span><strong><span>casos de uso</span></strong><span>, mientras que otros diagramas permitirán representar aspectos como la estructura del sistema, los flujos de actividades y la interacción entre los componentes y usuarios.</span></p><p><span>Por esta razón, las acciones descritas en esta sección corresponden a una </span><strong><span>visión general de las funcionalidades</span></strong><span>, mientras que el diagrama de casos de uso contiene el nivel de detalle necesario para representar las interacciones principales de cada actor con BowlingPro.</span></p><!--EndFragment-->
</body>
</html>