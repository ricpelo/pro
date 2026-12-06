---
title:
- |
  Boletín de ejercicios de repaso del primer trimestre
author:
- |
  Ricardo Pérez López\
  IES Doñana
---

# Listas, Tuplas y Cadenas

1. **Racha de ceros**

   Escribir en Python una función pura llamada `max_ceros_consecutivos` con la
   siguiente signatura:

   ```python
   max_ceros_consecutivos(lista: list[int]) -> int
   ```

   que reciba una lista de números enteros y devuelva la longitud máxima de una
   secuencia contigua de ceros (0) dentro de la lista. Si no hay ningún cero o
   la lista está vacía, devolverá 0.

   ```python
   >>> max_ceros_consecutivos([1, 0, 0, 2, 0, 0, 0, 4, 0])
   3
   >>> max_ceros_consecutivos([1, 2, 3])
   0
   ```

2. **Segundo mayor distinto**

   Escribir en Python una función pura llamada `segundo_mayor` con la siguiente
   signatura:

   ```python
   segundo_mayor(numeros: list[int]) -> int | None
   ```

   que reciba una lista de enteros y devuelva el segundo valor más grande
   (estrictamente menor que el máximo absoluto). Si todos los elementos son
   iguales o la lista tiene menos de 2 elementos, devolverá `None`.

   ```python
   >>> segundo_mayor([4, 9, 2, 9, 7, 5])
   7
   >>> segundo_mayor([5, 5, 5])
   None
   ```

3. **Comprimir cadena (_RLE_)**

   Escribir en Python una función pura llamada `comprimir_cadena` con la
   siguiente signatura:

   ```python
   comprimir_cadena(texto: str) -> str
   ```

   que reciba una cadena de caracteres y la devuelva comprimida indicando cada
   carácter seguido del número de veces consecutivas que aparece. Si el
   carácter aparece una sola vez, también se incluirá el 1.

   ```python
   >>> comprimir_cadena("aaabbcdddda")
   'a3b2c1d4a1'
   >>> comprimir_cadena("")
   ''
   ```

4. **Descomprimir cadena (_RLE_)**

   Escribir en Python una función pura llamada `descomprimir_cadena` con la
   siguiente signatura:

   ```python
   descomprimir_cadena(codigo: str) -> str
   ```

   que realice la operación inversa al ejercicio anterior, asumiendo que cada
   carácter va seguido de un único dígito del 1 al 9.

   ```python
   >>> descomprimir_cadena("a3b2c1d4")
   'aaabbcdddd'
   >>> descomprimir_cadena("")
   ''
   ```

5. **Filtrar y ordenar palabras por longitud**

   Escribir en Python una función pura llamada `palabras_largas` con la
   siguiente signatura:

   ```python
   palabras_largas(frase: str, min_len: int) -> list[str]
   ```

   que reciba una frase (palabras separadas por espacios) y un entero
   `min_len`, y devuelva una lista con las palabras que tengan una longitud
   mayor o igual a `min_len`, sin repetir palabras (conservando su primera
   aparición y respetando mayúsculas/minúsculas).

   ```python
   >>> palabras_largas("el sol brilla y el cielo brilla mucho", 5)
   ['brilla', 'cielo', 'mucho']
   ```

6. **Sublista de suma máxima de tamaño fijo**

   Escribir en Python una función pura llamada `max_suma_ventana` con la
   siguiente signatura:

   ```python
   max_suma_ventana(numeros: list[int], k: int) -> list[int]
   ```

   que reciba una lista de enteros y un entero positivo `k`, y devuelva la
   sublista contigua de longitud `k` cuya suma de elementos sea máxima. En caso
   de empate, devolverá la primera que aparezca. Si $\texttt{k} \le 0$ o
   $\texttt{k} > \texttt{len}(\texttt{numeros})$, devolverá `[]`.

   ```python
   >>> max_suma_ventana([2, 1, 5, 1, 3, 2], 3)
   [5, 1, 3]
   >>> max_suma_ventana([1, 2], 4)
   []
   ```

# Matrices (listas de listas)

