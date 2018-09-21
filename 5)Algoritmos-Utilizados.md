# Algoritmos Utilizados

El algoritmo utilizado para encontrar poligonos en el "grid" dentro de otros poligonos es el siguiente: 
- Se inicia con una lista que contiene las coordenadas del poligono y las coordenadas de los dots a analizar.
- Se saca por medio de una funcion que devuelve las "x" minima y maxima para dar un rango para compararar con cada dot.
- Se realiza el mismo calculo con "y" de los dots.
- Al tener ambos rango se verifica cada dot con los rangos (es decir se compara que este en el rango) y luego si alguno lanza que no se encuentra en la figura el algoritmo se detiene y no se toma en cuenta la figura para el calculo.

Algoritmo para buscar líneas en la malla:
- Hacer una lista con todos los puntos que se encuentren utilizados en la malla.
- Con el primer punto de la lista, revisar todos los otros puntos con las siguentes fórmulas:\
   *revisar el siguente si (x1 == x2) y (y1 == y2)\
   *Línea horizontal si (x1 == x2) y (y1+1 == y2)\
   *línea Verticar si (x1+1 == x2) y (y1 == y2)\
   *Líneas verticales si (x1+1 == x2) y (y1+1 == y2) ó (x1-1 == x2) y (y1-1 == y2)\
- Si se obtiene alguno de estos resultados es correcto se guarda en una lista de lados
- Se repite con el siguente punto, hasta acabar con la lista.

Algoritmo para buscar Polígonos en la malla:
