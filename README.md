# Visor IFC · Partidas y materiales

Aplicación local para explorar el modelo IFC y relacionar sus elementos con las
partidas y materiales del itemizado Excel.

## Archivos necesarios

Para que la aplicación cargue el modelo y el itemizado predeterminados, deben
estar juntos en la raíz del proyecto:

- `streamlit_app.py`
- `server.py`
- `index.html`
- `requirements.txt`
- `ISL_CCPDRZ_ARQ_MOD_005_T_.ifc`
- `ITEMIZADO G1.xlsx`

El IFC y el Excel pueden contener información del proyecto. Antes de subirlos,
confirma que tienes autorización para compartirlos y considera usar un
repositorio privado. Si no se incluyen, la aplicación no podrá cargar esos
datos predeterminados.

El archivo IFC pesa más de 25 MB, por lo que no se puede agregar desde el
formulario web de carga de archivos de GitHub. Para incluirlo, usa Git desde
VS Code o GitHub Desktop; también puedes usar Git LFS.

## Ejecutar localmente

Con Python 3.12 (versión validada):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run streamlit_app.py
```

Abre `http://localhost:8501`. Streamlit inicia la API local que sirve el visor y
los datos.

## Importante sobre el despliegue

Esta versión está preparada para ejecutarse localmente. El iframe del visor y
la API usan `127.0.0.1`; por eso, subir estos archivos a GitHub por sí solo no
publica la aplicación y esta configuración no funciona tal cual en Streamlit
Community Cloud. Para un despliegue público hay que adaptar cómo se sirven el
visor, la API y los archivos de datos.
