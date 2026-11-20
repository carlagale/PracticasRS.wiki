## Introducción
El objetivo de esta práctica es que un robot móvil autónomos (AMR) se encargue de transportar estanterías, enfrentandose a entornos estrechos, dinámicos y con restricciones cinemáticas exigentes. 

Para resolverlo de forma incremental, se ha dividido el desarrollo en tres grandes fases de complejidad creciente.

## Calibración del Entorno y Arquitectura Base
Antes de planificar cualquier ruta, el primer reto crítico fue establecer una correspondencia exacta entre el mundo continuo de simulación en Gazebo (en metros) y la representación matricial del mapa en 2D (en píxeles). El almacén cuenta con unas dimensiones reales de 13,60 metros en el eje X (vertical en el mapa) por 20,62 metros en el eje Y (horizontal en el mapa), con el origen situado en el centro de la imagen. Además, para garantizar un comportamiento ordenado y predecible, estructuramos toda la lógica del robot mediante una máquina de estados finitos que gobierna cada ciclo de transporte:
- Planificación hacia la zona previa (PRE_SHELF): El robot calcula una ruta hasta situarse a una distancia prudencial (entre 0,75 m y 1,0 m) frente al pasillo de entrada de la estantería objetivo.
- Aproximación y acople (DOCK_UNDER_SHELF): Avance rectilíneo y controlado a baja velocidad para centrar el robot exactamente debajo de la estructura.
- Elevación (LIFTING): Activación de la plataforma elevadora y actualización del mapa de colisiones.
- Planificación y transporte (DELIVERY): Cálculo de la ruta de vuelta con la carga a bordo hacia el punto de destino asignado.
- Descarga (DROPPING): Descenso de la plataforma, consolidación de la estantería como nuevo obstáculo fijo en el mapa y paso a la siguiente unidad.

## Fase A: Planificación Puntual con Robot Holonómico y Obstáculos Engordados
En esta primera etapa simplificamos el problema asumiendo un robot cuadrado holonómico (capaz de girar sobre su propio eje en cualquier momento) y reduciendo su geometría a un único punto en el espacio.

### Estrategia Implementada
- Espacio de Configuraciones (C-Space): Para evitar que el robot puntual colisionara con las paredes o el resto de estanterías al acercarse demasiado, aplicamos una erosión morfológica sobre el mapa binario original utilizando un kernel elíptico equivalente a un radio de seguridad de 0,35 metros. De este modo, engordamos los obstáculos y garantizamos que cualquier punto libre sea seguro para el centro del robot.
- Planificación con RRT-Connect: Configuramos OMPL en un espacio vectorial 2D utilizando el algoritmo RRT-Connect, seguido de una etapa de simplificación máxima y suavizado mediante curvas B-Spline para eliminar movimientos erráticos.
- Controlador Reactivo Proporcional: Para seguir los waypoints generados, implementamos un control basado en error de distancia y orientación (si el error angular supera los 0,6 radianes, el robot pivota sobre sí mismo antes de avanzar) una vez alineado, regula su velocidad.En esta fase inicial validamos el flujo completo de elevación y traslado hacia una zona despejada en (-3.0, 4.0), comprobando cómo al levantar la estantería debíamos borrar su huella circular (radio de 0,6 m) del mapa de obstáculos para permitir que el robot saliera del pasillo sin bloquearse.


https://github.com/user-attachments/assets/3b097c65-1aab-4aff-b207-b08672ecc719


## Fase B: Geometrías Variables (Ida en Vacío vs. Vuelta Cargado)
Engordar los obstáculos de manera uniforme funciona bien cuando el robot es simétrico y viaja solo, pero resulta inviable en cuanto carga una estantería mucho más grande que su propio chasis: si engordamos todo el mapa con el tamaño de la estantería, el robot no cabrá por los pasillos cuando vaya vacío.

