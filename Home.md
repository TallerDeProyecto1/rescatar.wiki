# rescatAR
El presente proyecto pretende contribuir a disminuir la fatalidad en las rutas argentinas, mediante la integración de la tecnología GSM/GPRS, sensores de aceleración, giroscopios y la Computadora Industrial Abierta Argentina,  en un dispositivo capaz de determinar cuándo se produce un siniestro automovilístico que requiera la intervención de los servicios de asistencia médica y ser capaz de enviar un pedido de socorro.

##Objetivos
El objetivo primario del proyecto consiste en lograr que la CIAA recoja y analice datos de un acelerómetro para detectar colisiones automovilísticas,utilizando un módulo GSM/GPRS para poder reportar las mismas a los servicios de asistencia, contando con un conjunto de teclas y luces para la interacción con el usuario(como por ejemplo un botón de pánico y un botón para cancelar la alerta).
Paralelamente, se desarrolló una aplicación android que instalada en el teléfono que recibe el mensaje SMS de socorro muestra en un mapa interactivo la ubicación del accidente.
Al no poder disponer de un dispositivo GPS, se recurrió a simular  mediante coordenadas arbitrarias la ubicación del pedido de ayuda. No obstante, se pretende seguir avanzando con el proyecto y realizar las modificaciones necesarias para la incorporación de un módulo GPS que permita determinar con precisión la locación del siniestro automovilístico.

##Hardware
Dispositivos utilizados
El hardware utilizado consiste en: 
* Un acelerómetro/giroscopio (Figura 1) MPU 6050 (on GY-521 board) que proveerá información para que un algoritmo identifique que se produjo un siniestro de tránsito.
* Un módulo GSM/GPRS Telit GE864-QUAD (on CS1152A board) para comunicarse con el servicio de emergencia (Figura 2).
* Una EDU-CIAA NXP como unidad de procesamiento de datos (Figura 3). 
* Un celular con sistema operativo Android 4.3 o superior
![Acelerometro, modulo GSM/GPRS, edu-ciaa-NXP](http://i.imgur.com/knOcfnT.png)

####Alimentacion de los dispositivos:
Considerando que el dispositivo se utilizará en un automóvil, y por compatibilidad con la batería del mismo, decidimos que la alimentación principal sea de 12V de corriente continua (CC de ahora en adelante), a partir de la cual mediante dos circuitos reguladores de tensión obtendremos 5V de CC y 3,8V de CC (como se puede ver en la figura 4) para alimentar la edu-ciaa y el módulo GSM/GPRS respectivamente. 

El acelerómetro se alimenta con 5V pero es la edu-ciaa la que se encarga de hacerlo.

En la carpeta [Hardware](https://github.com/TallerDeProyecto1/rescatar/tree/master/Hardware) del repositorio, se pueden ver los crcuitos reguladores de tension, los cuales fueron diseñados utilizando [KiCad](http://kicad-pcb.org/)
