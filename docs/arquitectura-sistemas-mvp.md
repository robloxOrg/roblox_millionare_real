# Arquitectura de sistemas — MVP Opción B

Fuente única: GDD (secciones 1 a 12). Los puntos de la Sección 12 no se resuelven aquí; aparecen marcados como pendientes.

---

# Documento 1 — Diagramas de flujo

Convención: los nodos con borde punteado son comportamientos que el GDD no define (remiten al Documento 3).

## Diagrama 1 — Core loop, robo de huevo, persecución de la madre y combate aéreo

```mermaid
flowchart TD
    subgraph CORE["Core loop"]
        A(["Jugador en su granja"])
        B{"¿Tiene al menos un animal?"}
        C["Selecciona un animal de su granja y se monta"]
        H["El huevo llega a la granja: inicia la eclosión"]
        U["Nace un animal (ver Diagrama 3)"]
        V["El animal genera dinero y se mejoran vuelo y picada"]
        W["Alcanza etapas más altas y huevos de mayor valor"]
    end

    subgraph TUTORIAL["Inicio del jugador"]
        T1["Trepa el árbol cercano con nido"]
        T2["Roba su primer huevo"]
        T3["Lleva el huevo a su granja"]
    end

    subgraph ROBO["Robo de huevo"]
        D["Vuela a la etapa deseada (todas abiertas)"]
        E["Localiza un nido con huevos y madre dormida"]
        F["Se acerca y mantiene presionada la tecla de recogida"]
        G{"¿Completa el tiempo de recogida?"}
        I["Recoge el huevo (máximo 1 por viaje)"]
    end

    subgraph MADRE["Persecución de la madre"]
        J["La madre despierta e identifica al ladrón"]
        K["La madre persigue al ladrón durante todo el regreso"]
        X1["La madre alcanza al ladrón: consecuencia NO definida (V-01)"]
        X2["Fin de la persecución al llegar a la granja: NO definido (V-02)"]
    end

    subgraph COMBATE["Combate aéreo"]
        L{"¿Otro jugador montado lo ataca y acierta?"}
        N["El atacado queda inconsciente: sin control, cae unos metros"]
        P["El atacado se recupera (sin inmunidad)"]
        O["El huevo queda suspendido en el punto del impacto"]
        Q{"¿Alguien lo recoge antes de que acabe el tiempo?"}
        R["El huevo regresa a su nido original"]
        S["El nuevo portador lleva el huevo hacia su propia granja"]
        X3["Objetivo de la madre tras el cambio de portador: NO definido (V-03)"]
    end

    M{"¿El portador llega a su granja con el huevo?"}

    A --> B
    B -- No --> T1
    T1 --> T2
    T2 --> T3
    T3 --> H
    B -- Sí --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G -- No --> E
    G -- Sí --> I
    I --> J
    J --> K
    K --> L
    K -.-> X1
    L -- No --> M
    M -- No --> K
    M -- Sí --> H
    M -.-> X2
    L -- Sí --> N
    N --> P
    N --> O
    O --> Q
    Q -- No --> R
    Q -- Sí --> S
    S -.-> X3
    S --> L
    H --> U
    U --> V
    V --> W
    W --> C

    classDef pendiente stroke-dasharray: 5 5
    class X1,X2,X3 pendiente
```

## Diagrama 2 — Ciclo día/noche, estado del corral, robo y recuperación de animal

