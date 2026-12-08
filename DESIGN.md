# The Veer App Kit: design

A first design, written on 2 and 3 December 2026 to Veer 0.18. **Nothing here is decided** until it's in [DECISIONS.md](DECISIONS.md); the questions still to answer are in [OPEN.md](OPEN.md).

## What the Kit is

The App Kit is a library that lets a Veer program open windows, show screens, draw, and play sound. It's brought in with `import`, as Veer's decision 116 sets out. Veer itself gains no app features.

**What it's for:** desktop apps on Windows, such as tools, editors, players, launchers and small utilities. Mac and Linux are left for later (decision 4), so the Kit is kept easy to move: Rust pieces that run on all three, file paths written with `/`, shortcuts named by meaning (`Ctrl+S` becomes `Cmd+S` on a Mac), and Windows-only extras such as tray icons kept apart.

**The ground rules it follows**, taken from Veer's own:

- **Built from Veer's own ideas.** Screens are assemblies, buttons are modules, looks are data blocks attached to states, and clicks are events you `link`. Someone who knows Veer for games already knows most of the Kit.
- **No new keywords.** Everything the Kit adds is a module, a state, a data block or an event. It's a host's library, as Veer's rulebook section 18 sets out for any host.
- **Mistakes in plain words.** The Kit's own messages follow Veer's decision 117: what went wrong, the line, and how to write it right.
- **Versatile by building on it.** Every ready-made part is built on one module, `Part`. Your own parts build on it with `like`, and a `Canvas` draws anything the ready-made parts can't.

**What it is not:** a web toolkit, a game engine, or a way to make phone apps. Web pages and phones could get their own kits later, sharing as much as fits.

## How it fits together

```mermaid
flowchart TB
    app["Your app (main.vr)<br/>screens, sounds and logic, written in Veer"]
    kit["Veer App Kit<br/>the host's library, imported as &quot;app&quot;"]
    host["Host (Rust)<br/>runs the Luau that Veer becomes<br/>windows and drawing: eframe and egui on wgpu<br/>sound: kira or rodio; dialogs: rfd"]
    os["Windows: screen, speakers, files"]
    engine["Veer Game Engine<br/>games use the same host pieces"]
    app -- import --> kit
    kit -- "library methods, filled in by the host" --> host
    host -- system calls --> os
    engine -.-> host
```

An app only ever talks to the App Kit. The Kit is ordinary Veer, and only it talks to the host. So the host can be swapped later without any app changing.

## A first app

A tiny music player shows the whole Kit at once: a window, a screen of parts, a file dialog and sound. It's written to Veer's rulebook and to the choices made while building Veer up to 0.18, including the `init { }` block for setting up parts.

```
-- main.vr
import Window, Column, Row, Label, Button, Slider, Sound, Dialogs from "app";

state Mode = [Empty, Playing, Paused];

assembly Controls like Row {
    has {
        Button open;
        Button play;
        Slider volume;
    }

    init {
        open.text: "Open…";
        play.text: "Play";
        play.enabled: false;
        volume.value: 0.8;
    }
}

assembly Player like Column {
    has {
        Label title;
        Controls controls;
        Sound song: nothing;
        state: Mode.Empty;
    }

    init {
        title.text: "Pick a song";
    }

    link controls.open.Pressed: chooseSong;
    link controls.play.Pressed: togglePlay;
    link controls.volume.Changed: setVolume;

    async method chooseSong() {
        string path: await Dialogs.openFile(["mp3", "ogg", "wav"]);
        is path == nothing? then {
            return;              -- the person pressed Cancel
        }
        song: new Sound { file: path, volume: controls.volume.value };
        title.text: path;
        controls.play.enabled: true;
        state: Mode.Paused;
    }

    method togglePlay() {
        check state {
            when Empty { }
            when Playing {
                song.pause();
                controls.play.text: "Play";
                state: Mode.Paused;
            }
            when Paused {
                song.play();
                controls.play.text: "Pause";
                state: Mode.Playing;
            }
        }
    }

    method setVolume(float level) {
        is song != nothing? then {
            song.volume: level;
        }
    }
}

Window main: new Window { title: "Tiny Player", size: [360, 160] };
main.show(new Player);
end
```

**How it reads:** each screen is an assembly, and its parts are made along with it. Clicks reach methods through `link`, as doors reach alarms in Veer's rulebook. The player's own state decides what the Play button does, and `check` makes sure every state is handled.

