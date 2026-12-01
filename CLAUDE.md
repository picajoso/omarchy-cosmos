# CLAUDE.md — Omarchy Cosmos

Contexto completo para cualquier asistente de código (Claude, Codex, Gemini…)
que trabaje en este repo. Léelo entero antes de tocar nada. **Este fichero es
la fuente de verdad** y corrige al README donde haya discrepancias.

---

## 1. Qué es Cosmos

Suite de escritorio para **Omarchy 4.x**: barra multi-estilo, menú/launcher,
lock screen con shader de lluvia, studio de agentes IA, widgets de barra y
CLI de control. Todo son **plugins Quickshell** (`quickshell` + Qt6/QML +
shaders GLSL precompilados `.qsb`) más un par de binarios Python/bash.

**Máquina de desarrollo** (donde este repo está desplegado):

- Omarchy 4.x, Hyprland (config en **Lua**, API `hl.*`/`o.bind`), sesión vía
  UWSM. Monitor único virtual `VNC-1` 2560x1440; acceso remoto por wayvnc
  (`~/.local/bin/wayvnc-omarchy`, puerto 5900).
- El teclado llega por VNC desde un Mac (NuPhy en modo Windows): los binds
  solo llegan a Hyprland con el foco en una ventana Wayland (escritorio
  vacío o salvapantallas se los traga), y los modificadores pueden llegar
  permutados (Ctrl puede llegar como Shift).
- Shell: proceso `omarchy-shell` (Quickshell), IPC via `omarchy-shell -q
  <target> <acción>`. Logs: `journalctl --user` y
  `/run/user/1000/quickshell/by-id/*/log.qslog`.
- Idioma del usuario: español. Respuestas y textos hacia el usuario en
  español; comentarios de código y strings de UI en inglés (como el código
  existente).

## 2. Estructura

```
~/cosmos/                    # ESTE REPO (origin: picajoso/omarchy-cosmos)
├── plugins/                 # Los 9 plugins Quickshell (ver README)
├── bin/cosmos-ctl           # CLI: estilos, IPC, ventanas, apariencias
├── bin/cosmos-agent-watcher # Daemon read-only de estado de agentes IA
├── hypr/cosmos.lua          # Reglas de blur de capas + binds SUPER+B/E/...
├── config/starship-cosmos.toml  # Prompt opcional (no instalado aquí)
├── backups/                 # Backups .bak.* pre-parche (gitignored)
├── install.sh               # Instalador POR COPIA (otras máquinas)
└── uninstall.sh             # Restaurador de Omarchy stock
```

Plugin = directorio `cosmos.<nombre>/` con `manifest.json` (`kinds`,
`entryPoints`, `barWidget`) + QML. El punto de entrada de un widget de barra
declara `Panel` como raíz (base de la shell: `qs.Ui.Panel`), un
`BarIconButton` y un `KeyboardPanel` anclado a `anchorItem: button`.

## 3. Modelo de despliegue en ESTA máquina: SYMLINKS (regla crítica)

El código vive en `~/cosmos`; lo que Quickshell/Hyprland cargan son enlaces:

```
~/.config/omarchy/plugins/cosmos.*   -> ~/cosmos/plugins/cosmos.*
~/.config/hypr/cosmos.lua            -> ~/cosmos/hypr/cosmos.lua
~/.local/bin/cosmos-ctl              -> ~/cosmos/bin/cosmos-ctl
~/.local/bin/cosmos-agent-watcher    -> ~/cosmos/bin/cosmos-agent-watcher
```

**NUNCA ejecutes `./install.sh` en esta máquina**: hace `rm -rf` de cada
plugin destino y copia ficheros frescos, machacando los symlinks y
desincronizando repo y sistema. Edita siempre en `~/cosmos/...` (el symlink
hace el resto). El estado en runtime vive fuera del repo, en
`~/.local/state/cosmos/` (`config.json`, apariencias, agentes).

Ojo también con `javipas.modelosia` y demás plugins NO-cosmos que viven
directamente en `~/.config/omarchy/plugins/` sin repo: mismo patrón de
sincronización con la shell, pero sin git detrás.

## 4. Ciclo de desarrollo y verificación

- Guardar un `.qml` bajo `plugins/` **hot-recarga** el plugin al instante
  (journal: `Local plugin changed: ...`). No hace falta reiniciar nada para
  cambios de layout/QML simples.
- **PERO** si la shell había caído al fallback (ver §5), el fallback
  **persiste aunque arregles el QML**: toca `omarchy restart shell` y
  verificar.
- Tras tocar `hypr/cosmos.lua`: `hyprctl reload` y luego `hyprctl
  configerrors` (debe salir vacío).
- Diagnóstico de barra: `hyprctl layers | grep omarchy-bar` (debe estar
  mapeada), `journalctl --user | grep -E 'falling back|not a type|non-existent'`.
- Verifica SIEMPRE antes de afirmar que algo funciona: leer el journal, no
  confíes en exit codes. `console.log` de QML no llega al qslog; usa
  `console.warn` si necesitas trazas (y quítalas al terminar).

## 5. Actualizaciones de Omarchy rompen el clon (patrón recurrente)

