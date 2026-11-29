# Bugame: concept, design and requirements

## Context
New, empty repo (`chaplinta/bugame`, branch `claude/bugame-perth-bug-game-gbetu5`). Goal: a browser game for kids aged 5–8 where you play as real Perth bugs doing what those bugs really do. Accuracy level: real named species, true diet/predators/abilities; the game only simplifies size, time and numbers.

The user wants all three structures (missions, open world, life cycle). They fit together as layers:
- **Open world**: a Perth map is the hub. Each spot is a real place with its own bug.
- **Missions**: at each spot you play short missions built on that bug's real behaviour.
- **Life cycle**: missions run in life-stage order (egg → larva/nymph → adult). Finishing a stage unlocks the next one.

## Core concept
"Be a bug in Perth." Pick a place on the map, hatch as its bug, and grow up by surviving and doing the bug's job. Every action the game teaches is something the real animal does. Facts pop up at the moment they happen ("You buzzed! Honey bees can't do that.").

## The map (hub)
Stylised Perth: coast, river, Kings Park, a suburb, wetlands. Tap a location to enter.

| Place | Bug | Habitat |
|---|---|---|
| Kings Park | Bull ant (*Myrmecia*) | Banksia woodland, sandy soil |
| Suburban backyard | Blue-banded bee (*Amegilla*) | Garden, native flowers, soil bank |
| Cottesloe dunes | Coastal peacock spider (*Maratus speciosus*) | Dunes, spinifex |
| Herdsman Lake | Blue skimmer dragonfly (*Orthetrum caledonicum*) | Lake, reeds |
| Later | See "Later bugs" below | — |

## Scope of "bugs"
"Bug" means any small invertebrate kids would call a bug: insects, spiders, snails and slugs, worms, slaters, centipedes, freshwater crayfish. The game teaches the groups as it goes (6 legs = insect, 8 legs = arachnid, one foot and a shell = gastropod, many segments and no legs = worm).

## Later bugs (Perth candidates)
| Bug | Group | Mission idea | Accuracy notes |
|---|---|---|---|
| Golden orb-weaver (*Trichonephila edulis*) | Spider | Build a web strand by strand, repair it, wrap prey | Common in Perth gardens and bush |
| Redback (*Latrodectus hasselti*) | Spider | Tangle web under a ledge, catch walking prey | Venomous: teaches "look, don't touch" |
| Native land snail (*Bothriembryon*) | Gastropod | Leave a slime trail, seal the shell to survive the dry summer | Native to SW WA; the common garden snail is introduced (a good fact) |
| Earthworm | Worm | Tunnel, drag leaves down, make castings that feed plants | Most Perth garden worms are introduced; native SW WA species exist. Predator: Australian magpie. Not kookaburra, which is introduced in WA |
| Gilgie (*Cherax quinquecarinatus*) | Crustacean | Burrow down as the wetland dries in summer | Native to SW WA wetlands |
| Slater | Crustacean | Roll up or hide under bark, stay damp | Many in gardens are introduced; native species exist |
| Christmas or jewel beetle | Insect | Larva in wood or soil, adult on flowers | Pick a species with Perth records |
| Cicada | Insect | Years underground as a nymph, then climb out and moult | Use the life-cycle structure |

## Bugs: life stages and missions
Each bug gets 2–3 short stages (2–4 min each). Verbs stay to two at most: **move** plus **one action button**.

**Bull ant**
1. *Larva*: stay still in the nest while workers feed you; tap to wriggle when food arrives. Teaches that larvae eat insects.
2. *Worker*: forage alone by sight, sting big prey (caterpillar), carry it home. Predator: echidna. Adults drink nectar.
3. Optional: *queen's nuptial flight* after rain.

**Blue-banded bee**
1. *Larva in the burrow cell*: eats the pollen ball the mother left.
2. *Adult female*: buzz-pollinate Dianella and Hibbertia (hold the button), carry pollen to the burrow. Kangaroo paw gives a fact: it's pollinated by birds. Predator: rainbow bee-eater.
3. *Male at dusk*: find a stem and clamp on with your jaws to sleep.

**Coastal peacock spider** (teaches "spiders aren't insects": 8 legs, 2 body parts)
1. *Spiderling*: hatch from the egg sac, hunt tiny prey.
2. *Hunter*: stalk flies (they flee if you rush in), jump with a silk safety line. Predator: spider wasp.
3. *Courtship*: rhythm dance. Raise the fan, wave legs in time; a wrong move means the female leaves.

