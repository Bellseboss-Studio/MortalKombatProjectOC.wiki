# Publicar en itch.io

El workflow `build_win_dev.yml` compila para Windows, crea un GitHub Release opcional y puede publicar en itch.io.

`main_win.yml` (legacy v2) quedó retirado: publicaba en cada PR a `Production` y usaba acciones viejas.

## Cómo se dispara

GitHub → **Actions** → **Actions Windows Dev 😎** → **Run workflow**.

| Input | Qué hace | Default |
|---|---|---|
| `bump` | `patch` / `minor` / `major` para el próximo tag SemVer | `patch` |
| `create_release` | Crea un GitHub Release con el `.zip` | `true` |
| `publish_itch` | Publica el build en itch.io | **`false`** |

Con `publish_itch = true`:

1. El build se compila **sin `-Development`** (release limpio, sin overlay de debug).
2. Un guard verifica que `EditorBuildSettings` tenga las cuatro escenas del demo.
3. Se calcula el tag SemVer.
4. Se descarga el artifact y se publica con **butler**.

## Destino

```
bellseboss/mkoc-rise-of-leena:windows
```

- Usuario: `bellseboss`
- Juego: `mkoc-rise-of-leena`
- Canal: `windows`
- Página: https://bellseboss.itch.io/mkoc-rise-of-leena

## Secretos necesarios

| Secret | Para qué |
|---|---|
| `UNITY_LICENSE` | Compilar con game-ci. |
| `UNITY_EMAIL` | Compilar con game-ci. |
| `UNITY_PASSWORD` | Compilar con game-ci. |
| `BUTLER_CREDENTIALS` | API key de itch.io para butler. |

Se cargan en **Settings → Secrets and variables → Actions**, o por consola:

```bash
gh secret set BUTLER_CREDENTIALS
```

## Butler

Se descarga el cliente oficial:

```bash
curl -fsSL -o butler.zip https://broth.itch.ovh/butler/linux-amd64/LATEST/archive/default
unzip -q butler.zip
./butler push "$PACKAGE" bellseboss/mkoc-rise-of-leena:windows --userversion "$TAG"
```

- Se sube la **carpeta desempaquetada**, no un `.zip`: butler hace parcheo delta y solo sube lo que cambió.
- `--userversion` usa el tag SemVer calculado por el workflow.

## Guard de escenas

Antes de compilar:

```bash
for scene in Intro00 Intro01 MainMenu_ Playground; do
  grep -q "Assets/_MKRebuild/Scenes/${scene}.unity" ProjectSettings/EditorBuildSettings.asset \
    || { echo "::error::${scene} is missing"; exit 1; }
done
```

Si falta una escena, el build falla antes de compilar en vez de arrancar en `Playground`.

## Checklist antes de publicar

- [ ] `MK/Migration/Sync Build Settings` corrido y commiteado.
- [ ] `MK/Migration/Validate Build Settings` sin drift.
- [ ] La cadena `Intro00 → Intro01 → MainMenu_ → Playground` probada en el editor.
- [ ] `BUTLER_CREDENTIALS` cargado.
- [ ] `publish_itch = true` en el dispatch.
