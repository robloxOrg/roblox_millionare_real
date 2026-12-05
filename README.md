# Juego de Roblox 1: tematica roba un huevo

Juego multijugador de Roblox para 6 a 10 jugadores. Cada jugador tiene una granja en una porción de un mapa circular. Monta animales voladores, sube por las etapas del cielo, roba huevos que vigilan madres gigantes, los incuba y los animales le generan dinero. De día se pelea en el aire por los huevos; de noche se pueden robar animales de las granjas sin vigilancia.

**Estado (5 de diciembre de 2026):** planeación casi terminada. Todavía no hay código. Falta cerrar algunas decisiones y armar el backlog con los sprints (último documento de planeación).


---

## 1. Qué leer y en qué orden

| # | Documento | Qué tiene | Quién lo lee |
|---|---|---|---|
| 1 | `docs/Idea_general_del_juego.pdf` | El GDD: la idea completa, el alcance del MVP (sección 11) y las 7 preguntas abiertas (sección 12) | Todos |
| 2 | `docs/arquitectura-sistemas-mvp.md` | Diagramas de flujo, requerimientos REQ-01 a REQ-55 de los 4 sistemas y la lista de decisiones pendientes (P-xx y V-xx) | Todos |
| 3 | `docs/arquitectura-tecnica-skill1.md` | Árbol del Explorer, contrato de remotes, esquema del DataStore, orden de implementación por fases, supuestos técnicos (S-xx), vacíos técnicos (T-xx) y riesgos | Scripters completo; builders y UI, secciones 1 y 4 |
| 4 | `docs/skill2-spec-granja.md` | Sistema 1: porciones, slots, eclosión, venta, capacidad y protección nocturna | Scripter de servidor, builder de mapa |
| 5 | `docs/skill2-spec-vuelo-nidos.md` | Sistema 2: montar, vuelo, validación anti-trampa, nidos, madres y árbol tutorial | Scripter de cliente y de servidor, builder de mapa |
| 6 | `docs/skill2-spec-pvp-robo.md` | Sistema 3: día/noche, combate aéreo, huevo suspendido y robo de animales | Ambos scripters |
| 7 | `docs/skill2-spec-economia-clima-persistencia.md` | Sistema 4: guardado, dinero, mejoras, compras con Robux y clima | Scripter de servidor |
| 8 | `docs/balance-economia.md` y `docs/balance-config.csv` | Todos los números: especies, huevos, mejoras, madres, PvP, granja, nidos y Robux. El CSV es la tabla que se copia a Config. | Todos las secciones 1 y 2; scripters, completo |
| 9 | `docs/ui-ux-assets-mvp.md` | Pantallas, HUD, menús, onboarding, lista de assets 3D, animaciones, VFX, guía de estilo, convenciones para Studio y tabla de producción | UI, builders y 3D; scripters, la sección 10 |

Cada spec de la Skill 2 sigue el mismo formato. Para programar un sistema lo más útil es: sección 4 (datos y firmas), 6 (validaciones anti-exploit), 10 (criterios de aceptación), 11 (plan de prueba) y 12 (tareas).

---

## 2. Qué manda cuando dos documentos no coinciden

1. **Lo que el equipo decida y anote en la sección 5 de este README.** Siempre gana.
2. **Números** (velocidades, tiempos, costos, probabilidades): manda el **balance** (`balance-economia.md` y `balance-config.csv`). Los valores de la sección 9 de cada spec eran provisionales y están marcados "PENDIENTE (balance)".
3. **Estructura técnica** (remotes, atributos, esquema de datos): mandan los **cambios de contrato de las specs de la Skill 2** sobre la Skill 1, porque son posteriores y cada uno explica su motivo.
4. **Reglas de juego:** manda el **GDD**. Lo que el GDD no dice no se inventa: queda como PENDIENTE hasta que el equipo decida.

---

## 3. Contradicciones conocidas

### 3.1 Alcance