```mermaid
flowchart TD
    subgraph CICLO["Ciclo día/noche (automático, compartido por todo el servidor)"]
        D1(["Día"])
        N1(["Noche"])
    end

    subgraph CORRAL["Estado del corral"]
        P1["Granja PROTEGIDA"]
        Q1{"¿El dueño está físicamente dentro de su corral?"}
        E1["Granja EXPUESTA"]
    end

    subgraph ROBO["Robo y recuperación de animal"]
        R1{"¿Otro jugador roba un animal?"}
        R2["El dueño original recibe una notificación"]
        R3["El ladrón transporta físicamente el animal hacia su propia granja"]
        R4{"¿El dueño persigue al ladrón y lo ataca con éxito?"}
        R5["El animal regresa automáticamente a la granja original"]
        R6{"¿El ladrón llega a su propia granja?"}
        R7["El animal queda en la granja del ladrón"]
        X1["Amanece con un robo en curso: NO definido (V-13)"]
        X2["El dueño vuelve al corral con el robo en curso: NO definido (V-14)"]
    end

    D1 -- "Termina el día" --> N1
    N1 -- "Termina la noche" --> D1
    D1 -- "Todas las granjas" --> P1
    N1 -- "Se evalúa cada granja" --> Q1
    Q1 -- Sí --> P1
    Q1 -- No --> E1
    P1 -. "De noche se reevalúa" .-> Q1
    E1 --> R1
    R1 -- No --> Q1
    R1 -- Sí --> R2
    R2 --> R3
    R3 --> R4
    R4 -- Sí --> R5
    R4 -- No --> R6
    R6 -- No --> R4
    R6 -- Sí --> R7
    R5 --> Q1
    R3 -.-> X1
    R3 -.-> X2

    classDef pendiente stroke-dasharray: 5 5
    class X1,X2 pendiente
```

## Diagrama 3 — Ciclo de eclosión, eventos climáticos (mutaciones) y progresión de stats

```mermaid
flowchart TD
    subgraph ECLOSION["Ciclo de eclosión"]
        E1(["El huevo llega a la granja"])
        E2["Inicia el tiempo de eclosión"]
        E3{"¿El jugador acelera la eclosión con Robux?"}
        E4["Eclosión acelerada"]
        E5{"¿Se cumplió el tiempo de eclosión?"}
        E6["Eclosiona: se elige el animal del pool del tipo de huevo según probabilidades"]
        E7["Características aleatorias: tamaño en kg, variante (Normal, Oro o Diamante) y estadísticas iniciales"]
        E8["Animal disponible en la granja"]
    end

    subgraph CLIMA["Eventos climáticos"]
        C1{"¿Ocurre un fenómeno climático en la zona de granjas?"}
        C2{"¿El fenómeno afecta a este huevo?"}
        C3["El huevo recibe una mutación (ej.: efecto de rayo)"]
        X1["Efecto de la mutación sobre el animal: NO definido (V-22)"]
    end

    subgraph PROGRESION["Progresión de stats"]
        S1["El animal genera dinero pasivo (según especie, etapa, variante y calidad)"]
        S2["Venta permanente del animal: da dinero y libera espacio"]
        S3["Dinero del jugador"]
        S4["Elige qué mejorar: Velocidad de vuelo o Velocidad de picada (independientes)"]
        S5{"¿Está por debajo del nivel máximo de su especie?"}
        S6["Paga con dinero o Robux y sube de nivel"]
        S7["Tope alcanzado: no admite más mejoras en esa estadística"]
        S8["Ampliación permanente de la capacidad de la granja (dinero o Robux)"]
        S9["Alcanza etapas más altas y escapa de madres más rápidas"]
        S10["Roba huevos de mayor valor"]
    end

    E1 --> E2
    E2 --> C1
    C1 -- No --> E3
    C1 -- Sí --> C2
    C2 -- No --> E3
    C2 -- Sí --> C3
    C3 --> E3
    C3 -.-> X1
    E3 -- Sí --> E4
    E3 -- No --> E5
    E4 --> E5
    E5 -- No --> C1
    E5 -- Sí --> E6
    E6 --> E7
    E7 --> E8
    E8 --> S1
    E8 --> S2
    S1 --> S3
    S2 --> S3
    S3 --> S4
    S3 --> S8
    S4 --> S5
    S5 -- No --> S7
    S5 -- Sí --> S6
    S6 --> S9
    S9 --> S10
    S10 --> E1

    classDef pendiente stroke-dasharray: 5 5
    class X1 pendiente
```

---

# Documento 2 — Requerimientos funcionales (FRD)

Convenciones:

