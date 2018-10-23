## PROYECTO OPTIMIZACION EN ALGORITMOS DE RUTEO EN REDES AD HOC 

### INTRODUCCION
### NOTAS PRELIMINARES

### REDES AD HOC
Estas redes están formadas por un conjunto de dispositivos (computadoras, teléfonos móviles) conectados en forma inalámbrica entre sí. La principal característica que diferencia a este tipo de redes, es que no hay un único punto de acceso, sino que cada dispositivo está conectado directamente con N [MARCE: esto no es fijo, cada dispositivo puede estar conectado a distinto número de vecinos] dispositivos en la red. De esta manera un nodo de la red puede enviar un mensaje a cualquier otro nodo, aun cuando no esté conectado directamente con dicho nodo. Cuando los nodos son móviles estas redes se denominan MANETs (Mobile Ad hoc NETworks).


### ENTORNO DEL PROBLEMA
En el presente trabajo asumimos que se dispone de una red ad hoc, en la cual desde un nodo se debe transferir un mensaje compuesto por un conjunto de datos a un nodo destino. El nodo destino actúa como receptor de múltiples nodos, y por lo tanto si los datos se procesaran en el nodo destino es posible que se agote la capacidad de procesamiento en el destino. Resulta conveniente que los datos sean procesados durante su transferencia a lo largo de los los nodos de la red ad hoc por los que el mensaje va pasando. Es decir, que se aprovecha la capacidad de procesamiento de los nodos intermedios, de manera que cuando el mensaje llega al nodo destino, ya se encuentra procesado. 

Ejemplo:  Usaremos el siguiente ejemplo para clarificar la descripción del entorno del párrafo anterior: supongamos que contamos con una red mesh, donde algunos de sus nodos están ubicados en diferentes puntos de control automático vehicular que se encuentran distribuidos en distintos puntos de la vía pública. Cada uno de estos nodos posee una o varias cámaras que toman fotografías de las patentes de los automóviles que pasan. Las imágenes de las patentes, junto con otros datos (fecha, hora, ubicación) deben enviarse a un nodo destino, donde se almacenan en forma centralizada tanto las patentes (en modo texto) como los restantes datos registrados en el punto de control. Notar que en el nodo destino no se almacena la imagen, por lo tanto no es necesario transferirla.

### FORMALIZACION 
Un enfoque válido para formalizar el planteo del problema puede ser mediante redes de flujo. Podemos considerar que en cada nodo de la red tendremos que la suma de las entradas es igual a la suma de las salidas. Sin embargo, si el nodo realiza un procesamiento, la salida se verá alterada (idealmente se verá reducida). 

### PLAN DE TRABAJO  [comienzo con discusiones: 2018-may-03]

#### ETAPA 1 [comienzo: 2018-may-10]
Objetivo: encontrar el problema concreto a resolver

1. Buscar bibliografía y analizarla  [3 semanas]
   * Encontrar palabras claves
   * Buscar 3 o 4 revistas / journals que traten en forma central el tema de ad hoc networks
   * Buscar 3 o 4 conferencias que tengan como temática central las ad hoc networks

1. Formular y definir 2 o 3 proyectos concretos alternativos y evaluar su viabilidad  [1 semana, lo charlamos el jueves]

### Scratch pad
Alexis, 2018-may-04: De los de como funciona skype pudiste ver algo?

