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
