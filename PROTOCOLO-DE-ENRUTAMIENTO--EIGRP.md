# **PROTOCOLO DE ENRUTAMIENTO  EIGRP**

El protocolo de enrutamiento EIGRP es un protocolo de encaminamiento vector distancia avanzado, desarrollado por Cisco. Este utiliza un algoritmo de vector distancia y estado de enlace. EIGRP mejora las propiedades de convergencia y opera con mayor eficiencia que IGRP. Este posee un tamaño de 32 bits en comparacion de 24 que utiliza el IGRP

### Calculo de la metrica:
`Métrica= [K1 * ancho de banda + ((K2 * ancho de banda)/(256-carga))+ (K3 * retardo)]*[K5/(confiabilidad + K4)].`

Los valores por defecto de las constantes son : K1=1, K2=0, K3=1, K4=0, K5=0. Cuando K4 y K5 son 0, la porción [K5/(confiabilidad+K4)] de la ecuación no forman parte del cálculo de la métrica. Por lo tanto, utilizando los valores por defecto de las constantes, la ecuación de la métrica es: Ancho de banda+retardo

### Caracteristicas de EIGRP
1. Protocolo de transporte confiable (RTP)
2. Actualizaciones Limitadas
3. Algoritmo de actualización por difusión (DUAL)
4. Establecimiento por adyacencias
5. Tablas de vecinos y topología


Los routers con EIGRP guardan toda la informacion en la RAM, debido a que es suceptible a cambios,m de esta manera reaccion con mayor eficacia que si guardara los datos en otro tipo de memoria. Al igual que otros protocolos, EIGRP guarda esta informacion en varias tablas.

Algunas de estas tablas son:
* **Tabla de vecinos:**  Cada router EIGRP mantiene una tabla de vecinos que enumera a los routers adyacentes.
* **Tabla de topologia:**  Esta compuesta por todas las tablas de encaminamiento de routers vecinos. EIGRP toma esta informacion y calcula de menor costo hacia el destino.
* **Tabla de encaminamiento:** La tabla de encaminamiento EIGRP contiene las mejores rutas hacia un destino.
  * **Distancia factible (FD):** Es el numero de la metrica mas baja hacia el destino.
  * **Origen de la ruta:** Numero del router quien proporciono la ruta.
  * **Distancia informada (RD):** Es la ruta de la distancia informada por un router vecino.
  * **Información de interfaz:** Es la informacion de la interfaz por la cual se puede alcanzar el destino.
  * **Estado de ruta:** Es l estado de la ruta, puede estar **pasiva** que significa que esta es estable y se puede usar, o puede ser **activa** que significa que esta en proceso de recálculo por parte del DUAL.

### Como configurar el protocolo EIGRP EN UN ROUTER:

[![tutorial packet tracer configuracion EIGRP](https://img.youtube.com/watch?v=mnymJ1fF3XM.jpg)](https://www.youtube.com/watch?v=mnymJ1fF3XM "tutorial packet tracer configuracion EIGRP")

https://www.youtube.com/watch?v=mnymJ1fF3XM