**When it ends:** the file runs top to bottom, then the app keeps going while any window is open. Closing the last window ends it.

## Windows and the app's life

A `Window` is a template module: each `new Window` opens one more window. `App` is a `single module` for things that belong to the whole app.

```
Window main: new Window { title: "Notes", size: [800, 600], resizable: true };
main.show(new NotesScreen);

link main.Closing: askToSave;        -- before it closes; askToSave can call main.stayOpen()
link App.Waking: refreshList;        -- the app came back to the front
```

| Window has | What it does |
| --- | --- |
| `title`, `size`, `at`, `minSize`, `resizable`, `icon` | fields, read and changed like any other |
| `show(part)` | puts a screen in the window, replacing the one before |
| `close()`, `focus()`, `stayOpen()` | close it, bring it to the front, refuse a close in progress |
| a state: `WindowState = [Normal, Minimised, Maximised, Fullscreen]` | read from anywhere; changed through `maximise()`, `fullscreen()` and the like, as Veer asks |
| events `Closing()`, `Closed()`, `Resized(Vector2 size)`, `FilesDropped(Array(string) paths)` | linked like any event |

**The app's life** is a state on `App`: `[Starting, Running, Closing]`. `enter` and `exit` on it give an app one place for start-up and clean-up. Veer's own `quit;` ends the app; the Kit runs `exit Running` and closes every window first.

**Frames.** Veer already has a frame loop, and a program ends when nothing is left to happen. For an app, an open window counts as something happening, so the app runs until its last window closes or `quit;` runs. Games redraw every frame; apps shouldn't, or a laptop's battery drains while a window sits still. So the Kit redraws only when something changes: a field, a tween, a timer. Whether `update` should also pause when nothing moves is an open question.

**Problems while running** follow Veer's decision 129: without `strict;`, a problem stops only the method or event that hit it, and the app carries on. That suits apps well: a broken button shouldn't close a document with unsaved work.

**Several windows** are just several `new Window`s. A dialog of your own is a small window with `modal: true`, which blocks its parent until closed.

## UI: screens built from parts

Every piece of a screen is a **part**: a module built on `Part`. A part keeps itself on screen; you change its fields and the Kit redraws. Nothing has to be redrawn by hand.

**The ready-made parts:**

| Part | For | Its events |
| --- | --- | --- |
| `Label` | text to read | |
| `Button` | a click | `Pressed()` |
| `TextBox` | typing a line, or many with `lines: true` | `Changed(string text)`, `Submitted(string text)` |
| `CheckBox`, `Switch` | yes or no | `Changed(bool on)` |
| `Slider` | a number between two ends | `Changed(float value)` |
| `Choice` | one option from a list, or from a state's options | `Changed(key picked)` |
| `Picture` | an image file | |
| `List` | many rows, only the visible ones drawn | `Picked(key row)` |
| `Tabs` | pages, one shown at a time | `Changed(key page)` |
| `Canvas` | free drawing (see *Drawing*) | `Drawn()`, plus the pointer events |
| `Editor` | code and long text (see *Text editing*) | `Changed()`, `CursorMoved(int line, int column)` |
| `Menu`, `MenuBar` | menus, and right-click menus | `Picked(key item)` |

Every part also has `visible`, `enabled`, `tip` (the hover text) and `size`, and the events `Hovered()` and `Focused()`.

**Layout** comes from three containers: `Column` stacks its parts top to bottom, `Row` side by side, and `Stack` on top of one another. Parts appear in the order they're written in the `has`. A part's `grow: 1` lets it take the space left over. That covers most app screens without placing anything by numbers.

**Screens that change while running**, like a list of files, add parts with `add` and take them away with `destroy`, as anywhere in Veer:

```
link newNote.Pressed: addNote;

method addNote() {
    notes.add(new NoteCard { title: "Untitled" });
}
```

**Looks** are a data block, `Look`, with colours, corner size, padding, font and text size. A part's states each get a `Look` attached, as in Veer's rulebook section 13:

```
attach Look: ButtonState {
    Normal:   { background: "#2d6cdf", text: "#ffffff", corners: 6 };
    Hovered:  { background: "#3b7bf0", text: "#ffffff", corners: 6 };
    Pressed:  { background: "#1f56b8", text: "#ffffff", corners: 6 };
    Disabled: { background: "#9aa7bd", text: "#e8ecf3", corners: 6 };
}
```

