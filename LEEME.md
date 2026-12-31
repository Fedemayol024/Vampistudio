# Catálogo Vampi Studio 3D (sitio estático)

Archivos:
- index.html: la página. No hace falta tocarla, salvo el número de WhatsApp (CONFIG, al principio del script) y el texto del aviso (dejalo vacío '' para ocultarlo).
- productos.json: la lista de productos.
- fotos/: las fotos. Opcional: fotos/logo.jpg aparece al lado del nombre.

Catálogo desde la planilla de Google (lo recomendado):
- La web puede leer los productos de la planilla "Vampi Studio 3D - Catálogo web" (pestaña Catálogo). La pestaña "Cómo usar" explica cada columna.
- Para activarlo: en la planilla, Archivo > Compartir > Publicar en la web, elegir la pestaña Catálogo y "Valores separados por comas (.csv)", Publicar. Copiar ese link y pegarlo en index.html, en CONFIG, como planilla: 'link'. Se sube una sola vez a GitHub.
- Después se edita solo la planilla: precios, productos nuevos, Mostrar Sí/No, catálogo de temporada. La web se actualiza sola en unos 5 minutos.
- Si la planilla no se puede leer, la web usa productos.json como respaldo.
- Ojo: publicar la pestaña la deja visible para cualquiera con el link. No pongas ahí nada privado (pedidos, costos, datos de clientes).

Panel para administrar (sin tocar la planilla):
- Link "Administrar" al pie de la página. Abre el panel "Panel catálogo Vampi" (Apps Script de la planilla, código en la carpeta admin/).
- Entra quien tenga permiso de edición en la planilla (Federico y su mamá). La primera vez Google pide autorizar el panel y avisa que la app no está verificada: es nuestra, se acepta con "Configuración avanzada" > "Ir a Panel catálogo Vampi".
- Desde ahí se agregan, editan, ocultan y borran productos, y se suben fotos desde el celular (quedan en la carpeta de Drive "Vampi Studio 3D - Fotos web").

Jarras y vasos choperos:
- En la planilla, Catálogo = "Jarras y Vasos Choperos". Aparecen en su propia sección, con botón de video.
- Video: poné el .mp4 en la columna Fotos junto con las fotos (ej.: choperos/asa-1.jpg, choperos/asa.mp4). Van en fotos/choperos/.
- Links para mandar a clientes: vampistudio3d.com.ar/#choperos (todos), /#millonario o /#xeneize (un equipo, también andan /#river y /#boca) y /#chopp-xeneize (un producto: el nombre en minúscula y con guiones).
- El equipo sale del nombre del producto. Para sumar otro: agregarlo en EQUIPOS (index.html) y ponerle su fondo en los estilos (.f-nombre, .s-nombre).

Secciones (el menú del inicio):
- Están en index.html, en CONFIG.secciones: jarras choperas, hogar, año nuevo, tejido y navidad.
- Al entrar, los paneles se despliegan. En la compu se agranda el que se señala; en el celular son franjas. El orden es el de la lista y abierta: true marca el que arranca agrandado.
- Cada producto entra por la columna Catálogo de la planilla: Jarras y Vasos Choperos, Hogar, Año Nuevo, Tejido o Navidad. Otra cosa va a Hogar.
- Apartados de Hogar: Decoración y Oficina. En la columna Catálogo se escribe Oficina (lo que dice solo Hogar va a Decoración). Link directo: /#oficina.
- Fotos por color: si el archivo termina con el color (calendario-negro-y-rojo.jpg) y el producto tiene ese color para elegir, al tocarlo la galería muestra esa foto.
- Temporada: con todos los productos en Mostrar = No, Navidad y Año Nuevo se ven apagadas ("Fuera de temporada"). Al poner uno en Sí se prenden solas. Las demás secciones vacías no aparecen.
- Links: /#hogar, /#ano-nuevo, /#tejido, /#navidad, /#catalogo (todo).

Cargar un producto nuevo sin planilla:
1. Sacá o elegí las fotos, achicalas a unos 1000 px y guardalas en fotos/ (ej.: mate-1.jpg).
2. Abrí la página con #cargar al final de la dirección, completá el formulario y tocá "Copiar bloque".
3. Pegá el bloque al final de productos.json, antes del ], con una coma después del producto anterior.
4. Subí productos.json y las fotos nuevas (en GitHub: Add file > Upload files > Commit). En un minuto se actualiza.

Para sacar un producto sin borrarlo: "disponible": false.
Tamaños con precio distinto: "variantes": [{"nombre": "Grande", "precio": 17000}, {"nombre": "Mini", "precio": 4500}].
Opciones que elige el cliente (aparecen como listas en el producto): "opciones": [{"nombre": "Color del árbol", "valores": ["Verde", "Blanco"]}]. Si no ponés opciones y el producto tiene más de un color, se ofrece "Color".
Producto personalizado: "personalizar": "Nombre para la bolita" (el cliente tiene que escribirlo para agregarlo).
Precio a confirmar: "precioTexto": "Desde $5.000" (en el pedido figura como "a confirmar").

Pedido por WhatsApp: el cliente agrega productos con "Agregar al pedido", lo ve en "Mi pedido" (abajo a la derecha) y lo manda por WhatsApp con el total estimado. El pedido queda guardado en su celular hasta que lo borre.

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
