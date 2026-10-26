# Descripción
Sistemas se encargan de gestionar los distintos menús y transiciones entre escenas del juego.
# Sistemas
- `InstantiateButtonSystem:` Sistema responsable de crear los botones de la interfaz principal, incluyendo:
    - Botón para iniciar la partida.
    - Botón para salir del juego.

- `IntroToGameSystem:` Inicializa las animaciones de Beastie y Tux en el menú de principal.
- `DefeatSceneSystem:` Inicializa la animación del Beastie en el menú de derrota.
- `VictorySceneSystem:` Inicializa la animación de Tux en el menú de victoria.