A **theme** is a set of looks for every part, swapped with `App.theme: Themes.Dark;`. The Kit comes with a light and a dark theme that follow Windows' own setting. How a theme sits beside attached looks, which are fixed, is an open question.

**Your own parts** build on `Part` or on a ready-made one: `module ColourPicker like Part { … }`. That's how the Kit stays versatile without growing: whatever it lacks, an app or another library can add.

**Veer's newer module tools fit parts well** (0.17 and 0.18):

- **`private`** keeps a part's insides to itself, so an app can't break a `List` by changing its scroll position from outside.
- **`base.paint()`** lets your own part draw what the part it's built on draws, then add to it.
- **Abilities** describe what different parts can do alike: `ability Focusable { method focus(); }`, then `module ColourPicker like Part can Focusable`. Keyboard navigation can then move through anything that `can Focusable`, ready-made or your own.
- **`static`** suits counts and shared settings, such as `Window.count` for how many windows are open.

## Drawing: the Canvas

A `Canvas` is a part you draw on yourself, for charts, editors, colour wheels, or anything the ready-made parts can't do. It uses Veer's own `Vector2` and `Colour` types, so nothing new has to be learnt.

```
module Clock like Canvas {
    link Drawn: paint;

    method paint() {
        Vector2 mid: size / 2;
        Vector2 up: [0, -60];
        Vector2 top: [0, -70];
        circle(at: mid, radius: 80, fill: "#f4f4f4", line: "#333333");
        line(from: mid, to: mid + up, width: 3, colour: "#333333");
        text(words: "12", at: mid + top, size: 14);
    }
}
```

Veer says a call names all its values or none, so drawing calls with options name every value. That's long for drawing; see [OPEN.md](OPEN.md), question 1.

| Canvas tool | Draws |
| --- | --- |
| `rect(at, size)`, `circle(at, radius)`, `line(from, to)` | shapes, with `fill`, `line`, `width` and `corners` as named values |
| `path([…])` | a shape through a list of points |
| `text(words, at)` | text, with `size`, `font` and `colour` |
| `picture(file, at, size)` | an image |
| `clip(at, size)`, `unclip()` | limits drawing to a box |
| `redraw()` | asks for `Drawn` again: after a change, or every frame for animation |

**The pointer:** a canvas sends `PointerDown(Vector2 at)`, `PointerMoved(Vector2 at)`, `PointerUp(Vector2 at)` and `Scrolled(float amount)`. That's enough for drag-and-drop, drawing apps and custom controls.

**Speed:** the canvas keeps what was drawn until `redraw()` is called. A still picture costs nothing, and only canvases that change are drawn again.

## Text editing: the Editor part

An `Editor` is a ready-made part for serious text: code, long documents, logs. `TextBox` stays for short typing. An editor is hard to build well on a `Canvas`, so it belongs in the Kit.

```
Editor code: new Editor { lineNumbers: true, wrap: false, language: "veer" };
code.text: await Files.read(path);

Shortcut findKey: new Shortcut { keys: "Ctrl+F" };
link code.Changed: markUnsaved;
link findKey.Pressed: code.find;
```

A `link` goes to a module's event, so a shortcut is a small module of its own (`Shortcut`), not a call.

| Editor has | What it does |
| --- | --- |
| `text`, `lines()`, `cursor`, `selection` | the whole text, a count of lines, where the cursor is, what's selected |
| `undo()`, `redo()` | undo and redo across every change, kept per editor |
| `find()`, `replace()` | the find-and-replace bar, ready-made |
| `goTo(line)`, `insert(text)` | jump to a line; type text at the cursor |
| `lineNumbers`, `wrap`, `readOnly`, `font`, `tabSize` | fields for how it looks and behaves |
| `language` | colours code by its kind: Veer first, more added as libraries |
| `marks` | an `Array` of underlines and notes on lines, for errors and warnings |
| events `Changed()`, `CursorMoved(int line, int column)`, `Saved()` | linked like any event |

**Big files stay fast:** the editor only draws the lines on screen, so a file of a million lines opens as quickly as a short one.

**Colouring code** comes from a language description, a data block listing its words, comments and text. A new language is a library that supplies one. With `marks`, an editor could show `veer check --json` mistakes as you type, which is the start of an editor for Veer written in Veer.

## Audio

A `Sound` is a template module: one for each sound you want to control. Short sounds load fully; long ones (music, podcasts) stream from the file, so a three-hour file starts at once.

