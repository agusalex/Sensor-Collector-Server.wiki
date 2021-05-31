# Premisa

Un sistema que permita la localización de teléfonos móviles u otros dispositivos Wi-Fi usando múltiples sensores de bajo costo (esp8266/32) mediante la captura de paquetes intrínsecos de dicho protocolo.


# Experimento de Calibración

Para poder establecer que era posible predecir distancia en base a las mediciones de RSSI (Received Signal Strength ) con el hardware/software que queremos usar (ESP/Arduino) realizamos numerosas pruebas de campo donde intentamos comprobar que dichas mediciones fueran reales y no un bug de el script Arduino o problema con el driver del dispositivo. 


![]([https://github.com/agusalex/rssi-filter-profiling-ESP8266/blob/main/data/combined2.png])


Luego de probar diferentes scripts y distintas metodologías de experimentación, llegamos a conseguir la siguiente medición que era lo esperado:


### Kalman Filter

Basándonos en el trabajo de [Wouter Bulten](https://www.wouterbulten.nl/blog/tech/kalman-filters-explained-removing-noise-from-rssi-signals/) de quien usaremos algunas ideas más adelante. Aplicamos un filtro de Kalman por cada step de distancia para eliminar ruido. Esto redujo un poco los outliers.



![alt_text](images/image2.png "image_tooltip")




![alt_text](images/image3.png "image_tooltip")



### Ajuste de curva logaritmica

Según este [paper](https://www.researchgate.net/publication/221228342_Positioning_Technique_of_Wireless_LAN_Terminals_Using_RSSI_between_Terminals/figures?lo=1),

 (existen otras fórmulas que quedan por ser probadas ver [[1](https://www.researchgate.net/publication/327256074_Indoor_Positioning_Algorithm_Based_on_the_Improved_RSSI_Distance_Model/figures?lo=1)], [[2](https://www.researchgate.net/publication/273531227_Applying_received_signal_strength_based_methods_for_indoor_positioning_and_tracking_in_construction_applications)] y [[3](https://www.researchgate.net/publication/221228342_Positioning_Technique_of_Wireless_LAN_Terminals_Using_RSSI_between_Terminals)])

Queremos hallar **P0** para este sensor, esta será nuestra constante empírica.

Esta constante es la que va a hallar el la regresión para** Pr(d)**. En este caso **-19 (**la llamamos C**, 75 **es el residual). Para poder hallarla necesitamos un solo RSSI por cada step de distancia, para eso aplicamos la mediana de cada step al calcular la regresión logarítmica.



![alt_text](images/image4.png "image_tooltip")





![alt_text](images/image5.png "image_tooltip")



### Mediana por Step

Por cada step de distance aplicamos la mediana


![alt_text](images/image6.png)


![alt_text](images/image7.png)



### Función Inversa al Logaritmo


![alt_text](images/image8.png)


![alt_text](images/image9.png )


Con el **P0** que ya hallamos ahora aplicamos la función inversa al logaritmo de la distancia. De esta manera dado un **x** = rssi nos da un **y** = distancia. Lo que obtuvimos es un gráfico donde se ve mucho más claro nuestro margen de error.


### Funcion Inversa y Mediana


![alt_text](images/image10.png)


![alt_text](images/image11.png)



### Log de Todos los dispositivos


# 


![alt_text](images/image12.png)



# Conclusiones Parciales



*   Claramente la curva obtenida no es perfecta, pero luego de realizar una búsqueda más informada esta vez de otros trabajos similares , encontramos que no está mal tampoco. Ver  [[1](https://www.researchgate.net/publication/327256074_Indoor_Positioning_Algorithm_Based_on_the_Improved_RSSI_Distance_Model/figures?lo=1)], [[2](https://www.researchgate.net/publication/273531227_Applying_received_signal_strength_based_methods_for_indoor_positioning_and_tracking_in_construction_applications)] y [[3](https://www.researchgate.net/publication/221228342_Positioning_Technique_of_Wireless_LAN_Terminals_Using_RSSI_between_Terminals)]
*   Asumimos luego de ver el mismo comportamiento en 2 sensores durante la misma medición que la desviación que se produce de la medición esperada entre los 20 y los 40 metros 
    *   Parece ser alguna anomalía probablemente provocada por haber movido el trípode con los sensores o interferencia temporal. 
*   El sensor 3 tuvo problemas durante la medición, al punto que se desconecto hacia el final, por eso está solo de manera anecdótica el gráfico.
*   También se puede observar claramente que el desvío estándar se incrementa a medida que incrementa la distancia.
*   Observando otros trabajos, algunos indican que para perfilar un dispositivo solo alcanza con tomar una medición inicial a mínima distancia, filtrar dicha señal para eliminar outliers, buscar la mediana y hallar nuestra constante empírica P0.
    *   La curva logarítmica del Path Loss model una vez calibrada debería ser universal.
*   Que calibrar sea tan sencillo abre la puerta a muchas posibilidades, 
    *   por ejemplo algún sistema de autocalibración distribuida entre sensores en cuanto arrancan. Queda como algo a futuro


# Revision

Para hacer que sea más fácil de desarrollar este software y las pruebas que requiere, se replanteo el experimento de la siguiente manera:

Convertir los que serían nuestros sensores en transmisores y el transmisor de nuestro experimento en sensor.

De esta manera nos permite recopilar los datos en un solo dispositivo. Como en nuestro problema original podemos asumir la posición original de los sensores (ahora  transmisores) era conocida esto facilita aún más el problema, lo que es más, no estamos buscando un rastreo “en vivo” del dispositivo en cuestión, sino que desde principio a fin tendríamos toda la información para nuestro caso de uso. Esto debería dar mejores resultados para algoritmos predictivos de recorrido.



![drawing](https://docs.google.com/drawings/d/12345/export/png)


# Trabajo a Futuro



1. Sabiendo que los sensores son lo suficientemente precisos y que podemos confiar en sus mediciones podemos pasar a usar simulaciones para acelerar el proceso de desarrollo de software
2. Queda evaluar s~~i usar Trilateración o~~ Filtros de Partículas o ambas.
3. Luego de buscar mejor encontré muchos trabajos que hicieron cosas similares, en particular me interesó mucho uno de SLAM(Simultaneous localization and mapping) usando RSSI por bluetooth.
    1. En nuestro caso no haría falta la parte de mapping por que ya sabríamos la ubicación de los sensores
        1. No estaría mal como trabajo a futuro no saberla y que se auto descubran entre sí.
    2. Wouter Bulten hizo un trabajo con SLAM ([Presentación](https://code.wouterbulten.nl/human-slam-presentation/#/))[[4](https://drive.google.com/file/d/1pZQunkCecpp_uw0OI018BvRPODpPc4WP/view?usp=sharing)]
    3. Otro que hizo algo muy similar a lo que quiero pero con trilateracion, hace mas enfasis en calibrar [https://www.youtube.com/watch?v=CWvRJdF7oVE](https://www.youtube.com/watch?v=CWvRJdF7oVE)
4. Una vez definido el camino a seguir habría que simular datos de sensores y ver si podemos ubicarlos usando alguna de estas técnicas.
5. Una vez este sistema esté funcionando bien podemos aplicarlo a la vida real usando los datos recopilados con la metodología descrita en Revisión


# Referencias

[1] Li, Guoquan & Geng, Enxu & Ye, Zhouyang & Xu, Yongjun & Lin, Jinzhao & Pang, Yu. (2018). **Indoor Positioning Algorithm Based on the Improved RSSI Distance Model. Sensors.** 18. 2820. 10.3390/s18092820. [https://www.researchgate.net/publication/327256074_Indoor_Positioning_Algorithm_Based_on_the_Improved_RSSI_Distance_Model/figures?lo=1](https://www.researchgate.net/publication/327256074_Indoor_Positioning_Algorithm_Based_on_the_Improved_RSSI_Distance_Model/figures?lo=1)

[2]Soleimanifar, Meimanat & Shen, Xuesong & Lu, Ming & Nikolaidis, Ioanis. (2014). **Applying received signal strength based methods for indoor positioning and tracking in construction applications.** Canadian Journal of Civil Engineering. 41. 703-716. 10.1139/cjce-2013-0433. 

[https://www.researchgate.net/publication/273531227_Applying_received_signal_strength_based_methods_for_indoor_positioning_and_tracking_in_construction_applications](https://www.researchgate.net/publication/273531227_Applying_received_signal_strength_based_methods_for_indoor_positioning_and_tracking_in_construction_applications)

[3]Kitasuka, Teruaki & Hisazumi, Kenji & Nakanishi, Tsuneo & Fukuda, Akira. (2005). Positioning Technique of Wireless LAN Terminals Using RSSI between Terminals.. Proceedings of the 2005 International Conference on Pervasive Systems and Computing, PSC'05. 47-53. 

[https://www.researchgate.net/publication/221228342_Positioning_Technique_of_Wireless_LAN_Terminals_Using_RSSI_between_Terminals](https://www.researchgate.net/publication/221228342_Positioning_Technique_of_Wireless_LAN_Terminals_Using_RSSI_between_Terminals)

[4] W. Bulten, A. C. Van Rossum and W. F. G. Haselager, "Human SLAM, Indoor Localisation of Devices and Users," _2016 IEEE First International Conference on Internet-of-Things Design and Implementation (IoTDI)_, Berlin, Germany, 2016, pp. 211-222, doi: 10.1109/IoTDI.2015.19.

[https://drive.google.com/file/d/1pZQunkCecpp_uw0OI018BvRPODpPc4WP/view?usp=sharing](https://drive.google.com/file/d/1pZQunkCecpp_uw0OI018BvRPODpPc4WP/view?usp=sharing)
