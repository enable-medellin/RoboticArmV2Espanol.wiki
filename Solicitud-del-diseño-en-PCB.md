# **Introducción**

Aquí se encuentra la lista de componentes electrónicos que conforman el circuito principal y el procedimiento para ordenar el diseño de PCB para el Robotic Arm V2, si quieres aprender sobre el proceso de creación del PCB, el software que se implementó, o si quieres cambiar el diseño puedes ir [aqui](https://github.com/enable-medellin/RoboticArmV2/wiki/Create-the-PCB-Design-V2) 
# **1. Solicitar el PCB**

Para solicitar el PCB ve a la siguiente [página](https://www.pcbway.com/orderonline.aspx?x=100&y=100&num=10&Layersquote=2&Thicknessquote=1.6), crea una cuenta y coloca las siguientes especificaciones para el PCB:

Especificación|Descrición|
| :-----------: | :-----------: |
|Tipo de Board|Piezas únicas|
|Diseño diferente en Panel|(Déjalo por defecto - Sin seleccionar)|
|Tamaño (de uno)|40 mmX44 mm o 1.57 pulgadas X 1.73 pulgadas (Estas son las dimensiones que el PCB de El Medallo tiene por defecto, coloca tus dimensiones si tienes otras)|
|Cantidad (de uno)|10 o el número de tarjetas que quieras ordenar|
|Capas|2 Capas(Déjalo por defecto)|
|Material|FR-4(Déjalo por defecto)|
|FR4-TG|TG 130-140(Déjalo por defecto)|
|Espesor|1.6 mm(Déjalo por defecto)|
|Min Ruta/Espaciado|8/8mil = 0.2032 mm|
|Min Tamaño de orificio|0.3 mm(Déjalo por defecto)|
|Máscara de soldadura|Verde(Elige el que quieras)|
|Serigrafía|Blanco(Recuerda no usar color fuertes para tus diseños)|
|Dedos dorados|No(Déjalo por defecto)|
|Acabado de superficie|HASL with Lead(Déjalo por defecto)|
|Proceso de vias|Tending vias (Déjalo por defecto)|
|Acabado de cobre|5 oz Cu(1oz of Cu=1.37mil=0.0347mm)|
|Número de producto de PCB adicional|Unchecked(Déjalo por defecto)|

Las especificaciones deben verse como te mostramos a continuación:

![Order_1](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture11.JPG)

![Order_2](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture12.JPG)

PCBWay va a realizar el cálculo de la cantidad de dinero que tienes que pagar para pedir el PCB, de acuerdo con las especificaciones de diseño y envío. Además, te muestro el tiempo de elaboración y el tiempo de envío.
Continuando con tu órden, tienes que subir el archivo gerber en modo zip que previamente habías descargado, ellos van a inspeccionar el diseño para asegurarse de que todo está bien y va de acuerdo con las especificaciones con las que habías hecho el pedido. Esta inspección no tarda más de 2 o 3 horas (o también pueden enviarte un correo electrónico) y van a responderte si algo debe ser cambiado o si todo se encuentra bien. Para nuestro diseño PCB, todo está aprobado por lo que no debe haber problema con esto.
> Si te pierdes perdido en este paso, puedes ir a este [tutorial](https://www.youtube.com/watch?v=DMLStEh2eiY).
***
Después de eso, puedes hacer el pago por el diseño y esperar a que llegue el encargo a la dirección que colocaste. Recuerda guardar todos los recibos e información que te han dado, en caso de que algo vaya mal con el envío.

# **2. Encargo y soldadura del dispositivo**

Una vez tengas la tarjeta del PCB, debería verse como a continuación:

![Phisical_PCB](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture13.JPG)

En esta tarjeta usamos los siguientes dispositivos (Recuerda de tener una cantidad considerable de cada uno):

|Dispositivo|Enlace de compra|
| :-----------: | :-----------: |
|![1K](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture1.JPG)|[1K Resistor 0805 (1/4W)](https://www.didacticaselectronicas.com/index.php/componentes-pasivos/resistencias/montaje-superficial-smd/0805-1/resistencia-1k-0805-smd-superficial-1-4w-0805-detail)|
|![3.3K](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture1.JPG)|[3.3K Resistor 1206 (1/4W)](https://www.didacticaselectronicas.com/index.php/componentes-pasivos/resistencias/montaje-superficial-smd/1206-1/resistencias-1206-3-3k-ohm-smd-14w-resistencia-superficial-1206-detail)|
|![5.1K](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture1.JPG)|[5.1K Resistor 1206 (1/4W)](https://www.didacticaselectronicas.com/index.php/componentes-pasivos/resistencias/montaje-superficial-smd/1206-1/resistencias-1206-smd-5-1k-1-4w-superficial-1206-detail)|
|![Capacitor](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture2.JPG)|[0.1uF Ceramic Capacitor-50V](https://www.didacticaselectronicas.com/index.php/componentes-pasivos/capacitores/ceramicos/capacitor-ceramico-01uf-50v-encapsulado-0805-condensadores-smd-superficial-detail)|
|![2A_Fuse](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture3.JPG)|[2A Fuse 0451-125V](https://www.didacticaselectronicas.com/index.php/componentes-pasivos/fusibles/superficiales-smd/fusible-r%C3%A1pido-smd-0451-2a-micro-fusible-r%C3%A1pido-fusible-montaje-superficial-fusible-smd-451-2a-detail)|
|![Arduino_Nano](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture4.JPG)|[Arduino Nano](https://www.bigtronica.com/poblado/sistemas-arduino/tarjetas-arduino/9-arduino-nano.html?search_query=arduino+nano&results=10)|
|![Voltage_Regulator](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture5.JPG)|[MP1584EN Voltage Regulator](https://www.bigtronica.com/poblado/fuentes-de-alimentacion/192-fuente-dc-dc-regulador-3a-mp1584en.html?search_query=MP1584&results=1)|
|![Headers](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture6.JPG)|[Male Header 2.54mm 1x40](https://www.bigtronica.com/poblado/componentes-mecanicos/borneras-conectores/1669-header-macho-254mm-x-40-pines.html?search_query=Header+angulo&results=1) and [Male Header 2.54mm 2x40](https://www.didacticaselectronicas.com/index.php/suiches-y-conectores/headers/header-macho-2x40p-en-l-2-54mm-regleta-conector-header-macho-en-l-en-angulo-header-macho-2x40l-2x40p-2x40-pines-con-089-detail)|
|![JST_Connectors](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture7.JPG)|[JST Connectors](https://www.didacticaselectronicas.com/index.php/cables/con-conector/jst/kit-conectores-jst-2p-blanco-cable,-conector,-jst,-a%C3%A9reo,-dos-lineas,-2p-detail)|

Después de obtener todos los dispositivos, puedes proceder con soldar el circuito, para hacerlo por favor sigue el siguiente paso a paso:
1. Solda los resistores de 3.3K y 5.1K en la capa inferior.
2. Solda el fusible y los capacitores. La resistencia de 1K y el pin header macho de 2x1 en la huella del switch de bloqueo en la capa superior.
3. Configura la salida del MP1584EN a 5V. Luego puedes soldar el regulador en la capa superior.
4. Coloca el Arduino Nano en la capa superior, te sugerimos que hagas esto solo con los pines que necesitas y hazlo lento (Tomate tu tiempo). Por cada pin que hayas soldado, deja que se enfríe y también al arduino. Esto es para que el arduino no se dañe y se derria el ATMEGA.
5. Solda el pin header macho de 2x6 en la huella que es para los servomotores y el EMG, y el conector JST en la huella para las baterías.

Una vez hayas terminado, deberías tener algo como se muestra acá:

![Finished_Circuit](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture14.JPG)

¡Ya has terminado!. Esperamos que te haya servido de ayuda