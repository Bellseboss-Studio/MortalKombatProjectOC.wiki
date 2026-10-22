# Cinemáticas y Flow

Las cinemáticas son **Timelines** reproducidas por un `CinematicDirector`. El **flow** es una máquina de 9 estados que decide cuándo se reproduce cada beat y cuándo el jugador tiene control.

## Dependencias

| Paquete | Para qué |
|---|---|
| `com.unity.timeline` | `TimelineAsset` y `PlayableDirector` |
| `com.unity.cinemachine` | `CinemachineTrack` + `CinemachineShot` (los planos de cámara dentro del Timeline) |
| `net.wraithavengames.unityinterfacesupport` | Serializar `ICinematicAction` en los eventos |
| Playables (built-in) | `CinematicActor` (clips crudos) |

El asmdef `MK.Rebuild.Runtime` referencia `Unity.Timeline` y `UnityInterfaceSupport`.

---

## `CinematicDefinition`

ScriptableObject que describe **un beat**.

| Campo | Qué es |
|---|---|
| `timeline` | El `TimelineAsset` que se reproduce. |
| `locks` | Flags: `Control`, `Ai`, `Invulnerable`. Por defecto los tres. |
| `hideHud` | Oculta el HUD durante el beat. |
| `onComplete` | `AdvanceFlow` o `ReturnToPrevious` (dato; hoy el flow deriva el siguiente estado). |
| `debugLabel` | Etiqueta para debug. |
| `actorClip` | Clip opcional que se reproduce en el jugador **fuera** de su Animator. Null = congela la pose. |
| `events` | Eventos por tiempo (ver abajo). |

Assets actuales en `Assets/_MKRebuild/Data/`:
`Cinematic_Intro`, `Cinematic_Beat`, `Cinematic_BossIntro`, `Cinematic_BossTransition`, `Cinematic_DemoEnd`.

---

## `CinematicDirector`

Vive en el `FlowDirector`. Campos:

| Campo | Qué es |
|---|---|
| `bindings` | Pares `(CinematicDefinition, PlayableDirector)` pre-bindeado. |
| `hudRoot` | Raíz del HUD que se oculta. |
| `cameras` | `CameraDirector`. |
| `motor` | `PlayerMotor`. |
| `playerDamage` | `PlayerDamage`. |
| `playerActor` | `CinematicActor` del jugador. |

### Qué hace al reproducir

1. Valida que el `PlayableDirector` tenga el mismo `TimelineAsset` que la definición.
2. Re-bindea el `CinemachineTrack` al `CinemachineBrain` (si estaba suelto).
3. Pone el blend en corte y `UpdateMode = GameTime`.
4. Adquiere el token de cuerpo `BodyPriority.Cinematic` y el lock `ControlReason.Cinematic`.
5. Vacía el buffer de salto y congela el movimiento (`MotionFrozen`).
6. Congela la IA (`EnemyController.Frozen` + `BossController.Frozen`).
7. Oculta el HUD si `hideHud`.
8. Da invulnerabilidad por `duración + 0.25 s`.
9. Reproduce la timeline.

Al terminar, restaura todo y emite `Completed`.

### Reglas

- **Un `PlayableDirector` por GameObject.** Unity devuelve `null` si agregás un segundo. En el `FlowDirector`, cada beat tiene su `PD_<Nombre>` como hijo.
- El director **no** congela el tiempo: las cinemáticas se reproducen a `timeScale` normal.
- `Stop()` restaura todo y **no** emite `Completed`.

---

## Cómo crear una cinemática nueva

1. **Creá la timeline**: `Assets/_MKRebuild/Timelines/TL_MiBeat.playable`.
2. Agregá un **`CinemachineTrack`** y bindeálo al `Main Camera` (el que tiene el Brain).
3. Agregá un **`CinemachineShot`** y asignale una `ShotVcam`.
4. La `ShotVcam` va:
   - con prioridad **100**,
   - **inactiva**,
   - sin body/aim,
   - sin `CameraRig`.
5. Creá un `CinematicDefinition` (`Create > MK > Cinematic Definition`) y asignale la timeline.
6. Colocá un `PlayableDirector` nuevo en el `FlowDirector` (hijo `PD_MiBeat`), `playOnAwake = false`, `UpdateMode = GameTime`, `extrapolationMode = None`.
7. En el `CinematicDirector`, agregá un binding: definición + ese director.
8. Si el beat lo va a disparar el flow, asignalo en el campo correspondiente del `GameFlowController`.

> Los planos actuales son **placeholders estáticos de 2.8 s**. Reemplazalos por los encuadres reales en el editor de Timeline.

---

## `CinematicActor` (animación fuera del Animator)

Permite reproducir un clip en Leena **sin pasar por su Animator Controller**.

- Se coloca en el Player (junto al `Animator`).
- `CinematicDefinition.actorClip` define qué clip suena en ese beat.
- Internamente usa `AnimationPlayableUtilities.PlayClip`, que crea un `PlayableGraph` y toma el control del Animator.
- Al terminar o al hacer `Stop()`, destruye el grafo y el Animator vuelve a su controller.

Si `actorClip` es **null**, congela la pose actual (`animator.speed = 0`). Eso cumple la regla de "no mostrar otra animación" durante el beat.

Hoy solo `Cinematic_Intro` tiene clip (`anim_leena_mantis_idle_loop`). Los demás beats congelan la pose. Podés asignar clips por beat sin tocar código.

---

## Eventos de cinemática

Permiten que un beat **haga cosas** en un momento dado: matar enemigos, abrir una puerta, spawnear algo.

### Piezas

```csharp
public interface ICinematicAction
{
    void Execute(CinematicContext context);
}

[Serializable]
public struct CinematicEvent
{
    public float time;                                          // segundos desde el inicio
    [InterfaceType(typeof(ICinematicAction))]
    public MonoBehaviour action;
}
```

- `CinematicContext` trae `Definition`, `Flow`, `Player`, `Cameras`.
- El `CinematicDirector` dispara los eventos cuando `director.time >= event.time`.
- Si pausás, `director.time` no avanza y los eventos tampoco se disparan.
- El campo `action` usa el drawer de `UnityInterfaceSupport`: solo acepta componentes que implementen `ICinematicAction`.

### Limitación importante

`CinematicDefinition` es un **ScriptableObject**. Un SO **no puede guardar una referencia a un objeto de escena**. Por eso la acción de un evento tiene que ser un **prefab** (asset persistente), no un componente de la escena.

Por eso existe `Prefabs/Actions/KillAllEnemiesAction.prefab`. La acción es stateless, así que ejecutar la del prefab es equivalente a ejecutar la de la escena.

Si en el futuro necesitás acciones que referencien objetos de escena (abrir *esta* puerta, spawnear en *este* punto), hay que mover la lista de eventos al binding de escena del `CinematicDirector` en lugar de la definición.

### Acción de ejemplo

`KillAllEnemiesAction` — mata a todos los `EnemyController` vivos usando su propio `HitReceiver`, así corre la muerte normal. Está asignada al beat `Cinematic_Beat` en `time = 0`.

### Cómo agregar un evento

1. Creá un `MonoBehaviour` que implemente `ICinematicAction`.
2. Guardalo como prefab en `Assets/_MKRebuild/Prefabs/Actions/`.
3. En la `CinematicDefinition`, agregá un elemento a `events`.
4. Poné el `time` en segundos y arrastrá el prefab del action al campo `action`.

---

## Flow

### Estados

```
0 Boot
1 Intro
2 Exploration
3 Beat
4 BossIntro
5 BossFight
6 BossTransition
7 BossPhase2
8 DemoEnd
```

### Tabla de transiciones

```
Boot          → Intro
Intro         → Exploration
Exploration   → Beat | BossIntro
Beat          → Exploration
BossIntro     → BossFight
BossFight     → BossTransition
BossTransition→ BossPhase2
BossPhase2    → DemoEnd
```

Cualquier otra transición se rechaza y se loguea. `JumpTo` es la excepción: es solo para debug y fuerza el estado.

### `GameFlowController`

Vive en el `FlowDirector`. Campos:

| Campo | Qué es |
|---|---|
| `cinematics` | `CinematicDirector`. |
| `intro`, `beat`, `bossIntro`, `bossTransition`, `demoEnd` | Las definiciones de cada beat. |
| `bossTrigger` | `BossEncounterTrigger` de la entrada de la arena. |
| `pauseMenu` | `PauseMenu`. |
| `music` | Opcional, `MusicStateController`. |
| `playerDamage` | Se auto-resuelve. |

Comportamiento:
- Al arrancar: `Boot → Intro`. Si no hay definición de Intro, avanza sola a `Exploration`.
- Un estado sin beat asignado avanza a su sucesor (anti-stall).
- `BossIntro` se dispara con `bossTrigger.Triggered`.
- `BossTransition` se dispara con `BossController.PhaseChanged(2)`.
- `DemoEnd` se dispara con `BossController.Died`.
- `RestartLevel()`: para cinemáticas, resetea `ControlLock`, despausa el audio y recarga la escena.

### `FlowTrigger`

Volumen que pide un estado del flow. Campos: `target` (`FlowState`) y `once`.

- `[RequireComponent(typeof(Collider))]`.
- `Reset()` fuerza `isTrigger`.
- Al entrar el jugador llama `GameFlowController.Instance.Enter(target)`.
- Si el estado no es válido desde el actual, el trigger se consume igual: cuidá la ubicación.

Ejemplo en escena: `S10_FlowTrigger`, en `X = 92`, dispara `Beat`.

---

## Debug

Con el overlay abierto (`F4`, tab ETC):

| Tecla | Acción |
|---|---|
| `F9` | Estado anterior del flow |
| `F10` | Estado siguiente |
| `F11` | Reiniciar nivel |
| `F6` | Ciclar `timeScale` base |

El overlay muestra el `FlowState` actual y el `EffectiveScale` del `ControlLock`.
