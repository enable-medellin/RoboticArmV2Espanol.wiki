# Introducción 

Esta página cubre el proceso de escaneo del miembro residual de los beneficiarios y la toma de medidas para acomodar la prótesis.

> Algunas partes de la documentación acá presentada fueron copiadas del pdf: "Printing and Assembly of Kwawu Arm 2.0 Socket Version" el cual fue escrito por Jacquin Buchanan, los archivos originales pueden encontrarse [aqui](http://ocltoolkit.h2020ibus.eu/product/kwawu-socket-design-external-affiliate-product).

# Valoración de la viabilidad del EMG

Para la primera vez deberías asegurar tener en una protoboard un Arduino (puede ser cualquier Arduino, nosotros usamos un Uno y en la imagen mostramos un Beetle) y los EMG. Puedes usar este circuito para probar que los sensores EMG funcionan con el beneficiario específicamente. Primero sigue las instrucciones del cápitulo de [carga del código]() y luego el cápitulo de [Carga de codigo]

Asegúrate de hacer esto antes de construir el brazo puesto que hay un cambio en las señales electromiográficas del beneficiario, de lo contrario no va a ser lo suficientemente fuerte para trabajar de forma fiable. 

 <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-PatientInfo-BreadBoardEMGViability.png" height="500"> 

# Mediciones del beneficiario

Hay varias medidas que se necesitan del beneficiario, las mediciones de circunferencia son preferible de realizar en el miembro residual, la longitud del antebrazo y el ancho de la mano se hacen en el brazo intacto, en caso de ser posible. Si el beneficiario no tiene un brazo intacto, encuentra a alguien con una constitución similar y basa las medidas en él. Todas las medidas se realizan en milímetros. 

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-PatientInformation-ArmMeasurements.jpg" height="500"> 

**Circunferencia de bicep**: medida alrededor de la parte superior del brazo en su punto más grueso. Debe ser medido en el brazo residual que está siendo acomodado con la prótesis.

**Circunferencia de antebrazo**: medida alrededor del antebrazo en su punto más grueso. Debe ser medido en el brazo residual que está siendo acomodado con la prótesis.

**Longitud de antebrazo**: Medido desde el pliegue del codo hasta el pliegue de la muñeca. Si es necesario se puede incrementar o reducir la longitud del brazo en un 5-10% y no se notará. Procura tener el brazo alrededor de 230mm puesto que esto da espacio para todos los electronicos además de reducir el momento aplicado (Fuerza x Distancia) al miembro residual del beneficiario.

## Escaneo 3D de la extremidad residual

> Este escaneo en 3D puede ser apropiado para crear un socket prostético, pero no será explicado en esta guía Estamos creando una inserción que ejecuta una función similar a las correas de velcro implementadas para muchos brazos mecánicos de e-NABLE. Por favor lee el [disclaimer](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/wiki/v1-Form-Fitting-Insert#disclaimer).

Para este proceso usamos el programa [Structure Scanner](https://structure.io/), pero cualquier escáner 3D con suficientemente alta calidad se puede usar. Incluso hay formas de hacer funcionar un kinect de xbox como un scanner 3D (aunque puede ser complicado y producir resultados pobres).

### Hardware requerido y herramientas:
Hardware:
- Escáner de estructuras
- Iphone/Ipad (con el respectivo montaje de escáner)
- Marcador permanente
- Cinta métrica 

### Software Requerido
* Skanect Scanner app
* Skanect Calibrator app (Para la calibración incial del Structure Scanner a la cámara de tu dispositivo. Puedes seguir las instrucciones dentro de la app).
* Skanect Computer Software Package

Todo el software y hardware de Skanect scanning puede ser comprado y descargado (con un costo) [aqui](https://skanect.occipital.com/).

### Condiciones
* Una habitación espaciosa y bien iluminada (con luz natural), con una silla posicionada en el centro. - esto no puede ser en exteriores debido a la sobreexposición.
* No debe haber movimiento en el fondo.
* Es mucho más fácil con dos personas realizando el escaneo en el beneficiario, sin embargo no es crucial.

### Método

1. Abre la app de calibración (encerrada en circulo en la foto a continuación) y sigue las instrucciones.
![ipad1](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/1ipad.jpg)
1. Toma una medida desde el pliegue del codo del beneficiario hasta el punto final del muñón.
1. Traza una línea clara con el marcador permanente en el pliegue del codo (este será el punto clave para tomar la medida en meshmixer para revisar si la escala es la correcta):
1. Sienta al paciente en una silla.
1. Coloca la extremidad residual del beneficiario donde:
    1. El beneficiario pueda sostenerla con comodidad por un periodo de tiempo extendido sin que se agote o la mueva.
    1. Las superficies objetivo de la extremidad para el socket pueden ser rotadas con facilidad, sin que el técnico se retuerza en posiciones difíciles (ej: arrastrándose debajo de la extremidad residual).
De nuestra experiencia haciendo el procedimiento, la posición óptima para esto es manteniendo una posición directamente hacia arriba, ya que el peso del brazo es soportado a través del hombre. Si es necesario, la extremidad puede ser sostenida por el segundo técnico en un agarre alrededor de la zona más cercana  al hombro.
1. Abre Skanect Scan app en el iPad (encerrada en circulo en la foto arriba).
1. Abre Skanect en un computador.
1. Asegúrate que la configuración en la ventana 'prepare' están como se muestran a continuación y elige una ruta de archivos apropiada para guardar el escaneo:
![comp1](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/1comp.jpg)
1. Ve a la ventana "record window" en el computador y establece para 3 segundos el retraso (delay, en la esquina superior izquierda).
1. En el iPad, selecciona 'UPLINK' en el lado derecho. El computador y el iPad deberían ahora mostrar la misma pantalla.
1. Dirige la cámara del iPad a la extremidad residual en una distancia donde aparezca Verde en ambas pantallas (Mostrado a continuación, primero en el iPad y luego en la pantalla del computador):
![ipad2](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/2ipad.jpg)
![comp2](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/2comp.jpg)
1. Presiona Rec. en el iPad. Ambas pantallas cambiaran a esto:
![ipad3](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/3ipad.jpg)
![ipad4](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/3comp.jpg)
1. Muevete alrededor del beneficiario, capturando cada ángulo deseado del muñón de esta forma:
    1. Moviendo en un círculo completo alrededor del beneficiario un paso a la vez, en movimiento robóticos, de manera que sea fácil devolverse a la posición anterior en caso de que el software te lo instruya.
    1. Pausando por tres segundos después de cada movimiento (cuenta hasta tres), esto corresponde a los tres segundos de retraso establecidos anteriormente.
    1. Asegurándote que la mayor cantidad del muñón sea capturado en Verde todo el tiempo. 
    1. Si el software empieza a atascarse, no cargues la siguiente posición o el FPS (cuadros por segundo) van a decaer dramáticamente (exhibido por un 'slow' que aparece al lado de la rata de cuadros por segundo actual ubicado en la parte baja media de la pantalla del computador - ver fotografía), espera pacientemente en la misma posición mientras el software se configura nuevamente.
    1. Manteniendo la misma distancia a la extremidad residual en todo momento si es posible.
    1. Evitando movimientos en el fondo.
    1. Evitando cualquier movimiento del muñón del beneficiario (LO MÁS IMPORTANTE).
1. Cuando hayas capturado cada ángulo de la extremidad residual, presiona STOP en el iPad.
1. Espera a que el computador procese el escaneo en 3D (esto puede tomar un par de minutos).
1. Revisa si hay agujeros (que ocurren debido a un escaneo incompleto).
1. Si hay agujero grandes o deformaciones en la parte de la extremidad residual que es requerida para el socket, elimina el escaneo y toma otra medición siguiendo el mismo procedimiento.
Sin embargo, si es perfecta (agujeron muy pequeños que no editan la forma de la superficies de la extremidad residual, esto está bien y se puede rellenar más adelante) continúa con los siguientes pasos.
1. Ve a la ventana de proceso y debajo de la pestaña 'colorize' ingresa los parámetros mostrado en la foto a continuación y lueo oprime Run.
![comp4](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/4comp.jpg)
1. Ve a compartir pantalla 'Share window' debajo de la pestaña 'export model' y ingresa los demás parámetros como se muestra en la foto a continuación, (el número de caras debe de estar al máximo) y luego unde en exportar.
![comp6](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/6comp.jpg)
1. Tu escaneo deberá verse similiar a esto una vez lo abras en Meshmixer para crear la [inserción]().
![finalscanrobarm](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/2019-05-30.jpg) (Recuerda revisar la escala).

Por: Oliver Vogel Reed