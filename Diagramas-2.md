# Diagrama de clases

## 1. Descripción

El diagrama de clases representa la **estructura estática de BowlingPro**, mostrando las principales clases que conforman el sistema, sus atributos, métodos y las relaciones existentes entre ellas.

Su objetivo es representar los elementos principales que permiten implementar las funcionalidades de la aplicación, mostrando cómo se organiza la información y cómo se relacionan los diferentes componentes del dominio de BowlingPro.

El diagrama se construyó a partir de los **requisitos funcionales, las reglas de negocio, las historias de usuario y el diagrama de casos de uso**, buscando mantener una correspondencia entre las funcionalidades del sistema y los elementos necesarios para representarlas.

Las clases se organizan en los siguientes módulos:

* **Usuarios**
* **Aprendizaje**
* **Partidas y estadísticas**
* **Entrenamiento**
* **Retos y logros**
* **Comunicación**

---

## 2. Clases principales

### Módulo de usuarios

Este módulo representa los diferentes tipos de usuarios que pueden interactuar con BowlingPro.

#### Usuario

Es la clase general que contiene la información y operaciones comunes a todos los usuarios del sistema, como el identificador, nombre, correo, contraseña y rol.

De esta clase heredan los diferentes tipos de usuarios:

* **Jugador**
* **Entrenador**
* **Administrador**

Esta relación de herencia permite reutilizar las características comunes de los usuarios y diferenciar las funcionalidades disponibles según su rol.

#### Jugador

Representa al jugador en formación, quien utiliza principalmente las funciones de aprendizaje, entrenamiento, registro de partidas, estadísticas, retos y seguimiento de su progreso.

#### Entrenador

Representa al entrenador encargado de acompañar el proceso de formación de los jugadores asignados. Puede gestionar planes de entrenamiento, consultar el progreso y registrar retroalimentación.

#### Administrador

Representa al usuario encargado de las funciones administrativas de BowlingPro, principalmente la gestión de cuentas y del contenido educativo.

---

### Módulo de aprendizaje

Este módulo representa los elementos relacionados con el proceso de formación del jugador.

#### Nivel

Representa los diferentes niveles de aprendizaje disponibles en BowlingPro:

* **Principiante**
* **Intermedio**
* **Avanzado**

Cada nivel contiene diferentes lecciones que deben ser completadas para avanzar en el proceso de formación.

#### Lección

Representa una unidad de aprendizaje que puede contener contenido teórico o práctico, incluyendo explicaciones, videos, ilustraciones y otros recursos.

#### Evaluación

Permite comprobar la comprensión de los contenidos de una lección mediante evaluaciones y una calificación mínima requerida.

#### ProgresoAprendizaje

Permite registrar y actualizar el progreso del jugador dentro del proceso de aprendizaje, incluyendo el porcentaje completado, el estado y la fecha de actualización.

---

### Módulo de partidas y estadísticas

Este módulo representa el registro y análisis del rendimiento del jugador durante las partidas.

#### Partida

Representa una partida registrada por un jugador. Contiene información como la fecha, el tipo de partida y el puntaje total.

Además, permite registrar los lanzamientos y calcular automáticamente el puntaje oficial de la partida.

#### Lanzamiento

Representa cada lanzamiento realizado durante una partida, incluyendo los pinos derribados y la identificación de situaciones como **strike** o **spare**.

#### Estadística

Contiene los principales indicadores de rendimiento del jugador, como promedio, porcentaje de strikes, porcentaje de spares y cantidad de pinos por partida.

Las estadísticas se obtienen a partir de los resultados registrados en las partidas.

---

### Módulo de entrenamiento

Este módulo representa las actividades utilizadas para complementar el aprendizaje del jugador.

#### PlanEntrenamiento

Representa un plan de entrenamiento asignado por un entrenador a un jugador. Contiene información sobre el nombre, descripción y período de aplicación del plan.

#### Ejercicio

Representa una actividad o ejercicio incluido dentro de un plan de entrenamiento.

#### ProgresoEjercicio

Permite registrar si un jugador ha completado un ejercicio y la fecha en la que fue realizado.

---

### Módulo de retos y logros

Este módulo representa los mecanismos utilizados para motivar y reconocer el progreso del jugador.

#### Reto

Representa un objetivo que el jugador debe cumplir. Su validación se realiza utilizando información registrada en el historial de partidas y estadísticas del jugador.

