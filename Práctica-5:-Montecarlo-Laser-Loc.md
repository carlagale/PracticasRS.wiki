# Localización de un robot de servicio con AMCL

## Introducción
El objetivo de esta práctica es que un robot de servicio sepa **dónde está dentro de una casa** de forma autónoma, usando solo un mapa de la vivienda y su sensor láser. Para ello se programa el algoritmo AMCL (*Adaptive Monte Carlo Localization*), un filtro de partículas que va descartando hipótesis erróneas hasta quedarse con la posición real del robot.

## Filtro de partículas
Al arrancar, el robot no sabe en qué punto de la casa está. En lugar de calcular una única posición, el filtro mantiene cientos de hipótesis a la vez, llamadas partículas, y cada una representa una posición y una orientación posibles. El ciclo se repite continuamente: las partículas se mueven igual que el robot, se puntúan según lo bien que encaja lo que mide el láser con lo que debería medir en el mapa, y se genera una nueva población copiando las mejores y descartando las peores. Con las iteraciones, la nube pasa de estar repartida por toda la casa a concentrarse en un solo punto.

## Mapa

Antes de arrancar se calcula, para cada píxel libre del mapa, la distancia al obstáculo más cercano. Este mapa de distancias se hace una sola vez y permite evaluar las partículas muy rápido más adelante, sin simular rayos de láser.

También hay que convertir entre los píxeles de la imagen y los metros del simulador, y aquí aparece la primera trampa: los ejes de la imagen y los del mundo no coinciden, y la función de conversión de la plataforma espera la fila y la columna al revés de lo que uno supone. Lo noté porque el robot avanzaba en un sentido y el filtro lo veía moverse en el otro. Se resolvió comprobando la conversión contra la fórmula que usa la propia interfaz para dibujar el robot.

## Inicialización y modelo de movimiento

Las partículas se reparten de forma uniforme por todo el espacio libre, con orientaciones aleatorias y evitando los puntos pegados a las paredes. Se empieza con 1500 para cubrir bien toda la casa.

Para moverlas se usa la odometría, no como posición absoluta sino como incrementos entre dos instantes: un primer giro, un avance en línea recta y un giro final. A cada partícula se le aplica ese movimiento con un ruido aleatorio distinto, de modo que la nube se ensancha un poco con cada paso y refleja la incertidumbre real de la odometría. El filtro solo se actualiza cuando el robot se ha movido unos 5 centímetros o ha girado algo equivalente, porque actualizar con el robot parado solo haría que todas las partículas acabaran iguales.

## Modelo de observación

Aquí cada partícula recibe su nota respondiendo a una pregunta: si el robot estuviera realmente en esta posición, ¿tendría sentido lo que ve el láser? Para cada rayo se calcula dónde impactaría desde la posición de la partícula y se consulta en el mapa de distancias cuánto se aleja ese punto de una pared real. Si cae sobre una pared, la puntuación es alta, y si cae lejos, baja. La curva es una campana de 25 cm de anchura con una pequeña probabilidad de fondo, para que una lectura errónea suelta no hunda a una partícula buena. Las partículas que caen dentro de una pared o fuera del mapa se penalizan con dureza.

Por rendimiento solo se usan 24 rayos de los 180 y se ignoran los que no detectan ningún obstáculo. La nota final es la media de todos los rayos, así que queda entre 0 y 1 y es comparable de una iteración a otra, algo clave para la parte adaptativa. Una partícula al azar obtiene de media unos 0,38, mientras que la posición correcta se acerca a 1.

## Remuestreo con el algoritmo de la ruleta

Con los pesos calculados hay que decidir qué partículas sobreviven, y para eso se usa el algoritmo de la ruleta. La imagen es literalmente la de un casino: cada partícula ocupa un sector de la ruleta cuyo tamaño es proporcional a su peso. Se hace girar la ruleta, la partícula en la que cae la bola se copia a la nueva generación, y se repite tantas veces como partículas se quieran. Las buenas acaban duplicadas muchas veces y las malas casi siempre desaparecen, aunque no de forma determinista, porque una partícula mediocre aún tiene alguna posibilidad.

En la implementación no se simula cada giro: los pesos se suman de forma acumulada para que cada partícula ocupe un tramo de una línea, se sortea un número aleatorio dentro de esa línea y se busca en qué tramo ha caído. Es lo mismo que girar la ruleta, pero mucho más eficiente. Además, hice dos ajustes: elevar los pesos a una potencia alta para exagerar la diferencia entre buenas y malas partículas, y desplazar unos 2 cm cada copia para que no se acumulen partículas idénticas en el mismo punto.

## Lo adaptativo del AMCL

El filtro mantiene dos medias de la nota de las partículas, una lenta que recuerda cómo ha ido en general y otra rápida que refleja el momento actual. Si la rápida cae por debajo de la lenta, las observaciones han empezado a encajar peor de lo habitual, y entonces se inyecta un porcentaje de partículas aleatorias por el mapa, con un máximo del 30 %. Es una red de seguridad: si la hipótesis principal es errónea, alguna de las nuevas puede caer en el sitio correcto. Además, el número de partículas varía según lo dispersa que esté la nube, entre 1500 cuando está extendida y 200 cuando ya se ha concentrado, lo que reduce el coste de cálculo una vez localizado el robot.

Si aun así el robot queda completamente perdido, la nota media se mantiene baja durante 20 actualizaciones seguidas y se hace un reseteo global: se descarta toda la población y se vuelven a repartir las partículas por la casa, como al arrancar. Exigir varias actualizaciones evita resetear por un mal momento puntual.

## Estimación de la pose y control

Para dar una única respuesta no basta con promediar todas las partículas, porque al principio hay grupos en varias habitaciones y la media caería en un sitio absurdo. Se toma la partícula con más peso, se seleccionan las que están a menos de un metro y se hace una media ponderada de ese grupo, promediando la orientación con senos y cosenos para evitar problemas con los ángulos.

Para que el filtro reciba información útil el robot tiene que moverse, así que avanza hacia delante y, cuando el láser detecta un obstáculo a menos de 60 cm, se detiene y gira hacia el lado con más espacio libre.


## Ejecución

En el siguiente vídeo se muestra el algoritmo funcionando en el simulador:


https://github.com/user-attachments/assets/6364f767-4c42-47df-9bc4-6c662903e982



En pantalla, la **nube de puntos azul** son las partículas, es decir, las hipótesis de dónde puede estar el robot. Al principio cubren toda la casa y, según el robot se mueve y el láser descarta posibilidades, se concentran en una sola zona. El **robot rojo** es la **pose real** en el simulador, que sirve solo como referencia para comprobar la calidad del algoritmo, ya que el filtro no tiene acceso a ella. El **robot verde** es la **pose estimada** por el algoritmo a partir de las partículas. La localización es correcta cuando la nube azul se cierra alrededor del robot y el verde se superpone al rojo.

## Conclusiones

Lo más costoso no fue el algoritmo sino los detalles alrededor. Los ejes del mapa y del mundo no coincidían, la imagen llegaba con valores entre 0 y 1 en lugar de 0 y 255, la interfaz usaba el peso de cada partícula como su opacidad, así que mis partículas existían pero eran invisibles, y mi primer umbral de "robot perdido" estaba por debajo de lo que sacan las partículas aleatorias, por lo que nunca habría saltado.