# Organizador de Descargas

Scripts en Python para mantener ordenada la PC (Windows):

- **`main.py`**: organiza los archivos de Descargas y Escritorio en carpetas por tipo (Documentos, Imágenes, Audio, Video, Instaladores, Comprimidos, Otros). Los documentos se clasifican además por materia/tema usando Claude, a partir de su contenido.
- **`vigilar.py`**: deja corriendo un vigilante que organiza cada archivo apenas aparece (ignora descargas en curso).
- **`clasificar_documentos_existentes.py`**: reclasifica los documentos que ya estaban sueltos dentro de `Documentos/`.
- **`mantenimiento.py`**: limpieza a demanda (temporales, duplicados, programas instalados). Por defecto **solo simula**; para que actúe hay que pasar `--ejecutar`. Los duplicados nunca se borran: se mueven a `Desktop/revision_duplicados` para revisarlos.
- **`organizar.bat`**: atajo para correr `main.py` con doble clic.

## Instalación

```bash
pip install -r requirements.txt
```

La clasificación de documentos usa la API de Anthropic: definir la variable de entorno `ANTHROPIC_API_KEY` (nunca guardarla en el repo).

## Configuración

`config.json` define qué carpetas organizar y qué extensiones van a cada categoría.

## Uso

```bash
python main.py                      # organiza una vez
python vigilar.py                   # organiza en tiempo real
python mantenimiento.py             # simula la limpieza
python mantenimiento.py --ejecutar  # limpia de verdad
```

Los registros quedan en `organizador.log` (ignorado por git).
