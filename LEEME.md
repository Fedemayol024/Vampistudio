# Vampi Studio 3D · vampistudio3d.com.ar

Archivos:
- index.html: la página. Casi nunca hace falta tocarla.
- fotos/: fotos y videos, ordenados por categoría (hogar, religion, oficina, escolares, tejido, choperos, ano-nuevo). En fotos/vampi está la gatita y en fotos/categorias los dibujos de la portada.
- letras/: las tipografías.
- productos.json: copia de respaldo del catálogo. La web la usa solo si no puede leer la planilla.

## Cargar o cambiar productos

Se hace en la planilla de Google "Vampi Studio 3D - Catálogo web", pestaña Catálogo (la pestaña "Cómo usar" explica cada columna). La web se actualiza sola en unos 5 minutos.
- También está el link "Administrar" al pie de la página: abre el panel para agregar, editar, ocultar y subir fotos desde el celular. Entran Federico y su mamá.
- La pestaña Catálogo es pública para cualquiera que tenga el link: no poner ahí costos, pedidos ni datos de clientes.

Categorías (columna Catálogo de la planilla):
- Hogar, y adentro sus tipos: Bandejas, Arbolitos, Decoración. Se escribe el tipo. Lo que diga solo Hogar va a Decoración.
- Religión, Oficina, Proyectos escolares, Jarras y Vasos Choperos, Tejido, Año Nuevo, Navidad.
- Una categoría sin productos con Mostrar = Sí no aparece en la portada. Navidad se prende sola al poner un producto en Sí.
- Año Nuevo se apaga sola después del 6/1/2027 (hasta, en CONFIG.secciones de index.html). El año que viene hay que cambiar esa fecha.

Precio: solo el número. Si se escribe un texto (Precio según el tamaño), se ve ese texto y en el pedido figura a confirmar.
Colores: nombre y código, por ejemplo Tabaco #8a5a30. Para dos colores: Verde y tabaco #2f7f3b/#8a5a30.
Foto por color: si el archivo termina con el nombre del color (bandeja-redonda-blanco.webp), al tocar ese color la galería va a esa foto.
Video: se suma el .mp4 en la columna Fotos. En la ficha aparece el botón "Ver video".

## Links para mandar a clientes

- Categorías: /#hogar, /#bandejas, /#arbolitos, /#religion, /#oficina, /#proyectos-escolares, /#choperos, /#tejido, /#ano-nuevo, /#catalogo (todo).
- Equipos: /#millonario (o /#river) y /#xeneize (o /#boca).
- Un producto: su nombre en minúscula y con guiones, por ejemplo /#sagrada-familia o /#bandeja-redonda-20-cm.

## Buscador

Busca por nombre, descripción, medidas, colores y categoría. No le importan los acentos y perdona errores de tipeo (vandeja, maketa). En CONFIG.secciones, "palabras" son otras formas en que la gente puede buscar esos productos: no se ven, se pueden agregar más.

## La portada

- Vampi sale del dibujo del logo (fotos/vampi/gata.webp). Sigue con la mirada al dedo o al mouse, parpadea y mueve la cola. Si el celular no lo soporta, o la persona pidió menos movimiento, se ve quieta.
- El orden, el color y el texto de las categorías están en CONFIG.secciones. El dibujo de cada una va en fotos/categorias.
- "Letra más grande" agranda toda la página y queda guardado en ese celular o compu.
- El micrófono del buscador aparece solo en los navegadores que lo permiten (Chrome).

## Jarras y vasos choperos

Tienen su propia pantalla, con el fondo del equipo. El equipo sale del nombre del producto. Para sumar otro: agregarlo en EQUIPOS (index.html) y ponerle su fondo en los estilos (.f-nombre, .s-nombre).

## Precios en los videos

Los videos muestran el precio al final. Si cambia un precio, además de la planilla hay que cambiar el video de ese producto. En la carpeta de la compu quedó también cada video sin precio.

## Probar en la compu

Abrir index.html directo no lee el catálogo. Hay que correr `python -m http.server` en la carpeta y entrar a http://localhost:8000

## Dominio propio: cómo se configuró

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

Cada cambio que se sube a la rama main se publica solo en un minuto o dos.