**Blue skimmer dragonfly**
1. *Nymph underwater*: shoot out the hinged jaw (labium) to catch tadpoles and mosquito larvae; avoid fish.
2. *Emergence*: climb a reed and shed your skin (simple tap/hold sequence).
3. *Adult*: catch mosquitoes mid-air, dart away from an Australian hobby (falcon). Males are blue, females yellow-brown.

## Game design rules for ages 5–8
- No reading needed to play. Icons and an arrow show the goal; facts are short, with optional read-aloud via the Web Speech API.
- Gentle failure: getting caught sends you back home and drops what you carried. No game over in the first stages. Hearts only from stage 2 on.
- Sessions under 5 minutes per mission.
- Big touch targets, one action button, drag-to-move or tap-to-move on tablets, arrows/WASD + Space on PC.
- Rewards: stickers in a **Bug Book** (one per fact learned, one per life stage completed). Book shows the real-size silhouette of each bug.
- Nothing gory. Predators "chase" and "catch"; prey gets "carried home" or "eaten" with no blood.

## Accuracy requirements
- Each bug has a `facts` list in data. Each fact has a short source note (WA Museum, Australian Museum, CSIRO, Atlas of Living Australia) kept in `docs/facts.md`, not shown to kids.
- Predators, prey and plants must occur in that Perth habitat (check ALA records). London is the one place outside Perth: everything in it must live in London (sources in `docs/facts.md`, London).
- Allowed simplifications: size scaling, compressed time, fewer individuals. Each one goes in `docs/facts.md`.
- No invented abilities. Bugs only get verbs the real animal has.
- The Bug Circus is labelled as pretend on every act page; each act is a documented behaviour (pulling, the jumping spider's dragline, bridging lines, bark camouflage, walking on water) and the one invented control (Land in the gymnastics, Settle in the circus) is named as the game's own.
- Controls on a touch screen: the side-on levels are steered with the thumb pad in the bottom left (js/pad.js, `pad: true` on the level) and the action button in the bottom right; a finger on the picture does nothing there. Every other level is steered by dragging. The camera keeps the bug out from under the pad.
- Other bugs in a level (js/npc.js) are scenery that moves: kept in `g.npcs`, never in `g.items`, so no level's rules can see them. One of the player's own kind needs no source; any other animal needs one saying it lives in that habitat (the rule above), or it is left out.
- 3D flights are built with `flightLevel({...})` (js/flight.js), so a fix to the flying, the camera or the hunter lands in every one of them. A level gives its ground, its stops, its solids (boxes: roofs to settle on, bridges to pass under, walls that turn her) and its scenery. Nothing in the air hunts unless a source says it does.
- London has its own map; each London level has its own season. The trains' wind is real but being blown back is pretend, and both the level's page and `docs/facts.md` say so. People only wave a bug away (no swatting), and only inside the red zone that shows where they are looking. The cheeky extras are jokes, not facts, unless a fact goes with them. No startle flash for the Jersey tiger, since no source confirms one. London must look like London: a landmark is drawn only where it stands or can be seen from (docs/facts.md, Landmarks in backgrounds), and each level's I-spy list is names only, no facts. The Tube's roundel is TfL's trademark, used at the owner's decision. The fox is the one playable animal that is not a bug, and it has no Real size page. Since 3.24 the level does not show her eating bugs, at the owner's decision (she does eat them: `docs/facts.md`, the fox); she hunts the mouse and carries toys home. The darts players and caller are made up: no real person appears. Nothing in the darts level swats, sprays or hits the wasp.
- The Bug Olympics are labelled as pretend games on every event page; the bugs only do what they really do (jump, dart, dig, carry, buzz, click and flip) and every number in the text is sourced.
- Player designs (Paint a bug) are labelled as such and never replace the real pictures: one individual wears the design, the species keeps its real look everywhere else, and the Bug Book shows both.
- Real size: every figure is a published body length or wingspan (sources in `docs/facts.md`, Real size), said as "about"; the screen scale is a guess for the kind of device until the player matches a 20 cent coin, and the screen says which.
- The Bug quiz asks only what the game's own sourced facts say; every question's fact points at its section in `docs/facts.md`.

## Technical requirements
- Plain HTML5 Canvas + vanilla JS, no build step. Runs from `index.html` or GitHub Pages. Classic `<script>` tags so `file://` works.
- A 600-tall logical canvas whose width follows the screen's shape (960 to 1320, set when a level starts), scaled to fit and DPR-aware; a phone held upright letterboxes the 960-wide view. Big worlds show more sideways on a wide screen; the one-screen scenes (garden, web, hand) widen with it. The map keeps its own 960×600 picture.
- Art: everything is drawn in code, no image files. The look is field-guide realism: correct anatomy, real colours, natural light from the top-left of the screen. How it is done:
  - `ell()` in `art.js` is the unit of shading: radial gradient, a material tile multiplied over it (chitin, hair, leaf, scales), a rim of light on the lit edge and shadow on the far edge, a specular glint on shiny materials.
  - `textures.js` makes seamless 128 px tiles from seeded value noise and Worley cells once per page. Tiles are pure black or white with alpha, so a plain overlay gives the same result as multiply or screen and is cheaper.
  - `sprite-cache.js` pre-renders anything that stands still or loops simply (plants, scenery, visiting creatures) into bitmaps keyed by state, heading (light turned in 8 steps) and resolution. The bug you play is drawn live every frame.
  - `ground.js` paints each level once: a quarter-resolution noise field colour-ramped and lit like a relief map, then fine detail (grass blades, soil crumbs, sand grit, leaf litter) drawn once into a seamless tile and repeated, then canopy shade at a third of the resolution. Backgrounds keep their own scenery on top (`art-ground.js`).
  - Where WebGL is available, the drawings are replaced by small three.js models rendered into the same sprite cache (`render3d.js` holds the renderer, the lighting rig and the model kit; `models-bugs.js`, `models-animals.js`, `models-plants.js` and `models-props.js` hold the models). Every creature, plant and prop is built from capsules, lathes, instanced hairs and painted maps in sprite units, lit by a sun at the same top-left azimuth the 2D art uses, with real cast shadows on a shadow catcher, sky light and an environment map; top-down, side-on (beach) and isometric (backyard) cameras. The ground tiles are rendered the same way, so grass and litter have real shadows. The 2D drawings stay as the fallback: no WebGL, software rendering, `?no3d=1`, or the "3D pictures" toggle on the map.
  - Wings are plain transparency with iridescence (three r158's transmission pass goes milky over a transparent background), and nothing serialises a texture into a cache key.
  - Budgets are checked by `tests/perf.js`: with the CPU throttled four times, a frame's draw must stay under 9 ms at the 95th percentile and a level must be up in 1.6 s including rasterisation.
- Data-driven: bugs, stages, facts and places in `js/data/*.js`; shared engine (movement, predator AI, collisions, toasts, timers) in `js/engine.js`; per-mission logic in small modules.
- Progress saved in `localStorage` (wrapped in try/catch, game works without it).
- Audio optional: on by default, with a sound toggle on the map and in the game; read-aloud toggle, off by default. Microphone optional ("Shout to buzz"), off by default, asked for only when switched on, listened to live and never recorded.
- Accessibility: colour-blind-safe goal markers, no flashing, pause button.

## Proposed file layout
```
index.html, style.css, README.md
js/engine.js      loop, input, entities, predator AI, toasts
js/sprites.js     bug, predator, plant drawings
js/map.js         Perth hub screen
js/book.js        Bug Book / stickers
js/missions/*.js  one per stage (ant-worker.js, bee-adult.js ...)
js/data/bugs.js   species, stages, facts
docs/facts.md     facts with sources and simplifications
```

## Build order
1. **MVP**: engine + the four adult missions (ant worker, bee adult, spider hunter + simple dance, dragonfly adult), a simple menu in place of the map, facts as toasts, an end screen listing facts learned.
2. Perth map hub + Bug Book + progress save.
3. Life-cycle stages (larva/nymph/spiderling) and the stage unlock chain.
4. Read-aloud, sound, more bugs.

## Verification
- Serve with `npx http-server` and drive each mission with Playwright (Chromium at `/opt/pw-browsers`): load, start every bug, simulate keys and the action button, screenshot, and check the win and caught paths fire with no console errors.
- Manual check on a phone-size viewport (touch move + action button).
- Check every in-game fact against `docs/facts.md` before each release.
