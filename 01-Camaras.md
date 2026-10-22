# Cámaras

El sistema usa **Cinemachine 3**. No hay una cámara propia: hay varias virtual cameras (`CinemachineCamera`) y un director que decide cuál gana por **prioridad**.

## Piezas

| Pieza | Prefab | Qué hace |
|---|---|---|
| Cámara base | `Cameras/GameplayCamera` | Sigue al jugador. Es el estado por defecto y define el basis del input. |
| Director | `Cameras/CameraDirector` | Árbitro único: registra zonas, escribe prioridades, maneja la cámara de boss. |
| Vcam de sala | `Cameras/RoomVcam` | Cámara autoral de una sala. |
| Zona de cámara | `Cameras/CameraZone` | Volumen que activa una vcam de sala. |
| Grupo de boss | `Cameras/BossTargetGroup` | Encuadra jugador + boss. |
| Vcam de boss | `Cameras/BossVcam` | Cámara que sigue al grupo, con anti-oclusión. |
| Vcam de plano | `Cameras/ShotVcam` | Cámara de un plano de cinemática. Va inactiva. |

---

## Cámara base (`GameplayCamera`)

- `CinemachineCamera` con `CinemachineFollow` y `CinemachineRotationComposer`.
- Tiene el componente **`CameraRig`**.
- `Follow` y `LookAt` = el Player.
- Prioridad **10**.
- Es la única cámara que puede tener `CameraRig`.

`CameraRig` expone:
- `Target` — el transform seguido.
- `Basis` — el transform que define el "adelante" del input.
- `SetTarget(Transform)`, `WarpBy(Vector3)`, `WarpTo(Vector3)`.

**Regla:** el basis del input se queda siempre en esta cámara. Por eso las cámaras de sala tienen que respetar la banda de yaw (ver abajo).

### Cómo colocarla

1. Arrastrá `Cameras/GameplayCamera` a la escena.
2. Asigná `Follow` y `LookAt` al Player.
3. No toques la prioridad: 10.

---

## CameraDirector

Un solo `CameraDirector` por escena.

- Auto-resuelve `brain` (el `CinemachineBrain` del Main Camera), `baseCamera` y `player`.
- Resuelve zonas activas por **prioridad**; empate → la que entró más recientemente.
- Escribe **solo** `Priority.Value` / `Priority.Enabled`. Nunca apaga una vcam.
- Gate de la cámara de boss por el **footprint XZ** de la arena.

### Prioridades

| Cámara | Prioridad |
|---|---|
| Base | 10 |
| Sala | 20 |
| Boss | 30 |

El director sube la vcam ganadora a su prioridad y baja el resto a 0. La base queda en 10.

### Cómo colocarlo

1. Arrastrá `Cameras/CameraDirector`.
2. Verificá que `brain`, `baseCamera` y `player` estén asignados.
3. Para el boss, asigná `bossCamera`, `bossGroup` y `bossArenaVolume`.
4. `bossActivationRange` solo se usa como fallback si no hay `bossArenaVolume`. Lo normal es dejar el volumen asignado.

---

## Cámara de sala

### `RoomVcam`

- `CinemachineCamera` + `CinemachineFollow` + `CinemachineRotationComposer`.
- **Sin `CameraRig`.**
- `Follow` y `LookAt` = Player (modo Follow).
- Prioridad **0** en reposo: el director la sube a 20 cuando su zona gana.
- FOV y offset son tuyos: ahí está el ángulo de la sala.

**Banda de yaw: ±25° respecto de la cámara base.** El input sigue usando el basis de la base, así que si la sala mira muy de costado, la vista y los controles dejan de coincidir. El gizmo te avisa en rojo.

### `CameraZone`

- Un `BoxCollider` en **trigger** + el componente `CameraZone`.
- Campos:

| Campo | Qué es |
|---|---|
| `mode` | `Follow` (sigue al jugador) o `Fixed` (plano fijo, sin follow). |
| `vcam` | La `RoomVcam` que activa. **Se cablea a mano después de colocar el prefab.** |
| `priority` | 20 por defecto. |
| `blend` | Duración del blend (0.35 s por defecto). |
| `reentry` | `Reenter` (cada vez) o `OncePerLoad` (una vez por carga). |
| `maxYawDeviation` | 25°. Solo validación/gizmo. |

- `OnDrawGizmosSelected`: dibuja la caja y el yaw contra la base. Verde = dentro de la banda, rojo = fuera.
- `OnValidate`: avisa si el yaw se pasa, o si hay otra zona con la misma prioridad y bounds superpuestos.

### Cómo armar una sala

1. Colocá una `RoomVcam` dentro de la sala.
2. Asignale `Follow`/`LookAt` = Player, y ajustá offset + FOV.
3. Colocá una `CameraZone` que cubra la sala.
4. Arrastrá la `RoomVcam` al campo `vcam` de la zona.
5. Dejá la prioridad en 20.
6. Probá entrar y salir: el blend tiene que ser suave y el input tiene que seguir siendo intuitivo.

![Zona de cámara de S7 con el gizmo de yaw](images/s7_camera_zone.png)

---

## Cámara de boss

### Piezas

- `BossTargetGroup` — `CinemachineTargetGroup`. Arranca **vacío**; el director agrega jugador y boss en runtime.
- `BossVcam` — sigue y mira al grupo. Prioridad 0 en reposo; el director la sube a 30. **Sin `CameraRig`.**
- `CinemachineDeoccluder` en la `BossVcam`:
  - `CollideAgainst` = **Floor | Wall**.
  - `IgnoreTag` = vacío (los actores no están en el mask).
  - `AvoidObstacles.Strategy` = **PreserveCameraHeight** (eleva la cámara en vez de empujarla contra la pared).
  - `CameraRadius` ≈ 0.3.
  - `MinimumDistanceFromTarget` ≈ 1.5.

### Cómo se activa

- El `CameraDirector` entra en modo boss cuando existe un boss vivo **y** el jugador está dentro del footprint XZ de la arena.
- Sale cuando el jugador sale del footprint, cuando el boss muere, o cuando el jugador muere.
- No usa distancia: usa el volumen de la arena (`bossArenaVolume`).

### Requisitos de la geometría

Las paredes/barreras que pueden tapar la vista **tienen que estar en la capa `Floor` (13)**. Si están en `Default`, el Deoccluder no las ve y la cámara no reacciona.

> No muevas esa geometría a `Wall` (15): la matriz del proyecto hace que `Default` y `Enemies` no colisionen con `Wall`, así que los enemigos la atravesarían.

---

## Blends

- `CinemachineBrain.DefaultBlend` = **EaseInOut 0.35 s**.
- Entrada/salida de sala: 0.35 s.
- Entrada a boss: 0.6 s.
- Cinemáticas: corte (`Cut`) mientras dura el beat.

El proyecto **no** usa `CinemachineBlenderSettings`: el blend se escribe en runtime sobre `DefaultBlend`.

---

## Gotchas

- **Una sola `CameraRig`** en la escena, y siempre en la cámara base. Si una vcam de sala tiene `CameraRig`, el director avisa.
- **Una vcam por plano.** No reutilices una vcam teleportándola entre salas.
- Los teleports tienen que llamar `WarpBy(delta)` **antes** de mover, no después. Los portales, checkpoints y zonas de reset ya lo hacen.
- La `CameraZone` no tiene API de desactivación en runtime: si la apagás, sigue contando. Desactivá la vcam o mové al jugador fuera del volumen.
