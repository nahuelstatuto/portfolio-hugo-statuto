# Portfolio visual — Hugo Statuto

Portfolio web preparado para GitHub Pages con Jekyll.

## Cómo publicarlo en GitHub Pages

1. Crear un repositorio en GitHub, por ejemplo: `portfolio-hugo-statuto`.
2. Subir todo el contenido de esta carpeta al repositorio.
3. Ir a **Settings → Pages**.
4. En **Build and deployment**, seleccionar:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/** root
5. Guardar.
6. La web quedará publicada en una URL parecida a:

   `https://TU-USUARIO.github.io/portfolio-hugo-statuto/`

## Importante: baseurl

En `_config.yml` aparece:

```yaml
baseurl: "/portfolio-hugo-statuto"
```

Si el repositorio tiene otro nombre, cambiar esa línea. Si se publica en `TU-USUARIO.github.io`, cambiarla a:

```yaml
baseurl: ""
```

## Estructura

- `index.html`: página principal.
- `_projects/`: fichas de cada proyecto.
- `_layouts/`: plantillas Jekyll.
- `assets/img/projects/`: imágenes optimizadas por proyecto.
- `assets/css/style.css`: estilos visuales.
- `cv/`: CV PDF y fuente LaTeX.

## Editar un proyecto

Cada proyecto está en `_projects/`. Se puede modificar título, descripción, cliente, empresa, cargo, año y galería desde el encabezado YAML de cada archivo.


## Nota sobre enlaces de proyectos

Esta versión usa páginas físicas en `proyectos/<slug>/index.html` y una lista de proyectos en `_data/projects.yml`. Es más robusta en GitHub Pages que depender de una colección personalizada `_projects`.

Si ya tienes una versión publicada, sube esta versión completa sustituyendo los archivos anteriores. Después espera 1–3 minutos y fuerza recarga del navegador con Ctrl+F5.
