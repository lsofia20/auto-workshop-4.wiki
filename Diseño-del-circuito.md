# Elaboración de la tabla de verdad

Para la elaboración del circuito lógico, se inició generando una tabla de verdad basada en los datos proporcionados del sistema de monitoreo de tanques. Este sistema consta de tres sensores: el sensor B1 ubicado en la parte inferior del tanque; el sensor B2, situado en la mitad del tanque; y el sensor B3, posicionado en la parte superior del tanque. Además, para este sistema se tienen cinco salidas que representan el estado del tanque.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/dbe8a8fcd519d697ff9913247c6fbc1203227536/media/diagramas/tanque.png" alt="Diagrama del tanque"/>
</p>

Como se puede ver en la siguiente tabla, la salida H1 se activa cuando los sensores B1 y B2 están activos, lo cual indica que el tanque se encuentra en su nivel óptimo. Por otro lado, la salida H2 se activa únicamente cuando el sensor B1 está activo, lo cual indica que el nivel del tanque es muy bajo. La salida H3 se activa cuando los sensores B1, B2 y B3 están activos, lo cual indica que el nivel del tanque es muy alto. La salida H4 se activa cuando el tanque se encuentra vacío. Finalmente, la salida H5 se activa en caso de que se presente algún error en cualquiera de los sensores.

| B3 | B2 | B1 | H1 | H2 | H3 | H4 | H5 |
|----|----|----|----|----|----|----|----|
| 0  | 0  | 0  | 0  | 0  | 0  | 1  | 0  |
| 0  | 0  | 1  | 0  | 1  | 0  | 0  | 0  |
| 0  | 1  | 0  | 0  | 0  | 0  | 0  | 1  |
| 0  | 1  | 1  | 1  | 0  | 0  | 0  | 0  |
| 1  | 0  | 0  | 0  | 0  | 0  | 0  | 1  |
| 1  | 0  | 1  | 0  | 0  | 0  | 0  | 1  |
| 1  | 1  | 0  | 0  | 0  | 0  | 0  | 1  |
| 1  | 1  | 1  | 0  | 0  | 1  | 0  | 0  |

# Diseño de los diagramas logicos

Posteriormente, a partir de la tabla de verdad, se empleó la aplicación web [32x8.com](http://32x8.com/var3.html) para realizar y simplificar el diagrama lógico de cada salida utilizando el método de mapas de Karnaugh. De este modo, a partir de dichos diagramas lógicos obtenidos, se elaboraron los diagramas Ladder correspondientes.

Es importante señalar que, en la mayoría de los casos, cada salida se encontraba vinculada únicamente a una combinación de las entradas. Como resultado, muchos de estos diagramas podrían reducirse al uso exclusivo de compuertas AND. Con el fin de simplificar el número de componentes, se optó por emplear compuertas AND de tres entradas.

## Diagrama de cada salida

### Salida H1
Para el diagrama lógico de la salida H1, solo se necesita que los sensores B1 y B2 emitan una señal. Por lo tanto, el diagrama lógico se simplifica de la siguiente manera:

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/raw/c901f6dbcc45f89c3c51d2dfe6d3410033fb1b9f/media/diagramas/logico_h1.png" alt="Diagrama lógico de la salida H1" width="200"/>
</p>

A continuación, dado que en el lenguaje Ladder las compuertas AND se representan como contactos en serie, el diagrama de esta salida en Ladder se presenta de la siguiente manera, con el contacto para el sensor B3 siendo del tipo normalmente cerrado:

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/raw/c901f6dbcc45f89c3c51d2dfe6d3410033fb1b9f/media/diagramas/ladder_h1.png" alt="Diagrama ladder de la salida H1" width="200"/>
</p>

### Salida H2

Dado que en la salida H2 solo se necesita que B1 esté activo, es necesario que los sensores B2 y B3 estén negados. Por lo tanto, el diagrama se representaría de la siguiente manera:

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/raw/c901f6dbcc45f89c3c51d2dfe6d3410033fb1b9f/media/diagramas/logico_h2.png" alt="Diagrama lógico de la salida H2" width="200"/>
</p>

Una vez más, se utilizan contactos en serie, pero en este caso, dos de estos son del tipo normalmente cerrados. El diagrama quedaría de la siguiente manera:

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/raw/c901f6dbcc45f89c3c51d2dfe6d3410033fb1b9f/media/diagramas/ladder_h2.png" alt="Diagrama ladder de la salida H2" width="200"/>
</p>

### Salida H3

Dado que en la salida H3 se requiere que todos los sensores estén activos al mismo tiempo, se utiliza una compuerta AND sin modificaciones en sus entradas, como se presenta en la siguiente imagen:

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/raw/c901f6dbcc45f89c3c51d2dfe6d3410033fb1b9f/media/diagramas/logico_h3.png" alt="Diagrama lógico de la salida H3" width="200"/>
</p>

En este caso, solo se requiere conectar los contactos del tipo normalmente abierto en serie.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/raw/c901f6dbcc45f89c3c51d2dfe6d3410033fb1b9f/media/diagramas/ladder_h3.png" alt="Diagrama ladder de la salida H3" width="200"/>
</p>

### Salida H4 

Contrariamente al caso anterior, todos los sensores deben estar inactivos para generar la salida H4.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/raw/c901f6dbcc45f89c3c51d2dfe6d3410033fb1b9f/media/diagramas/logico_h4.png" alt="Diagrama lógico de la salida H4" width="200"/>
</p>

Teniendo en cuenta lo anterior, todos los contactos se deben poner del tipo normalmente cerrado.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/raw/c901f6dbcc45f89c3c51d2dfe6d3410033fb1b9f/media/diagramas/ladder_h4.png" alt="Diagrama ladder de la salida H4" width="200"/>
</p>

### Salida H5

Finalmente, dado que la salida H5 implica múltiples casos para generarse, donde había coincidencia de entradas activas, se utilizaron dos compuertas AND de dos entradas cada una. Las salidas de estas compuertas se conectaron a una compuerta OR, lo que resultó en el siguiente diagrama lógico:

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/raw/c901f6dbcc45f89c3c51d2dfe6d3410033fb1b9f/media/diagramas/logico_h5.png" alt="Diagrama lógico de la salida H5" width="200"/>
</p>

En este caso, las dos compuertas AND se representaron como dos líneas en paralelo. Cada una de estas líneas tiene dos contactos: uno del tipo normalmente cerrado y otro del tipo normalmente abierto. Sus salidas están conectadas de manera que, cuando la energía fluya, solo se permitirá el paso si una de las líneas en serie lo permite.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/raw/c901f6dbcc45f89c3c51d2dfe6d3410033fb1b9f/media/diagramas/ladder_h5.png" alt="Diagrama ladder de la salida H5" width="200"/>
</p>

## Diagramas del circuito

Se llevo a cabo la elaboración del diagrama completo que presenta de manera detallada las uniones de todos los componentes de cada diagrama lógico que fue presentado anteriormente.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/cfb913041dccab594754291532ae501742167fb3/media/diagramas/logico_completo.png" alt="Diagrama lógico completo" width="350"/>
</p>

Además, se realizó el correspondiente diagrama Ladder, en el cual, nuevamente, se integraron todas las salidas.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/cfb913041dccab594754291532ae501742167fb3/media/diagramas/ladder_completo.png" alt="Diagrama ladder completo" width="350"/>
</p>