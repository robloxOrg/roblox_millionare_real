# Balance y economía — documento de valores y curvas

Fuentes: GDD "Idea general del juego", `arquitectura-sistemas-mvp.md` y las cuatro especificaciones de la Skill 2. Todo número es **propuesto** hasta que el equipo lo apruebe. Las cifras de tiempos, costos y escapes salen de un modelo calculado, no de estimaciones: una simulación segundo a segundo del jugador y otra de la huida frente a la madre.

## 0. Bases y supuestos del modelo

**Decisiones del equipo usadas:**

| Tema | Decisión |
|---|---|
| Etapas del cielo | 8 en total ("ni muchas ni pocas"). |
| Sesión típica | 15 a 20 minutos. |
| Día y noche (P-03) | Día 5 minutos, noche 2 minutos. |
| Primer animal | A los 2 o 3 minutos de entrar. |
| Robux | Acelera hasta el doble como máximo; nada comprable supera lo alcanzable jugando. |

**Choques con documentos anteriores que hay que resolver:**

- El GDD (§11), el FRD (REQ-17, REQ-23) y las especificaciones dicen 3 etapas y 6 a 9 especies para el MVP. Este documento balancea 8 etapas. El código no cambia porque las etapas viven en Config, pero hay que decidir **cuántas de las 8 salen en el lanzamiento** (pregunta 1 al final).
- Con 8 etapas y un huevo por etapa con 2 especies, salen **16 especies**, no 6 a 9 (V-30). La alternativa (b) de la sección 3 deja 8 especies sin cambiar el ritmo.
- El GDD dice que la clase Superiores (dragones) es post-MVP. Aquí las etapas 7 y 8 son Superiores; encaja si el lanzamiento sale con 6 etapas.
- No respondieron cuánto debe tardar llegar a cada etapa. Usé una curva propuesta: llegar a la etapa k cuesta 0,5 × (k−1)² horas de juego. La sección 1 incluye una curva más rápida como alternativa.

**Cómo juega el jugador simulado** (si el jugador real juega distinto, los tiempos cambian):

- Juega sin pausas. De día roba huevos en la etapa más alta que puede; de noche se queda en su corral defendiendo.
- Compra siempre lo más barato entre mejorar picada, mejorar vuelo y ampliar capacidad, y sube vuelo y picada a la par.
- Con la granja llena vende el animal de menor etapa para hacer sitio.
- No pierde animales por robos ni huevos en el aire, y no gasta Robux salvo en la sección 11.
- La madre no castiga al alcanzar (V-01 sigue pendiente); el modelo cuenta como fracaso que lo alcance.
- Distancia horizontal nido–zona de entrega: 300 studs. Alturas de los nidos: 150 studs en la etapa 1 y 200 más por etapa. Ambas dependen de T-04.

## 1. Objetivos de ritmo

Tiempo de juego activo, sin pagar. "Sesiones" supone 17,5 minutos por sesión.

| Hito | Tiempo | Sesión en la que ocurre | Comentario |
|---|---|---|---|
| Primer huevo (árbol tutorial) entregado | 1:10 | 1 | Supone unos 30 s de caminar y trepar. |
| Primer animal | 2:10 | 1 | Objetivo del equipo: 2 a 3 min. |
| Primer huevo robado en el cielo | 2:39 | 1 | Primer viaje a la etapa 1: 29 s. |
| Primera mejora | 4:55 | 1 | Nivel 1 de picada: 320 monedas. |
| Granja llena (6 animales) | 6:40 | 1 | Enseña la ampliación y la venta. |
| Primera ampliación de capacidad | 9:00 | 1 | 700 monedas. |
| Puede robar en la etapa 2 | 31 min | 2 | |
| Puede robar en la etapa 3 | 2,0 h | 7 | |
| Puede robar en la etapa 4 | 4,5 h | 16 | |
| Puede robar en la etapa 5 | 8,3 h | 29 | |
| Puede robar en la etapa 6 | 12,6 h | 44 | |
| Puede robar en la etapa 7 | 18,0 h | 62 | |
| Puede robar en la etapa 8 | 24,3 h | 84 | |
| Ya no queda nada que comprar | 54 h | 187 | Fin del contenido; ver sección 12. |

**Curva alternativa más rápida** (0,3 × (k−1)² horas). Solo cambia el costo base de las mejoras; todo lo demás queda igual.

| Etapa | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| Llega en | 18 min | 1,2 h | 2,7 h | 4,8 h | 7,5 h | 10,8 h | 14,7 h |
| Costo base de mejora de la especie anterior | 150 | 1 500 | 6 400 | 24 000 | 78 000 | 230 000 | 470 000 |

## 2. Primeros 5 minutos

| Tiempo | Qué pasa | Riesgo de frustración y mitigación |
|---|---|---|
| 0:00 | Aparece en su granja vacía; ve el árbol con el nido. | Si no ve el árbol, se pierde. Una flecha o un brillo sobre el nido. |
| 0:10–0:40 | Camina y trepa el árbol. | **Alto.** Trepar con controles de Roblox frustra en móvil. Tronco con escalones anchos o trepar con un solo botón. |
| 0:40 | Mantiene pulsado 1,0 s y toma el huevo. | Bajo. |
| 0:40–1:10 | Baja y lleva el huevo a la zona de entrega. | Medio: no sabe dónde entregar. Zona iluminada en el suelo. |
| 1:10–2:10 | Espera 60 s la eclosión. | **Alto.** Un minuto sin nada que hacer. Usarlo para mostrar el cielo y las etapas, o contar cómo se gana dinero. |
| 2:10 | Nace su primer animal; lo monta. | Bajo: es el momento de recompensa. |
| 2:10–2:39 | Sube a la etapa 1 (5 s de ascenso), roba un huevo y huye. | **Alto.** La madre de la etapa 1 vuela a 58 studs/s y el animal a 50: sin picada lo alcanzan. Enseñar la picada en la primera huida. |
| 2:39–3:40 | Hace dos viajes más hasta llenar las 3 incubadoras. | Bajo: bucle claro. |
| 3:40–4:10 | Incubadoras llenas; espera la primera eclosión del cielo. | Medio. Mostrar "mejora disponible en X s" para dar un objetivo. |
| 4:55 | Primera mejora de picada (320 monedas). | Bajo. |

