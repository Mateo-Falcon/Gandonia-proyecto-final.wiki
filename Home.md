# Gandonia
## 1. Introducción
El videojuego propuesto en este documento es un videojuego de gestión y simulación política en 2D con estética pixel art. La trama sitúa al jugador en el rol de Dalkion, un joven e inexperto monarca que debe asumir el control absoluto del reino tras la repentina muerte de su padre, el aclamado rey Balixos II el Grande.
A lo largo de la experiencia, el usuario se enfrentará a una simulación política interactiva compleja. Deberá gobernar interactuando con una nobleza local oportunista y desconfiada, atender las demandas de diversos peticionarios del pueblo y forjar alianzas estratégicas con gobernantes extranjeros para defender las fronteras del norte contra inminentes invasiones bárbaras. La jugabilidad se centra en el equilibrio de recursos críticos, la toma de decisiones morales y estratégicas, y la preservación de la legitimidad de la corona, ofreciendo una experiencia inmersiva inspirada en mecánicas del juego "Yes, Your Grace".
## 1.1 Objetivo
El objetivo de este proyecto es crear un videojuego de gestión y simulación medieval, adquiriendo conocimientos de desarrollo, diseño y programación de videojuegos construidos con el paradigma orientado a objetos en el proceso. El juego previamente mencionado será desarrollado en el lenguaje Java en su versión 21, con la integración del framework LibGDX en su versión 1.14.2; el desarrollo del mismo se hará en el entorno de desarrollo integrado Eclipse, en su versión 4.40 Integrará el sistema de gestión de bases de datos relacionales SQLite, en su versión 3.53.3, y la interacción entre el videojuego en Java y la base de datos se realizará mediante el conector oficial SQLite JDBC (Java Database Connectivity). La incorporación de una base de datos relacional permitirá al usuario guardar su progreso día a día del juego. La decisión de utilizar SQLite surgió por su portabilidad, ya que, al ser de uso local, el usuario no deberá descargar ningún archivo adicional porque la base de datos viene integrada en el mismo archivo de juego.
Se espera cumplir con el alcance mínimo propuesto en el punto 1.2, resultando en un videojuego vivo, con una historia entrañable y con mucha participación del usuario. Este proyecto me permitirá poner en práctica los temas vistos en la materia de Laboratorio de Programación Orientada a Objetos (LPOO) e integrar los conocimientos de otras materias como Administración y Gestión de Bases de Datos, mostrando que el conocimiento nunca es unitario, sino integral.
El videojuego planteado será en 2D, con perspectiva lateral plana y cámara fija, controlado únicamente por mouse.
Esta idea de proyecto está fuertemente inspirada en el videojuego “Yes, Your Grace”, donde el jugador toma el control de un rey medieval que recibe peticiones y debe administrar su señorío mientras sostiene una trama familiar enrevesada. En el punto 2.2 dejaré algunas referencias visuales del mismo.
Link de gameplay de “Yes, Your Grace”: [JUEGAZO - Yes, Your Grace - Gameplay Español Ep1](https://www.youtube.com/watch?v=9lrT9XdVd_I)

## 1.2 Alcance

### 1.2.1 Alcance Mínimo

Implementar un sistema de gestión de recursos como oro, comida y soldados.
Habrá un sistema de guardado de partida, donde se guardarán los recursos almacenados, el día de juego, las misiones completadas e ignoradas, la relación con otros gobernantes y las decisiones clave tomadas y la legitimidad obtenida hasta el guardado.
Contar con un sistema de propuestas, donde cada peticionario podrá acercarse al rey para proponerle un trato o exigencia. El cumplimiento o incumplimiento de estas propuestas repercutirá directamente en el nivel de legitimidad del rey.
Incluir un sistema de legitimidad, donde si la legitimidad del rey llega a un nivel menor a 25%, será derrocado y se terminará la partida
Simular correctamente hasta el día 7, donde el rey tendrá que recibir a un rey extranjero y tratar de conseguir una alianza.
Cumplir con misiones diarias del juego con plazos límite, que surgirán de las propuestas de los peticionarios.
Contar con dos escenarios: el salón del trono que es donde se desarrollará la mayoría de la trama y el cuarto real, donde se podrá pasar de día y guardar el progreso.
Permitirle al usuario guardar y cargar su partida en el momento que quiera, accediendo desde el cuarto real. 
Tener un menú diplomático donde se pueda ver la relación con otros gobernantes.
El jugador deberá llegar al día 7 con la legitimidad por encima de 25/100 y deberá conseguir la alianza con el rey extranjero, de lo contrario será derrocado y finalizará el juego.
El jugador podrá ser derrotado en dos ocasiones: si llega a una legitimidad menor a 25/100 en cualquier día de los 7 jugables o si no consigue la alianza al séptimo día. 
Cuando el jugador sea derrotado finalizará su partida; al suceder esto, se mostrará un menú con tres opciones: cargar partida, volver al menú principal o cerrar el juego.
La obtención de la alianza dependerá de decisiones previas y de cómo se desarrolle el diálogo con el rey extranjero.
Incluir efectos de sonido y banda sonora acorde a la ambientación.


### 1.2.2 Alcance Deseable

Implementar un sistema de gestión de recursos como oro, comida y materiales de construcción eficiente, con su propio mercado e intercambio.
Contar con un período de tiempo in-game (duración ficticia del juego) de 30 días.
Tener un sistema de reclutamiento de soldados, teniendo que contar con una reserva mínima de 50 soldados en la guarnición del castillo.
Simular batallas medievales con 5 tipos de soldados reclutables: infantería ligera, caballería, piqueros, arqueros y acorazados. Cada tipo de soldado contrarrestará a cierto oponente, como por ejemplo los piqueros contrarrestan a la caballería o los arqueros a los infantes ligeros.
Tener un sistema de diálogos interactivos, donde cada personaje tenga su propia personalidad y las decisiones del usuario importan.
Contar con 4 escenarios principales: sala del trono, patio de armas, jardines reales y cuarto real; donde el jugador podrá moverse entre ellos por medio del menú. Cada escenario ofrecerá distintas opciones al usuario, como el patio de armas permitirá reclutar soldados, entrenarlos para subirlos de categoría, entre otras cosas.
Un menú diplomático, donde el jugador podrá realizar exigencias y propuestas a otros nobles y líderes.
Incluir la posibilidad de agregarle mejoras al reino, como construir iglesias, molinos de agua, entre otras cosas.
Implementar un sistema de “facciones”, donde cada colectivo del reino, como el clero o la nobleza local, estará representado y su nivel de felicidad y lealtad repercutirá en las situaciones que se podrán dar.
Permitirle al usuario guardar y cargar su partida en el momento que quiera, accediendo desde el cuarto real.
Incluir efectos de sonido y banda sonora funcionales a la ambientación.








## 1.3 Temas a Investigar
Para poder armar el juego y cumplir con el alcance mínimo, voy a investigar varios temas clave, divididos en estas cuatro áreas:

A. Interfaz y Gráficos en 2D (Uso de LibGDX)
Creación de pantallas y menús: Investigar cómo usar las herramientas de LibGDX para saltar de forma limpia entre el menú principal, la sala del trono, el cuarto real y la pantalla de Game Over.

Renderizado de escenarios y personajes: Aprender a dibujar las imágenes en pixel art de los fondos del castillo y los personajes (el rey, los consejeros y los súbditos) o bien utilizar assets gratuitos usando los motores de renderizado en 2D del framework.

Manejo de entrada por mouse: Configurar los sensores del juego para que detecten los clics del usuario y permitan interactuar con las opciones de la pantalla.

Sistema de botones y eventos: Usar las librerías de interfaz de LibGDX para diseñar los botones de los diálogos, las misiones y el menú diplomático.

B. Mecánicas y Lógica del Juego
Gestión de recursos del juego: Diseñar las clases en Java que controlen y actualicen los números de oro, comida y soldados a medida que pasan los días.

Diseño de eventos diarios y peticiones: Investigar cómo programar el ciclo de 7 días, haciendo que las propuestas de los peticionarios funcionen como misiones con días límite y afecten directamente la legitimidad del rey.


C. Base de Datos y Persistencia (SQLite)
Conexión Java-SQLite mediante JDBC: Investigar cómo conectar el código de Java con el archivo de la base de datos usando el conector oficial JDBC.

Uso de SQLite local: Analizar cómo estructurar la base de datos de forma embebida para que el archivo .db viaje con el juego y sea 100% portable.

Guardado y carga de partidas mediante consultas SQL: Practicar y aplicar las sentencias básicas de SQL para manejar el progreso:

SELECT: Para cargar los recursos guardados, las misiones y los diálogos de cada día.

INSERT: Para crear una partida nueva de cero.

UPDATE: Para sobreescribir los datos en el archivo (recursos, misiones hechas/ignoradas, decisiones y legitimidad) cuando el jugador guarde la partida desde el cuarto real.

D. Herramientas de Desarrollo y Organización
Git y GitHub para control de versiones: Usar repositorios para llevar un historial ordenado del código hecho en Eclipse y tener un respaldo seguro de todo el proyecto.

Herramientas de organización de tareas: Implementar un tablero visual estilo Kanban usando Trello para dividir las tareas de programación, diseño y base de datos, asegurándome de llegar bien con los tiempos de entrega.
## 2. Descripción de la propuesta
## 2.1 Tácticas de Trabajo
Para llevar adelante el desarrollo del videojuego de manera ordenada y asegurar el cumplimiento del alcance mínimo, el proyecto se dividirá en etapas técnicas consecutivas. Cada etapa representa un hito de programación y diseño dentro del entorno de desarrollo:

Etapa 1: Arquitectura Base e Interfaces Iniciales
Crear estructura base del proyecto: Configurar el entorno en Java utilizando el framework LibGDX y verificar el ciclo de vida del juego.

Diseñar pantalla inicial y menú principal: Programar la interfaz de bienvenida con las opciones físicas de iniciar una nueva partida, cargar progreso o salir del software.

Crear pantalla del salón del trono: Renderizar el fondo estático en pixel art que servirá como escenario principal para la interacción con los peticionarios.

Etapa 2: Lógica de Sistemas y Mecánicas Core
Programar sistema de recursos: Definir las clases y variables globales en Java que controlarán los valores numéricos de oro, comida, soldados y el porcentaje de legitimidad.

Programar eventos o peticiones diarias: Desarrollar el motor lógico que haga aparecer a los personajes en pantalla y despliegue los cuadros de diálogo con sus respectivas propuestas.

Programar decisiones del jugador y consecuencias: Vincular el sistema de botones con las variables de recursos, haciendo que aceptar o rechazar una petición altere los valores de forma inmediata.

Etapa 3: Navegación de Escenarios y Persistencia (SQLite)
Crear el cuarto real: Diseñar y programar el segundo escenario estático del juego.

Implementar el paso de días: Desarrollar la transición lógica (la acción de dormir en el cuarto real) que procese el cambio de jornada, calcule los plazos de las misiones y avance en el calendario del juego.

Implementar guardado y carga con SQLite: Configurar el conector JDBC y programar las consultas SQL (INSERT, SELECT, UPDATE) para grabar y recuperar el estado exacto de la partida desde el menú del cuarto real.

Etapa 4: Cierre del Bucle de Juego, Balance y Multimedia
Crear pantallas de victoria y derrota: Programar las interfaces de fin de juego (llegar al Día 7 con la alianza o caer en Game Over), incluyendo los tres botones de interacción obligatorios.

Probar balance de recursos: Realizar pruebas de juego (playtesting) para ajustar los costos y beneficios de las decisiones, asegurando que el juego sea desafiante pero ganable.

Agregar sonidos, imágenes y pulido visual: Integrar la banda sonora en bucle, los efectos de sonido reactivos a los clics y pulir los detalles de las animaciones estáticas del pixel art para dar por finalizado el MVP.

Organización y Gestión del Proyecto
Para coordinar estas etapas de trabajo de forma eficiente y controlar los tiempos de entrega, se utilizará la metodología ágil Kanban mediante la herramienta Trello.

Se implementará un tablero visual dividido en cuatro columnas principales:

Backlog (Pendientes): Lista total con todas las tareas técnicas y de diseño que faltan realizar.

En Proceso (In Progress): La tarea específica en la que se esté picando código o diseñando en el momento exacto, evitando la dispersión.

En Prueba (Testing): Funcionalidades ya programadas (como la conexión a SQLite o el sistema de clics) que requieren testeo para verificar que no tengan bugs.

Terminado (Done): Tareas completamente testeadas y listas para la entrega.

Este sistema permitirá medir el avance real del proyecto día a día, garantizando un desarrollo limpio, enfocado y sin retrasos de cara a la presentación final.

## 2.2 Bocetos y Gráficos
Visual y Aspecto Gráfico
En el apartado visual se centrará en un juego 2D, con perspectiva lateral plana, donde el jugador y los personajes solo podrán moverse de forma horizontal y la cámara será fija. El estilo artístico elegido es pixel art, donde un buen uso del mismo podrá resaltar la belleza del reino de Gandonia, con sus montañas, ríos y tierras fértiles.
![](https://github.com/Mateo-Falcon/Gandonia-proyecto-final/blob/main/imagenes/pixel-art-medieval.jpg)


Estética de pixel art medieval, tomada del siguiente link: 
[https://stockcake.com/i/medieval-pixel-kingdom_4237003_1884348.](https://stockcake.com/i/medieval-pixel-kingdom_4237003_1884348)
![](https://github.com/Mateo-Falcon/Gandonia-proyecto-final/blob/main/imagenes/yes-your-grace-trono.jpg?raw=true)


De Yes, Your Grace: vista lateral, composición del salón del trono y estilo de interacción con personajes. Imagen tomada de Google Play Store.

![](https://github.com/Mateo-Falcon/Gandonia-proyecto-final/blob/main/imagenes/yes-your-grace-cuarto-real.jpg?raw=true)


De Yes, Your Grace: vista lateral, composición del cuarto real y paneles de recursos y opciones. Imagen tomada de Google Play Store.



## 2.3 Descripción de apartados generales

Inspiración
La idea principal del proyecto es retratar de manera ficticia la realidad de los reinos medievales contando una historia diferente, tomando de inspiración la precoz ascensión al trono del zarato de Rusia de Miguel I Romanov, gobernante de Rusia que llegó al trono a sus 17 años luego de ser elegido por un consejo de nobles. Por otro lado, decidí que el videojuego “Yes, Your Grace” puede servir como una gran guía y faro de las mecánicas elegidas, permitiendo tener una ayuda o soporte para el desarrollo.

Trama
La trama gira en torno al rey Dalkion, un joven gobernante que no tuvo la suficiente preparación por parte de su padre, Balixos II el Grande, antes de su repentina muerte. Dalkion tendrá que mantener a raya a una nobleza desconfiada y oportunista, donde cualquiera puede ser un aliado o un enemigo; a su vez, tendrá que asegurar alianzas con otros reyes y duques que le provean seguridad y respaldo ante los inminentes asaltos de tribus bárbaras que amenazan la frontera del norte. El rey deberá mantener vivo el legado de Balixos II, considerado por el reino de Gandonia como el mejor gobernante de la dinastía Gandas. Dalkion se encuentra casi completamente solo en la tarea titánica de defender el reino y mantener la paz que su padre luchó por conseguir; deberá reposar sobre su maestro de esgrima, Lord Farlas, su cocinero real, Jan, y su amigo y consejero, Edon.

Mecánicas
En el apartado técnico, el juego será controlado únicamente por el mouse y gestionado en gran medida por menús, contando con un menú central donde el jugador podrá iniciar el juego, cargar la partida y salir del juego. El juego se desarrollará principalmente en el salón del trono, donde tendrá una barra superior con indicadores de oro, comida y soldados, y a la derecha tendrá un ícono que desplegará un menú diplomático, donde se podrá ver las relaciones con otros gobernantes. En el cuarto real se podrá guardar y cargar partida y pasar de día, que guardará automáticamente el progreso
 
![](https://github.com/Mateo-Falcon/Gandonia-proyecto-final/blob/main/imagenes/ejemplo-distribucion-botones.png?raw=true)
ejemplo de distribución de paneles de recursos, opciones y diplomacia generado con IA.



![](https://github.com/Mateo-Falcon/Gandonia-proyecto-final/blob/main/imagenes/menu-principal.png?raw=true)
ejemplo del menú principal generado con IA, donde se ven las principales opciones de juego.

Al abrir el juego, el usuario se encuentra con un menú central donde puede elegir entre tres opciones: iniciar una nueva partida de cero, cargar una partida guardada previamente o cerrar el juego.
Si decide empezar, la partida arranca en el Día 1 y la pantalla se divide en tres partes bien claras para el jugador:
El escenario (Salón del Trono): Un fondo estático en pixel art de la sala del castillo, donde el rey Dalkion se encuentra sentado en el centro y los personajes se acercan desde el costado izquierdo.
La barra superior de recursos: Un panel de interfaz que muestra en tiempo real cuántas monedas de oro, cuántas provisiones de comida y cuántos soldados tiene el reino en ese momento, además del porcentaje de legitimidad actual.
El menú diplomático: Un ícono flotante a la derecha de la pantalla que, al hacerle clic, despliega un panel para ver cómo es la relación numérica con los reyes y duques vecinos.
La jugabilidad principal ocurre en el salón del trono y se controla 100% con el mouse. El día avanza a medida que aparecen los peticionarios (súbditos, cortesanos, campesinos, vasallos o los propios consejeros como Lord Farlas, Jan o Edon). Estos personajes caminan hacia el rey y abren un cuadro de diálogo en pantalla.
Cada peticionario viene a plantear un trato, una exigencia o una misión con un plazo límite de días para cumplirse. El jugador interactúa directamente a través de un sistema de botones para aceptar, pedir profundizar esa propuesta o rechazar la propuesta. Cada elección modifica inmediatamente los recursos del reino. Por ejemplo, aceptar ayudar a un pueblo del norte puede costar -10 de oro y -5 soldados, pero a cambio recompensa al jugador con +15 de legitimidad y una mejor relación diplomática con el duque de esa zona. Si el jugador rechaza una propuesta para cuidar sus recursos, la legitimidad o la relación con un gobernante vecino caerá.
Una vez que se atendieron todos los peticionarios programados para esa jornada y el salón del trono queda vacío, el rey no puede hacer más acciones ahí. Para avanzar, el jugador utiliza un botón en la interfaz para trasladarse al segundo escenario: el Cuarto Real.
En el cuarto real, el ambiente es más tranquilo y se habilitan las opciones técnicas de persistencia mediante un menú interactivo. Desde aquí, el usuario puede:
Guardar la partida: Al hacer clic en este botón, el juego realiza una consulta UPDATE en la base de datos SQLite, sobreescribiendo el archivo local con el día actual, los recursos exactos, las misiones completadas o ignoradas y el estado de la diplomacia.
Cargar la partida: Permite recuperar el último punto de guardado en caso de que el jugador se haya arrepentido de una decisión previa.
Pasar de día: Al tocar la opción de dormir, el juego procesa el cambio de jornada, calcula las consecuencias pendientes de las misiones diarias con plazo límite y devuelve al jugador al Salón del Trono, iniciando el siguiente día (por ejemplo, el Día 2) con nuevos peticionarios.
El juego se simula de esta manera de forma cronológica hasta alcanzar el Día 7. Durante todo este trayecto, el jugador debe balancear los números con cuidado, ya que el software evalúa constantemente las condiciones de Game Over:
Derrota por Legitimidad (En cualquier momento): Si debido a malas decisiones o peticiones ignoradas la legitimidad del rey Dalkion cae por debajo del 25% , el pueblo o la nobleza lo derrocan inmediatamente.
El evento final (Día 7): Si el jugador sobrevive y llega al séptimo día con la legitimidad controlada, se activa el evento final del alcance mínimo: la audiencia con un rey extranjero que visita Gandonia.
Condición de Victoria: Para ganar el juego, el usuario deberá dialogar con este monarca. La obtención de la alianza internacional dependerá de las decisiones políticas tomadas en los días previos y de elegir las opciones de diálogo correctas en ese momento. Si se consigue la alianza y la legitimidad se mantiene arriba del 25%, se decreta la victoria.
Derrota final: Si el rey extranjero rechaza la alianza, Dalkion se queda solo contra los bárbaros del norte, es derrocado y se termina la partida.
Ante cualquier pantalla de derrota, el juego interrumpe el flujo principal y muestra un menú con tres botones físicos: cargar el último progreso desde SQLite para volver a intentarlo, regresar al menú principal del juego o cerrar la aplicación definitivamente.

En cuanto a la base de datos a implementar, se regirá de la siguiente manera:
## Base de datos mínima
La base de datos planteada contará, mínimamente, con una tabla llamada "Partida", que incluirá el estado general del jugador, la jornada actual y las variables acumuladas del reino.
### Tabla Partida
- id_partida (INTEGER, PRIMARY KEY, AUTOINCREMENT): Identificador único de la partida guardada.
- fecha_guardado (TEXT, NOT NULL): Marca temporal del momento del guardado. 
- dia_actual (INTEGER, NOT NULL): Día en el que se encuentra el jugador (valores de 1 a 7).
- oro (INTEGER, NOT NULL): Cantidad de oro disponible.
- comida (INTEGER, NOT NULL): Unidades de alimento almacenadas.
- soldados (INTEGER, NOT NULL): Cantidad de tropas defensivas.
- legitimidad (INTEGER, NOT NULL): Porcentaje de apoyo político de Dalkion (0 a 100).

## Base de datos deseable
La base de datos deseable contará con una serie de tres tablas, incluida la tabla partida, agregando las tablas de diplomacia e historial_decision.
### Tabla Diplomacia
Guarda el estado de las relaciones bilaterales con las facciones y líderes extranjeros vecinos.
- id_diplomacia (INTEGER, PRIMARY KEY, AUTOINCREMENT): Identificador del registro.
- id_partida (INTEGER, NOT NULL, FOREIGN KEY): Referencia a la partida correspondiente.
- faccion (TEXT, NOT NULL): Nombre del reino, tribu o ducado vecino.
- nivel_relacion (INTEGER, NOT NULL): Valor numérico de relación (ej. -100 a 100).

### Tabla Mision
Registra el estado, progreso y seguimiento de las misiones temporales activas o finalizadas a lo largo de la partida.
- id_mision (INTEGER, PRIMARY KEY, AUTOINCREMENT): Identificador único del registro de la misión.
- id_partida (INTEGER, NOT NULL, FOREIGN KEY): Referencia a la partida correspondiente.
- dia_inicio (INTEGER, NOT NULL): Día del juego (1 a 7) en el que el jugador aceptó la propuesta.
- dias_duracion (INTEGER, NOT NULL): Cantidad de días requeridos para resolver el compromiso.
- estado (TEXT, NOT NULL): Estado actual del compromiso ('ACTIVA', 'COMPLETADA', 'FALLADA').
  
### Tabla Historial_Decision
Registra la resolución tomada por el jugador en cada propuesta o misión durante el desarrollo de la partida.
- id_decision (INTEGER, PRIMARY KEY, AUTOINCREMENT): Identificador único del registro de la decisión.
- id_partida (INTEGER, NOT NULL, FOREIGN KEY): Referencia a la partida correspondiente.
- id_mision (INTEGER, NULL, FOREIGN KEY): Referencia opcional a la misión generada por la decisión (si aplica).
- aceptada (INTEGER, NOT NULL): Elección del usuario (1 si aceptó, 0 si rechazó).
- dia_tomada (INTEGER, NOT NULL): Día en que se tomó la elección.
## 3. Aportes 
Si bien este proyecto toma como gran referencia mecánica y visual a videojuegos consolidados de gestión medieval como Yes, Your Grace, la propuesta de Gandonia introduce un enfoque propio, diseñado específicamente para ofrecer una experiencia equilibrada, ágil y con un fuerte sustento narrativo. Los principales aportes y diferencias de mi juego son:
Una historia original y ambientación propia: A diferencia de otros juegos que proponen universos fantásticos genéricos, este proyecto construye el reino de Gandonia y la dinastía Gandas con un trasfondo maduro, inspirado libremente en un conflicto real y poco explorado en los videojuegos: la precoz y tensa ascensión al trono de Miguel I Romanov en Rusia. Toda la redacción de personajes (como el maestro Farlas, Jan o Edon), los nobles oportunistas y los conflictos con las tribus bárbaras del norte son completamente inventados y estructurados para sostener la tensión dramática del relato.
Gestión de recursos simplificada y accesible: Muchos juegos de estrategia abruman al usuario con decenas de microvariables (impuestos, felicidad por sectores, moral, etc.). En este proyecto se optó por un enfoque más directo centrado en tres pilares lógicos: oro, comida y soldados. Esto permite que el ciclo de juego sea dinámico, comprensible y sumamente accesible desde los primeros minutos, sin perder por ello la profundidad estratégica.
La legitimidad como condición central de derrota: El indicador de legitimidad no funciona como una simple estadística cosmética o un medidor secundario. Se introduce como el eje del sistema político del rey Dalkion: si cae por debajo del 25%, el software corta el flujo de la partida y decreta el derrocamiento inmediato. Esto obliga al jugador a sopesar cada decisión de los peticionarios no solo en base a lo económico, sino al costo político de cara a su pueblo y su nobleza.
Un objetivo concreto a corto plazo: Frente a la estructura de campañas extensas y a veces difusas de otros títulos de gestión, el juego plantea un reto cerrado y contrarreloj: sobrevivir exactamente hasta el Día 7. Toda la acumulación de recursos, la resolución de misiones diarias con plazos límite y la gestión de relaciones políticas están diseñadas para converger en ese hito final de alta prioridad: la audiencia diplomática con el rey extranjero para conseguir la alianza.
Implementación técnica con SQLite local: Desde el punto de vista del desarrollo, una gran diferencia con otros proyectos escolares o prototipos independientes es el uso de un motor de bases de datos relacional y embebido como SQLite. En lugar de usar archivos de texto planos o configuraciones temporales volátiles, el sistema utiliza sentencias SQL reales (INSERT, SELECT, UPDATE) para guardar minuciosamente cada avance, decisión tomada y estado de la diplomacia en el Cuarto Real.