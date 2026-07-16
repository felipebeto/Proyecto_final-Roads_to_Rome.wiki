# Propuesta del Proyecto: **Roads to Rome**
Alumnos: Luis Castellanos, Agustín Passerini, Felipe Camps Palacios

# 1- Introducción

El proyecto que vamos a desarrollar es un videojuego estilo Roguelite
(concepto definido más adelante) ambientado en la época del Imperio
Romano de Occidente. En este juego el jugador controlará a un personaje
que fue encarcelado en las catacumbas por una profecía divina y este deberá
encontrar la manera de escapar. La jugabilidad estará basada en una serie
de mazmorras compuestas por salas con enemigos que el jugador deberá
derrotar tras lo cual estos soltarán objetos y oro.
## 1.1: Objetivo:
El objetivo del proyecto será crear un videojuego funcional de exploración,
combate y aventura hecho en 2D con una vista top-down o cenital y con
estética pixel art para PC utilizando Java en su versión 8 actualización 481 y
el framework LibGDX en su versión 1.14.2. También usaremos una base de
datos local usando SQLite, la cual se conectará a Java mediante JDBC.
El proyecto tiene como propósito aplicar conocimientos de programación
orientada a objetos, investigación autónoma, organización grupal y resolución
de problemas en el desarrollo de un videojuego funcional.”
## 1.2: Alcance:
### 1.2.1 Alcance mínimo:
El alcance mínimo incluirá:
- Un personaje jugable.
- Sistema de movimiento.
- Un sistema de combate.
- Sistema de vida.
- Tres niveles distintos, que refieren a mazmorras diferentes
generadas de manera procedural. Cada mazmorra está
compuesta por entre cuatro y seis salas además de la sala de
entrada en la que aparece el personaje.
- Para completar cada sala se deben derrotar a todos los
enemigos de la misma. Hasta entonces las puertas de la sala estarán cerradas y se abrirán recién tras derrotar a todos los
enemigos.
- Para completar un nivel se necesita llegar a la sala de salida,
que está ubicada siempre al final de la mazmorra.
- Tras completar los tres niveles, al final del tercer nivel, el
jugador hallará un cofre con una llave adentro frente a una gran
puerta, tras abrirla, escapará y se mostrará una pantalla de
victoria.
- Sin jefe final ni mini jefes.
- Seis modificadores en total, de los cuales tras vencer el primer
nivel el jugador deberá elegir uno entre tres de ellos, elegidos al
azar entre los seis existentes. Tras vencer el segundo nivel, el
jugador deberá elegir uno entre los tres modificadores que no
fueron parte de los tres presentados al final del primer nivel. De
esta forma el jugador llegaría al último nivel con dos
modificadores.
- Dos tipos de enemigos:
   - Vagabundos
   - Esqueletos
- Sistema de inventario de dos espacios.
- Generación procedural para las mazmorras a partir de salas
preexistentes diseñadas a mano.
- Pantalla de inicio, de derrota y de victoria.
- Sistema de cofres con objetos aleatorios dentro.
- Cinco objetos:
   - Daga.
   - Espada.
   - Lanza.
   - Poción de vida.
   - Llave.
- Sistema de muerte persistente.
- Sistema de contador de enemigos asesinados.
- Un sistema de dinero que se guarda tras finalizar cada partida.
- Sistema de mejora de atributos de personaje. Cuesta oro y se
mejora en el menú. Las mejoras son permanentes para todas
las siguientes partidas. Se podrán mejorar estos atributos:
   - Vida máxima.
   - Daño base.
   - Velocidad base.
- Sistema de base de datos que guardará información del
jugador:
   - nombre.
   - Mejoras realizadas al personaje.
   - Enemigos totales asesinados.

   - Nivel máximo alcanzado.
   - Oro acumulado en caja fuerte.

