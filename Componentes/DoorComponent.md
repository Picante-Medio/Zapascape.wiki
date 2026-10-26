# Descripción
Almacena la configuración de una puerta, indicando si puede interactuarse con ella.

# Implementación
```cpp
HCOMPONENT(DoorComponent)
    // Flag que controla si la puerta es interactiva
    bool isInteractive = false;
    // No usado
    EntityID associatedCubo;
END_HCOMPONENT()
```
