# tfm-vision-documental
Prototipo de análisis estructural de PDF y extracción de datos de pedidos mediante YOLOv8

# Análisis estructural de documentos con YOLOv8

Repositorio del Trabajo Fin de Máster en Inteligencia Artificial. El proyecto estudia cómo utilizar un detector de regiones documentales para localizar tablas y otros elementos de un PDF, y en qué condiciones esas detecciones ayudan a recuperar datos de pedidos comerciales.

El trabajo parte del entrenamiento de YOLOv8n y YOLOv8s con DocLayNet. Después compara el detector seleccionado con una versión ajustada a pedidos comerciales y evalúa cómo cambia la extracción al leer la página completa o las regiones detectadas. La lectura se realiza con RapidOCR cuando la página es una imagen y con PyMuPDF cuando el PDF dispone de texto seleccionable.

## Cuadernos del repositorio

| Cuaderno | Contenido |
|---|---|
| `TFE_entrenamiento_DocLayNet_colab.ipynb` | Prepara la muestra de DocLayNet, entrena YOLOv8n y YOLOv8s y compara ambas variantes. La selección se realiza en validación y el rendimiento final se comprueba en la partición de prueba. |
| `TFE_DocLayNet_adaptacion_pedidos_piloto_v2.ipynb` | Ajusta YOLOv8s con páginas anotadas de pedidos comerciales y registra la configuración efectiva del entrenamiento. |
| `TFE_DocLayNet_comparacion_familias_73.ipynb` | Compara los pesos originales y adaptados sobre los mismos grupos de páginas anotadas. |
| `TFE_DocLayNet_evaluacion_final_FACIL.ipynb` | Evalúa las dos versiones del detector en la familia reservada para la prueba final. |
| `TFE_DocLayNet_prueba_resolucion_768_1024.ipynb` | Compara el efecto de utilizar tamaños de entrada de 768 y 1024 píxeles. |
| `TFE_BULTEN_OCR_combinado.ipynb` | Compara el OCR de página completa, el OCR aplicado a los recortes de YOLOv8s y una estrategia que combina las dos lecturas. Corresponde a la familia A. |
| `TFE_KAMAX_Alemania_orientacion.ipynb` | Compara las detecciones antes y después de girar la página. Corresponde a una de las pruebas de la familia B. |
| `TFE_FACIL_texto_y_recortes.ipynb` | Compara la lectura del texto seleccionable de la página completa con la lectura de las regiones detectadas. Corresponde a la familia C. |

## Ejecución en Google Colab

1. Abrir `TFE_entrenamiento_DocLayNet_colab.ipynb` en Google Colab y seleccionar un entorno de ejecución con GPU.
2. Ejecutar las secciones de instalación y preparación de los datos. El cuaderno descarga la muestra del conjunto oficial de DocLayNet y guarda en Google Drive la configuración, los pesos y los resultados de las ejecuciones.
3. Activar los interruptores del cuaderno para ejecutar los entrenamientos y las evaluaciones en el orden indicado. La evaluación en la partición de prueba se realiza una vez fijada la selección en validación.
4. Para consultar las pruebas posteriores, abrir el cuaderno correspondiente. Cada cuaderno indica qué pesos y archivos de entrada necesita.

Las dependencias se especifican en las celdas de instalación de cada cuaderno. El conjunto público está disponible en el [repositorio oficial de DocLayNet](https://github.com/DS4SD/DocLayNet).

## Disponibilidad de los datos

Los pedidos comerciales se utilizaron exclusivamente en las pruebas del prototipo. Por confidencialidad, el repositorio excluye los PDF originales, sus imágenes y anotaciones, y las salidas que contienen datos comerciales.

El entrenamiento y la evaluación sobre DocLayNet pueden reproducirse a partir del conjunto público. Los cuadernos de adaptación y de pruebas con pedidos documentan el procedimiento empleado. Repetir esas ejecuciones con los mismos documentos requiere acceso a los conjuntos privados utilizados en el TFM.