### 1.2.2 Alcance deseado:
- Todo lo encontrado en alcance mínimo.
- La capacidad de dashear del personaje (realizar un impulso
rápido para esquivar).
- La capacidad de bloquear con ciertos objetos como con el
escudo. Esta capacidad disminuye el daño recibido o lo anulará
por completo.
- Un sistema de estamina, que se gastará al correr o usar el dash
y que se regenerará con el tiempo de manera pasiva.
- El alcance deseado incluye tres personajes jugables diferentes
con tres skins cada uno.
- Nueve niveles distintos, tras completarlos el jugador escapará.
- Treinta modificadores distintos de los cuales se seleccionarán
aleatoriamente dos cada vez que el jugador termine un nivel
para que este elija uno de los dos.
- Ocho tipos de enemigos diferentes:
   - Vagabundos.
   - Esqueletos.
   - Gladiadores.
   - Leones.
   - Guardias reales.
   - Brujas.
   - Ratas.
   - Lorix.
- Dos mini jefes:
   - Mateo Maccarone - Al final del nivel tres.
   - Paolo Papudini - Al final del nivel seis.
- Un jefe llamado Emperador Titus Calderonus al final del nivel
nueve.
- La corona del emperador, un accesorio que el personaje
conseguirá tras derrotar a Titus Calderonus y se guardará para
las siguientes partidas.
- Habilidades especiales por cada personaje (a definir).
- tiendas para comprar objetos.
- Veinte objetos:
   - Daga.
   - Daga oxidada.
   - Espada.
   - Lanza.
   - Arco.
   - Espadón.
   - Machete.
   - Escudo.
   - Flecha.
   - Llave.
   - Tirachinas.
   - Rocas.
   - Pechera de malla.
   - Pechera de bronce.
   - Casco.
   - Poción de vida chica.
   - Poción de vida grande.
   - Bandolera.
   - Mayal.
   - Mazo.
- Agregado al sistema de mejoras de personajes. Cada personaje
tendrá la posibilidad de mejorarse y se suma la posibilidad de
mejorar:
   - Estamina base.
   - Inventario.
   - Tiempo que tarda la estamina en desgastarse.
- Agregado al sistema de base de datos del alcance mínimo, se
añaden:
   - Personajes desbloqueados con sus respectivas mejoras
permanentes.
   - Skins compradas.
   - Cantidad de victorias (coronas del emperador).
- Se agrega otro sistema de base de datos que guarda
información de las partidas, a modo de historial. De cada partida
guarda:
   - Personaje utilizado.
   - Nivel alcanzado.
   - Cantidad de enemigos asesinados.
   - Cantidad de oro conseguido.
   - Armas utilizadas.
   - Enemigo que lo mató.

## 1.3 Temas a investigar:

### 1.3.1 LibGDX:
Este framework nos permitirá crear la parte gráfica de nuestro juego,
por lo que necesitaremos aprender a usarlo, comprender cómo
funciona y manejar correctamente las herramientas que brinda.

### 1.3.2 Tiled:
Este software nos servirá para la creación de los mapas en 2D que se
usarán en el juego. Por lo que será fundamental aprender a usarlo y a
conectarlo con LibGDX.

### 1.3.3 Sprites:
Deberemos investigar cómo es que se usan los sprites para aplicarlos
a nuestro juego, así como buscar Sprites ya existentes que nos
puedan ayudar.

### 1.3.4 Animaciones:
Será fundamental para darle un acabado estético al proyecto que este
tenga animaciones. Deberemos aprender a hacerlas por nuestra
cuenta o bien encontrar un método más fácil para ahorrar tiempo en
ellas.

### 1.3.5 Música y efectos de sonido:
La implementación de una banda sonora o un OST (Original Sound
Track) mejorará la inmersión de nuestro videojuego, así como
agregarle efectos de sonido. Deberemos aprender a hacerlos o, en su
defecto, de dónde conseguirlos, además de cómo implementarlos.

### 1.3.6 Control de versiones con Git y GitHub:
Es fundamental para tener un proyecto más ordenado aprender a
manejar las versiones y las actualizaciones con Git, así como tener
asociado al proyecto un repositorio de GitHub. Esto facilitará la
creación del proyecto así como su posterior corrección.

### 1.3.7 Generación procedural:
Si nuestro propósito es que los niveles se generen al azar a partir de
una base de salas creadas, deberemos aprender cómo funciona la
generación procedural y cómo aplicarla en Java.

