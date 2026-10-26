# Descripción

Almacena la configuración y el estado de un ritual. Incluye la entidad asociada para indicar el control (*no usado*), el sonido que se reproduce al activarlo, su estado actual y los parámetros de volumen utilizados durante su reproducción.

# Implementación

```cpp
HCOMPONENT(RitualComponent)

    // Entidad asociada al ritual (no usada)
    EntityID associatedCubo = -1;

    // Sonido que se reproduce al activar el ritual
    DEFAULT_SERIALIZED_MEMBER(std::string, ritualActivateSound, "");

    // Indica si el ritual está activo
    bool isActive = true;

    // Volumen de reproducción del sonido 3D
    DEFAULT_SERIALIZED_MEMBER(float, volume3D, 0.7f);

    // Volumen del sonido al desactivar el ritual
    DEFAULT_SERIALIZED_MEMBER(float, volumeDeactivate, 0.8f);

END_HCOMPONENT()
```