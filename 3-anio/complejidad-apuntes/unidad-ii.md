### Métodos de Ordenamiento
En cuanto a la cantidad de comparaciones que se realizan en un algoritmo se puede clasificar en:
- Directos de orden O ($N^2$): tienen la característica de que su resolución es mas corta, de fácil elaboración y comprensión , aunque son ineficientes cuando el número de elementos de un arreglo N es mediano o considerablemente grande.
- Logarítmicos de orden $O\left(N*\log N\right)$: Son más complejos con respecto a los directos, pero requieren menos comparaciones y movimientos para ordenar sus elementos, pero su elaboración y comprensión resulta más sofisticada y abstracta.

La eficiencia entre los distintos métodos se mide por el tiempo de ejecución del algoritmo y este depende fundamentalmente del número de comparaciones y movimientos que se realicen entre sus elementos. Entonces cuando N es pequeño debe utilizarse métodos directos y cuando N es mediana o grande deben emplearse métodos logarítmicos.

#### Métodos:
##### Directos:
- ##### Ordenación por Intercambio Directo (Burbuja)
  Se recorre sucesivamente la lista o arreglo, comparando pares sucesivos de elementos adyacentes, permutando los pares desordenados.  Se realizan (n-1) pasadas, transportando en cada pasada el menor o mayor elemento (según sea el caso) a su posición ideal. Al final de las (n-1) pasadas los elementos del arreglo estarán ordenados.
  ![](img/figura-5.png)

- ##### Ordenación por Selección (Obtención sucesivas de menores)
  Busca o selecciona el elemento menor del arreglo y lo coloca en la primera posición, si el ordenamiento es ascendente. Luego busca el segundo elemento mas pequeño y lo ubica en la segunda posición y así sucesivamente hasta llegar al último elemento. La cantidad total de comparaciones la expresamos de la siguiente manera:
  $C = (n-1) + (n-2) + ...... + 2 + 1 = n * (n-1) / 2$ 
  Que es igual a:
  $C=n^2-n/2$
  ![](img/figura-6.png)

- ##### Ordenación por Inserción (Baraja)
  
##### Logarítmicos:
- Método de Shell (Inserción con incrementos decrecientes)
- Método de QuickSort (Clasificación Rápida)
- Método del Montículo

