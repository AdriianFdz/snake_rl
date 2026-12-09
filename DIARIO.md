# Diario de iteraciones · REINFORCE en el Snake

Nombre: Xabier Urrutia, Adrián Fernández, Erik Coruña y Hugo Rey

Uso de asistentes de IA (para qué y en qué partes): Hemos usado Claude (Anthropic) para entender el código y los conceptos de RL y preparar el entorno, revisar los TODO 1–5 y escribir su código, analizar los resultados de los logs y redactar borradores del diario, que revisábamos antes de usarlos. Las decisiones, las propuestas de ideas, las predicciones finales y lo que observamos al ver jugar al agente son de autoria propia.

## Reglas

- Cada iteración cambia **una sola cosa** respecto a otra anterior: la observación, la recompensa, un hiperparámetro, el baseline…
- La ficha se rellena **antes de lanzar** hasta la predicción incluida. El resultado y la decisión se escriben después. Haced un commit al terminar cada iteración.
- Lanzad cada iteración con `--tag itNN_nombre`, para que tenga su propia carpeta en `logs/lab_3_3`.
- **Explorar barato**: 2 semillas y 100 000 pasos. **Confirmar caro**: solo las 2–3 configuraciones finales, con 5 semillas y 200 000 pasos.
- Una iteración que no mejora, bien analizada, vale lo mismo que una que mejora.

Iteraciones obligatorias (en el orden que queráis, salvo la primera):

1. REINFORCE con la observación original (punto de partida).
2. Al menos una observación propia.
3. Una ablación: quitar un rasgo de vuestra observación y medir cuánto aporta.
4. Con y sin baseline (confirmado con 5 semillas).
5. Comparación con A2C y PPO con vuestro diseño final (5 semillas).

## Tabla resumen

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it01_original | REINFORCE | original | sparse | 2 | 100.065 | 0,31 | [0,30, 0,32] | 0,31 | 100 % | 0 % | 0 % | punto de partida |
| it02_obs_propia | REINFORCE | custom | sparse | 2 | 100.048 | 15,61 | [15,48, 15,73] | 15,61 | 0 % | 100 % | 0 % | obs |
| it03_casillas_libres | REINFORCE | custom | sparse | 2 | 100.034 | 8,08 | [0,20, 15,97] | 8,08 | 50 % | 50 % | 0 % | código de la observación |
| it04_baseline | REINFORCE + baseline | custom | sparse | 2 | 100.020 | 14,40 | [13,10, 15,70] | 14,40 | 2 % | 98 % | 0 % | baseline, código de la observación |
| it05_ablacion_sin_direccion | REINFORCE | custom | sparse | 2 | 100.862 | 19,59 | [18,77, 20,42] | 19,59 | 1 % | 99 % | 0 % | baseline, código de la observación |
| it06_final | REINFORCE | custom | sparse | 5 | 200.180 | 20,25 | [19,34, 21,15] | 20,29 | 0 % | 100 % | 0 % | pasos |
| it07_final_baseline | REINFORCE + baseline | custom | sparse | 5 | 200.019 | 18,14 | [16,27, 20,01] | 18,14 | 0 % | 100 % | 0 % | baseline |
| it08_ref_a2c | A2C | custom | sparse | 5 | 200.000 | 21,69 | [20,28, 22,74] | 22,16 | 0 % | 100 % | 0 % | algoritmo |
| it08_ref_ppo | PPO | custom | sparse | 5 | 200.704 | 23,33 | [20,54, 25,29] | 24,19 | 0 % | 100 % | 0 % | algoritmo |
| it09_ventana_5x5 | REINFORCE | custom | sparse | 2 | 100.348 | 2,99 | [0,25, 5,73] | 2,99 | 0 % | 0 % | 100 % | algoritmo, código de la observación, pasos |
| it10_recompensa_propia | REINFORCE | custom | custom | 2 | 100.900 | 1,33 | [1,23, 1,42] | 1,33 | 1 % | 4 % | 95 % | recompensa |
| it11_recompensa_obs8 | REINFORCE | custom | custom | 2 | 100.494 | 15,25 | [12,23, 18,27] | 15,25 | 0 % | 84 % | 16 % | código de la observación |
| it12_confirmacion | REINFORCE | custom | custom | 5 | 200.380 | 19,19 | [16,57, 21,81] | 19,18 | 0 % | 100 % | 0 % | pasos |

Manzanas: media de las últimas 3 evaluaciones de cada semilla. Pared/Cuerpo/Hambre: cómo acabaron esas partidas. Las filas con 2 semillas son exploración; las conclusiones van con 5.

La última columna la genera diario.py comparando cada fila con la de encima, pero algunas iteraciones parten de otra anterior. it04 parte de la it02 (solo añade el baseline, porque la it03 se descartó). it05 también parte de la it02 (solo quita la dirección, sin baseline). it09 parte de la it05 (solo cambia la observación por la ventana 5 × 5; la fila de encima es PPO). En las demás, la referencia es la fila anterior. Cada iteración cambia una sola variable respecto a su referencia, como se explica en su ficha.

**Cadena de diagnóstico:** En cada paso miramos cómo acababan las partidas y vimos jugar al agente para decidir qué cambiar:

- it01: el 100 % acaba contra la pared, porque la observación original no ve el peligro → it02 añade el peligro y la manzana (de 0,31 a 15,61 manzanas, 0 % pared).
- it02–it08: el cuello de botella pasa a ser el cuerpo (98–100 %), y ni el baseline, ni más pasos, ni A2C/PPO lo cambian → el límite es la observación, no el algoritmo.
- it09: atacamos el cuerpo con la ventana 5 × 5 y las muertes por cuerpo bajan del 99 % al 0 %. Pero aparece un nuevo cuello de botella, el hambre (100 %): al verla jugar, la serpiente recorre el tablero sin ir a por la manzana.
- it10–it12: atacamos el hambre con la recompensa propia. Con la observación de 8 valores llega al mismo techo que sparse → el límite vuelve a ser el cuerpo.

---

## Iteración 1 · `it01_original`

**Hipótesis.** Creemos que el agente va a aprender muy poco porque la observación original no le dice dónde están las paredes. Solo ve la posición de la cabeza, a qué distancia está la manzana, su longitud y sus últimas 30 acciones. Para no chocar tendría que deducir él solo, a partir de su posición, cuándo tiene una pared delante, y eso es difícil para una red pequeña en 100 000 pasos.

**Cambio.** Ninguno: es el punto de partida.

    python lab_3_3_reinforce.py --obs original --reward sparse --seeds 0,1 --steps 100000 --tag it01_original

**Predicción** (antes de lanzar). Esperamos casi 0 manzanas por partida, como mucho 1. Creemos que casi todas las partidas acabarán contra la pared y casi ninguna por hambre. El motivo es que el agente no ve la pared en la observación, así que chocará con ella mucho antes de llegar a los 144 pasos sin comer.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it01_original | REINFORCE | original | sparse | 2 | 100.065 | 0,31 | [0,30, 0,32] | 0,31 | 100 % | 0 % | 0 % | punto de partida |

Acertamos: casi no come (0,31 manzanas) y el 100 % de las partidas acaban contra la pared. Al verlo jugar, la serpiente gira todo el rato haciendo cuadrados en vez de ir a por la manzana, y en algún momento se sale del cuadrado y choca contra la pared. En 3 partidas comió 0, 2 y 1 manzanas, y las tres acabaron en la pared.

**Decisión.** Se queda como punto de partida. Como todas las partidas acaban contra la pared, el agente no está viendo el peligro. En la siguiente iteración cambiamos solo la observación por la nuestra (`--obs custom`), que le dice si moverse en cada dirección es mortal.

---

## Iteración 2 · `it02_obs_propia`

**Hipótesis.** En la it01 el agente acababa el 100 % de las partidas contra la pared y giraba en cuadrados sin ir a por la manzana. Creemos que es porque la observación original no le dice ni dónde está el peligro ni hacia dónde queda la manzana. Si se lo damos directamente, debería aprender a esquivar la pared y a ir a por la manzana.

**Cambio.** Solo la observación: pasamos de la original a la nuestra (`--obs custom`). La recompensa sigue siendo `sparse`. Nuestra observación tiene 12 valores (0 o 1):
- Peligro en cada una de las 4 direcciones: 1 si moverse ahí es chocar con la pared o con el cuerpo, 0 si no. Este rasgo lo calculamos nosotros a partir del estado del juego.
- Dónde está la manzana respecto a la cabeza: a la izquierda, a la derecha, abajo o arriba.
- Dirección actual de la serpiente.

    ```
    python lab_3_3_reinforce.py --obs custom --reward sparse --seeds 0,1 --steps 100000 --tag it02_obs_propia
    ```

**Predicción** (antes de lanzar). Esperamos bastantes más manzanas que en la it01, unas 5–10 por partida. Creemos que casi no morirá contra la pared, porque ahora la ve. En cambio, aumentarán las muertes por cuerpo: al crecer, la serpiente se encerrará a sí misma, porque solo ve la casilla de al lado y no sabe si se está metiendo en un callejón sin salida.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it02_obs_propia | REINFORCE | custom | sparse | 2 | 100.048 | 15,61 | [15,48, 15,73] | 15,61 | 0 % | 100 % | 0 % | obs |

Mejora mucho más de lo que esperábamos: de 0,31 a 15,61 manzanas (predijimos 5–10). Acertamos en cómo acaban las partidas: ya no choca nunca con la pared y el 100 % de las partidas acaban contra su propio cuerpo. Las dos semillas se estancan en unas 15–16 manzanas a partir de los 50 000 pasos. Al verlo jugar comió 27, 12 y 10 manzanas, y las tres partidas acabaron por cuerpo. En dos de ellas la serpiente se enroscó sobre sí misma hasta quedarse encerrada sin salida.

**Decisión.** Nos quedamos con nuestra observación. Ahora el límite es el cuerpo: como solo ve la casilla de al lado, cuando la serpiente es larga se mete en zonas cerradas y se encierra. En la siguiente iteración añadimos un rasgo que le dé información sobre el espacio libre alrededor, para que pueda evitar encerrarse.

---

## Iteración 3 · `it03_casillas_libres`

**Hipótesis.** En la it02 el 100 % de las partidas acababan contra el cuerpo, y al verlo jugar la serpiente se enroscaba sobre sí misma hasta quedarse encerrada. Creemos que es porque solo ve si la casilla de al lado está libre, pero no cuánto espacio tiene en cada dirección. Si sabe cuánto espacio libre hay, podrá evitar meterse en zonas cerradas.

