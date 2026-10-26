# Descripción
Structs que heredan de la clase `HUGO::Message` y que los sistemas emplean para comunicarse entre ellos.

# Mensajes

* `ChangeGameMessage`: Contiene la escena de juego a la que debe realizarse la transición. Es utilizado por `InstantiateButtonSystem` para solicitar un cambio de escena.

* `DeactivateRitualMessage`: Contiene el texto con el número de rituales desactivados y el progreso alcanzado. Es utilizado por `RitualSystem` para notificar el progreso de la partida y mostrar dicha información en la consola.

