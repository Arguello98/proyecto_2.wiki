Moon light Redemption
====================================


## Introducción

El proyecto presente consta en el diseño e implementación de una interfaz gráfica para la realización del juego Moon Light Remdemption, el cual se trata de un juego, que tendrá como principal objetivo, es esquivar los asteroides propios de cada nivel durante el mayor tiempo posible utilizando el lenguaje de programación Python 3.9.

Dicho juego tendrá su respectivo menú, en donde se encontrarán una variedad de botones, con los cuales el usuario podrá interactuar con el programa.

El juego constituirá de tres pantallas de juego, en donde el jugador tendrá que interactuar con la nave principal, la cual constará de parámetros de movimiento en el eje X y en el eje Y. Esto con la finalidad de esquivar todos los asteroides propios de cada nivel por un tiempo de 60 segundos, al finalizar el tiempo y si el jugador aun cuenta con vidas, este avanzará al siguiente nivel.

El jugador tendrá 3 vidas, las cuales se restarán con cada colisión que tenga con alguno de los asteroides.
Cada segundo que la nave se mantenga en juego, se sumará una cantidad de puntos dependiendo de cada nivel, al finalizar el juego, este puntaje se reflejará en la pantalla que refleja los mejores puntajes, si es que el jugador supera los 7 mejores lugares. 

## Secciones de código importantes

* **Movimiento de la nave:**
	```
	def player_move(keys_pressed):
        
        VEL = 5

        if keys_pressed[pygame.K_LEFT] and player.x - VEL > 0: 
            player.x -= VEL

        if keys_pressed[pygame.K_RIGHT] and player.x +VEL + 50 < 900:
            player.x += VEL

        if keys_pressed[pygame.K_DOWN] and player.y + VEL + 50 < 640:
            player.y += VEL

        if keys_pressed[pygame.K_UP] and player.y - VEL > 50:
            player.y -= VEL
	```

	* Explicación del código bla bla bla bla y más bla
	
* **Movimiento de los asteroides:**
	```
	    def movimiento_cubos(lista):
            for i in lista:
                if i[0].x <= 0:
                    i[1] = random.randint(1,5)
                    i[2] = random.randint(-5,5)
                    HIT_SOUND.play()
                if i[0].x +i[1] +50 >=900:
                    i[1] = random.randint(1,5) * -1
                    i[2] = random.randint(-5,5)
                    HIT_SOUND.play()
                if i[0].y <= 50:
                    i[2]= random.randint(1,5)
                    i[1] = random.randint(-5,5)
                    HIT_SOUND.play()
                if i[0].y+ i[2]+ 50>=640:
                    i[2]= random.randint(1,5)*-1
                    i[1] = random.randint(-5,5)
                    HIT_SOUND.play()
                else:
                    i[0].x += i[1]
                    i[0].y += i[2]
	```
	
	* Explicación del código bla bla bla bla y más bla
* **Quicksort:**
	```
	def dividir_lista(lista):
        pivote = lista[0]
        lista_menor = []
        lista_mayor = []

        for i in range(1, len(lista)):
            if lista[i][1] < pivote[1]:
                lista_menor.append(lista[i])
            else:
                lista_mayor.append(lista[i])
        return lista_menor, pivote, lista_mayor
    
    def quicksort(lista):
        if lista == []:
            return lista
        lista_menor, pivote, lista_mayor = dividir_lista(lista)
        return quicksort(lista_menor) + [pivote] + quicksort    (lista_mayor)
	```
	
    * Explicación del código bla bla bla bla y más bla
	
## Resultados
Se pudieron concluir a cabalidad todos los objetivos esperados dentro de del diseño del programa, entre los cuales están:

* **Pantalla de inicio y complementarias:**


**"Se supone que aqui se colocan las imagenes que no sé como poner :v"**

Como se denota en las figuras anteriores, la pantalla de inicio tiene acceso a ventanas
diferentes, en estas figuras que se observan después de la pantalla de inicio son pantallas complementarias  de información sobre programa para conocimientoel usuario, las cuales indican por quienes y en donde fue realizado el videojuego, las instrucciones que debe de seguir para poder jugar de una manera correcta, y su puntaje
una vez que ya haya acabado su partida.

* **Niveles y objetos del de juego:**



    * ***Niveles:*** En cada un de los niveles se lograron los resultados esperados que se plantearon en el diseño del mismo, dado a que en cada uno de los niveles, los asteroides se mueven en direcciones y a velocidades aleatorias en el eje X y en el eje Y, haciendo que su movimiento sea impredecible, a medida que se avanza de nivel, los asteroides aumentan en número, haciendo que cada nivel tenga una dificultad progresiva con respecto al nivel anterior.

    * ***Nave del jugador y generalidades del movimiento:*** La nave que se encuentra en cada uno de los tres niveles tiene la capacidad de moverse con las teclas de movimiento. Pudiendo moverse en el eje X, en el eje Y, y en diagonal, hacía cualquiera de los puntos cardinales. Todo este movimiento limitado por las dimensiones de la pantalla de juego, esto para que la nave no se salga de la pantalla de juego.

    * ***Barra de progreso:*** Cada nivel posee un *game progress bar* el cual posee el puntaje del jugador, el cual se va actualizando a medida que corre el tiempo de juego, de la misma manera cuenta con la vida del jugador, la cual se verá reducida cada vez que el un asteroide colisiona con la nave. Además de esto cuanta con el nombre del jugador en pantalla y un temporizador por nivel, el cual indica el tiempo faltante para que ocurra una transición de nivel.

    * ***Botón Exit:*** Cada una de las pantallas de juego tiene un botón "Exit", el cual
    retorna a la pantalla inicial cada vez que el jugador decida acabar con el juego.

     * ***Efectos musicales y bagckgrounds:*** Tanto el menú como las pantallas complementarias cuentan con un *background* y un *soundtrack*diferente acorde con la temática del juego, además de esto, cada pantalla cuenta con un botón *sound on - sound off*, el cual detendrá o reanudará la música del juego, esto sin intervenir con los efectos sonoros propios de los asteroides.

## Conclusiones

1. 
2.
3.
4.

## Recomendaciones

Ninguna porque nuestro proyecto es perfecto :3
(Quizás se nos ocurra alguna :v)