**Cambio.** Solo la observación: añadimos 4 valores con las casillas libres en línea recta en cada dirección, hasta la primera pared o trozo de cuerpo (normalizado entre 0 y 1). La observación pasa de 12 a 16 valores. Es un rasgo calculado: contamos casillas vacías en línea recta. Solo describe el estado, no le dice al agente qué hacer.

    python lab_3_3_reinforce.py --obs custom --reward sparse --seeds 0,1 --steps 100000 --tag it03_casillas_libres

**Predicción** (antes de lanzar). Esperamos una mejora pequeña, unas 18–20 manzanas. Las partidas seguirán acabando sobre todo por cuerpo, pero la serpiente debería encerrarse algo más tarde. No creemos que lo solucione del todo, porque en línea recta no se ven los huecos cerrados que quedan a los lados.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it03_casillas_libres | REINFORCE | custom | sparse | 2 | 100.034 | 8,08 | [0,20, 15,97] | 8,08 | 50 % | 50 % | 0 % | código de la observación |

No se cumple la predicción: la media baja a 8,08, pero es engañosa: la semilla 0 llega a unas 16–20 manzanas y sigue muriendo por cuerpo, como en la it02, mientras que la semilla 1 se atasca desde el principio en 0,2 manzanas y siempre choca contra la pared. Por eso el intervalo es tan grande. Al verlo jugar, la serpiente sigue sin tener en cuenta su cuerpo cuando crece: va directa a la manzana como si el camino estuviera libre y acaba chocándose con su propio cuerpo.

**Decisión.** Descartamos las casillas libres: en la semilla que aprende no hay una mejora clara frente a la it02, la otra semilla no aprende nada, y al verla jugar sigue encerrándose con su cuerpo porque en línea recta no ve los huecos cerrados. Volvemos a la observación de la it02. Además, que una semilla se atasque nos hace pensar que REINFORCE tiene mucha varianza, así que en la siguiente iteración probamos el baseline.

## Iteración 4 · `it04_baseline`

**Hipótesis.** En la it03 una de las dos semillas se quedó atascada desde el principio y no aprendió nada. Creemos que es porque REINFORCE tiene mucha varianza: cada partida da un retorno muy distinto y el gradiente es muy ruidoso. Con un baseline (una red que aprende cuánto se espera ganar desde cada estado), el agente solo refuerza las acciones que salen mejor de lo esperado, así que el aprendizaje debería ser más estable.

**Cambio.** Solo el baseline (`--baseline`), respecto a la it02 (misma observación de 12 valores y recompensa `sparse`). Como la it03 se descartó, comparamos con la it02 y no con la it03.

    python lab_3_3_reinforce.py --obs custom --reward sparse --baseline --seeds 0,1 --steps 100000 --tag it04_baseline

**Predicción** (antes de lanzar). Esperamos más o menos las mismas manzanas que en la it02 (unas 15–17), pero con las dos semillas más parecidas y aprendiendo algo más rápido. Las partidas seguirán acabando casi todas por cuerpo, porque el baseline no le da más información sobre su cuerpo.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it04_baseline | REINFORCE + baseline | custom | sparse | 2 | 100.020 | 14,40 | [13,10, 15,70] | 14,40 | 2 % | 98 % | 0 % | baseline, código de la observación |

La predicción se cumple solo en parte. Come más o menos lo mismo que en la it02 (14,40 frente a 15,61) y los intervalos se solapan, así que no hay una diferencia clara. Las semillas no salen más parecidas que en la it02, pero sí aprende algo más rápido al principio: a los 25 000 pasos la semilla 0 ya come 14,4 manzanas (en la it02, 7,9). Las partidas siguen acabando casi todas por cuerpo. Al verlo jugar comió 20, 12 y 15 manzanas, y las tres acabaron por cuerpo.

En "Cambia" sale también "código de la observación" porque la fila anterior es la it03, que descartamos. Respecto a la it02, el único cambio es el baseline.

**Decisión.** Con 2 semillas no podemos decir si el baseline ayuda o no. Lo dejamos para la confirmación con 5 semillas, donde compararemos con y sin baseline. Creemos que el efecto es pequeño porque sin baseline ya normalizamos los retornos (les restamos la media), que es como un baseline sencillo. En la siguiente iteración hacemos la ablación de nuestra observación, sin baseline, para medir cuánto aporta cada rasgo.

## Iteración 5 · `it05_ablacion_sin_direccion`

**Hipótesis.** Queremos medir cuánto aporta cada rasgo de nuestra observación. Creemos que la dirección actual aporta poco, porque el rasgo de peligro ya marca como peligrosa la casilla de detrás (el cuello), así que el agente ya sabe hacia dónde no puede ir.

**Cambio.** Solo la observación, respecto a la it02: quitamos los 4 valores de la dirección actual. Nos quedamos con el peligro y la posición de la manzana (8 valores). Sin baseline, como en la it02.

    python lab_3_3_reinforce.py --obs custom --reward sparse --seeds 0,1 --steps 100000 --tag it05_ablacion_sin_direccion

**Predicción** (antes de lanzar). Esperamos más o menos las mismas manzanas que en la it02 (unas 14–16) y que las partidas sigan acabando casi todas por cuerpo. Si baja mucho, querrá decir que la dirección sí le ayuda a planear los giros.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it05_ablacion_sin_direccion | REINFORCE | custom | sparse | 2 | 100.862 | 19,59 | [18,77, 20,42] | 19,59 | 1 % | 99 % | 0 % | baseline, código de la observación |

