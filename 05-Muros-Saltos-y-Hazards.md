# Muros, saltos y hazards

## Muros

Prefab `World/Wall`: un cubo con `MeshRenderer` + `BoxCollider`.

### Capa

| Situación | Capa |
|---|---|
| Geometría normal (suelo, props, muros que no miran la cámara) | `Default` (0) |
| Geometría que puede tapar la cámara de boss | **`Floor` (13)** |
| Muro que solo debe colisionar con el Player | `Wall` (15) — evitarlo salvo casos muy específicos |

> `Wall` (15) **no** colisiona con `Default` ni con `Enemies` en la matriz del proyecto. Si ponés una barrera ahí, los enemigos la atraviesan. Para la cámara se usa `Floor`.

### Cómo colocar

1. Arrastrá `World/Wall`.
2. Escalalo y posicionalo.
3. Asigná la capa según la tabla.
4. Si el muro tiene que verse afectado por la luz, marcá `Static` en el inspector.

---

## `Grabbable` (wall-grab)

Prefab `World/Grabbable`: muro agarrable.

- Componentes: `BoxCollider` + `MeshRenderer` + `Grabbable` + `HideRendererAtRuntime`.
- `Grabbable` es un **marcador**: no tiene campos. El `PlayerMotor` lo detecta por componente.
- `HideRendererAtRuntime` oculta el cubo de debug en Play Mode; el collider sigue.

### Cómo colocar

1. Arrastrá `World/Grabbable`.
2. Escalalo y pegalo a la pared.
3. No hace falta capa especial: el motor lo busca por componente.
4. Verificá que el `BoxCollider` esté en trigger **desactivado** (es sólido).

---

## `Ledge` (colgarse del borde)

Prefab `World/Ledge`.

- Componentes: `Ledge` + `BoxCollider` + `MeshRenderer` + `HideRendererAtRuntime`.
- `Ledge` es un marcador sin campos.
- El `BoxCollider` tiene que quedar en el **borde superior** de la plataforma: es el punto donde el jugador detecta el agarre.

### Cómo colocar

1. Arrastrá `World/Ledge`.
2. Posicionalo en el filo de la plataforma.
3. Ajustá el `BoxCollider` para que cubra el ancho del borde.
4. Verificá en Play Mode que el jugador se cuelgue al saltar hacia el borde.

![Ledge en el escenario](images/ledge.png)

---

## Hazards

Un solo componente, `HazardZone`, lee una `HazardDefinition` y aplica la consecuencia. No hay una clase por tipo.

| Asset | Consecuencia | Efecto |
|---|---|---|
| `Hazard_KillPit` | `KillAndRespawn` | Mata cuando el root del jugador baja de `killY` (−10). |
| `Hazard_SoftPit` | `ReturnToEdge` | Teletransporta a un `safePoint`, sin daño. |
| `Hazard_Wall` | `Damage` | Aplica daño + empuje e i-frames. |

### `HazardZone`

| Campo | Qué es |
|---|---|
| `definition` | El `HazardDefinition`. |
| `safePoint` | Solo `ReturnToEdge`: punto de retorno. Debe estar **fuera** del volumen. |

- El collider tiene que estar en el mismo GameObject que el `HazardZone`.
- `KillAndRespawn` usa un **umbral de Y** (`killY`), no un trigger fino: así una caída rápida no lo atraviesa.
- `ReturnToEdge` avisa si el `safePoint` está dentro del volumen.

### Prefabs

- `World/KillPit` — `HazardZone` + `BoxCollider` + `Hazard_KillPit`. Colocá el volumen cubriendo el hueco, con altura suficiente.
- `World/SoftPit` — `HazardZone` + `BoxCollider` + `Hazard_SoftPit`. Asigná `safePoint`.
- `World/HazardWall` — pared con `HazardZone` + `Hazard_Wall`. Posicionala sobre la superficie peligrosa.

### Cómo colocar un kill pit

1. Arrastrá `World/KillPit`.
2. Escalá la caja para cubrir el hueco, con margen vertical.
3. Verificá que `Hazard_KillPit.killY` esté por debajo del suelo jugable.
4. Probá cayendo: tiene que morir y respawnear en el checkpoint.

---

## `SafetyResetZone`

Herramienta de debug del track (`MK.Rebuild.Debug`).

- Teletransporta al jugador a un `respawnPosition` al tocar el trigger.
- Se usa para redes de seguridad debajo del nivel.
- No es gameplay: si la escena tiene una, revisá que no esté en el camino del jugador.

> Caso real: `S11_FinishReset` estaba en X=108 y teletransportaba al inicio justo al entrar a la arena. Quedó **desactivada**. Si agregás zonas de este tipo, revisá sus bounds.

---

## `SectionReset` y `Checkpoint`

- `Checkpoint` (prefab `World/Checkpoint`): registra la pose de respawn al entrar.
- `SectionReset`: uno por escena, en un objeto raíz. Restaura dummies, hazards y spawners al morir.
- Para el respawn del boss, ver [Pausa, muerte y respawn](03-Pausa-Respawn-y-Vida).
