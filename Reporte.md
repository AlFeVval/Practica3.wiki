# Descripción
El estudiante implementara un sistema basado en microcontrolador y desarrollado con el compilador XC8. El sistema permitirá instrumentar un sensor de proximidad midiendo el ancho de pulso de su señal de salida y mostrando el resultado en un arreglo de display de 7 segmentos
 
# Objetivo
Hacer uso de puertos, interrupciones y timers para el desarrollo de aplicaciones de mayor complejidad donde los tiempos de respuesta son cruciales.
Material
Protoboard
PIC18F4550
Sensor de proximidad ultras´onico HC-SR04 LCD 16x4
 
# Desarrollo

Para realizar este punto me apoyé en un ejercicio anterior para el desbordamiento en segundos para un contador inverso para de un display de 7 segmentos, que se apoya en la idea de desbordamiento del Timer 0. Pero antes de llegar al desbordamiento hay que comprender como funciona el sensor de ultrasonido. 
El sensor se basa en la siguiente idea:

![image](https://user-images.githubusercontent.com/88679162/135553491-af00ae17-3a87-4d88-9464-67ad68457afe.png)

Lo que hace posible que el sensor pueda realizar una medición es la activación de un pulso por trigger, que con un delay de 10ms, hace lo que su nombre dice, dando un disparo de un sonido de ultrasonico. Entonces, una vez da el disparo, este rebota y el tiempo que está "viajando" antes de que regrese es la distancia que el display mostrará.

Entonces, en un ámbito técnico, primero obtendremos el factor que nos dará los cm/us. Para ello tomaremos el dato de la velocidad del sonido, y lo pasamos a cm/us como se muestran a continuación.

![image](https://user-images.githubusercontent.com/88679162/135555052-508e17ab-d777-43d4-98c4-1e7b4aa95301.png)

Así que finalmente obtenemos el factor de 1/58 para cada microsegundo para obtener un cm, pero como la práctica nos indica que debe ser de 0.5 cm por lo que dicho factor hay que dividirlo entre dos por lo que el verdadero factor debe ser de 1/29.

Posteriormente, establecimos una distancia mínima, para ello lo definí a 3 cm. Con esto en mente podemos decir que el tiempo que necesitamos para obtener esos 3cm sería de 3cm(factor que obtuvimos antes de 1/29) eso nos ayuda con respecto al isr o tiempo de interrupción, que es cuando el Timer 0 se desborda, y con eso en mente definimos lo siguiente:

![image](https://user-images.githubusercontent.com/88679162/135556166-4d07803f-f3e8-4756-b638-b031d81fb1ab.png)

Definimos un preescaler de 64, y como tenemos un cristal externo de 4MHz nos da que por cada instrucción se realiza cada microsegundo, y con el tiempo que nos habían dado previamente obtenemos el valor que debemos precargar para realizar la medición. En este caso cargamos al Timer 0 con el valor de 1. Como previamente establecimos nuestra referencia, que ya tiene agregado el factor y este tiempo de desbordamiento es lo que nos dará la medición para cada 0.5 cm.

Como dije antes, la distancia está definida por:

distancia = Velocidad del sonido* Factor * Tiempo;
Pero al incluir la velocidad del sonido y el factor al tiempo de desbordamiento, nos arrojará la medición directa para el tiempo del timer.


Finalmente para la visualización, hice uso de la librería XLCD.h  y XLCD.c proporcionada por el Dr. David Antonio. 

![image](https://user-images.githubusercontent.com/88679162/135556880-967c19ae-72d0-4ae7-acea-f7fb65d89418.png)

Como se muestra antes, activamos TRIGGER y le damos su respectivo retardo. Entonces llama a la interrupción al pin de entrada B0 que tiene habilitada la interrupción, que analizaremos posteriormente. Pero una vez obtenido el tiempo del disparo del TRIGGER y que ECHO lo haya recibido, este espera al lcd, se posiciona en la segunda linea del lcd y con ayuda de un buffer, un formato de dos decimales para la impresión y el dato de la distancia obtenida por la interrupción de echo; llama otra pausa y finalmente imprime el mensaje. Finalmente, da un pequeño retardo para que el ciclo vuelva a iniciar.

Mientras todo lo anterior sucedía, analicemos el núcleo de la medición, las interrupción de ECHO en B0 que es lo que hace la medición.

![image](https://user-images.githubusercontent.com/88679162/135557401-6f32acf6-4b50-4c20-a154-807c0ca9d792.png)

Ok, aquí analizamos dos estados. Si trigger ha sido activado entonces echo espera, e inicia el conteo del timer entonces y limpia la bandera de interrupción. Una vez limpiada, pasará al segundo estado dónde ha recibido la señal, por lo que inmediatamente detenemos el timer, leemos el valor que tiene y lo cargamos al tiempo, y como este ya tiene el factor y la velocidad, entoces el tiempo es directamente proporcional al desbordamiento del timer, por último activamos la bandera de interrupción por lo que se repite el bucle.
 
# Preguntas y resultados
1.	¿Cómo implementaste la detección del pulso generado por el sensor y como lo mediste? Como lo mencioné antes, fue gracias al desborde de timer y a la interrupción gracias a la respuesta del sensor.

2.	Menciona algún otro problema presentado y la forma de solucionarlo. El principal problema era el enfoque con respecto al tiempo, como no sabes que tiempo estará midiendo, tienes que tomar el valor y con un poco de lectura y entendimiento del timer se pudo solucionar. Por último, fue la implementación, lastimosamente el sensor venía defectuoso por lo que no tenía forma de saberlo previamente, fue el imprevisto de último momento pero fuera de eso, un poco de investigación y aplicación de conocimiento adquiridos en la materia de microcontroladores.

Video de implementación: https://youtu.be/n4AhrmDZAEU

Video de simulación: https://youtu.be/SSyw8Qo_ol8