```
Sound click: new Sound { file: "sounds/click.wav", channel: Channel.Effects };
Sound song: new Sound { file: "music/theme.ogg", channel: Channel.Music, repeat: true };

click.play();
song.play();
tween song.volume: 0 over 2;          -- fade out over two seconds
link song.Finished: playNext;
```

| Sound has | What it does |
| --- | --- |
| `play()`, `pause()`, `stop()` | start, pause where it is, or stop and go back to the start |
| `volume`, `speed`, `pan`, `repeat` | fields: loudness 0 to 1, playback speed, left to right from -1 to 1, play again at the end |
| `at`, `length()` | where it is now in seconds (set it to jump), and how long it is |
| a state: `[Stopped, Playing, Paused]` | read from anywhere |
| events `Finished()`, `Failed(string message)` | linked like any event |

**Channels** group sounds so one slider controls many: `state Channel = [Music, Effects, Voice]`. `Audio.volume[Channel.Music]: 0.5;` sets one group, and `Audio.volume[Channel.Music]` reads it, keyed by a state's option as in Veer's rulebook section 10. `Audio.muted: true;` silences everything.

**Formats:** WAV, OGG and MP3 to start with, and FLAC if the library underneath gives it for free.

**Later, if apps need it:** recording from a microphone, choosing the speaker, and effects such as echo. These are left out of the first version to keep it small.

## Networking

**Recommendation: networking is its own library, `"net"`, used by apps and games alike.** Leaderboards, updates and multiplayer need it as much as apps do, so it shouldn't live inside the App Kit. Every call is `async`, so a slow connection never freezes a window or a game.

**Asking a server, and getting an answer** (the web's usual way, called HTTP):

```
import Web from "net";          -- a library both hosts give, the engine and the App Kit

data Weather {
    float temperature;
    string sky;
}

Weather today: await Web.getData("https://example.com/weather");   -- nothing if it doesn't fit
string page: await Web.get("https://example.com");
await Web.post("https://example.com/scores", score);
```

- **Data blocks cross the network** as they cross into saves: an answer that doesn't fit the data block gives `nothing`, never half a value (as Veer's rulebook section 15 does for saves).
- **Downloads** report progress through an event, for a progress bar: `Download d: Web.download(url, path); link d.Progress: bar.setValue;`.
- **Problems** (no internet, a server error, a time limit) stop with a plain message, which `try` can catch.
- **Safe by default:** only `https://` addresses work unless a program asks for plain ones by name.

**Staying connected** to a server, for chat, live updates or turn-based multiplayer, uses a `Connection`:

```
Connection chat: new Connection { address: "wss://example.com/chat" };
link chat.Received: showMessage;
chat.write("Hello!");
```

A connection has a state, `[Connecting, Open, Closed]`, and the events `Received(string text)` and `Lost(string reason)`. Its method is `write`, not `send`, because `send` is already a Veer word for events.

**Later:** fast-action multiplayer for games, where every millisecond counts, needs a different kind of connection (UDP). It belongs in the same library, and is a big piece of design on its own.

**Underneath:** the engine already includes ureq for HTTP. A library such as tungstenite would add the lasting connections.

## Everything else apps need

Beyond drawing and sound, most Windows apps need the pieces below. Each is a ready-made module in the Kit. Anything that waits on the person or the computer is `async`, so the app never freezes while it waits.

| Need | Module | Example | When |
| --- | --- | --- | --- |
| Reading and writing files | `Files` | `string text: await Files.read(path);` | first version |
| Open, save and folder dialogs | `Dialogs` | `string path: await Dialogs.saveFile("notes.txt");` | first version |
| Message boxes | `Dialogs` | `bool sure: await Dialogs.ask("Delete this note?");` | first version |
| Keyboard shortcuts | `Shortcut` | `Shortcut saveKey: new Shortcut { keys: "Ctrl+S" }; link saveKey.Pressed: save;` | first version |
| Settings kept between runs | `Save` | already in Veer (rulebook section 15) | first version |
| Copy and paste | `Clipboard` | `Clipboard.text: note.text;` | first version |
| Opening a link or a file in its own app | `System` | `System.open("https://example.com");` | first version |
| Text in other languages, and right-to-left | built into `Label` and `TextBox` | nothing to write | first version |
| Screen readers and keyboard-only use | built into every part | nothing to write | first version |
| Sharp text on high-resolution screens | built in | nothing to write | first version |
| Making an installable `.exe` | the `veer` command | `veer build --app main.vr` | first version |
| Notifications | `Notify` | `Notify.show("Download finished");` | later |
| Fetching from the internet (see *Networking*) | `Web` | `string page: await Web.get(url);` | later |
| A tray icon | `Tray` | `Tray.icon: "icon.png";` | later |
| Watching a folder for changes | `Watcher` | `Watcher w: new Watcher { folder: path }; link w.Changed: reload;` | later |
| Dates and clocks | `Time` | `print(Time.now().day);` | later |

