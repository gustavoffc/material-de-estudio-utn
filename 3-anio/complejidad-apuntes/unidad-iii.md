### Divide y Vencerás
1) Plantear el problema de forma que pueda ser descompuesto en k subproblemas del mismo tipo, pero de menor tamaño. Si el tamaño de la entrada es n, hemos de conseguir dividir el problema en k subproblemas (donde 1 ≤ k ≤ n), cada uno con una entrada de tamaño $n_{k}$ y donde 0 ≤ $n_{k}$ < n. Esto es la División.
2) Luego se resuelve independientemente todos los subproblemas. Directamente si son elementales y recursivamente si no. Los elementales son los casos base.
3) Combinar las soluciones obtenidas en el paso anterior para construir la solución del problema original.

La complejidad ([[Unidad I]]) va a depender del procedimiento divide, el número k de Subproblemas y el tamaño $n_{k}$ de los subproblemas. El número k debe ser pequeño e independiente de una entrada determinada. Y cuando contienen sólo una llamada recursiva, es decir k = 1, hablaremos de algoritmos de simplificación.

#### Ventajas
- Consiguen reducir el tamaño del problema en cada paso, por lo que sus tiempos de ejecución suelen ser muy buenos.
- Adicionalmente se puede eliminar fácilmente la recursión mediante el uso de un bucle iterativo, lo que conlleva menores tiempos de ejecución y menor complejidad espacial al no utilizar la pila de recursión.
#### Eficiencia
El tiempo de ejecución se puede expresar mediante una ecuación de recurrencia del tipo: 
  ![](img/figura-3.png)
- a representa el número de subproblemas,
- n/b es el tamaño de cada uno de ellos,
- $cn^{k}$ representa el coste de descomponer el problema inicial en los a subproblemas y el de combinar las soluciones para producir la solución del problema original, o bien el de resolver un problema elemental.

#### Complejidad
![](img/figura-4.png)
Las diferencias surgen de los distintos valores que pueden tomar a y b, que en definitiva determinan el número de subproblemas y su tamaño.