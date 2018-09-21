# Algoritmos Utilizados

El algoritmo utilizado para encontrar poligonos en el "grid" dentro de otros poligonos es el siguiente: 
- Se inicia con una lista que contiene las coordenadas del poligono y las coordenadas de los dots a analizar.
- Se saca por medio de una funcion que devuelve las x minima y maxima para dar un rango para compararar con cada dot.
- Se realiza el mismo calculo con y de los dots.
- Al tener ambos rango se verifica cada dot con los rangos y luego si alguno lanza que no se encuentra el la figura el algoritmo se detiene y no se toma en cuenta la figura para el calculo.

Algoritmo para buscar líneas en las malla:
-Hacer una lista con todos los puntos que se encuentren utilizados en la malla.
-