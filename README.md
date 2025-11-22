HashTablaNumeros
¿Qué hace?
Este programa almacena nombres en una tabla hash para buscarlos rápidamente

¿Cómo funciona?
- Cada nombre se convierte en un número con la función hashCode()
- Ese número se reduce con el operador módulo (`%`) para obtener una posición en la tabla
- Si dos nombres caen en la misma posición, se usa encadenamiento (listas dentro de cada celda)
- Esto permite buscar nombres en tiempo casi constante

Ejemplo:
Entrada: Ana, Valeria, Carlos, Diego, Fernando, Susan
Tabla hash [0] → vacío [1] → Susan [5] → Fernando [6] → Valeria [7] → Ana [9] → Carlos → Diego

La salida del programa de tabla hash es la representación de la tabla con cada índice y los nombres que se almacenaron ahí

Los índices pueden variar según el tamaño de la tabla que definas, pero la idea es que cada nombre se ubica en una posición calculada por la función hash