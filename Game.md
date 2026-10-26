# Descripción
Sistemas encargados de gestionar los principales elementos del juego.
# Sistemas
- `TimeSystem:` Sistema encargado de gestionar el tiempo de juego. Actualiza el `TimeComponent` con el tiempo total de la partida y el tiempo que el jugador permanece inmóvil.
    - Cambia de escena cuando supera al tiempo máximo de la partida.
    - Al superar el tiempo máximo de que el jugador puede mantener parado, modifica el comportamiento de movimiento de Beastie.
- `HUDSystem:` Actualiza los elementos de la interfaz de usuario.
