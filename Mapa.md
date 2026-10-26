# Descripción
Sistemas que manejan la creación y gestión de los elementos del escenario.
# Sistemas
- `MapSystem:` Genera el mapa de forma procedural e instancia los elementos del escenario en posiciones válidas: el jugador, Beastie y los rituales.

- `MarkSystem:` Gestiona las marcas colocadas por el jugador. Crea al inicio el número de marcas definidas en `MarkComponent`. Al pulsar la tecla correspondiente, `Tecla E`, coloca una marca en la posición actual del jugador.

- `RitualSystem:` Gestiona los rituales. Permite desactivar rituales cuando el jugador se encuentra a una distancia determinada y pulsa la tecla **E**. Cuando todos los rituales han sido desactivados, activa la puerta final que permite completar el juego.
