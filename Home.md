## **_Introducción:_**
Como  parte  del  desarrollo  de  un  nuevo  producto  en  una  organización  para  la  cual usted trabaja,  se  le  encomendó  a  usted  la  creación  de  una  aplicación  prueba  de  concepto  que permita comprobar las capacidades del producto. Mientras usted desarrolla dicha aplicación, la  organización  decide  que  sería  conveniente  realizar  otra  aplicación  similar.  Las  pruebas  a realizar  tienen  el  propósito  de  evaluar  el  desempeño  en  escenarios  en  que  la  cantidad  de elementos en pantalla es mayor, y no saben si esto puede tener un efecto significativo sobre el desempeño en comparación a otros computadores similares. Para el momento en que los requisitos para esta nueva aplicación de prueba son definidos, usted  ya  ha  terminado  la  primera  aplicación.  Se  considera  que  su  experiencia  le  permitiría completar la nueva aplicación más rápidamente que otro de los trabajadores disponibles, por lo cual se le asigna a usted esta tarea. Se le provee la siguiente especificación de requisitos a cumplir
## **_Secciones de cógido importante:_**
### Movimiento de los proyectiles:
![](https://github.com/EEAA01/II-Proyecto-Taller/blob/main/Imagenes/Enemy%20move.PNG)

Para el movimiento de los proyectiles se toman valores para el eje "x" y para el eje "y"; como también para la velocidad de ambos ejes, cuyos valores se encuentran guardados en una lista.

El primer `if` lo que hace es poder conocer si el proyectil se encuentra en el extremo izquierdo de la ventana, de ser así lo que hará será sumarle a la posicion del eje "x" la velocidad de dicho eje, lo cual permite que el objeto se mueva hacia la derecha, en caso contrario, `elif` lo que hara será multiplicar la velocidad por -1 para que el valor númerico se mantenga, pero que el sentido de movimiento sea el opuesto. Esta misma lógica se aplica en el siguiente `if` y `elif`

### Movimiento del jugador:
![](https://github.com/EEAA01/II-Proyecto-Taller/blob/main/Imagenes/player%20move.PNG)

Para el movimiento del jugador se utiliza un ciclo `for` para que pueda dar seguimiento a todos los eventos que ocurran durante el juego. Por lo tanto, se utiliza un `pygame.key.get_pressed()` para poder mapear las teclas que están siendo presionados.

Las teclas de direcciones son con las que el jugador se mueve, por ello si se presiona la tecla `K_LEFT` la nave se moverá hacia la izquierda, sin embargo, la condición `... and player_list[1] - player_list[3] > 0` permite que la nave se mueva hacia la izquierda hasta que toque el extremo izquierdo de la pantalla, esto para que no sobre pase los limites de la ventana. Si estas condiciones se cumplen la posición del jugador `player_list[1]` se le sumará la velocidad en "y" `player_list[3]`

Esto mismo aplica para el segundo `if` en caso de que se presione la tecla `K_RIGHT`, con ciertos cambios claramente. Sin embargo la lógica es la misma, mientras el jugador no sobre pase los limites se moverá hacia la dirección de la tecla presionada.

## **_Resultados:_**
### Menu Principal:






