---
tags: [backend, pdf, debug, parser]
---

# PDF Parser — extracción y revisión

`pdf_parser.py` lee estadísticas de ventas e informes de situación. La detección de farmacia, tipo de documento y laboratorio conserva su comportamiento anterior.

## Límites de cada producto

`_layout` identifica las columnas en la cabecera de **cada página** y usa los rectángulos de las celdas cuando existen. Si no reconoce la tabla, aplica una lectura aproximada con el aviso `columnas_no_reconocidas`; esos datos no se consideran verificados.

`_product_blocks` delimita los productos mediante códigos y bandas de fondo. Sin bandas, usa la separación entre líneas y las filas de año. Si no puede decidir un límite con claridad, marca `limites_fila_inciertos`. Cada fragmento pertenece a un bloque: no se concatenan líneas mediante búsquedas hacia el producto anterior o siguiente.

`_description` recoge todas las líneas dentro de la celda de descripción. Los encabezados y los pies quedan fuera del cuerpo de la tabla. No se eliminan tamaños, colores, números de tono ni otras partes legítimas del nombre.

## Cifras desconocidas y validación

- `_integer` conserva signos negativos y cantidades grandes; un campo ilegible se devuelve como `None`, nunca como cero.
- Se conserva el total impreso y se compara exactamente con la suma de los doce meses. Una diferencia produce `total_discrepancia`.
- Stock, mínimo, meses o totales ausentes quedan señalados con `campo_ausente`.
- Los códigos repetidos conservan sus procedencias y generan un aviso.
- Los datos numéricos o límites dudosos impiden calcular pedidos automáticos. La interfaz y los PDF muestran «Revisar» para cantidades desconocidas.
- Un PDF de ventas sin productos legibles detiene la comparativa con un error que identifica la farmacia.

## Descripciones y procedencia

`compare_products` consulta las descripciones de ventas y situación de ambas farmacias. Prioriza candidatos con límites fiables y nombres válidos; una cadena más larga no gana por su longitud. Las diferencias entre fuentes se muestran para revisión.

Cada resultado conserva `sources`, `description_candidates` y `description_source`, con archivo, página, coordenadas, farmacia y tipo de informe. El panel del producto permite abrir la página original. Los nombres de archivo corresponden a los documentos subidos, no a archivos temporales internos.

Las descripciones se imprimen completas con altura de fila adaptable en los PDF de comparativa, plantilla y pedido.

`presentacion_inconsistente` distingue diferencias de cantidad, unidad o protección solar para el mismo código. Admite cantidades pegadas al nombre y compara unidades equivalentes (100 ml = 0,1 l) sin cambiar el texto original. Gramos y mililitros no se convierten entre sí. Los nombres alternativos y su procedencia permanecen disponibles para revisión.

## Controles del documento completo

Los extractores devuelven `DocumentProducts`, compatible con el diccionario anterior, y metadatos en `.metadata`. Cada página conserva su número de productos, clasificación, controles de pies y advertencias. Los pies «Totales» y «Suma y Sigue» se contrastan con las filas acumuladas hasta esa página; no se suman entre páginas. El resumen anual final se valida por año y por mes.

Una fila omitida, una página ilegible o un acumulado discrepante producen un aviso documental y suspenden los pedidos automáticos afectados. Las páginas que contienen únicamente criterios se reconocen como tales. Una tabla desconocida con criterios debajo sigue requiriendo revisión.

Se conserva el rango declarado y la opción «Mes actual». `compare_document_metadata` avisa cuando difieren los periodos o criterios de ventas entre farmacias. La web, el pedido y el PDF muestran los criterios sin recortar los meses ni inventar un periodo común. Las series de años distintos se alinean por año; ausencia de datos conserva valores desconocidos.

Ventana dentro de un solo año: si el PDF imprime un único año y su periodo declarado (Desde/Hasta) cae entero en ese año, no existe fila del año anterior por construcción. Esa ausencia no genera `campo_ausente:*_prev`, no cuenta en la comprobación de acumulados (`prev_outside_window` en los metadatos) y el pedido sugerido se calcula solo con el año impreso. El año anterior se muestra como desconocido, nunca como 0. Si no hay periodo declarado, o la ventana llega al año anterior y falta su fila, se mantiene el comportamiento estricto y se pide revisión.

El recuento de cada farmacia en la cabecera del PDF incluye la unión de ventas y situación, indicando aparte cuántos artículos aparecen en ventas. El stock de un código que figura en ambos informes no se suma dos veces. La columna «Parado» corresponde a los criterios originales del informe, que pueden ser días o fechas explícitas.

## Lectura visual alternativa

Si hay una clave Anthropic configurada, `_apply_vision_fallback` envía recortes de las filas dudosas a la lectura visual, con un máximo de ocho filas por documento. Solo acepta el mismo código y una estructura válida; los meses deben tener doce valores y cuadrar con el total impreso. No sobrescribe cifras ya verificadas para reparar únicamente un nombre.

Los errores del servicio o renderizador y las respuestas rechazadas quedan como avisos. Un nombre ausente en el propio original, como `8` o `07/2026`, no se completa por imaginación. Las filas que no se resuelven mantienen su estado de revisión.

Este mecanismo no garantiza todos los formatos posibles. Un documento nuevo con cabeceras, códigos o estructura desconocidos requiere revisión y un ejemplo visual antes de ampliar el lector. Los PDF completamente escaneados sin texto todavía necesitan una extracción visual completa aparte.

## Pruebas

Desde la raíz del proyecto, usando el Python del entorno instalado:

```bash
bin/python -B -m pytest -q -p no:cacheprovider
```

Las pruebas sintéticas cubren descripciones de varias líneas, códigos al principio o al final del bloque, páginas sin bandas, columnas desplazadas, negativos, cifras grandes, totales discrepantes, campos desconocidos, procedencia y respuestas visuales inválidas. El flujo de cuatro documentos comprueba subida, comparación, resultados y descarga sin contraseña.

Los originales privados de Interapothek no están en el repositorio. Para habilitar las regresiones verificadas visualmente:

```bash
PHARMACY_PDF_FIXTURE_DIR=/ruta/a/los/cuatro/originales bin/python -B -m pytest -q -p no:cacheprovider
```

Se han comprobado, entre otros, agua de 5000 ml, algodón de 50 g, cepillo coral, lipgloss Nº3, devoluciones negativas y stock negativo. Las ventas coinciden con los totales originales: Zarzuelo 539/1034 y Barris 700/1863 para 2026/2025.

La validación del corpus de varios laboratorios utiliza un manifiesto privado, fuera de Git:

```bash
PHARMACY_CORPUS_MANIFEST=exports/pdf-corpus/manifest.json bin/python -B -m pytest -q -p no:cacheprovider
```

Cada entrada contiene `path`, `kind_hint` (`sales`/`situation`) y `expected`: número de productos, stock, totales anuales en ventas y filas seleccionadas transcritas visualmente en `rows`. Los originales y sus cantidades quedan en el entorno local. Los casos públicos de regresión son sintéticos. Esta base permite comprobar cambios futuros; no constituye un entrenamiento de un modelo ni garantiza formatos aún no revisados.
