# COLLICO 05

Mapa + data base para **Parque Collico (Valdivia, Chile)**.

## Qué incluye
- `index.html`: visor web (MapLibre) con capas:
  - **Senderos** (desde el KMZ)
  - **POIs** (infra / cruces / miradores)
  - **Zonas (geofences)**: estacionamiento, acceso, ripio, inicio/fin de senderos
- `data/parks/collico-valdivia/`:
  - `trails.geojson`
  - `poi.geojson`
  - `zones.geojson`

## Uso rápido (local)
1. Abre una terminal en la carpeta del proyecto.
2. Levanta un servidor estático:
   - Python: `python -m http.server 8000`
3. Abre:
   - `http://localhost:8000`

## Deploy en GitHub Pages
1. Crea un repo nuevo llamado **COLLICO 05**
2. Sube todos los archivos del proyecto a la raíz del repo.
3. En GitHub: Settings → Pages → Deploy from branch → `main` → `/ (root)`.
4. Tu mapa quedará publicado en GitHub Pages.

## Nota sobre medición (QR + Lovable)
Este repo deja lista la capa cartográfica + zonas (geofences).  
El tracking (eventos QR / form submit) se conecta desde tu front (Lovable) hacia tu backend/collector.
