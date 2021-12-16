En esta página iremos comentando uno a uno cada uno de los componentes incluyendo especificaciones y carácteristicas para más tarde mostrar una aproximación al diseño 3D de cada uno de ellos, en algunos casos de forma minimalista

# 1.COMPONENTES Y CARACTERÍSTICAS

# **Servo SM-s4303R**

Usaremos dos servo-motores de rotación continua ya que nos permiten girar completamente la rueda para realizar el movimiento. En este caso usaremos un servo de corriente continua que alcanza velocidades de rotación de 54 RPM conectado a un voltaje de 6V (en este caso no llegaremos nunca al máximo voltaje debido a la placa que serán 5V)

Fuente: [Datasheet](http://www.datasheet.es/PDF/897794/SM-S4303R-pdf.html)

Además usaremos una corona de 4 puntas. El servo, junto con la corona ha sido proporcionado por [Obijuan](https://github.com/Obijuan)
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/servo_corona.jpg)

# **Ruedas**

En este caso al contar con el servo SM-s4303R decidimos utilizar las ruedas para una corona de 4 brazos. Usamos el diseño para la rueda del printbot compatible con nuestro servo: [rueda](https://github.com/Obijuan/printbot_part_library/tree/master/wheels/Servo-SM-4303R-compatible). En la siguiente imagen podemos ver el diseño 3D de esta:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/rueda.png)

Para imprimirla rueda utilizamos la impresora presente en el laboratorio de robótica: la impresora BCN3D SIGMA D25. 
Para ello necesitamos [un software de impresión 3D](https://www.bcn3d.com/es/bcn3d-stratos/) que nos permita trabajar con los archivos stl exportados desde Freecad. En este caso tardamos 1 hora y media en imprimir las dos ruedas ya que estaban las dos impresoras disponibles
Con una de ellas tuvimos problemas a la hora de retirarla pero decidimos no repetirla ya qué las impurezas no afectaban al hueco donde iría colocada la junta tórica. En esta imagen podemos ver el resultado de la impresión 3D:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/ruedas.jpeg)

# **Rueda loca**

En este caso utilizamos una rueda loca metálica de 9,5 mm que nos permita movernos en todas direcciones con sólo dos ruedas motrices

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/rueda_loca.jpg)

# **Base del robot**

En este caso usamos madera para la base del robot. Era un trozo de madera de 14x14 cm que debimos lijar para poder trabajar con ella mejor.

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/madera.png)

# **Placa**

En este caso decidimos usar la placa Elegoo UNO R3 compatible con Arduino 

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/elego.jpeg)

Algunas de las carácterísticas más importantes son:

* Microcontrolador: ATmega328
* Voltaje de operación: 5V
* Pines digitales: 14( de los cuales 6 proporcionan salida PWM)
* Pines analógicos: 6

Fuente: [Datasheet](https://epow0.org/~amki/car_kit/Datasheet/ELEGOO%20UNO%20R3%20Board.pdf)

# **Protoboard**

En un principio ibámos a utilizar una protoboard más larga pero nuestro compañero [Dani ](https://github.com/DanParSeg/) nos prestó una placa de 82x55 mm que se adaptaba mejor a nuestras medidas así que decidimos usarla

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/protoboard.png)

# **Infrarrojos**

En este caso usaremos un ZUMbloq infrarrojos que nos permite detectar la luz reflejada y es capaz de diferenciar entre blanco y negro.

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/infrarrojos.jpeg)

# **Ultrasonidos**

Para el robot usamos el ultrasonidos HC-SR04. Es un sensor que nos permite medir distancia mediante ultrasonidos. Las carácteristicas más importantes son:

* Voltaje de operación: 5V
* Rango de medición: 2 a 450 cm 
* Precisión: +- 3mm
* Ángulo de apertura: 15º
* Frecuencia de ultrasonidos: 40 KHz

Fuente: [Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf)

Dispone además de 4 pines: 
* VCC (voltaje)
* TRIG (Disparo del ultrasonidos)
* ECHO (Recepción del ultrasonidos)
* GND (tierra)

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/ultrasound.jpeg)

