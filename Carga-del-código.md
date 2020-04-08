# Introducción
Este capitulo cubre la configuración de todos los parámetros y programación del micro controlador Arduino para el brazo. Experiencia en código no es necesaria

# Visión de conjunto del código
A continuación encuentra una revisión de la lógica y flujo del código de Arduino para el El Medallo. Continúa leyendo para obtener los detalles de cada parámetro de control.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Programming-FlowChart.png">

# Preparación del código
El código del Arduino lo puedes encontrar [aqui](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/full_release_v1/full_release_v1.ino).

#Abriendo el IDE del Arduino

Te recomendamos cargar el código usando el IDE oficial de Arduino, este es el [enlace](https://www.arduino.cc/en/Main/Software) de descarga.

El código cuando es abierto en el IDE debe verse como mostramos a continuación:

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-ArduinoIDE.png">

## Configuración de parámetros
En la siguiente sección vas a encontrar:
- Una lista completa de los parámetros en el código que puedes o vayas a modificar
- Una explicación de su propósito
- Valores recomendados para ellos (o en el caso de que requieran ser cambiados, los valore iniciales recomendados como punto de partida para la calibración)

### Pins - Opcional
Si sigues nuestra lista de componentes recomendada y el diagrama del circuito, entonces esto no quiere ser cambiado.

En caso de que decidas cambiar la configuración de pines, entonces deberás cambiar el esquemático del circuito, para que corresponda a tu nueva configuración.

```
// Definición de pines
#define servoPin 9
#define servoPin2 11
#define lockSwitchPin 10
#define buttonPin A1
#define sensorPin A0          // EMG sensor 1, corresponde al servo 1 cerrando primero
#define sensorPin2 A2         // EMG sensor 2, corresponde al servo 2 cerrando primero
```

### Modo de Debug - Solo para calibración

Estos parámetros pueden ser cambiado a un valor en alto para habilitar el sistema de debug en el puerto serial. Cuando se configuran en 1 (alto), los mensajes de debug van a aparecer.

El modo de EMGDebuggin va a ser usado cuando se este haciendo la [calibración](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Calibraci%C3%B3n-de-EMG-Version-2) para cada beneficiario.

Ambos valores deben estar en 0 para que el brazo se encuentre funcional.

```
// Debugging options - 1 Para mostrar las señales en la interfaz del seerial (para verlas en Serial Monitor o en Serial Plotter)
boolean EMGDebugging = 0;
boolean lockSwitchDebugging = 0;
```

 Modo | Descripción
---|---
EMGDebugging | Habilita mostrar las 4 variables para cada sensor, estas 4 variables son:
. | emg_signal = El valor analógico filtrado por el sensor
. | state = El valor binario procesado del estado de la señal
. | background = El nivel de fondo del sensor
. | transient_signal = El componente transitorio de la señal (emg_signal - background).
lockSwitchDebugging | Habilita imprimir en pantalla el contador usado para el lock switch.

### Constantes del Servo
```
// Establecimiento de constantes
const int OPEN_POS = 0;
const int CLOSED_POS_GRIP1 = 180; // Angulo del motor en grados
const int CLOSED_POS_GRIP2 = 180;
const int OPEN_POS2 = 180;
const int CLOSED_POS2_GRIP1 = 0;
const int CLOSED_POS2_GRIP2 = 0;
const int DELAY_TIME_GRIP1 = 300;  // Retardo en minutos
const int DELAY_TIME_GRIP2 = 300;
const int SERVO_TIMEOUT_TIME = 1500; // Tiempo después de que los servomotores van a parar de tratar de girar y el brazo estará listo para otro agarre
const int lockSwitchDelayTime = 20; // Constantes de Lockswitch debouncing 
const int lockSwitchCounterLimit = 30; // Constantes de Lockswitch debouncing 
```
A continuación vas a encontrar una tabla detallando las constantes que vas a tener que cambiar para poder calibrar cada brazo. Para cada constante te damos un valor con el cual puedes empezar.

Es posible que quieras cambiar estos valores para calibrar:
- Qué tan lejos la mano va a cerrar y abrir para cada tipo de agarre
- El tiempo relativo en el cual cada dedo cierra

 Constante | Descripción| Valor
---|---|---
OPEN_POS | La posición abierta (grados) del Servomotor 1 | 0
CLOSED_POS_GRIP1 | La posición cerrada (grados) del Servomotor 1 en el agarre 1 (Grip 1). | 180
CLOSED_POS_GRIP2 | La posición cerrada (grados) del Servomotor 1 en el agarre 2 (Grip 2). | 180
OPEN_POS2 | La posición abierta (grados) del Servomotor 2 | 180
CLOSED_POS2_GRIP1 | La posición cerrada (grados) del Servomotor 2 en el agarre 1 (Grip 1). | 0
CLOSED_POS2_GRIP2 | La posición cerrada (grados) del Servomotor 2 en el agarre 2 (Grip 2). | 0
DELAY_TIME_GRIP1 | El tiempo de retraso (ms) entre el Servomotor 1 y el Servomotor 2 para el agarre 1 (Grip 1) | 300
DELAY_TIME_GRIP2 | El tiempo de retraso (ms) entre el Servomotor 1 y el Servomotor 2 para el agarre 2 (Grip 2) | 300
SERVO_TIMEOUT_TIME |Tiempo en (ms) en el que los motores se apagaran para ahorrar energía y evitar que estripen objetos | 1500

## Preparación de los parámetros

Estos parámetros se usan para:
- Activar y desactivar los motores
- Cambiar el tipo de sensor y sus posiciones
- Activar el interruptor de bloqueo (lock switch)
- Cambiar la variable de entrada entre los sensores EMG y un botón de debugging.

```
// Preparación de parámetros
boolean buttonFlag = 0; // 0 para usar sensores EMG; 1 para usar botón
boolean lockSwitchFlag = 1; // 0 para tener el interruptor de bloqueo alternando entre cuál señal de EMG el botón estimula; 1 uno para usar el interruptor como un lock switch
boolean motorFlag1 = 1; // 0 deshabilita el motor; 1 lo habilita
boolean motorFlag2 = 1; //0 deshabilita el motor; 1 lo habilita
boolean sensorType = 1;                   // 0 Para sensor Protesis Avanzada; 1 para OYMotion
boolean sensorType2 = 1;                   // 0 Para sensor Protesis Avanzada; 1 para OYMotionn
int sensorFlag = 2;                    // 0 deshabilita el sensor; 1 para el bícep; 2 para el antebrazo
int sensorFlag2 = 1;                   // 0 deshabilita el sensor; 1 para el bícep; 2 para el antebrazo
```

A continuación vas a encontrar una explicación de cada parámetro y valores recomendados para ellos.

Toma en cuenta que:
- La bandera en "off" o en "bajo" significa que tienen un valor de 0 asignado
- La bandera en "on" o en "alto" significa que tienen un valor de 1

 Parámetro | Descripción | Valor
---|---|---
buttonFlag | Cuando está en alto, las señales de EMG procesadas van a ser simuladas con la presión del botón de debug. En cada pulsación la mano va a alternar entre posición abierta y cerrada. Por defecto el agarre 1 se va a activar. Si `lockSwitchFlag` está en bajo y el interruptor está en on, entonces el agarre 2 se va a activar cada que hagas una pulsación| 0
lockSwitchFlag | Cuando está en alto, el interruptor de bloqueo estando en alto va a hacer que los dedos se bloqueen en la posición y no se muevan sin importar las pulsaciones del botón de debug o del sensor EMG. Cuando está en bajo y buttonFlag está en alto, el interruptor de bloqueo (lock switch) puede ser usado para cambiar entre cada tipo de agarre (mira la descripción anterior) | 1
motorFlag1 | Alto para habilitar el motor 1; bajo para deshabilitarlo. | 1
motorFlag2 | Alto para habilitar el motor 2; bajo para deshabilitarlo. | 1
sensorType | Tipo de sensor para el Sensor 1. 0 si estás usando el sensor de Protesis Avanzadas; 1 si estás usando el OYMotion sensor (recomendado). | 1
sensorType2 | Tipo de sensor para el Sensor 2 (como la descripción anterior). | 1
sensorFlag | Posición para el Sensor 1. 0 para deshabilitar; 1 si se coloca en el bícep del beneficiario; 2 si se coloca en el antebrazo del beneficiario. | 
sensorFlag2 | Posición para el Sensor 2 (como en la descripción anterior). | 

### Parámetros del EMG
Una explicación mucho más detallada de los parámetros del EMG y recomendaciones para establecer sus valores puede encontrarse [aqui](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Calibraci%C3%B3n-de-EMG-Version-2) 

Un breve resumen de los parámetros que se pueden cambiar están a continuación.


```
// Calibration parameters
float threshold_oy_forearm = .53;
float rise_time_oy_forearm = 2;
float fall_time_oy_forearm = 1000;
float threshold_pa_forearm = .5;
float rise_time_pa_forearm = 100;
float fall_time_pa_forearm = 1000;
float threshold_oy_bicep = .46;
float rise_time_oy_bicep = 2;
float fall_time_oy_bicep = 1000;
float threshold_pa_bicep = .5;
float rise_time_pa_bicep = 100;
float fall_time_pa_bicep = 1000;
```

 Parámetero | Descripción
---|---
threshold_X_Y | El nivel que la parte transitoria de la señal EMG debe se superar para activar el agarre según el sensor X en la posición Y
rise_time_X_Y | El tiempo en promedio que toma para que la parte transitoria de la señal EMG aumente de un 10% a 90% de su valor activo para el sensor tipo X en la posición Y
fall_time_X_Y | El tiempo en promedio que le toma a la parte transitoria de la señal en disminuir de un 90% a un 10% de su valor activo para el sensor X en la posición Y

## Cargando el código en el Arduino
Una vez tengas tu código preparado para cargar en el arduino:
1. Conecta el Arduio Beetle o Arduino Nano en tu computador usando un cable USB
2. Escoge: Herramientas->Tarjeta->Leonardo o Herramientas->Tarjeta->Nano para encontrar tu tarjeta en el menú de Arduino. Esto cambia la forma en que el programa compila para asegurarse que funcione correctamente dependiendo de cada tipo de arduino.
3. Escoge el puerto serial correcto para tu tarjeta. Elige: Herramientas -> Puerto Serial-> ComX, y escoge el puerto marcado con el arduino conectado. En Windows el arduino debe aparecer automáticamente en la lista, si no lo hace intenta volver a conectarlo.
4. Click en el boton de Subir. Este es el boton que apunta a la derecha en en la parte inferior del IDE de Arduino. Puedes usar también el atajo de teclado Ctrl+U para Windows.

Para probar el código puedes conectar todo a una protoboard o puedes hacerlo con el circuito finalizado.