`omarchy update` evoluciona la shell (`/usr/share/omarchy/shell/`) y el clon
`cosmos.bar` se queda atrás. **Dos casos reales (2026-12-01):**

1. **QML type eliminado**: `ScreenMoveRemap is not a type` → la shell cae
   SILENCIOSAMENTE a la barra stock. Síntoma: el config y `cosmos-ctl`
   funcionan pero la barra no cambia y no hay toast (el toast es del plugin,
   no de la stock). Fix: portar del `Bar.qml` stock
   (`/usr/share/omarchy/shell/plugins/bar/Bar.qml`) lo que sustituyó al tipo
   quitado (en ese caso: eliminar la instanciación y el término
   `remapGuard.remapping` del `visible:`).

2. **Propiedad eliminada del PluginBarApi**: `Cannot assign to
   non-existent property "centerSectionRevealHeld"` en `bindPluginBarApi`
   (Bar.qml del clon). La excepción **aborta la función a mitad** y el API
   del plugin queda sin `barSize`/posición → los paneles de widgets de
   terceros (p. ej. `javipas.modelosia`) caen a la esquina superior
   izquierda (fallback del `KeyboardPanel`) en vez de anclarse bajo su
   icono. Fix ya aplicado: asignaciones defensivas con guard
   `if (prop in api)` + try/catch. **Mantén ese patrón** para cualquier
   propiedad nueva que añadas.

**Playbook general**: comparar el QML del clon con el stock actualizado,
portar el cambio, backup previo en `backups/`, `omarchy restart shell`,
verificar journal limpio y layers mapeadas. Los paneles first-party (audio,
bluetooth…) usan la Bar real y nunca se ven afectados: si solo rompen los
plugins de terceros, sospecha del PluginBarApi.

## 6. Sistema de estilos y estado

- `~/.local/state/cosmos/config.json`: `barStyle` (islands | frame | glass |
  clear), `menuStyle` (left | center | bottom), `toastSeq`, apariencias…
- `cosmos-ctl bar-style <valor>` (sin "set"), `cosmos-ctl menu-style
  <valor>`, `cosmos-ctl status`. Cada cambio incrementa `toastSeq`: la barra
  lo vigila con un FileView y muestra el toast de modo.
- Estilos habituales del usuario: barStyle `glass`, menuStyle `left`.
- La barra reserva `barSize + cosmosEdgeInset + 4sp` de grosor efectivo
  (`barSizeFor`), que es lo que consumen toasts y paneles para anclarse.

## 7. Atajos (definidos en `hypr/cosmos.lua`)

| Atajo | Acción |
| :--- | :--- |
| `SUPER + B` | Ciclar estilo de barra (islands→frame→glass→clear) + toast |
| `SUPER + E` | Ciclar posición del menú drawer |
| `SUPER + D` / `SUPER + Z` | Studio panel / Settings drawer |
| `SUPER + N` / `SUPER + Y` / `SUPER + S` / `SUPER + H` / `SUPER + U` | agente urgente / música / mostrar escritorio / stash / restore |
| `SUPER + CTRL + ALT + L` | Espejo VNC-friendly de SUPER+L (cycle layout) |
| `SUPER + SHIFT + SPACE` | Toggle barra (bind de Omarchy stock, no de Cosmos) |

Por VNC, `SUPER+B`/`SUPER+E` requieren foco en una ventana Wayland (§1).

## 8. Reglas de trabajo en este repo

- Backup antes de cualquier parche: `cp fichero fichero.bak.$(date +%s)` y
  muévelo a `backups/` (está en `.gitignore`).
- Los `.bak*` NO deben quedar dentro de `plugins/`: Quickshell escanea el
  directorio y suelta warnings por cada uno.
- No edites los ficheros por la ruta desplegada
  (`~/.config/omarchy/plugins/...`) "para probar": es el MISMO fichero vía
  symlink, pero el hábito correcto es editar en `~/cosmos`.
- Cambios en la API interna del plugin (props que la Bar inyecta): añádelos
  al bloque defensivo de `bindPluginBarApi`, nunca como asignación directa.
- Commits: mensajes en inglés o español, una línea clara del porqué. Push a
  `origin main` al cerrar cada fix verificado.
- `hypr/cosmos.lua` se carga con `require("hypr.cosmos")` desde
  `~/.config/hypr/hyprland.lua` (bloque marcado `>>> omarchy-cosmos <<<`).

## 9. Dependencias y puntos de integración con la shell

- La shell expone a los plugins: `Panel`, `KeyboardPanel`, `PanelKeyCatcher`,
  `BarIconButton`, `Style`, `Commons` (import `qs.Commons`), `PluginBarApi`.
  Su fuente de verdad está en `/usr/share/omarchy/shell/` (READ-ONLY, se
  pisa en cada update) — ahí se consulta qué cambió de API.
- `KeyboardPanel` posiciona la tarjeta con `mapToItem` del `anchorItem` +
  `bar.barSizeFor(screen)`; un API incompleto = tarjeta en la esquina (§5).
- Recursos del sistema usados: MPRIS (playerctl), Bluetooth/Network via
  shell services, `~/.hermes/state.db` (agent-watcher), jq, python3.
