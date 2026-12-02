# Diario de iteraciones · REINFORCE en el Snake

Nombre:
Uso de asistentes de IA (para qué y en qué partes):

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

Generadla con `python experiments_3/diario.py logs/lab_3_3` y pegadla aquí al final.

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
