# Open questions

Questions the App Kit's design still needs answered, each with Claude's recommendation. The project lead decides; once a question is answered, it moves into [DECISIONS.md](DECISIONS.md) and leaves this file.

## Already answered by Veer itself

- **Parts get their starting values in `init { }`** (Veer's decision 118).
- **`await` gives back what an `async` method returns** (built in Veer 0.7).
- **An assembly can build on a module with `like`** (built in Veer 0.4).
- **The Kit reaches the layer underneath as a host's library,** imported as `"app"`, with its methods filled in by the host (Veer's rulebook section 18, decision 144).

## Still to decide

Questions 1 and 2 touch Veer itself, so they belong in Veer's own OPEN.md as well.

| # | Question | Recommendation |
| --- | --- | --- |
| 1 | **Classes and objects in the App Kit,** for people who know other languages. A library can't add words: Veer's section 18 says a host adds what it needs, never as new words. Veer's decisions 137 and 156 also make `class` and `object` mistakes that teach `module`. | Keep modules, and give the familiarity in words: the Kit's guide says a template module is what other languages call a class, and what `new` makes is an object. Adding `class` itself would mean changing Veer, not only the Kit. |
| 2 | A call names all its values or none. Drawing calls then get long: `circle(at: mid, radius: 80, fill: …)`. | Allow plain values first and named ones after: `circle(mid, 80, fill: "#eee")`. Keeping the rule as it is also works, just more wordy. |
| 3 | Attached values are fixed, so a theme can't swap the looks attached to a part's states. | A theme is a module holding an `Array(Look)` keyed by part states (`dark.looks[ButtonState.Hovered]`). `attach` stays for an app's own parts. |
| 4 | Should `update` blocks pause in an app while nothing is moving, to save battery? | Yes, in apps only: `update` runs while a tween, timer or `redraw()` is waiting, or always with `App.alwaysUpdate: true`. |
| 5 | Should `quit;` in an app close at once, or ask each window first? | Ask first: each window gets `Closing`, so unsaved work can be saved or the quit refused. |
| 6 | What is the library called? | The Veer App Kit, imported as `"app"`, as the engine's is `"game"`. |
| 7 | Which layer underneath (options A to D in DESIGN.md)? | A, the engine's own stack (eframe and egui on wgpu), so apps and games share one layer. |
| 8 | Is networking part of the App Kit, or its own library? | Its own library, `"net"`, given by both the engine and the App Kit's host. HTTP and lasting connections first; fast multiplayer later. |
| 9 | Is the Editor part in the first version of the App Kit? | Yes, without code colouring at first. Colouring and marks come next, Veer's own language first. |
| 10 | Which licence does the Kit use? | MIT, the same as Veer (Veer's decision 111): apps made with the Kit belong to whoever made them. |
| 11 | Which sound library underneath? | kira, decided together with the engine's sound, so both use one. |
