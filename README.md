# mapping-zonas

Paquetes de zona (las calles de cada ciudad) que descarga la app de
[PatataMecanica/mapping](https://github.com/PatataMecanica/mapping).

Aquí no se edita nada a mano: todo lo genera el workflow **«Paquetes de zona
(OSM)»** del repositorio `mapping` (`.github/workflows/osm-zone.yml`) con
`tools/osm_ingest`, a partir de los extractos de OpenStreetMap de
[Geofabrik](https://download.geofabrik.de/).

## Qué hay

- **`catalog.json`** (en `main`): la lista de ciudades que ve la app. La app
  lo lee de
  `https://raw.githubusercontent.com/PatataMecanica/mapping-zonas/main/catalog.json`.
  Cada entrada tiene el nombre, el código INE, el enlace al paquete, su tamaño
  y su huella SHA-256 (la app la comprueba al descargar), la fecha de los
  datos de OSM y los km de calles.
- **Releases `datos-AAAA-MM-DD-N`**: los paquetes de cada generación.
  - `<ciudad>.sqlite.gz`: el paquete (SQLite comprimido, esquema en
    `tools/osm_ingest/schema.sql` de `mapping`).
  - `<ciudad>.json`: su entrada del catálogo.
  - `report-<región>.txt`: resumen de la región (ciudades generadas, fallidas
    y municipios de más de 100 000 habitantes según OSM que no están en la
    lista).

Las ciudades son las de `tools/osm_ingest/config/cities.yaml` de `mapping`:
los municipios españoles de más de 100 000 habitantes, con su término
municipal completo.

## Cómo se actualiza

1. El día 3 de cada mes (o a mano: Actions → «Paquetes de zona (OSM)» → *Run
   workflow* en `main`, con «publicar» marcado), el workflow de `mapping`
   genera todas las regiones, crea una release nueva aquí y sube los
   paquetes.
2. Abre una PR en este repositorio (rama `data/datos-…`) que actualiza
   `catalog.json`, con una tabla de km por ciudad.
3. **La app no ve nada nuevo hasta que se fusiona esa PR.** Antes de fusionar,
   conviene mirar que los km de cada ciudad se parecen a los del mes anterior
   (un cambio grande suele ser un error en OSM).
4. Si falla una región, sus ciudades conservan en el catálogo los paquetes de
   la release anterior.
5. Se borran las releases antiguas: se conservan las 3 últimas y las que use
   el catálogo de `main`.

Para quitar una ciudad del catálogo hay que borrarla de `cities.yaml` y
también su entrada de `catalog.json` (el workflow conserva las ciudades que no
regenera).

## Permisos

El workflow de `mapping` usa el secret `ZONAS_TOKEN`: un token de acceso
*fine-grained* con acceso solo a este repositorio y permiso de escritura en
**Contents** y **Pull requests**.

## Licencia

Datos © colaboradores de OpenStreetMap, disponibles bajo la
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
Los paquetes son una base de datos derivada de OpenStreetMap y se publican
bajo la misma licencia.
