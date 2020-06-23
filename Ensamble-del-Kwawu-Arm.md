# Introducción

Este capitulo cubre en ensamble de la mayoría de piezas del brazo Kwawu original, sin incluir los componentes electrónicos, esto cubrirá principalmente en ensamble y encordado de la mano y su fijación a las partes del brazo. Este documento asume que ya tienes todos los [componentes impresos](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Impresion).

> Toda esta esta documentación fue copiada del pdf "Printing and Assembly of Kwawu Arm 2.0 Socket Version" que fue escrito por Jacquin Buchanan, los archivos originales pueden encontrarse [aqui](http://ocltoolkit.h2020ibus.eu/product/kwawu-socket-design-external-affiliate-product).

# Preparación
## Partes y herramientas
Asegurate de tener todas las piezas mecánicas [listadas](https://docs.google.com/spreadsheets/d/1J_KElpbI2e2fsmDbo6ZYc0AIcntSwFwn6EK6uJersbk/edit?usp=sharing), como también las [herramientas requeridas](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Lista-de-partes-V2) (La pistola de calor y la estación de soldadura no se requieren para esta porción del montaje, aunque un multímetro es util para resolver problemas).

## Preparación de las partes impresas
Preparate para lijar, acomodar y pulir las piezas. Si orientaste las falanges de los dedos como te sugerimos en la impresión vas a tener que lijar la parte trasera curva de las piezas. Si hay soportes añadidos significa que esta parte de atrás no es redonda.

Es posible que en la mano impresa, los pequeños agujeros para los hilos pueden cerrarse durante el proceso de impresión. Se 
puede encontrar alambre galvanizado para colgar cuadros en ferreterías locales. Es generalmente lo suficientemente rígido como para forzar su paso a través de los orificios y destaparlos. En algunos casos para forzar el cable a través del orificio puedes calentarlos con un cautin y luego moverlos dentro del interior del agujero para suavizar el interior de los canales.

Limpia las roscas con un perno de metal o una herramienta de roscado. La parte superior de la palma tiene roscas que coinciden con el tamaño configurado en OperSCAD. Trata de colocar los tornillos para que queden justo en la parte superior de la palma. Puede que necesites calentar el tornillo para ayudar con la limpieza de las roscas.

# Ensamble
## Ensamble de la mano
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-HandRender.jpg" width="500"> 

Organiza las piezas de los dedos en orden de manera que encajen en la mano. Cada pieza de los dedos es diferente, por lo que deberías asegurarte de tener las partes correctas en el orden adecuado antes de empezar a armar la mano.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-FingerNumber.jpg" width="500"> 

> Nota: Las piezas de los dedos tienen un número estampado en ellos. Estos corresponden a los números de los dedos de 1 a 5 comenzando con el pulgar. Las articulaciones de los dedos varían en su longitud, por lo que generalmente puedes darte cuenta cuál falange corresponde con cuál ranura para el dedo. La articulación debe encajar cómodamente. Dependiendo de tu impresora puede que necesites imprimir la articulación ligeramente más larga o pequeña para que encaje bien. Esto puede ser alrededor entre 90% - 115% en escala, si es necesario asegúrate de solo escalar a lo largo de 2 ejes para mantener la longitud de las articulaciones del mismo tamaño.

## Ensamblando el antebrazo 

Si eres afortunado de tener una impresora lo suficientemente grande para imprimir el brazo como una sola pieza esta sección la puedes obviar.

Usa pegamento de cianocrilato como superpegas o epoxy de dos partes para adherir las dos piezas del antebrazo. Usa palillos de dientes para esparcir una pequeña cantidad de pegamento a lo largo de los bordes que conectan las partes del brazo. El epoxy en ocasiones funciona mejor que el superpegamento, dependiento en el tipo de plástico.

Para PLA puedes crear un compuesto de PLA y cloroformo para unir las 2 piezas, si usas este método asegúrate de estar en una zona bien ventilada.

## Termoformado del brazalete
En este punto antes de termoformar puedes trazar y cortar la espuma para que encaje al interior del brazalete (cuff). No adhieras la espuma hasta después de termoformar. No hay una manera establecidad de formar el brazalete, solo asegúrate que cuando le des forma uses el extremo del antebrazo como referencia para que los agujeros de los tornillos se alineen.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-Cuff1.jpg" height="300"> 
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-Cuff2.jpg" height="300"> 

>Nota: Este documento no repasa como thermoformar, pero puedes encontrar muchos videos en línea. Básicamente calientas el plástico hasta que esté suave, le das forma y esperas a que el plástico se enfríe en su nueva forma. Repite este proceso hasta que la pieza esté adecuada. El PLA puede también termoformarse con agua hirviendo, pero PETG requiere una pistola de calor.

## Hilado de la mano
Para que la manos sea atada recomendamos el uso de Nylon de pesca como hilo.

>Nota: El brazo Kwawu originalmente realizaba el proceso de colocar los hilos con un método diferente. Hay 5 puntos en el interior de la palma con orificios que permiten que el hilo sea atado a la palma. *Ignora estos agujeros* ya que no son usados.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-Stringing.jpg" height="500"> 

### Dedos
Para los hilos rojo, naraja y rosa
1. Enhebra el hilo a través del orificio correspondiente en la palma
1. Enhebra el hilo a través del canal de la falange y sus orificios.
1. Enhebra el hilo en la punta del dedo, de manera que el hilo se devuelva a través del segundo canal de la falange hacia el agujero de la palma.
1. Atalo en la pieza llamada "Whippletree", vas a queres que esté tan cerca de la parte frontal del interior de la palma como sea posible sin que haya que aplicar presión en los dedos. Un par de milímetros de separación es ideal.

### Pulgar
1. Enhebra el hilo a través del orificio correspondiente en la palma
1. Enhebra el hilo a través del canal de la falange y sus orificios.
1. Enhebra el hilo en la punta del dedo, de manera que el hilo se devuelva a través del segundo canal de la falange hacia el agujero de la palma.
1. Ata el hilo en un bucle.
1. Coge otro pedazo de hilo y átalo a este bucle.

Una vez hayas terminado de tirar de cada una de las cuerdas, asegurate que cada par de dedos están balanceados, de manera que los dedos puedan halar sin inconvenientes.

## Cómo colocar el tornillo de la muñeca

Atornilla el tornillo de la muñeca en el antebrazo. Luego coloca el buje de compresión de muñeca (wrist compression bushing) sobre el tornillo. Ahora atornilla la mano en la parte restante, asegúrate que la parte plana del tornillo se encuentre en dirección de la mano y la parte abierta hacia el brazo. El perímetro externo del buje debe encajar sobre el brazo para cubrir la brecha. Este buje le permite al beneficiario ajustar la posición de la mano realizando una rotación de 1/4 en cualquiera de las dos direcciones y mantener esta posición. Puede cortar una arandela de la espuma que estás utilizando para el revestimiento en lugar del buje impreso de TPU. Lo importante es que la espuma proporcione compresión suficiente para mantener la mano firme en varios ángulos.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-ArmBolt.jpg" height="500"> 

## Ensamble del resto del brazo y colocación de la caja del motor

Antes de atornillar el antebrazo con el tornillo de la muñeca, asegúrese que la pieza MotorBox sea la correcta para el brazo que se encuentra ensamblando. Elija el servomotor y atornille la pieza ServoHorn a este, aquí es donde el cordón de nylon que contrae los dedos del brazo robótico se fija. Para esto se puede usar el tornillo que viene con el empaquetado del servo motor.

 <img src="https://github.com/enable-medellin/RoboticArmV2/blob/master/wiki_images/1.jpeg" width="300"> 
 <img src="https://github.com/enable-medellin/RoboticArmV2/blob/master/wiki_images/4.jpeg" width="300"> 

Atornilla el servo motor a la pieza MotorBox de manera que los cables de conexión (rojo, naranja y café) estén en la dirección opuesta al tornillo de la muñeca. Luego, pega el PCB en la parte trasera del MotorBox. ¡No olvide cargar primero el código!

<img src="https://github.com/enable-medellin/RoboticArmV2/blob/master/wiki_images/2.jpeg" width="300">
<img src="https://github.com/enable-medellin/RoboticArmV2/blob/master/wiki_images/3.jpeg" width="300">  

Inserte el antebrazo a la muñeca, luego ate el cordón de nylon proveniente del tornillo de la muñeca a uno de los agujeros del ServoHorn, asegúrese de hacer un nudo fuerte y que el cordón se encuentre en el centro de la rueda, de manera que no se salga cuando el servo motor comience a rotar. Esto es importante puesto que el agarre de la mano depende en cómo el cordón está atado al servo motor. Luego de esto puede pegar o atronillar la caja del motor (MotorBox) al interior del brazo, dejamos este paso a su decisión ya que cada antebrazo puede tener diferentes anchos, de manera que la ubicación del MotorBox puede variar.

<img src="https://github.com/enable-medellin/RoboticArmV2/blob/master/wiki_images/5.jpg" width="700"> 

Coloque el interruptor de encendido/apagado en su agujero respectivo del antebrazo, no requiere pegarse pero si se quiere asegurar de que no se salga, aplica un poco de silicona liquida en los bordes del agujero y luego coloca el interruptor. Ahora estamos listos para ensamblar el brazalete (Cuff) y el soporte de baterías, inserte el soporte de baterías al brazalete sin colocarle las baterías. Luego, use la pistola de calor para darle forma alrededor del tricep del beneficiario, o un objeto cilíndrico con el mismo radio de la persona que va a usar el brazo robótico. Atornille las puntas del brazalete al antebrazo y coloque las baterías. Ahora todo está en su respectivo lugar, el brazo robótico está listo para ser usado por el beneficiario. El propósito de los agujeros a los lados del brazalete es para atar el velcro alrededor del brazo del beneficiario.