# Flow de escenas

El demo encadena cuatro escenas:

```
Intro00 → Intro01 → MainMenu_ → Playground
```

Nada de build indices: la cadena se define en un asset y el controller la recorre por nombre.

## Piezas

| Pieza | Archivo | Qué hace |
|---|---|---|
| `SceneFlow` | `Data/SceneFlow.asset` | Lista ordenada de nombres de escena. |
| `SceneFlowController` | `Code/Flow/SceneFlowController.cs` | Singleton persistente; carga la siguiente, hace el fade y llama al boot. |
| `SceneBoot` | `Code/Flow/SceneBoot.cs` | Clase base por escena. `Begin(flow)` y `Skip()`. |
| `IntroVideoBoot` | `Code/Flow/IntroVideoBoot.cs` | Intro00: reproduce el video y avanza. |
| `TimelineBoot` | `Code/Flow/TimelineBoot.cs` | Intro01: reproduce un timeline y avanza. |
| `MenuCinematicBoot` | `Code/Flow/MenuCinematicBoot.cs` | Menú: cinemática de fondo; no avanza solo. |

## `SceneFlow`

Es un ScriptableObject con `sceneNames`. Se edita en el inspector.

- `Scenes` — lista ordenada.
- `FirstScene` — la primera.
- `NextAfter(name)` — la siguiente, o vacío si es la última.
- `Contains(name)` — validación.

**No guarda `SceneAsset`**: el runtime no puede referenciar `UnityEditor`. Los nombres se validan contra Build Settings en el editor.

## `SceneFlowController`

- `DontDestroyOnLoad`; el primer objeto gana, los duplicados se destruyen.
- `LoadNext()`, `Load(sceneName)`, `RestartCurrent()`.
- Fade de 0.25 s, canvas propio.
- Guard de escena ausente: si la siguiente no está en Build Settings, loguea un warning y **salta** a la siguiente cargable. Así una cadena a medio migrar no rompe.
- `isLoading` evita cargas dobles.

## `SceneBoot`

```csharp
public abstract class SceneBoot : MonoBehaviour
{
    public abstract void Begin(SceneFlowController flow);
    public virtual void Skip() { }
}
```

El controller llama `Begin` después de activar la escena. Si la escena se abre directo en el editor, cada boot se auto-inicia con un guard.

## Cómo agregar una escena nueva

1. Creá la escena en `_MKRebuild/Scenes/`.
2. Agregá un componente que herede de `SceneBoot` (o usá uno existente).
3. Agregá el nombre a `SceneFlow.asset` en la posición correcta.
4. Corré `MK/Migration/Sync Build Settings`.
5. Verificá con `MK/Migration/Validate Build Settings`.

## Build Settings

El sync vive en `Editor/SceneFlowBuildSettings.cs`:

- `MK/Migration/Sync Build Settings` — escribe `EditorBuildSettings` desde el `SceneFlow`. Saltea escenas que no existen.
- `MK/Migration/Validate Build Settings` — compara la lista actual con el flow y reporta drift.

Es la **única escritura sancionada** a `ProjectSettings/EditorBuildSettings.asset`: la lista tiene que coincidir con el flow o el jugador arranca en la escena equivocada.

## Skip

Las intros escuchan la acción `UI/Skip` de `_MKRebuild/Input/UI.inputactions` (Space/Enter/A).

- Intro00: corta el video y avanza.
- Intro01: salta al último frame y avanza.
- Menú: salta la cinemática al último frame y deja el menú interactivo.

## Auditar referencias legacy

`MK/Migration/Audit Legacy References` recorre las escenas y prefabs de `_MKRebuild` y lista toda dependencia que viva fuera de la carpeta. El objetivo final es **0**.
