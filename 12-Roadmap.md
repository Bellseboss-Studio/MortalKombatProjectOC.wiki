# Roadmap y estado del diseño de combate

Esta página es el **estado vivo** del diseño de combate. Si algo no está acá, no está decidido.

Última actualización: octubre 2026 (post demo v0.2.0).

---

## Objetivo del próximo demo

> **El combate tiene que tener personalidad.**

Y "personalidad" no es una sensación: son tres criterios que se responden mirando a alguien jugar.

| Criterio | Test | Pasa si |
|---|---|---|
| **Reconocible** | Clip de 10s a alguien que no jugó | Puede nombrar **1 cosa única** |
| **Elegible** | 10 min jugando, después: "¿cuál preferís y por qué?" | Articula una preferencia **con razón** |
| **Explicable** | "¿Qué es el flip?" en una frase | Lo cuenta **sin que se lo expliques** |

Si falla el segundo, los estilos no se diferencian. Si falla el tercero, la ficción no aterrizó.

---

## El jugador

### Identidad
Leena es una **tarkatana criada por monjes shaolin**. Aprendió el estilo **Mantis** para contener la sangre tarkatan. No siempre puede.

- **Mantis** — control, precisión, corto alcance. Bloqueo + parry.
- **Tarkatana** — salvaje, daño, largo alcance. Agarre + lunge.
- **El flip** — pierde la compostura y pasa al estado salvaje.

### El medidor de compostura
No mide salvajismo: mide **presión de contención**. No es "se está poniendo salvaje", es "está aguantando".

| Evento | Compostura |
|---|---|
| Parry + contra (Mantis) | +6 |
| Golpe (Tarkatana) | +8 |
| Recibir golpe | +10 |
| Reposo / retroceso | −12/s (tras grace delay de 0.4s) |
| Flip | 100 |
| Duración del flip | ~6s |
| Al salir | vuelve a ~35 (no vuelve limpia) |

### El flip
**No es un sistema nuevo: es la gramática con las reglas rotas.** Perder el control = perder la disciplina.

| Regla normal | En el flip |
|---|---|
| No repetir | Desactivado |
| Ventana de cancel | A la mitad |
| Cambio de estilo | Bloqueado |
| Bloqueo / parry | Ninguno |
| Daño / velocidad | Arriba |
| Turn speed / precisión | Abajo |

**Salida:** por timer, **o antes si rematás a alguien**. Si no remata: ~0.8s vulnerable y vuelve a ~35.

**Animaciones: una sola.** `FLIP_TRANSITION` (~0.5s): freeze 0-100ms → compresión 100-300ms → apertura máxima 300-450ms → asienta en crouch feral. Silueta cerrada → abierta.

### Los verbos por estilo

| Botón | Mantis | Tarkatana |
|---|---|---|
| Dash | **Parry + contra** | **Lunge magnético** |
| Defensa | **Bloqueo** (guardia) | **Agarre** (con armadura de 1 golpe) |
| Cierre | Guard break / parry | Launcher / agarre |

> **Mantis = reacción. Tarkatana = predicción.**

---

## La gramática de combos

**Chain/cancel con regla de no repetir.** Misma gramática, distinto vocabulario: mismo esqueleto de 3 slots (opener → filler → closer), mismos botones; lo que cambia son los movimientos.

1. **Ventana asimétrica:** al conectar ~200ms; al fallar o si el enemigo bloquea ~100ms. *La ventana es el premio por conectar.*
2. **Reset:** neutro ~0.45s, recibir golpe, morir el target, cambiar de estilo. *La cadena es un recurso.*
3. **No repetir** dentro de una cadena. La "repetición" se resuelve con una animación distinta (jab → 1-2).
4. **Cambio de estilo mid-combo:** permitido, solo en ventana de cancel, y **consume un slot**.
5. **Input inválido:** se descarta y el buffer se limpia al terminar la cadena. *El buffer es una promesa.*
6. **Dirección vs cadena:** la dirección **nombra** el ataque; la ventana **decide** si encadena. Una sola lookup: `matrix[stance][currentMove][inputVariant]`.
7. **Techo:** damage scaling (~100/90/80/70, piso 50) **+ bonus de ender**.

**La matriz es por estilo.** Ahí vive la personalidad.

---

## El piso de combate

**El trío es un triángulo, no una lista:** bloqueo > ataque > agarre > bloqueo. Con dos de tres, los otros dos se caen.

### Bloqueo
- **Hold + medidor de guardia** (no chip). Guardia rota → stagger ~0.8s.
- Recupera solo **fuera de presión**, delay ~0.6s (misma regla que la compostura → componente compartido).
- **Solo frontal.** En multitud, quedarte quieto te deja la espalda regalada.
- **Slow strafe:** 30-40% de `runSpeed` (~3 m/s) y turn speed bajo (~300-400 vs 1500).
- **El que tiene el token de ataque es el target del bloqueo** (soft auto-face, sin botón).
- Balance: **confiable en 1v1, malo en multitud.**