Primer draft del [Problema](https://github.com/nachobi/ungs_idei_msm/wiki/Problema)

### Posibles Referencias

[Optimal resource allocation in wireless ad hoc networks: a price-based approach](https://ieeexplore.ieee.org/abstract/document/1599404/)

### Posibles Palabras claves
[Wireless Ad-Hoc Networks](https://ieeexplore.ieee.org/search/searchresult.jsp?matchBoolean=true&queryText=%22Index%20Terms%22:.QT.wireless%20ad%20hoc%20networks.QT.&newsearch=true)

### Conferencias del area
 [2007 IEEE Wireless Communications and Networking Conference](https://ieeexplore.ieee.org/xpl/mostRecentIssue.jsp?punumber=4204175)


[ADHOCNETS 2014](http://archive.adhocnets.org/2014/show/home)

[Mobicom 2017](https://sigmobile.org/mobicom/2017/)

### Bibliografia
[Ad Hoc Networks: A Statistical Perspective, Prakash,Dutta  2018](https://books.google.com.ar/books?hl=en&lr=&id=EFBUDwAAQBAJ&oi=fnd&pg=PR6&dq=Ad+Hoc+Networks:+A+Statistical+Perspective&ots=0vnmiHD8VH&sig=rJm6pqxeu3HO0j6u4hUCSh_yKJY#v=onepage&q=Ad%20Hoc%20Networks%3A%20A%20Statistical%20Perspective&f=false)

### Journals

[journal elsevier](https://www.journals.elsevier.com/ad-hoc-networks)

notas interesantes
[para ver topics en los que podemos profundizar](https://www.journals.elsevier.com/ad-hoc-networks/call-for-papers/performance-evaluation-modeling-and-analysis-of-wireless)

### SOFTWARE
[OMNet++](https://www.omnetpp.org/)

### [Paper para leer](https://drive.google.com/file/d/1hONtpd_1j0D8JBjm2-cWEsIakZ2woR3o/view?usp=sharing)

* [Resumen del paper (Draft & InProgress)](https://docs.google.com/document/d/1PnXkINZhaXAANFtFKwhf68OKOJjfo7COTVPaVOjR4r0/edit)

### [Divisible Load Theory](https://www.hindawi.com/journals/mpe/2014/460354/)

### Algunos papers que pasan cerca
Los estoy dividiendo en 2 areas: Foundations (papers que aparentan ser clasicos) y Routing (proponen algun algoritmode ruteo en redes mesh)

[Wireless sensor networks: A survey](https://ac.els-cdn.com/S1389128601003024/1-s2.0-S1389128601003024-main.pdf?_tid=3ac164d2-b187-4dcf-a147-cd112f812f06&acdnat=1540317189_0995c41535362af3c4103a5192a89473)

Tipo de Paper: Foundations (muy citado: 19K)

[Routing protocols for wireless sensor networks: What the literature says?](https://www.sciencedirect.com/science/article/pii/S1110016816302125?via%3Dihub)

Tipo de Paper: Routing en mesh

[Adaptive Compression of Slowly Varying Images Transmitted over Wireless Sensor ](https://academic.microsoft.com/#/detail/2089367508)

ABSTRACT

_In this article a scheme for image transmission over Wireless Sensor Networks (WSN) with an adaptive compression factor is introduced. The proposed control architecture affects the quality of the transmitted images according to: (a) the traffic load within the network and (b) the level of details contained in an image frame. Given an approximate transmission period, the adaptive compression mechanism applies Quad Tree Decomposition (QTD) with a varying decomposition compression factor based on a gradient adaptive approach. For the initialization of the proposed control scheme, the desired a priori maximum bound for the transmission time delay is being set, while a tradeoff among the quality of the decomposed image frame and the time needed for completing the transmission of the frame should be taken under consideration. Based on the proposed control mechanism, the quality of the slowly varying transmitted image frames is adaptively deviated based on the measured time delay in the transmission. The efficacy of the adaptive compression control scheme is validated through extended experimental results._

[Improving Ad Hoc Network Performances by Estimating Available Bandwidth](https://academic.microsoft.com/#/detail/2388675525)

ABSTRACT

_The term bandwidth refers to the data rate that a network link or a network path can transfer. Bandwidth is one of the guarantee attribute to measure the performance of the network. Measuring available bandwidth in ad hoc networks is a challenging issue in Mobile Ad hoc Network (MANET). In this paper, the new technique is proposed to evaluate the accurate available bandwidth in ad hoc networks. This technique considers reducing backoff time, node's and link's capability. By these network flows, the amount of bandwidth is wasted. Estimating accurate available bandwidth allows a node to make an optimal decision before sending a packet in networks._

[Adaptive Indexed Divisible Load Theory for Wireless Sensor Network Workload Allocation]
(https://academic.microsoft.com/#/detail/2028232787)

ABSTRACT

_Energy depletion in wireless sensors is a major obstacle for a wireless sensor network (WSN) to operate over an extended period of time. This problem can be extenuated by minimizing the need for high-power transmission from sensors to the master processor. Sensors could be arranged in clusters, and their sensing workloads are properly determined for minimal energy consumption during the sensing and result reporting stages. The divisible load theory (DLT) is applied here to obtain optimal allocation of sensor workloads taking into account the balance of energy used such that the failure of the first sensor can be delayed. Since standard DLT assumes an ordered indexing of the sensors, its direct application in WSNs may result in unbalanced energy usage. Adaptive indexing schemes with the application of DLT, adaptive indexed divisible load theory (AIDLT), are thus proposed to redefine the indices of sensors in each sensing round while calculating the assigned workload portions. Furthermore, adaptations based on transmission distances, sensor residual energies, double ranking of distances with residual energies, and randomized sensor identifications are formulated and evaluated. Simulation results on a cluster of sensors have shown that adaptation based on residual energies outperforms the other indexing schemes while the randomization scheme is the simplest._