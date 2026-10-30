# Introducción
El objetivo es que un vehículo autónomo recorra una calle, encuentre un hueco entre coches aparcados y aparque correctamente en paralelo, usando únicamente la información de sus sensores y el control de velocidad lineal y angular.

# Planteamiento - máquina de estados

El aparcamiento en paralelo no es una acción continua, sino una secuencia de fases claramente distintas: buscar, medir, parar, maniobrar y ajustar. Por eso lo primero fue dejar de pensar en "código" y pensar en qué estados tiene el problema y qué condición hace pasar de uno a otro.

El esquema general que se diseñó fue:

1. Buscar un hueco circulando paralelo a la fila de coches aparcados.
2. Medir el hueco para comprobar que el coche cabe.
3. Posicionarse respecto al hueco para empezar la maniobra.
4. Maniobrar marcha atrás hasta meter el coche en el hueco.
5. Centrar el coche entre los vehículos y detenerlo.

Cada estado tiene una única responsabilidad (una velocidad y un giro concretos) y una condición de salida basada en los sensores. Esta estructura hace que el comportamiento sea fácil de depurar: si algo falla, se sabe en qué fase ocurre y qué condición no se ha cumplido.


# Láseres (mundo original)
La primera implementación se hizo con los tres láseres 2D que ofrece el ejercicio (frontal, derecho y trasero), cada uno con 180 medidas de distancia. El objetivo era comprobar que la máquina de estados y la maniobra eran correctas antes de complicar la percepción.

## Seguimiento de la fila de coches
El láser derecho mira hacia los coches aparcados. Para no depender de una lectura ruidosa, se usa la **mediana** de las medidas centrales. Con esa distancia lateral el coche mantiene un rumbo paralelo a la calle y se mantiene a una distancia objetivo de los vehículos aparcados mediante una corrección proporcional del rumbo, limitada para que los giros sean suaves. Si se acerca demasiado, se aparta hacia la izquierda.

## Detección del hueco
El coche toma como referencia la distancia a los coches aparcados. Cuando la lectura lateral crece de forma clara por encima de esa referencia, se interpreta que ha empezado un hueco. Para evitar falsos positivos se usan **detectores de tramo**: no basta con una lectura aislada, el estado "libre" debe mantenerse durante una distancia mínima recorrida, y se toleran pequeñas interrupciones (glitches) para no perder el hueco por una medida errónea. Lo mismo se aplica para confirmar el final del hueco, cuando vuelve a aparecer un coche.

## Medición y validación
Al detectar el final del hueco se calcula su longitud a partir de las posiciones de odometría. Se acepta solo si es al menos 1,3 veces la longitud del coche. Si es demasiado pequeño se sigue buscando, y si es excesivamente largo se considera una zona abierta y no un hueco entre coches.

## Parada y maniobra
Con el hueco validado, el coche avanza hasta quedar en paralelo con el coche delantero y se detiene un instante para registrar su orientación de referencia. La maniobra consta de tres movimientos:

1. Marcha atrás girando hacia la calle hasta alcanzar unos **45 grados** respecto a la orientación inicial.
2. Marcha atrás con el volante recto manteniendo esos 45 grados, hasta recorrer la profundidad necesaria dentro del hueco.
3. Marcha atrás girando en sentido contrario para **enderezar** el coche hasta quedar paralelo a la calle.

## Ajuste final
Con los láseres frontal y trasero se mide cuánto espacio libre hay delante y detrás, y el coche se desplaza hacia adelante o atrás hasta equilibrar ambas distancias, siempre respetando distancias de seguridad a los parachoques.

Esta versión sirvió para validar la lógica completa: la secuencia de estados, los umbrales y la maniobra funcionaban bien en el mundo con láseres.


https://github.com/user-attachments/assets/3cb1df21-b380-4662-bb43-4e3971a33eef



# LIDAR 3D
Una vez comprobado que la solución con láseres funcionaba correctamente, se cambió al mundo que incorpora un LIDAR 3D y se rehízo la percepción. La máquina de estados se conserva en esencia, pero se reescribe sobre una percepción mucho más rica y robusta, y la maniobra pasa a basarse en el ángulo respecto a la calle y no en una orientación guardada al inicio.

El LIDAR emite pulsos de luz láser en muchas direcciones y mide el tiempo que tardan en volver. Cada retorno se convierte en un punto con coordenadas (x, y, z) en metros respecto al sensor. El conjunto de todos esos puntos es la **nube de puntos**: una "fotografía" tridimensional dispersa de lo que rodea al coche, con puntos sobre las carrocerías de los coches aparcados, el suelo, las paredes, etc.

A diferencia de los láseres 2D, que solo ven en un plano, el LIDAR aporta **altura**. Eso permite decidir qué puntos interesan y cuáles no.

## Preprocesamiento de la nube
Antes de usar los puntos se aplican varios pasos:

