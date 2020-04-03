# Introducción 

Este capítulo asume que ya has seguido las instrucciones para la [preparación de archivos]() y que estás siguiendo las instrucciones de la preparación del socket. Debes tener una colección correctamente dimensionada de los archivos STL. Este capítulo cubre la configuración recomendada para la impresión 3D y los materiales para todos los componentes impresos en 3D. Esta no es una guía para imprimir en 3D.

> La mayoría de esta documentación fue copiada del pdf "Printing and Assembly of Kwawu Arm 2.0 Socket Version" que fue escrito por Jacquin Buchanan, los archivos originales pueden encontrarse [aqui](http://ocltoolkit.h2020ibus.eu/product/kwawu-socket-design-external-affiliate-product).

# Configuración de impresión y sugerencias
La mayoría de las partes pueden ser impresas en cualquier material de impresión sólida como lo es PLA, ABS o PETG; PETG es recomendado puesto que es el más fuerte y sigue siendo relativamente  fácil de imprimir. Las articulaciones deben ser impresas en un material flexible como TPE o TPU. Algunas de las partes requieren termoformado como lo es el brazalete (cuff), estas pueden ser impresas en PLA, aunque se sigue recomendando mejo PETG. Experimenta con diferentes materias como más lo prefieras. Recomiendo la palma y las partes de los dedos en PETG, este no se deforma en agua caliente como el PLA, es más fuerte que el PLA y viene en versiones seguras para manejar comida. Esto hace que la mano sea más segura de usar para comer y es capaz de ser lavado en agua caliente. Puedes termoformar PETG con una pistola de calor como también es mejor con las demás partes.

## Nota en el material flexible:
Es preferido usar un material flexible con un rango de dureza alrededor de 85A (Shore A Hardness). La mayoría de TPU tiene un valor de más o menos 94A. Han realizado este nuevo filamento más rígido ya que es más fácil de imprimir. El tipo más suave usado antes se llamaba TPE (ThermoPlastic Elastomer) y el estilo reciente fue denominado TPU (Thermoplastic PolyUrethane). Pero en realidad ambos poseen las mismas familias químicas pero combinadas con diferentes durezas. Generalmente usamos marcas como NinjaFlex y FilaFle. La marca NinjaFlex es el material original de la compañía llamada NinjaTek. Ellos han realizado desde entonces una cantidad considerable de filamentos flexibles con diferentes propiedades, así que asegúrate de adquirir una con una dureza Shore A Hardness de 85A. Igualmente FilaFlex es una compañía cuyo producto original era de dureza 82A. Ellos han sacado desde ese entonces un FilaFlex meddio cuya dureza es de 95A.

Así que recuerda de obtener el filamento más suave. Es un poco más complicado de imprimir, pero produce articulaciones más flexibles.

## Partes rígidas de la mano
Consta de parte superior e inferior de la mano (Palm top, Palm bottom), todas las piezas de los dedos, la caja del motor, el molde del socker y las placas espaciadoras.
- 3 o 4 capas, eso incluye las capas superior e inferior y perímetros externos.
- 35% honeycomb infill
- Puede ser un material diferente a PETF, como ABS o PLA. Prefiero usar PETF porque es más fuerte por lo que se puede hacer más delgado y liviano que el PLA. Además una mano de PETG puede ser desarmada y lava más fácil que otros materiales.
- Imprimir las piezas de los dedos se pueden beneficiar de plataformas de scaffold. Generalmente es mejor usar un programa de partición que te permite manualmente colocar los soportes para estas partes. Si estás teniendo problemas con los dedos quedando sueltos en el plato base, trata de inclinarlos a un ángulo de 45 grados y agregando más soportes. Esto puede añadirle más tiempo para pulir las partes, pero son más confiables para usar en algunas impresoras.

## Brazalete termoformado
- 3 o 4 capas, eso incluye las capas superior e inferior y perímetros externos.
- 35% honeycomb infill
- Estas se recomiendan en PETG. Si no tienes una pistola de calor para termoformar puedes usar PLA.
- El brazalete (cuff) requiere plataformas para imprimir. La mayoría de programas de partición automáticamente generan un soporte que funcione.

## Partes estructurales
Tornillos, Whippletrees y servo horns.
- 4 o 5 capas externas, eso incluye las capas superior e inferior y perímetros externos.
- Aproximadamente 100% de infill para proporcionar fuerza
- Estos son recomendados en PETG o ABS para mayor fuerza.
- El tornillo de la muñeca debe considerarse el hoyo que tiene en el medio.
- No tienes que imprimir otros tornillos. Todos los tornillos y anudadores son impresos con medidas métricas estandar ISO. Recomiendo imprimir únicamente los tornillos.

## Partes flexibles
Comprende todas las articulaciones, el soporte de lápiz, el buje de compresión de la muñeca, revestimiento del socket.
- 4 o 5 capas externas, eso incluye las capas superior e inferior y perímetros externos.
- Usa suficientes capas externas para tener aproximadamente un relleno del 100% para fuerza y comportamiento de resorte apropiado.
- Debe ser un material flexible como TPE o TPU. Marcas para TPE son NinjaFlex y FilaFlex. Vas a querer usar un material con una dureza de 85A.
- Estas partes son pequeñas y deben ser fácil de imprimir que la mayoría de las partes. Pero imprimir con TPE o TPU no es fácil, la mejor recomendación es de imprimir muy despacio, alrededor de 900mm/min y en una temperatura de 230°C aproximadamente. 
- Estas partes vas a querer que encajen en las ranuras de los dedor. Puesto que las impresoras se comportan diferente con estos materiales que con los plásticos rigidos, puede que tengas que imprimirlas más pequeñas o grandes.
**Algunas veces pequeñas al 90% o más grandes al 110%
> Nota: Cuando se dimensionen las articulaciones asegurate que la escala solo sea los ejes Z y Y para que sean más anchas pero no más largas.

## Socket
- Imprimir con 3 -4 capas de perimetro
- Usa 30% de infill
- Debes usar filamento flexible, este filamento no tiene que ser igual de suave que el material impreso para las articulaciones, nosotros usamos un filamento con una dureza de 95A aproximadamente, pero esto va a cambiar dependiendo de las necesidades del beneficiario.

# Orientación de impresión recomendada

Todas las partes deben ser generadas por OpenSCAD  en la orientación preferida para imprimir.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Printing-Orientation1.jpg" width="500"> 

Dos orientaciones para imprimir las partes de los dedos, una usa más soportes si la parte está siendo inestable en la cama base, o usar un Brim más largo adherido a los soportes.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Printing-Orientation2.jpg" width="500"> 

Hay tres orientaciones para imprimir la parte superior de la palma (Palm top). El ángulo de 45 grados es sugerido por Krzysztof Grandys y es la orientación preferida de Jacquin Buchanan (creador del Kwawu Am ) para una mejor estética y fuerza.

A menudo para diferentes impresoras es mejor otras orientaciones, así que sientete cómodo experimentando. 