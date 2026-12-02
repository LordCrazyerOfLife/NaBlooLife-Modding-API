# NaBlooLife Modding API

`window.NABLOO` (alias `MOD_API`) · API level **1**
A small, documented API for NaBlooLife mods: events, menu and activity rows, life events, settings,
custom stats, inventory, achievements, boolean game states (`is.married`, `is.rich`, …), UI helpers and console commands.

```js
NABLOO.mod({ id: "my-mod", name: "My Mod", version: "1.0.0" }, (m) => {
  m.menu.add({ id: "hi", title: "My Mod", text: "Say hi", onClick: () => m.notice("Hi", "It works!", null, true) });
  m.on("age", ({ age }) => m.is.rich && m.say(`<i>Rich at ${age}.</i>`));
});
```

## Files

| File | What it is |
|---|---|
| `mod-api.js` | The API |
| `nabloo-mod-api.standalone.js` | Same API as a mod file: add it first in **Main Menu → Custom Mod Sources** |
| `examples/example-api-mod.js` | Two example mods covering most of the API |

## Install

1. Add `nabloo-mod-api.standalone.js` in Custom Mod Sources (only needed if the game doesn't already include the API).
2. Add your mod afterwards. Load order matters: the API goes first.

Mods run with full access to the page. Only load code you trust.

## Quick start

```js
NABLOO.mod({ id: "my-mod", name: "My Mod", version: "1.0.0" }, (m) => {
  m.menu.add({ id: "open", title: "My Mod", text: "Do a thing",
               onClick: () => m.notice("Hi", "It works!", null, true) });
  m.on("age", ({ age }) => age === 18 && m.say("<i>I'm an adult now.</i>"));
});
```

The setup function runs once the game is ready, and again each time the mod is switched on.
When it is switched off (or `m.dispose()`), every listener, row, event, timer, style and wrap added through `m` is undone.

`NABLOO.mod(meta, setup)` — `meta.id` is required (`a-z 0-9 - _ .`). Returns the handle `m`.
Loading the same id twice replaces the earlier copy.

## The handle `m`

| Member | What it does |
|---|---|
| `m.on(event, fn)` | Listen to a game event (list below). Returns an unsubscribe function. |
| `m.menu.add({id,title,text,icon,order,onClick})` | Row in Main Menu → **Mods**. `text` may be a function. `m.menu.remove(id)` |
| `m.activities.add({id,title,text,icon,minAge,onClick})` | Row at the top of the Activities list. Greyed out below `minAge`. |
| `m.events.add({...})` | Random life event offered after birthdays (see below). |
| `m.store.get/set/remove/keys` | Persistent storage for the mod (all lives, localStorage, JSON values). |
| `m.life.get(key, default)` / `m.life.set(key, v)` | Data saved **inside the current life's save** (lives in `state.modData[id]`). |
| `m.wrap(name, (orig, ...args) => ...)` | Replace a game function declared with `function` (e.g. `"notice"`, `"die"`). Wrappers stack. |
| `m.css(text)` | Add a `<style>`; removed on switch-off. |
| `m.timer(fn, ms, repeat?)` | `setTimeout`/`setInterval` that is cleared on switch-off. |
| `m.cleanup(fn)` | Run `fn` on switch-off. |
| `m.say(html)` · `m.notice(title,text,onOk,force)` · `m.card(opts)` | Shortcuts to `game.*`. |
| `m.game` `m.ui` `m.lib` `m.api` | The shared helpers below. |
| `m.enable()` `m.disable()` `m.dispose()` | Manual control. Mods loaded from Custom Mod Sources get an on/off switch automatically. |

## Events

`ready` · `beforeAge {age}` (just before the year passes) · `age {age}` · `life {id}` (new/loaded life) · `death {age,cause}` · `money {from,to}` ·
`stat {name,from,to}` · `render` (stats redrawn) · `menu` (Main Menu drawn) · `activities` (Activities drawn) ·
`state {name,value}` and `state:<name> {value}` (a boolean state flipped) · `screen {title}` (a `ui.screen` opened) · `event {id,choice}` (a mod life event was answered) · `item` · `modstat` · `achievement` · `setting` · `modLoaded`.

Listener errors are caught and logged; they never break the game or other mods.

## Life events

```js
m.events.add({
  id: "found-wallet",          // unique inside your mod
  title: "Lost Wallet",
  text: "You find a wallet with $200 inside.",   // string or (ctx) => string
  tag: "Event", icon: "emoji/1f45b.png",
  minAge: 12, maxAge: 80,
  chance: 0.1,                 // 0–1 per birthday, or ({state,age}) => 0–1
  when: ({ state }) => state.money < 1000,       // optional extra condition
  once: true,                  // default true: at most once per life
  choices: [
    { label: "Keep it", effect: { money: 200, stats: { Happiness: 3 } }, log: "I kept a wallet." },
    { label: "Hand it in", result: "The owner thanks you.", run: (ctx) => {} },
  ],
});
```
At most one mod event is shown per birthday. Choice fields: `effect {money, stats}`, `log` (life log line),
`result` (popup text), `run(ctx)` (any code), `when(ctx)` (hide the choice).

## `game` — read and change the life

`state` (raw) · `age` · `alive` · `money` · `addMoney(n, why?)` · `setMoney(n)` · `stat(name)` ·
`addStat(name, delta)` · `setStat(name, v)` (0–100, names: Happiness, Health, Smarts, Looks) · `refresh()` ·
`say(html)` · `notice(title,text,onOk,force)` · `card({tag,title,lead,iconSrc,choices:[[label,fn]],rows,ok,close})` ·
`confirm(...)` · `play(sound)` · `save()` · `whenClear(fn)` (after popups close) · `ageUp()`.

## More on the handle `m`

**Settings** — an options screen for your mod, saved automatically. A "<Mod> Settings" row appears in Main Menu → Mods.
```js
m.settings.add({ id: "bonus", type: "number", title: "Bonus", min: 0, max: 100, default: 10, onChange: (v, old) => {} });
// types: toggle · number · choice (options: ["a","b"] or [{value,label}]) · text
m.settings.get("bonus"); m.settings.set("bonus", 20); m.settings.open();
```

**Time** — `m.later(years, "name", data)` + `m.onLater("name", (data) => …)` runs in N years and survives save/load.
`m.every(10, ({age}) => …)` runs every N birthdays.

**Inventory** (per life) — `m.inventory.add(id, n)` · `remove(id, n)` (false if not enough) · `count(id)` · `has(id, n)` · `list()` · `clear()`.
Fires the `item` event.

**Custom stats** with bars — `m.stats.define({id,name,start,min,max,color})`, then `get/set/add/list` and `m.stats.open()` for a screen.
Fires `modstat {mod,id,from,to}`.

**Achievements** (kept across lives) — `m.achievements.add({id,title,text,when:(ctx)=>bool})` unlocks itself when `when` is true
(checked each birthday and when money or a state changes); `m.achievements.unlock(id)` does it by hand. Uses the game's own banner.

**Console commands** — `m.command("give", ([n]) => …, "help text")`, then `NABLOO.exec("give 5")` from the console.
Built in: `help money stat age flags mods`.

**Sharing code** — `m.share({ ...functions })`; other mods call `NABLOO.use("your-id")` or `NABLOO.whenMod("your-id", fn)`.
`meta.requires: ["other-id"]` warns when a dependency is missing. `meta.version` + `meta.migrate(old, new, m)` runs when the player updates your mod.

**Mod API Inspector** — Main Menu → Mods → *Mod API*: see loaded mods, switch them, and see which states are true.

## Boolean states

`game.is.<name>` (also `m.is.<name>`) are read-only getters that always give `true` or `false` — never an error,
and `false` when no life is loaded. `m.has("rich", "married")` is true only if **all** listed states are true.
`game.flags()` returns every state as one object.

| Group | States |
|---|---|
| Life | `alive` `dead` `baby` `toddler` `child` `teen` `adult` `youngAdult` `middleAged` `senior` `elderly` `centenarian` `male` `female` `oldEra` |
| School / work | `student` `inCollege` `hasDegree` `employed` `unemployed` `retired` `inMilitary` |
| Money | `broke` `inDebt` `wellOff` `rich` `millionaire` `multiMillionaire` `billionaire` `homeless` `ownsBusiness` `hasCar` `hasLicense` |
| People | `married` `single` `hasExes` `hasKids` `hasPets` `royal` `famous` |
| Trouble | `inPrison` `hasRecord` `felon` `inCartel` `inMafia` `inPolitics` `addicted` |
| Stats | `happy` `depressed` `healthy` `sick` `dying` `smart` `genius` `dumb` `attractive` `ugly` |

Thresholds: a stat is "high" at 80+ (`genius` 95+) and "low" below 20 (`sick` below 30, `dying` below 10);
`rich`/`millionaire` is $1,000,000+.

Listen for changes: `m.on("state", ({name, value}) => ...)` or `m.on("state:married", ({value}) => ...)`.
Add your own: `m.defineState("cursed", (s) => !!s.modData?.["my-mod"]?.cursed)` — it then works as
`m.is.cursed`, in `m.has(...)` and in the state events. Use `when: ({state}) => ...` or `m.has()` to gate events.

## `ui`

* `ui.screen({ title, sub, back, sections:[{ title, rows:[{ id, icon, title, text, onClick, disabled, chev }] }] })` —
  a full themed game screen (same look as the built-in menus, dark mode included). Call it again to refresh.
* `ui.close()` · `ui.css(text, id?)`

## More `game` and `ui`

`game.player` ({first,last,age,gender,country,city,money,era}) · `game.family` · `game.children` · `game.spouse` ·
`game.unlockAchievement(name, text)`.

`ui.toast(text, ms)` · `await ui.yesNo(title, text)` → boolean · `await ui.prompt(title, text, value, type)` → string or null ·
`await ui.choose(title, text, ["A","B"])` → index or -1 · `ui.ask({title,text,buttons,input})` · `ui.bar(0-100, color)` → HTML.

## `lib`

`rint(a,b)` · `chance(p)` · `pick(array)` · `weighted(items, weightFnOrKey)` · `shuffle(array)` · `seed(str)` (repeatable random) ·
`clamp(v,lo,hi)` · `usd(n)` · `compact(n)` ($2.5M) · `ordinal(n)` · `plural(n,"item")` · `tpl("Hi {first}", vars)` · `uid()` · `esc(text)` (HTML-escape).

## Top-level `NABLOO`

`api` · `version` · `mod()` · `mods()` · `get(id)` · `has(id)` · `ready(fn)` · `on(event, fn)` · `emit(event, data)` ·
`wrap(name, fn)` · `require({ api: 1 })` (throws if the game's API is older than your mod needs) · `game` · `ui` · `lib`.

Mods can talk to each other with `NABLOO.emit("my-mod:thing", data)` / `NABLOO.on(...)` and check
`NABLOO.has("other-mod")`.

## Notes and limits

* Game constants like `say`, `state`, `sList` are read-only from outside; use `game.*` and `ui.*`.
* `wrap()` only works on functions declared with `function` in the game scripts.
* `m.life` data is part of the save, so keep it small and JSON-safe.
* Only run mods you trust: they run with full access to the page.
