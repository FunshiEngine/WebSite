---
clave: funshiengine-hub
nombre: Funshi Hub
lema: Launcher y administrador de versiones del motor y sus apps
rol: Lanzador
estado: experimental
stack:
  - Kotlin
  - Compose Desktop
  - Material 3
  - kotlinx.serialization
  - C++17
  - Gradle
repositorio: https://github.com/FunshiEngine/FunshiEngineHub
licencia: Apache-2.0
color: '#e08a5f'
orden: 10
aspectos:
  - "Instala, elige y actualiza versiones del motor desde sus releases de GitHub."
  - "Instala también FunshiEngineAI, FunshiEngineMCP, FunshiEngineCLI y FunshiEngineAssets."
  - "Cada versión tiene su propia carpeta de datos y los proyectos pasan de una a otra."
  - "Un lanzador nativo abre la versión elegida sin pasar por el Hub."
---

## Qué es

`Funshi Hub` es el **launcher** del ecosistema: una aplicación de escritorio
para instalar, elegir y editar versiones de
[FunshiEngineGL](/proyectos/funshiengine-opengl/) junto con las apps que lo
acompañan, y abrir el motor con la versión elegida.

Las versiones del motor y de las apps salen de sus releases de GitHub.

## Qué aporta

- **Secciones**: Main (la versión elegida, sus dependencias y el botón para
  abrir el motor), Learn (guías y documentación), Web (novedades), Installs
  (versiones del motor y sus apps), Workshop y Community.
- **Versiones separadas**: cada versión instalada tiene su propia carpeta de
  datos, y los proyectos se pueden pasar de una versión a otra.
- **Lanzador nativo**: el ejecutable `FunshiEngine`, escrito en C++17, arranca
  la versión elegida en el Hub sin abrir el Hub.
