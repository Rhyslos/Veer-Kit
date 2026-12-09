# Roadmap

The order the App Kit is built in, one version per step, as Veer does it. Each version is small enough to finish and try before the next starts. The order can change; what each part contains is in [DESIGN.md](DESIGN.md).

## Before building

**Decide what blocks building:** the sound library ([OPEN.md](OPEN.md), question 7). The layer underneath is decided (decision 7). The rest can be decided along the way.

## Versions

| Version | Name | What it brings |
| --- | --- | --- |
| 0.1 | A window opens | The Rust host around Veer, the `"app"` library with `Window`, and `veer run` showing an empty window that closes properly. |
| 0.2 | Parts and layout | `Label`, `Button`, `TextBox`, `CheckBox`, `Slider`, `Column` and `Row`, with clicks arriving through `link`. The first real app. |
| 0.3 | Looks and themes | `Style`, the ready-made scales, light and dark themes, states and screen sizes, and your own parts built on `Part`. |
| 0.4 | The computer around the app | `Files`, `Dialogs`, `Clipboard`, `Shortcut`, and settings through `Save`. A real tool, such as a notes app, can be built from here. |
| 0.5 | Sound | `Sound`, channels and fades. |
| 0.6 | Drawing | `Canvas` and the pointer events. |
| 0.7 | Bigger parts | `List`, `Tabs`, `Menu`, `Picture`, and the `Editor`. |
| 0.8 | Handing apps out | `veer build --app`, making one `.exe` to give to someone else. |

## After that

In no fixed order:

- **Networking,** as its own library, `"net"`, shared with the engine.
- **Notifications and tray icons.**
- **Web apps,** with the host built for WebAssembly.
- **Mac and Linux** (decision 4).
- **Mobile apps,** the hardest step: touch, gestures, and app stores.