### Estrategia Implementada
- Mapa Real Sin Engordar: Eliminamos la dilatación preventiva de obstáculos y trabajamos directamente sobre el mapa binario real del almacén.
- Comprobación de Colisiones por Huella Real (Footprint): Sustituimos la validación puntual por una malla de puntos que representa el contorno físico exacto del vehículo en cada instante y orientación.
- Asimetría entre Ida y Vuelta: 
1. Trayecto de ida (vacío): El planificador evalúa únicamente la huella compacta del robot, permitiéndole maniobrar con agilidad entre estanterías cercanas.
2. Trayecto de vuelta (cargado): Al activar la plataforma elevadora, el comprobador de estados cambia dinámicamente a la huella rectangular de la estantería (2,10 m × 1,30 m más un margen de seguridad de 0,05 m), obligando a OMPL a buscar pasillos más anchos y giros más abiertos para no golpear las esquinas con la carga.


https://github.com/user-attachments/assets/2ce2b86a-ca11-42cb-a96e-d5fdf1bac160


## Fase C: Navegación con Robot Rectangular Ackermann y Traslado de las 6 Estanterías
En la fase final sustituimos el modelo holonómico por un robot rectangular de 0,72 m × 0,32 m con cinemática tipo Ackermann. Este cambio introduce restricciones no holónomas: el robot no puede girar sobre sí mismo, tiene un radio mínimo de giro de 0,9 metros y necesita realizar maniobras de marcha adelante y marcha atrás para orientarse correctamente.

### Estrategia Implementada
- Planificación con curvas de Reeds-Shepp: Al dejar atrás el modelo holonómico, ya no basta con planificar solo en posición $(x, y)$; ahora la orientación $\theta$ es crítica. Para ello configuramos OMPL en el espacio de Reeds-Shepp junto con el planificador RRT*, lo que nos permite generar trayectorias cortas que combinan giros de radio mínimo con maniobras de marcha atrás. Esto resulta clave para que el robot pueda entrar de frente bajo las estanterías y dejarlas aparcadas en su ángulo exacto.
- Seguimiento Pure Pursuit con marcha atrás: Como el vehículo ya no puede girar sobre sí mismo, dividimos cada ruta generada en tramos de avance y tramos de retroceso. Para seguirlos utilizamos un controlador Pure Pursuit adaptado a ambos sentidos, ajustando la distancia de anticipación (lookahead) y la velocidad según el estado de la misión: más ágil cuando va vacío (0,6 m de anticipación y hasta 0,5 m/s) y mucho más suave cuando lleva la carga encima (0,8 m y tope de 0,3 m/s) para evitar inercias.
- Actualización del mapa y reubicación de las 6 estanterías: Mover las seis estanterías desde su fila original (X = 3,728 m) sin quedarnos sin espacio de maniobra obligó a pensar bien dónde colocarlas. Optamos por repartirlas aprovechando los huecos libres de la zona izquierda y los extremos del pasillo central, combinando dos orientaciones:
- En vertical (0 rad): Las cuatro primeras estanterías (S1 a S4) quedan alineadas en (-1.8, 0.2), (-1.8, -1.5), (-1.8, -3.2) y (-1.8, -4.7).
- En horizontal (π/2 rad): Las dos últimas (S5 y S6) se ubican en (0.2, 3.5) y (0.0, -6.4).

Para que el robot sepa en todo momento qué espacio tiene libre, el mapa se actualiza sobre la marcha: en cuanto levanta una estantería, borramos su obstáculo de la matriz; cuando la suelta en su destino, volvemos a pintarla como un bloqueo fijo antes de ir a por la siguiente. Además, añadimos un pequeño margen de exclusión temporal justo al salir de debajo de la estantería recién depositada para que el planificador no detecte una falsa colisión mientras el robot retrocede en línea recta para abandonarla.


https://github.com/user-attachments/assets/a4e6fd98-5e9b-47da-8b0d-a9a6d7bfd725

## Vídeo ejecución
Después de pulir los hiperparámetros, este es el resultado final de mover las estanterías a las siguientes coordenadas:

```python
DROPS = [
    (-1.8, 0.2, VERTICAL),
    (-1.8, -1.5, VERTICAL),
    (-1.8, -3.2, VERTICAL),
    (-1.8, -4.7, VERTICAL),
    (3.7, 0.5, VERTICAL),
    (3.7, -1.2, VERTICAL),
]
```


https://github.com/user-attachments/assets/810f2f96-a37f-4e14-a228-f90ecab7297b




