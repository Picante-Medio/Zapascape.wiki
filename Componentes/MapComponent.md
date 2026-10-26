# Descripción
Almacena la configuración y los datos del mapa. Incluye las dimensiones del mapa, el tamaño de las celdas, el número de salas, el prefab utilizado para generar las paredes y la distribución de las casillas.

# Implementación
```cpp
enum class TileType {
    Undefined = -1, // Casilla sin definir
    Empty = 0,      // Casilla vacía
    Wall = 1,       // Casilla ocupada por una pared
    Start = 2,      // Casilla inicial (Puerta)
    End = 3         // Casilla final (No hay)
};

HCOMPONENT(MapComponent)

private:
    // Tamaño de cada celda de la cuadrícula
    DEFAULT_SERIALIZED_MEMBER(float, gridSize, 1.0f);

    // Número de salas que tendrá el mapa
    DEFAULT_SERIALIZED_MEMBER(HUGO::Int, numberOfRooms, 1);

public:
    // Matriz que almacena la distribución del mapa
    std::vector<std::vector<int>> mapData;

    // Prefab utilizado para generar las paredes
    SERIALIZED_MEMBER(std::string, wallPrefab);

    // Anchura del mapa (en celdas)
    SERIALIZED_MEMBER(HUGO::Int, mapWidth);

    // Altura del mapa (en celdas)
    SERIALIZED_MEMBER(HUGO::Int, mapHeight);

    // Número de rituales que se generarán en el mapa
    DEFAULT_SERIALIZED_MEMBER(HUGO::Int, numRituals, 2);

    // Getter que devuelve el tamaño de las celdas de la cuadrícula
    float getGridSize() const {
        return gridSize;
    }

    // Getter que devuelve el número de salas del mapa
    HUGO::Int getNumberOfRooms() const {
        return numberOfRooms;
    }

END_HCOMPONENT()
```