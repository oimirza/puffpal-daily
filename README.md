# Puffpal Daily

A cute 3D virtual pet game built around Malaysian kuih. Pick a kuih, hatch it, and care for it every day: feed it, give vitamins, run health checks, train it and dress it up. It evolves step by step through its real recipe until it becomes the actual kuih.

Made for phones held upright, and it also works on desktop.

## Play

- **Game:** `index.html`
- **Character sheet** (all 25 characters in 3D): `kuih.html`

Open either file in a browser, or turn on GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root).

## The five kuih

| Kuih | Recipe steps |
|---|---|
| Ondeh-ondeh | Gula melaka → Pandan dough → Boiling → Hot and wet → Rolled in kelapa |
| Karipap | Potato → Curry filling → Wrapped in pastry → Frying → Golden karipap |
| Seri muka | Santan → Steamed pulut → Pandan custard poured → Steaming → Seri muka slice |
| Kuih bahulu | Egg → Whisked batter → In the brass mould → Baking over sabut → Golden bahulu |
| Kuih lapis | Ubi kayu → Santan batter → Coloured → Steamed layer by layer → Kuih lapis slice |

## Notes

- Progress saves in the browser (localStorage).
- Settings has two testing buttons, **Skip to tomorrow** and **+100 XP**, for trying evolutions quickly. Remove them before a public launch.
- Built with three.js r128 loaded from cdnjs. No build step.