## 3. Especies

Cada etapa tiene un huevo con 2 especies: una común (75 %) y una rara (25 %). La rara genera el doble de dinero pero vuela igual: si volara más, casi todos la tendrían tras unos pocos huevos y la progresión se saltaría etapas. Los nombres son provisionales; los que vienen del GDD son Torcaza, Águila y Cóndor.

Velocidades en studs por segundo. "Ingreso base" no incluye variante; la media real con rareza y variante es ×1,41.

| Etapa | Clase | Especie (provisional) | Rareza | Prob. en su huevo | Ingreso base /s | Precio de venta base | Vuelo base | Picada base | Tope de niveles (cada stat) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Iniciales | Torcaza | Común | 75 % | 1,0 | 300 | 50 | 75 | 10 |
| 1 | Iniciales | Iniciales B | Rara | 25 % | 2,0 | 600 | 50 | 75 | 10 |
| 2 | Iniciales | Iniciales C | Común | 75 % | 2,5 | 750 | 56 | 84 | 12 |
| 2 | Iniciales | Iniciales D | Rara | 25 % | 5,0 | 1 500 | 56 | 84 | 12 |
| 3 | Intermedios | Águila | Común | 75 % | 6,0 | 1 800 | 63 | 94 | 14 |
| 3 | Intermedios | Intermedios B | Rara | 25 % | 12 | 3 600 | 63 | 94 | 14 |
| 4 | Intermedios | Cóndor | Común | 75 % | 15 | 4 500 | 70 | 105 | 16 |
| 4 | Intermedios | Intermedios D | Rara | 25 % | 30 | 9 000 | 70 | 105 | 16 |
| 5 | Avanzados | Especial A | Común | 75 % | 38 | 11 400 | 79 | 118 | 18 |
| 5 | Avanzados | Especial B | Rara | 25 % | 76 | 22 800 | 79 | 118 | 18 |
| 6 | Avanzados | Especial C | Común | 75 % | 95 | 28 500 | 88 | 132 | 20 |
| 6 | Avanzados | Especial D | Rara | 25 % | 190 | 57 000 | 88 | 132 | 20 |
| 7 | Superiores | Dragón A | Común | 75 % | 240 | 72 000 | 99 | 148 | 22 |
| 7 | Superiores | Dragón B | Rara | 25 % | 480 | 144 000 | 99 | 148 | 22 |
| 8 | Superiores | Dragón C | Común | 75 % | 600 | 180 000 | 111 | 166 | 24 |
| 8 | Superiores | Dragón D | Rara | 25 % | 1 200 | 360 000 | 111 | 166 | 24 |

Justificación en una línea por columna:

- **Ingreso:** crece unas 2,5 veces por etapa, para que cada animal nuevo pese tanto como varios de la etapa anterior.
- **Precio de venta:** 5 minutos del ingreso del animal (V-27, opción a). Vender nunca compensa frente a quedárselo, salvo para hacer sitio.
- **Vuelo:** +12 % por etapa; **picada:** 1,5 veces el vuelo, para que bajar en picada sea la forma de escapar.
- **Tope:** 10 niveles en la etapa 1 y 2 más por etapa, para que las especies altas tengan más recorrido.

**V-30, alternativa (b): 8 especies, una por etapa.** Se quita la rara y el ingreso base de cada especie se multiplica por 1,25 para conservar el mismo ingreso medio. El ritmo no cambia y 3D modela la mitad.

## 4. Huevos

| Huevo | Etapa | Eclosión | Pool | Normal / Oro / Diamante | Rango de kg (común y rara) |
|---|---|---|---|---|---|
| Tutorial | Árbol | 60 s | Igual que el huevo de la etapa 1 | 90 / 9 / 1 % | 0,3–0,9 kg |
| Etapa 1 | 1 | 90 s | Torcaza 75 % · Iniciales B 25 % | 90 / 9 / 1 % | 0,3–0,9 kg |
| Etapa 2 | 2 | 2,5 min | Iniciales C 75 % · Iniciales D 25 % | 90 / 9 / 1 % | 1,5–4,5 kg |
| Etapa 3 | 3 | 4,0 min | Águila 75 % · Intermedios B 25 % | 90 / 9 / 1 % | 4–12 kg |
| Etapa 4 | 4 | 6,7 min | Cóndor 75 % · Intermedios D 25 % | 90 / 9 / 1 % | 9–27 kg |
| Etapa 5 | 5 | 11,0 min | Especial A 75 % · Especial B 25 % | 90 / 9 / 1 % | 20–60 kg |
| Etapa 6 | 6 | 18,0 min | Especial C 75 % · Especial D 25 % | 90 / 9 / 1 % | 50–150 kg |
| Etapa 7 | 7 | 30,0 min | Dragón A 75 % · Dragón B 25 % | 90 / 9 / 1 % | 150–450 kg |
| Etapa 8 | 8 | 45,0 min | Dragón C 75 % · Dragón D 25 % | 90 / 9 / 1 % | 400–1 200 kg |

- **Eclosión (P-06):** crece unas 1,65 veces por etapa. Desde la etapa 6 dura más que una sesión: el huevo eclosiona sin conexión (S-15) y da un motivo para volver.
- **Límite de huevos eclosionando a la vez (P-06):** 3. Subirlo a 4 casi no cambia el ritmo (etapa 8 a las 23,8 h en vez de 24,3) porque lo que frena es el dinero, no los huevos; es más una decisión de interfaz y de construcción que de balance.
- **kg:** el máximo es el triple del mínimo. Propuesta de reparto: kg = mínimo + (máximo − mínimo) × u², con u al azar entre 0 y 1, para que los animales grandes sean escasos.
- Las probabilidades de cada fila suman 100 %.

## 5. Variantes y kg (P-01)

