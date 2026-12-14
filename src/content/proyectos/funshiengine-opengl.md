---
clave: funshiengine-opengl
nombre: FunshiEngineGL
lema: Motor y editor de juegos en tiempo real sobre OpenGL 3.3 Core
rol: Motor
estado: activo
stack:
  - C++17
  - OpenGL 3.3
  - Dear ImGui
  - ImGuizmo
  - Bullet Physics
  - Assimp
  - CMake
repositorio: https://github.com/FunshiEngine/FunshiEngineOpenGL
version: 0.6.32
licencia: Apache-2.0
color: '#e29a3c'
orden: 2
aspectos:
  - "Editor completo con jerarquía, inspector, gizmos, consola con filtros y varias escenas por proyecto."
  - "Scripts en C++, Java, Rust y Kotlin con recarga en caliente, tareas en segundo plano, red y cambio de escena."
  - "Interfaz de juego nativa con Canvas en pantalla, delante de una cámara o dentro del mundo."
  - "Exportación a ejecutable de escritorio y a Android (OpenGL ES 3.0), con todas las escenas del proyecto."
  - "Terreno, animación esquelética, partículas, Input Actions y multijugador UDP."
  - "Interfaz en seis idiomas e instaladores para Linux y Windows."
---

## Qué es

`FunshiEngineGL` es el **motor y editor de juegos en tiempo real** de la
organización: un ejecutable de C++17 que combina ventana y contexto OpenGL
3.3 *core* vía GLFW, una interfaz de editor con Dear ImGui e ImGuizmo, simulación
física con Bullet, carga de modelos con Assimp y un sistema de scripts dinámicos
con recarga en caliente.

Es la implementación de referencia del contrato de render: el mismo motor que
`FunshiEngineCore` define, resuelto aquí sobre OpenGL.

## Qué aporta

- Un único pipeline moderno: los modelos se dibujan con `MeshRenderer`
  (VBO/VAO + shaders) y las líneas con un batch en GPU. No queda modo inmediato
  ni estado fijo.
- Ciclo de vida completo de proyecto: crear, abrir, guardar, renombrar,
  eliminar y **exportar** un juego standalone sin código de editor, para
  escritorio o como proyecto Android.
- **Varias escenas por proyecto**: se crean, duplican y renombran desde el
  editor, los scripts cambian de escena durante el juego y la exportación las
  lleva todas.
- **Interfaz de juego nativa** con `Canvas`: paneles, imágenes, textos y
  botones que dibuja el motor, encima de la ventana, delante de una cámara o
  como un cartel dentro de la escena.
- Interfaz completa: dock, jerarquía de objetos, inspector por componente,
  explorador de archivos, terminal integrada y visor de vistas previas.
- Scripts en C++, Java, Rust y Kotlin, con reflexión de campos y recarga en
  caliente, y APIs para tareas en segundo plano, partidas en red y escenas.
- Sistema de mods: paquetes `.fmod` con manifiesto versionado, orden topológico
  de carga y una API pública (`ApiMod`) que solo crece.
