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
![](https://github.com/EEAA01/II-Proyecto-Taller/blob/main/Imagenes/Main_Menu_Res.PNG)

En esta imagen se puede observar el menú principal al inicio del juego, como se observa, hay secciones de "About", "How to play", "Highscore" y "Start" y en la esquina inferior izquierda se puede observar el nivel, para poner navegar en el menú se utilizan las teclas de navegacion, especificamente la de arriba y abajo, y para poder seleccionar el nivel se utilizan las teclas de dereche e izquierda. Y para poder accerder a una de las opciones se utiliza la tecla de espacio.

### Tabla de Puntajes:
![](https://github.com/EEAA01/II-Proyecto-Taller/blob/main/Imagenes/puntajes_result.PNG)

Como el titulo lo dice, aqui se pueden observar los mejores puntajes del juego. Para regresar al menú principal basta con tocar alguna tecla.

### Ingresar nombre:
![](https://github.com/EEAA01/II-Proyecto-Taller/blob/main/Imagenes/name_result.PNG)

Tras seleccionar la opción "Start" se muestra la imagen anterior, la cual es para que el usuario ingrese su nombre de jugardor, tras escribirlo procede a dar "Enter" y así poder iniciar el juego.

### Niveles:
![](https://github.com/EEAA01/II-Proyecto-Taller/blob/main/Imagenes/level_1.PNG)

La imagen anterior corresponde a la pantalla de juego, donde se puede observar el tiempo de juego, el nombre, puntaje, nivel y vidas; así como el juegador y los asteroides.

### Pantalla de nivel ganado:
![](https://github.com/EEAA01/II-Proyecto-Taller/blob/main/Imagenes/passlevel.PNG)

Tras haber transcurrido un minuto de juego y aun tener vidas se le despliega una pantalla donde dice que aprobó el nivel y la cantidad de puntos obtenidos en dicho nivel. Para poder continuar con el nivel siguiente, se procede a tocar alguna tecla.

### Pantalla Game Over:
![](https://github.com/EEAA01/II-Proyecto-Taller/blob/main/Imagenes/game_over.PNG)

En caso de que en un nivel se hayan perdido todas la vidas al jugador se le deplegará una pantalla de Game Over, y tras "apretar" alguna tecla devolverá al jugador al menú principal, y en caso de haber obtenido uno de los mejor puntajes aparecerá en la tabla de mejores puntuaciones.






