---
clave: funshiengine-mcp
nombre: FunshiEngineMCP
lema: Los proyectos del motor al alcance de cualquier asistente MCP
rol: Servidor
estado: activo
stack:
  - C++17
  - CMake
  - MCP
  - JSON-RPC 2.0
  - Monocypher
repositorio: https://github.com/FunshiEngine/FunshiEngineMCP
licencia: Apache-2.0
color: '#5fa8c9'
orden: 9
aspectos:
  - "26 herramientas: proyectos, archivos, diagnósticos, assets y escenas."
  - "stdio por defecto y Streamable HTTP como opción."
  - "Ninguna ruta sale de la carpeta del proyecto; lo borrado va a la papelera."
  - "Cuentas por usuario y OAuth 2.1 propio para conectarlo por internet."
  - "Enlaza el código headless del motor, Assets y la biblioteca de escenas."
---

## Qué es

`FunshiEngineMCP` es el **servidor [Model Context Protocol](https://modelcontextprotocol.io)**
del ecosistema. Le da a un asistente —Claude, ChatGPT,
[FunshiEngineAI](/proyectos/funshiengine-ai/) o cualquier cliente MCP— acceso a
los proyectos del motor sin abrir el editor: listar y crear proyectos, leer y
editar sus archivos, leer los diagnósticos, generar assets y editar la escena.

No lanza la CLI ni el motor: enlaza el mismo código headless del motor,
[FunshiEngineAssets](/proyectos/funshiengine-assets/) y
[FunshiEngineSceneSerialization](/proyectos/funshiengine-sceneserialization/),
así que encuentra los proyectos donde los busca el editor.

## Qué aporta

- **Pocas herramientas, cada una completa**: esquemas de entrada cerrados,
  resultados estructurados y errores que le dicen al modelo cómo corregirse.
- **Seguro por defecto**: escucha en `127.0.0.1`, valida `Origin`, puede exigir
  un token y tiene un modo `--read-only`. Las herramientas de escena no escriben
  si el editor tiene cambios sin guardar.
- **Recursos y prompts**: los proyectos, su configuración, sus diagnósticos y su
  escena también se leen como recursos `funshi://`.

## Ejemplo

```bash
FunshiMCP --register                              # para que FunshiEngineAI lo encuentre solo
claude mcp add funshi-engine -- /ruta/a/FunshiMCP # en Claude Code
FunshiMCP --http --port 8765                      # Streamable HTTP en 127.0.0.1
```