**Three of these matter more than they look.** Screen readers, other languages and sharp text can't be added later without redoing every part. So they're in the first version even though no one asks for them at the start.

## The layer underneath

**Recommendation: build the Kit's host on the same Rust pieces the Veer Game Engine already uses, so apps and games share one window, drawing and file-dialog layer.** Luau can't open a window, draw or play a sound by itself. So the Kit needs a small Rust program around Luau, a *host*, that does those things when the Kit asks.

**How the App Kit reaches the host: already built, as Veer's rulebook section 18.** Since Veer 0.11, a host gives Veer a library: an ordinary Veer file, brought in with `import` like any other (the engine's is `"game"`). The host then fills in that library's methods with its own Rust versions. No new words are needed in the language, which section 18 requires.

So the App Kit is the host's library, imported as `"app"`:

```
-- inside the App Kit's library, app.vr
export module Window {
    has {
        string title: "";
        Vector2 size: [800, 600];
    }

    method open() { }      -- stands in outside the host; the host fills in the real one
}

export single module Dialogs {
    async method string openFile(Array(string) kinds) {
        return nothing;    -- the host fills in the real one
    }
}
```

The library's own versions stand in when there's no host, so `veer check` and `veer test` still work on an app. One-of-a-kind modules such as `App`, `Dialogs`, `Files`, `Clipboard` and `Audio` are written `single module`, as Veer 0.17 asks.

**Most of the host already exists.** Veer can be run from Rust a frame at a time, with the host's library and fields (`translate_hosted`, `V.hosted`), as the engine does. The App Kit's host is that, plus a window loop and the Rust versions of the library's methods.

**The choices for the host:**

| Option | Good | Bad |
| --- | --- | --- |
| **A. The engine's stack: eframe and egui on wgpu, rfd for dialogs** (recommended) | Already in the engine, so one layer for both. Many ready-made controls, screen-reader support through AccessKit, and redraws only when something changes. | egui has a look of its own, and deep restyling is limited. It redraws a whole window at a time rather than single parts. |
| B. Our own drawing on wgpu, with separate libraries for windows, text and screen readers | Full control of every pixel and the look. | Months of work before the first button, and screen readers and other languages are hard to get right. |
| C. A web view inside a window (as Tauri does) | Web pages can do anything on screen. | Two worlds to bridge, a heavy program, and a step towards web development inside the app kit. |
| D. Windows' own controls | Looks exactly like Windows. | Windows only, and an old, awkward base to build on. |

Option A gets apps running soonest and shares work with the engine. The Kit's Veer side (parts, looks, events) doesn't depend on egui. So if egui's look ever becomes a limit, the host could move to option B without any app having to change.

**Sound** isn't in the engine yet. A Rust sound library such as kira or rodio would serve both: kira is built for games, with mixing groups and smooth fades, and suits the channels above. Which one should be decided together with the engine's sound.

Sources: the engine's Cargo.toml and README, read 2 December 2026 ([Veer Game Engine](https://github.com/Rhyslos/Veer-Game-Engine)); Veer's rulebook, DECISIONS.md and CHANGELOG.md at 0.18 ([Veer](https://github.com/Rhyslos/Veer)).

## What's still needed

**Nothing more in the language.** Veer 0.18 has the whole rulebook, the project lead's 2 December answers (`init`, `quit;`, `strict;`) and a way to run inside a host (section 18). The App Kit needs only its own pieces:

1. **The App Kit's library,** `app.vr`: the modules in this document, written in Veer, with stand-in methods.
2. **The host program in Rust:** a window loop around Veer's frame-by-frame runner, filling in the library's methods for windows, drawing, sound and dialogs.
3. **A way to give an app to people:** `veer build --app`, packing the host, the library and the app into one `.exe`.

These are built here, in this repo, using Veer as a Rust library, as the engine does.
