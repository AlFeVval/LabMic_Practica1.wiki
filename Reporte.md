# Este es el proceso de realización de la práctica.
Esta primera práctica se basa en la decodificación binaria a un display de 7 segmentos.
"El estudiante implementará un sistema basado en microcontrolador, el cual permitirá decodificar un número de 8 bits que será mostrado de manera gráfica en un display de 7 segmentos." - Descripción obtenida del .pdf proporcionado para la práctica.

## Desarrollo
Para el primer punto definimos el puerto B de nuestro microcontrolador como entradas mientras que el puerto D como salida.
Posteriormente elegimos los bits más significativos para nuestro primer numero y hacer pruebas. Esto generó problemas, ya que al ser los mas significativos y al estar como los bits mas grandes, de la manera en que esta hecho el decodificador buscaba localidades que no se encontraban, y por ende, nos mandaba a un stack overflow dado a que no encontraba dichas direcciones.

			TEMP		EQU	0x50			;Reservamos espacio para un registro temporal 

			TEMP2		EQU	0x51			;Reservamos mas espacio para otro registro temporal

			CONSTANT	MASKa =	0xF0			;Mascara que delimitara los bits mas significativos

			CONSTANT	MASKb =	0x0F			;Mascara que delimitara los bits menos significativos


Posteriormente leíamos nuestro primer dato y este es movido a W, aplicábamos una máscara para que solo sean tomados en cuenta los bits más significativos y hacer pruebas. Por lo tanto, tuvimos que correr 3 veces a la derecha nuestro dato y guardarlo en Wreg y mandarlo a Temp, para que el corrimiento sea correcto necesitamos actualizar nuestra variable Temp después de cada corrimiento.

			MOVF	PORTB, 0		;PORTB es movido a WREG para nuestro dato 1

			ANDLW	MASKa			;Aplicamos mascara para los bits mas significativos

			MOVWF	TEMP			;Actualizamos el valor ya delimitado en temporal

			RRNCF	TEMP,W	   		;Corremos un bit de dicho valor

			MOVWF	TEMP			;Nueva actualización

			RRNCF	TEMP,W	   		;Nuevo Corrimiento

			MOVWF	TEMP			;Nueva actualización

			RRNCF	TEMP,W	   		;Ultimo corrimiento

			MOVWF	TEMP			;Ultima actualización

Luego leemos de nuevo el puerto B para obtener un segundo dato y aplicamos una máscara para los bits menos significativos y lo guardamos en Temp2, por cierta razón que no entendimos nuestro dato quedaba corrido a la derecha, por lo que corríamos a la izquierda nuestro dato y actualizamos Temp2 con nuestro segundo dato ya corrido. Pasamos lo que tenemos en Temp2 a Wreg y sumamos lo que tenemos en Wreg con lo que tenemos en Temp, sumando así nuestros dos datos. En caso de que a la hora se sumar los datos obtuviéramos un carry, creamos un evento llamado Carry Event para mostrar dicho carry; de no existir el carry la instrucción es brincada.

			MOVF	PORTB,0			;PORRTB es leido nuevamente para nuestro dato2

			ANDLW	MASKb			;Aplicamos mascara para los bits mas significativos

			MOVWF	TEMP2			;Actualizamos el valor del temporal 2

			RLNCF	TEMP2,W			;Hacemos un corrimiento a la izquierda (desconozco por que esta corrido a la derecha una vez)

			MOVWF	TEMP2			;Actualizo el dato

			MOVF	TEMP2,W			;Muevo el temporal 2 a WREG

			ADDWF	TEMP,0			;Sumo lo que haya en WREG con temporal 1

			BC	CARRY_EVENT		;Si hay carry llama al evento para mostrarlo

Después de verificar que no existe un carry, llamamos a la función decodificación donde sumamos el resultado de nuestra suma con PCl, y regresamos con el resultado de la suma decodificado guardado en W para mostrarnos un punto en el display de 7 segmentos.
Para que este dato sea mostrado por nuestro display, mandamos lo guardado W a nuestro Puerto D donde esta conectado el display. 
Acabando esto, llamamos a Base; el cual es el inicio de nuestro de programa para así crear un loop infinito.

			CALL	DECODE			;Llamamos la función de decodificación

			MOVWF	PORTD			;Muestra el resultado codificado

			GOTO 	BASE			;infinite loop

## Preguntas y resultados
1.	¿Se presento algún problema al usar solo 4 pines del puerto para leer cada uno de los números?  De ser así, cómo lo solucionaste? Como había mencionado antes, al usar dos máscaras (una para los bits mas significativos y otra para los menos significativos) tarde que temprano tendríamos que recorrer el registro, ya si queremos usar un puerto para la lectura de dos números es indispensable hacer dicha operación. 

2.	Menciona algún otro problema presentado y la forma de solucionarlo. Y segundo, es que usando dicha operación para la siguiente lectura me sigue generando un nuevo corrimiento a la derecha por lo que tuve que realizar un nuevo corrimiento pero a la izquierda para nuestro segundo dato.

### Resultados
Estado inicial

![image](https://user-images.githubusercontent.com/88679162/130508064-239c2fb4-a70c-4bc8-9949-2b6c9bb7ab34.png)

Usando el dato A

![image](https://user-images.githubusercontent.com/88679162/130508208-76d71b2b-4036-4457-9e9f-ff1b9d5559e5.png)

Usando el dato B

![image](https://user-images.githubusercontent.com/88679162/130508324-bcacbb3e-ab63-451a-8413-df31f7b1bcd6.png)

Operando la suma

![image](https://user-images.githubusercontent.com/88679162/130508402-2b29e6fb-4f8b-4113-af5f-c74dfa990931.png)

Mostrando el evento de carry

![image](https://user-images.githubusercontent.com/88679162/130508619-26ef4cdf-ad93-4d9b-b167-0e5ba3915c4d.png)

