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
In transit processing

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
Los papers estan divididos en 2 areas: 

 **Foundations** (papers que aparentan ser clasicos) 

 **Routing** (tratan algoritmos de ruteo en redes mesh)

Papers pendientes de ser buscados (sci-hub no funciona bien)


* Experiments with in-transit processing for data intensive grid workflows

* Combining in-situ and in-transit processing to enable extreme-scale scientific analysis


[Wireless sensor networks: A survey](https://ac.els-cdn.com/S1389128601003024/1-s2.0-S1389128601003024-main.pdf?_tid=3ac164d2-b187-4dcf-a147-cd112f812f06&acdnat=1540317189_0995c41535362af3c4103a5192a89473)

Tipo de Paper: Foundations (muy citado: 19K)


[Routing protocols for wireless sensor networks: What the literature says?](https://www.sciencedirect.com/science/article/pii/S1110016816302125?via%3Dihub)

Tipo de Paper: Routing en mesh

_El siguiente parrafo es una parte donde se categorizan 50 papers de ruteo, leerlo para ver si algun paper citado pasa cerca de nuestro planteo_
_2.2.2. Delay-less protocols_
_In 2011, Basan and Jaseemuddin [3] have considered both the operations of the underlying directional MAC protocols and the physical interference to develop a color conflict graph abstraction. The developed model renders a framework to analyze the wireless link conflicts by evaluating the end-to-end delay transmission. In 2012, Dai et al. [24] have proposed a correlation-aware QoS routing algorithm to send the visual information with quality of service. A correlation-aware internode differential coding scheme was introduced to minimize the traffic hub and the average delay in different source codings is studied. In 2013, Chen and Shen [18] have worked on the routing schemes in delay tolerant networks and developed an inter-landmark data routing algorithm, called DTN-FLOW. In 2014, Cheng et al. [41] have developed an efficient QoS-aware geographic opportunistic routing scheme for the wireless sensor networks. In terms of latency, the protocol has organized the prioritized sets. In 2015, Tang et al. [5] have studied the routing algorithm of network-on-chip and introduced a novel metric, known as routing pressure, for evaluating the performance of the routing method. The traditional methods use degree of adaptiveness as the metric measure, but it imparts very less performance. So, the new metric measure that has the capacity to predict congestion has been introduced. Jie et al. [15] have addressed the issue in the publishing or the subscriber system and proposed a novel algorithm, known as Hierarchy hybrid routing scheme. The proposed scheme was able to deliver the local publication to the core domain and solves the issue in remote publication routing into the edge domain, allowing the objects to be routed aptly to the subscribers. Zhang and Dong [19] have examined few issues in routing such as the delay in transmission and proposed a bypassing void routing protocol. The whole theory was dependent upon the virtual coordinates to prevent the void problem, occurring from the source to the destination. Maddali [20] have developed the multicast routing protocol for maximizing the network performance. For this study, they have considered the parameter-delay to optimize the developed protocol. Hsin et al. [23] have developed the ACO-based Pheromone Diffusion adaptive routing framework, which depends on the Network information region framework and combines the spatial and the temporal network information. High performance improvement with more importance toward the delay measure was achieved with their work. Chang et al. [25] have modified the ant colony optimization-based adaptive routing and proposed the regional ACO-based cascaded adaptive routing for enhancing the load balancing and performance. The delay distribution of the developed method has also been studied. Alanis et al. [26] have focussed on routing in wireless multi-hop networks and proposed an optimal quantum-assisted algorithm, called non-dominated quantum iterative optimization algorithm. The end-to-end delay parameter was considered to optimize. Tang et al. [38] have proposed a cost-aware secure routing algorithm to increase network lifetime and security. The average delay of various security parameters was addressed. Gupta et al. [45] have employed clustering technique and considered the delay problem in wireless sensor networks to increase the network lifetime. Hsu et al. [49] have addressed the issue of long propagation delay in underwater sensor networks and developed the opportunistic-based routing. In 2016, Noh et al. [13] have examined the challenges in reliable underwater sensor events such as ocean current to develop a HydroCast, a hydraulic pressure-based anycast routing protocol and the average end-to-end delay performance was evaluated._
_----------------_


[Using Multiple Metrics with the Optimized Link State Routing Protocol for Wireless Mesh Networks](https://pdfs.semanticscholar.org/c747/d714753cea3bdb271383b8d9f326c5a96184.pdf)

Tipo de Paper: Routing en mesh

_Este paper resulta interesante porque trata diferentes metricas a optimizar al diseñar un algoritmo de ruteo en redes mesh: less delay, Expected transmission count, minimum loss. Aun no tengo claro si el objetivo de nuestro algoritmo es less delay, o "maximizar el procesamiento durante el trayecto sin alargar el camino". Deberiamos encontrar una forma de obtener la metrica que queremos optimizar_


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