El GDD ya dice que la variante cambia el dinero (REQ-45). Lo que P-01 deja abierto es si también sube estadísticas.

| Variante | Probabilidad | Multiplicador de ingreso y de venta | Estadísticas, opción (a) | Estadísticas, opción (b) |
|---|---|---|---|---|
| Normal | 90 % | ×1 | ×1 (solo visual) | ×1 |
| Oro | 9 % | ×2 | ×1 (solo visual) | ×1,05 |
| Diamante | 1 % | ×5 | ×1 (solo visual) | ×1,10 |

- **Opción (a), recomendada:** las variantes solo cambian dinero y aspecto. El modelo de escape no se altera.
- **Opción (b):** un Diamante vuela un 10 %, equivalente a unos 4 niveles; con eso se puede saltar parte de una etapa. Si se elige, hay que recalibrar las madres.

| kg | Opción (a), recomendada | Opción (b) |
|---|---|---|
| Efecto | Solo tamaño visual (0,8 a 1,4 de escala). | Ingreso ×(0,9 + 0,3 × posición del kg en su rango). Con el reparto u² la media es ×1,0, así que no cambia el ritmo. |

**Estadísticas iniciales aleatorias (GDD §3.3):** propuesta de ±2 % (0,98 a 1,02). Cada 2 % equivale a un nivel de mejora:

| Tirada inicial | Especie 1 → etapa 2 | Especie 2 → etapa 3 | Especie 3 → etapa 4 | Especie 4 → etapa 5 | Especie 5 → etapa 6 | Especie 6 → etapa 7 | Especie 7 → etapa 8 |
|---|---|---|---|---|---|---|---|
| 0,98 | 6 | 8 | 9 | 10 | 11 | 12 | 14 |
| 1,00 | 6 | 7 | 8 | 9 | 10 | 11 | 13 |
| 1,02 | 5 | 6 | 7 | 8 | 9 | 10 | 12 |

Con un rango de ±5 % la diferencia entre la mejor y la peor tirada llegaría a 5 niveles, y con ±10 % la peor tirada de las especies 1 y 2 no podría pasar de etapa ni en el tope. Por eso se propone un rango estrecho.

## 6. Mejoras

**Fórmulas propuestas:**

- Costo del nivel n (pasar de n−1 a n) = costo base de la especie × r^(n−1). El mismo costo para vuelo y para picada.
- r se elige para que el nivel necesario para pasar de etapa cueste 11 veces el primero. Por eso r baja en especies con más niveles.
- Velocidad = base de la especie × tirada inicial × (1 + 0,025 × nivel). En el tope de 24 niveles es +60 %.
- **V-28:** sumar la mejora a la tirada en vez de multiplicarla cambia la velocidad final en menos de un 1,2 %. Cualquiera de las dos sirve; se propone multiplicar.
- **Nivel de referencia para pasar de etapa:** 60 % del tope, en vuelo y en picada.

| Especie (etapa) | Costo base | r | Tope | Nivel para la etapa siguiente | Costo total hasta ese nivel (vuelo + picada) |
|---|---|---|---|---|---|
| 1 | 320 | 1,62 | 10 | 6 | 18 000 |
| 2 | 2 900 | 1,41 | 12 | 8 | 210 000 |
| 3 | 13 000 | 1,35 | 14 | 9 | 1 000 000 |
| 4 | 45 000 | 1,31 | 16 | 10 | 4 000 000 |
| 5 | 150 000 | 1,27 | 18 | 11 | 14 000 000 |
| 6 | 420 000 | 1,24 | 20 | 12 | 43 000 000 |
| 7 | 1 000 000 | 1,20 | 22 | 14 | 120 000 000 |
| 8 | 2 400 000 | 1,19 | 24 | — (última) | — |

**Costo de cada nivel**, en monedas:

| Nivel | Esp. 1 | Esp. 2 | Esp. 3 | Esp. 4 | Esp. 5 | Esp. 6 | Esp. 7 | Esp. 8 |
|---|---|---|---|---|---|---|---|---|
| 1 | 320 | 2 900 | 13 000 | 45 000 | 150 000 | 420 000 | 1 000 000 | 2 400 000 |
| 2 | 520 | 4 100 | 18 000 | 59 000 | 190 000 | 520 000 | 1 200 000 | 2 900 000 |
| 3 | 840 | 5 800 | 24 000 | 77 000 | 240 000 | 650 000 | 1 400 000 | 3 400 000 |
| 4 | 1 400 | 8 100 | 32 000 | 100 000 | 310 000 | 800 000 | 1 700 000 | 4 000 000 |
| 5 | 2 200 | 11 000 | 43 000 | 130 000 | 390 000 | 990 000 | 2 100 000 | 4 800 000 |
| 6 | **3 600** | 16 000 | 58 000 | 170 000 | 500 000 | 1 200 000 | 2 500 000 | 5 700 000 |
| 7 | 5 800 | 23 000 | 79 000 | 230 000 | 630 000 | 1 500 000 | 3 000 000 | 6 800 000 |
| 8 | 9 400 | **32 000** | 110 000 | 300 000 | 800 000 | 1 900 000 | 3 600 000 | 8 100 000 |
| 9 | 15 000 | 45 000 | **140 000** | 390 000 | 1 000 000 | 2 300 000 | 4 300 000 | 9 700 000 |
| 10 | 25 000 | 64 000 | 190 000 | **510 000** | 1 300 000 | 2 900 000 | 5 200 000 | 11 000 000 |
| 11 |  | 90 000 | 260 000 | 670 000 | **1 600 000** | 3 600 000 | 6 200 000 | 14 000 000 |
| 12 |  | 130 000 | 350 000 | 880 000 | 2 100 000 | **4 500 000** | 7 400 000 | 16 000 000 |
| 13 |  |  | 480 000 | 1 100 000 | 2 600 000 | 5 600 000 | 8 900 000 | 19 000 000 |
| 14 |  |  | 640 000 | 1 500 000 | 3 400 000 | 6 900 000 | **11 000 000** | 23 000 000 |
| 15 |  |  |  | 2 000 000 | 4 300 000 | 8 500 000 | 13 000 000 | 27 000 000 |
| 16 |  |  |  | 2 600 000 | 5 400 000 | 11 000 000 | 15 000 000 | 33 000 000 |
| 17 |  |  |  |  | 6 900 000 | 13 000 000 | 18 000 000 | 39 000 000 |
| 18 |  |  |  |  | 8 700 000 | 16 000 000 | 22 000 000 | 46 000 000 |
| 19 |  |  |  |  |  | 20 000 000 | 27 000 000 | 55 000 000 |
| 20 |  |  |  |  |  | 25 000 000 | 32 000 000 | 65 000 000 |
| 21 |  |  |  |  |  |  | 38 000 000 | 78 000 000 |
| 22 |  |  |  |  |  |  | 46 000 000 | 93 000 000 |
| 23 |  |  |  |  |  |  |  | 110 000 000 |
| 24 |  |  |  |  |  |  |  | 130 000 000 |

