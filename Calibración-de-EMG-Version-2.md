# **Introducción**

Para esta versión, hemos mejorado la calibración de los sensores EMG usando una arquitectura MCV, puesto que es más simple hacer una calibración de esta forma. Para la nueva calibración hemos usado otro software libre, QT Creator. Tiene un avanzado editor de código C++, una GUI con diseñor de forma, herramientas de administración y proyectos y muchas otras herramientas que pueden ser de ayudar para programadores. Mira más sobre esto en su [wiki](https://wiki.qt.io/Qt_Creator).

Además, QT introduce una nueva relación entre la información que necesitas y la forma en que quieres procesarla, dando una buena flexibilidad a los desarrolladores para nuevos proyectos Por favor lee la siguiente [información](https://doc.qt.io/archives/qt-4.8/model-view-programming.html).

Esta página te muestra cómo instalar QT Creator en tu computador y cómo puedes hacer por ti mismo una calibración del sensor EMG para la segunda versión del brazo robótico. Haremos una calibración similar a aquella de la primera versión leyendo los umbrales del bicep y el antebrazo, en caso de necesitar ambos músculos de un beneficiario. Recuerda, para hacer esto necesitarás el código de arduino para el brazo robótico, lo puedes encontrar [aqui](https://github.com/enable-medellin/robotic-arm/blob/master/full_release_v1/full_release_v1.ino) and the circuitry [here](https://github.com/enable-medellin/RoboticArmV2/wiki/Order-the-PCB-Design-V2) y el circuito impreso [aqui](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Solicitud-del-dise%C3%B1o-en-PCB), ya funcionando para este brazo. Así que prosigamos con la información a continuación.

# 1. **Instalación de QT Creator**

Para hacerlo dirígete a este [enlace](https://www.qt.io/offline-installers) y descarga el software, luego sigue las instrucciones de este [tutorial](https://www.youtube.com/watch?v=XpRAaw-vZNU). Hemos encontrado que es un buen tutorial para instalar el software ilustrando la forma cómo puedes hacerlo, por favor asegúrate de tener suficiente espacio de disco para este software.

# 2. ** Descarga del proyecto y preparación para la calibración**

Dirígete a esta [página](https://github.com/enable-medellin/robotic-arm/blob/master/Development%20files/TryRealPlot.rar) y descarga el archivo _.rar_ , luego abrelo para genera una carpeta llamada "TryRealPlot".

![EMG_Folder](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/EMG_V2_1.JPG)

Luego, abre QT Creator y ve a Archivo -> Abrir Archivo o Proyecto y selecciona el archivo con extensión _.pro_ como te mostramos a continuación:

![Open_Project](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/EMG_V2_2.JPG)

![Select_File](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/EMG_V2_3.JPG)

Debe de tener un archivo _qcustomplot.cpp_ en **Sources** y un archivo _qcustomplot.h_ en **Headers**. Te recomendamos mirar [QSerialPort()](https://wiki.qt.io/Qt_Serial_Port) y [QCustomPlot()](https://www.qcustomplot.com/index.php/download) en caso de que tengas dudas o problemas en este paso. Lugo puedes dar clic en **Build** como te mostramos a continuación:

![Building_Project](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/EMG_V2_4.JPG)

Una hecho esto, abre Arduino y establece la configuración del cógido para el debugging del EMG, ([Aqui](https://github.com/enable-medellin/robotic-arm/wiki/v1-Loading-Code) se muestra cómo), luego de esto carga el código al arduino.

Revisa el puerto que vas a usar en el arduino IDE, como te mostramos en esta figura:

![Arduino_Port](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/EMG_V2_5.JPG)

Seguido de esto, ve a QT Creator y establece el número de puerto en la linea 32 de _"tryrealplot.cpp"_ y además revisa los baudios que estén en 38400. Conecta el arduino a tu computador y coloca el sensor en el brazo del beneficiario.

![Changing_Code](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/EMG_V2_6.JPG)

Ahora puedes dar click directamente en la opción _"Run"_ y debería desplegarse una ventana como la que se muestra a continuación:

![Runing_Project](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/EMG_V2_7.JPG)

![Main_Window](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/EMG_V2_8.JPG)

Una vez hagas click en el boton _"Plot"_ , se mostrará una señal azul que corresponde al antebrazo y una señal naranja que corresponde al bícep en la primera ventanilla. Aquellas son las señales reales filtradas que el arduino obtiene directamente desde el bicep y el antebrazo, de manera que puedes solicitarle al beneficiario que realize contracciones para obtener los umbrales y visualizarlos directamente sobre la ventana. Cuando hagas click en _"Stop"_ , va a mostrar la señal completa en las dos ventanillas siguientes, la de la izquierda es para el antebrazo y la de la derecha para el bícep. Puedes ver los ejemplos en la siguiente figura:

![](https://github.com/enable-medellin/RoboticArmV2/blob/master/wiki_images/8cc153ac-f6a7-49a7-9ca2-444fdcd9c6af.jpg)

Eso es todo, si quieres hacer otra calibración debes cerrar esta ventana y volver a correr el proyecto en QT como lo hiciste en los pasos anteriores. 