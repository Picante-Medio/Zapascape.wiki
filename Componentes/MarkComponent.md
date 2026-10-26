# Descripción
Almacena la información necesaria para gestionar un contador de marcas, incluyendo el número máximo permitido y la cantidad actual.

# Implementación
```cpp
HCOMPONENT(MarkComponent)

    // Número máximo de marcas permitidas
    DEFAULT_SERIALIZED_MEMBER(HUGO::Int, maxNum, 10);

    // Número actual de marcas
    HUGO::Int currentNum = 0;

END_HCOMPONENT()
```