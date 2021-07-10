# Triangulación y análisis de comportamiento vehicular y de transeúntes utilizando Probe Request Wireless Frames

## Abstract

Ver https://www.leverege.com/iot-ebook/indoor-positioning-foreword


Existen múltiples organizaciones, en especial las que proveen el software para

dispositivos móviles, que para poder ofrecer servicios de tráfico estimando la

cantidad de vehículos en un área y determinar así el flujo del tráfico urbano utilizan

la información que proveen los mismos dispositivos móviles indicando así la

velocidad y cantidad de individuos que se encuentran en un área, para lograrlo son

los mismos dispositivos los que informan estos datos a dichas organizaciones. Esta

estrategia si bien es muy efectiva los datos recopilados pertenecen a dichas

organizaciones.

Como antecedente existen múltiples organizaciones como centros comerciales que

proveen Wi-Fi gratuito como incentivo para luego aprovechando esa conexion,

poder determinar el comportamiento de sus clientes, que negocios prefieren y

cuánto tiempo pasan en el establecimiento. Esto requiere sin embargo de que los

individuos decidan conectarse a dicho Wi-Fi.

Sin embargo existe la posibilidad de extraer información similar sin necesidad de

una conexión previa realizada por el usuario. Nuestro objetivo es, utilizando

técnicas de análisis de paquetes, recopilar información acerca de los dispositivos

que se encuentran en un área y poder determinar su ubicación, velocidad e incluso,

haciendo un análisis de comportamiento, deducir si se trata de transeúntes o

vehículos.

## Introducción

Todos los dispositivos móviles, ordenadores personales y dispositivos IOT que

poseen conectividad Wi-Fi utilizan los mismos mecanismos de conexión. El

esquema más común de topología de red es un Access Point y múltiples

dispositivos en modo cliente conectados a este. Por ejemplo una laptop conectada a





un router hogareño que le provee de internet.

Si un dispositivo en modo cliente intenta conectarse a un Access Point primero

debe encontrarse en rango. Para saber que Access Points están en rango para poder

intentar la conexión se utilizan dos paquetes que cumplen la misma función pero lo

realizan de maneras diferentes: Un paquete de tipo Probe Request y un paquete

Beacon.

Un Beacon es un tipo de paquete que emiten los Access Point y tiene como

objetivo anunciar a los clientes cercanos para que estos intenten conectarse si así lo

desean. Un Probe Request en cambio es un paquete emitido por un cliente para

solicitar información acerca de un Access Point en particular o de todos los que se

encuentren disponibles en un canal.