| Tema | Un documento dice | Otro dice | Qué hacer |
|---|---|---|---|
| Número de etapas | GDD, Skill 1, las 4 specs y UI/assets: **3 etapas** | Balance: **8 etapas**, y recomienda lanzar con 6 | Decidir. Ver sección 4. |
| Número de especies | GDD y specs: **6 a 9** | Balance: **16** (2 por etapa) o 8 con la alternativa (b) de V-30 | Sale de la misma decisión. |
| Dónde va el Cóndor | Balance: etapa 4, como especie común | UI/assets: etapa 2, como la rara de los Intermedios (para encajar en 3 etapas) | Se resuelve con V-30. |
| Nidos por etapa | Spec Vuelo: 4 en cada etapa | Balance: 4, 4, 3, 3… | Usar el balance. |

### 3.2 Números (gana el balance)

| Valor | Spec (provisional) | Balance (usar este) |
|---|---|---|
| Velocidad base de vuelo y picada | Por clase: 50/80, 75/120, 105/170 | Por etapa: 50/75 en la 1 y +12 % por etapa |
| Mejora por nivel | +6 % | +2,5 % |
| Tope de niveles | 5, 10 y 15 por clase | 10 en la etapa 1 y +2 por etapa |
| Costo de mejora | 25, 150, 800 × 1,6 por nivel | Tabla por especie (320 el primer nivel de la especie 1) |
| Tirada de estadísticas iniciales | 0,9 a 1,1 | 0,98 a 1,02 |
| Multiplicador Oro / Diamante | ×3 / ×10 | ×2 / ×5 |
| Eclosión (tutorial, etapas 1, 2, 3) | 20 s, 60 s, 240 s, 600 s | 60 s, 90 s, 150 s, 240 s |
| Velocidad de las madres (etapas 1 a 3) | 55, 85, 120 | 58, 103, 116 |
| Altura de las etapas | 80–180, 300–420, 560–700 | Nidos a 150, 350 y 550 studs |
| Reaparición de huevos (etapas 1 a 3) | 30, 60, 120 s | 30, 45, 60 s |
| Ataque: cooldown frente a aturdimiento | Cooldown igual o menor que el aturdimiento (ej. 1,5 s y 2,5 s) | Cooldown siempre 1,5 s mayor que el aturdimiento (3,0 / 3,5 / 4,0 s), para no encadenar golpes |
| Alcance del ataque | 12, 18, 24 studs | 12, 16, 20 studs |
| Costo de ampliar la granja | 100, 300, 800… | 700, 2.100, 6.300… (×3 por nivel) |
| Precio de venta | 40, 250, 1.200 por clase | 5 minutos del ingreso de ese animal |
| Precios en Robux | 19, 29 y 99 R$ | Escalera por etapa (desde 5 R$), con un tope del 30 % en mejoras |

### 3.3 Estructura técnica (ganan las specs)

| Tema | Skill 1 dice | La spec lo cambia a |
|---|---|---|
| Estado de la madre | RemoteEvent `MotherStateChanged` | Atributos `MotherState` y `MotherTargetUserId` en cada nido (spec Vuelo). Así quien entra tarde ve a la madre bien. |
| Animal robado en el slot | Atributo `InTransit` | Atributo `Status` con `Home`, `Mounted` o `InTransit` (spec Granja) |
| Compras sin objetivo válido | No existía | Campo nuevo `purchases.credits` en el DataStore (spec Economía) |
| Avisos de robo | `NotifyCode` sin ellos | Se añaden `AnimalStolen`, `AnimalRecovered`, `AnimalLost` y `AnimalGained` (spec PvP) |

### 3.4 Skills

| Tema | Problema | Arreglo propuesto |
|---|---|---|
| Skill 3, regla de Config | Dice "todos los números en `Shared/Config`" | Las probabilidades, las tolerancias anti-trampa y los productos van en `ServerStorage/ServerConfig` (supuesto S-23 de la Skill 1); si no, el cliente los puede leer. Corregir esa línea antes de usarla. |
| Textos de las skills | En `skills/` solo están la Skill 3 y la de UI/assets | Subir también el texto de la Skill 1, la Skill 2 y la de Balance, para poder regenerar documentos. |

---

