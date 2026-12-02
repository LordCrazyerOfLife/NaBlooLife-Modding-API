# NaBlooLife Modding API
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
| `mod-api.js` | The API. Built into NaBlooLife-Overhaul as `scripts/tools/mod-api.js` |
| `nabloo-mod-api.standalone.js` | Same API as a mod file: add it first in **Main Menu → Custom Mod Sources** |
| `docs/MODDING-API.md` | Full reference |
| `examples/example-api-mod.js` | Two example mods covering most of the API |

## Using it as a mod

1. Add `nabloo-mod-api.standalone.js` in Custom Mod Sources (only needed if the game doesn't already include the API).
2. Add your mod afterwards.

Mods run with full access to the page. Only load code you trust.