En negrita, el nivel que permite pasar a la etapa siguiente.

**Minutos de ingreso que cuesta cada nivel** en el momento en que el jugador simulado lo compra (media de vuelo y picada). "—" significa que en la ruta normal no se compra antes de cambiar de especie.

| Nivel | Esp. 1 | Esp. 2 | Esp. 3 | Esp. 4 | Esp. 5 | Esp. 6 | Esp. 7 | Esp. 8 |
|---|---|---|---|---|---|---|---|---|
| 1 | 1,1 | 3,2 | 4,3 | 5,4 | 6,0 | 6,7 | 6,4 | 6,0 |
| 2 | 1,1 | 2,9 | 3,9 | 5,5 | 6,7 | 7,6 | 7,8 | 7,0 |
| 3 | 1,7 | 3,0 | 4,3 | 5,4 | 6,9 | 8,2 | 8,3 | 8,1 |
| 4 | 2,1 | 3,2 | 4,8 | 5,5 | 7,3 | 8,9 | 9,3 | 8,7 |
| 5 | 2,9 | 4,9 | 6,5 | 6,9 | 7,8 | 9,3 | 9,8 | 9,7 |
| 6 | 4,4 | 6,6 | 7,4 | 8,0 | 8,3 | 10,3 | 10,3 | 10,8 |
| 7 | — | 8,3 | 10,3 | 10,5 | 10,3 | 11,0 | 11,5 | 11,6 |
| 8 | — | 11,7 | 13,9 | 13,8 | 13,1 | 12,4 | 12,6 | 12,5 |
| 9 | — | — | 18,8 | 17,6 | 16,6 | 15,3 | 13,4 | 13,9 |
| 10 | — | — | — | 21,2 | 21,1 | 19,0 | 14,1 | 15,5 |
| 11 |  | — | — | — | 26,8 | 23,6 | 16,0 | 16,4 |
| 12 |  | — | — | — | — | 29,3 | 19,2 | 18,3 |
| 13 |  |  | — | — | — | — | 23,1 | 20,0 |
| 14 |  |  | — | — | — | — | 27,7 | 23,8 |
| 15 |  |  |  | — | — | — | 37,1 | 28,4 |
| 16 |  |  |  | — | — | — | — | 33,8 |
| 17 |  |  |  |  | — | — | — | 40,2 |
| 18 |  |  |  |  | — | — | — | 47,8 |
| 19 |  |  |  |  |  | — | — | 56,9 |
| 20 |  |  |  |  |  | — | — | 67,7 |
| 21 |  |  |  |  |  |  | — | 80,6 |
| 22 |  |  |  |  |  |  | — | 95,9 |
| 23 |  |  |  |  |  |  |  | 114,1 |
| 24 |  |  |  |  |  |  |  | 135,8 |

Los primeros niveles de cada especie cuestan entre 1 y 7 minutos de ingreso, y los últimos antes de cambiar de especie, entre 4 y 37 minutos. En las etapas altas cabe una compra por sesión de 17 minutos, a veces ninguna. La especie 8 no tiene etapa siguiente y sus últimos niveles llegan a 136 minutos cada uno (sección 12).

## 7. Madres y altura

Modelo de huida: el jugador recoge el huevo en el nido, la madre empieza 10 studs detrás y despierta tras 1 s, y el jugador baja en picada a 45° hacia su granja. La madre lo alcanza a 8 studs. La madre de la etapa 1 deja escapar holgadamente a un animal sin mejoras; desde la etapa 2, la madre deja escapar al animal de la etapa anterior justo al llegar al nivel de referencia.

| Etapa | Altura del nido | Velocidad de la madre | Animal que la desbloquea | Su vuelo / picada en ese nivel | Margen de huida | Duración de la huida | Distancia máxima nido–granja |
|---|---|---|---|---|---|---|---|
| 1 | 150 studs | 58 studs/s | Especie 1, nivel 0 | 50 / 75 | holgado | — | — |
| 2 | 350 studs | 103 studs/s | Especie 1, nivel 6 | 57 / 86 | 0,27 s | 5,3 s | 359 studs |
| 3 | 550 studs | 116 studs/s | Especie 2, nivel 8 | 67 / 101 | 0,37 s | 6,2 s | 549 studs |
| 4 | 750 studs | 129 studs/s | Especie 3, nivel 9 | 77 / 115 | 0,52 s | 7,0 s | 753 studs |
| 5 | 950 studs | 146 studs/s | Especie 4, nivel 10 | 88 / 131 | 0,48 s | 7,6 s | 907 studs |
| 6 | 1150 studs | 166 studs/s | Especie 5, nivel 11 | 101 / 150 | 0,58 s | 7,9 s | 1149 studs |
| 7 | 1350 studs | 189 studs/s | Especie 6, nivel 12 | 114 / 172 | 0,58 s | 8,1 s | 1306 studs |
| 8 | 1550 studs | 221 studs/s | Especie 7, nivel 14 | 134 / 200 | 0,54 s | 7,9 s | 1433 studs |

