---
clave: funshiengine-workshopweb
nombre: FunshiEngineWorkshopWeb
lema: El sitio del Workshop, para compartir mods y contenido de la comunidad
rol: Sitio
estado: experimental
stack:
  - Astro
  - Node.js
  - TypeScript
  - Vitest
repositorio: https://github.com/FunshiEngine/FunshiEngineWorkshopWeb
licencia: Sin licencia publicada
color: '#7fb8a8'
orden: 11
aspectos:
  - "Catálogo, cuentas, publicaciones y moderación del Workshop en el navegador."
  - "Sin datos propios: todo lo pide a la API del Workshop."
  - "Sesión con cookies HttpOnly y descargas con URLs firmadas de pocos minutos."
---

## Qué es

`FunshiEngineWorkshopWeb` es el **sitio del Workshop** de FunshiEngine: el
catálogo, las cuentas, las publicaciones y la moderación, en el navegador.

No guarda datos propios ni tiene claves de la base o del almacenamiento: todo se
lo pide a la API del Workshop.

## Qué aporta

- **Astro con servidor Node**: las páginas se arman en el servidor contra la
  API.
- **Sesión segura**: cookies HttpOnly con los tokens que da la API.
- **Archivos sin pasar por el sitio**: el navegador sube el `.fmod` o `.zip`
  directo al almacenamiento con una URL firmada, y las descargas son URLs
  firmadas que duran minutos.
