# andalucia-sevilla-gis-data
A toolkit for downloading regional shapefiles and converting them into images and GeoJSON data to generate digital twin scenarios for LLM-based learning.

andalucia_shp/
├── crear_modelo.py               # Python script to process shapefiles and generate GeoJSON + image
├── crear_modelo_sevilla.py       # Example script for Sevilla
├── generar_gemelo.sh             # Shell script that runs the model creation pipeline
├── ciudad_buildings_2d.geojson   # Example GeoJSON output
├── ciudad_2d.png                 # Example map visualization
├── sevilla_buildings_2d.geojson  # Example GeoJSON for Sevilla
├── sevilla_2d.png                # Corresponding map image
├── gis_osm_*.shp / .dbf / .prj   # Shapefiles from OpenStreetMap
└── gemelo_llm_env/               # Environment or output directory for digital twin data

sudo apt update
sudo apt install python3-pip python3-venv -y
pip install geopandas shapely matplotlib

If you use the shell script (generar_gemelo.sh), also make sure it’s executable:
chmod +x generar_gemelo.sh

./generar_gemelo.sh
