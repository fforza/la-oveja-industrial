# Cómo proponer un cambio

Este repo es el código del sitio de La Oveja Industrial. Un solo archivo, `index.html`, con HTML, CSS y JavaScript embebidos. Sin build, sin dependencias, sin framework: lo que se edita es lo que se publica.

## Flujo

1. Hacé un fork del repo en GitHub.
2. Cloná tu fork: `git clone https://github.com/<tu-usuario>/la-oveja-industrial`
3. Abrí Claude Code en esa carpeta.
4. Creá una rama: `git checkout -b cambio-portfolio`
5. Hacé el cambio en `index.html`.
6. Probá: `python3 -m http.server 8080` y abrí `http://localhost:8080`.
7. Commit y push a tu fork.
8. Pull request contra `nanopisaroni/la-oveja-industrial`, rama `master`.

El merge y el deploy los hace el equipo de Nano. No despliegues nada.

## Reglas para el cambio

1. **Todo va en `index.html`.** No agregues archivos nuevos salvo imágenes que reemplacen a una existente, con el mismo nombre y formato.
2. **Nada de frameworks, bundlers, npm ni CDN nuevos.** Si se puede hacer con CSS o JavaScript nativo, así se hace.
3. **No reformatees el archivo entero.** El diff tiene que mostrar solo el cambio. Un PR con 900 líneas de espacios movidos no se puede revisar y se devuelve.
4. **Respetá el sistema visual.** Fondo `#09090b`, superficie `#18181b`, texto `#fafafa`, secundario `#a1a1aa`, naranja de acento `#f97316` y `#fb923c`. Tipografía DM Sans. Si el cambio pide otra paleta u otra tipografía, es decisión del dueño: preguntá, no la tomes solo.
5. **No toques `factura.html`.**
6. **No cambies el WhatsApp (+54 9 349 258-9989), la dirección ni los datos de contacto** salvo que el pedido lo diga explícitamente.
7. **Responsive obligatorio.** Verificá a 390, 768 y 1440 px antes de commitear. Sin scroll horizontal en ningún ancho.
8. **Copy en español rioplatense.** Sin signos de admiración, sin mayúsculas de grito, sin frases de marketing vacías. Si el pedido no trae el texto, no lo inventes: preguntá.
9. **Un PR por cambio.** Título corto. En la descripción: qué cambia, por qué, y qué se ve distinto.
10. **No borres secciones ni contenido** que el pedido no mencione. Si algo parece sobrar, decilo en el PR en lugar de sacarlo.

## Secciones actuales

`inicio`, `nosotros`, `servicios`, `portfolio`, `contacto`.
