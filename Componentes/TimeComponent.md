# Descripción

Almacena la información necesaria para gestionar los temporizadores de la partida. Incluye el tiempo restante de juego, el tiempo de detención, los tiempos máximos configurables y el estado de la alerta por tiempo.

# Implementación

```cpp
HCOMPONENT(TimeComponent)

public:

    // Tiempo restante de la partida
    uint32_t remainingGameTime = 0;

    // Tiempo restante durante la detención del tiempo
    uint32_t remainingStopTime = 0;

    // Duración máxima de la partida
    DEFAULT_SERIALIZED_MEMBER(HUGO::Int, maxGameTime, 120);

    // Duración máxima de la detención del tiempo
    DEFAULT_SERIALIZED_MEMBER(HUGO::Int, maxStopTime, 10);

    // Indica si la alerta por poco tiempo restante está activa
    bool alert = false;

END_HCOMPONENT()
```
