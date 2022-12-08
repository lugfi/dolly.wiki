## Descargar los horarios del cuatrimetres
Los horarios que se utilizan son los que genera [Fede del Mazo](https://github.com/FdelMazo) para [Fiuba-Plan](https://github.com/FdelMazo/FIUBA-Plan). Los mismos están en formato `.js` y hay que pasarlos a formato `.json`(para eso se puede copiar el contenido del `.js` en una consola online de javascript y utilizar `JSON.stringify(objeto);`).

## Convertir los json de Del Mazo a los que utiliza Dolly
Para esto se deben colocar los archivos `carreras.json` y `horarios.json` en el mismo directorio que el script `conversion_horarios.py`(se encuentra en la raiz de Dolly) y ejecutarlo. El script genera un archivo llamado `Horarios_20212C.json` (para el caso del 2do cuatri del 2021), renombrar a `Horario_2Q2021.json` y mover a la carpeta `data`.

## Modificar archivos de Dolly
Modificar los siguientes archivos:
- `analitics/Analisis.py`: 
    + La variable `cuatrimestres` contiene la listas de los cuatrimestres para filtrar. Agregar el cuatri nuevo al final. (Aproximadamente linea 52)
    + Al final del archivo se encuentra el llamado a la función `analizar_cuatri`. Cambiar la ruta del archivo por la correspondiente al cuatrimestre que se quiere agregar.
- `resultados.html`:
    + Hay una alerta que avisa a los visitantes `'Cursos ordenados según <Cuatrimestre>'`. Cambiar el cuatrimestre por el que se quiere agregar. (Aproximadamente linea 112)


8-12-2022: Actualizar cuatrimestre:
docker exec -it contaniner-que-corre-el-cron analitics/analisis.sh

Luego borrar el cache del navegador antes de entrar a dolly