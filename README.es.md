# Offlined Sea Charts

[English](README.md) · **Español**

![Offlined Sea Charts — señales náuticas sin conexión: todos los faros, boyas y balizas de OpenStreetMap](.github/social-preview.png)

**Las señales marítimas de OpenStreetMap, listas para usar sin internet.**
Un proyecto de **[Offlined](https://www.offlined.org)**, de **Álvaro C. Chulvi** · Datos © **colaboradores de OpenStreetMap**, ODbL

Offlined Sea Charts son los datos de **Mundo → Mares y Océanos → Cartas náuticas** en
[Offlined](https://www.offlined.org), la app que lleva Wikipedia, mapas e IA a tu ordenador sin internet.
Publica **un archivo pequeño por país** con todas las señales marítimas que OpenStreetMap tiene allí:
faros, boyas, balizas, puertos, fondeaderos, amarres y peligros (arrecifes, bajos y rocas).

| Release | Datos de OSM del | Países | Señales | Todos los paquetes |
|---|---|---:|---:|---:|
| [`osm-2026-10-26`](../../releases/tag/osm-2026-10-26) | 26-10-2026 | 195 | 1.016.643 | 22,4 MB |

- **`seamarks-<ISO>.json.gz`** (en [Releases](../../releases)): `{"key", "date", "count", "features": [[id, lon, lat, {tags}], …]}`.
  `id` es el elemento de OpenStreetMap (`node/123`, `way/456`, las vías por su centro) y `tags` son sus
  etiquetas de OSM tal cual (`seamark:*`, `name`, `natural`…).
- **`manifest.json`**: cada paquete con su tamaño, su MD5 y su número de señales.

Un país es su tierra más su zona económica exclusiva (Marine Regions «eez_land»), así que una señal cerca de
una frontera puede estar en dos paquetes.

> ⚠️ **No apto para navegar.** Las señales de OpenStreetMap las mapean voluntarios y pueden faltar, estar
> mal o desfasadas. Para todo lo que tenga que ver con la seguridad en el mar, usa las cartas oficiales de
> tu instituto hidrográfico.

## Por qué

Antes Offlined pedía cada país a los servidores públicos de Overpass desde el ordenador de cada usuario.
Esos servidores son compartidos y se llenan a menudo, y las descargas fallaban. Ahora las señales se
sacan **una vez por release** del archivo del planeta de OpenStreetMap, y todo el mundo descarga el
resultado de GitHub. Si un país no está en la última release, Offlined sigue pidiéndolo a Overpass.

## En Offlined

Abre **Mares y Océanos → Cartas náuticas**, elige países y pulsa descargar. Offlined lee
[`manifest.json`](../../releases/latest/download/manifest.json) de la última release, comprueba el MD5 de
cada paquete y lo guarda en su base de datos local.

## Regenerarlo

Los scripts de [`scripts/`](scripts) (Python 3.11, `pip install osmium requests shapely`, ~200 GB libres)
lo rehacen todo:

```bash
cd scripts
python download_planet.py                                # planeta de OSM (~95 GB) de varios espejos, con MD5 comprobado
python extract_pbf.py work/planet/planet-latest.osm.pbf  # solo las señales → work/planet/seamarks.json.gz
python build_packs.py osm-AAAA-MM-DD                     # → work/release/ (paquetes + manifest.json)
```

Sin la descarga grande, `fetch_tiles.py 0/2` y `fetch_tiles.py 1/2` piden el planeta a los servidores
públicos de Overpass en cuadros de 10° (se puede reanudar, pero depende de que esos servidores funcionen).

Las zonas de cada país salen de `chart_zones.json`, que genera
[`build_chart_zones.py`](https://github.com/Aruvaro-Chulvi/OfflinedSeafloor/blob/main/scripts/build_chart_zones.py)
(pon su ruta en `CHART_ZONES`). Sube los archivos de `work/release/` a una release con el nombre del tag.

## Corregir los datos y avisar de problemas

Una señal mal puesta o que falta se corrige **en OpenStreetMap** ([openstreetmap.org](https://www.openstreetmap.org/fixthemap)):
llegará aquí con la siguiente release. Para problemas con los propios paquetes, [abre un aviso](../../issues/new/choose)
(issue) en GitHub.

## Licencia

Los paquetes son un extracto de OpenStreetMap: **© colaboradores de OpenStreetMap, [ODbL 1.0](LICENSE)**.
Puedes usarlos, compartirlos y adaptarlos, también con fines comerciales, citando a OpenStreetMap y
manteniéndolos bajo la ODbL. Scripts: [PolyForm Noncommercial 1.0.0](LICENSE-CODE.md). Ver [NOTICE.md](NOTICE.md).

## Parte del ecosistema Offlined

Offlined es una app de escritorio que se nutre de varios repositorios abiertos; la [página del ecosistema](https://www.offlined.org/es/ecosistema/) muestra cómo encajan.

- [Offlined](https://github.com/Aruvaro-Chulvi/OFFLINED) — la propia app de escritorio (README y avisos de problemas).
- [Offlined Addons](https://github.com/Aruvaro-Chulvi/OfflinedAddons) — addons y su SDK, para el menú **Addons** de la app.
- [Offlined Guided Tours](https://github.com/Aruvaro-Chulvi/OfflinedTours) — tours guiados para **Mapas 3D en vuelo**.
- [Offlined Landmarks 3D](https://github.com/Aruvaro-Chulvi/OfflinedLandmarks3D) — monumentos en 3D para **Mapas 3D en vuelo**.
- [Offlined Sea 3D Models](https://github.com/Aruvaro-Chulvi/OfflinedSea3DModels) — pecios y arrecifes en 3D para **Wiki Submarino**.
- [Offlined Sea Charts](https://github.com/Aruvaro-Chulvi/OfflinedSeaCharts) (este repositorio) — faros, boyas y balizas de OpenStreetMap para **Mares y Océanos**.
- [Offlined Seafloor](https://github.com/Aruvaro-Chulvi/OfflinedSeafloor) — relieve del fondo marino de GEBCO para **Mares y Océanos**.
- [WikiClassroom](https://github.com/Aruvaro-Chulvi/OfflinedWikiClassroom) — cursos escolares interactivos para **WikiAula**.
- [WikiTrees](https://github.com/Aruvaro-Chulvi/OfflinedWikiTrees) — árboles de temas de Wikipedia para **WikiÁrboles**.
- [offlined.org](https://www.offlined.org/) — la web: descargas, guías y novedades.
