Aquí abra información sobre los cambios de la versiones de Robot Game y algunas cosas más!

Robot Game Versión 0.0.6
 - Creación de la subclase de Robot: Player1 y Player2, estos heredan todas las acciones de su clase madre Robot. ¡Ahora se podrá jugar de a dos jugadores!
 - Edición del método `ConstantRotation` de la clase Block:

`ConstantRotation: Método de la subclase de Actor: Block:`

`Tipo: Void - Método: ConstantRotation(); - Descripción: Rota al actor 2 grados constantemente.`


 - Creación del método `robotMovement` de la clase Robot:

`robotMovement: Método de la subclase de Actor: Robot:`

`Tipo: Void - Método: robotMovement(String, String, String, String); - Descripción: Mueve al actor 3 pixeles a la dirección seleccionada. - 
Parámetros: String right, String left, String up, String down.`


 - Creación del método `detectWallCollision` de la clase Robot

`detectWallCollision: Método de la subclase de Actor: Robot:`

`Tipo: Void - Método: detectWallCollision(); - Descripción: Detecta la colisión entre la clase Robot y la clase Wall, al ser verdadero envía al robot a su posición inicial y reproduce el sonido "hurt.mp3".`


 - Creación del método `detectBlockCollision` de la clase Robot

`detectBlockCollision: Método de la subclase de Actor: Robot:`

`Tipo: Void - Método: detectBlockCollision(); - Descripción: Detecta la colisión entre la clase Robot y la clase Block, al ser verdadero envía al robot a su posición inicial y reproduce el sonido "hurt.mp3".`


 - Creación del método `detectHome` de la clase Robot

`detectHome: Método de la subclase de Actor: Robot:`

`Tipo: Void - Método: detectHome(); - Descripción: Detecta la colisión entre la clase Robot y la clase Home, al ser verdadero envía al robot a su posición inicial y reproduce el sonido "yipee.mp3".`


 - Creación del método `eatPizza` de la clase Robot

`eatPizza: Método de la subclase de Actor: Robot:`

`Tipo: Void - Método: eatPizza(); - Descripción: Detecta la colisión entre la clase Robot y la clase Pizza, al ser verdadero remueve el objeto de la clase Pizza del escenario y reproduce el sonido "eat.mp3".`




----


Robot Game Versión 0.0.1:
 - Creación de actores como: Pizza, Wall, Block, Robot, Home y ScorePanel.
 - Creación de un nuevo mundo: RobotWorld
 - Creación de un método nuevo para la clase Block, llamado _ConstantRotation_.

`ConstantRotation:` Método de la subclase de Actor: Block:

Tipo: Void - Método: ConstantRotation(); - Descripción: Rota al actor 1 grado cada vez que el contador llegue a 1000.
 - Creación de un método nuevo para la clase RobotWorld, llamado preparesScenario.

`preparesScenario:` Método de la subclase World: RobotWorld:

Tipo: Void - Método: prepareScenario(); - Descripción: Prepara a los actores del mundo.