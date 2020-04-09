<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Upper%20Arm%20Assembly%20Rendering.jpg" width="700" align="middle">

## Disclaimer

Las instrucciones presentadas a continuación son de una inserción ajustada a la forma, **no un socket protésico**. Un socket postesico esta diseñado para aplicar selectivamente presión a la articulación de codo de un paciente para dar apoyo firme. Nuestro diseño en cambio integra el brazo biónico a la extremidad residual usando un ajuste personalizado con correas, amarrando la parte inferior de la región de húmero y tríceps. Realimentación del usuario en confort y áreas de sensibilidad es utilizado para pulir el producto final. Mientras esta aproximación ha probado ser funcional hasta el momento, no es considerado un socket protesico.

Si deseas crear un socket apropiado que interaccione correctamente con la anatomía de la extremidad residual, desafortunadamente no hay guías que sintamos puedan ser recomendadas que sean lo suficientemente comprensiva. Sin embargo, si decides tomar esta tarea, el flujo de trabajo detallado a continuación puede facilmente ser aplicado para producir una interfaz biónica-extremidad funcional. Recomendamos consultar profesionales con conocimiento especializado en diseño de prótesis. 

Si tienes alguna guía o recursos sugeridos que sean apropiados para esta aplicación o tienes experiencia con prótesis y quires ayudar, por favor contactate con nosotros en enablemedellin@gmail.com.

# Introducción

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/exploded%20view%204.jpg" width="700" align="middle"> 

El diseño que hemos ideado acá es una interfaz biónica al la extremidad residual que se integra directamente a la parte superior del antebrazo y satisface nuestro objetivo de modularidad completa de todos los componentes internos. El flujo de trabajo ilustrado a continuación va a través del proceso de preparar el escáneo del beneficiario, la creación de "castings" del brazo modelo, y la integración de diseño de socket del Kwawu Arm 2.0. Como se mencionó previamente, para aquellos interesados en utilizar otros diseños de brazos o socket clásicos, este flujo de trabajo es traducible (notas para estas modificaciones también son incluidas a continuación).

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/exploded%20view%202.jpg" width="700" align="middle"> 

# Prerrequisitos

Este tutorial está orientado a individuos con alguna experiencia con herramientas comunes de modelado CAD tal como Autodesk, Inventor o Solidworks. Con experiencia en manipulación de enmallados es alrtamente recomendado para reducir el diseño y abordar problemas de impresión en el camino.

