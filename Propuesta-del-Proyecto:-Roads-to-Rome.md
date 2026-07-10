# Propuesta del Proyecto: **Roads to Rome**
Alumnos: Luis Castellanos, Agustín Passerini, Felipe Camps Palacios

## **Introducción**
El proyecto se trata de un videojuego estilo **Roguelite** ambientado en la época del Imperio Romano de Occidente. En este juego el jugador controlará a un personaje que fue encarcelado en las catacumbas por una profecía divina y deberá encontrar la manera de escapar. La jugabilidad estará basada en una serie de mazmorras compuestas por salas con enemigos que el jugador deberá derrotar, tras lo cual estos soltarán objetos y oro.

### **Objetivo**
El objetivo del proyecto será crear un videojuego funcional de exploración, combate y aventura, hecho en 2D con una vista **top-down** o cenital y con estética pixel art para PC, utilizando Java 8 (actualización 481) y el framework LibGDX (versión 1.14.2). También usaremos una base de datos con SQLite.
Se espera que mediante este proyecto se adquieran habilidades de investigación, organización en grupo y programación orientada a objetos, además de desarrollar la creatividad y ejercitar la resolución de problemas aplicada a un proyecto real.


## **Descripción**
### **Historia**
El juego transcurre durante el siglo V en lo que hoy es Italia. El usuario controla a un personaje encarcelado en las catacumbas del Imperio Romano de Occidente tras una profecía divina que decía que asesinaría al emperador y traería el fin del imperio.

A lo largo del juego, el jugador deberá ingeniárselas para sobrevivir mientras intenta encontrar la salida. Finalmente llega al centro de las catacumbas, en Roma, donde debe enfrentarse al emperador para escapar. Una vez lo vence, el imperio cae al no poder resistir las invasiones bárbaras sin su líder, y el personaje escapa cumpliendo la profecía.

### **Apartado gráfico**
El juego tendrá una vista top-down (perspectiva cenital) y un estilo 2D hecho con pixel art. Los diseños de escenarios, armas y personajes están fuertemente inspirados en la época y cultura en la que transcurre, con ciertas libertades creativas (por ejemplo, catacumbas más grandes y detalladas por motivos estéticos y de jugabilidad).

### **Jugabilidad**
El jugador controla a un personaje con una barra de vida de 10 PS (puntos de salud) y una barra de energía que se desgasta al correr y se regenera pasivamente. El inventario tiene espacio para 2 objetos encontrados en el piso, cofres o al derrotar enemigos, además de la opción de pegar con la mano.

El juego se divide en niveles, cada uno una mazmorra dividida en salas, con recompensas, personajes, tiendas o enemigos. Es obligatorio derrotar a los enemigos de una sala para avanzar; al hacerlo (o al abrir cofres) se puede obtener oro, sujeto a probabilidad. Con el oro se compran armas y objetos en tiendas que aparecen ocasionalmente.

Al completar cada nivel, el jugador elige entre dos modificadores (una ventaja y una desventaja cada uno, por ejemplo "tendrás el doble de vida pero caminarás a la mitad de tu velocidad actual"). Estos cambios son irreversibles.

Si el jugador termina el juego, obtiene la corona del emperador (acumulable en partidas sucesivas). Si muere, la partida termina y debe empezar desde cero: no se guarda el progreso, las armas ni las mejoras, pero el oro se guarda en una caja fuerte. Este oro no se puede usar en la partida en curso, pero se acumula para comprar skins (sin efecto en el gameplay) y para mejorar capacidades permanentes del personaje, como la vida.

### **Inspiración**
El juego está inspirado en Soul Knight, un videojuego para celulares que a su vez está inspirado en Enter the Gungeon (PC). Ambos pertenecen al género Roguelite, una versión más flexible del Roguelike (donde la muerte implica perder todo el progreso). En un Roguelite el jugador conserva algo (en este caso, oro) que le da cierta ventaja en partidas futuras, haciendo el progreso más real y motivador.

La mecánica de elegir entre dos opciones que ayudan y perjudican a la vez fue tomada de juegos como "Cobb can move" y "Shotgun King".

### **Controles**
W A S D: Movimiento (4 direcciones)
Mouse: Dirección hacia la que mira el personaje, elegir modificadores / acciones de menú
E: Interactuar (cofres, agarrar/cambiar objetos del piso)
F: Cambiar de objeto (entre los 2 del inventario o la mano)
Q: Soltar el objeto de la mano
Clic izquierdo: Atacar (hacia donde mira el personaje)
Clic derecho: Bloquear con objetos que lo permiten	
Ctrl: Correr (hasta agotar energía)

## **Aportes**
El juego está inspirado en roguelites como Soul Knight, pero su eje central está en elegir — de ahí el nombre, ya que además de que el juego termina al llegar a Roma, hace referencia al dicho de que "todos los caminos llevan a Roma". El jugador puede elegir su propio camino, siempre buscando llegar al final del juego. Soul Knight cuenta con una mecánica similar (elegir una mejora cada ciertos niveles), pero la llevamos más allá para que cada elección tenga mayor peso, generando momentos en los que el jugador debe elegir la opción menos mala en vez de la mejor.
También aportamos la ambientación romana del siglo V, reflejada en los escenarios, las armas y los personajes.
