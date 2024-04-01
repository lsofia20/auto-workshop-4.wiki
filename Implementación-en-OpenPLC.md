# Implementación en OpenPLC

Para simular la solución en **OpenPLC**, se comenzó implementando el diagrama Ladder del sistema, asignándole las variables correspondientes. Luego, para validar el funcionamiento de la solución, se utilizó un microcontrolador Arduino Uno. Para esto, en **OpenPLC** se asignó a cada variable el pin correspondiente del Arduino mediante la característica de ubicación de la variable. Esta característica define la dirección del PLC que hace referencia al pin del Arduino que se va a utilizar.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/dbe8a8fcd519d697ff9913247c6fbc1203227536/media/openplc/OPENPLC.png" alt="Implementación en OpenPLC" width="600"/>
</p>

De este modo, se conectó el Arduino a tres botones y cinco LEDs que representan las entradas y salidas del sistema. Luego, se transfirió el programa para verificar el funcionamiento de la solución.

# Funcionamiento en hardware real

En las siguientes imágenes se puede observar el Arduino Uno después de cargar con éxito la compilación del programa, para así poder simular el funcionamiento del PLC en hardware real.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/0637dff9e97348cf3ee469d0c518a5549417f127/media/arduino/arduino_2.jpg" alt="Imagen del Arduino Uno conectado a OpenPLC" width="500"/>

  <img src="https://github.com/lsofia20/auto-workshop-4/blob/0637dff9e97348cf3ee469d0c518a5549417f127/media/arduino/arduino_1.jpg" alt="Imagen del Arduino Uno" width="500"/>
</p>