- Cada requerimiento cita la sección del GDD de la que sale.
- ⏳ indica que la regla está confirmada pero su valor o detalle depende de un punto pendiente (P-xx) o de un vacío (V-xx) del Documento 3.

## 1. Sistema de Granja

**Parcelas e inicio del jugador**

- [REQ-01] El sistema debe asignar a cada jugador una granja individual (1 por jugador), con forma de porción, ubicada alrededor de la zona central de vuelo de un mapa circular. (GDD §2, §2.1, §11)
- [REQ-02] El sistema debe admitir entre 6 y 10 jugadores por servidor y permitir ajustar ese número. (GDD Concepto general, §9)
- [REQ-03] El sistema debe hacer aparecer al jugador nuevo en su granja, sin animales ni huevos. (GDD §10)
- [REQ-04] El sistema debe ubicar cerca de la granja un árbol con un nido, que el jugador nuevo pueda trepar para robar su primer huevo. (GDD §10) ⏳ V-06

**Eclosión**

- [REQ-05] El sistema debe permitir colocar en la granja el huevo que el jugador transporta e iniciar su tiempo de eclosión al llegar. (GDD §2.1, §3.3) ⏳ P-06
- [REQ-06] El sistema debe generar, al cumplirse el tiempo de eclosión, un animal elegido del pool del tipo de huevo según sus probabilidades. (GDD §3.3)
- [REQ-07] El sistema debe asignar a cada animal recién nacido características aleatorias: tamaño en kilogramos, variante (Normal, Oro o Diamante) y estadísticas iniciales variables. (GDD §3.3) ⏳ P-01
- [REQ-08] El sistema debe mostrar el animal más grande cuanto mayor sea su tamaño en kg. (GDD §3.3)

**Gestión de animales**

- [REQ-09] El sistema debe permitir almacenar y organizar los animales dentro de la granja. (GDD §2.1) ⏳ P-02
- [REQ-10] El sistema debe permitir seleccionar un animal de la granja y montarse en él. (GDD §3.1)
- [REQ-11] El sistema debe permitir, desde la granja, mejorar las características de los animales y venderlos (reglas en REQ-46 a REQ-48). (GDD §2.1)
- [REQ-12] El sistema debe limitar la cantidad de animales de cada granja a una capacidad máxima. (GDD §7) ⏳ P-02
- [REQ-13] El sistema debe permitir ampliar de forma permanente esa capacidad máxima con dinero o con Robux. (GDD §7, §8)

**Protección del corral**

- [REQ-14] El sistema debe mantener protegidas todas las granjas durante el día. (GDD §6.2, §7)
- [REQ-15] El sistema debe, durante la noche, mantener protegida una granja solo mientras su dueño esté físicamente dentro de su corral, y dejarla vulnerable en caso contrario. (GDD §6.2, §7) ⏳ V-19
- [REQ-16] El sistema no debe usar puertas ni botones de cierre: la protección nocturna depende exclusivamente de la presencia del dueño. (GDD §7)

## 2. Sistema de Vuelo y Nidos

**Zona de vuelo y etapas**

- [REQ-17] El sistema debe dividir la zona central de vuelo en etapas por altura; en el MVP son 3: Básicos, Intermedios y Avanzados. (GDD §2.2, §11)
- [REQ-18] El sistema debe dar a cada etapa una ambientación característica, huevos exclusivos, especies diferentes y madres protectoras. (GDD §2.2)
- [REQ-19] El sistema debe aumentar la dificultad de robo y las recompensas económicas con la altura de la etapa. (GDD §2.2)
- [REQ-20] El sistema debe mantener todas las etapas abiertas desde el inicio, sin muros invisibles. (GDD §2.2)
- [REQ-21] El sistema debe hacer que alcanzar alturas superiores y escapar de las madres dependa de las mejoras del animal. (GDD §2.2) ⏳ V-07

**Animales de vuelo**

