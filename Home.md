# Kit de autoría — MortalKombatProjectOC

Esta wiki explica cómo armar niveles con las herramientas del rebuild: cámaras, cinemáticas, flow, enemigos, muros, saltos y hazards.

El objetivo es que puedas construir una sala o una arena **sin depender de nadie**, colocando prefabs y cableando referencias de escena.

---

## La regla número uno: prefab ≠ escena

Un **prefab** es un asset. Vive en `Assets/` y se puede arrastrar a cualquier escena.

Una **referencia de escena** apunta a un objeto que existe solo en esa escena.

> **Un prefab NO puede guardar una referencia a un objeto de escena.**

Esto significa que, al colocar un prefab, algunas referencias van a estar vacías y las tenés que cablear vos. En cada página te digo exactamente cuáles.

Ejemplo: el prefab `CameraZone` no puede saber cuál es la `RoomVcam` de tu sala. Lo colocás y después arrastrás la vcam al campo `vcam`.

---

## Dónde vive el kit

```
Assets/_MKRebuild/Prefabs/
  Cameras/   GameplayCamera, RoomVcam, CameraZone, BossVcam,
             BossTargetGroup, CameraDirector, ShotVcam
  Flow/      FlowDirector, FlowTrigger
  Boss/      BossEncounter, BossEntryZone, BossArena
  Enemies/   Boss_Brute, Embestidor, Esbirro, Punalada, Tirador
  World/     Wall, Ledge, Grabbable, Checkpoint, KillPit, SoftPit,
             HazardWall, EnemySpawner
  UI/        HUD, PauseMenu
  Actions/   KillAllEnemiesAction (ejemplo de acción de cinemática)
```

Inventario completo, con el cableado requerido de cada uno: **[Inventario de prefabs](08-Inventario-de-Prefabs)**.

---

## Capas (layers)

| Layer | Índice | Uso |
|---|---|---|
| `Default` | 0 | Suelo, props, geometría general |
| `Player` | 10 | Jugador |
| `Enemies` | 11 | Enemigos y boss |
| `Camera` | 12 | Cámaras |
| `Floor` | 13 | **Geometría que debe ocluir la cámara** (barreras, muros de arena) |
| `Targeting` | 14 | Aim assist |
| `Wall` | 15 | Solo muros que colisionan con el Player y nadie más |
| `Pelo` | 16 | Cabello |
| `CameraComposition` | 17 | Composición de cámara |

**Regla de oro para la cámara de boss:** la geometría que puede tapar la vista va en **`Floor`**. Es la única capa que colisiona con todo *y* está en el mask del Deoccluder. `Wall` no sirve para esto: la matriz del proyecto hace que `Default` y `Enemies` la ignoren.

---

## Índice

1. **[Cámaras](01-Camaras)** — cámara base, cámaras de sala, cámara de boss, zonas y blends.
2. **[Cinemáticas y Flow](02-Cinematicas-y-Flow)** — timelines, definiciones, eventos, actor y máquina de estados.
3. **[Pausa, muerte y respawn](03-Pausa-Respawn-y-Vida)** — menú, ControlLock, retry del boss.
4. **[Enemigos](04-Enemigos)** — prefabs, spawners y definiciones.
5. **[Muros, saltos y hazards](05-Muros-Saltos-y-Hazards)** — paredes, ledger, grabbables, pits.
6. **[Armar una sala](06-Armar-una-sala)** — paso a paso.
7. **[Armar una arena de boss](07-Armar-una-arena-de-boss)** — paso a paso.
8. **[Inventario de prefabs](08-Inventario-de-Prefabs)** — tabla completa.
9. **[Flow de escenas](09-Flow-de-Escenas)** — `SceneFlow`, boots, cadena y Build Settings.
10. **[Menú principal](10-Menu-Principal)** — cinemática, gamepad, Options y Credits.
11. **[Publicar en itch.io](11-Publicar-en-itch)** — workflow, secretos y butler.
12. **[Roadmap y diseño de combate](12-Roadmap)** — estado vivo del diseño, qué falta decidir y en qué orden implementarlo.
13. **[Prefab del jugador y sus parámetros](13-Prefab-Player)** — componentes, `PlayerParams` campo por campo, tuning en vivo con F1, input y versionado V1/actual.
14. **[Épica: gramática de combos](14-Epica-Combos)** — alcance cerrado, tareas, slices y criterios de cierre de la próxima épica.

---

## Reglas del proyecto

- `Assets/Scripts/`, `Assets/_Scripts/`, `Assets/_Scenes/`, `Assets/Bellseboss/` son **solo lectura**.
- `ProjectSettings/`, `Packages/`, `Settings/` **no se tocan**.
- Todo el código nuevo vive en `Assets/_MKRebuild/` y usa el namespace `MK.Rebuild.*`.
- Si rescatás algo del legacy, copiá el `.cs` **junto con su `.meta`**.

---

## Capturas

Las capturas de esta wiki se generaron desde el Scene View de `Playground.unity`. Si necesitás reemplazar alguna, guardá el PNG en `images/` con el mismo nombre y hacé commit en el repo de la wiki.

| Captura | Qué muestra |
|---|---|
| `images/s7_camera_zone.png` | `S7_CameraZone` con el gizmo de yaw |
| `images/boss_arena.png` | La arena de boss y sus volúmenes |
| `images/ledge.png` | Un `Ledge` en el escenario |
