## Complejidad Algorítmica
Representa la cantidad de recursos que necesita un algoritmo para resolver un problema y por tanto permite determinar la eficiencia de dicho algoritmo.

#### Clasificación
- Complejidad Temporal: es el tiempo empleado por éste para ejecutarse y proporcionar un resultado a partir de los datos de entrada.
- Complejidad Espacial: Es la cantidad de memoria requerida (Suma total del espacio que ocupan las variables del algoritmo) antes, durante y después de su ejecución.

### Medida de la complejidad Temporal
La metodología no proporciona medidas absolutas sino medidas relativas al tamaño del problema. es independiente de la Máquina, Lenguaje de Programación, Compilador y de cualquier otro elemento de HW o SW que influya en el análisis. MAQUINA ABSTRACTA.

Se mide en Operaciones Elementales    
$T\left(n\right)=cf\left(n\right)$    
c = constante de proporcionalidad

Las Suma, Resta, Multiplicación, División, Asignación y Llamadas a procedimientos tienen un valor 1.
- La complejidad de un esquema condicional /de selección equivale a la complejidad de la alternativa más compleja mas la complejidad de la evaluación de la condición.
- La complejidad de un esquema iterativo equivale a la multiplicación de la complejidad interna del bucle por el número de iteraciones
#### Principio de Invarianza
El tiempo de ejecución de dos implementaciones distintas de un algoritmo dado no va a diferir más que en una constante multiplicativa.  ($T1(n) <= C * T2(n)$)
#### Criterios
Se tienen en cuenta 3 criterios:
- T(n) en el mejor de los casos
- T(n) en el caso promedio
- T(n) en el peor de los casos, que es el que se usa la mayoría de las veces

#### Comportamiento Asintótico
El comportamiento asintótico se representa de la siguiente manera O(g(n)), siendo n el tamaño del problema, g la forma o la función de crecimiento asintótico, y O el orden de crecimiento.

Sea una función f(n)= tiempo de ejecución del algoritmo, decimos que dicha función es O(g(n)) si se cumple que existe una constante c > 0 y un número $n_0$  (que no depende de n) tales que:
**f(n) / g(n) <= c para todo $n_0$ <= n

O(g(n)) esta formado por todas aquellas funciones f(n) que crecen a un ritmo menor o igual a g(n).

### Ordenes de Complejidad Usuales
![](img/figura-1.png)
![](img/figura-2.png)
[[]]