## 4. La decisión de las etapas: ¿3 u 8?

Con los números del balance, sin pagar Robux:

| Hito | Tiempo de juego |
|---|---|
| Primer animal | 2 min |
| Llega a la etapa 2 | 31 min |
| Llega a la etapa 3 | 2 h |
| Llega a la etapa 6 | 12,6 h |
| Llega a la etapa 8 | 24 h |
| Ya no queda nada que comprar con 8 etapas | 54 h |
| Ya no queda nada que comprar con 6 etapas | unas 38 h |

**Con solo 3 etapas, un jugador llega a la última en unas 2 horas** y le quedan pocas horas de mejoras antes de quedarse sin objetivos. Para un juego de Roblox que quiere que la gente vuelva, se queda corto.

Pero cada etapa extra no es gratis: pide su ambientación, sus nidos, su huevo, su madre y sus especies. La tabla de producción de UI/assets ya da unos 23 días de 3D solo para 3 etapas, más de lo que cabe en 3 a 4 semanas.

Opciones:

1. **3 etapas en el MVP y el resto por actualizaciones.** Lo más rápido de construir, pero el contenido se acaba en una o dos tardes.
2. **6 etapas al lanzar al público (lo que recomienda el balance)**, con las 7 y 8 (dragones) para la Actualización 1. Unas 38 horas de contenido, pero el doble de arte.
3. **Intermedia: el código y los datos preparados para 8 etapas desde el principio, el playtest interno con 3, y el lanzamiento público cuando estén las 6.** Las etapas son datos (una fila en Config y una carpeta en el mapa), así que añadirlas después no cambia el código. Para que el arte alcance, una especie por etapa (V-30, alternativa b).

Mi recomendación es la 3. Prueban rápido si el juego es divertido con 3 etapas, y no lanzan al público algo que se acaba en 2 horas. **Decisión del equipo: PENDIENTE.**

---

## 5. Decisiones del equipo

Anoten aquí cada decisión con fecha. Esta tabla manda sobre todos los documentos.

| Fecha | Código | Decisión |
|---|---|---|
| 2026-11-16 | Alcance | MVP opción B |
| | Etapas | PENDIENTE (sección 4) |
| | V-30 | PENDIENTE: lista de especies |
| | … | |

---

## 6. Lo que todos deben tener en cuenta

- **El servidor manda.** Dinero, tiempos, probabilidades, aciertos y dueños se calculan en el servidor; el cliente solo pide.
- **Nada de números sueltos en el código.** Todo va en Config: `Shared/Config` si el cliente puede verlo, `ServerStorage/ServerConfig` si no.
- **Los Remotes se crean a mano en Studio**, con los nombres exactos del contrato, nunca desde código.
- **Nombres exactos.** Los scripts buscan modelos, carpetas y atributos por nombre. La sección 10 de `ui-ux-assets-mvp.md` dice qué trae cada modelo y qué atributos pone el servidor y no se tocan.
- **No inventar reglas.** Si algo no está decidido, se programa o se construye con el valor provisional de Config y se marca `PENDIENTE` con su código.
- **Un solo lugar para los datos.** Solo `DataService` lee y escribe el guardado.
- **Pensar en móvil.** Cada acción tiene botón táctil y se prueba en teléfono, no solo en PC.
- **Probar siempre en servidor local con 2 o 3 jugadores** antes de dar algo por terminado.

---

## 7. Orden de trabajo

### Paso 0. Cerrar decisiones (antes de programar)

Bloquean el inicio. Ordenadas por urgencia:

| Código | Qué decidir | A quién bloquea |
|---|---|---|
| Etapas | 3, 6 u 8 (sección 4) | 3D, balance, mapa |
| V-30 | Lista de especies y su clase | 3D, `SpeciesConfig`, eclosión |
| T-04 | Tamaño del mapa y altura de las etapas | Mapa en gris, vuelo, madres |
| P-02 | Corral físico o inventario | Plantilla de parcela, menú de granja |
| T-02 y V-28 | Fórmula de velocidad (el balance ya propone una) | Vuelo y validador |
| P-05 | Nidos por etapa y huevos por nido (el balance ya propone) | Mapa de etapas |
| V-25 | Dinero pasivo automático o manual | Economía e interfaz |
| P-01 | Si las variantes y el kg cambian estadísticas o solo dinero y aspecto | Eclosión, ficha de animal |
| T-01 | Rol y horas de cada uno de los 5 | Backlog y sprints |

