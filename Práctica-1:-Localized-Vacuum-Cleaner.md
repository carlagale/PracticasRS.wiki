## Introducción

El objetivo de esta práctica es programar una aspiradora inteligente autónoma a partir de la localización del robot.

## Mapa
### Registro
La primera etapa de esta prática es hacer un registro del mapa para calibrar el mapa de coordenadas con el mapa de píxeles. En el simulador, las coordenadas (x, y) sitúan el origen de la imagen en un punto relativo del entorno, mientras que en la representación digital del mapa el (0, 0) se sitúa en la esquina superior izquierda de la imagen. Para resolver esta discordancia, se establece un límite rígido de X + 0'6 y de Y - 1.0 m, obteniendo unas coordenadas locales que alinean los límites visuales del escenario.

### Modelado de la matriz de transformación
La conversiómn entre las posiciones del robot en el mundo y su representación gráfica requiere una transformación afín con rotación, escalado e inversión de coordenadas debido a la diferencia de estándares entre la robótica y la visión por compuatdor.

Esta re
lación queda definida por una matriz afín de coordenadas homogéneas:



### Construcción del mapa de rejilla

<img width="500" alt="Screenshot from 2026-09-29 15-48-23" src="https://github.com/user-attachments/assets/9f7e89de-b22a-412f-9d90-a9580d546031" />

## Planificación del camino
### Ruta con BSA 1

https://github.com/user-attachments/assets/e312d358-803e-4c1b-b581-074bedef8d98


### Ruta final con BSA

https://github.com/user-attachments/assets/cc90839c-b907-421e-882c-2ca567888692


## Ejecución de la ruta
### Piloto con navegación local

### Vídeo ejecución
