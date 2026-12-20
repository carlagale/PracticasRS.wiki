## Introducción
En esta práctica se programa un coche de Fórmula 1 con cámara frontal para que recorra un circuito siguiendo una línea roja, pero sin escribir un algoritmo de control explícito. En Robótica Móvil (P2) la solución era algorítmica: procesado de imagen con OpenCV y controladores PID para la velocidad lineal (V) y la angular (W). Aquí el planteamiento es el contrario: una red neuronal recibe la imagen de la cámara y predice directamente V y W. Esta técnica se llama *Behavior Cloning* (o *Imitation Learning*): la red aprende imitando a un experto.

El enunciado pide tres pasos, que son la estructura de este blog:

1. Recoger un dataset supervisado en el que un experto pilota el coche siguiendo bien la línea.
2. Elegir un modelo neuronal (aquí, PilotNet) y entrenarlo con ese dataset.
3. Programar la aplicación para que, en cada iteración, pase la imagen por la red y envíe sus salidas (V y W) a los actuadores.

Además, el enunciado pide generar un dataset propio basado en nuestro propio experto, sin usar el circuito simple (reservado para evaluar), con la mayor variedad posible: distintos circuitos, ambos sentidos de giro y posiciones de arranque distintas.

---

## Visión general

| Fase | Dónde se hace | Archivo | Qué produce |
|---|---|---|---|
| Grabar el dataset | Unibotics (RoboticsAcademy en Docker) | `datasets.py` | Imágenes `.jpg` + `labels.csv` |
| Entrenar la red | Google Colab (GPU T4) | `P6_entrenamiento.ipynb` | `model.onnx` |
| Analizar los datos | Local | `histogramas.py` | Gráficas y métricas |
| Controlar el coche | Unibotics | `e2e_control.py` | Conducción + registro (`test_log_*.csv`) |

Reparto de circuitos:

- Entrenamiento: Montreal, Montmeló y Nürburgring, en sentido horario y antihorario.
- Test: circuito simple (nunca visto por la red) y, además, comprobación en los otros tres.

---

## Grabación del dataset (`datasets.py`)

### Siguelíneas práctica 2 Robótica Móvil

No hace falta que un humano pilote. Como "experto" se reutiliza el siguelíneas de la P2 de Robótica Móvil, que ya completa los circuitos. Su funcionamiento:

- Segmenta la línea roja en HSV (dos rangos de rojo, porque el rojo está en ambos extremos del canal H) y limpia la máscara con operaciones morfológicas.
- Calcula el centroide de la línea en una franja de la imagen (entre el 28 % y el 58 % de la altura, es decir, mirando algo lejos).
- Con el error entre el centroide y el centro de la imagen, un PD calcula la velocidad angular W, y la velocidad lineal V se ajusta según lo fuerte que sea el giro (frena en curva).
- Si pierde la línea, gira sobre sí mismo hacia el último lado donde la vio.

### Guardar imágenes y CSV

Al código de P2 se le añadió un grabador. En cada iteración se guarda la imagen de la cámara junto con la V y la W que el experto calcula. Decisiones importantes:

- Frecuencia de guardado de 15 Hz, aunque el bucle de control va más rápido. Si se guardara cada iteración se tendrían miles de imágenes casi idénticas.
- Se guarda la imagen limpia: el círculo verde que el siguelíneas dibuja en el centroide se pinta sobre una copia, para que la red nunca vea algo que no existirá en inferencia.
- No se graba cuando el experto no ve la línea: en esos fotogramas el coche gira a ciegas y la etiqueta sería mala.
- Velocidades más moderadas que en la P2, para que el experto sea más estable y la red tenga menos oscilaciones que copiar.

| Parámetro del experto al grabar | Valor |
|---|---|
| Velocidad en recta (máx / mín) | 30 / 22 |
| Velocidad en curva (máx / mín) | 15 / 11 |
| PD en recta (Kp / Kd) | 0,013 / 0,42 |
| PD en curva (Kp / Kd) | 0,026 / 0,62 |
| Límite de W | ±3,2 rad/s |
| Frecuencia de guardado | 15 Hz |

