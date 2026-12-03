## Contexto del análisis

Desarrollé este informe para Sportlife Plaza Norte con el objetivo de dar seguimiento a dos preguntas de negocio: ¿en qué periodos y franjas horarias se concentra la no renovación de membresías? ¿Qué aspectos de la atención de los entrenadores reciben una mayor proporción de valoraciones desfavorables?
Para responderlas, estructuré el informe en dos vistas. 
- El **Resumen ejecutivo** permite monitorear la no renovación, comparar franjas horarias y revisar la evolución mensual.
- El **Detalle de entrenadores** permite revisar las valoraciones desfavorables por mes, entrenador y aspecto evaluado: trato, orientación y seguimiento.

El propósito fue facilitar la priorización de revisiones operativas. Cada vista muestra el porcentaje junto con el volumen de ciclos o valoraciones que lo sustenta, para que el equipo pueda interpretar el indicador antes de decidir qué segmento revisar.

## Dashboards de análisis

Desarrollé dos vistas interactivas para analizar la no renovación de membresías y las valoraciones de los socios sobre la atención de los entrenadores.

## Resumen ejecutivo
<p align="center">
  <img src="assets/E1.png" width="100%">
</p>

El dashboard muestra la proporción de ciclos de membresía que no se renovaron al día 30. Las tarjetas presentan el porcentaje junto con el total de ciclos y el número de no renovaciones, de modo que el usuario puede interpretar el indicador con su volumen de referencia.
El gráfico de columnas permite comparar los porcentajes favorable y desfavorable por franja habitual. Los filtros por mes y franja permiten acotar el análisis al segmento de interés.

## Detalle de entrenadores
<p align="center">
  <img src="assets/E2.png" width="100%">
</p>

El dashboard permite identificar en qué aspectos de la atención se concentra la proporción de valoraciones desfavorables. El gráfico de barras compara trato, orientación y seguimiento por entrenador. Las tarjetas muestran el número de encuestas válidas, el total de valoraciones válidas y las valoraciones desfavorables.
Los filtros por mes, entrenador y aspecto permiten revisar el porcentaje junto con el número de valoraciones que lo sustenta. Por ejemplo, el tablero permite aislar las valoraciones de orientación de un entrenador durante un mes específico.

## Tecnología y decisiones de diseño

Usé **Power BI** para combinar indicadores, series temporales y comparaciones por categoría en un mismo informe. Las segmentaciones permiten pasar de una lectura general a un periodo o grupo específico sin salir de la vista. Los botones de navegación conectan el resumen ejecutivo con el detalle de entrenadores, y el botón de restablecimiento permite limpiar los filtros de la vista de detalle.