No se cumple la predicción: esperábamos lo mismo que en la it02 y ha mejorado, de 15,61 a 19,59 manzanas, sin que los intervalos se solapen. Al principio aprende más lento (a los 25 000 pasos come solo 0,2–0,3 manzanas, frente a 7,9–12,9 en la it02), pero después llega más alto: a los 50 000 pasos ya come 20–21 manzanas. Las partidas siguen acabando casi todas por cuerpo. Al verlo jugar comió 14, 12 y 24 manzanas, y las tres acabaron por cuerpo.

En «Cambia» sale «baseline» porque la fila anterior es la it04. Respecto a la it02, el único cambio es quitar la dirección.

**Decisión.** La dirección actual no aporta: es redundante, porque el rasgo de peligro ya marca el cuello como peligroso, y con menos entradas la red aprende mejor. Nos quedamos con la observación sin dirección (8 valores) como diseño final. Como es un resultado con solo 2 semillas, lo confirmamos con 5 semillas y 200 000 pasos, con y sin baseline, y lo comparamos con A2C y PPO.

## Iteración 6 · `it06_final`

**Hipótesis.** En la it05, la observación sin dirección (8 valores) llegó a 20,77 manzanas, pero solo con 2 semillas y 100 000 pasos. Creemos que la mejora es real y no suerte, y que con más pasos el agente puede mejorar algo más, aunque en la it05 ya se estancaba a partir de los 50 000 pasos.

**Cambio.** Solo el presupuesto, para confirmar: el mismo diseño que la it05, pero con 5 semillas y 200 000 pasos. Sin baseline.

    python lab_3_3_reinforce.py --obs custom --reward sparse --seeds 0-4 --steps 200000 --tag it06_final

**Predicción** (antes de lanzar). Esperamos unas 20–23 manzanas, parecido a la it05 o un poco más, y que casi todas las partidas sigan acabando por cuerpo, porque el diseño no le da más información sobre su cuerpo. Con 5 semillas el intervalo debería ser fiable. Puede que alguna semilla se atasque, como pasó en la it03, y eso bajaría la media.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it06_final | REINFORCE | custom | sparse | 5 | 200.180 | 20,25 | [19,34, 21,15] | 20,29 | 0 % | 100 % | 0 % | pasos |

La predicción se cumple: 20,25 manzanas, dentro de lo que esperábamos (20–23), y el 100 % de las partidas acaban por cuerpo. Ninguna semilla se atasca: todas terminan entre 17 y 23 manzanas (22,3 · 20,7 · 17,8 · 18,4 · 21,9). Duplicar los pasos apenas mejora: casi todas las semillas llegan a unas 17–21 manzanas hacia los 50 000 pasos y a partir de ahí se quedan en 18–22. La semilla 2 es la más lenta (11,9 a los 50 000 pasos), pero alcanza a las demás. Al verlo jugar comió 23, 21 y 14 manzanas, y las tres partidas acabaron por cuerpo.

**Decisión.** Confirmamos nuestro diseño final: unas 20 manzanas por partida con 5 semillas. Como se estanca aunque entrene el doble, el límite no es el tiempo de entrenamiento sino la observación: no tiene información sobre su cuerpo más allá de la casilla de al lado. En la siguiente iteración confirmamos el mismo diseño con baseline, para comparar con y sin baseline con 5 semillas.

## Iteración 7 · `it07_final_baseline`

**Hipótesis.** En la it04, con 2 semillas, el baseline no mejoró de forma clara. Creemos que el efecto es pequeño porque sin baseline ya normalizamos los retornos (les restamos la media), que es como un baseline sencillo. Con 5 semillas queremos comprobar si de verdad hay diferencia.

**Cambio.** Solo el baseline (`--baseline`), respecto a la it06: el mismo diseño, 5 semillas y 200 000 pasos.

    python lab_3_3_reinforce.py --obs custom --reward sparse --baseline --seeds 0-4 --steps 200000 --tag it07_final_baseline

**Predicción** (antes de lanzar). Esperamos más o menos las mismas manzanas que en la it06 (unas 18–21), con intervalos que se solapan, y quizá algo más rápido al principio, como pasó en la it04. Las partidas seguirán acabando casi todas por cuerpo.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it07_final_baseline | REINFORCE + baseline | custom | sparse | 5 | 200.019 | 18,14 | [16,27, 20,01] | 18,14 | 0 % | 100 % | 0 % | baseline |

La predicción se cumple: Al final come algo menos que sin baseline (18,14 frente a 20,25), pero los intervalos se solapan, así que no hay una diferencia clara en el resultado final. Donde sí se nota es al principio: con baseline, 4 de las 5 semillas ya comen entre 12 y 18 manzanas a los 25 000 pasos, mientras que sin baseline solo lo conseguía 1 de 5. Las partidas siguen acabando el 100% por cuerpo. Al verlo jugar (`--watch` con la semilla 0) comió 25, 20 y 26 manzanas, y las tres acabaron por cuerpo.

**Decisión.** Nos quedamos con la versión sin baseline (it06) como diseño final. Con baseline aprende antes (a los 25 000 pasos, 4 de 5 semillas ya comen 12–18 manzanas, frente a 1 de 5 sin baseline), pero al final come algo menos (18,14 frente a 20,25) y los intervalos se solapan, así que no aporta una mejora clara. Creemos que el efecto es pequeño por lo que suponíamos en la hipótesis: al normalizar los retornos ya restamos la media, que funciona como un baseline sencillo. Las dos versiones se estancan en un techo parecido, unas 18–20 manzanas, con el 100 % de las partidas acabando por cuerpo, y en la it06 duplicar los pasos tampoco lo mejoró. Por eso creemos que el límite es la observación, que no tiene información sobre el cuerpo más allá de la casilla de al lado, y no el algoritmo. En la siguiente iteración lo comprobamos comparando con A2C y PPO con el mismo diseño: si también se quedan en unas 20 manzanas, el límite es la observación.

