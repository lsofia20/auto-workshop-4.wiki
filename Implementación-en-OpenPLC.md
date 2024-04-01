# Compilación en OpenPLC

Para simular la solución en **OpenPLC**, se comenzó implementando el diagrama Ladder del sistema, asignándole las variables correspondientes. Luego, para validar el funcionamiento de la solución, se utilizó un microcontrolador Arduino Uno. Para esto, en **OpenPLC** se asignó a cada variable el pin correspondiente del Arduino mediante la característica de ubicación de la variable. Esta característica define la dirección del PLC que hace referencia al pin del Arduino que se va a utilizar.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/dbe8a8fcd519d697ff9913247c6fbc1203227536/media/openplc/OPENPLC.png" alt="Implementación en OpenPLC" width="600"/>
</p>

En este caso, se ha establecido que los tres botones que representan los sensores B3, B2 y B1 serán configurados como pines de entrada digital, asignándoles respectivamente los pines 2, 3 y 4. Por otro lado, para los LEDs que representan las alertas H1, H2, H3, H4 y H5, se requerían 5 pines de salida digital. Sin embargo, la configuración predeterminada de los pines en OpenPLC solo contemplaba 4 pines de salida digital. Por esto, fue necesario modificar la configuración asignando un pin de entrada digital para que actúe como pin de salida digital. Como resultado de esta modificación, los pines de salida respectivos quedaron definidos como 7, 8, 12, 13 y 5.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/90b873758d8f6e2a17951d0a8b1fa710a9b28254/media/openplc/OpenPLC_arduino.png" alt="Imagen del cambio de pin para el Arduino Uno en OpenPLC" width="500"/>
</p>

De este modo, se conectó el Arduino a tres botones y cinco LEDs que representan las entradas y salidas del sistema. Luego, se transfirió el programa para verificar el funcionamiento de la solución.

# Funcionamiento en hardware real

Las siguientes imágenes ilustran el Arduino Uno después de haber cargado exitosamente la compilación del programa, permitiendo así la simulación del funcionamiento del PLC en hardware real.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/daf78cba36ad954d77c880316f50047f6988598f/media/arduino/arduino.jpg" alt="Imagen del Arduino Uno conectado a OpenPLC" width="500"/>
</p>

## LED H1

En la primera imagen, al presionar los botones que simulan los sensores B3 y B2, lo que indica la presencia de líquido en la zona respectiva, se enciende el LED verde H1.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/c58cefc2e3523273b4298727398d2619dd12e966/media/arduino/led_h1.png" alt="Imagen del LED H1" width="500"/>

## LED H2

En la segunda imagen, al presionar el primer botón que representa el sensor B3, se activa el LED amarillo H2, evidenciando la detección de líquido en esa zona.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/c58cefc2e3523273b4298727398d2619dd12e966/media/arduino/led_h2.png" alt="Imagen del LED H2" width="500"/>
</p>

## LED H3

En la tercera imagen, al activar los tres botones que representan la detección de líquido por los tres sensores, se enciende el LED amarillo H3.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/c58cefc2e3523273b4298727398d2619dd12e966/media/arduino/led_h3.png" alt="Imagen del LED H3" width="500"/>

## LED H4

En la cuarta imagen, se puede apreciar que el LED rojo, identificado como la alerta H4, se enciende cuando ninguno de los botones simuladores de sensores está presionado, lo cual indica que el tanque se encuentra vacío.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/daf78cba36ad954d77c880316f50047f6988598f/media/arduino/led_h4.png" alt="Imagen del Arduino Uno" width="500"/>
</p>

## LED H5

Por último, en la quinta imagen se realiza una prueba para verificar el funcionamiento del sistema de detección de errores. Al presionar los botones B3 y B1, pero no B2, se activa el LED H5, dado a que esta situación carece de sentido, ya que no es posible detectar líquido tanto en la parte superior como en la inferior del tanque sin detectarlo en el medio. Esto sugiere un problema con la limpieza de los sensores o la necesidad de revisar el circuito en su totalidad.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/c58cefc2e3523273b4298727398d2619dd12e966/media/arduino/led_h5.png" alt="Imagen del LED H5" width="500"/>