# Portus Total Operativo

Aplicación Flask lista para abrir en VS Code.

Al entrar en la web lanza automáticamente:
1. Descarga ECMWF IFS Open Data.
2. Extrae presión y viento para Palma.
3. Interpola a horario con PCHIP.
4. Calcula marea meteorológica.
5. Lee la marea astronómica desde `data/astro/astro_CAMINO_A_2026_2050_CeroREDMAR.csv`.
6. Descarga PORTUS 3851.
7. Calcula nivel total y muestra tarjetas, gráfico y tabla.

## Local

```bash
pip install -r requirements.txt
python app.py
```

Abre:

```text
http://127.0.0.1:5000
```

## Render

Sube el repo completo a GitHub y conecta Render. El `render.yaml` ya está incluido.

## Nota

La primera carga puede tardar porque descarga GRIBs ECMWF y consulta PORTUS.
