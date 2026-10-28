# Épica: gramática de combos + matriz por estilo

> Change `combo-grammar`. Artefactos completos en Engram: `sdd/combo-grammar/{proposal,spec,design,tasks}`.
> Esta página es el resumen para no perder el alcance.

---

## El problema

El combate no se siente natural. Hoy en `PlayerCombat.cs` corre el sistema viejo:

- **Continuación única por paso** (el jab solo sigue en ligero).
- Ventanas de cancel de **~107 ms**.
- `attackSpeedScale = 1.5` en el asset, **encima** de clips retimeados 6-7x.

Es la queja más fuerte del demo v0.2.0 y el prerequisito del bloque de identidad: sin gramática, la matriz por estilo no tiene dónde vivir.

---

## Las reglas (diseño cerrado)

1. **Ventanas asimétricas** — ~200 ms al conectar; ~100 ms al fallar o si el enemigo bloquea.
2. **Reset de cadena** — neutro ~0.45 s, recibir golpe, morir el target, cambiar de estilo.
3. **No repetir** — un ataque no se repite dentro de la cadena; se habilita al resetear.
4. **Cambio de estilo mid-combo** — solo dentro de la ventana de cancel y **consume un slot**.
5. **Input inválido** — se descarta; el buffer se limpia al cerrar la cadena (sin ataque fantasma).
6. **Lookup única** — `matrix[stance][currentMove][inputVariant]`. La dirección **nombra** el ataque, la ventana **decide** si encadena. Variante inexistente = neutral.
7. **Damage scaling + bonus de ender** — 100/90/80/70 con piso 50 %, y bonus al cerrar.

**Matriz por estilo**: las transiciones son **dato** (SO), no código. Mantis y Tarkatana encadenan distinto.

---

## Restricción que manda

> **La V1 (`Player_v1.prefab`) no puede cambiar de comportamiento.**
> Sin `PlayerStance` (o con la gramática deshabilitada) el jugador se comporta **exactamente** como v0.2.0.
> Mismo patrón de gate que `AllowsDashParry`.

---

## Tareas

### Fase 0 — refactors sin conducta nueva
| # | Tarea | Líneas | Cierre |
|---|---|---|---|
| T0.1 | Split de `PlayerCombat` en 3 partials (solo mover) | ~1457 movidas | V1 y V2 idénticas |
| T0.2 | Extraer `ComboChainState` | ~200 | ídem |
| T0.3 | Extraer `ComboResolver` legacy 1:1 (`// LEGACY (V1)`) | ~200 | ídem |

### Fase 1 — datos
| # | Tarea | Líneas |
|---|---|---|
| T1.1 | `StanceComboMatrix` + tipos (`ComboRole`, `HitOutcome`, `ComboMoveRef`, `MatrixEntry`, `MatrixRow`) | ~180 |
| T1.2 | Assets `Stance_Mantis` / `Stance_Tarkatana` vacíos | ~80 |

### Fase 2 — gate y política
| # | Tarea | Líneas |
|---|---|---|
| T2.1 | Gate en `PlayerStance` (`AllowsComboGrammar`, `CanSwitchStanceNow`, `OnStanceChanged`) | ~40 |
| T2.2 | `TakeHit → HitOutcome` | ~20 |
| T2.3 | API de `ComboChainState` (slots, usados, buffer, reset) | ~120 |
| T2.4 | Gramática en `PlayerCombat.Combo.cs` (lookup, ventanas, no-repetir, resets, estilo mid-combo) | ~300 |
| T2.5 | `AppliedDamage` (scaling + ender) | ~40 |

### Fase 3 — wiring y contenido
| # | Tarea | Líneas |
|---|---|---|
| T3.1 | Asignar matrices en `Player.prefab` (V1 intacto) | ~20 |
| T3.2 | **Contenido mínimo**: Mantis `L → Forward → Ability`; Tarkatana `H → 1 → Launcher_L` | ~120 |
| T3.3 | Playtest de cierre contra los 5 Success Criteria | 0 |

### Fase 4
| # | Tarea | Líneas |
|---|---|---|
| T4.1 | Limpieza y comentarios `// LEGACY (V1)` | ~30 |

**Cadena crítica:** T0.1 → T0.2 → T0.3 → T1.1 → T2.4 → T2.5 → T3.1 → T3.2 → T3.3.
**Paralelizables:** T1.2 y T2.1/T2.2 (tras T1.1), T2.3 (tras T0.2).

---

## Review Workload Forecast

- **Total:** ~4.100 líneas contadas (1.457 son movimiento), ~1.100 de lógica real.
- **Archivos:** 5 `.cs` nuevos + 2 `.asset` nuevos; 4 modificados.
- **Chained PRs recommended: Sí**
- **400-line budget risk: Alto**
- **Decision needed before apply: Sí**

### Slices propuestos
1. **PR1 — split** de `PlayerCombat` (movimiento mecánico; rename-detection o `size:exception`).
2. **PR2 — estado + resolver** (`ComboChainState`, `ComboResolver`).
3. **PR3 — datos + gate** (SO, tipos, assets, gate de `PlayerStance`, `HitOutcome`).
4. **PR4 — gramática, daño y wiring** (root-only, V1 intacta).
5. **PR5 — contenido + playtest**.

---

## Criterios de cierre

1. Conectar abre ~200 ms; fallar o contra bloqueo ~100 ms.
2. El reset funciona por las 4 vías (neutro, golpe recibido, target muerto, cambio de estilo).
3. No se repite un ataque dentro de la cadena.
4. El cambio de estilo mid-combo consume slot.
5. **`Player_v1.prefab` se comporta igual que v0.2.0** en todo.
