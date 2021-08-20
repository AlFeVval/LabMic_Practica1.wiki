# Este es el proceso de realización de la práctica.
Esta primera práctica se basa en la decodificación binaria a un display de 7 segmentos.
"El estudiante implementará un sistema basado en microcontrolador, el cual permitirá decodificar un número de 8 bits que será mostrado de manera gráfica en un display de 7 segmentos." - Descripción obtenida del .pdf proporcionado para la práctica.

## <-- Desarrollo -->
Para el primer punto definimos el puerto B de nuestro microcontrolador como entradas mientras que el puerto D como salida.
Posteriormente elegimos los bits más significativos para nuestro primer numero y hacer pruebas. Esto generó problemas, ya que al ser los mas significativos y al estar como los bits mas grandes, de la manera en que esta hecho el decodificador buscaba localidades que no se encontraban, y por ende, generaban basura.