- [REQ-22] El sistema debe permitir volar montado en un animal, con Velocidad de vuelo y Velocidad de picada como estadísticas propias de cada animal. (GDD §4)
- [REQ-23] El sistema debe incluir en el MVP entre 6 y 9 especies, clasificadas en Iniciales (torcazas y aves básicas), Intermedios (águilas y cóndores) y Avanzados (especies especiales). (GDD §4, §11) ⏳ V-30

**Nidos, huevos y madres**

- [REQ-24] El sistema debe colocar en cada etapa nidos con huevos, cada uno con una madre dormida cerca. (GDD §3.1, §3.2) ⏳ P-05
- [REQ-25] El sistema debe diferenciar visualmente los tipos de huevo por tamaño, color y diseño. (GDD §3.3)
- [REQ-26] El sistema debe asociar a cada tipo de huevo un pool pequeño de animales posibles con distintas probabilidades. (GDD §3.3)
- [REQ-27] El sistema debe permitir recoger un huevo acercándose a él y manteniendo presionada una tecla durante un tiempo determinado. (GDD §3.1) ⏳ V-05
- [REQ-28] El sistema debe limitar el transporte a 1 huevo por viaje. (GDD §3.1)
- [REQ-29] El sistema debe, al robarse un huevo, despertar a la madre, identificar al ladrón y hacer que lo persiga durante todo el trayecto hasta su granja. (GDD §3.1, §3.2) ⏳ V-01, V-02
- [REQ-30] El sistema debe aumentar la velocidad de la madre con la etapa. (GDD §3.2)

## 3. Sistema de PvP/Robo

**Ciclo día/noche**

- [REQ-31] El sistema debe ejecutar un ciclo de día y noche automático y compartido por todo el servidor. (GDD §7) ⏳ P-03

**Combate aéreo y robo de huevos**

- [REQ-32] El sistema debe permitir que un jugador montado en un animal ataque a otro jugador en la zona de vuelo, lleve o no un huevo. (GDD §6.1) ⏳ V-11
- [REQ-33] El sistema debe impedir atacar a NPCs, incluidas las madres. (GDD §6.1)
- [REQ-34] El sistema debe determinar el ataque de cada animal según su especie y su rango (ej.: torcaza, picotazo básico y rápido; águila, picotazo con mayor alcance y rapidez). (GDD §4) ⏳ P-01, P-04
- [REQ-35] El sistema debe, cuando un ataque acierta, dejar al atacado inconsciente: sin control de movimiento, sujeto a gravedad y cayendo unos metros hasta recuperarse. (GDD §6.1) ⏳ P-04
- [REQ-36] El sistema no debe otorgar inmunidad a un jugador después de ser atacado. (GDD §6.1)
- [REQ-37] El sistema debe, si el atacado llevaba un huevo, dejarlo suspendido en el aire en el punto del impacto durante un tiempo determinado. (GDD §6.1) ⏳ V-08
- [REQ-38] El sistema debe permitir que cualquier jugador recoja el huevo suspendido. (GDD §6.1)
- [REQ-39] El sistema debe devolver el huevo a su nido original si nadie lo recoge antes de que termine ese tiempo. (GDD §6.1)

**Robo y recuperación de animales**

- [REQ-40] El sistema debe permitir, durante la noche, robar animales de las granjas vulnerables. (GDD §6.2) ⏳ V-16, V-17
- [REQ-41] El sistema debe exigir que el ladrón transporte físicamente el animal robado hasta su propia granja. (GDD §6.2) ⏳ V-12
- [REQ-42] El sistema debe notificar al dueño original cuando le roban un animal. (GDD §6.2)
- [REQ-43] El sistema debe permitir que el dueño original persiga al ladrón y, si lo ataca con éxito, devolver automáticamente el animal a su granja original. (GDD §6.2) ⏳ V-11

## 4. Sistema de Economía/Clima y Persistencia

**Economía**