## Iteración 8 · `it08_ref`

**Hipótesis.** En la it06 y la it07 REINFORCE se estanca en unas 18–20 manzanas con y sin baseline, y siempre muere por cuerpo. Creemos que el límite es la observación y no el algoritmo: si es así, A2C y PPO con el mismo diseño también se quedarán en un número parecido.

**Cambio.** Solo el algoritmo: A2C y PPO de Stable-Baselines3, con sus hiperparámetros por defecto, el mismo diseño (observación de 8 valores, recompensa `sparse`), 5 semillas y 200 000 pasos.

    python lab_3_3_referencia_sb3.py --obs custom --reward sparse --seeds 0-4 --steps 200000 --tag it08_ref

**Predicción** (antes de lanzar). Esperamos que PPO llegue a unas 19–22 manzanas, parecido a REINFORCE, y que A2C se quede algo por debajo (unas 15–19), porque con los valores por defecto actualiza con muy pocos pasos y suele ser más inestable. En los dos casos las partidas seguirán acabando casi todas por cuerpo.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it08_ref_a2c | A2C | custom | sparse | 5 | 200.000 | 21,69 | [20,28, 22,74] | 22,16 | 0 % | 100 % | 0 % | algoritmo |
| it08_ref_ppo | PPO | custom | sparse | 5 | 200.704 | 23,33 | [20,54, 25,29] | 24,19 | 0 % | 100 % | 0 % | algoritmo |

La predicción se cumple solo en parte: Acertamos en que las partidas siguen acabando el 100 % por cuerpo, pero los dos algoritmos comen más de lo que esperábamos. PPO llega a 23,33 manzanas frente a las 20,25 de REINFORCE (it06); los intervalos se solapan solo un poco ([20,54, 25,29] frente a [19,34, 21,15]) y el IQM es claramente mayor (24,19 frente a 20,29). Además aprende muy rápido: a los 25 000 pasos todas sus semillas ya comen entre 19 y 26 manzanas, cuando REINFORCE sin baseline solo lo conseguía en 1 de 5. Su intervalo es ancho porque la semilla 2 baja al final de 24 a 18 manzanas. A2C no queda por debajo de REINFORCE, como predijimos, sino algo por encima (21,69), aunque los intervalos se solapan. A2C aprende más despacio que PPO (11–14 manzanas a los 25 000 pasos), pero sus curvas siguen subiendo al final: tres semillas pasan de unas 19–20 a 22–23 manzanas en los últimos 50 000 pasos. Este script no guarda los modelos, así que no hemos podido verlo jugar con `--watch`.

**Decisión.** La hipótesis se cumple solo en parte. El algoritmo sí importa algo: con el mismo diseño, PPO come unas 3 manzanas más que REINFORCE y aprende mucho antes. Creemos que es porque reutiliza cada partida en varias actualizaciones, limita cuánto cambia la política en cada paso y usa un crítico para reducir la varianza. Pero el límite principal sigue siendo la observación: con los tres algoritmos el 100 % de las partidas acaban por cuerpo, porque el agente solo ve la casilla de al lado y no puede saber que se está encerrando. Para mejorar de verdad, el siguiente cambio tendría que darle a la observación más información sobre su cuerpo, no cambiar de algoritmo.

## Iteración 9 · `it09_ventana_5x5`

**Hipótesis.** En la it06, la it07 y la it08 el 100 % de las partidas acaban por cuerpo, con los tres algoritmos. Creemos que el límite es la observación: el agente solo ve si las 4 casillas pegadas a la cabeza están ocupadas, así que no ve los huecos que se están cerrando a su alrededor hasta que ya está dentro. En la it03 las casillas libres en línea recta no ayudaron, porque no veían los huecos laterales. Si le damos una vista de lo que hay alrededor de la cabeza, incluidas las diagonales, debería poder evitar meterse en zonas cerradas.

**Cambio.** Solo la observación, respecto a la it05: añadimos 20 valores con las casillas ocupadas (pared o cuerpo) en una ventana de 5 × 5 centrada en la cabeza. Quitamos la cabeza y sus 4 vecinas, porque ya están en el rasgo de peligro. La observación pasa de 8 a 28 valores. Partimos de la it05 porque es nuestro diseño final con el presupuesto de exploración: como es una observación nueva, exploramos barato (2 semillas y 100 000 pasos), y la it06 tiene el mismo diseño pero con el presupuesto de confirmación. No partimos de la it07 porque en ella decidimos quedarnos sin baseline. No partimos de la it08 porque A2C y PPO son algoritmos de la librería Stable-Baselines3 que usamos solo para comparar: el agente que estamos mejorando es nuestro REINFORCE.

    python lab_3_3_reinforce.py --obs custom --reward sparse --seeds 0,1 --steps 100000 --tag it09_ventana_5x5

