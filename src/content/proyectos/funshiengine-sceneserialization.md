---
clave: funshiengine-sceneserialization
nombre: FunshiEngineSceneSerialization
lema: El formato de escena del motor, en una biblioteca sin runtime
rol: Biblioteca
estado: activo
stack:
  - C++17
  - CMake
  - nlohmann/json
repositorio: https://github.com/FunshiEngine/FunshiEngineSceneSerialization
version: 0.0.02
licencia: Apache-2.0
color: '#8fbf72'
orden: 8
aspectos:
  - "Lee y escribe las escenas byte a byte como el motor."
  - "Sin OpenGL, física, audio ni carga de mallas."
  - "19 componentes editables, Canvas incluido; el resto se conserva sin tocar."
  - "Índice de escenas para proyectos con varias escenas."
  - "Un objeto ilegible no impide cargar el resto de la escena."
  - "Conversión a JSON con las mismas claves que la CLI."
---

## Qué es

`FunshiEngineSceneSerialization` es la biblioteca que **lee y escribe el formato
de escena** de FunshiEngine sin nada de runtime: el índice de objetos, un
binario por objeto, el manifiesto de assets, los `.prefab` y la marca de cambios
sin guardar del editor.

Existe para que el formato viva en un solo lugar. La usan
[FunshiEngineGL](/proyectos/funshiengine-opengl/) y
[FunshiEngineMCP](/proyectos/funshiengine-mcp/).

## Qué aporta

- **19 componentes** que se pueden leer y editar: `Transform`, `Color`, `Model`,
  `Material`, `SpriteRenderer`, `CameraComponent`, `Light`, `AudioSource`,
  `RigidBody`, `CubeCollider`, `EsfereCollider`, `Script` con sus campos
  `SerializeField`, `PropiedadesEscena` y los del Canvas (`Canvas`,
  `RectTransformUI`, `ImagenUI`, `PanelUI`, `TextoUI` y `BotonUI`).
- **Varias escenas por proyecto**: lee y escribe el índice de escenas que usa
  el editor, con un id fijo y un nombre único por escena.
- **Cargar y guardar nunca pierde datos**: los componentes que no conoce se
  guardan como un bloque de bytes sin tocar.
- **Probada contra el motor real**: la CI genera escenas con FunshiEngineGL y
  comprueba que la biblioteca las lee y las reescribe con los mismos bytes.

## Uso

```cmake
include(FetchContent)
FetchContent_Declare(funshi_escena
    GIT_REPOSITORY https://github.com/FunshiEngine/funshienginesceneserialization.git
    GIT_TAG v0.0.02)
FetchContent_MakeAvailable(funshi_escena)
target_link_libraries(mi_programa PRIVATE funshi::escena)
```