### Ruido en el comando para aprender a recuperarse

El enunciado pide que el coche sea robusto si pierde la línea. Un experto perfecto solo produce imágenes con el coche centrado, y una red entrenada solo con eso no sabría reaccionar al desviarse. Para solucionarlo se inyectan perturbaciones aleatorias en la W que se envía al coche:

- Cada 3 a 8 segundos se suma un empujón de entre 0,8 y 2,0 rad/s (signo aleatorio) durante 0,2 a 0,6 s.
- La etiqueta que se guarda es la limpia del experto, es decir, lo que haría para *corregir*. Así el dataset contiene imágenes del coche descentrado con la corrección adecuada.
- Cada fila del CSV lleva una columna `perturbed` (0 o 1) para poder filtrar o ponderar estos fotogramas después.

### Guardado de datos para el entrenamiento

El código se ejecuta dentro del contenedor Docker de RoboticsAcademy, así que los archivos se escriben dentro del contenedor, en una carpeta `dataset_p6/` con esta estructura:

- `images/`: todas las imágenes `.jpg` originales (640x480), con el circuito y un contador en el nombre.
- `labels.csv`: una fila por imagen con `image, v, w, circuit, perturbed`.

Parar el programa no borra nada, y las sesiones se acumulan en la misma carpeta (la numeración continúa). El CSV se escribe y se vacía en cada línea, así que no se corrompe si se corta de golpe. Para llevar el dataset al ordenador se usa `docker cp` desde una terminal del PC, y después se comprime en un `.zip` y se sube a Google Drive para Colab.

### Variedad del dataset

<img width="1440" height="480" alt="train_resumen_circuitos" src="https://github.com/user-attachments/assets/428200cc-ddef-45be-8a80-165d41565957" />

*Izquierda: número de imágenes por circuito y sentido. Derecha: porcentaje de fotogramas perturbados.*

Se grabaron 6 sesiones (3 circuitos x 2 sentidos), con arranques desde distintas posiciones y orientaciones respecto a la línea. El circuito simple no se grabó: queda reservado para evaluar.

El dataset final tiene 29.599 imágenes: Montreal aporta unas 6.600 por sentido, Nürburgring unas 4.600 y Montmeló unas 3.500. Los dos sentidos de cada circuito están equilibrados. El porcentaje de fotogramas perturbados es muy parecido en todas las sesiones (entre el 6,3 % y el 7,1 %, un 6,7 % en total), que es lo que cabe esperar de un ruido aleatorio con intervalos fijos.

---

## Análisis del dataset

Antes de entrenar se analizó el dataset con `histogramas.py`. Esto no es solo descriptivo: justifica las decisiones de balanceo y explica el comportamiento posterior de la red.

### V y W por circuito y sentido

<img width="1200" height="2016" alt="train_hist_por_circuito" src="https://github.com/user-attachments/assets/7086ca30-1b65-4d4a-90c3-fc83419a2687" />
*Cada fila es una sesión: V a la izquierda y W a la derecha.*

- W tiene un pico enorme en torno a 0: la mayor parte del tiempo el coche va casi recto.
- Hay picos en W = ±3,2 en todos los circuitos. Son fotogramas en los que el PD del experto se satura (curvas cerradas o correcciones bruscas del término derivativo).
- V es bimodal: se concentra en dos valores, cerca de 11 y entre 14 y 15. Son exactamente las velocidades mínima y máxima del "modo curva" del experto (11 y 15). Como el experto calcula V a partir de |W| (frena cuando gira fuerte), V no es una variable independiente sino casi una función de W.
- Casi no hay valores de V por encima de 15 (alguno suelto llega a 22-29). El criterio con el que el experto decide si está en curva se activa casi siempre con imágenes de 640x480, así que el experto iba prácticamente siempre en modo curva. **Esto limita la velocidad que podrá alcanzar la red**, porque nunca vio al experto ir rápido.

### Totales

