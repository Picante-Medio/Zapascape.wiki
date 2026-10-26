# Descripción
Almacena el estado y los parámetros que controlan el comportamiento de la IA del Beastie. Incluye la configuración del movimiento, los rangos de detección, la deambulación y diversas variables internas utilizadas durante su ejecución.

# Implementación
```cpp
HCOMPONENT(BeastieComponent)

    // Todos los posibles estados de Beastie
    enum BeastieState{
        STOP,    // permanece detenida
        PURSUE,  // persigue al jugador
        WANDER   // merodea aleatoriamente
    };

    // Estado actual de Beastie
    BeastieState currentState = BeastieState::STOP;

    // Fuerza de movimiento normal
    DEFAULT_SERIALIZED_MEMBER(float, normalForce, 20.0f);

    // Fuerza de movimiento rápido
    DEFAULT_SERIALIZED_MEMBER(float, fastForce, 30.0f);

    // Fuerza de movimiento lento
    DEFAULT_SERIALIZED_MEMBER(float, slowForce, 2.0f);

    // Distancia mínima para empezar a perseguir al jugador
    DEFAULT_SERIALIZED_MEMBER(float, minRange, 6.0f);

    // Distancia máxima de detección del objetivo
    DEFAULT_SERIALIZED_MEMBER(float, maxRange, 10.0f);

    // Indica si se está realizando un movimiento rápido
    bool isFastMove = false;

    // Indica si se está realizando un movimiento lento
    bool isSlowMove = false;

    // Tiempo entre cambios de dirección (segundos)
    float changeDirTime = 4.0f;

    // Tiempo restante para el respawn (segundos)
    float currentSpawnDelay = 6.0f;

    // Dirección hacia la que desea desplazarse
    HUGO::Vector3 desiredDirection = HUGO::Vector3(0.0f);

    // Dirección utilizada durante el merodeo
    HUGO::Vector3 wanderDirection = HUGO::Vector3(0.0f);

    // Tiempo transcurrido desde el último cambio de dirección
    float wanderTime = 0.0f;

    // Intervalo entre cambios de dirección al deambular (segundos)
    DEFAULT_SERIALIZED_MEMBER(float, wanderInterval, 2.0f);

    // Indica si la IA está habilitada
    bool aiEnabled = false;

END_HCOMPONENT()
```