### Agarre
- Es **el botón de defensa de Tarkatana**. Armadura de 1 golpe en el startup.
- **Termina en lanzamiento.**
- **Lanzamiento solo del jugador.** Comunes sí; miniboss solo scripteado; jefe nunca.
- **Impacto simétrico**, menos para el que lanzó.

### Guard break
Rompe la guardia, no el combo. Guard break + remate = el momento de la fatality.

---

## Los enemigos

**El roster es un currículum:** cada enemigo tiene que forzar una respuesta distinta del kit. Si dos se contestan con el mismo botón, sobra uno.

| Enemigo | Pregunta | Respuesta |
|---|---|---|
| Bob bloqueador | "¿cómo abro una guardia?" | guard break / agarre |
| Bob rápido | "¿puedo reaccionar?" | parry / lunge |
| Bob pesado | "¿aguanto o esquivo?" | bloqueo + castigo |
| Gordo | "¿qué hacés cuando no podés bloquear?" | pegarle primero |
| Soldado | "¿cómo entro a alguien con más alcance?" | espaciado |
| Kaoro | todo junto | todo |

### Bob
Un prefab, **tres perfiles**. Misma malla, misma FSM, distintos parámetros. Es el **banco de pruebas**: si Bob no enseña algo, ese algo no está bien diseñado. Se distingue por color + escala + comportamiento. **2 clips nuevos.**

### Gordo
Nativo de mazmorra. **Un solo movimiento: el agarre.**
- **El agarre es su fuerza Y su única apertura:** wind-up ~700ms, interrumpible por cualquier golpe; si el lunge falla, recovery largo.
- Si el lunge choca contra otro enemigo, **se dañan los dos** (el lunge es un proyectil: mismo sistema que el lanzamiento). Si choca contra una pared, se stunnea solo.
- No lanza al jugador. No techeable, pero totalmente interrumpible.
- `DESPERATE` bajo 30% de vida: más rápido, sin clips nuevos.
- **Solo aparece en grupo.**

### Soldado
Miniboss con lanza. La lanza controla una línea; **de cerca no sirve**. El objetivo es meterse adentro y quedarse.
- Kit: estocada, barrido, carga, guardia de lanza. **Ninguno requiere el parry.**
- Fase 1 medido; fase 2 se le rompe la guardia y pelea como el jugador en Tarkatana.
- FSM por **tabla de distancias** (>4m carga / 2-4m estocada / <2m barrido o retroceso).

### Kaoro
Jefe final. **Cada fase cambia la pregunta, no los números.**

| Fase | Pregunta | Estilo |
|---|---|---|
| 1 | "¿cómo peleo contra la presión?" | **Mantis es rey** |
| 2 | "¿cómo rompo esto?" | **Tarkatana** — la compostura sube más rápido |
| 3 | "¿cuándo uso cuál?" | Ambos, leyendo sonido + visión |

En fase 2 **el jefe la empuja a perder el control**: el flip lo causa él.
El lenguaje de tells de la fase 3 **tiene que estar enseñado en la arena 1**.

### Las tres arenas
1. **Arena 1** — Bobs + Gordo. Enseña la trinidad y los estilos.
2. **Arena 2** — Soldado. Espaciado y fases.
3. **Arena 3** — Kaoro.

En las arenas de boss se pueden poner **adds como combustible de compostura**.

---

## Regla que aplica a todo

> **La solución elegante es un atajo, nunca una llave.**

Nada debe requerir el parry, el flip ni un estilo específico. El camino elegante ahorra **tiempo y vida**, no da **acceso**.

---

## Arquitectura

**Enemigo = lógica (perfil de datos + FSM) + adaptador visual.**

```
EnemyController (FSM)  →  IEnemyVisual  →  BobAdapter | GordoAdapter | CapsuleAdapter
        ↑
   EnemyDefinition (SO: hp, daño, timings, poise)
```

- **La lógica es dueña del timing; el visual se estira para encajar** (`clipLength / duración`, clamp ±30%).
- La lista de animaciones es un **contrato**, no una lista de archivos.
- Sin arte corre igual (`GreyBoxFx` + cápsula).
- **Límite honesto:** no retargetea animación entre esqueletos distintos.

**Bob es un test double de la capa visual**, no un enemigo.

---

## Producción

### Ya existe
`EnemyDefinition` ya tiene `maxHp`, `moveSpeed`, `aggroRadius`, `turnSpeed`, `attackRange`, `attackDamage`, `attackTell`, `attackRecovery`, `attackCooldown`, `poiseThreshold`, `staggerDuration`, `deathDelay`, `attackKind` y los campos de carga.

Hay 5 prefabs de enemigo: `Esbirro`, `Embestidor`, `Punalada`, `Tirador`, `Boss_Brute`.

> **Antes de crear nada nuevo: mapear el roster nuevo contra estos cinco.** `Embestidor` ya es una carga, `Punalada` ya es un ataque rápido, `Boss_Brute` ya tiene dos fases. Puede que no haga falta un sistema nuevo, sino extender el que hay.

