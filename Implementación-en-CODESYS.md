Para simular la solución en CODESYS, inicialmente, se implementó el diagrama Ladder del sistema completo, asignándole las variables correspondientes.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/b8d3cbcfacdd634d32c48a546da680cc0701fd90/media/codesys/CODESYS_ladder.png" alt="Diagrama Ladder en CODESYS" width="500"/>
</p>

Posteriormente, se procedió a diseñar el esquema del circuito de hardware para simular el tanque junto con sus respectivos sensores. En este caso, se definieron los sensores como botones que, al ser activados, simulan la activación de los sensores. Además, se implementaron las salidas mediante luces que indican el estado del tanque. La luz verde corresponde a la salida H1, la luz amarilla corresponde a la salida H2, la segunda luz amarilla corresponde a la salida H3, la luz roja corresponde a la salida H4 y la luz azul corresponde a la salida H5.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/b8d3cbcfacdd634d32c48a546da680cc0701fd90/media/codesys/HMI.png" alt="Esquema del circuito de hardware" width="400"/>
</p>

Como se mencionó anteriormente, al activar los sensores B1 y B2 se enciende la salida H1.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/b8d3cbcfacdd634d32c48a546da680cc0701fd90/media/codesys/HMI_H1.png" alt="Luz verde para la salida H1" width="350"/>
</p>

Al activar solo el sensor B1 se enciende la salida H2.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/b8d3cbcfacdd634d32c48a546da680cc0701fd90/media/codesys/HMI_H2.png" alt="Luz amarilla para la salida H2" width="350"/>
</p>

Al activar los sensores B1, B2 y B3 se enciende la salida H3.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/b8d3cbcfacdd634d32c48a546da680cc0701fd90/media/codesys/HMI_H3.png" alt="Segunda luz amarilla para la salida H3" width="350"/>
</p>

Si ningún sensor está activo se enciende la salida H4.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/b8d3cbcfacdd634d32c48a546da680cc0701fd90/media/codesys/HMI_H4.png" alt="Luz roja para la salida H4" width="350"/>
</p>

Por último, en caso de que se presente un error, como por ejemplo que se active únicamente el sensor superior, se enciende la salida H5.

<p align="center">
  <img src="https://github.com/lsofia20/auto-workshop-4/blob/b8d3cbcfacdd634d32c48a546da680cc0701fd90/media/codesys/HMI_H5.png" alt="Luz azul para la salida H5" width="350"/>
</p>



