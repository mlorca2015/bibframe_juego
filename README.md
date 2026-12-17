# De campos a entidades · MARC → BIBFRAME

Juego educativo para bibliotecarios que enseña el paso del formato **MARC**
(campos de texto encerrados en silos) al modelo **BIBFRAME** (entidades
enlazadas que viajan por la web semántica).

## Cómo se juega

1. **Introducción** — la línea del conocimiento: los soportes bibliográficos
   (libros, periódicos, revistas, journals, anales) quedan aprisionados en la
   biblioteca.
2. **El universo de Linked Data y BIBFRAME** — la web semántica y la ontología.
3. **Conoce las entidades** — las 8 entidades (Obra, Instancia, Ítem, Agente,
   Materia, Idioma, Lugar, Clasificación).
4. **Estantería** — explora registros MARC pasando el cursor.
5. **El juego** — convierte cada campo MARC en su entidad; al final, tus datos
   salen a la web semántica.

## Ejecutar en local

Abre `index.html` con doble clic (funciona sin internet: incluye
`static/vis-network.min.js`).

## Publicar en Vercel

Es un sitio estático. Dos opciones:

- **Vercel + GitHub**: sube esta carpeta a un repositorio de GitHub y en Vercel
  haz "Add New Project → Import Git Repository".
- **Vercel CLI**: `npm i -g vercel`, luego `vercel login` y `vercel` en esta
  carpeta.

No requiere servidor ni backend.