### Animaciones pedidas
| Clip | Cuándo |
|---|---|
| `FLIP_TRANSITION` | ahora — estructural, no depende del balance |
| `REMATE` | ahora — idem |

**No pedir variantes de estilo tarkatano todavía**: dependen del balance y dejarían de ser definitivas.

### Placeholders de audio
Escalera de frecuencias: la importancia equivale a la altura en el espectro, y ningún evento a menos de ~200 Hz de otro.

| Evento | Frecuencia | Dur. | Onda |
|---|---|---|---|
| Parry | 1800 Hz | 50 ms | sine |
| Link (cancel) | 1200 Hz | 60 ms | sine |
| Hit normal | 440 Hz | 80 ms | saw |
| Bloqueo | 300 Hz | 120 ms | square filtrada |
| Fallo (drop) | 180 Hz | 90 ms | square |
| Agarre | 150 Hz | 150 ms | sine |
| Guard break | 120 Hz | 400 ms | noise |
| Flip | 80 Hz sostenido | 800 ms | sine + noise |
| Launcher | barrido 400→1200 Hz | 200 ms | saw |

Workflow: pitido placeholder → gameplay → el sound designer genera sobre lo que ya se siente bien. Nunca al revés.

---

## Orden de implementación

### Ya hecho (se adelantó por impacto)
- ✅ Input único + menú PC/Android (Pointer + Joystick + cursor automático).
- ✅ Acciones `Block` / `Grab` / `StanceSwitch` y wrapper regenerado.
- ✅ Cambio de estilo + **dash dual** (parry plantado / lunge incancelable).
- ✅ **Bloqueo + medidor de guardia + guard break** (lectura por tinte, sin HUD).
- ✅ **Agarre + lanzamiento** (aim por cono, solve balístico, targets de puzzle).
- ✅ **Desarme** (Mantis) y **rugido** (Tarkatana) en el mismo botón.
- ✅ `Player_v1.prefab` congelado + contrato de gating.

> Estos bloques eran baratos y de alto impacto, así que se hicieron antes que el pacing. El kit del jugador está **completo**.

### Lo que falta, en orden

**1. Gramática de combos + matriz por estilo** ← el hueco más grande
- Hoy en código sigue el sistema viejo: continuación única por paso, ventanas de ~107 ms y `attackSpeedScale = 1.5` encima de clips retimeados 6-7x.
- Falta implementar las 7 reglas ya diseñadas (ver *La gramática de combos* más arriba) y **escribir la matriz N×N por estilo**.
- Es la queja más fuerte del demo ("los combos no se sienten naturales") y **es donde vive la personalidad**: Mantis y Tarkatana tienen que encadenar distinto.

**2. Pacing y peso**
- Retiming de clips, hitstop diferenciado, camera shake (Cinemachine Impulse), landing recovery, targeting honesto.
- El tuning en vivo ya existe: **F3 → F5/F6** y los sliders de `DebugWindow` (`attackSpeedScale`, `attackReachScale`, `hitstopScale`, `cancelStartScale`, `maxTargetsOverride`).

**3. Presión enemiga**
- Tokens de ataque (1-2 atacan a la vez) + arquetipos.
- Sin esto, el bloqueo, el parry y el rugido no tienen contra qué lucirse, y **Tarkatana queda estrictamente mejor** porque no paga por no tener defensa.
- Incluye: estado `Thrown` real (hoy el enemigo lanzado sigue ejecutando su IA).

**4. Compostura + flip**
- El medidor de presión de contención y el estado salvaje. El rugido de Tarkatana ya es su andamio.

**5. Logger de inputs**
- Herramienta de medición para el tester y para tunear el feel.

---

## Falta decidir

- **Soldado:** ¿retrocede o se queda plantado?
- **Kaoro:** kit, FSM y clips. ¿La fase 2 se puede ganar sin flipear?
- **Adds:** ¿finitos o respawnean?
- **Cargas de fatality:** ¿de dónde se llenan? (propuesta: remates)
- **La matriz N×N concreta** por estilo.
- **¿Mantis bloquea mejor que Tarkatana?**
- **Agarre:** ¿contextual por enemigo o genérico?
- **TTK y números:** nada definido. "Limpiar rápido" vive ahí.
- **Cámara:** cómo se dispara el offset/zoom dinámico al entrar en combate.
- **Telemetría:** qué métricas definen que "se siente bien".

---

## Riesgos

- **El alcance.** El diseño completo es un trimestre, no un mes. El corte del mes es **Arena 1 + kit del jugador**.
- **Retiming (semana 3)** cambia ventanas de golpe, cancel y stagger enemigo. `ComboStep.duracion` tiene que quedar sincronizado con el largo del clip.
- **La cámara** es parte del sistema de combate: con bloqueo frontal, si el jugador no ve al que tiene el token, el sistema es injusto.
- **El audio es la mitad del feel** y sigue sin existir.
