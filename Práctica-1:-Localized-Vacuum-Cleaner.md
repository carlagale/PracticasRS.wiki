## Introducción

El objetivo de esta práctica es programar el comportamiento autónomo de una aspiradora robótica en un entorno cerrado simulado, garantizando la cobertura completa del espacio disponible a partir de su odometría y localización en tiempo real.

## Mapa
### Registro y calibración del mapa
Para alinear el mapa métrico del simulador con los píxeles de la imagen se utiliza una transformación afín calculada a partir de 3 puntos de referencia.

- Top-left: Real (5.10, -3.283) m -- Píxel (78, 58)
- Down-left: Real (5.10, 5.56) m -- Píxel (986, 58)
- Down-right: Real (-2.51, 5.56) m -- Píxel (986, 840)

Con estos puntos se calculan las funciones de conversión directa e inversa:
- real2map: Pasa de coordenadas del robot (x, y) a píxel de la imagen.
- map2real: Pasa del píxel de destino a coordenadas métricas para el robot.

### Mapa de rejilla y ajustes de obstáculos
Se umbraliza la imagen (corte en 215) y se aplica una erosión morfológica de 3x3 para darle margen a las paredes. Para hacer la rejilla, se divide el mapa en celdas de 35x35 píxeles. Una celda es libre si más del 75% de su área es transitable. Se decidió ese porcentaje porque a pesar de que habia celdillas ocupadas por algún obstáculo que entorpecía el camino del robot, si el porcentaje era mayor había una gran parte del área de la casa que quedaba sin limpiar.

Es por ello que se crearon obstáculos forzados. Como el mapa visual y las colisiones del simulador tienen pequeñas holguras en esquinas y muebles, se pintaron celdas negras a mano para evitar atascos.

- Mesa grande arriba derecha: (10, 25) a (14, 25).
- Zonas de paso estrechas: (20, 7), (14, 8), (2, 10) y (17, 14).
- Mesa pequeña abajo derecha: Filas 23 a 25 en columnas 16 a 20.

<img width="500" alt="Screenshot from 2026-09-29 15-48-23" src="https://github.com/user-attachments/assets/9f7e89de-b22a-412f-9d90-a9580d546031" />

## Planificación del camino

El recorrido se genera mediante BSA (Backtracking Spiral Algorithm)
- Prioridad de avance: Explora en orden Norte (-1, 0), Este (0, 1), Sur (1, 0) y Oeste (0, -1).
- Bifurcaciones: Las celdas libres adyacentes se guardan en una pila como posibles puntos de retorno.
- Puntos críticos y desbloqueo: Si el robot se queda sin salida directa, busca en la pila el punto de retorno válido más cercano (vía distancia euclídea) y traza el camino de vuelta mediante BFS.

### Código de colores

- Obstáculo (Negro): Paredes, obstáculos y celdas bloqueadas manualmente.
- Libre (Blanco): Espacio transitable antes de generar al ruta.
- Ruta (Amarillo): Camino planificado por BSA.
- Punto crítico (Rojo): Punto rodeado por obstáculos reales y/o virtuales al que llega el robot.
- Punto de retorno (Azul): Puntos de bifurcación para retomar la ruta.
- Limpiado (Verde): Zonas ya limpiadas en tiempo real representadas como obstaculos virtuales.

### Ruta con BSA 1

Al principio, la ruta genrada por bsa valoraba la direccion privilegiada para el robot en cada celdilla haciendo que el robot navegase haciendo eses.

https://github.com/user-attachments/assets/e312d358-803e-4c1b-b581-074bedef8d98


### Ruta final con BSA
Más tarde se modificó para que el robot contemplase el cambio de direccion segun prioridades una vez chocaba con un obstáculo para que limpiase haciendo espirales.

https://github.com/user-attachments/assets/cc90839c-b907-421e-882c-2ca567888692


## Ejecución de la ruta
Se desarrolló un piloto local que realiza un control de movimiento en tiempo real sobre v y w.
- Giro: Se detinene y rota sobre su eje hasta alinearse con el destino con un error menor al 0.05.
- Avance: Velocidad lineal asentada a 0.4m/s aplicando una correccion angular si se desvía hasta llegar a almento 0.15m del objetivo.

### Cobertura

https://github.com/user-attachments/assets/868d85b3-a590-43b6-8e1d-15062d1c8651

Se alcanza a cubrir el 100% de las celdas libres transitables haciendo que quede limpio más de un 80% de la casa.

<img width="818" height="860" alt="Screenshot from 2026-10-08 18-42-35" src="https://github.com/user-attachments/assets/3ad18d05-68ed-469a-b748-ebda2b178a6d" />



