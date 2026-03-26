# CWE-767 Access to critical private variable via public method

Esta vulnerabilidad consiste en que por medio de una entrada maliciosa, el programa tiene acceso a una variable privada por medio de la manipulación de la memoria.

Esta práctica busca ejemplificar la vulnerabilidad

## Prerequisitos

* gcc
* python 2.7.12

## Ejecutando la vulnerabilidad

Por su posicion, las variables `password` y `correctPassword` se guardan en el stack. Las variables se guardan en orden inverso al que aparecen el código, por lo que `password` es la primera variable en el stack, seguida por `correctPassword`. Cuando nos pude ingresar texto, si ingresamos más de 10 caracteres, el resto de caracteres invaden la memoria de `correctPassword`, lo que permite sobrescribirla. Y "romper" el "login".

El comando `python payload.py | ./programa.out`, nos ayuda a ejecutar la vulnerabilidad, canaliza el payload (20 letras A). Si tiene exito deberá ver el mensaje:

`Password correcto. Bienvenido!`