<img width="1200" height="480" alt="train_hist_total" src="https://github.com/user-attachments/assets/37cef12c-a1a6-437d-9b8a-af585955d17b" />
*Distribución de V y W en todo el dataset.*

La W total es simétrica (media prácticamente 0, -0,01 rad/s), lo cual es importante: indica que hay tantos giros a un lado como al otro, gracias a grabar en ambos sentidos. La V media es de 13,2 con una desviación típica de 1,7, es decir, muy poca variación.

### Comparación entre circuitos

<img width="1560" height="480" alt="train_comparacion_densidad" src="https://github.com/user-attachments/assets/a9748889-e034-4de9-b600-97982a1806a0" />
*Mismas distribuciones, superpuestas y normalizadas (densidad) para poder comparar circuitos con distinto número de imágenes.*

Como los circuitos tienen distinta cantidad de imágenes, un histograma de conteos superpuesto no se puede comparar; por eso aquí se normaliza. Se ve que la forma de las distribuciones es parecida en todos, pero Montmeló es el circuito con menos rectas y más curvas cerradas:

| Circuito | % de imágenes casi recto (\|W\| < 0,2) | % de W saturada |
|---|---|---|
| Montmeló antihorario | 31,8 % | 8,1 % |
| Montmeló horario | 28,2 % | 7,7 % |
| Montreal antihorario | 41,7 % | 6,2 % |
| Montreal horario | 39,5 % | 6,4 % |
| Nürburgring antihorario | 43,8 % | 5,7 % |
| Nürburgring horario | 46,0 % | 4,1 % |
| Total | 39,4 % | 6,2 % |

### Balanceo
<img width="1800" height="480" alt="train_hist_balanceo" src="https://github.com/user-attachments/assets/edcd2f36-0361-4cee-99de-a5c6bb9c7965" />
*Izquierda: W del conjunto de train antes de balancear. Centro: después de balancear. Derecha: validación (sin balancear).*

Con casi el 40 % de las imágenes en rectas, una red entrenada tal cual aprendería a ir recto y fallaría en curvas. Por eso se balancea el conjunto de entrenamiento:

- Se divide el rango de W en 21 intervalos y se limita a un máximo de 1.500 imágenes por intervalo.
- El pico central, que dominaba claramente, queda muy recortado y la distribución es mucho más repartida.
- El conjunto de train pasa de 24.164 a 14.953 imágenes.
- La validación no se balancea a propósito: representa la distribución real que verá el coche, con muchas rectas.

---

## Entrenamiento (`P6_entrenamiento.ipynb`)

El entrenamiento se hace en un cuaderno de Google Colab con GPU (T4). Se hizo en Colab porque el ordenador local no tiene tarjeta gráfica: en CPU cada época tardaba del orden de minutos, mientras que con la GPU el entrenamiento completo se reduce a unos pocos minutos. El cuaderno está ordenado en secciones: preparación del entorno, configuración, preprocesado, split, balanceo, carga de imágenes, aumentado, modelo, entrenamiento, curvas de pérdida y exportación a ONNX.

### Preprocesado

Se aplica a cada imagen antes de entrar en la red, y se repite idéntico en el código de control:

- Recorte superior (`CROP_TOP = 0,56`): el horizonte está aproximadamente en la fila 245 de 480 (51 %). Todo lo de encima es cielo y no aporta información. Se usa 0,56 en lugar de 0,52 porque con 0,52 quedaba una franja de césped en el borde superior.
- Redimensionado a 200x66: el tamaño de entrada clásico de PilotNet.
- Formato: BGR, valores de 0 a 255. La normalización (`x/255 - 0,5`) está *dentro* del modelo, de modo que en inferencia no hay que repetirla.

### Separación en train y validación

El 20 % de los datos se reserva para validación, pero por bloques de 150 fotogramas consecutivos (hecho por separado en cada circuito y sentido). Si se separara al azar fotograma a fotograma, la validación contendría imágenes casi idénticas a las de entrenamiento (a 15 Hz, dos fotogramas seguidos son casi la misma foto) y el error de validación sería engañosamente bajo.

