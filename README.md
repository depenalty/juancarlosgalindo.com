# juancarlosgalindo.com

Web personal de Juan Carlos Galindo: una sola página, hecha con [Astro](https://astro.build) y publicada en GitHub Pages.

Página estática, sin JavaScript en el navegador.

## Estructura

```
src/
  pages/index.astro      La página: bloque central con nombre, subtítulo y botón «Contacto»
  layouts/Base.astro     <head> (título, descripción, canonical, Open Graph) y estilos globales
  assets/fondo-reloj.png Imagen de fondo; Astro la convierte a WebP (~27 KB) al compilar
public/
  CNAME                  Dominio para GitHub Pages (no borrar)
  robots.txt
.github/workflows/deploy.yml  Compila y publica en GitHub Pages en cada push a main
```

- Fuentes: Montserrat (500, 600) y Roboto (400) servidas desde el propio dominio con `@fontsource`. No se usa Google Fonts.
- El botón «Contacto» enlaza a <https://gocomunicacio.com/contacto/>.
- Los ajustes responsive replican los de Elementor: tablet ≤ 1024px (caja de 323px) y móvil ≤ 767px (fondo arriba a la derecha y textos más grandes).

## Trabajar en local

```bash
npm install
npm run dev       # http://localhost:4321
npm run build     # genera dist/
npm run preview   # sirve dist/
```

## Publicar

Basta con hacer commit y push a `main`. GitHub Actions compila y publica la web en un par de minutos:

```bash
git add -A && git commit -m "Describe el cambio" && git push
```

El estado de cada publicación se ve en la pestaña *Actions* del repositorio o con `gh run list`.

> El proyecto está en un disco externo (exFAT). macOS crea archivos ocultos `._*` que están en `.gitignore`, y el repositorio tiene `core.fileMode false` para que todos los archivos no aparezcan como ejecutables.
