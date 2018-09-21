# Algoritmos de Lógica del Juego

## El algoritmo utilizado para encontrar poligonos en el "grid" dentro de otros poligonos 
- Se inicia con una lista que contiene las coordenadas del poligono y las coordenadas de los dots a analizar.
- Se saca por medio de una funcion que devuelve las "x" minima y maxima para dar un rango para compararar con cada dot.
- Se realiza el mismo calculo con "y" de los dots.
- Al tener ambos rango se verifica cada dot con los rangos (es decir se compara que este en el rango) y luego si alguno lanza que no se encuentra en la figura el algoritmo se detiene y no se toma en cuenta la figura para el calculo.

## Algoritmo para buscar líneas en la malla
- Hacer una lista con todos los puntos que se encuentren utilizados en la malla.
- Con el primer punto de la lista, revisar todos los otros puntos con las siguentes fórmulas:\
       *revisar el siguente si (x1 == x2) y (y1 == y2)\
       *Línea horizontal si (x1 == x2) y (y1+1 == y2)\
       *línea Verticar si (x1+1 == x2) y (y1 == y2)\
       *Líneas verticales si (x1+1 == x2) y (y1+1 == y2) ó (x1-1 == x2) y (y1-1 == y2)\
- Si se obtiene alguno de estos resultados es correcto se guarda en una lista de lados, llamado ListSides, además esta guarda el primer punto que encontró como strart y el segundo encontrado como finish.
- Se repiten pasos anteriores con el siguente punto, hasta acabar con la lista.
**NOTA:** Cundo una figura tiene en alguno de sus lados un triángulo con su hipotenusa con pendiente positiva, este algoritmo no funciona, que que su, por la forma en que el algoritmo de busqueda de líneas esta hecho, pondrá el inicio donde devería ser el final y viceversa, por lo tanto estos se crearán con el start en finish y finish en start. (Este problema aparecio a la hora de crear el algoritmo de buqueda de Polígonos).

## Algoritmo para buscar Polígonos en la malla
Para encontrar poligonos se utiliza la lista previamente creada de líneas, esta revisara esta lista y no la malla. El algoritmo funciona de la siguiente manera:
- Primero comienza con el primer elemento de la lista.
- A este, se le apica un algoritmo, el cual busca en la lista de Lados(ListSides), uno que tenga como punto start el mismo del que esta en revision, pero con diferente finish, para que no sea el mismo. Si este lado existe, se guarda en una variable, además, si existe significa que tenemos una esquina de la figura.
- A los dos lados guardados, se les aplica una funcion a cada uno, consiste en:\
           * Buscar un side que tenga como start el finish del lado investigado\
           * Si hay un side con estas caracteristicas se busca otro, pero ahora usando como referencia el side encontrado\
           * Esto se hace hasta que cada no exista otro side con las mismas caracteristicas.
- Cuando se terminaron de verificar los dos lados, vamos a terminar con dos lados más, los cuales son los lados que cumplen con las caracteristicas anteriores, si estas no son nulas, y sus finish son el mismo punto, hemos encontrado la esquina opuesta del polígono. Por lo tanto se forma una figura.
-Los lados encontrados se les asigna un estado de en uso, para contar puntos y utilizar información para otras funciones.

# Algoritmos de Interfaz Gráfica

## Algoritmo para dibujar los puntos en el lugar correspondiente

* Se utilizará la siguiente nomenclatura para poder explicar el algoritmo:
  * Width (w): largo del área de juego.
  * Height (h): alto del área de juego.
  * Padding X (padX): margen horizontal entre extremo del área de juego y la matriz de puntos.
  * Padding Y (padY): margen vertical entre extremo del área de juego y la matriz de puntos.
  * Distance X (distX): distancia horizontal entre todos los puntos.
  * Distance Y (distY): distancia vertical entre todos los puntos.
  * Number of rows (rowNum): número de filas en matriz de puntos.
  * Number of columns (colNum): número de columnas en matriz de puntos.
  * Current row (row): fila del punto a dibujar.
  * Current column (col): columna del punto a dibujar.
  * Position X (posX): posición en X del punto que se quiere dibujar.
  * Position Y (posY): posición en Y del punto que se quiere dibujar.

* Se genera aleatoriamente colNum y rowNum, dentro de un rango predefinido.

* w y h se determinan según sea el tamaño de la ventana.

* padX y padY son constantes.

* distX y distY se determinan según las dimensiones de w y h. Para distX, se le resta al ancho del área de juego el márgen que se desea que es 2 * padX, y ese valor se divide entre las celdas que caben en ese espacio, el cual es colNum - 1:
   * distX = round((w - 2 * padX)/(colNum - 1))

* Igual con distY:
   * distY = round((h - 2 * padY)/(rowNum - 1))

* Para determinar posición del punto a dibujar respecto a la esquina superior izquierda, se debe revisar cada punto por fila y por columna, y se dibujan, en el ejemplo de posición horizontal, una distancia de margen horizontal más la columna actual por la distancia horizontal entre puntos:
   * posX = padX + distX * col

* Igual para posY:
   * posY = padY + distY * row

## Algoritmo para determinar si jugador hizo clic cerca de un punto

* Se utilizará la siguiente nomenclatura para poder explicar el algoritmo:
  * Distance X (distX): distancia horizontal entre todos los puntos.
  * Distance Y (distY): distancia vertical entre todos los puntos.
  * Position Mouse X (mouseX): posición actual del cursor del mouse en X.
  * Position Mouse Y (mouseY): posición actual del cursor del mouse en Y.
  * Allowed distance X (allowX): 2 veces la distancia horizontal respecto a un punto en la que se considera que se eligió ese punto para comenzar/terminar una línea.
  * Allowed distance Y (allowY): 2 veces la distancia vertical respecto a un punto en la que se considera que se eligió ese punto para comenzar/terminar una línea.

* Si el jugador hace clic dentro del área de juego, se obtiene mouseX y mouse Y.

* Para el ejemplo del eje horizontal:

* Si se obtiene el residuo de dividir posX por distX, se tiene una forma relativa al punto con el cual comparar, sin embargo, no sirve aun ya que si el cursor está cercano al punto por la izquierda, el calculo resulta ser un poco menos de distX, mientras que si está cercano por la derecha, tal cálculo resulta ser un poco más de 0, y existe una discontinuidad entre estos 2 donde se encuentra exactamente el punto. Para resolver este problema, se agrega un offset de distX / 2 a posX, para que al hacer clic en las cercanías de un punto, este registre un valor que puede estar entre un poco menos de la mitad de distX, y un poco más de la mitad de distX, rango cuyos valores son continuos, y se pueden comparar con la mitad de distX.
* El resultado se compara con distX / 2 con un offset a la izquierda y a la derecha de allowX medios, es decir, verifica si está dentro de un rectángulo de ancho allowX (y alto allowY) con el punto en el centro geométrico.
* Se realizan las siguientes comparaciones, de las cuales ambas deben ser ciertas, y significa que el cursor está cercano al punto a elegir cuando se hizo clic:
  * mouseX debe ser mayor al offset izquierdo:
    *  (mouseX + distX / 2) % distX > (distX - allowX)/2
  * mouseX debe ser menor al offset derecho:
    * (mouseX + distX / 2) % distX < (distX + allowX)/2

* Igualmente con el eje vertical:
  * mouseY debe ser mayor al offset superior (Y menor):
    *  (mouseY + distY / 2) % distY > (distY - allowY)/2
  * mouseY debe ser menor al offset inferior (Y mayor):
    * (mouseY + distY / 2) % distY < (distY + allowY)/2




















