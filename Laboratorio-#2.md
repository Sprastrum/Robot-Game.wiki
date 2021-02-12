# Laboratorio #2
 ### Diagrama de Clases - Versión 0.0.1
  ![Diagrama-0.0.1](https://github.com/Sprastrum/Robot-Game/blob/main/Imagenes/Diagrama-0.0.1.png?raw=true)

 ### Diagrama de Clases - Versión 0.0.6
  ![Diagrama-0.0.6](https://github.com/Sprastrum/Robot-Game/blob/main/Imagenes/Diagrama-0.0.6.png?raw=true)

 ### Nuevos Métodos
 - Empezando con el método `robotMovement` tenía claro que para que un actor se moviese tenía que ser una condicional cuando se oprimiera el botón seleccionado para el movimiento, siendo las flechas y WASD las más prometedoras.
 - Con el método `detectWallCollision` tuve problemas, inicialmente pensé en dos formas de hacer que funcionara con una condicional. Cuando se detectara, borrar al objeto y dibujarlo en la posición inicial, o transportarlo directamente al punto de inicio. Elegí la segunda. Con el sonido no tuve inconvenientes.
 - Con el método `detectBlockCollision` con el sistema ya elegido solo fue copiar y pegar, solo cambiando la clase que debe detectar.
 - Con el método `detectHome` era el mismo procedimiento anterior, pero cambiando la clase y el archivo de sonido.
 - Con el método `eatPizza` era casi igual, solo que esta vez desaparecía la clase Pizza, el archivo de sonido cambiaba y no se teletransportaba al Robot.

 ### Evidencia
[Video del juego](https://youtu.be/p55pONHoBcI)