7. **Suma de diagonales**

   Escribir en Python una función pura llamada `suma_diagonales` con la
   siguiente signatura:

   ```python
   suma_diagonales(matriz: list[list[int]]) -> tuple[int, int]
   ```

   que reciba una matriz cuadrada de $n \times n$ enteros y devuelva una tupla
   (_suma_principal_, _suma_secundaria_) con la suma de los elementos de su
   diagonal principal y de su diagonal secundaria. Si la matriz está vacía,
   devolverá !PYTHON((0, 0)).

   ```python
   >>> suma_diagonales([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
   (15, 15)
   >>> suma_diagonales([[2, 10], [5, 8]])
   (10, 15)
   ```

8. **Rotar matriz 90 grados a la derecha**

   Escribir en Python una función pura llamada `rotar_90_derecha` con la
   siguiente signatura:

   ```python
   rotar_90_derecha(matriz: list[list[Any]]) -> list[list[Any]]
   ```

   que reciba una matriz cuadrada de $n \times n$ elementos y devuelva una
   nueva matriz rotada 90 grados en sentido horario.

   ```python
   >>> rotar_90_derecha([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
   [[7, 4, 1], [8, 5, 2], [9, 6, 3]]
   ```

9. **Bordes de una matriz**

   Escribir en Python una función pura llamada `marco_matriz` con la siguiente
   signatura:

   ```python
   marco_matriz(n: int, m: int) -> list[list[int]]
   ```

   que reciba dos enteros positivos $n$ (filas) y $m$ (columnas), y devuelva
   una matriz de $n \times m$ formada por unos (1) en todo su borde exterior y
   ceros (0) en su interior.

   ```python
   >>> marco_matriz(4, 5)
   [[1, 1, 1, 1, 1], [1, 0, 0, 0, 1], [1, 0, 0, 0, 1], [1, 1, 1, 1, 1]]
   ```

10. **Es cuadrado mágico**

    Escribir en Python una función pura llamada `es_cuadrado_magico` con la
    siguiente signatura:

    ```python
    es_cuadrado_magico(matriz: list[list[int]]) -> bool
    ```

    que reciba una matriz cuadrada de $n \times n$ enteros ($n \ge 1$) y
    devuelva !PYTHON(True) si la suma de cada fila, cada columna y ambas
    diagonales principales da exactamente el mismo valor, o !PYTHON(False) en
    caso contrario.

    ```python
    >>> es_cuadrado_magico([[8, 1, 6], [3, 5, 7], [4, 9, 2]])
    True
    >>> es_cuadrado_magico([[1, 2], [3, 4]])
    False
    ```

# Recursividad pura

11. **Suma de dígitos recursiva**

    Escribir en Python una función llamada `suma_digitos` con la siguiente
    signatura:

    ```python
    suma_digitos(n: int) -> int
    ```

    que sea pura y recursiva, que reciba un número entero no negativo `n` y
    devuelva la suma de todos sus dígitos sin convertir el número a cadena.

    ```python
    >>> suma_digitos(4825)
    19
    >>> suma_digitos(0)
    0
    ```

12. **Potencia recursiva**

    Escribir en Python una función llamada `potencia` con la siguiente
    signatura:

    ```
    potencia(base: int, exp: int) -> int
    ```

    que sea pura y recursiva, que reciba dos enteros ($\texttt{exp} \ge 0$) y
    calcule `base` elevado a `exp` sin utilizar el operador `**` ni la función
    !PYTHON(pow).

    ```python
    >>> potencia(2, 5)
    32
    >>> potencia(7, 0)
    1
    ```


13. **Contar apariciones en lista anidada**


    Escribir en Python una función llamada `contar_valor_anidado` con la
    siguiente signatura:

    ```python
    contar_valor_anidado(lista: list[Any], objetivo: Any) -> int
    ```

    que sea pura y recursiva, que reciba una lista (que puede contener otras
    listas anidadas a cualquier profundidad) y un valor `objetivo`, y devuelva
    cuántas veces aparece `objetivo` en total en todos los niveles.

    ```python
    >>> contar_valor_anidado([1, [2, [1, 3], 1], [4, [1]]], 1)
    4
    >>> contar_valor_anidado(['a', ['b', 'c']], 'z')
    0
    ```

14. **Máximo en lista anidada**

    Escribir en Python una función llamada `maximo_anidado` con la siguiente
    signatura:

    ```python
    maximo_anidado(lista: list[Any]) -> int
    ```

    que sea pura y recursiva, que reciba una lista no vacía de números enteros
    que puede contener sublistas anidadas (todas no vacías) y devuelva el mayor
    número entero de toda la estructura.

    ```python
    >>> maximo_anidado([3, [15, [2, 28], 7], 10])
    28
    >>> maximo_anidado([[-5, -2], -10])
    -2
    ```