Las demás (P-03, P-04, V-01, T-09, V-26, T-19…) se pueden decidir durante el desarrollo, antes de la fase que las usa.

### Paso 1. Ordenar el repo

1. Hacer merge de `docs/arquitectura` a `develop` y a `main`.
2. Subir `docs/ui-ux-assets-mvp.md` y la carpeta `skills/`.
3. Pasar los números del balance a las specs, o al menos dejar claro que manda el balance (sección 2).
4. Corregir la regla de Config de la Skill 3 (sección 3.4).

### Paso 2. Backlog y sprints

Generar el último documento de planeación con la skill de Producer: historias, sprints semanales, carga por persona, ruta crítica, plan de QA y playtests. Necesita T-01.

### Paso 3. Construir por fases

Orden de la Skill 1, sección 4. Cada fase se programa con la Skill 3 y se prueba en servidor local antes de pasar a la siguiente. El arte avanza en paralelo según la tabla de producción de UI/assets (sección 11).

| Fase | Qué se construye | Docs que usa | Pendientes que deben estar decididos | Arte en paralelo |
|---|---|---|---|---|
| 0. Esqueleto | Árbol del Explorer, `Main`, `ClientMain`, Remotes, `RemoteGuard`, mapa en gris con 10 porciones | Skill 1 | T-04 (provisional sirve) | Mapa y parcela en gris |
| 1. Datos y estado | Guardado, estado del jugador, réplica, HUD con dinero | Spec Economía (EC-01 a EC-05) | — | HUD base |
| 2. Vuelo | Montar, volar, cámara, controles táctiles, validador en modo registro | Spec Vuelo (VN-01 a VN-09) | T-02, V-28 | Etapas en gris, primeros modelos de especie |
| 3. Granja y economía | Porciones, eclosión, animales, venta, mejoras, capacidad | Spec Granja, spec Economía, balance | P-02, P-06, P-01, V-25 | Menú de granja, eclosión, huevos |
| 4. Nidos y madres | Nidos, llevar y entregar huevos, madres, árbol tutorial | Spec Vuelo (VN-10 a VN-16) | P-05, V-01 | Nidos, madres, árbol tutorial |
| 5. Combate | Ataque, inconsciencia, huevo suspendido; el validador empieza a corregir | Spec PvP (PV-04 a PV-09) | P-04 | VFX de combate |
| 6. Día/noche y robo | Ciclo, protección de granjas, robo de animales, avisos | Spec PvP (PV-01 a PV-03, PV-10 a PV-14) | P-03, V-20 | Luz de día y noche, notificaciones |
| 7. Clima y Robux | Tormenta, mutaciones, compras | Spec Economía (EC-10 a EC-15) | T-09, V-26, T-19 | Tienda, VFX de clima |
| 8. Endurecimiento | Ajuste anti-trampa, 10 granjas llenas, móvil, desconexiones, cierre de servidor | Todas | — | Ambientación final |

### Paso 4. Playtests

Interno al terminar las fases 4 y 6; externo con 6 a 10 personas en la fase 8. Métricas: tiempo hasta el primer animal, robos por noche y cuántos abandonan en los primeros 5 minutos.

---

## 8. Cómo usar las skills

Orden en que se generaron los documentos. Cada skill lee los anteriores:

1. **Skill 1, Arquitectura técnica** → `arquitectura-tecnica-skill1.md`
2. **Skill 2, Especificación por sistema**, un sistema a la vez → `skill2-spec-*.md`
3. **Balance y economía** → `balance-economia.md` y `balance-config.csv`
4. **UI/UX y lista de assets** → `ui-ux-assets-mvp.md`
5. **Producer: backlog, sprints y QA** → pendiente
