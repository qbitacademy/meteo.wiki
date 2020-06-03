## meteo qbit Academy

[Estado actual][1]


### Arquirectura general

<!-- Diagrama y esquema general de los componentes hardware y software y -->
<!-- como fluye la información entre ellos. Sin mucho detalle. -->

### Hardware

#### Componentes

##### Raspberry Pi

El núcleo de la estación está basado en el micro-ordenador Raspberry Pi [datasheet][2]. En concreto se ha utilizado la versión 3, modelo B de este dispositivo por su flexibilidad, conectividad y potencia, ya que no solo se encargará de recoger los datos de los diferentes sensores, sino que además gestionará una base de datos local, alojará un servidor web para la presentación de valores y gráficas, e incluso servicios de alerta a través de una API.

La placa posee una interfaz GPIO, al que se puede acceder a través de un conector de 40 pines. Posee 26 puertos para entradas y salidas digitales, algunos de los cuales pueden configurarse para trabajar con protocolos de comunicación SPI, I2C, UART o bien como salidas analógicas PWM. Su carencia de entradas analógicas se puede suplir con conversores analógico-digitales.

Alimentaremos la placa con un conversor AC-DC de 5V y 2A, aunque sería posible una futura implementación autónoma mediante baterías y placas solares. La propia Raspberry Pi alimentará los diferentes sensores con sus salidas de 5 y 3.3V.

##### Sensores atmosféricos

La estación meteorológica va a disponer de una series de sensores físicos de distintas variables climáticas. Gracias a la flexibilidad y potencia de la Raspberry Pi, podremos emplear una gran cantidad de sensores con distintos protocolos de comunicación, y con la ayuda de un conversor anlógico-digital, también se podrán adquirir valores analógicos de aquellos sensores que no posean un protocolo.

###### Sensor de temperatura, humedad y presión

Vamos a recoger estas tres variables empleando un sensor BME280 [datasheet][3]. Este sensor es capaz de medir la temperatura ambiente entre -40 y 85 ºC, con una resolución de 0.1 ºC, presiones de entre 300 y 1000 hPa, con un error de 0.12 hPa y humedades relativas, con un tiempo de muestreo de 1s y un error inferior al 3%.

Nuestro sensor se alimentará a 3.3V, e implementa un protocolo de comunicación I2C, por lo que irá conectado a este bus en nuestra placa Raspberry Pi.