### 1.3.8 Aplicación de base de datos local:
Para guardar la información de las partidas jugadas y el oro guardado
en la caja fuerte se necesitará conectar el videojuego con una base de
datos local. Deberemos aprender sobre JDBC para conectar Java con
SQLite.

### 1.3.9 Consultas básicas en SQL:
Es una parte fundamental de SQL aprender cómo funcionan las
consultas y cómo realizarlas. Deberemos investigar sobre el tema para
poder aprovechar nuestra base de datos.

### 1.3.10 Diseño de tablas de base de datos:
Tendremos que aprender a diseñar una base de datos efectiva y no
redundante para que funcione de manera óptima. Tendremos que
diseñar correctamente cada tabla, así como sus relaciones, PKs y
atributos.

### 1.3.11 Herramienta de organización de tareas:
Pensamos en utilizar Notion para organizar las tareas y dividirlas para
mayor eficiencia y un mejor trabajo en equipo. Debemos investigar
cómo funciona y cómo se usa apropiadamente.

# 2- Descripción

## 2.1 Contexto e historia:
El juego transcurre durante el siglo V en lo que hoy es Italia. En el juego el
usuario controla un personaje que fue encarcelado en las catacumbas del
Imperio Romano de Occidente tras una profecía divina que decía que
asesinaría al emperador y traería el fin al imperio.
A lo largo del juego el jugador deberá ingeniárselas para sobrevivir mientras
intenta encontrar la salida de ese lugar. Finalmente llega al centro de las
catacumbas, ubicado en Roma, donde, en el alcance deseado, para escapar
debe enfrentarse al mismísimo emperador. Una vez lo vence, cae el imperio
al no poder aguantar las invasiones barbáricas sin su líder, y el personaje escapa cumpliendo la profecía. En el alcance mínimo el personaje encuentra
una llave para salir de las catacumbas y escapa con éxito.

