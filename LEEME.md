# Presentación "Herramientas de gestión financiera" en Streamlit

## Archivos
- `app.py`: la app de Streamlit que muestra la presentación.
- `presentacion.html`: la presentación. Para actualizarla, reemplazá este archivo por la versión nueva con el mismo nombre.
- `requirements.txt` y `.streamlit/config.toml`: configuración.

## Publicar (una sola vez)
1. Entrá a github.com, creá un repositorio nuevo (por ejemplo `criteria-pymes`) y subí todos estos archivos, incluida la carpeta `.streamlit`.
2. Entrá a share.streamlit.io con tu cuenta de GitHub y tocá **Create app** → **Deploy a public app from GitHub**.
3. Elegí el repositorio, la rama `main` y el archivo `app.py`.
4. En **App URL** podés elegir la dirección, por ejemplo `criteria-pymes.streamlit.app`.
5. Tocá **Deploy**. En uno o dos minutos queda online y cualquiera con el link la puede ver.

## Actualizar la presentación
Reemplazá `presentacion.html` en GitHub (Add file → Upload files, con el mismo nombre). Streamlit toma el cambio solo en unos segundos; el link no cambia.

## Probar en tu compu (opcional)
    pip install streamlit
    streamlit run app.py

## Notas
- Para usar las flechas del teclado y los atajos (M índice, L láser, D lápiz), primero hacé un click sobre la presentación.
- Si la presentación queda chica o cortada, cambiá el número `ALTO` en `app.py`.