Desde la etapa 2 la madre es más rápida que el animal incluso en picada: se escapa gracias a la ventaja inicial y al segundo que tarda en despertar. Por eso la distancia hasta la granja decide todo; la última columna dice hasta qué distancia horizontal sigue escapando el animal de referencia.

**¿Escapa?** Nivel mínimo (vuelo y picada iguales) con el que cada especie escapa de cada etapa. "Justo" es escapar por poco; "cómodo" es llegar con al menos 1 s de margen. "0" escapa sin mejoras y "no" no escapa ni en el tope.

| Especie | Etapa 1 | Etapa 2 | Etapa 3 | Etapa 4 | Etapa 5 | Etapa 6 | Etapa 7 | Etapa 8 |
|---|---|---|---|---|---|---|---|---|
| 1 | 0 | 6 justo · 9 cómodo | no | no | no | no | no | no |
| 2 | 0 | 1 justo · 4 cómodo | 7 justo · 10 cómodo | no | no | no | no | no |
| 3 | 0 | 0 | 2 justo · 5 cómodo | 8 justo · 11 cómodo | no | no | no | no |
| 4 | 0 | 0 | 0 | 3 justo · 5 cómodo | 9 justo · 12 cómodo | 16 justo · no cómodo | no | no |
| 5 | 0 | 0 | 0 | 0 justo · 1 cómodo | 4 justo · 6 cómodo | 10 justo · 13 cómodo | 17 justo · no cómodo | no |
| 6 | 0 | 0 | 0 | 0 | 0 justo · 1 cómodo | 5 justo · 7 cómodo | 11 justo · 14 cómodo | 20 justo · no cómodo |
| 7 | 0 | 0 | 0 | 0 | 0 | 0 justo · 2 cómodo | 6 justo · 8 cómodo | 13 justo · 16 cómodo |
| 8 | 0 | 0 | 0 | 0 | 0 | 0 | 1 justo · 3 cómodo | 7 justo · 10 cómodo |

Lectura: la especie 4 puede escapar de la etapa 6 si llega a su tope (16), saltándose la 5. Es un atajo caro (unos 17,5 millones de monedas frente a 14,3 millones de la ruta normal), no una trampa.

**Altura (V-07, S-04 sin techo):** la velocidad de ascenso es 0,6 del vuelo. Tiempo de subida con el animal que desbloquea cada etapa:

| Etapa | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Subida | 5,0 s | 10,1 s | 13,6 s | 16,2 s | 18,1 s | 19,0 s | 19,7 s | 19,3 s |
| Viaje completo (ir, recoger, huir, entregar) | 29 s | 32 s | 37 s | 40 s | 43 s | 45 s | 46 s | 46 s |

## 8. PvP (P-04, V-08)

Las 8 etapas se reparten en las 4 clases del GDD, 2 etapas por clase. El ataque depende de la clase (el "rango" sigue sin definir, P-01).

| Clase | Etapas | Ataque | Alcance | Cono | Aturdimiento | Cooldown | Ventana del atacado | Caída mientras está inconsciente |
|---|---|---|---|---|---|---|---|---|
| Iniciales | 1 y 2 | PicotazoBasico | 12 studs | 60° | 1,5 s | 3,0 s | 1,5 s | 22 studs |
| Intermedios | 3 y 4 | PicotazoLargo | 16 studs | 60° | 2,0 s | 3,5 s | 1,5 s | 30 studs |
| Avanzados | 5 y 6 | AtaqueAvanzado | 20 studs | 70° | 2,5 s | 4,0 s | 1,5 s | 38 studs |
| Superiores | 7 y 8 | AtaqueSuperior | 24 studs | 70° | 3,0 s | 4,5 s | 1,5 s | 45 studs |

- **Cooldown siempre 1,5 s mayor que el aturdimiento.** REQ-36 no da inmunidad tras el golpe; si el cooldown fuera igual al aturdimiento (como proponía la especificación del Sistema 3), un atacante podría encadenar golpes y dejar al otro sin jugar. Así el atacado tiene 1,5 s para huir o responder. Reemplaza los valores de la especificación del Sistema 3.
- **Caída a 15 studs/s:** el GDD dice "cae unos metros"; con estos valores cae entre 22 y 45 studs, que no lo saca de la etapa.
- **Huevo suspendido 8 s, recogida de 0,5 s.** El atacante está a menos de su alcance y lo toma en menos de 1,5 s. El atacado, tras despertar, recupera la altura y lo recoge en algo más de 1 s. Con 8 s también llegan terceros: el huevo se disputa, que es la gracia. Más tiempo lo convierte en un objeto que flota sin dueño; menos deja fuera a todos menos al atacante.
- **Riesgo a vigilar:** si la madre vuela hacia el huevo suspendido (TargetMode "EggCarrier"), recogerlo puede ser imposible cuando está encima. Medirlo en el playtest.
- **Robo nocturno:** pulsado de 3 s (especificación del Sistema 3). Con viajes de 30 a 45 s, en una noche de 120 s un ladrón logra como mucho 3 robos.

## 9. Granja (P-02, P-06)

Capacidad inicial 6, +2 por nivel, 7 niveles, máximo 20. Vale igual si P-02 elige corral físico o inventario: en (b) estos números son los slots activos. Huevos eclosionando a la vez: 3.

| Nivel | Capacidad | Costo | Se compra a las | Minutos de ingreso que cuesta |
|---|---|---|---|---|
| 1 | 8 | 700 | 9 min | 1,4 |
| 2 | 10 | 2 100 | 18 min | 3,1 |
| 3 | 12 | 6 300 | 49 min | 3,3 |
| 4 | 14 | 19 000 | 1,4 h | 7,5 |
| 5 | 16 | 57 000 | 2,9 h | 8,6 |
| 6 | 18 | 170 000 | 5,6 h | 8,9 |
| 7 | 20 | 510 000 | 7,6 h | 23,6 |