Además utilizamos una base específica para anclar nuestro sensor al robot:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/base_sensor_ultra.jpeg)

# **Cableado**

Para el proyecto necesitaremos cables tipo macho-macho y macho-hembra. En las siguientes imágenes podemos apreciar las condiciones de cada tipo respectivamente.

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/cablemachomacho.jpg)

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/cablemachohembra.jpg)

# **Tornillería**

Para este robot hemos utilizado tornillos rosca madera de 4 mm

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/tornillo.jpeg)

Usamos también tuercas de 4 mm

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/tuerca.jpeg)

Para realizar los agujeros en los que irían los tornillos usamos una broca de 2,75 mm

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/broca.jpeg)

# **Escuadras y remaches**

Como explicaré en la parte correspondiente al [montaje](https://github.com/tapi1300/Mecatronica-Proyecto/wiki/MONTAJE), para realizar la base para la rueda loca ha sido necesario el uso de dos escuadras y un remache de aluminio de 6 mm

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/escuadra.jpeg)

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/remache.png)

# **Juntas tóricas**

Usamos también dos juntas tóricas apropiadas para el diámetro de nuestra rueda que es de 55 mm

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/torica.jpeg)

# **Batería**

Usaremos una batería de 5V para no tener que usar un regulador de tensión, ya que el arduino solo acepta 5V de tensión máxima:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/bateria1.jpeg)

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/bateria2.jpeg)
# 2.DISEÑO 3D

En este apartado mostraremos los diseños 3D diseñados mediante Freecad. En este proyecto hemos realizado dos versiones del robot con medidas y elementos diferentes por los que mostraré los dos.

# **Servo**

En las siguientes imágenes podemos apreciar el diseño 3D de ambos componentes por separado(servo y corona). El diseño 3D de estas piezas lo hemos obtenido de la [biblioteca oficial de piezas de Freecad](https://github.com/FreeCAD/FreeCAD-library/tree/master/Electrical%20Parts/Servos/SpringRC-SM-S4303R)                                                  

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/servo.png)

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/corona.png)

# **Rueda**

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/rueda.png)

# **Rueda loca**

En este caso realizamos dos diseños de la rueda loca:

Diseño inicial:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/rueda_loca_inicial.png)

Diseño final:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/rueda_loca_final.png)

# **Base del robot**:

De nuevo realizamos dos modelos para la base del robot. En un principio pensamos que sería más alargada pero finalmente decidimos hacerlo como un cuadrado

Diseño inicial:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/base_robot_init3d.png)

Diseño final:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/base_robot_def3d.png)

# **Elegoo**

Diseño minimalista de la placa Elegoo UNO R3

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/elegoo.png)

# **Infrarrojos**

Realizamos un diseño minimalista del sensor infrarrojos

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/infra3d.png)

# **Ultrasonidos**

Realizamos un diseño minimalista para el sensor ultrasonidos. A su vez realizamos un diseño inicial de la base para el sensor(iba a ser de madera inicialmente) y una para la definitiva (plástico y anclada con tornillos)

HC-SR04:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/hc3d.png)

Diseño inicial de la base del sensor:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/base_ultra3d.png)

Diseño final de la base del sensor:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/base_final3d.png)

# **Base rueda loca**

Primero diseñamos una escuadra que usaremos para la base de la rueda loca:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/escuadras.png)

Seguidamente unimos las dos escuadras:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/base_rueda_loca3d.png)

Finalmente añadimos la rueda loca a la base:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/union_rueda_loca.png)

# **Protoboard**

Realizamos un diseño minimalista de la protoboard ya que solo queriamos comprobar como se ajustaba al diseño final

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/proto.png)

# **Diseño final**

Por último muestro los dos diseños finales para este robot:

Diseño final inicial:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/dise%C3%B1o_final_inicial.jpeg)

Diseño final definitivo:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/img_wiki/dise%C3%B1o_final3d.png)