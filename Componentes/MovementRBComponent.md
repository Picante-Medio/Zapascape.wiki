# Descripción

Componente diseñado para almacenar la información necesaria para desplazar una entidad mediante RigidBody.

# Implementación

```cpp
HCOMPONENT(MovementRBComponent)

    // Dirección de desplazamiento de la entidad
    HUGO::Vector3 direction = HUGO::Vector3(0.0f);

    // fuerza aplicada
    DEFAULT_SERIALIZED_MEMBER(float, force, 25.0f);
END_HCOMPONENT()
```