**Predicción** (antes de lanzar). Esperamos una mejora moderada respecto a la it05 (19,59), unas 21–25 manzanas, y que baje algo el porcentaje de muertes por cuerpo, aunque seguirá siendo la causa principal: la ventana solo ve 2 casillas alrededor, y cuando la serpiente es larga puede encerrarse en zonas más grandes. Como la red tiene más entradas (28 en vez de 8), puede que tarde algo más en aprender al principio.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it09_ventana_5x5 | REINFORCE | custom | sparse | 2 | 100.348 | 2,99 | [0,25, 5,73] | 2,99 | 0 % | 0 % | 100 % | algoritmo, código de la observación, pasos |

No se cumple la predicción: en vez de mejorar, cae de 19,59 manzanas (it05) a 2,99, y las partidas pasan de acabar el 99 % por cuerpo a acabar el 100 % por hambre. La semilla 0 se queda en unas 0,2–0,3 manzanas durante todo el entrenamiento, y la semilla 1 sube solo hasta unas 4–6,5. Al verlo jugar (`--watch` con la semilla 0) comió 1, 1 y 0 manzanas, y las tres partidas acabaron por hambre: la serpiente recorre el tablero en tramos rectos y gira antes de chocar, pero no va a por la manzana. Con la semilla 1 pasa lo mismo, aunque come algo más (12, 9 y 16) antes de morir de hambre.

En «Cambia» salen «algoritmo» y «pasos» porque la fila anterior es la de PPO de la it08. Respecto a la it05, el único cambio es la observación.

**Decisión.** No descartamos todavía la ventana. Hace lo que buscábamos: las muertes por cuerpo pasan del 99 % (it05) al 0 %. Pero el agente ha aprendido a no morir en lugar de a comer: con la recompensa sparse morir cuesta −1 y acabar por hambre no cuesta nada, así que se queda en un óptimo local dando vueltas sin chocar hasta que se acaba el tiempo. Puede que también influya que ahora la posición de la manzana son solo 4 de las 28 entradas, y que a la red le cueste más encontrar esa señal. En la siguiente iteración mantenemos la misma observación y cambiamos solo la recompensa, para penalizar también el hambre. Si así come más que en la it05, el límite era la recompensa, si no, descartamos la ventana y volvemos a la observación de la it05.

## Iteración 10 · `it10_recompensa_propia`

**Hipótesis.** Hasta ahora todas las iteraciones han usado la recompensa `sparse`: +1 al comer, −1 al chocar y 0 en el resto. En la it09, las muertes por cuerpo bajaron del 99 % al 0 %, pero el 100 % de las partidas acabaron por hambre y el agente apenas comía. La semilla 0 se quedó en 0,2–0,3 manzanas durante todo el entrenamiento. Creemos que es culpa de la recompensa: como chocar cuesta −1 y quedarse sin comer no cuesta nada, dar vueltas sin chocar es un estado seguro y, por tanto, el agente se queda en ese punto en vez de arriesgarse a ir a por la manzana. Si cada paso sin comer tiene un coste, dar vueltas deja de ser gratis y, en consecuencia, comer pasa a ser relevante.

**Cambio.** Solo la recompensa, respecto a la it09: pasamos de `sparse` a nuestra recompensa. La observación es la misma (28 valores) y sin baseline.

| Situación | `sparse` (it01–it09) | Nuestra recompensa (it10) |
|---|---|---|
| Comer una manzana | +1 | +1 |
| Chocar (pared o cuerpo) | −1 | −1 |
| Paso sin comer ni chocar | 0 | −1/144 |
| Morir de hambre | 0 | −1 en total (144 × −1/144) |

El 144 es el límite de pasos sin comer del entorno (12 × 12): el coste por paso se calcula como 1 / `max_hunger`.

Por qué elegimos esta recompensa y no otras:
- Castigo progresivo y no solo un −1 al morir de hambre. Un castigo aplicado únicamente al llegar a los 144 pasos solo lo notarían las partidas que terminan por hambre. Por eso, repartimos el castigo entre todos los pasos, de modo que cualquier partida note el coste de tardar en comer. Por ejemplo, comer en 10 pasos en lugar de en 40 supone ahorrar aproximadamente −0,2 de castigo.
- Chocar nunca sale más barato que seguir vivo. El castigo total por hambre está limitado a −1, igual que el castigo por chocar. Así, chocar para ahorrarse el castigo de hambre que le queda nunca compensa: como mucho se ahorraría −1, que es lo mismo que cuesta chocar. Si utilizáramos un coste mayor por paso, morir de hambre costaría más que chocar y el agente podría aprender a chocarse a propósito para evitar seguir acumulando castigo.
- No usamos el shaping por distancia a la manzana. No utilizamos el modo distance del entorno ni una recompensa basada directamente en acercarse a la manzana. Como la serpiente se mueve en cuatro direcciones, cada movimiento modifica la distancia Manhattan exactamente en +1 o −1. Por eso, la recompensa acumulada durante un tramo hasta comer depende casi únicamente de la distancia inicial y no tanto de las decisiones del agente. Como REINFORCE aprende utilizando el retorno completo de la partida, esta recompensa funciona más como un baseline que como una pista nueva. Además, incentiva ir en línea recta hacia la manzana, que es precisamente lo que hacía que la serpiente se encerrara con su propio cuerpo en las iteraciones it02–it08.

No cambiamos qué es bueno (comer) ni qué es malo (chocar): solo quitamos el refugio de no hacer nada. Para medir si mejora seguimos usando las manzanas por partida y no el retorno, porque el retorno cambia al cambiar la recompensa.

    python lab_3_3_reinforce.py --obs custom --reward custom --seeds 0,1 --steps 100000 --tag it10_recompensa_propia