### Aumentado de datos

Solo en train, para que la red generalice mejor:

| Técnica | Valor | Para qué |
|---|---|---|
| Brillo y contraste | factor 0,7-1,3 y desplazamiento ±25 | Robustez a cambios de iluminación |
| Ruido gaussiano | σ = 5 | Evitar que dependa de detalles finos de textura |
| Espejo horizontal | 50 % de probabilidad | Duplicar la variedad de curvas |

En el espejo horizontal se invierte el signo de W (si se refleja la imagen, el giro necesario es el contrario) y V no cambia.

### Arquitectura: PilotNet

Red convolucional inspirada en el modelo de NVIDIA para conducción autónoma:

- 5 capas convolucionales (24, 36, 48, 64 y 64 filtros) que extraen rasgos de la imagen.
- Capas densas (100, 50 y 10 neuronas) que mapean esos rasgos a 2 salidas: V y W normalizadas.
- Dropout de 0,3 antes de las capas densas, para reducir el sobreajuste.

### Hiperparámetros y por qué

| Parámetro | Valor | Motivo |
|---|---|---|
| Épocas | 30 | La validación se estabiliza pronto; sobra margen |
| Batch size | 64 | Compromiso entre estabilidad y memoria |
| Optimizador | Adam, lr = 1e-3 | Valor estándar que converge bien en PilotNet |
| Planificador | ReduceLROnPlateau (paciencia 3, factor 0,5) | Reduce el learning rate si la validación se estanca |
| Función de pérdida | MSE | Es un problema de regresión (V y W continuas) |
| `V_MAX` / `W_MAX` | 30 / 3,2 | Normalizar las etiquetas a un rango parecido (≈ [-1, 1]) |
| Selección del modelo | Mejor pérdida de validación | Se guarda el estado de la mejor época, no el de la última |

Se normalizan V y W dividiendo por `V_MAX` y `W_MAX` para que la pérdida trate las dos salidas en la misma escala. Estos dos valores (igual que `CROP_TOP` y el tamaño 200x66) deben ser idénticos en el código de control, o el coche interpretará mal las salidas de la red.

### Evolución del entrenamiento

La pérdida de validación bajó de 0,026 en la primera época a 0,0216 en la mejor época y se estabilizó muy pronto, sin empeorar después (no hay sobreajuste). La pérdida de entrenamiento terminó en torno a 0,040, más alta que la de validación. No es un fallo, y tiene tres causas: el train lleva aumentado y dropout, está balanceado (más curvas, que son más difíciles) y la validación es "limpia" y contiene muchas rectas.

### Exportación

El modelo se exporta a ONNX (`model.onnx`), el único formato que admite RoboticsAcademy. Se usa el exportador clásico de PyTorch por compatibilidad con la versión de `onnxruntime` del ejercicio. Después se sube a Unibotics desde la interfaz web del ejercicio y el código lo localiza con la función `model_path_func`.

---

## Métricas del modelo

Con `histogramas.py` se evalúa `model.onnx` sobre las imágenes del dataset, replicando exactamente el split y el balanceo del entrenamiento. Las métricas de V y W se dan en unidades reales; la fila global normalizada es la misma escala que la pérdida del entrenamiento.

| Conjunto | Variable | MSE | RMSE | MAE | R² |
|---|---|---|---|---|---|
| Validación | V | 0,652 | 0,807 | 0,570 | 0,722 |
| Validación | W | 0,436 | 0,660 | 0,268 | 0,610 |
| Validación | Global (norm.) | 0,0216 | 0,147 | 0,051 | — |
| Train (balanceado, sin aumentado) | V | 1,061 | 1,030 | 0,580 | 0,597 |
| Train (balanceado, sin aumentado) | W | 0,804 | 0,897 | 0,377 | 0,660 |
| Train (balanceado, sin aumentado) | Global (norm.) | 0,0398 | 0,200 | 0,069 | — |

El MSE global de validación (0,0216) coincide con la mejor pérdida de validación del entrenamiento, lo que confirma que el análisis local reproduce el mismo split.