15. **Reemplazar elemento recursivamente**

    Escribir en Python una función llamada `reemplazar_rec` con la siguiente
    signatura:

    ```python
    reemplazar_rec(lista: list[Any], viejo: Any, nuevo: Any) -> list[Any]
    ```

    que sea pura y recursiva, que reciba una lista (posiblemente con sublistas
    anidadas) y devuelva una nueva lista con la misma estructura donde cada
    aparición de `viejo` haya sido sustituida por `nuevo`.

    ```python
    >>> reemplazar_rec([1, [2, 1, [3, 1]], 4], 1, 99)
    [99, [2, 99, [3, 99]], 4]
    ```

16. **Comprobar si una lista está ordenada recursivamente**

    Escribir en Python una función llamada `esta_ordenada_rec` con la siguiente
    signatura:

    ```python
    esta_ordenada_rec(lista: list[int]) -> bool
    ```

    que sea pura y recursiva, que reciba una lista de enteros y devuelva
    !PYTHON(True) si está ordenada de forma no decreciente (!PYTHON(lista[i])
    $\le$ !PYTHON(lista[i + 1])), o !PYTHON(False) en caso contrario.

    ```python
    >>> esta_ordenada_rec([1, 2, 2, 5, 9])
    True
    >>> esta_ordenada_rec([1, 4, 3, 5])
    False
    ```

# Aritmética, fracciones y tuplas

17. **Simplificar fracción**

    Escribir en Python una función pura llamada `simplificar_fracc` con la
    siguiente signatura:

    ```python
    simplificar_fracc(fracc: tuple[int, int]) -> tuple[int, int]
    ```

    que reciba una tupla (_numerador_, _denominador_) con $_denominador_ \ne 0$
    y devuelva la fracción irreducible equivalente, garantizando que el
    denominador sea siempre positivo y que si el numerador es 0, devuelva
    !PYTHON((0, 1)).

    ```python
    >>> simplificar_fracc((12, -18))
    (-2, 3)
    >>> simplificar_fracc((0, -5))
    (0, 1)
    ```

18. **Comparar fracciones**

    Escribir en Python una función pura llamada `comparar_fracc` con la
    siguiente signatura:

    ```python
    comprar_fracc(tpl1: tuple[int, int], tpl2: tuple[int, int]) -> int
    ```

    que reciba dos fracciones con denominadores positivos y devuelva -1 si la
    primera es menor que la segunda, 0 si son equivalentes, o 1 si la primera
    es mayor que la segunda (sin utilizar números decimales ni !PYTHON(float)
    para evitar errores de precisión).

    ```python
    >>> comparar_fracc((1, 3), (2, 5))
    -1
    >>> comparar_fracc((2, 4), (3, 6))
    0
    >>> comparar_fracc((3, 4), (2, 3))
    1
    ```

19. **Descomposición en factores primos**

    Escribir en Python una función pura llamada `factores_primos` con la
    siguiente signatura:

    ```python
    factores_primos(n: int) -> list[tuple[int, int]]
    ```

    que reciba un número entero $\texttt{n} > 1$ y devuelva una lista de tuplas
    (_factor_, _exponente_) ordenada de menor a mayor factor primo,
    correspondiente a su descomposición factorial.

    ```python
    >>> factores_primos(360)
    [(2, 3), (3, 2), (5, 1)] # 2^3 * 3^2 * 5^1 = 360
    >>> factores_primos(13)
    [(13, 1)]
    ```

20. **Suma de polinomios representados como listas de tuplas**

    Escribir en Python una función pura llamada `sumar_polinomios` con la
    siguiente signatura:

    ```python
    sumar_polinomios(p1: list[tuple[int, int]], p2: list[tuple[int, int]]) ->
        list[tuple[int, int]]
    ```

    que reciba dos polinomios representados como listas de tuplas
    (_coeficiente_, _exponente_) ordenadas de mayor a menor exponente (sin
    exponentes repetidos ni coeficientes nulos), y devuelva el polinomio suma
    con el mismo formato, eliminando los términos cuyo coeficiente resultante
    sea 0.

    ```python
    >>> sumar_polinomios([(3, 4), (2, 2), (-5, 0)], [(1, 3), (-2, 2), (4, 0)])
   [(3, 4), (1, 3), (-1, 0)]
   ```