- Submuestreo: se usa uno de cada dos puntos para aligerar el cálculo sin perder información útil.
- Filtro por altura: se descartan los puntos del suelo y los situados demasiado altos. Solo se conservan los que están a la altura de la carrocería de un coche aparcado. Para ello se tiene en cuenta la altura a la que está montado el sensor.
- Cambio de ejes: el LIDAR viene girado 90 grados, así que se reinterpretan sus ejes para trabajar con "adelante" y "derecha" respecto al coche, y se corrige el desplazamiento del sensor respecto al centro del vehículo.
- Eliminación del propio coche: los puntos que caen sobre la carrocería del vehículo (con un pequeño margen) se descartan para que no se confundan con obstáculos.

El resultado es una lista limpia de puntos (adelante, derecha) que representan únicamente obstáculos reales. Esta lista también se envía al visor de la interfaz web cada pocos ciclos para poder **ver en directo** lo que percibe el coche.

## Referencia de la calle
Se asume que la calle discurre a lo largo del eje del mundo más cercano a la orientación inicial del coche. A partir de ahí, en cada ciclo se calculan la posición a lo largo de la calle, la posición lateral y el ángulo del coche respecto a ella. Con esto, los puntos del LIDAR pueden rotarse al sistema de la calle, de modo que "a lo largo" y "distancia a la fila" tengan el mismo significado sin importar cómo esté girado el coche, algo imprescindible durante la maniobra.

## Detección de hueco
Cuando se detecta el hueco, se registra dónde empieza (tomando como referencia el último punto del coche que queda detrás). El coche sigue avanzando hasta haber dejado atrás el hueco una distancia suficiente para tener espacio de maniobra marcha atrás. Antes, se utilizaba como referencia en el coche de delante para quedarse en paralelo a él antes de realizar la maniobra. Esto no sería factible en el caso de no tener la referencia de un coche delante.

Al alcanzar esa posición, calcula el límite de profundidad que no debe sobrepasar dentro del hueco y comienza la maniobra.

# La maniobra
La maniobra se hace marcha atrás a baja velocidad, con el volante girado al máximo en cada tramo, y está pensada como una secuencia de bloqueos de volante, como haría un conductor:

1. Marcha atrás con el volante hacia la derecha. El coche entra en el hueco girando hasta formar un ángulo de entrada de unos 35 grados con la calle. Este paso termina antes si la parte trasera se acerca demasiado a un obstáculo.
2. Marcha atrás con el volante hacia la izquierda. Con el morro ya orientado, se contrarrota el volante para enderezar el coche mientras sigue entrando. Termina cuando el coche queda prácticamente paralelo a la calle.
3. Corrección hacia delante (si hace falta). Si durante el paso anterior la parte trasera se queda sin espacio (un obstáculo demasiado cerca o la esquina trasera sobrepasando el límite de profundidad), el coche cambia a marcha adelante con el volante en sentido contrario para ganar ángulo, y vuelve a la marcha atrás cuando el espacio delantero se agota. Esto permite aparcar en huecos ajustados con varias pasadas, como en la vida real.
4. Centrado. Una vez paralelo, el coche se mueve en línea recta, hacia delante o atrás, hasta que el espacio libre delante y detrás sea el mismo, manteniendo el rumbo con una corrección suave. Al lograrlo, se detiene y pasa al estado de **aparcado**.

En todos los pasos se miden las distancias a los parachoques delantero y trasero con el propio LIDAR (solo se consideran los puntos situados dentro del ancho del coche) y se aplica una distancia de seguridad: si se infringe, la maniobra se interrumpe o cambia de sentido en lugar de chocar.

# Vídeo de ejecución
En el vídeo se muestra el coche ejecutando el algoritmo completo en el simulador, junto con la vista de la nube de puntos del LIDAR. Se comprueba que el coche es capaz de aparcar en las tres situaciones que pueden darse:

- Aparcar entre dos coches. El caso principal: detecta el hueco, lo recorre, hace la maniobra y se queda centrado entre el coche delantero y el trasero.

https://github.com/user-attachments/assets/3137eb6b-f187-401f-82a9-a0d53bce71bd


- Aparcar sin coche delante. Al no haber ningún obstáculo por delante, la distancia frontal no está limitada por un vehículo. El centrado limita la distancia máxima que se tiene en cuenta, de modo que el coche no se desplaza indefinidamente buscando un equilibrio y termina aparcado correctamente.

https://github.com/user-attachments/assets/eb6b422d-c5ba-4db0-8c38-b066806bbee6


- Aparcar sin coche detrás. Sin vehículo trasero, la profundidad de la maniobra y la distancia trasera dependen solo de los límites de seguridad configurados y del espacio disponible, por lo que el coche entra en el hueco, se endereza y se detiene sin problemas.

https://github.com/user-attachments/assets/5cfc4365-8f2e-4bd3-ab83-20cf5eb87b8f


Para no saturar el visualizador, la nube de puntos se muestra con showLidar solo cada 5 frames en lugar de en cada ciclo, de modo que se sigue viendo lo que percibe el coche sin ralentizar la ejecución.