### Interpretación de cifras

- El error en train es mayor que en validación, igual que durante el entrenamiento: el train está balanceado (más curvas difíciles) y la validación tiene muchas rectas fáciles. No indica sobreajuste.
- MAE mucho menor que RMSE en W (0,27 frente a 0,66): la mayoría de errores son pequeños y unos pocos son muy grandes. El RMSE penaliza esos outliers al cuadrado. Los gráficos siguientes lo confirman.
- R² de 0,72 en V y 0,61 en W: la red explica una parte importante de la variación de las etiquetas, pero no toda. Aun así, el R² de la W es modesto por una razón concreta (ver abajo).

### Predicho frente a real

<img width="1320" height="1080" alt="modelo_pred_vs_real" src="https://github.com/user-attachments/assets/3a1adcb1-cd8b-4c33-8e1b-d4610ade0194" />
*Arriba: valor predicho frente al valor real del experto (la línea roja sería una predicción perfecta). Abajo: histograma de los errores.*

- La nube sigue la diagonal en W: para la gran mayoría de imágenes la red reproduce bien lo que haría el experto. Los residuos están muy concentrados en torno a 0.
- Las columnas verticales en W real = ±3,2: cuando el experto satura, la red predice casi cualquier valor entre -3 y 3. Estos son los fotogramas que más empeoran el RMSE y el R². Tiene sentido: esas saturaciones vienen en buena parte del término derivativo del PD del experto, que produce picos que no se pueden deducir de una sola imagen. Es, en la práctica, ruido en las etiquetas. Una red que predice un valor moderado en esas imágenes se está comportando de forma sensata.
- En V pasa algo parecido en V real = 11: es el mínimo del experto, que se alcanza cuando |W| es grande. Como depende de ese pico de W, la red no lo puede acertar siempre.
- La V predicha casi nunca supera ~14,6, aunque el experto llega a 15. La red tiende a quedarse en la parte media del rango y, como el experto casi no tenía muestras rápidas, no aprendió a ir deprisa. Esto condiciona el tiempo de vuelta.

### Validación por circuito

| Circuito | MSE global (norm.) | R² de V | R² de W |
|---|---|---|---|
| Montmeló antihorario | 0,0260 | 0,781 | 0,628 |
| Montmeló horario | 0,0240 | 0,786 | 0,543 |
| Montreal antihorario | 0,0250 | 0,657 | 0,491 |
| Montreal horario | 0,0270 | 0,618 | 0,542 |
| Nürburgring antihorario | 0,0156 | 0,759 | 0,697 |
| Nürburgring horario | 0,0112 | 0,787 | 0,765 |

Las métricas son parecidas entre circuitos, sin ninguno que se desmarque de forma preocupante, lo que indica que la red no está especializada en uno solo. Nürburgring es donde mejor predice (menor error global y mayor R² de W), y es también el circuito con más rectas y menos saturación de W, lo que posiblemente da etiquetas más "limpias". El R² de W más bajo es el de Montreal antihorario (0,49).

---

## Código de control (`e2e_control.py`)

Es la aplicación final que se ejecuta en Unibotics y conduce el coche con la red. En cada iteración:

1. Obtiene la imagen de la cámara.
2. Le aplica el mismo preprocesado que en el entrenamiento (recorte, 200x66, BGR en float32).
3. Ejecuta la inferencia con `onnxruntime` (en CPU, suficiente para un modelo tan pequeño).
4. Desnormaliza las salidas multiplicando por `V_MAX` y `W_MAX`.
5. Envía V y W al coche.

Ajustes de conducción propios del código de control (no dependen del entrenamiento):

| Ajuste | Qué hace | Valor final |
|---|---|---|
| `ALPHA_W` | Suavizado exponencial de W para reducir oscilaciones (1 = sin suavizar) | _(completar)_ |
| `SPEED_GAIN` | Multiplica la V predicha para ir más rápido | _(completar)_ |
| V en función de W | Alternativa: V alta en recta y baja en curva según el giro suavizado | _(completar: sí / no)_ |

