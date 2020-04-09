# Introducción

Este documento te guiará por el proceso de usar OpenSCAD para establecer el tamaño y hacer un archivo de impresión STL para el Robotic Arm V2. Ya deberías tener las medidas requeridas del beneficiario de la [recolección de informacion de beneficiario](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Recoleccion-dei-informacion-de-beneficiario)

# Descarga e instalación de OpenSCAD
Para descargar e instalar OpenSCAD necesitas la ultima foto de desarrollo para poder utilizar las características de personalización. A diferencia de la antigua versión estable que tiene un icono de programación amarillo, la imagen de desarrollo tiene un icono azul. Lo puedes encontrar aquí:[http://www.openscad.org/downloads.html#snapshots](http://www.openscad.org/downloads.html#snapshots), si quieres aprender sobre como usar el software puedes revisar la [preparacion de archivo](https://github.com/enable-medellin/ElMedalloBionicArmEspanol/wiki/Preparaci%C3%B3n-de-archivos-V1) para la segunda versión, hay una explicación detallada de cómo cambiar los parámetros y redimensionar todos los elementos.

# Archivos CAD
Todos los archivos para _El Medallo 2_ (al menos la porción de CAD) pueden encontrarse [aqui](https://drive.google.com/open?id=1aJMjnBAVQVhkLMHuHbcVKKd_ftCwgcwu).

# Los archivos OpenSCAD
## Modificaciones al Kwawu Arm
El Medallo 2 es una modificación del [Kwawu Arm 2.0 (socket verison)](https://www.thingiverse.com/thing:2841281) y todos los cambios van a ser discutidos en relación con este en vez de El Medallo.

### Los componentes OpenScad agregados son:
- Interior de Arm2: este es usado para ayudar a crear una forma de manga de ajuste (un socket de bajo recurso) que encaja en el interior del brazo. Instrucciones de esto pueden ser encontradas [aqui](https://github.com/enable-medellin/el-medallo-bionic-arm/wiki/v1-Form-Fitting-Insert) de lo contrario, no es abordado en este documento.
- MotorBox: este es el principal componente agregado y sostiene el motor y el PCB, se desliza dentro de el componente _Arm_.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-PartMotorBox.JPG" height=150 align="middle">

- PCB Clips: 4 de estos clips son usados y embalados al componente _MotorBox_ para sostener el PCB en su lugar.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-PartPCBClips.JPG" height=150 align="middle">

- MotorAccess: Esta es una tapa que se adhiere al componente _Arm1_ y cubre el orificio de acceso.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-PartMotorAccess.JPG" height=150 align="middle">

### Los componentes OpenSCAD modificados son:
- Arm1: Este ha sido modificado para tener orificios de acceso para insertar la canilla, además que proporciona espacio extra para los componentes internos en caso de que no se ajusten bien al interior del brazo. Esto ocurre automáticamente cuando el dispositivo es escalado. 

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-PartArm1.JPG" height=200 align="middle">

- Cuff: Ahora tiene una caja para colocarle baterías.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-PartCuff.JPG" height=150 align="middle">

### Otros componentes agregados
- Caja de batería: Esto sostiene las baterias y es embalado en el _Cuff_
- Battery lid: Esta canilla se fija a la caja de batería y su función es cubrir las pilas.
- Spool: Este amarra el servomotor interior y tira de los tendonde de la mano.

### Una nota respecto la función OrientMotorBox()

La posición de los archivos STL de la construcción original del Kwawu arm es muy importante. Cuando partes son importadas y combinadas con otros componentes, la posición importa bastante. OrientMotorx es una transformación y rotación que mueve el _MotorBox_ para alinearse con el componente o_arm1.stl. Toma en consideración la personalización paramétrica de los componentes internos de las partes.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-OrientMotorBox1.JPG" width=300 align="middle">

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-OrientMotorBox2.JPG" width=300 align="middle">

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-OrientMotorBox3.JPG" width=300 align="middle">

Esto es también usado siempre que una parte necesite ser colocada en relación a la caja del motor y luego aplicada al parte del brazo, tal como los orificios de acceso, orificios de tornillos o cortes para asegurar que los componentes aun puedan encajar. Si necesitas hacer una modificación del brazo donde su posición relativa al motor o al PCB es esencial entonces puedes colocarla en relación a la parte del _MotorBox_ y luego aplicar la traslación OrientMotorBox().

## Una guía para usar la opción de personalización

A lo largo de las opciones de personalización ya provistas por el Kwawu Arm 2.0 hay unas pestañas extras para colocar el PCB y mover los nuevos componentes internos agregados.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-OpenScadMenus.JPG" width=150 align="middle">

La única característica agregada en el menú de dimensionamiento es una opción en la que puedes colocar más arriba las adhesiones al _Cuff_. Esto permite termo-formar apropiadamente el brazalete en casos en los que el paciente tiene una extremidad residual de antebrazo mucho más larga que su bicep.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-CuffHeighten1.JPG" width=300 align="middle">

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-CuffHeighten2.JPG" width=300 align="middle">

### Opciones de PCB
En este menú puedes decidir si agregar un PCB, esto modificará el montaje interno del motor y el componente _arm1_ para permitirle espacio y un método de colocación para el PCB. Las opciones disponibles para el PCB son:

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-PCBMenu.JPG" width=300 align="middle">

- PCB Width: Ingresa el ancho (el lado más corto) de tu PCB de borde a borde. Esto va a modificar el archivo CAD para permitir el montaje correcto y el espaciado al interior para tu PCB.

- PCB Length: Ingresa el largo de tu PCB de borde a bode. Esto va a modificar el archivo CAD para permitir el montaje correcto y el espaciado al interior para tu PCB.

- PCB Height: Esto determina la altura de las clavijas que se sujetan al PCB. Si tu PCB está en una superficie plana, mide la distancia entre la superficie y la parte superior de la board.
- PCB Clearance: Este controla el espacio extra encima del PCB para que este encaje dentro del antebrazo. Mide la distancia desde  la parte superior del componente más alto de la board.

Puedes jugar con estas configuraciones observando la parte de 'testfordevelopment' (y puedes seleccionar "shownonprintedinternals" =yes para ver el espacio reservado para el PCB en color cían) para ver como el _arm1_ y la geometría del _MotorBox es modificada.

### Colocación de las partes internas
Estas configuraciones te permiten mover los componentes internos de la prótesis permitiendo un mejor ajuste.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-InternalsMenu.JPG" width=300 align="middle">

- InternalMotorPosX/Y/Z: Estos mueven alrededor la ubicación del motor y el board del circuito al interior del brazo
- ShowNonPrintedInternals: Este muestra los modelos cad para el motor, carretes y muestra el PCB en cían. De esta forma puedes ver como los componentes internos de ajustan y si hay alguna colisión.
- PCBX/Y: Realiza la misma función de InternalMotorPosX/Y/Z pero con el PCB.

# Uso eficiente del menú 'Placement of Internals'

Tu objetivo es de mover las barras de desplazamiento tratando de optimizar lo siguiente:
- La menor cantidad de sobreflujo hacia el interior de la part _arm1_ creando cajas feas en el exterior del brazo
- Tener un espacio suficiente para que quepa el carrete en el motor. Puedes mostrar 'ShowNonPrintedInternals' y será obvio si este objeto está chocando con el brazo ya que será cortado.
- Tener un carrete relativamente central de manera que el tendón no sea manipulado innecesariamente. 