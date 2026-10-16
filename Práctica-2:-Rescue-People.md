## Introducción

El objetivo de este ejercicio es implementar la lógica que permita a un cuadrotor reconocer las caras de gente perdida y guardar sus coordenadas para realizar una maniobra de rescate.

## Marco geográfico y coordenadas locales
El sistema parte de coordenadas cartográficas expresadas en sistemas de proyección UTM (Universal Transverse Mercator), definidas por valores de Northing y Easting (norte y este en metros).

Para que el dron pueda navegar en su simulador o entorno de control directo, estas coordenadas absolutas del terreno se trasladan a un sistema de referencia cartesiano local relativo al punto de origen de despegue:

- Se fija una cota de vuelo constante a baja altura para mantener una distancia focal óptima con la cámara ventral.

- La base de operaciones se establece en el origen (0, 0), mientras que la zona de interés de la emergencia queda acotada dentro de un vector de desplazamiento en metros hacia el cuadrante correspondiente.

## Despegue autónomo y tránsito del área
Una vez inicializados los subsistemas de control y la interfaz gráfica de supervisión, la misión entra en su primera fase operativa:

- Ascenso controlado: El dron despega de forma vertical hasta alcanzar la altitud objetivo programada, esperando a que el error en el eje vertical sea mínimo antes de iniciar cualquier avance.
- Navegación de tránsito: Para no malgastar energía en el trayecto de aproximación, el piloto automático aplica una velocidad de crucero rápida y directa hacia el primer punto clave de la zona de búsqueda.
- Control proporcional con deceleración progresiva: Para evitar oscilaciones o sobreimpulsos al acercarse a los destinos, la velocidad lineal disminuye proporcionalmente cuando el dron entra en un radio de frenado respecto al objetivo, logrando una detención suave y precisa dentro de un umbral de tolerancia métrico.

## Planificación de la cobertura: Barrido en "S"
Localizar personas extraviadas exige eliminar el azar de la trayectoria. El sistema despliega un patrón de búsqueda estructurado en forma de serpentina o barrido en "S" (lawnmower) sobre un área amplia:
- Geometría de pasadas: Se define una rejilla regular compuesta por múltiples pasadas paralelas separadas a una distancia calculada para solapar el campo de visión de la cámara hacia abajo.
- Recorrido continuo: El dron avanza a lo largo de una línea longitudinal, se desplaza lateralmente hacia la siguiente columna y retrocede en sentido opuesto.
- Velocidad de prospección reducida: Durante el barrido, el dron reduce su velocidad respecto a la fase de tránsito; esto minimiza el desenfoque por movimiento en los fotogramas capturados por la cámara ventral.

<img width="2592" height="1632" alt="Gemini_Generated_Image_x36dmpx36dmpx36d" src="https://github.com/user-attachments/assets/c62a9fc0-4563-4f7a-8b98-d565752118fa" />


## Detección facial y registro de náufragos
Identificar personas tumbadas desde una perspectiva aérea cenital presenta un reto clásico: los clasificadores visuales convencionales suelen estar entrenados con rostros en posición vertical y fallan si la víctima está orientada en cualquier otro ángulo respecto al eje del dron.

### Invarianza Rotacional en 8 Direcciones
Para superar esta limitación, el procesador de visión toma la imagen ventral y la evalúa en un abanico de ocho ángulos distintos (rotaciones cada 45 grados):

- Preprocesamiento: La imagen se convierte a escala de grises y recibe un filtrado gaussiano ligero para suavizar ruido de alta frecuencia.
- Mapeo afín: Se rota la imagen sobre su centro geométrico para cada orientación.
- Clasificación en cascada: Se aplica el algoritmo de detección facial sobre la imagen rotada dentro de un rango acotado de tamaños en píxeles.
- Transformación inversa: Cada recuadro detectado se proyecta matemáticamente de vuelta al sistema de coordenadas original de la imagen sin rotar, eliminando detecciones duplicadas mediante comparación de distancia espacial entre centros de cajas.

## Simulación de la batería y retorno a la base
La autonomía en vuelo real es finita. Para modelar esta restricción con rigor en la simulación, el ciclo de ejecución opera regulado a una tasa fija y homogénea de fotogramas por segundo:

- Drenaje constante por iteración: La batería sufre un consumo predecible en cada paso del bucle mientras el dron está en el aire.
- Umbral de reserva crítica: Cuando el nivel de energía cae por debajo de un porcentaje de seguridad, la búsqueda se interrumpe de forma preventiva.
- Memoria de progreso: El sistema guarda el índice exacto del punto de la cuadrícula en el que se encontraba, desactiva la búsqueda y transiciona al modo de retorno prioritario hacia la base a máxima velocidad.

### Aterrizaje y recarga
Llegar a las proximidades de la base no garantiza un aterrizaje seguro si se depende únicamente del GPS o la odometría, ya que estos acumulan deriva instrumental. Por ello, la toma de tierra final se resuelve mediante servocontrol visual:

- Segmentación cromática: La plataforma de aterrizaje cuenta con una lona verde distintiva. La cámara ventral convierte la escena al espacio de color HSV y aísla la tonalidad del objetivo mediante una máscara binaria.
- Operaciones morfológicas: Se aplican aperturas y dilataciones para eliminar pequeñas regiones de ruido y consolidar la forma de la plataforma.
- Cálculo de centroide: Se extraen los momentos del contorno de mayor área para obtener la posición central de la base y computar el error normalizado respecto al centro del encuadre de la cámara.
- Guiado visual proporcional: El dron corrige su velocidad lateral y longitudinal en función de este desvío mientras desciende a baja altitud. Al alinearse dentro de un margen estricto, corta motores y toma tierra.
- Recarga y reanudación: Tras un periodo de reposo en tierra, el nivel de batería se restablece al máximo, el dron despega nuevamente y vuela en línea recta al punto exacto guardado para continuar el barrido donde lo dejó.

## Demostración


https://github.com/user-attachments/assets/b926465e-1c7c-4717-9956-2d8105ce2e72


La combinación de un patrón de búsqueda determinista, detección visual invariante al ángulo y una gestión estricta de la energía demuestra que es viable desplegar misiones de rescate totalmente autónomas y seguras, capaces de reanudar el trabajo exactamente en el punto de interrupción sin duplicar zonas ni agotar sus recursos críticos en vuelo.