![](https://github.com/agusalex/Wireless-Sensor-Tracking/raw/master/images/image1.png)

Si un adaptador Wi-Fi se encuentra en modo “promiscuo” ( Sniffer) podrá

escuchar todos los paquetes y no solamente los que están dirigidos a dicho

adaptador. Por ende un adaptador en dicho modo podrá recibir paquetes de tipo

Probe-Request y de tipo Beacon de clientes y Access Points que se encuentren en

rango.

Un cliente posee dos maneras de realizar un escaneo del área y determinar que

Access Points se encuentran presentes:

Un escaneo pasivo o un escaneo activo. Un escaneo pasivo consiste sintonizar la

antena una fracción de tiempo a la vez en distintos canales ( Channel Hopping ). En

cada canal se reciben Beacon Frames pudiendo analizar así los Access Points

cercanos.





Un escaneo activo, en cambio, envía Probe Request Frames y espera Probe

Response Frames también usando opcionalmente Channel Hopping. Esta estrategia

es utilizada ampliamente por dispositivos móviles donde la batería es un factor a

tener en cuenta y cuanto menos tiempo se necesite estar haciendo un escaneo ya sea

activo o pasivo del área mejor para el dispositivo en cuestión.

Entonces de esta manera un dispositivo podría activamente solicitar respuesta de

un Access Point en particular o de cualquiera en el área en vez de esperar a recibir

un Beacon Frame . Esto es beneficioso además ya que asegura que ese Access

Point está en rango ya que el cliente pudo recibir su respuesta.

## Implementación

Para poder obtener la distancia al a que se encuentra un dispositivo inalámbrico

existen múltiples estrategias [ [0](https://www.google.com/url?q=https://en.wikipedia.org/wiki/Wi-Fi_positioning_system%23Existing_localization_techniques&sa=D&source=editors&ust=1622491371880000&usg=AOvVaw3qORKxLltC2VOEi5em5KY7)[ ](https://www.google.com/url?q=https://en.wikipedia.org/wiki/Wi-Fi_positioning_system%23Existing_localization_techniques&sa=D&source=editors&ust=1622491371880000&usg=AOvVaw3qORKxLltC2VOEi5em5KY7)]. Una es enviar un mensaje (Ping) y esperar la

respuesta (Pong). En base al [delta](https://www.google.com/url?q=https://en.wikipedia.org/wiki/Wi-Fi_positioning_system%23Existing_localization_techniques&sa=D&source=editors&ust=1622491371880000&usg=AOvVaw3qORKxLltC2VOEi5em5KY7)[ ](https://www.google.com/url?q=https://en.wikipedia.org/wiki/Wi-Fi_positioning_system%23Existing_localization_techniques&sa=D&source=editors&ust=1622491371880000&usg=AOvVaw3qORKxLltC2VOEi5em5KY7)entre el tiempo de emisión y el de respuesta

determinar la distancia según la velocidad de propagación de la onda

electromagnética en el aire. Esta estrategia tiene el inconveniente de que si requiere

la cooperación de el dispositivo del cual quiero obtener su posición

La otra alternativa es esperar a que el cliente emita un paquete y medir su RSSI

( aplicando técnicas de propagación del espectro electromagnético) , este parámetro

es la intensidad con la cual la antena inalámbrica receptora recibe el mensaje

transmitido. Esta característica puede ser usada para por ejemplo visualizar la

intensidad de la señal de los Access Points que se encuentran en la cercanía, pero

también sirve para que los Access Points puedan saber la distancia a la que se

encuentran sus clientes.


![](https://github.com/agusalex/Wireless-Sensor-Tracking/blob/master/images/image11.png)


Utilizando un Sniffer para recibir los paquetes de tipo Probe Request que se

encuentran en un área y sabiendo el RSSI de cada paquete es posible estimar la

distancia a la que se encuentra un cliente desde nuestro Sniffer (caso A). Sin

embargo, si se tiene más de un Sniffer (B y C) y de cada uno conozco su ubicación

precisa puede entonces estimar la posición geográfica del cliente.

![](https://github.com/agusalex/Wireless-Sensor-Tracking/blob/master/images/image9.png)
![](https://github.com/agusalex/Wireless-Sensor-Tracking/blob/master/images/image3.png)

Entonces, hasta ahora podemos identificar a un dispositivo en particular y si se

encuentra en rango de al menos uno de nuestros Sniffers saber su ubicación con

mayor o menor precisión según cuantos Sniffers tengamos en el área. Sin embargo

para poder saber la velocidad no alcanza con saber la ubicación en un momento

determinado en el tiempo de un dispositivo. Para calcular su velocidad y por ende

determinar si es un vehículo o un transeúnte es necesario al menos dos

triangulaciones en distintos momentos en el tiempo.

Para esto es necesario poder identificar inequívocamente al dispositivo que se

quiere rastrear a lo largo del tiempo. Esto es posible ya que cada paquete Probe

Request contiene la MAC Address del dispositivo que sirve como identificador

único. El problema sin embargo es que hay ciertos dispositivos [ [1](https://www.google.com/url?q=https://petsymposium.org/2017/papers/issue4/paper82-2017-4-source.pdf&sa=D&source=editors&ust=1622491371886000&usg=AOvVaw2HB2aVwsq7AkASMCj5sAk6)[ ](https://www.google.com/url?q=https://petsymposium.org/2017/papers/issue4/paper82-2017-4-source.pdf&sa=D&source=editors&ust=1622491371886000&usg=AOvVaw2HB2aVwsq7AkASMCj5sAk6)] que realizan





randomización de MAC Address (cada cierto intervalo de tiempo cambian

aleatoriamente su MAC Address ) como medida de privacidad, dificultando así la

posibilidad de rastrearlos en el tiempo y de poder determinar cuántos dispositivos

hay en un área (podría contarse repetidas veces el mismo dispositivo con distintas

MAC Addresses ).

Sin embargo esta técnica no es ampliamente usada aun [ [1](https://www.google.com/url?q=https://petsymposium.org/2017/papers/issue4/paper82-2017-4-source.pdf&sa=D&source=editors&ust=1622491371888000&usg=AOvVaw0VzMvyyY_SdMlO_7ZOktEI)[ ](https://www.google.com/url?q=https://petsymposium.org/2017/papers/issue4/paper82-2017-4-source.pdf&sa=D&source=editors&ust=1622491371888000&usg=AOvVaw0VzMvyyY_SdMlO_7ZOktEI)] e incluso se cuenta

con la posibilidad de distinguir rápidamente si una [MAC](https://www.google.com/url?q=https://petsymposium.org/2017/papers/issue4/paper82-2017-4-source.pdf&sa=D&source=editors&ust=1622491371888000&usg=AOvVaw0VzMvyyY_SdMlO_7ZOktEI)[ ](https://www.google.com/url?q=https://petsymposium.org/2017/papers/issue4/paper82-2017-4-source.pdf&sa=D&source=editors&ust=1622491371888000&usg=AOvVaw0VzMvyyY_SdMlO_7ZOktEI)Address es local

(randomizada) o global (no randomizada) pudiendo así descartar “el ruido”.

![](https://github.com/agusalex/Wireless-Sensor-Tracking/blob/master/images/image6.png)

Lo que es aún más alentador es que los dispositivos móviles [ [2](https://www.google.com/url?q=https://frdgr.ch/wp-content/uploads/2015/06/Freudiger15.pdf&sa=D&source=editors&ust=1622491371889000&usg=AOvVaw2u3E2I425dwdbXyEPVD15x)[ ](https://www.google.com/url?q=https://frdgr.ch/wp-content/uploads/2015/06/Freudiger15.pdf&sa=D&source=editors&ust=1622491371889000&usg=AOvVaw2u3E2I425dwdbXyEPVD15x)] suelen emitir los

paquetes Probe Request en grandes rafagas sin cambiar la [MAC](https://www.google.com/url?q=https://frdgr.ch/wp-content/uploads/2015/06/Freudiger15.pdf&sa=D&source=editors&ust=1622491371889000&usg=AOvVaw2u3E2I425dwdbXyEPVD15x)[ ](https://www.google.com/url?q=https://frdgr.ch/wp-content/uploads/2015/06/Freudiger15.pdf&sa=D&source=editors&ust=1622491371889000&usg=AOvVaw2u3E2I425dwdbXyEPVD15x)Address incluso

cuando estos tienen activada la randomización. Esto implica que si bien no es

posible saber en principio si es el mismo dispositivo el que desapareció de la

ubicación anterior y luego reapareció en una nueva, al tener más de un Probe

Request puedo saber su velocidad y dirección.

Lo que es más, sabiendo estos dos datos, es posible predecir que dos MAC

Addresses distintas (randomizadas) sean en verdad pertenecientes al mismo

disposítivo.
![](https://github.com/agusalex/Wireless-Sensor-Tracking/blob/master/images/image8.png)

De cualquier manera, aunque el dispositivo no randomize, es necesario para poder

saber el recorrido completo de un dispositivo en un área, algún tipo de algoritmo de

predicción de desplazamiento. Ya que a no ser que todos los Sniffer cubran el área

en cuestión de manera completa. Van a haber secciones del recorrido que no van a

poder ser capturadas por los sniffer ya sea por un problema de rango, de espacios

ciegos o bien porque el dispositivo cliente no emite la suficiente cantidad de Probe

Request como para poder hacer un seguimiento más exhaustivo.





## Infraestructura

Se plantearon distintas alternativas de hardware para poder cubrir el área más

grande posible al menor costo. Se pensó en la utilización de routers comerciales

como los Ubiquiti usando un software de código abierto como OpenWRT, también

la posibilidad de usar Raspberry Pi o similares y también microcontroladores con

Wi-Fi compatibles con Arduino como el ESP8266 y el ESP32.

Cualquiera de estas soluciones trae consigo un problema ineludible: Los

adaptadores Wi-Fi hasta donde hemos podido investigar no pueden operar en modo

promiscuo y algún otro modo en simultáneo. Esto reduce nuestras opciones a

dispositivos que cuentan con dos adaptadores de Wi-Fi, uno para capturar paquetes

Probe Request y otro para evacuarlos hacia una base de datos centralizada para que

luego puedan ser analizados.

Por esto fue elegida la alternativa de utilizar dos ESP8266 conectados utilizando

una conexión serial, esto no solo nos permite reducir costo y gasto de energía

( comparado con una solución comercial que posea dos interfaces ) sino que

además reduce tamaño ya que estos dispositivos son extremadamente pequeños

comparados con otras opciones.

![](https://github.com/agusalex/Wireless-Sensor-Tracking/blob/master/images/image1.png)

Otra característica interesante es que estos dispositivos soportan la utilización de

redes mesh . Esto es fundamental ya que permite crear infraestructura de red a muy

bajo costo sin necesidad de tener un Access Point en rango al cual conectarse para

poder evacuar los datos.

Una red mesh es una topología de red inalámbrica descentralizada donde

múltiples

̈ nodos̈se conectan entre sí de manera no jerárquica. Tienen la

característica de ser autoconfigurables y si algún nodo dejara de funcionar la red se

adapta a la situación enrutando el tráfico por otros nodos. En particular dada la

escasez de opciones de implementaciones de redes mesh para ESP8266 hemos

decidido usar Painless Mesh [ [3](https://www.google.com/url?q=https://gitlab.com/painlessMesh/painlessMesh/wikis/home&sa=D&source=editors&ust=1622491371894000&usg=AOvVaw2JHnfSMlglg69eCFbpcSMv)[ ](https://www.google.com/url?q=https://gitlab.com/painlessMesh/painlessMesh/wikis/home&sa=D&source=editors&ust=1622491371894000&usg=AOvVaw2JHnfSMlglg69eCFbpcSMv)].


![](https://github.com/agusalex/Wireless-Sensor-Tracking/blob/master/images/image13.png)


De esta manera se pueden tener múltiples nodos ( en nuestro caso un nodo va

estar comprendido de un Sniffer y un nodo mesh ) y que todos evacuen los

paquetes Probe Request capturados hacia un nodo Gateway .

Dicho nodo estará conectado a una red Wi-Fi con acceso a el servidor y la base

de datos de manera tal que haga de puente entre la red mesh y la recopilación de

dichos datos.

Este nodo Gateway utiliza el protocolo de comunicación MQTT para transmitir

hacia el servidor las capturas de paquetes. Este luego las procesa y las almacena en

una base de datos.

A continuación se puede ver un diagrama que detalla la arquitectura de nuestro

sistema:



![](https://github.com/agusalex/Wireless-Sensor-Tracking/blob/master/images/image14.png)

## Mediciones realizadas

Se realizaron mediciones de distancia en el campo de deportes de la UNGS. Para

ello se tomaron 200 mediciones cada 4.5 metros y se obtuvieron estos resultados,

el eje y es decibeles y el eje X es distancia en metros (de 0 a 100 mts).


![](https://github.com/agusalex/Wireless-Sensor-Tracking/blob/master/images/image5.png "Gráfico")


A continuación se puede ver la media de los decibeles para cada “Step” de

distancia esto es decir 200 mediciones c/u promediadas.

Al ver la media es más clara aún la curva logarítmica que estábamos buscando





## Por hacer:


* [INSERTAR MEDICIONES DE ANCHO DE BANDA] (Falta graficar)

* [INSERTAR MEDICIONES DE RANGO] (Listo)

* [INSERTAR CAPTURAS DE MAC ADDRESS TRIANGULADAS Y SU

* DESPLAZAMIENTO EN EL TIEMPO] (por hacer)

* [INSERTAR TÉCNICAS DE CHANNEL HOPPING] (Fuera de alcance)

* [INSERTAR CAPTURAS DE MAC ADDRESS CON DISTINTAS

* TÉCNICAS DE CHANNEL HOPPING] (Fuera de alcance)