- [REQ-44] El sistema debe generar dinero automáticamente por cada animal colocado en la granja. (GDD §5) ⏳ V-25
- [REQ-45] El sistema debe calcular ese dinero según la especie, la etapa de procedencia, la variante y la calidad del animal. (GDD §5) ⏳ P-01, V-24
- [REQ-46] El sistema debe permitir vender animales de forma permanente a cambio de dinero, liberando su espacio en la granja. (GDD §5)
- [REQ-47] El sistema debe permitir mejorar con dinero, de forma independiente, la Velocidad de vuelo y la Velocidad de picada de cada animal. (GDD §4)
- [REQ-48] El sistema debe aplicar a cada especie un límite máximo de niveles de mejora distinto. (GDD §4)
- [REQ-49] El sistema debe ofrecer con Robux, como compras opcionales, la aceleración de la eclosión, las mejoras de estadísticas y la ampliación de capacidad de la granja. (GDD §8, §11) ⏳ V-26
- [REQ-50] El sistema debe sostener una progresión abierta, sin punto final obligatorio. (GDD §1.1)

**Clima**

- [REQ-51] El sistema debe generar fenómenos climáticos en la zona de granjas. (GDD §3.4) ⏳ V-21
- [REQ-52] El sistema debe permitir que un fenómeno climático afecte a un huevo que esté eclosionando y le otorgue una mutación. (GDD §3.4) ⏳ V-22
- [REQ-53] El sistema debe soportar fenómenos con efecto probabilístico, como la tormenta del GDD con probabilidad de caída de rayo que otorga el efecto de rayo. (GDD §3.4)

**Persistencia**

- [REQ-54] El sistema debe guardar de forma permanente (DataStore) los animales, el dinero, las mejoras y los avances de cada jugador. (GDD §9) ⏳ V-29
- [REQ-55] El sistema debe conservar de forma permanente las ampliaciones de capacidad de la granja. (GDD §7)

## Fuera del alcance del MVP

- Animales Superiores (dragones y criaturas especiales). (GDD §4)
- Eventos como el huevo exótico cada 5 horas. (GDD §6.3)
- Intercambios entre jugadores: sin decidir (P-07).

---

# Documento 3 — Checklist de decisiones pendientes

## A. Los 7 puntos de la Sección 12

- [ ] **P-01 · Variantes y rangos.** ¿El tamaño en kg sube estadísticas o es solo visual? ¿Oro y Diamante suben estadísticas o son solo visuales? ¿Qué es exactamente el "rango" del animal? Bloquea: REQ-07, REQ-34, REQ-45.
- [ ] **P-02 · Capacidad de la granja.** ¿Todos los animales están físicos en el corral o hay inventario activo/inactivo? Bloquea: REQ-09, REQ-12, REQ-13.
- [ ] **P-03 · Día y noche.** Duración exacta de cada fase. Bloquea: REQ-31.
- [ ] **P-04 · Ataques.** Cooldown, distancia e hitbox, y duración exacta del aturdimiento. Bloquea: REQ-34, REQ-35.
- [ ] **P-05 · Huevos en los nidos.** Disponibilidad y respawn. Bloquea: REQ-24.
- [ ] **P-06 · Eclosión.** Tiempos exactos por etapa y límite de huevos eclosionando a la vez. Bloquea: REQ-05.
- [ ] **P-07 · Intercambios.** ¿Habrá trade entre jugadores en el MVP?

## B. Vacíos lógicos detectados en los flujos

**Nidos y madres**

- [ ] **V-01** ¿Qué pasa cuando la madre alcanza al ladrón? El GDD define la persecución, no su consecuencia.
- [ ] **V-02** ¿Cuándo y cómo termina la persecución al llegar el ladrón a su granja, y cómo vuelve la madre a su nido y a dormir?
- [ ] **V-03** ¿A quién persigue la madre cuando el huevo cambia de portador, queda suspendido o regresa al nido?
- [ ] **V-04** Si a un mismo nido le roban varios huevos distintos jugadores, ¿cómo se comporta su única madre?
- [ ] **V-05** Recogida del huevo: ¿cuánto dura mantener la tecla, qué la interrumpe, y la madre despierta al empezar o al completar?
- [ ] **V-06** Árbol del tutorial: ¿tiene madre?, ¿es uno por granja?, ¿sigue disponible después del primer huevo? ¿Qué pasa con un jugador que se queda sin animales (por venta o por robo)?
- [ ] **V-07** ¿Con qué mecanismo exacto las estadísticas limitan la altura alcanzable, si no hay muros invisibles?