- Costo ×3 por nivel: queda entre 1,4 y 24 minutos de ingreso y suele ser más barata que la mejora siguiente de ese momento, así que se compra pronto y nunca bloquea.
- La granja se llena por primera vez a los 7 minutos: el jugador descubre la ampliación y la venta en la primera sesión.

## 10. Nidos (P-05)

3 puntos de huevo por nido. La demanda de un jugador está limitada por la duración del viaje y por sus 3 incubadoras. La columna "reaparición máxima" es el tiempo más largo que todavía da un 20 % más de huevos de los que piden 10 jugadores en esa etapa.

| Etapa | Nidos | Huevos que pide 1 jugador por min | Piden 6 jugadores | Piden 10 jugadores | Reaparición máxima | Reaparición propuesta | Oferta por min | ¿Alcanza para 10? |
|---|---|---|---|---|---|---|---|---|
| 1 | 4 | 1,51 | 9,1 | 15,1 | 40 s | 30 s | 24,0 | Sí |
| 2 | 4 | 0,99 | 5,9 | 9,9 | 61 s | 45 s | 16,0 | Sí |
| 3 | 3 | 0,65 | 3,9 | 6,5 | 69 s | 60 s | 9,0 | Sí |
| 4 | 3 | 0,41 | 2,5 | 4,1 | 110 s | 90 s | 6,0 | Sí |
| 5 | 3 | 0,26 | 1,5 | 2,6 | 176 s | 120 s | 4,5 | Sí |
| 6 | 3 | 0,16 | 1,0 | 1,6 | 281 s | 180 s | 3,0 | Sí |
| 7 | 3 | 0,10 | 0,6 | 1,0 | 461 s | 240 s | 2,2 | Sí |
| 8 | 3 | 0,07 | 0,4 | 0,7 | 686 s | 300 s | 1,8 | Sí |

- Las etapas 1 y 2 tienen 4 nidos porque al abrir un servidor nuevo todos los jugadores nuevos están ahí.
- Desde la etapa 5 la eclosión es tan larga que sobran huevos; la reaparición lenta sirve para que robar se sienta valioso, no para limitar.
- En total: 26 nidos, 78 puntos de huevo y 26 madres. Las madres son lógicas (S-07), así que el costo es de construcción, no de rendimiento.

## 11. Robux (V-26)

Precios propuestos en Robux (R$). Las mejoras compradas con Robux respetan el tope de la especie y solo cubren los primeros niveles: **como máximo el 30 % del tope de cada especie**. La capacidad comprada con Robux usa la misma escalera (máximo 20) y se limita a 2 niveles. Así nada comprable supera lo alcanzable jugando.

| Compra | Precio | Valor directo | Valor real en progreso |
|---|---|---|---|
| Acelerar eclosión, etapa 1 a 8 | 5 · 9 · 15 · 25 · 39 · 59 · 89 · 129 R$ | 172–225 R$ por hora de eclosión | Bajo: ver abajo |
| Subir un nivel, especie 1 a 8 | 5 · 5 · 9 · 9 · 15 · 15 · 25 · 25 R$ | — | 228 R$ por hora ahorrada |
| Ampliar capacidad, niveles 1 a 7 | 19 · 19 · 19 · 39 · 39 · 39 · 99 R$ | 252–814 R$ por hora del ingreso que cuesta ese nivel | Casi nulo después de la primera hora |

**Jugador que compra todo lo posible**, hasta llegar a la etapa 8:

| Perfil | Llega a la etapa 8 en | Horas ahorradas | Aceleración | Robux gastados | R$ por hora ahorrada |
|---|---|---|---|---|---|
| Sin pagar | 24,3 h | — | ×1,00 | 0 | — |
| Acelera todos sus huevos | 17,0 h | 7,3 h | ×1,43 | 50 587 | 6 930 |
| Compra todos los niveles permitidos | 20,7 h | 3,7 h | ×1,18 | 834 | 228 |
| Compra las 2 ampliaciones | 24,2 h | 0,1 h | ×1,00 | 38 | 461 |
| Todo lo anterior | 14,2 h | 10,2 h | ×1,72 | 42 795 | 4 211 |

Aceleración por etapa del perfil "Todo lo anterior": etapa 2 ×2,06, etapa 3 ×1,72, etapa 4 ×1,69, etapa 5 ×1,62, etapa 6 ×1,62, etapa 7 ×1,68, etapa 8 ×1,72.

- **Cumple el objetivo del equipo:** el máximo es ×1,72 para el juego completo. La única excepción es llegar a la etapa 2 (×2,06: 15 minutos en vez de 31).
- **Acelerar eclosiones rinde poco.** Pasada la primera hora, lo que frena al jugador es el dinero de las mejoras, no los huevos. Acelerar todos los huevos cuesta más de 50 000 R$ y solo ahorra 7 horas. Es una compra de comodidad para huevos largos (etapas 6 a 8), y conviene que la tienda lo muestre así.
- **Las mejoras con Robux son la compra con mejor valor** (unos 230 R$ por hora ahorrada) y su efecto está acotado por el límite del 30 %.
- **Política de Roblox (T-19):** pagar por acelerar una eclosión aleatoria puede obligar a mostrar probabilidades. Las tablas de las secciones 3 y 4 ya son lo que habría que mostrar.

## 12. Fuentes y sumideros de dinero

Dinero que entra y sale **durante** la hora indicada, para el jugador sin pagar.

| | Hora 1 | Hora 5 | Hora 20 | Hora 60 |
|---|---|---|---|---|
| Entra: ingreso pasivo | 50 000 | 540 000 | 14 000 000 | 58 000 000 |
| Entra: ventas | 9 500 | 51 000 | 240 000 | 250 000 |
| Sale: mejoras | 45 000 | 570 000 | 14 000 000 | 0 |
| Sale: capacidad | 6 300 | 0 | 0 | 0 |
| Saldo al final de la hora | 11 000 | 70 000 | 640 000 | 330 000 000 |
| Ingreso por segundo | 39 | 250 | 4 100 | 16 000 |
| Etapa | 2 | 4 | 7 | 8 |
| Animales | 11 | 13 | 17 | 19 |

