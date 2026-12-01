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

(Copiad la ficha para cada iteración nueva.)
