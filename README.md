# Generador de horarios

Aplicación web estática para generar horarios sin topes a partir de archivos Excel.

## Uso

Abre `index.html` en un navegador moderno y carga uno o más archivos `.xls` o `.xlsx`.
La aplicación no requiere instalación ni un servidor local.
Pulsa el botón `?` para ver la guía ilustrada para descargar y cargar la oferta Excel.
Pulsa una captura para ampliarla y vuelve a pulsarla para reducirla en el mismo lugar.
Mantén `Paso1.png` a `Paso4.png` junto a `index.html` para que se vean las imágenes.

### Ejecutar desde VS Code

Abre la carpeta del proyecto en VS Code, selecciona **Abrir Generador de Horarios en Edge**
en el menú **Ejecutar y depurar** y presiona `F5`. Esto abre `index.html` en Microsoft Edge.

Si usas el botón **Run Code** de la extensión Code Runner, la configuración del proyecto
también lo abre en el navegador predeterminado. HTML no se compila: el navegador interpreta
el archivo directamente.

La biblioteca SheetJS se carga desde un CDN, por lo que se necesita conexión a internet
para procesar y exportar archivos Excel.

La búsqueda revisa hasta 50.000 pasos y cede el hilo del navegador cada 500. Si alcanza ese
límite, la aplicación avisa que los resultados pueden estar incompletos.

## Sobre el código fuente

`index.html` está minificado para dificultar la lectura casual y reducir su tamaño. Esto no
protege el código: el navegador permite inspeccionarlo y el repositorio público de GitHub
también expone el archivo y su historial.