**Predicción** (antes de lanzar). Esperamos que las muertes por hambre bajen del 100 % a menos del 15 % y que las manzanas suban mucho respecto a la it09 (2,99), hasta unas 12–20. También esperamos que la semilla 0 no se quede atascada en 0,2 manzanas como en la it09. Creemos que las muertes por cuerpo vuelven a aparecer y serán la causa principal (60–90 %), porque ahora tiene prisa por comer y la ventana solo ve 2 casillas alrededor. Aun así, esperamos menos muertes por cuerpo que en la it05 (99 %). No esperamos superar con claridad a la it05 (19,59) con solo 100 000 pasos, porque la red tiene 28 entradas y aprende más despacio. 

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it10_recompensa_propia | REINFORCE | custom | custom | 2 | 100.900 | 1,33 | [1,23, 1,42] | 1,33 | 1 % | 4 % | 95 % | recompensa |

No se cumple la predicción. Esperábamos que las muertes por hambre bajaran a menos del 15 % y unas 12–20 manzanas, pero:
- Come aún menos que en la it09: 1,33 manzanas frente a 2,99.
- Las partidas siguen acabando casi todas por hambre: el 95 %, frente al 100 % de la it09.

Las dos semillas siguen el mismo patrón. Al principio mueren contra la pared. En cuanto aprenden a no chocar, pasan a dar vueltas hasta morir de hambre y en la última evaluación las dos acaban el 100 % de las partidas por hambre.

Ninguna llega a aprender a comer:
- **Semilla 0:** 0,15 → 0,2 → 1,4 → 2,2 → 0,65 manzanas a los 0, 25 000, 50 000, 75 000 y 100 000 pasos.
- **Semilla 1:** 0 → 1,35 → 0,35 → 1,55 → 1,8 manzanas.

La semilla 0 ya no se queda clavada en 0,2 manzanas como en la it09, pero tampoco pasa de 2,2. La semilla 1 come menos que en la it09 (4–6,5), aunque puede ser azar: al cambiar la recompensa, cada semilla entrena por un camino distinto. El retorno sí sube algo (de −0,9 a valores entre −0,4 y 0,8), pero las manzanas no, así que el agente ha mejorado su retorno sin aprender a comer más.

**Decisión.** Descartamos la ventana de 5 × 5. Aunque la recompensa penaliza morir de hambre, el agente sigue dando vueltas alrededor de la manzana sin comérsela. Creemos que el problema está en la observación: de sus 28 entradas, solo 4 indican dónde está la manzana, por lo que aprende antes a evitar peligros que a buscar comida. Volvemos a la observación de la it05 (8 valores). En la siguiente iteración probamos nuestra recompensa sobre esa observación para comprobar si realmente mejora el aprendizaje. No aumentamos el castigo por hambre para evitar que el agente pueda aprender a chocar a propósito.

## Iteración 11 · `it11_recompensa_obs8`

**Hipótesis.** En la it10 probamos nuestra recompensa con la ventana de 5 × 5, pero el agente casi nunca llegaba a comer. Por tanto, apenas podía notar la diferencia entre comer pronto o tarde. Sin embargo, con la observación de la it05 (8 valores), el agente sí sabe ir a por la manzana y alcanza las 19,59 manzanas con `sparse`. Creemos que, con esta observación, la recompensa sí puede influir: al penalizar cada paso sin comer, el agente debería aprender a llegar antes a la manzana y, así, conseguir comer algo más dentro del mismo tiempo de partida.

**Cambio.** Solo la recompensa, respecto a la it05. Mantenemos la misma observación de 8 valores (peligro y posición de la manzana), sin baseline y cambiamos de `sparse` a nuestra recompensa de la it10. En el código, la observación vuelve a ser exactamente la de la it05 y la recompensa es la misma que en la it10. Partimos de la it05 y no de la it10 porque en la it10 descartamos la ventana.

    python lab_3_3_reinforce.py --obs custom --reward custom --seeds 0,1 --steps 100000 --tag it11_recompensa_obs8

**Predicción** (antes de lanzar). Esperamos obtener más o menos las mismas manzanas que en la it05 o algo más, unas 18–22, con intervalos que se solapen con los de la it05 ([18,77, 20,42]). Con la observación de la it05 el agente ya no moría de hambre (0 %), la nueva recompensa solo debería darle algo más de prisa por comer, sin aportarle información adicional sobre su cuerpo. Por eso creemos que las partidas seguirán acabando casi todas por cuerpo (más del 95 %) y que el techo será parecido. Puede que la prisa por comer le haga ir más en línea recta hacia la manzana y se encierre antes con su cuerpo y eso bajaría algo las manzanas. 

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it11_recompensa_obs8 | REINFORCE | custom | custom | 2 | 100.494 | 15,25 | [12,23, 18,27] | 15,25 | 0 % | 84 % | 16 % | código de la observación |

La predicción se cumple en parte. Las dos semillas llegan a un techo parecido al de la it05, pero algo por debajo de lo que esperábamos y una de ellas tarda bastante más en aprender. La media de la tabla (15,25) es más baja que la de la it05 (19,59), pero engaña un poco. Es la media de las 3 últimas evaluaciones y en la semilla 0 una de ellas es la de los 50 000 pasos, cuando todavía no había aprendido:
- **Semilla 0:** 0 → 0,2 → 0,75 → 18,45 → 17,5 manzanas a los 0, 25 000, 50 000, 75 000 y 100 000 pasos.
- **Semilla 1:** 0,05 → 0,7 → 18,05 → 18,25 → 18,5 manzanas.

