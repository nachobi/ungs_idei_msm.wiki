# Problema
* Dada una red mesh, obtener un algoritmo de ruteo que permita ir procesando una imagen en distintos nodos y así reducir la imagen que hay que pasarle al nodo siguiente.
* La idea es poder tener algo como flujo mínimo para una red donde se intercambia flujo por procesador. Donde el flujo es el tamaño de la imagen.

## Versión general
### INPUT
* grafo G=(V,E) // por ahora estático.
* (infinite) set I // de information chunks.
* L = {(x,t,o,d): x \in I, t in T, o \in V, d \in V} // queremos enviar x "procesado", disponible en el tiempo t, desde el origen o al destino d.
* P: I x V x N --> I // P(x,v,n) procesa la info x en el procesador v por n unidades de tiempo, y devuelve otra info (procesada).
* W: I x E --> N // el costo de enviar un chunk de info i por la arista (u,v), medido en "unidades de procesamiento" en u. Al comienzo podemos suponer que el costo es independiente de la arista (y de u).

### OUTPUT
* Un _ruteo_ de L expresado como un set de caminos para cada info (suponiendo que cada pieza es indivisible, pero puede cambiar), donde cada camino indica además tiempo de procesamiento en cada nodo.
* Falta especificar mejor el tema del tiempo (qué pasa cuando dos piezas de info llegan al mismo procesador?)

### Objetivos: minimizar tiempo, maximizar procesamiento fuera de destino

### Notas
* T es el tiempo, medido en segundos desde el nacimiento de Gauss.
* Habrá que ver en los papers, notación standard para tiempo, unidades de procesamiento, etc.# 

## Versión específica
Asumimos
* Que toda la info está disponible en el teimpo 0 en el mismo origen o, y con destino final d para toda info.
* Que lo único que importa de la info a procesar es el tamaño, y que siempre toma 1 segundo reducir en un 10% dicho tamaño.
* Que el tamaño inicial de cada info chunk es igual y el tamaño procesado final debe ser 0,9^20 (es decir, que toma 20 segundos obtenerlo).
* Por ahora no hay split in merge.
* Que un procesador puede contener varios info chunks simultáneamente, pero solo procesar de a uno.

### INPUT
* grafo G=(V,E) // por ahora estático.
* (infinite) set I // de information chunks.
* (o,d) in VxV // origen y destino igual para toda la info.
* L \subset I // lo que queremos enviar.
* P: I x N --> I // P(x,n) procesa la info x (en cualquier procesador) por n segundos y devuelve otra info (procesada).
* W: I x E --> N // el costo de enviar un chunk de info i por la arista (u,v), medido en segundos. Al comienzo podemos suponer que el costo es independiente de la arista (y de u).

### OUTPUT
* Un _ruteo_ de L expresado como un set de caminos para cada info (suponiendo que cada pieza es indivisible, pero puede cambiar), donde cada camino indica además tiempo de procesamiento en cada nodo.

### Objetivos: minimizar tiempo, maximizar procesamiento fuera de destino

### Notas
