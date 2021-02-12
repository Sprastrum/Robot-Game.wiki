# Laboratorio #2
 ### Diagrama de Clases - Versión 0.0.1 - Final
  ![Diagrama-0.0.1](https://github.com/Sprastrum/Robot-Game/blob/main/Imagenes/Diagrama-0.0.1.png?raw=true)

 ### Diagrama de Clases - Versión 0.0.6 - Alpha
  ![Diagrama-0.0.6](https://github.com/Sprastrum/Robot-Game/blob/main/Imagenes/Diagrama-0.0.6.png?raw=true)

 ### Nuevos Métodos
 - Con el método `robotMovement` tenía claro que para que un actor se moviese tenía que ser una condicional cuando se oprimiera el botón seleccionado para el movimiento, siendo las flechas y WASD las más prometedoras. Usando setLocation(getX(), getY()) podía hacer que se moviese sumandole números, dependiendo de la velocidad. Otro inconveniente fue pensar en un modo para dos jugadores, como idea principal era poner que el método pidiera cuatro String's para el movimiento en el orden (String right, String left, String up, String down), así para el primer jugador utiliza las flechas, y para el segundo el WASD.
 - Con el método `detectWallCollision` tuve problemas, inicialmente pensé en dos formas de hacer que funcionara con una condicional. Cuando se detectara, borrar al objeto y dibujarlo en la posición inicial, o transportarlo directamente al punto de inicio. Elegí la segunda. Tuve algún inconveniente de como hacer para la teletransportación, pero utilizando SetLocation() con constantes privadas Xi y Yi siendo las posiciones iniciales lo solucione. Con el sonido no tuve inconvenientes. 
 - Con el método `detectBlockCollision` con el sistema ya elegido solo fue copiar y pegar, solo cambiando la clase que debe detectar.
 - Con el método `detectHome` era el mismo procedimiento anterior, pero cambiando la clase y el archivo de sonido.
 - Con el método `eatPizza` era casi igual, solo que esta vez desaparecía la clase Pizza, el archivo de sonido cambiaba y no se teletransportaba al Robot.
 
 ### Diagrama de Clases - Versión 0.0.6 - Beta
  ![Diagrama-0.0.6-Final](https://github.com/Sprastrum/Robot-Game/blob/main/Imagenes/Diagrama-0.0.6-Final.png?raw=true)

 ### Evidencia
 - ![Juego en Curso](https://github.com/Sprastrum/Robot-Game/blob/main/Imagenes/Robot_Game-0.0.6.jpeg?raw=true)

 - [Video del juego](https://youtu.be/p55pONHoBcI)