**Combate aéreo**

- [ ] **V-08** ¿Cuánto dura el huevo suspendido? ¿Puede recogerlo quien ya lleva otro huevo (regla de 1 por viaje)? ¿Puede atacar quien lleva un huevo?
- [ ] **V-09** ¿Qué pasa con el huevo si su portador se desconecta, se desmonta o reaparece?
- [ ] **V-10** Un jugador inconsciente que cae: ¿qué ocurre si toca el suelo antes de recuperarse? El GDD no define daño ni vida.
- [ ] **V-11** ¿Dónde termina la "zona de vuelo" para efectos de ataque? ¿Se puede atacar sobre las granjas o a un jugador a pie? De esto depende que el dueño pueda recuperar su animal (REQ-43).

**Robo nocturno de animales**

- [ ] **V-12** ¿Cómo transporta el ladrón el animal (a pie, montado), cuántos a la vez, y puede llevar huevo y animal al mismo tiempo?
- [ ] **V-13** ¿Qué pasa si amanece con un robo en curso?
- [ ] **V-14** ¿Qué pasa si el dueño vuelve a su corral cuando el ladrón ya tomó el animal?
- [ ] **V-15** ¿Qué pasa si un tercero ataca al ladrón? ¿El animal vuelve al dueño, queda libre o sigue con el ladrón?
- [ ] **V-16** ¿Qué animales son robables: el que el dueño está montando, los huevos en eclosión, todos? ¿Con qué acción se roba y hay límite por noche?
- [ ] **V-17** ¿Qué pasa si la granja del ladrón está llena al llegar? (depende de P-02)
- [ ] **V-18** ¿Qué pasa si el dueño o el ladrón se desconectan durante el robo? ¿La granja de un jugador que sale queda expuesta de noche?
- [ ] **V-19** ¿Qué cuenta como "dentro del corral" (toda la porción o un área concreta)? ¿Un dueño inconsciente dentro sigue protegiéndola?
- [ ] **V-20** Confirmar que el animal cambia de dueño de forma permanente cuando el ladrón llega a su granja; el GDD lo da a entender pero no lo dice.

**Eclosión y clima**

- [ ] **V-21** Fenómenos del MVP: ¿cuáles, con qué frecuencia y si afectan a todas las granjas o solo a algunas?
- [ ] **V-22** ¿Qué efecto tiene la mutación en el animal que nace? ¿Un huevo puede acumular varias?
- [ ] **V-23** ¿La eclosión avanza con el jugador desconectado? ¿Qué pasa si llega un huevo o eclosiona uno y no hay espacio? (depende de P-02 y P-06)

**Economía y monetización**

- [ ] **V-24** "Calidad" aparece como factor del dinero pasivo y no está definida.
- [ ] **V-25** Dinero pasivo: ¿se acumula con el jugador desconectado?, ¿se cobra solo o hay que recogerlo?, ¿un animal montado o robado en tránsito sigue generando?
- [ ] **V-26** Robux: ¿la aceleración de eclosión es instantánea o parcial? ¿Las mejoras con Robux respetan el límite de niveles de la especie? ¿Cuáles son exactamente las compras "básicas" del MVP?
- [ ] **V-27** ¿De qué depende el precio de venta de un animal?
- [ ] **V-28** ¿Las mejoras de vuelo y picada se suman sobre las estadísticas iniciales aleatorias del animal?

**Servidor y persistencia**

- [ ] **V-29** ¿En qué momentos se guarda? En especial: huevo en tránsito, huevo en eclosión con mutación y robo de animal completado (afecta a dos jugadores).
- [ ] **V-30** Número exacto de especies (6 a 9), reparto por etapa y cuántas variantes entran al MVP.
- [ ] **V-31** Asignación de porciones: ¿qué pasa con la granja al entrar y salir jugadores, y con menos de 6 conectados?
