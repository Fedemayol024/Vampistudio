# Catálogo Vampi Studio 3D (sitio estático)

Archivos:
- index.html: la página. No hace falta tocarla, salvo el número de WhatsApp (CONFIG, al principio del script) y el texto del aviso (dejalo vacío '' para ocultarlo).
- productos.json: la lista de productos.
- fotos/: las fotos. Opcional: fotos/logo.jpg aparece al lado del nombre.

Cargar un producto nuevo:
1. Sacá o elegí las fotos, achicalas a unos 1000 px y guardalas en fotos/ (ej.: mate-1.jpg).
2. Abrí la página con #cargar al final de la dirección, completá el formulario y tocá "Copiar bloque".
3. Pegá el bloque al final de productos.json, antes del ], con una coma después del producto anterior.
4. Subí productos.json y las fotos nuevas (en GitHub: Add file > Upload files > Commit). En un minuto se actualiza.

Para sacar un producto sin borrarlo: "disponible": false.
Para un precio con variantes: "precioTexto": "Grande $17.000 · Mini $4.500".

Fotos que el catálogo espera y todavía no están (copialas de Drive > Instagram Vampi Studio):
- set-navideno-manteca.jpg, set-navideno-verde.jpg, set-navideno-blanco.jpg (Post 1 - Set navideño)
- japandi-pino-verde.jpg, japandi-pino-blanco.jpg, japandi-espiral.jpg (Post 2 - Bandeja Japandi)
- portadulces.jpg, bolitas.jpg (carpetas de Facebook en la compu)

Probarlo en la compu: abrir index.html directo no lee el JSON. Usá `python -m http.server` dentro de la carpeta y entrá a http://localhost:8000

## Publicar con dominio propio (vampistudio3d.com.ar)

1. Dominio: buscá si vampistudio3d.com.ar está libre en nic.ar y registralo por Trámites a Distancia (CUIT/CUIL y clave fiscal nivel 2). Si elegís otro nombre, cambialo en las líneas og:url y og:image de index.html.
2. GitHub: creá la cuenta, un repositorio público llamado tuusuario.github.io, subí todo con Add file > Upload files > Commit changes, y en Settings > Pages elegí Deploy from a branch, main, / (root).
3. En Settings > Pages > Custom domain escribí vampistudio3d.com.ar y tocá Save (GitHub crea solo el archivo CNAME).
4. DNS: NIC Argentina no guarda los registros, solo delega. Creá una cuenta gratis en Cloudflare, agregá el dominio y copiá los 2 servidores de nombre que te da. En NIC Argentina, en tu dominio, delegalo a esos 2 servidores.
5. En Cloudflare > DNS cargá (con la nube en gris, "DNS only"):
   - A  @  185.199.108.153
   - A  @  185.199.109.153
   - A  @  185.199.110.153
   - A  @  185.199.111.153
   - CNAME  www  tuusuario.github.io
6. Esperá (puede tardar hasta 24 h). Cuando aparezca, tildá Enforce HTTPS en Settings > Pages.
7. Probá la vista previa pegando el link en el depurador de Facebook (Sharing Debugger) o en un chat de WhatsApp.
