# Open questions

Questions the App Kit's design still needs answered, each with Claude's recommendation. The project lead decides; once a question is answered, it moves into [DECISIONS.md](DECISIONS.md) and leaves this file.

## Already answered by Veer itself

- **Parts get their starting values in `init { }`** (Veer's decision 118).
- **`await` gives back what an `async` method returns** (built in Veer 0.7).
- **An assembly can build on a module with `like`** (built in Veer 0.4).
- **The Kit reaches the layer underneath as a host's library,** imported as `"app"`, with its methods filled in by the host (Veer's rulebook section 18, decision 144).

## Still to decide

Question 1 touches Veer itself, so it belongs in Veer's own OPEN.md as well.

| # | Question | Recommendation |
| --- | --- | --- |
| 1 | A call names all its values or none. Drawing calls then get long: `circle(at: mid, radius: 80, fill: …)`. | Allow plain values first and named ones after: `circle(mid, 80, fill: "#eee")`. Keeping the rule as it is also works, just more wordy. |
| 2 | **How are looks written?** A data block needs every value given, which doesn't suit a look with thirty settings. | A `Style` module: only what's named changes, a style is shared like a CSS class, and a list of styles combines them (DESIGN.md, *Styling*). |
| 3 | Should `update` blocks pause in an app while nothing is moving, to save battery? | Yes, in apps only: `update` runs while a tween, timer or `redraw()` is waiting, or always with `App.alwaysUpdate: true`. |
| 4 | Should `quit;` in an app close at once, or ask each window first? | Ask first: each window gets `Closing`, so unsaved work can be saved or the quit refused. |
| 5 | What is the library called? | The Veer App Kit, imported as `"app"`, as the engine's is `"game"`. |
| 6 | Which layer underneath (options A to E in DESIGN.md)? | E: the engine's pieces for windows and text, Taffy for CSS's Flexbox and Grid, and every part drawn by the Kit, so styling can be as versatile as CSS. Changed from A on 9 December. |
| 7 | Is networking part of the App Kit, or its own library? | Its own library, `"net"`, given by both the engine and the App Kit's host. HTTP and lasting connections first; fast multiplayer later. |
| 8 | Is the Editor part in the first version of the App Kit? | Yes, without code colouring at first. Colouring and marks come next, Veer's own language first. |
| 9 | Which sound library underneath? | kira, decided together with the engine's sound, so both use one. |
| 10 | Short Tailwind-like codes (`"p-4 bg-blue-500"`), or checked names (`Space.s4`)? | Checked names: a misspelt one is caught before running, and Ledger can suggest them. Codes in text could only fail while the app runs. |