#### Logro

Representa un reconocimiento que puede obtener un jugador después de cumplir determinadas condiciones dentro de la aplicación.

Un jugador puede obtener diferentes logros y un mismo logro puede ser obtenido por diferentes jugadores.

---

### Módulo de comunicación

Este módulo representa las funciones relacionadas con la comunicación y el acompañamiento entre jugadores y entrenadores.

#### Retroalimentacion

Permite al entrenador registrar comentarios, observaciones y recomendaciones relacionadas con el proceso de formación de un jugador.

#### Notificacion

Representa los avisos enviados a los usuarios, relacionados con actividades de entrenamiento, logros, retroalimentación, recomendaciones u otros eventos del sistema.

---

## 3. Relaciones entre las clases

Las relaciones del diagrama representan cómo se conectan los diferentes elementos del sistema.

### Herencia de usuarios

La clase **Usuario** funciona como clase general y es heredada por:

* `Jugador`
* `Entrenador`
* `Administrador`

Esto permite que los tres tipos de usuario compartan información y operaciones comunes, manteniendo al mismo tiempo sus funcionalidades específicas.

### Relaciones de aprendizaje

Un **Nivel** contiene una o varias **Lecciones**, y cada lección puede tener una o varias **Evaluaciones**.

El **Jugador** cuenta con un **ProgresoAprendizaje**, que permite realizar seguimiento de las lecciones y del nivel en el que se encuentra.

### Relaciones de partidas

Un **Jugador** puede registrar múltiples **Partidas**.

Cada partida está compuesta por uno o varios **Lanzamientos**, a partir de los cuales se calcula el puntaje oficial.

Las **Estadísticas** del jugador se obtienen a partir de los resultados de sus partidas.

### Relaciones de entrenamiento

Un **Entrenador** puede gestionar múltiples **PlanesEntrenamiento**, mientras que un jugador puede tener diferentes planes durante su proceso de formación.

Cada plan está compuesto por uno o varios **Ejercicios**.

El **ProgresoEjercicio** permite registrar la realización de dichos ejercicios por parte del jugador.

### Relaciones de retos y logros

Los jugadores pueden obtener diferentes **Logros**.

Los **Retos** se validan utilizando la información existente en el historial de partidas del jugador, permitiendo comprobar si se ha cumplido la condición establecida.

### Relaciones de comunicación

Un **Entrenador** puede registrar múltiples **Retroalimentaciones** para los jugadores que tiene asignados.

Los usuarios pueden recibir múltiples **Notificaciones** relacionadas con las diferentes actividades y eventos del sistema.

---

## 4. Representación gráfica

A continuación se presenta el diagrama de clases de BowlingPro:

**
<img width="4192" height="987" alt="Diagrma-de-clases" src="https://github.com/user-attachments/assets/cf9b8b02-f181-4f71-99be-797d076cea5d" />
**

> **Visualización en alta resolución:** para consultar el diagrama con mayor detalle, se puede revisar la imagen original almacenada en la carpeta `docs/diagramas` del repositorio principal.

---

## 5. Explicación del diagrama

El diagrama presenta la estructura principal de BowlingPro y muestra cómo se relacionan los diferentes elementos necesarios para el funcionamiento de la aplicación.

En el **módulo de usuarios**, la herencia permite representar los diferentes roles del sistema a partir de una clase común `Usuario`.

El **módulo de aprendizaje** permite organizar los contenidos por niveles y lecciones, realizar evaluaciones y registrar el progreso del jugador.

El **módulo de partidas y estadísticas** permite registrar los lanzamientos realizados durante una partida, calcular el puntaje oficial y obtener indicadores sobre el rendimiento del jugador.

El **módulo de entrenamiento** permite relacionar a los jugadores y entrenadores mediante planes, ejercicios y registros de progreso.

El **módulo de retos y logros** representa los objetivos que puede cumplir el jugador y los reconocimientos obtenidos durante su proceso de formación.

Finalmente, el **módulo de comunicación** permite representar la retroalimentación proporcionada por los entrenadores y las notificaciones enviadas a los usuarios.

En conjunto, el diagrama permite visualizar **cómo se estructura internamente la información de BowlingPro y cómo se relacionan sus principales elementos para soportar las funcionalidades definidas en los requisitos**.