![](https://www.14core.com/wp-content/uploads/2017/09/BME280-Wiring-Guide-Schematics-Guide-14core.jpg)

Este sensor necesita estar en contacto con el aire circulante, pero al mismo tiempo debe estar protegido del sol y de la lluvia. Para este fin, se ha diseñado una pantalla [Stevenson](https://es.wikipedia.org/wiki/Abrigo_meteorol%C3%B3gico) de reducidas dimensiones, 20 cm de diámetro, que protegerá el sensor de los rayos del sol, evitando un calentamiento térmico que falsee las mediciones. Al mismo tiempo, la pantalla protegerá al sensor de la lluvia al tiempo que permitirá la circulación de aire por el interior de la estructura. Esta pieza se ha impreso en 3D con PLA blanco, para mejorar la reflexión de la luz.

<!-- foto pieza Stevenson -->

###### Sensor de lluvia

Como sensor de lluvia vamos a emplear un pluviógrafo de doble cubeta basculante [datasheet][4]. A diferencia de los pluviómetros, los pluviógrafos no acumulan el total de lluvia caída en un intervalo de tiempo largo, sino que son capaces de medir pequeñas cantidades de lluvia, vaciándose a intervalos regulares. Esta característica los hace idóneos para aplicaciones autónomas.

Nuestro pluviógrafo consta de dos cubetas y un captador con forma de prisma invertido con área de captación de 55 cm2. Las cubetas se llenan alternativamente con el agua procedente del captador, de tal forma que una de ellas siempre se encuentra vacía, mientras la otra se llena. Cuando una de las cubetas se llena, bascula por gravedad, se vacía y hace que la otra ascienda a la zona de captación. Este movimiento basculante es detectado por un interruptor magnético tipo Reed, gracias a la colocación de un potente imán en la zona central del balancín formado por las dos cubetas. Cada movimiento basculante equivaldrá, según la calibración del fabricante, a 0.28 mm de agua. Este valor se mejoró con una calibración posterior, obteniéndose un valor de 0.37 mm de agua por cada basculación.

Este pluviófgrafo no requiere de ningún protocolo de comunicación y se conectará directamente a una de las entradas digitales disponibles en la Raspberry Pi, como si de un interruptor se tratase. Lo alimentaremos a 3.3V.

<!-- Imagen sensor -->

###### Sensor de velocidad de viento

Como sensor de velocidad de viento vamos a emplear un anemómetro de cazoletas semiesféricas [datasheet][4]. El principio de funcionamiento de este sensor es muy sencillo: el impacto del viento sobre las cazoletas hace girar la base a la que se encuentran unidas. Esta base dispone de un potente imán, que cada media vuelta activa un interruptor Reed. La velocidad del viento será proporcional al número de activaciones de este interruptor en un tiempo de medida fijo. El fabricante nos proporciona un valor de calibración de 2.4 km/h por cada interrupción por segundo.

El anemómetro no requiere de ningún protocolo de comunicación y se conectará directamente a una de las entradas digitales disponibles en la Raspberry Pi, como si de un interruptor se tratase. Lo alimentaremos a 3.3V.

<!-- Imagen sensor -->

###### Sensor de dirección de viento

Vamos a emplear una veleta para detectar el sentido y dirección del viento preponderante [datasheet][4]. Nos obstante, para poder leer la dirección en la que apunta la misma, necesitaremos hacer uso de un conjunto de sensores magnéticos o interruptores Reed. Discretizaremos el plano en el que se mueve la veleta en octantes, y en cada una de las 8 divisiones angulares dispondremos un interruptor Reed unido en serie a una resistencia eléctrica. De esta forma, un imán solidario a la veleta, cerrará uno de los caminos del circuito eléctrico de la figura:

<!-- Imagen sensor -->

Si elegimos valores diferentes para todas las resistencias, la resistencia eléctrica que veremos entre los terminales de nuestra veleta electrónica, se corresponderá con el valor de la resistencia en serie con el interruptor magnético cerrado por el imán. De esta forma, conseguimos asociar cada posición angular de la veleta con un valor de resistencia eléctrico. Si el imán tiene potencia suficiente, en el caso de quedar en una posición intermedia entre dos sensores contiguos, activará ambos y hará que la resistencia eléctrica sea el equivalente paralelo de aquellas dos asociadas a los dos interruptores activados. De esta forma, con una división inicial en 8 direcciones, obtendremos el doble de  posibles valores de resistencia a la salida, gracias a la capacidad de activación del imán en las posiciones intermedias.

<!-- Imagen sensor circuito 2-->

Para poder leer este valor de resistencia, tenemos que montar un circuito eléctrico que nos de una tensión proporcional a la resistencia que esté activada en cada momento. La forma más sencilla es con un divisor de tensión. Si alimentamos nuestro divisor de tensión con una tensión de 3.3V y utilizamos una resistencia fija de 2kOhm, en función de la dirección en la que apunte la veleta, se activarán 1 o 2 interruptores Reed y se obtendrán distintos niveles de tensión en la salida, como los recogidos en la siguiente tabla:

Dirección (grados) | Resistencia (kOhms) | Tensión (V)
------------------ | ------------------- | -----------
0 | 33  | 3.11
22.5 | 6.57  | 2.53
45 | 8.2  | 2.65
67.5 | 891 | 1.02
90 | 1  | 1.1
112.5 | 688 | 0.84
135 | 2.2  | 1.73
157.5 | 1.41  | 1.36
180 | 3.9  | 2.18
202.5 | 3.14  | 2.02
225 | 16  | 2.93
247.5 | 14.12  | 2.89
270 | 120  | 3.25
292.5 | 42.12  | 3.15
315 | 64.9  | 3.2
337.5 | 21.88  | 3.02

Este sensor, por tanto, producirá un valor de tensión que podremos relacionar a través de esta tabla con una de las 16 posibles direcciones en el plano. Este valor de tensión no puede ser leído directamente por la Raspberry Pi, que carece de entradas analógicas. Utilizaremos un conversor analógico digital, que se verá posteriormente.

###### Sensor de radiación UV

Para medir la radiación ultravioleta vamos a emplear el sensor ML8511 [datasheet][5]. Este sensor se basa en un fotodiodo, que proporciona una corriente proporcional a la radiación ultravioleta recibida. Un pequeño amplificador operacional integrado en el sensor, convierte la corriente en un valor de tensión. 

<!-- Imagen sensor -->

Para una alimentación de 3.3V, a una temperatura de 25ºC la tensión a la salida variará entre 0.99 y 2.8 V para radiaciones comprendidas entre 0 y 15 mW/cm2 (valores de calibración proporcionados por el fabricante). Este valor de tensión no podrá ser leído directamente por la Raspberry Pi, y deberá hacerse uso del conversor analógico-digital.

El sensor de radiación ultravioleta necesita captar la mayor cantidad de luz posible, por lo que se ha diseñado una estructura en forma de cono invertido, que concentre los rayos de sol en la superficie activa del mismo. Por otro lado, y dado que el sensor estará a la intemperie, se protegerá la parte superior de esta estructura con un vidrio y se sellará todo el conjunto con adhesivo epoxy.

<!-- Foto 3D UV -->

###### Sensor de concentración de partículas

Para detectar los niveles de concentración de partículas en el aire, vamos a utilizar un sensor comercial de la compañía Nova, en concreto el modelo SDS011 [datasheet][6]. Este sensor tiene una probada capacidad de detección de partículas de 2.5 y 10 micras en el aire, con un error relativo de 10 ug/m3. El sensor consta de una entra de aire, de circulación forzada por un pequeño ventilador, que lo hace pasar por el interior de un circuito electrónico. En este circuito, un diodo laser se encarga de medir la turbidez del aire y a partir de ésta, gracias a una calibración interna, infiere el nivel de concentración de partículas.

El sensor puede comunicarse con la placa Raspberry Pi mediante el protocolo serie UART.

<!-- Imagen sensor -->

##### Conversor analógico-digital

Para poder adquirir valores de tensión analógica procedentes de algunos sensores, debemos dotar a nuestra placa Raspberry Pi de entradas de este tipo. Vamos a emplear el integrado MCP 3008 [datahseet][7], un pequeño conversor AD de 8 entradas y 8 bits de resolución, que se alimenta a 3.3V y puede comunicarse con la Raspberry Pi mediante el protocolo SPI.

El conversor AD será el encargado de discretizar los valores de tensión de cualquiera de sus 8 canales en 2^8=256 niveles diferentes, convertirlo en un valor binario y transmitirlo a la Raspberry Pi. Aquí hay un ejemplo de la discretización:

<!-- foto demo AD -->

##### Placa de conexiones

Con la idea de dotar de mayor robustez a la estación, se ha diseñado y fabricado una placa de circuito impreso que actuará de interfaz entre los diferentes sensores y la Raspberry Pi. se ha empleado una placa de prototipado de una sola cara, sobre la que se han soldado los diferentes conectores, zócalos y elementos eléctricos pasivos necesarios.
Este tipo de placas permite una rápida modificación para añadir más sensores.

<!-- foto PCB -->

##### Caja estanca

Dado que nuestra estación va a permanecer a la intemperie, tanto la Raspberry Pi como la placa de conexiones se alojarán en una caja estanca con salidas para el cableado de los sensores y la alimentación.

<!-- foto caja -->


#### Conexión física


<!-- Diagramas detallados de los componentes hardware -->

#### Comunicación

<!-- Descripción de los protocolos de comunicación de los sensores con la -->
<!-- RPI. -->

### Software

#### Componentes

<!-- Diagramas detallados de los componentes software -->


#### Implementación

<!-- Describir la implementación de los sensores y el servicio -->

### Tutorial

<!-- Para hacerlo en el futuro. Seguir paso a paso la construcción de -->
<!-- la estación -->


[1]: https://meteo.qbitacademy.net
[2]: https://www.raspberrypi.org/products/raspberry-pi-3-model-b/
[3]: /doc/BME280.pdf
[4]: /doc/vane.pdf
[5]: /doc/ML8511.pdf
[6]: /doc/SDS011.pdf
[7]: /doc/MCP3008.pdf

