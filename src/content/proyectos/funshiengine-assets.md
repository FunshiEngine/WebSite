---
clave: funshiengine-assets
nombre: FunshiEngineAssets
lema: Generación e inspección de assets, sin depender del motor
rol: Biblioteca
estado: activo
stack:
  - C++17
  - CMake
  - miniz
  - stb_image
  - nlohmann/json
repositorio: https://github.com/FunshiEngine/FunshiEngineAssets
version: 0.2.0
licencia: Apache-2.0
color: '#d1b45c'
orden: 7
aspectos:
  - "Imágenes PNG, texturas procedurales, paquetes PBR y cubemaps de Skybox."
  - "Motor de pixel art determinista: paletas, cuantización y tilesets autotile."
  - "Mallas .obj paramétricas y terrenos con erosión térmica e hidráulica."
  - "Efectos de sonido WAV y síntesis musical multipista."
  - "Biblioteca estática y ejecutable FunshiAssets con contrato JSON."
---

## Qué es

`FunshiEngineAssets` centraliza la **generación e inspección de recursos** del
ecosistema: imágenes 2D en PNG, pixel art, texturas procedurales y paquetes
PBR, cubemaps de Skybox, mallas 3D en `.obj`, terrenos procedurales (`.ftern`),
efectos de sonido WAV y música.

No depende de OpenGL, GLFW, ImGui, Assimp ni Bullet: sus dependencias mínimas
vienen incluidas en el repositorio. Por eso la pueden enlazar el motor, la CLI y
el servidor MCP sin arrastrar nada gráfico.

## Qué aporta

- **Una sola implementación** de los generadores: los comandos `asset.*` de
  [FunshiEngineCLI](/proyectos/funshiengine-cli/) y las herramientas de assets de
  [FunshiEngineMCP](/proyectos/funshiengine-mcp/) usan esta biblioteca.
- **Ejecutable propio** (`FunshiAssets`) con el mismo contrato JSON que la CLI,
  y un modo persistente `--serve-jsonl`.
- **Puente opcional con la IA**: con `FUNSHI_ASSETS_ENABLE_AI=ON` puede pedirle
  sprites a [FunshiEngineAI](/proyectos/funshiengine-ai/).

## Ejemplo

```bash
echo '{"command":"mesh.create","args":{"output":"/tmp/caja.obj","primitive":"box","size":[2,1,2],"overwrite":true}}' \
  | FunshiAssets --request
```
