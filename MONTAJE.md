# Trabajando con la base

Una vez decidido que íbamos a trabajar con una placa de madera de 14x14 lo que primero que debimos hacer es lijarlo para quitarle las posibles impurezas y poder trabajar con ello. 
Una vez hecho esto, dispusimos todos los materiales para empezar el montaje:

![materiales](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/materiales_completos.jpeg)

Lo siguiente que decidimos hacer fué marcar en la placa los lugares donde aproximadamente irían los sensores con un lápiz. Además indicamos también los lugares donde tendríamos que hacer los taladros para meter los tornillos. Esto fué realizado para la parte de abajo donde írian la rueda loca, los dos servos y los dos sensores infrarrojos y para la parte de arriba donde irían la placa arduino, la protoboard y la base del sensor ultrasonidos. En la siguiente imagen podemos ver la parte de abajo del robot:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/plantilla_abajo_inicial.jpeg)
Muestro también la parte arriba del robot marcada:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/plantilla_agujeros_elementos.jpeg)

# Montaje de las ruedas

El siguiente paso que decidí hacer es realizar el montaje de la rueda primero a la corona del servo y después al propio servomotor.
Como ya comentamos anteriormente las ruedas irían ancladas con dos tornillos a la corona del servo que cuenta con 4 brazos.
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/ruedas.jpeg)
En la siguiente imagen apreciamos las ruedas ya unidas a la corona:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/rueas_corona.jpeg)

En este momento surgió uno de los problemas del montaje: a la hora de unir la corona al servo los tornillos sobresalían tanto por la parte de atrás de la rueda que era imposible que el servo girase 180º para recorrer una vuelta completa. Ante este problema decidí cortar los tornillos con un alicate para que quedaran lo más a ras posible de la parte de atrás de la rueda:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/ruedas_cortados_tornillos.jpeg)
Después de cortar los 4 tornillos finalmente completamos el montaje de las ruedas:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/ruedas_unidas_servo.jpeg)

# Sensores infrarrojos

Una vez teníamos las ruedas montadas decidimos añadir los sensores infrarrojos al robot:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/infrarrojos.jpeg)

Para ello debíamos hacer unos taladros en la madera para poder meter los tornillos. En este caso decidimos usar una broca de 2,75 mm:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/broca.jpeg)
Decidimos también que los sensores estuvieran un poco más dentro de la placa y no tan afuera para que no sobresalieran al tener una forma hexagonal
Podemos ver en la siguiente foto los taladros realizados para uno de los sensores:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/agujero_infra.jpeg)

Una vez realizado los agujeros debemos coger dos tornillos de 4 mm rosca-madera y dos tuercas del mismo tamaño para cada uno de los sensores. En esta foto podemos ver el montaje de uno de ellos:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/un_infra.jpeg)
Quedaría colocar el otro para que quedase simétrico:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/infra_puestos.jpeg)

Como se puede apreciar en las fotos, otro de los problemas durante el montaje fué que nos equivocamos a la hora de poner los sensores infrarrojos ya que los colocamos al revés (potenciómetro mirando al suelo). Debido a ello tuvimos que retirarlos y darles la vuelta. Ahora apareció otro problema ya que con una tuerca no nos bastaba para poner el sensor ya que el potenciómetro chocaba con la parte de abajo del coche por lo que decidimos incluir una segunda tuerca:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/sensor_infra_cambiado.jpeg)

# Base para el sensor ultrasonidos

El siguiente paso era colocar la base del sensor ultrasonidos en la que iría encajado el sensor en la parte frontal del coche, en el medio de esta. Los agujeros para los tornillos los realizamos a la par que los de los infrarrojos ya que nos suponía más facilidad a la hora de taladrar. Además lo atornillamos antes de incluir las ruedas debido a que con ellas hubiera sido más complicado atornillar. En este caso utilizamos una base para el ultrasonidos ya fabricada que compramos en una tienda de componentes eléctronicos:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/base_sensor_ultra.jpeg)

En la siguiente foto podemos ver el resultado de incluir la base donde irá acoplado el sensor ultrasonidos al robot:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/vista_base_ultrasonidos.jpeg)

# Placa Elegoo UNO R3

El siguiente paso era colocar la placa que utilizaríamos para nuestro proyecto. En este caso habíamos elegido Elegoo UNO R3 que iría colocado en la parte de arriba del robot. Esta placa con agujeros por los que se pueden pasar los tornillos así qué en un principio pensamos en anclar la placa con cuatro tornillos a la madera. Más tarde pensamos que tal vez si los tornillos estaban demasiado apretados podrían hacer que los pines por debajo de la placa sufriesen algún daño. Como solución a esto encontramos una pieza redonda que tenía velcro en su superficie y decidimos anclar la placa con un tornillo y con la pieza de velcro por debajo de la placa.
En esta foto podemos apreciar la pieza que usamos:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/belcro.jpeg)

En la siguiente figura apreciamos como quedó la placa sobre el robot:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/arriba.jpeg)

# Incluyendo las ruedas

El siguiente paso que seguimos fué el de añadir las ruedas al robot. En un principio pensamos en realizar un soporte para ellas pero ante la falta de madera optamos por pegarlas con cinta de doble cara al robot:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/abajo_sin_loca.jpeg)

Después de ello añadimos la junta tórica a las ruedas para que esta pueda deslizarse correctamente y mejorar la adherencia:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/rueda_torica.jpeg)

# El problema de la estabilidad 

Una vez puestas las ruedas en el robot quedaba lidiar con el problema de la estabilidad. Nos faltaba por incluir la rueda loca en el robot y no habíamos tenido en cuenta que las ruedas eran demasiado grandes y el robot no iba a poder estar a la misma altura ya que la rueda loca era muy pequeña. En un principio pensamos incluir un taco de madera para que la rueda loca estuviera más loca pero nos resultaba muy rudimentario. Finalmente decidimos construir una estructura (base) con escuadras unidas por un remache sobre la que se sostendría la rueda loca y nos permitía aumentar la altura para que se adaptase a la de las ruedas traseras. Para ello usamos dos escuadras y un remache de 6 mm. En la siguiente foto vemos una de las escuadras que utilizamos:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/escuadra.jpeg)

En las siguientes imágenes vemos varias vistas del resultado de la base para la rueda loca:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/vista_base_escuadra2.jpeg)
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/base_rueda_loca.jpeg)
Para la colocación de esta base hemos tenido que tener en cuenta su posición y para ello la hemos atornillado a 7 cm de los lados del robot 

# Protoboard

Por último lo que queda por incluir al robot (a parte de la batería que será añadida después) es la protoboard. Para incluirla hemos optado por usar cinta de doble cara de nuevo para sujetarlo a la marca que antes habíamos realizado:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/final_2.jpeg)

# Lío de cables 

Para poder trabajar con la placa y los sensores necesitamos añadir los cables:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/montaje_cableado.png)

Como vemos en la imagen existe un lío de cables importante por lo que decidimos juntar los cable usando bridas:

![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/cables_unidos_atras.jpeg)

# Resultado final

En las siguientes imágenes podemos apreciar el resultado final del robot:
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/robot_cables.jpeg)
![](https://github.com/tapi1300/Mecatronica-Proyecto/blob/main/fotos/final_frente.jpeg)