![alt](https://github.com/felipebeto/Proyecto_final-Roads_to_Rome/blob/main/imagenes/catacumba.jpg)

Referencia visual de la ambientación de las catacumbas romanas. Servirá de
orientación para el diseño de salas, pero habrá libertades creativas. Extraída de una página sobre lugares turísticos en Roma.

URL: https://www.walksinsiderome.com/es/blog/rome-catacombs-tour-explore-underground/

## 2.2 Apartado gráfico:
El juego tendrá una vista estilo top-down (de perspectiva cenital) y tendrá un
estilo de dibujo 2D hecho con pixel art. Los diseños de escenarios, armas y
personajes están fuertemente inspirados en la época y cultura en la que
transcurre, pero con ciertas libertades creativas, por ejemplo en el diseño de
las catacumbas, que serán más grandes y detalladas por motivos estéticos y
de jugabilidad.

![alt](https://github.com/felipebeto/Proyecto_final-Roads_to_Rome/blob/main/imagenes/topdown.jpg)

Referencia visual de la perspectiva top-down que utilizaremos. Extraída de
una serie de assets compartidos por el usuario de Reddit Max_attacks17

URL: https://www.reddit.com/r/PixelArt/comments/16fvgaj/free_assets_top_down_game/?tl=es-419

## 2.3 Jugabilidad:
En el videojuego el jugador controla a un personaje con una barra de vida de
10 PS (puntos de salud) y una barra de energía que se desgastará cuando el
personaje corra y volverá a subir lentamente de manera pasiva. El personaje
posee espacio en su inventario para agarrar hasta dos objetos que se
encontrarán en el piso, en cofres o tras derrotar a un enemigo. Sin embargo
también tiene la opción de pegar con la mano en caso de no tener ningún
arma equipada. El juego se divide en niveles, y cada nivel es una mazmorra,
dividida en salas. En cada sala puede haber recompensas, otros personajes,
tiendas o enemigos, teniendo que derrotar obligatoriamente a estos últimos
para pasar al siguiente nivel. Al matar a todos los enemigos de una sala el
jugador podrá conseguir oro o también al abrir un cofre, ambos métodos
estando sujetos a una probabilidad a definir. Con el oro se puede comprar
armas o demás objetos en tiendas que ocasionalmente aparecerán en las
mazmorras.
Cada vez que el jugador completa un nivel, este deberá decidir entre dos
modificadores dados por el juego sobre cómo seguirá su partida. Las
opciones están compuestas por una ventaja para el jugador y una
desventaja, por ejemplo “tendrás el doble de vida pero caminarás a la mitad
de tu velocidad actual”. Estos cambios no se pueden revertir y deberás cargar
con el peso de tus elecciones.
A lo largo del juego, el jugador irá fortaleciéndose, eligiendo modificadores,
obteniendo nuevas armas, consiguiendo oro y avanzando por las
catacumbas. Si el jugador se pasa el juego, su partida terminará ahí y
conseguirá la corona del emperador, la cual se guardará para todas las
partidas siguientes y se acumulará cada vez que gane de nuevo, guardando
esta cantidad de victorias en la base de datos. Si el jugador muere en alguna
parte del juego, su partida terminará y deberá empezar todo desde cero. No
se guardará su progreso, sus armas ni sus mejoras, pero su oro se guardará
en una caja fuerte.
El oro guardado en la caja fuerte podrá ser usado solamente en el menú, no
durante una partida. Este oro tendrá tres usos principales: podrá desbloquear
personajes nuevos, aparte del predeterminado que el jugador lo tiene desde
siempre y por ende no hace falta comprarlo. También podrá usarse para
mejorar aspectos de algún personaje, como la vida o el daño base. Cada
personaje tendrá su propio menú de mejoras, por lo que al mejorar la vida de
un personaje A, este cambio no se refleja en un personaje B. Por último
puede usarse el dinero para comprar skins de cada personaje (versiones de
personajes con aspecto distinto). Estas skins, a diferencia de los otros dos
usos del oro, son meramente estéticas y no afectan a la jugabilidad. No
tienen su propio menú de mejoras, por lo que si el jugador mejora la vida del
personaje A y luego se compra una skin del personaje A, esa skin tendrá
también la vida mejorada ya que las skins no se comportan como personajes
aparte.
Aclaración: Esta descripción refiere al alcance deseado, varias mecánicas
como la estamina, las tiendas o los bloqueos no pertenecen al alcance
mínimo y por ende podrán no estar en el juego final. Ante cualquier duda en
el 1.2 están ambos alcances para saber a qué versión pertenece cada
mecánica

![alt](https://github.com/felipebeto/Proyecto_final-Roads_to_Rome/blob/main/imagenes/soul.jpg)

Captura del videojuego “Soul Knight”. Es una referencia de cómo serán las
salas, el estilo de combate y los enemigos. Extraída de una reseña sobre el juego en toucharcade.

URL: https://toucharcade.com/2017/03/10/soul-knight-review/

![alt](https://github.com/felipebeto/Proyecto_final-Roads_to_Rome/blob/main/imagenes/shotgunking.png)

Captura del videojuego “Shotgun King”. Servirá como referencia del sistema
de elección con ventajas y desventajas. Extraída de una tienda para comprar el juego.

URL: Comprar Shotgun King: The Final Checkmate Steam PC PS5 PS4 Switch Xbox

## 2.4 Aplicación de base de datos: El videojuego incorporará un
sistema de guardado mediante una base de datos local en SQL. Esta base
de datos guardará información como datos del jugador como el nombre, el oro de la caja fuerte, el total de enemigos asesinados y las mejoras de cada
personaje. También, exclusivamente del alcance deseado, se guardarán
datos de cada partida jugada, a modo de historial, y se guardará por ejemplo
el nivel al que se llegó o la cantidad de enemigos que asesinó en esa partida
específica. Esta base de datos será de utilidad al poder guardar la
información entre ejecuciones del juego, a diferencia de una variable común.
## 2.5 Inspiración: El juego está inspirado en un videojuego para celulares
llamado Soul Knight, que está a su vez inspirado en un juego para PC
llamado Enter the Gungeon. Estos juegos entran en el catálogo de Roguelite,
que es una versión más relajada de un Roguelike. Un Roguelike es un tipo de
juego caracterizado por que la muerte significa perder absolutamente todo tu
progreso. Sin embargo en un Roguelite el jugador conserva algo (en este
caso oro) que le permitirá tener algo de ventaja en sus siguientes partidas.
De esta forma el progreso es real y es más motivador tener una buena
partida. También el hecho de elegir entre dos opciones que te ayudan y te
perjudican a la vez, fue usada en juegos como “Cob Can Move” o “Shotgun
King”.

![alt](https://github.com/felipebeto/Proyecto_final-Roads_to_Rome/blob/main/imagenes/gungeon.jpg)

Captura del videojuego “Enter the Gungeon”. Sirve como referencia de las
salas, el estilo de combate y punto de vista. Extraída de la página oficial de la tienda de PlayStation.

URL: https://store.playstation.com/es-es/concept/216187

## 2.6 Controles: El personaje se moverá en las cuatro direcciones con W,
A, S y D sin importar hacia dónde esté mirando. La dirección hacia la cual
está mirando el personaje se maneja con el mouse, por lo que el personaje
siempre mirará en esa dirección. Con la E se podrá interactuar con objetos
como cofres, agarrar objetos del piso o cambiar el objeto del piso con el que
el jugador tenga en la mano. Con la F se cambiará de objeto entre los dos del
inventario (si el jugador tiene solo uno la F alternará entre ese y tu mano). La

Q permitirá soltar el objeto que el jugador tenga seleccionado sin necesidad
de cambiarlo por otro. El personaje podrá atacar con el clic izquierdo del
mouse, y este atacará hacia la dirección a la que esté mirando. Con la tecla
Control el personaje correrá por un tiempo limitado hasta que se le acabe la
energía. También el mouse se usará para las acciones como elegir las
mejoras al final de cada nivel. Con clic derecho con determinados objetos se
podrá bloquear, reduciendo el daño en un porcentaje o anulando por
completo dependiendo del objeto.

# 3- Tácticas de trabajo

## 3.1- Modo de trabajo: Para lograr un resultado óptimo en el tiempo
deseado vamos a tener que trabajar en conjunto. Dividir las tareas no
significa que uno solo hace lo suyo y desconoce lo demás, hay que evitar eso
y priorizar que todos sepamos todo. Sin embargo no sería efectivo trabajar
los tres sobre lo mismo a la vez, por lo que debemos turnarnos con el fin de
abarcar más tiempo y aprovechar el hecho de que seamos tres. Debido a
esto cuando alguno no pueda por algún motivo no será problema ya que
habrá dos personas para cubrirlo. Esta forma de trabajo se complementará
con GitHub ya que nos permite enviar comentarios con las diferentes
versiones, lo que nos puede ayudar a poner en contexto al otro de qué es lo
que cambió de una versión a otra y favorece la comunicación.
## 3.2- División de tareas: Sumado a lo anteriormente dicho, habrán
tareas menores específicas de cada uno, esto para ahorrar tiempo. Si bien
todos tendremos el apoyo de todos, y estas divisiones pueden variar, será
más cómodo dividirnos de la siguiente manera:
### 3.2.1- Agustín Passerini:
Encargado principalmente de los escenarios. Investigará e
implementará la generación procedural al juego. Diseñará los distintos
escenarios y tendrá un gran impacto en la continuidad del juego.
También se encargará de los cofres y los distintos objetos, así como
del funcionamiento de los mismos.
### 3.2.2- Luis Castellanos:
Principal encargado del estilo Roguelite, al ser el encargado del
sistema monetario y de la muerte persistente. Además de esto se
encargará de la base de datos, del diseño de la misma y de los datos
que guarda, y el OST.
### 3.2.3- Felipe Camps:
Se encargará de los assets y el diseño de personajes, así como
también las animaciones de los mismos. Esto incluye tanto al
personaje jugable como a los enemigos. También se encargará del
sistema de movimiento y de combate. Por último será encargado de
las estadísticas del personaje y el sistema de mejora de las mismas
## 3.3- Etapas: Para organizar el desarrollo del videojuego, el proyecto se
dividirá en varias etapas. Cada una tendrá objetivos específicos que
permitirán avanzar de manera ordenada y facilitarán la detección y corrección
de errores.
### 3.3.1 Investigación y planificación:
Esta etapa incluye la investigación sobre LibGDX, SQLite, Git/GitHub, Tiled y
generación procedural entre otros detallados anteriormente. Prepararemos la
organización del equipo mediante Notion. También terminaremos de pulir el
diseño inicial de la historia, mecánicas y estructura del juego.
### 3.3.2 Desarrollo de la base del proyecto:
Pasando con la creación del proyecto en sí, en esta etapa configuraremos el
entorno de desarrollo, crearemos el proyecto en LibGDX. Crearemos el
personaje principal y su sistema de movimiento, crearemos la cámara y nos
enfocaríamos en el renderizado del mapa y manejo de sprites.
### 3.3.3 Implementación de las mecánicas principales:
Con la base del juego hecha, en esta etapa apuntaremos a cumplir con los
requisitos mínimos en cuestión de jugabilidad. Implementaremos los sistemas
de vida y combate, el de inventario, agregaríamos enemigos básicos, objetos,
cofres y recompensas. Además apuntaríamos a implementar la generación
procedural de las mazmorras.
### 3.3.4 Sistemas complementarios:
En esta etapa nos enfocaremos en los detalles complementarios del juego,
cosas externas a la jugabilidad para alcanzar los demás requisitos mínimos y
llegar a tener un juego bien hecho. Incluiríamos la integración de la base de
datos SQLite para guardar partidas, las pantallas de inicio, victoria y derrota,
el sistema de modificadores, la música y los efectos de sonido.

### 3.3.5 Funcionalidades del alcance deseado:
Una vez finalizado el alcance mínimo, se implementarán las funciones
adicionales si el tiempo lo permite, entre ellas están los nuevos personajes y
sus respectivas skins, la habilidad del dash y sistema de estamina, un
sistema de bloqueo, las tiendas y el sistema monetario, los mini jefes, el jefe
final y el sistema de progreso permanente. Además agregaríamos,
nuevamente si el tiempo lo permite, más enemigos, armas, modificadores y
niveles.
### 3.4- Criterios y decisiones: Como criterio para decidir si un aspecto
debe entrar en el alcance mínimo o lo dejamos para el alcance deseado
evaluamos la complejidad y la cantidad del mismo. Por ejemplo, no es lo
mismo diseñar un personaje jugable que diseñar tres, puesto que cada uno
deberá tener diferentes habilidades y skins. También influye la importancia
del mismo, un nivel no es fácil, pero es necesario que haya más de uno para
poder utilizar la mecánica del sistema de elección. A su vez, un objeto no es
algo extremadamente difícil de hacer, sin embargo hacer veinte, con
mecánicas diferentes y usos completamente distintos puede llegar a
complicarse más. Por último, también priorizamos hacer un juego funcional y
medianamente atractivo, sin resignar nuestras ideas.

# 4- Aportes

## 4.1 Mecánica de decisiones:
El juego, como ya se mencionó, estará inspirado en Roguelites como Soul
Knight. Sin embargo, el eje central del juego estará en elegir, de ahí el
nombre ya que además de que el juego termina al llegar a Roma, referencia
el dicho de que todos los caminos llevan a Roma. De esta forma el jugador
puede elegir su propio camino, pero siempre buscando llegar al final del
juego. Soul Knight cuenta con una mecánica similar que permite elegir una
mejora cada ciertos niveles, pero decidimos llevarla más allá para que cada
elección tenga un peso mayor y haya momentos en los que lejos de elegir la
mejor opción el usuario deba elegir la menos mala.

## 4.2 Ambientación romana:
También aportamos la ambientación romana del siglo V, de esta manera
concuerda con la época. La ambientación se basaría en los escenarios, las
armas, los personajes, etc.

## 4.3 Diferenciación al Roguelike:
Nuestro videojuego tendrá un sistema de progresión más allá de las partidas
que se aleja del Roguelike clásico y se acerca más a un Roguelite. Este
sistema consta de la progresión del personaje al mejorar sus estadísticas
para progresar tras haber jugado varias partidas y haber conseguido el oro
suficiente.