El suavizado de W es importante: como la red copia al experto y el experto satura a veces, sin filtrar el coche podría dar volantazos.

### Registro para el test

Durante las pruebas el código guarda en cada iteración un CSV (`test_log_*.csv`) con el tiempo, V, W y la desviación respecto a la línea roja en píxeles. Esta desviación se calcula con una máscara de rojo independiente de la red, sobre la franja cercana al coche (el 30 % inferior de la imagen), como la distancia entre el centroide de la línea y el centro de la imagen. Un valor 0 significa coche perfectamente centrado; si no se ve la línea, se guarda como vacío. Estos CSV se grabaron sin grabar la pantalla, para que el rendimiento de la simulación no se viera afectado.

---

## Resultados en los cuatro circuitos

Se probó el modelo en el circuito simple (el de evaluación, que la red nunca vio) y también en Montreal, Montmeló y Nürburgring.

| Métrica | Significado |
|---|---|
| Tiempo de vuelta | Tiempo en dar una vuelta completa (cronómetro) |
| V media | Velocidad lineal media |
| \|W\| media y suavidad (`mean\|dW\|`) | Cuánto gira y cuánto cambia el giro de una iteración a otra; menos es menos oscilación |
| Error medio, RMSE, p95 y máximo (px) | Desviación respecto a la línea roja |
| % línea perdida | Fracción de fotogramas en los que no se veía la línea |
| % \|err\| < 30 px y < 60 px | Fracción del tiempo que el coche va bien centrado |

### Tabla de resultados

| Circuito | Vuelta completa | Tiempo (s) | V media | Error medio (px) | RMSE (px) | Error p95 (px) | Error máx. (px) | % línea perdida | % \|err\| < 30 px | % \|err\| < 60 px |
|---|---|---|---|---|---|---|---|---|---|---|
| Simple (test) | _(sí/no)_ | 61,9 | 13,13 | 75,1 | 101,9 | 239,0 | 317,5 | 0,2 | 21,4 | 61,4 |
| Montreal | _(sí/no)_ | 266,2 | 14,13 | 63,0 | 81,2 | 168,3 | 309,4 | 20,6 | 29,3 | 55,6 |
| Montmeló | _(sí/no)_ | 165,5 | 14,51 | 60,2 | 84,1 | 200,3 | 318,3 | 28,9 | 32,2 | 72,6 |
| Nürburgring | _(sí/no)_ | 164,7 | 13,50 | 57,0 | 80,0 | 196,3 | 269,3 | 9,2 | 35,9 | 75,4 |

| Circuito | V media | V desv. | V máx. | \|W\| media | W desv. | Suavidad (mean \|dW\|) |
|---|---|---|---|---|---|---|
| Simple (test) | 13,13 | 1,29 | 15,09 | 0,70 | 1,04 | 0,049 |
| Montreal | 14,13 | 1,90 | 18,36 | 0,47 | 0,62 | 0,048 |
| Montmeló | 14,51 | 2,37 | 18,50 | 0,59 | 0,75 | 0,032 |
| Nürburgring | 13,50 | 1,79 | 18,39 | 0,62 | 0,99 | 0,025 |

### Gráficas del test

<img width="1440" height="960" alt="test_serie_montmelo" src="https://github.com/user-attachments/assets/ec45c890-10ea-4237-b58e-d5df8030b22b" />

<img width="1440" height="960" alt="test_serie_montreal" src="https://github.com/user-attachments/assets/27774a2a-8257-411d-a4cf-0ffd3a718420" />

<img width="1440" height="960" alt="test_serie_nurburgring" src="https://github.com/user-attachments/assets/de335639-d282-415c-919f-3eecbe513ee2" />

<img width="1440" height="960" alt="test_serie_simple" src="https://github.com/user-attachments/assets/ceef53a3-c9ac-4d40-89c5-41fe7c5f2827" />


<img width="1560" height="480" alt="train_comparacion_densidad" src="https://github.com/user-attachments/assets/98220b00-357a-4e3c-b3a9-0903c64bb3b6" />