En la it05, con `sparse`, las dos semillas ya comían más de 20 manzanas a los 50 000 pasos y acababan en 18,0 y 19,7. Al final, las dos versiones quedan en unas 17,5–19,7 manzanas, así que no hay una mejora.

A los 50 000 pasos, la semilla 0 estaba atascada en el mismo punto de la it09 y la it10: 19 de las 20 partidas acabaron por hambre, dando vueltas sin comer. Esta vez sí salió de ahí y a los 75 000 pasos ya comía 18,45 manzanas. El 16 % de muertes por hambre de la tabla viene solo de esa evaluación: en las dos últimas evaluaciones de las dos semillas, el 100 % de las partidas acaban por cuerpo, como en la it05.


**Decisión.** Nuestra recompensa no mejora a `sparse` con la observación de la it05. Al final come lo mismo o algo menos (17,5–18,5 manzanas frente a 18,0–19,7) y en una semilla tarda más en aprender. Creemos que es porque, con esta observación, el hambre no era lo que limitaba al agente, ya que en la it05 ninguna partida acababa por hambre. Castigar cada paso sin comer solo le mete prisa, pero no le da información sobre su cuerpo, que es lo que le mata en el 100 % de las partidas. Además, el castigo por paso hace que al principio, cuando todavía no sabe comer, todas las partidas den un retorno negativo muy parecido. Esto puede ser la razón de que la semilla 0 se quedara un tiempo dando vueltas antes de aprender a comer.

Con 2 semillas no podemos asegurar si nuestra recompensa es igual o algo peor que `sparse`: una semilla lenta mueve mucho la media, como ha pasado aquí. En la siguiente iteración lo confirmamos con 5 semillas y 200 000 pasos, con el mismo diseño, para compararlo con la it06.

## Iteración 12 · `it12_confirmacion`

**Hipótesis.** En la it11 nuestra recompensa no mejoró a `sparse` con la observación de la it05. Al final las dos semillas comían 17,5–18,5 manzanas, frente a 18,0–19,7 en la it05 y la semilla 0 tardó más en aprender porque pasó un tiempo dando vueltas hasta morir de hambre. Pero con 2 semillas no podemos saber si nuestra recompensa es igual o algo peor que `sparse`, porque una semilla lenta mueve mucho la media. Creemos que, con 5 semillas y más pasos, se verá que las dos recompensas llegan al mismo techo.

**Cambio.** Solo el presupuesto, para confirmar: el mismo diseño que la it11 (observación de 8 valores de la it05, nuestra recompensa y sin baseline), pero con 5 semillas y 200 000 pasos. Es lo mismo que hicimos de la it05 a la it06, así que la comparamos con la it06, que es el mismo diseño con `sparse`.

    python lab_3_3_reinforce.py --obs custom --reward custom --seeds 0-4 --steps 200000 --tag it12_confirmacion

**Predicción** (antes de lanzar). Esperamos unas 18–21 manzanas, con un intervalo que se solape con el de la it06 ([19,34, 21,15]), así que no habrá una diferencia clara con `sparse`. Creemos que el 100 % de las partidas acabará por cuerpo, como en la it06. Puede que alguna semilla tarde más en aprender, como la semilla 0 de la it11 y que las semillas salgan más diferentes entre sí que en la it06, con un intervalo más ancho.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it06_final | REINFORCE | custom | sparse | 5 | 200.180 | 20,25 | [19,34, 21,15] | 20,29 | 0 % | 100 % | 0 % | punto de partida |
| it12_confirmacion | REINFORCE | custom | custom | 5 | 200.380 | 19,19 | [16,57, 21,81] | 19,18 | 0 % | 100 % | 0 % | recompensa |

La predicción se cumple. Nuestra recompensa alcanza 19,19 manzanas, dentro del rango esperado (18–21), pero no mejora claramente a `sparse`, ya que ambos intervalos se solapan. Además, presenta mayor variabilidad entre semillas:
- **Con nuestra recompensa (it12):** 16,1 · 20,0 · 15,3 · 21,4 · 23,1 manzanas.
- **Con `sparse` (it06):** 20,3 · 21,3 · 18,9 · 19,3 · 21,5 manzanas.

Aunque nuestra recompensa facilita ligeramente el aprendizaje inicial, algunas semillas se atascan. La semilla 0 no aprende a comer hasta los 75.000 pasos y la semilla 2 se estanca en unas 15 manzanas. Aumentar los pasos tampoco aporta mejoras significativas. Como en la it06, el 100 % de las partidas termina por colisión con el propio cuerpo.

**Decisión.** Descartamos nuestra recompensa y mantenemos el diseño de la it06: observación de 8 valores, recompensa `sparse` y sin baseline. Ambas recompensas ofrecen resultados similares, pero `sparse` es más estable.

Las iteraciones 9 a 12 confirman que el principal límite no es la recompensa, sino la observación. El agente no dispone de información suficiente sobre su cuerpo para evitar encerrarse. La ventana de 5 × 5 de la it09 evitaba estas colisiones, pero sus 28 entradas dificultaban encontrar la comida. PPO (it08) alcanza unas 23 manzanas, aunque también termina siempre por colisión con el cuerpo. Por tanto, como posible línea de trabajo futuro, planteamos mejorar la información sobre el cuerpo en la observación sin perder la señal que indica dónde está la comida.