- **Horas 1 a 25: sin inflación.** Las mejoras se llevan casi todo lo que entra y el saldo nunca supera unos minutos de ingreso.
- **Ventas:** son el 16 % del dinero en la primera hora y menos del 2 % desde la hora 20. Útiles al principio, irrelevantes después.
- **Estancamiento en la etapa 8:** dura unas 36 horas, con más de 2 horas entre algunas compras. A partir de la hora 54 no queda nada que comprar y el dinero se acumula sin uso (unos 330 millones a la hora 60). Hace falta un sumidero de final de juego o más contenido.
- **Huecos entre compras por etapa:** etapa 1: hasta 4 min, etapa 2: hasta 10 min, etapa 3: hasta 18 min, etapa 4: hasta 23 min, etapa 5: hasta 26 min, etapa 6: hasta 29 min, etapa 7: hasta 31 min, etapa 8: hasta 135 min. Desde la etapa 3 hay sesiones de 17 minutos sin ninguna compra; los huevos y el PvP tienen que llenar ese tiempo.

## 13. Riesgos de balance y métricas del primer playtest

| Riesgo | Por qué | Cómo detectarlo | Ajuste en Config |
|---|---|---|---|
| La distancia nido–granja decide si se escapa | Desde la etapa 2 la madre es más rápida; con más de 359 studs nadie escapa de la etapa 2 en el nivel de referencia. Las granjas están alrededor del círculo, así que un nido descentrado queda lejos de algunas. | % de huidas logradas por granja y por nido. | Nidos en el centro del círculo; si no, bajar `MotherSpeed`. |
| Primera huida frustrante | La madre de la etapa 1 vuela más que el animal en horizontal. | % de jugadores alcanzados en su primer robo. | Bajar `MotherFactorStage1` o enseñar la picada. |
| Tutorial lento | 60 s de espera y trepar el árbol. | Tiempo hasta el primer animal y abandonos antes de él. | `HatchTutorialSeconds`. |
| Las etapas altas se sienten lentas | Desde la etapa 3 hay huecos de 18 a 31 min sin compras. | Duración de sesión y retorno al día siguiente por etapa. | Curva rápida de la sección 1. |
| Encadenar aturdimientos | REQ-36 sin inmunidad. | Golpes recibidos seguidos por el mismo jugador. | Ventana de 1,5 s; subir `Cooldown`. |
| Fin de contenido | Nada que comprar desde la hora 54. | Saldo medio de los jugadores más avanzados. | Más etapas o un sumidero nuevo. |
| Robo nocturno destruye el progreso | Perder un animal de la etapa más alta puede costar horas. | Animales perdidos por noche y abandonos tras un robo. | `StealHoldSeconds`, límite por noche (V-16). |

**Métricas a registrar desde el primer playtest:** tiempo hasta el primer animal, hasta la primera mejora y hasta cada etapa; % de huidas logradas por etapa; viajes por huevo entregado; minutos entre compras; dinero en saldo por hora; animales vendidos; aturdimientos por minuto; robos nocturnos intentados, logrados y recuperados; compras con Robux por tipo.

## 14. Tabla final de Config

Listas con " · " van por etapa (1 a 8), por variante (Normal · Oro · Diamante) o por nivel de capacidad (1 a 7). La misma tabla va en `balance-config.csv` para abrirla como hoja.