### Análisis

Aspectos que explican los resultados y que conviene comentar con los números de la tabla:

- El circuito simple es un test de generalización real: la red nunca lo vio en el entrenamiento, ni siquiera con otro sentido. Si lo completa, demuestra que ha aprendido a seguir la línea y no a memorizar circuitos.
- La velocidad está limitada por el dataset. Como el experto iba casi siempre en modo curva (V entre 11 y 15), la red no ha visto velocidades altas y su V predicha casi no pasa de 14,6. Por eso el tiempo de vuelta no puede ser muy bajo salvo que se aumente la V con `SPEED_GAIN`, a costa de más riesgo de salirse.
- Montmeló es el circuito con más curvas cerradas del dataset (solo el 28-32 % de imágenes casi rectas y más saturación de W), así que es el más exigente.
- La oscilación viene de dos fuentes: el propio experto (el PD satura y oscila) y las etiquetas ruidosas descritas en la sección 5. El filtro de W en el control la reduce, pero también retrasa un poco la respuesta en las curvas.
- La recuperación al perder la línea depende de los fotogramas perturbados del dataset (un 6,7 % del total). La columna `% línea perdida` y las gráficas de desviación muestran cuánto y cómo se aleja el coche en las curvas.

---

## Vídeos

### Circuito simple (vuelta completa)

https://github.com/user-attachments/assets/998cfff4-6d8e-40e5-b327-47da2aeef892

Modelo entrenado en el circuito simple, de principio a fin.

### Fragmentos de los otros tres circuitos

Los vídeos de Montreal, Montmeló y Nürburgring son fragmentos cortos y no vueltas completas. El ordenador no tiene tarjeta gráfica y grabar la pantalla mientras corre la simulación hace que todo vaya muy lento. Por eso los datos de los CSV se registraron sin grabar la pantalla, con la simulación a su rendimiento normal, y son los que deben tomarse como referencia para el tiempo y la desviación. Los vídeos sirven solo para ver el comportamiento visual del coche.


https://github.com/user-attachments/assets/5bbe82aa-63f7-45bb-847f-bbef1fd177e3



## Limitaciones y posibles mejoras

- Velocidad baja heredada del experto. El umbral con el que el experto decide si está en curva se activa casi siempre; subirlo y grabar un experto más rápido en recta daría una red más veloz.
- Etiquetas ruidosas por el PD del experto. Suavizar la W del experto antes de guardarla produciría una red con menos oscilaciones.
- Experto algo "miope". El centroide se calcula a media distancia, por lo que corta curvas; una franja más cercana mantendría el coche más centrado, a costa de reaccionar más tarde.
- Más recuperación. Aumentar la frecuencia del ruido en la grabación daría más fotogramas de corrección.
- Pérdida ponderada. Dar más peso a los fotogramas perturbados o a las curvas en la función de pérdida.

---

## Conclusiones

Se ha construido el pipeline completo de Behavior Cloning: grabación con un experto propio (el siguelíneas de la P2 con un grabador y ruido de recuperación), análisis y balanceo del dataset, entrenamiento de PilotNet en Colab y control en Unibotics con el modelo exportado a ONNX. Las métricas de validación (MSE global normalizado de 0,0216, R² de 0,72 en V y 0,61 en W) muestran que la red imita bien al experto, y los análisis de residuos explican dónde falla: en los picos de saturación del PD, que son ruido y no se pueden predecir desde una única imagen. La lección principal es que **la calidad de la red está acotada por la calidad del experto y del dataset**: la velocidad y las oscilaciones del experto se trasladan directamente a la red.

---

## Anexo: archivos

| Archivo | Descripción |
|---|---|
| `datasets.py` | Grabación del dataset en Unibotics |
| `P6_entrenamiento.ipynb` | Entrenamiento y exportación a ONNX en Colab |
| `model.onnx` | Modelo entrenado |
| `e2e_control.py` | Código de control con la red, en Unibotics |
| `histogramas.py` | Análisis del dataset, métricas del modelo y del test |