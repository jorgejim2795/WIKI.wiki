# **PROTOCOLO DE ENRUTAMIENTO  EIGRP**
### Presentación del Grupo 

Nuestro grupo de conforma por Jose Hernández Castro, Jorge Jiménez Mora y Stephanie Zúñiga Vega, tres estudiantes de ingeniería electrónica en nuestro quinto año de carrera y actualmente cursando el curso electivo Redes de computadoras por lo que a continuación se presenta la información necesaria para familiarizarse con el protocolo EIGRP.

### Protocolos de enrutamiento
![](https://1.bp.blogspot.com/-LtdUw4UZQXA/WecpDxYrGfI/AAAAAAAAgkE/vSQOK6nZcVMDq0ZQ_mKBxIxdgFiZOvtlQCLcBGAs/s1600/Captura535.PNG)
Los protocolos de enrutamiento es la aplicación de un algoritmo de enrutamiento en el software o hardware, es decir; son un conjunto de reglas utilizadas por un router cuando se comunica con otros routers, con el fin de compartir información de enrutamiento, la cual se utiliza para construir y mantener las tablas de enrutamiento.
Entre los tipos de enrutamiento se encuentra el Tipo A- Interior en el que se administran rutas que interconectan redes dentro de un único sistema autónomo, un ejemplo de este tipo de enrutamiento es el EIGRP.

### Protocolo de enrutamiento EIGRP

![](http://i1.wp.com/www.universoguru.com/wp-content/uploads/2013/06/eigrp.jpg?resize=524%2C239)

El protocolo de enrutamiento EIGRP (Enhanced Interior Gateway Routing Protocol) es un protocolo de encaminamiento vector distancia avanzado, desarrollado por Cisco. Este utiliza un algoritmo de vector distancia y estado de enlace. EIGRP mejora las propiedades de convergencia y opera con mayor eficiencia que IGRP. Este posee un tamaño de 32 bits en comparación de 24 que utiliza el IGRP

### Cálculo de la métrica:
`Métrica= [K1 * ancho de banda + ((K2 * ancho de banda)/(256-carga))+ (K3 * retardo)]*[K5/(confiabilidad + K4)].`

Los valores por defecto de las constantes son : K1=1, K2=0, K3=1, K4=0, K5=0. Cuando K4 y K5 son 0, la porción [K5/(confiabilidad+K4)] de la ecuación no forman parte del cálculo de la métrica. Por lo tanto, utilizando los valores por defecto de las constantes, la ecuación de la métrica es: Ancho de banda+retardo

### Características de EIGRP
1. **Protocolo de transporte confiable (RTP):** Es un protocolo de la capa de transporte que garantiza la entrega ordenada de paquetes EIGRP a todos los vecinos.
2.** Actualizaciones Limitadas:**no se preocupa por actualizaciones periódicas, lo que hace es basarse en actualizaciones parciales cuando cambia la métrica a un destino, actualizando el enlace en ese momento sin necesidad de actualizar la tabla de enrutamiento.
3. **Algoritmo de actualización por difusión (DUAL):**  Es un algoritmo para la actualización de rutas, utiliza la tabla de vecinos y la tabla de topología para desarrollar la tabla de enrutamiento en el router EIGRP.
4. **Establecimiento por adyacencias:** aprenden dinámicamente nuevas rutas que se unen a la red, identifican routers que se vuelven inalcanzables o inoperables y redescubren los routers que anteriormente lo eran.
5. **Tablas de vecinos y topología:** Los routers con EIGRP guardan toda la información en la RAM, debido a que es suceptible a cambios, de esta manera reacciona con mayor eficacia que si guardara los datos en otro tipo de memoria. Al igual que otros protocolos, EIGRP guarda esta información en varias tablas.

Algunas de estas tablas son:
* **Tabla de vecinos:**  Cada router EIGRP mantiene una tabla de vecinos que enumera a los routers adyacentes.
* **Tabla de topología:**  Esta compuesta por todas las tablas de encaminamiento de routers vecinos. EIGRP toma esta información y calcula la de menor costo hacia el destino.
* **Tabla de encaminamiento:** La tabla de encaminamiento EIGRP contiene las mejores rutas hacia un destino.
  * **Distancia factible (FD):** Es el número de la métrica más baja hacia el destino.
  * **Origen de la ruta:** Número del router quien proporcionó la ruta.
  * **Distancia informada (RD):** Es la ruta de la distancia informada por un router vecino.
  * **Información de interfaz:** Es la información de la interfaz por la cual se puede alcanzar el destino.
  * **Estado de ruta:** Es el estado de la ruta, puede estar **pasiva** que significa que esta es estable y se puede usar, o puede ser **activa** que significa que esta en proceso de recálculo por parte del DUAL.

### Cómo funciona EIGRP
1. **Recuperación/Detección de vecino** es un proceso que utilizan los routers para aprender del estado de los demás routers en la red, les permite saber cuando un router esta en mal funcionamiento esto se logra con pequeños mensajes de saludos que se envían.
2. **El transporte confiable** soporta multicast y paquetes de unidifusión entremezclados, para mayor eficacia la confiabilidad sólo se brinda cuando es necesaria. El transporte confiable tiene una disposición de enviar los paquetes de multidifusión rápidamente cuando hay paquetes sin acuse de recibo pendientes. Esto ayuda a asegurar que el tiempo de convergencia permanezca lento ante la presencia de links con distintas velocidades.
3. **Máquina de estados finitos Dual** contiene el proceso de decisión de los cálculos de rutas la métrica se utiliza para seleccionar trayectos eficientes sin loops y las rutas se agregan a una tabla de ruteo, según los sucesores factibles que son routers vecinos utilizados para reenvío de paquetes con rutas no costosas a un destino sin loop de ruteo.
4. **Módulos dependientes del protocolo** son los responsables de la capa de red,el IP-EIGRP  se encarga del envio y recepcion de paquetes, el análisis de los paquetes y de la nueva información Duales de la nueva información recibida y el IP Routing. IPEIGRP es responsable de redistribuir las rutas aprendidas en otros protocolos de IP Routing.

### Formato de paquetes

En EIGRP son utilizados cinco tipos de paquetes: 

1. **Hola/ack:** Los saludos son de multidifusión para la de detección y recuperación de vecinos, no requiere de aceptación. Hola sin los dato se utiliza como acuse de recibo. El ack se envía usando una dirección de Unicast y contiene siempre un número de acuse de recibo no-cero.
2. **Actualizaciones:** Se usan para comunicar la posibilidad de alcanzar los destinos. Cuando un vecino es detectado se envían paquetes de actualización, de unidifusión, para que el vecino pueda construir la tabla de topología y siempre son enviadas de forma confiable. 
3. **Consultas:** Pregunta y envía contestaciones cuando los destinos entran en estado activo. Siempre son de multidifusión a menos que se envíen en respuesta a una solicitud recibida. 
4. **Contestaciones:** Son enviadas en respuesta a consultas para indicar al originador que no necesita entrar en estado activo porque tiene sucesores factibles. Son unicast al al terminal original de la consulta y se transmiten de forma segura.
5. **Solicitudes:** Se utilizan para obtener información específica de uno o más vecinos, pueden ser unicast o multicast y son transmitidas de forma no fiable. 

### Ventajas:

1. El tráfico operativo es multidifusión, dando como resultado que las estaciones finales no se afecten por actualizaciones o consultas de enrutamiento.
2. El soporte da al equilibrio de la carga métrica desigual permitiendo a los administradores distribuir mejor el flujo de tráfico en sus redes. 
3. Soporta todas las tecnologías WAN, los enlaces dedicados,los enlaces punto a punto y tecnología de multiacceso sin difusición.
4. Soporta máscaras de subred de tamaño variable (VLSM), con lo que promueve una asignación eficaz de las direcciones IP.

### Desventajas:

1. No es estándar por lo que solo puede ser utilizado por compañías que posean productos de Cisco.
2. El algoritmo DUAL es complejo y de alto costo de CPU.

### Como configurar el protocolo EIGRP EN UN ROUTER:

[![](http://img.youtube.com/vi/mnymJ1fF3XM/0.jpg)](https://youtu.be/mnymJ1fF3XM "Click to redirect")

**Descargas**

[Archivo Packet Tracert](https://github.com/jorgejim2795/WIKI/raw/master/practica_guiada.pkt)

[Link de descarga: Packet Tracert](https://www.netacad.com/es/courses/packet-tracer)

### Referencias 
Cisco. (). Introducción a EIGRP. Recuperado de https://www.cisco.com/c/es_mx/support/docs/ip/enhanced-interior-gateway-routing-protocol-eigrp/13669-1.pdf
 
