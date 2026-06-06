# Herramienta CSV de clientes

Pagina estatica para trabajar con archivos CSV directamente en el navegador.

## Funciones

- Dividir un CSV en varios archivos segun una cantidad de filas.
- Limpiar un CSV base comparandolo contra uno o mas CSV acumulados.
- Descargar el CSV limpio final con una sola columna y encabezado `Cliente`.

No usa backend, dependencias externas ni proceso de build.

## Uso

### Dividir CSV

1. Abre la pagina.
2. Carga un archivo `.csv`.
3. Escribe la cantidad de filas por archivo.
4. Deja activada la opcion de repetir encabezado si quieres que cada parte conserve la primera fila.
5. Haz clic en `Dividir CSV`.
6. Descarga cada parte o usa `Descargar todos`.

### Limpiar CSV base contra acumulados

1. Carga el `CSV base`.
2. Carga uno o mas `CSV acumulados`.
3. Haz clic en `Limpiar base`.
4. Revisa los conteos de clientes detectados, eliminados y finales.
5. Descarga `clientes_limpios.csv`.

Para la limpieza, cada archivo debe tener en la primera columna el encabezado `Cliente`, `Clientes` o `ClientCode`.
Los clientes se tratan siempre como texto: no se convierten a numero, se recortan espacios y se conservan ceros iniciales.
El CSV generado conserva siempre el encabezado `Cliente`.

## Despliegue en GitHub Pages

El workflow esta en `.github/workflows/pages.yml` y publica los archivos estaticos del repositorio sin build.

Para activarlo:

1. En GitHub, entra a `Settings` > `Pages`.
2. En `Build and deployment`, selecciona `GitHub Actions` como fuente.
3. Haz push a la rama `main`.
4. GitHub Actions ejecutara el workflow `Deploy GitHub Pages` y publicara la pagina.

Si cambias la rama principal del repositorio a `master`, actualiza `branches` en `.github/workflows/pages.yml`.
