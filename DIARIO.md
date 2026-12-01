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

## Iteración 2 · `it02_…`

**Hipótesis.**

**Cambio.**

```
python experiments_3/lab_3_3_reinforce.py … --tag it02_…
```

**Predicción.**

**Resultado.**

**Decisión.**

---

(Copiad la ficha para cada iteración nueva.)
