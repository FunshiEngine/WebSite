---
clave: funshiengine-cli
nombre: FunshiEngineCLI
lema: "El motor desde la terminal: JSON en stdin, JSON en stdout"
rol: Herramienta
estado: activo
stack:
  - C++17
  - CMake
  - nlohmann/json
  - FTXUI
repositorio: https://github.com/FunshiEngine/FunshiEngineCLI
version: 0.6.2
licencia: Apache-2.0
color: '#6fbf9b'
orden: 4
aspectos:
  - "139 comandos: proyectos, escenas, assets, prefabs, input, UI, Android y diagnósticos."
  - "Interfaz TUI de terminal con chat de Silvy, modelos de Hugging Face y configuración."
  - "Render de escenas a PNG y simulación de frames sin abrir el editor."
  - "Modo persistente --serve-jsonl y lotes con batch para integrarse con otras herramientas."
  - "El motor se compila desde el submódulo: cabeceras y biblioteca del mismo commit."
---

## Qué es

`FunshiEngineCLI` es la **interfaz de línea de comandos** del motor. Ejecuta
operaciones del motor mediante solicitudes JSON sin abrir el editor gráfico:
creación y gestión de proyectos, escenas y objetos, generación e importación de
assets, prefabs, controles, interfaz, compilación de scripts, exportación a
Android y consulta del registro de diagnósticos.

El código está modularizado en un núcleo reutilizable **agnóstico del
transporte** (`src/Nucleo`), preparado para que una futura app de escritorio
reutilice la misma lógica sin pasar por stdin/stdout.

## Qué aporta

- **Contrato estable**: `{"command": "...", "args": {...}}` entra, un JSON con
  `apiVersion`, `ok`, `result` y `error` sale. Códigos de salida tipados.
- **TUI** (`--tui`): secciones de proyectos, escena, scripts y diagnósticos,
  chat con Silvy, búsqueda de modelos en Hugging Face, proveedores y
  configuración, con caja de comandos y barra de estado.
- **Integridad de binario**: el motor se compila desde el submódulo
  `extern/FunshiEngine`, así que las cabeceras con las que compila la CLI y la
  biblioteca que enlaza salen siempre del mismo commit.

## Ejemplo

```bash
echo '{"command":"project.create","args":{"name":"MiJuego2D","dimension":2}}' \
  | FunshiCLI --request
```