| Constante | Valor propuesto | Unidad | Estado | Nota |
|---|---|---|---|---|
| `Config.Stages.Count` | 8 | etapas | Aprobado | El equipo dijo "unas 8"; cuántas salen en el lanzamiento está pendiente |
| `Config.DayNight.DaySeconds` | 300 | s | Aprobado | P-03 |
| `Config.DayNight.NightSeconds` | 120 | s | Aprobado | P-03 |
| `Config.Stages[k].Height` | 150 · 350 · 550 · 750 · 950 · 1150 · 1350 · 1550 | studs | Propuesto | T-04 |
| `Config.World.DeliveryDistanceRef` | 300 | studs | Propuesto | T-04; referencia del cálculo de madres |
| `Config.Stages[k].MotherSpeed` | 58 · 103 · 116 · 129 · 146 · 166 · 189 · 221 | studs/s | Propuesto |  |
| `Config.Mothers.WakeDelaySeconds` | 1,0 | s | Propuesto |  |
| `Config.Mothers.CatchRadius` | 8,0 | studs | Propuesto |  |
| `Config.Mothers.MotherFactorStage1` | 0,8 | fracción | Propuesto | Holgura de la madre 1 |
| `Config.Species[k].BaseFlightSpeed` | 50 · 56 · 63 · 70 · 79 · 88 · 99 · 111 | studs/s | Propuesto |  |
| `Config.Species[k].BaseDiveSpeed` | 75 · 84 · 94 · 105 · 118 · 132 · 148 · 166 | studs/s | Propuesto |  |
| `Config.Flight.ClimbFactor` | 0,6 | fracción del vuelo | Propuesto | V-07 |
| `Config.Species[k].MaxLevel` | 10 · 12 · 14 · 16 · 18 · 20 · 22 · 24 | niveles | Propuesto | Igual para vuelo y picada |
| `Config.Species[k].StageGateLevel` | 6 · 8 · 9 · 10 · 11 · 12 · 14 · 15 | niveles | Propuesto | Referencia de balance, no se valida en código |
| `Config.Upgrades.StatPerLevel` | 0,025 | fracción | Propuesto | V-28 |
| `Config.Upgrades.BaseCost[k]` | 320 · 2900 · 13000 · 45000 · 150000 · 420000 · 1000000 · 2400000 | monedas | Propuesto |  |
| `Config.Upgrades.CostGrowth[k]` | 1,62 · 1,41 · 1,35 · 1,31 · 1,27 · 1,24 · 1,20 · 1,19 | factor | Propuesto |  |
| `Config.Species.InitialStatRange` | 0,98 – 1,02 | factor | Propuesto | GDD §3.3 |
| `Config.Species[k].BaseIncome (común)` | 1 · 2,5 · 6 · 15 · 38 · 95 · 240 · 600 | monedas/s | Propuesto |  |
| `Config.Rarity.Weights` | 75 · 25 | % | Propuesto | V-30 |
| `Config.Rarity.IncomeMult (rara)` | 2 | factor | Propuesto |  |
| `Config.Variants.Weights` | 90 · 9 · 1 | % | Propuesto |  |
| `Config.Variants.IncomeMult` | 1 · 2 · 5 | factor | Propuesto | REQ-45 |
| `Config.Variants.StatMult` | 1 · 1 · 1 | factor | PENDIENTE | P-01; opción b: 1 · 1,05 · 1,10 |
| `Config.Species[k].KgMin` | 0,3 · 1,5 · 4 · 9 · 20 · 50 · 150 · 400 | kg | Propuesto | Máximo = 3 × mínimo |
| `Config.Species.KgAffectsIncome` | false |  | PENDIENTE | P-01 |
| `Config.Economy.SellSeconds` | 300 | s de ingreso | PENDIENTE | V-27 opción a |
| `Config.Economy.StartingMoney` | 0 | monedas | Propuesto | T-18 |
| `Config.Economy.OfflineIncome` | false |  | PENDIENTE | V-25; S-15 |
| `Config.Eggs.HatchTutorialSeconds` | 60 | s | Propuesto | P-06 |
| `Config.Eggs[k].HatchSeconds` | 90 · 150 · 240 · 400 · 660 · 1080 · 1800 · 2700 | s | Propuesto | P-06 |
| `Config.Farm.MaxIncubating` | 3 | huevos | Propuesto | P-06 |
| `Config.Farm.BaseCapacity` | 6 | animales | Propuesto | P-02 |
| `Config.Farm.CapacityPerLevel` | 2 | animales | Propuesto | P-02 |
| `Config.Farm.MaxCapacityLevel` | 7 | niveles | Propuesto | P-02 |
| `Config.Farm.CapacityCost[n]` | 700 · 2100 · 6300 · 19000 · 57000 · 170000 · 510000 | monedas | Propuesto |  |
| `Config.Nests.NestsPerStage` | 4 · 4 · 3 · 3 · 3 · 3 · 3 · 3 | nidos | Propuesto | P-05 |
| `Config.Nests.EggPointsPerNest` | 3 | puntos | Propuesto | P-05 |
| `Config.Nests.RespawnSeconds[k]` | 30 · 45 · 60 · 90 · 120 · 180 · 240 · 300 | s | Propuesto | P-05 |
| `Config.Nests.PickupHoldTutorial` | 1,0 | s | Propuesto | V-05 |
| `Config.Nests.PickupHoldSeconds[k]` | 1,50 · 1,75 · 2,00 · 2,25 · 2,50 · 2,75 · 3,00 · 3,25 | s | Propuesto | V-05 |
| `Config.Combat.Attacks.PicotazoBasico` | alcance 12, cono 60°, aturdimiento 1,5, cooldown 3,0 | studs / ° / s | Propuesto | P-04; clase Iniciales |
| `Config.Combat.Attacks.PicotazoLargo` | alcance 16, cono 60°, aturdimiento 2,0, cooldown 3,5 | studs / ° / s | Propuesto | P-04; clase Intermedios |
| `Config.Combat.Attacks.AtaqueAvanzado` | alcance 20, cono 70°, aturdimiento 2,5, cooldown 4,0 | studs / ° / s | Propuesto | P-04; clase Avanzados |
| `Config.Combat.Attacks.AtaqueSuperior` | alcance 24, cono 70°, aturdimiento 3,0, cooldown 4,5 | studs / ° / s | Propuesto | P-04; clase Superiores |
| `Config.Combat.StunFallSpeed` | 15 | studs/s | Propuesto |  |
| `Config.Eggs.SuspendedSeconds` | 8 | s | Propuesto | V-08 |
| `Config.Eggs.SuspendedPickupHoldSeconds` | 0,5 | s | Propuesto | V-08 |
| `Config.Theft.StealHoldSeconds` | 3 | s | Propuesto | V-16 |
| `Config.Monetization.SkipHatchPrice[k]` | 5 · 9 · 15 · 25 · 39 · 59 · 89 · 129 | R$ | Propuesto | T-09 |
| `Config.Monetization.UpgradeLevelPrice[k]` | 5 · 5 · 9 · 9 · 15 · 15 · 25 · 25 | R$ | Propuesto | T-09 |
| `Config.Monetization.MaxRobuxLevelFraction` | 0,3 | fracción del tope | PENDIENTE | V-26 |
| `Config.Monetization.CapacityPrice[n]` | 19 · 19 · 19 · 39 · 39 · 39 · 99 | R$ | Propuesto | T-09 |
| `Config.Farm.MaxRobuxCapacityLevel` | 2 | niveles | Propuesto | Sustituye el 5 de la especificación del Sistema 4 |

Cambios respecto a valores propuestos en las especificaciones de la Skill 2: cooldowns y aturdimientos de PvP (sección 8), ingresos, variantes, costos y tiempos de eclosión (pasan de 3 a 8 etapas), y `MaxRobuxCapacityLevel` de 5 a 2.

## Preguntas para cerrar

1. **¿Cuántas de las 8 etapas salen en el lanzamiento?** Recomiendo 6 (Iniciales a Avanzados) y dejar las 7 y 8 (Superiores, dragones) para la Actualización 1, como dice el GDD. Con 6, el contenido se acaba hacia las 38 horas de juego en vez de 54.
2. **¿16 especies o 8 (V-30)?** Con 8 especies el ritmo es el mismo y 3D modela la mitad.
3. **¿Curva normal o rápida?** Etapa 8 a las 24 horas o a las 15.
4. **¿Los nidos van en el centro del círculo (T-04)?** Si no, hay que recalcular las madres con la distancia real a cada granja.
5. **¿Las mejoras con Robux se limitan al 30 % del tope (V-26)?** Sin un límite así, el objetivo de "hasta el doble" no se cumple.