Previo al comienzo el proceso de diseño para un beneficiario en necesidad de una interfaz, recomendamos tomar el curso: "Autodesk Product Design Course in Prosthetic Design", lo puedes encontrar [aqui](https://academy.autodesk.com/course/119049/product-design-prosthetic-design). Mientras el curso se enfoca en prótesis de pierna, el contenido es adaptable a nuestros procesos y proporciona una fuerte fundamentación en el uso de los entornos de modelado de Fusion 360.

El proceso completo aquí descrito tomo 20 horas (de principio a fin) en completar para nuestro beneficiario, incluyendo la completación del curso, aprendizaje de los procedimientos de modificación de enmallados e integración de socket. Sin embargo, ahora estamos en capacidad de replicar el flujo de trabajo en 2 horas consistentes.

## Software Requerido

* Meshmixer - para modificaciones y simplificaciones ágiles de los escaneos 3D
* Meshlab (opcional) - para reparación detallada y análisis de mallas
* Fusion 360 - para casting de socket e integración con la parte superior del brazo
* Software de slicing de libre elección - para impresión 3D en la calidad deseada

## Herramientas recomendadas

* Estación de trabajo - asegurar los minimos requerimientos del sistema para modelado 3D y tareas de renderizado.
* Tablet de dibujo (opcional) - útil para crear bocetos

# Refinamiento del escáneo 3D - Meshmixer/Meshlab

Los escáneos 3D son una herramiento versátil para capturar modelos digitales de las extremidades residuales de los beneficiarios. Sin embargo, en algunas ocasiones los escáneos requieren algunos procesados y reparaciones previos al proceso de diseño de socket. Meshmixer es nuestro software de elección para estas tareas. Un análisis más comprensivo de mallas puede ser realizado en Meshlab cuando la calidad del escáneo es extremadamente pobre.

1.	Adquiere el escaneo del beneficiario en un formato de archivo OBJ. Importalo a **Meshmixer* y usa el cubo de vista para inspeccionar la malla.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/arm%20scan.jpg" height="300">
_escena completa del escaneo sin retoque_

2.	El escaneo usualmente captura detalles ajenos tales como otras personas y objetos. Usa la herramienta **Lasso** bajo la pestaña **Select** para gradualmente remover los componentes hasta que solamente la extremidad del beneficiario quede.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/removed%20excess%20details.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/removing%20extra%20details%20from%20scan.png" height="200">

_asilamiento de la porción del brazo residual_

3.	En este punto, algunas mallas de sobra van a permanece. Para removerlas, usa la herramientoa **Separate Shells* bajo la pestaña de **Editar** para ver las mallas de sobra. Selecciona las que no son deseadas desde el buscados de objetos y elimínalas del modelo.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/removing%20scrap%20meshes.png" height="300">

4.	Finalmente, auto-repara el modelo de la extremidad usando la herramienta **Inspector** bajo la pestaña **Analysis**. Esto va a eliminar todos los errores críticos de enmallado que pueden llevar a dificultades de diseño e impresión.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/fully%20editted%20scan.png" height="300">

_ enmallado refinado listo para usar_

5.	Con el modelo refinado, usa la función **File - Export** para exportar el modelo como un archivo OBJ.


# Creación del cuerpo del socket - Autodesk Fusion 360

Con un modelo limpio de la extremidad residual del beneficiario, podemos proceder a crear el cuerpo del socket. Fusion 360 permite crear eficientemente un casting de la extermidad del beneficiario y modificar las regiones del cuerpo del socket basado en las consideraciones de soporte y confort. Nos gustaría nuevamente reiterar que el diseño no está considerado como un socket protésico, pero el mismo flujo de trabajo puede usarse para producir sockets proporcionados por un especialista.

1.	Abre **Fusion 360** y en el panel de la izquierda, crea un nuevo proyecto **New Project** para trabajar en el diseño del socket. Dentro del proyecto, puedes subir el escaneo modificado OBJ como también otros modelos que quisieras usar luego en el proceso de diseño.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/upload%20scan%20to%20fusion.png" height="500">

2.	Abre el archivo para comenzar a trabajar en el socket. Usa las herramientas **View Cube** y **Orbit** para inspeccionar el escaneo modificado y el espacio de trabajo.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/scaned%20object%20in%20fusion%20environment.png" height="500">

3.	Cambia del entorno **Model** al entorno **Sculpt**. Crea un plano normal a la punta del miembro residual. Luego crea un cilindro que encaje sobre el muñón como una manga. Incrementa las caras de altura y diámetro a 8 y 10 respectivamente. Una vez el cilindro esté posicionado entorno a la porción del miembro donde el socket va a ser preparado, presiona Ok y finalizar forma. Usando la herramienta **Modify**, extiende los bordes del cilindro y cierra el borde del muñón con la función **Fill Hole*. Luego usa la función **Pull** bajo la pestaña **Modify** y arrastra el cilindro a la extremidad residual. Asegurate de seleccionar todos los vértices.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/created%20plane%20for%20cylinder.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/create%20cylinder.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/edit%20cylinder.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/sealing%20cylinder%201.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/sealing%20cylinder%202.png" width="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/sealing%20sylinder%203.png" width="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/pull%20function%201.png" width="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/pull%20function%202.png" width="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/pull%20complete.png" width="200">

4.	Ahora, el cuerpo estriado parece más a un socket. Sin embargo, hay regionaes donde el seccionado está en el interior de la extremidad residual. Necesitas usar la herramienta **Modify** en el entorno **Sculpt** para levantar las caras fuera del miembro. El objetivo es modificar el seccionado hasta que ninguna parte de la extremidad (en rosa) sea visible. También queremos que este seccionado esté lo más cerco posible a la extremidad, pero sin tocarla.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/modify%201.png" width="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/modify%202.png" width="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/modify%20final.png" width="200">

5.	Ahora tenemos un cuerpo estriado que es efectivamente un perfil exterior. También sirve como un perfil interno para el cuerpo del socket. Nombra este cuerpo seccionado como "Limb Topography". Copia el seccionado y nombra la copia "Socket Body". Usa la función **Scale**  bajo la pestaña **Modify** en el entorno **Model** para escalarlo por un 5%. Luego regresa al entorno **Sculpt** y usa la función **Thicken** bajo la pestaña **Modify** para engrosar el seccionado 2.5 mm hacia afuera. El seccionado del cuerpo de socket está completo.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/scale%20up%20skin.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/thicken%20spline.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/thickened%20spline.png" height="200">

6.	Ahora convierte el modelo **T-Spline** del socket a **Fusion Body**, usa la función **Convert** bajo la pestaña **Modify** y especifica **T-spline to BRep** como el tipo de conversión. Ahora el modelos está listo para ser integrado en los componentes de la parte superior del brazo.

NOTA: Para aqullos interesados en el diseño apropiado de la interfaz del socket protéstico, pueden completar los pasos 1-4  y luego usar las funciones de **Modify para crear modificaciones en donde la presión o descompresión que debe ser aplicada. Una vez estés satisfecho, puedes escalar y engrosar el modelo de manera que el socket impreso se ajuste con comodidad en el beneficiario. Para nuestros propósitos, imprimir en TPU escalando el modelo por un 5% funciona perfectamente. El factor de escala está sujeto a cambios basado en el material, tipo de extrusor, cama de impresión que la impresora posea.

# Integración del socket de antebrazo - Autodesk Fusion 360
Esta sección será una esquema sobre cómo modificar archivos generados desde OpenSCAD para integrar el socket del beneficiario directamente al brazo biónico. Para hacer esto necesitas los archivos para el brazo escalado "Arm2" y su perfil interior. Instrucciones para generar estos archivos pueden ser encontrados en un capitulo previo de esta wiki.

1. Abre los archivos Arm2, Arm2 Interior y Socket Body en un nuevo proyecto de Fusion. Coloca el socket dentro de Arm Interior para óptimo soporte y seguridad para el paciente. Luego usa la función **Combine-Join* bajo la pestaña **Modify** para integrar el perfil interno con el socket.
2. Ahora, vas a necesitar realizar modificaciones al cuerpo del socket integrado y el achivo Arm2 para crear apreturas para el sensor y un mecanismo para apretar las dos partes en conjunto. El posicionamiento del EMG en el antebrazo del beneficiario dependerá de cada caso, por lo que el diseño de la pieza Arm2 debe ser alterada de forma personalizada para cada beneficiario. Para nuestros propósitos, hemos diseñado el archivo Upper Arm region para atornillar y apretar con tornillos colocados al interior del cuerpo del socket.