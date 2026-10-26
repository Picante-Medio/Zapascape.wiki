*No usado*

# Descripción

Componente diseñado para almacenar la información necesaria para desplazar una entidad mediante transform. Su uso estaba previsto para controlar el movimiento durante las cinemáticas, aunque finalmente no se utilizó en la implementación final del proyecto.

# Implementación

```cpp
HCOMPONENT(MovementComponent)

    // Dirección de desplazamiento de la entidad
    HUGO::Vector3 direction = HUGO::Vector3(0.0f);

    // Velocidad de desplazamiento
    DEFAULT_SERIALIZED_MEMBER(float, speed, 1.0f);

END_HCOMPONENT()
```