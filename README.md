# models-realistic-by

Realistic units, animals for its specials and its Wonders, for [civ.one](https://civ.one)'s 3D map, adapted from models
on Sketchfab by their authors, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Wherever they're used,
credit the authors as [CREDITS.md](CREDITS.md) does.

The set draws 29 unit types, mostly the later ones: Diplomat, Paratroopers, Fanatics, Mech. Inf., Cannon, Artillery,
Howitzer, Armor, Freight, Nuclear, Cruise Missile, Fighter, Helicopter, Stealth Fighter, Galleon, Destroyer, Cruiser,
AEGIS Cruiser, Battleship, Submarine and Carrier, and the Religion plugin's Missionary (a friar with a walking stick),
Great Prophet (a bearded prophet in a long robe) and Inquisitor (a man in a long coat and a wide-brimmed hat, holding
up a torch; made with AI), and the Great people add-on's Great Scientist (a scholar in a
long robe, holding a rolled parchment), Great Engineer (an old man in a long coat, on mechanical legs, holding a
hammer), Great Merchant (a trader in a fur-trimmed coat and hat, a pack on his back and a money bag in his hand), Great
Artist (a minstrel in a hood and tunic, holding a lute) and Great General (a hussar of about 1800, holding a lance with
a pennant). It also draws the animals of five specials: an elephant (Ivory),
an elk (game in forests), seals, pheasants and a blue whale (Whales). The elephant is made with AI, as its page says.
Eight more specials are plants, rocks and an oil well: wheat, Canna lilies (Spice), a log pile (the grassland's Shield),
a crystal cluster (Gems), a banana plant (Fruit), a lump of coal, a date palm (the Oasis's, whose pool the map draws)
and a pumpjack (Oil), which nods. And it draws eleven Wonders: the Pyramids, the Statue of Liberty, the Eiffel Tower
(made with AI, as its page says), Shakespeare's Theatre (the Globe), Women's Suffrage (a capitol), the Hoover Dam (a
gravity dam), King Richard's Crusade (a castle), Copernicus' Observatory (Turku's observatory of 1827, cut flat just
above its hill, taking its front step), Magellan's Expedition (the Nao Victoria), Darwin's Voyage (a three-masted
frigate of the 1790s, a ship of the Beagle's era) and the Religion plugin's Stonehenge (a model of the monument as it
stands, on its circle of grass, the sarsen circle's run of standing lintels at the front). Each is laid on its site in a
city as the map lays a Wonder: still and as it is, sized to the site, standing on the middle of its footprint, or, for
the two ships, afloat.

[models-realistic-cc0](https://github.com/civ-clone/models-realistic-cc0) draws the rest of the realistic units, under
CC0. Some of these types are drawn by [models-cimpletoon](https://github.com/civ-clone/models-cimpletoon) too.
civ.one's 3D map draws each type from one set.

## What's here

- **`models/*.glb`:** one glTF binary for each model, facing `+z`, with one baked colour texture (JPEG, 256 px for
  people, animals and the Pyramids and 512 px for the rest), a second for a prop, and, for a unit, a PNG at half the
  size of the one it goes with for its owner's colour. Each was cut down to its budget where it was over (2,000
  triangles for a person, 2,500 for the Paratroopers with their parachute, 3,000 for a vehicle or gun, 2,500 for an
  aircraft or missile, 3,500 for a ship, 600 to 1,500 for an animal, and 1,500 to 8,000 for a Wonder), and its
  colour baked into the texture. Each carries its credits in `asset.copyright`, and its credits, licence and what was
  done to it in `asset.extras`.
- **Put together:** the Diplomat wears a top hat, the Paratroopers stand under a parachute, the Fanatics and the
  Inquisitor carry a torch and the Missionary a hooked walking stick (a museum's scan, CC0), each from a model of its own. The Missionary is the
  Fanatics' friar, with the stick in his fist where their torch is, and without the little cross on his chest, so he
  serves any religion. The Great people each hold something from a model of its own: the Great Scientist a rolled
  parchment, the Great Engineer a hammer, the Great Merchant a money bag, the Great Artist a lute and the Great General
  a lance, its pennant hung limp along the shaft. The Paratroopers' soldier I generated in Meshy (CC0, made with AI: an image from a text prompt
  with Google's Nano Banana, then a model from the image); the file is CC BY because of its parachute. The Paratroopers
  are one soldier under a canopy 3.2 m wide: draw them once, not as a squad, or the canopies cut through each other.
  With the canopy they're 5.9 m tall, so they have a scale of their own, 0.045, which draws them 0.26 squares tall,
  about as tall as a rider; their soldier is drawn smaller than other people.
- **Animated:** the Fighter keeps its propeller's animation and the Helicopter its rotors' and wheels', each with its
  parts as their nodes place them. The rest are one mesh each, standing still (but for the rigged figures and the
  animals with clips below), as the Wonders must.
- **Standing and floating:** a model stands on its origin, centred across and along, at its real size in metres. A
  ship floats with its origin at the waterline, its draught under it (`extent.draught`), and so does the blue whale,
  its back above it. Aircraft rest on the ground; the 3D map lifts them.
- **`models/rigged/diplomat.glb`:** not in the manifest. The Diplomat with its own 72-bone skeleton and its author's 25
  animations (idle, walking, running, talking, sitting, turning, a jump, blinks and mouth shapes), the hat on its head
  bone. Play an animation: at rest it lies flat.
- **The owner's colour:** each unit's model takes its owner's colour on one part (the Great General on two: his
  uniform and the pennant on his lance), as models-0ad and models-cimpletoon do (the animals and the Wonders are drawn
  as they are):
  - **people:** their jacket or robe (and the Diplomat's tie), and the Paratroopers' parachute;
  - **guns:** the Cannon's carriage and wheels, and the Artillery's and Howitzer's paint;
  - **vehicles:** the Armor's upper hull and turret, the Mech. Inf.'s hull and the Freight's canvas cover;
  - **missiles:** the Nuclear's green bands and the Cruise Missile's wings;
  - **aircraft:** their wingtips, and the Helicopter's tail boom;
  - **ships:** a band along the hull, the Galleon's below its rail, the Carrier's island too, and the Submarine's
    conning tower.

  Those faces are a primitive of their own, drawn with a material that says `extras.playerColour` and a PNG at half
  the texture's size. Where the owner's colour goes, the PNG is grey, shaded as the texture is there but lifted to a
  light grey, with its alpha 0, and civ.one draws it as `rgb × mix(owner, white, alpha)`. Where a rule goes texel by
  texel (`cut`), as for bands and wingtips, and the colour ends partway across a face, the rest of that face is the
  texture's colour, solid, at that half size. The rest of each model is drawn from its JPEG as before. Where the
  colour goes is each model's `owner` rule in `roster.json`. The rigged Diplomat has none yet.
- **Poses:** the Fanatics, made standing with their arms held out and their hands open, hold their torch upright at
  their side in a fist, the other arm down, its hand curled and its fingers together. The Diplomat stands as in the
  first frame of his idle. The Missionary holds his stick upright in his fist, its foot on the ground, and the Great
  General his lance so. The Great Scientist, Great Engineer, Great Merchant and Great Artist hold theirs in their right
  fist, the forearm raised, as the Missionary does (the bag and the lute hanging by their necks), the other arm down.
  The Great Artist, made mid-stride, stands with his legs straight. The Inquisitor holds his torch up before him, his
  forearm raised above level. The
  Great Prophet, made standing with his arms held out and his hands open, stands with his arms at his sides, his hands
  curled. The Paratroopers' soldier, made standing with his arms held out, stands under his parachute
  with his right hand closed on the pistol grip of the SMG slung across his belly and his left hand up, closed on his
  left riser.

  A figure is posed by `tools/blender/stance.py`, as its `stance` in `roster.json` says: a skeleton fitted to it where
  it stands in the file, the way each bone should point, any pieces that move whole (the torch; the Paratroopers' SMG,
  carried by his chest as its sling does, and his canopy, carried by his hips, its risers' ends by his chest), and how
  a hand's fingers curl (`fingers`: the Fanatics' right hand a fist, which holds the torch across its palm, its
  fingers closed on the shaft, and their left curled, its fingers drawn together; the Paratroopers' both closed).
  A box or line held whole may instead give its bone a `share` of its points' weights, so boxes nested within each
  other ease a piece from one bone to another (models-realistic-cc0's Knights' caparison uses it; nothing here does).
  Blender weights each point to the bones near it, and the file's points and normals are moved; nothing else in it
  changes but a mark on the mesh (`extras.posed`).
- **Rigged and animated:** the Fanatics, the Missionary, the Great Prophet, the Inquisitor, the five Great
  people and the Paratroopers, besides the Diplomat's own skeleton and clips above.
  `tools/blender/rig.py` rigs a posed figure with its clips, as models-realistic-cc0's Partisans and riflemen are (a
  held weapon can be brought to the shoulder in both hands, and fire from its muzzle): as its `rig` in `roster.json`
  says, into `models/rigged/<model>.glb`, which the manifest then names (`rigged`). That's where the Diplomat's extra
  is, so it would move before the Diplomat were rigged; `build.py` and `check.py` refuse the two in one place. A prop
  can be shown only in some looping clips (`only`: models-realistic-cc0's Settlers' shovel, in `work`; nothing here
  uses it).

  A model can also be a group of members, each built as a model is and placed by `tools/blender/join.py`, as
  models-realistic-cc0's Settlers are (several people, each rigged on their own, and the cart they pull, its wheels
  turning); nothing here is one yet.

  The Fanatics have models-realistic-cc0's Partisans' `idle` (3 s) and `move` (1 s), which loop, and `die` (1.5 s),
  their torch held up as they stand, and a `fight` of their own (1.5 s, played once): the torch drawn back by the
  shoulder and thrust out at arm's length, upright, its burning head at an enemy's face, landing at 0.5 s (its
  `strike`). It's a thrust, so nothing flies. Fallen, they lie along the ground from their hood's thick cowl to their
  robe's hem and right heel, their back a few centimetres up, the torch on the ground beside them.

  The Missionary has the Fanatics' `idle`, `move` and `die`, his stick held as their torch is, and no `fight`, as he
  doesn't fight. The Great Prophet has them too, without the torch: his right arm hangs and swings as his left does,
  half a stride apart. The Inquisitor has them with his torch held up, and falls with his head bent forward, so that he lies
  flat rather than on the brim of his hat; the skirt of his coat hangs from his hips, only partly following his legs.
  The five Great people have the Missionary's, each holding what he carries as the Missionary
  holds his stick (the Great Engineer's hammer, two parts, is held whole by his hand rather than on a joint of its
  own).

  The Paratroopers stay under their canopy. In `idle` (3 s) it sways a little either way above him as he looks up at
  it now and then; in `move` (1 s) he and it swing to and fro about his feet. In `fight` (1.5 s, played once) he
  braces and turns to his right (his chest, and the whole figure about his feet, canopy and all), so the SMG slung
  across his belly points ahead, his head turned back to look where he fires, and fires a three-round burst from the
  hip (bullets, at 0.5, 0.667 and 0.833 s, each held a frame before it kicks, as the Marines' are). His SMG is part of
  him, not a prop of its own (his prop is the parachute), so its shots leave from a `muzzle` the rig puts on his
  chest's joint at the barrel's end (on the gun his chest carries). In `die` (1.5 s) he's hit and goes limp in the
  harness, his head falling forward, his arms dropping off the gun and riser and his knees giving, as his canopy tips
  over to his left.
- **The animals' own clips:** the elephant, the elk, the pheasant and the blue whale keep their authors' skeletons
  and an `idle` of their own, in `models/rigged/<model>.glb`, which the manifest names (`rigged`), as it does the
  rigged figures'. The elephant's is its author's idle (10 s: it shifts its weight and swings its trunk and ears); the
  elk grazes (10.7 s: its head goes down to the grass and back up); the pheasant looks about (3 s, from the start of
  its author's take, where it stands before it walks); and the whale swims (4.1 s: its tail beats and its flippers
  turn). Each loops in place, as its author's nodes above the skeleton are left out (the pheasant's take walks it
  about, and the whale's pitches it a little), and seamlessly: where a clip doesn't quite come back to where it
  started, the gap is spread across it. Each keeps no more than 40 joints, as civ.one's map asks: the elephant's 107
  and the pheasant's 59 are folded into the joints above them, those that move their points least first, so the
  elephant's trunk keeps six of its sixteen along its length. The seal's clip moves its mesh's points (morph targets),
  which civ.one's map doesn't play, so it stands still.

  `tools/blender/clips.py` makes them, as a model's `clips` in `roster.json` says: each a clip of its source, by role,
  from one frame to another. The model's own file (its mesh, materials and texture) is bound to its source's skeleton
  where the model stands, as its stage posed it (`pose`, a clip and a frame), each of its points taking the weights
  of the source's points nearest it, posed so. So each model stands as its idle begins, and the idle starts there.
  The blue whale stands as its swim begins (its skin binds it about 3 m from where its swim puts it), its draught
  6.02 m to keep its back 0.48 m above the water. The elk, wrapped in a new surface, is wrapped from its source as its
  grazing begins (`cut.py` poses it first, as the stage's `pose` says), and stands so.
- **Not yet:** the Fighter's markings are taken off, but some ships still carry painted names and numbers.
- **`manifest.json`:** the set, as civ.one's library describes a set of models:
  - its licence, with the credit to show wherever it's used (`licence.attribution`), and its credits;
  - the scale it's drawn at, and any model's own where it isn't the set's;
  - each model's file and its SHA-256, its triangles, how far it reaches (`extent`, in metres), its animations, where
    it's from and what was done to it;
  - a rigged model's rigged file, its SHA-256, its clips by role, where its shots leave from (the prop, or a `muzzle`
    node), by clip, and when a blow lands, for a fight with no shots, such as the Fanatics' (`strikes`, by clip)
    (`rigged`), or an animal's file with its own clips;
  - which unit types each model draws (`names.unit`, by the engine's names for them), and which specials
    (`names.special`, by the engine's names for them, or as a special on a terrain of its own, `Tundra:Game`): one
    model, or a herd's models, drawn in turn (as models-realistic-cc0's three horses are); and which Wonders
    (`names.wonder`, by the engine's names for them, `Pyramids` or `StatueOfLiberty`): one model each.
- **`roster.json`:** what's built, and how:
  - each source: its page, author and licence, where its file came from and that file's SHA-256 (and, for a zip of
    its author's files, the GLB in it, `member`), and whether it's made with AI (`ai`), and with what where it isn't
    Meshy (`ai_with`: the elephant's page doesn't say);
  - each model: the unit types it draws, or the specials (`specials`) or Wonders (`wonders`), its source, any sources
    its source was made on, credited but not built from (`also`: the base mesh the Great Prophet was sculpted on), any
    parts left out, a piece its original fuses to the figure and how it's split off (`split`, which can also only drop
    something fused to it, `drop`: the Missionary's little cross; or keep only the original's pieces in a box, `keep`;
    none here yet), how it's cut (its see-through cards, such as leaves, first cut to their outline, `trim`; part by
    part, or wrapped in one new surface, which can be closed over a split piece's slits, its loose specks dropped
    (`islands`)), how it's turned (and stood up, `tilt`: the Great General's skin binds him lying on his back) and sized, how much of its foot is cut away to stand it flat (`clip`, a share of its
    height: a building on a hill), how deep a ship floats, the prop put in and how (a piece split off can be turned to
    stand as the figure is posed), where its owner's colour goes, how a figure is posed, how it's rigged and its clips
    (or the clips of its source's own that it keeps, `clips`: its skeleton's, or, with `rigid`, its parts' as nodes:
    `tools/blender/rigid_morphs.py` first makes the parts its source moves by morph targets into nodes moved the same,
    and `tools/blender/node_clips.py` keeps the clips that move them (the pumpjack)), its budget, and its scale where it
    isn't the set's;
  - a group (none here yet): its members, each as a model is, and where each is placed (`members`, `place`).

  The set's scale draws a 1.8 m person as tall as the other sets' people, 0.168 squares. The 3D map draws units
  bigger than life, so the rest have scales of their own, close to models-cimpletoon's sizes: vehicles and guns
  0.20 to 0.27 squares long, aircraft and missiles 0.16 to 0.22 across their longest side, ships 0.30 to 0.45 long.
- **`tools/`:** the build (`build.py`, with the Blender scripts it runs in `tools/blender/`) and the check CI runs
  (`check.py`).

## Building them again

`check.py` needs only Python 3.10 or later:

```bash
python3 -I tools/check.py
```

Building the models again needs [Blender](https://www.blender.org) (4.5 was used) and the original files, which
`roster.json` names by SHA-256. Put them in one folder, then:

```bash
python3 -I tools/build.py --blender /path/to/blender --originals /path/to/originals
```

The textures were baked at twice their size at first, and halved afterwards (`tools/halve.py`, once, standard library
and macOS's `sips`): the map draws a person under 200 device px tall, so the smaller textures look the same there. A
build bakes at the roster's sizes, so it needs no halving.

Name models to build only those. Blender runs with its factory settings and with scripts in files turned off, and
reads the originals only as data. Without `--originals`, `build.py` only writes each model's `asset.copyright` and
`asset.extras`, the manifest and the credits.

The owner's colour goes on next to last, and the pose last. A roster's `owner` is a rule, or a list of them, one a
part, run in turn: each part's owner's colour goes straight after it, so the parts after it move up one. A rule's
`also` adds colours in places of their own (green only on the General's head). `owner.py` won't colour a part that
has it already, and a stage's `tint` may change only some `colours`, and set a `hue` rather than turn it. `stance.py` poses a figure from where it stands, so a changed `owner` rule or `stance` takes effect only when its
model is built again from its original. `check.py` checks each rule's form, not that the file follows it.

The originals:
- **Most:** the copies in [Objaverse](https://huggingface.co/datasets/allenai/objaverse), whose links the roster
  gives.
- **The rest:** each model's GLB download on Sketchfab (1K textures; the pheasant's and the blue whale's 2K), which
  needs a Sketchfab account; for the elephant and the seal, the zip of their authors' own files.
- **The Paratroopers' soldier:** generated in my Meshy account, and too big to keep here. I've kept it.

With Blender 4.5 on the Mac they were made on, a model built again comes out the same file. Another version of
Blender, or another platform, may cut or bake it a little differently.

## Licence

- **The models** (`models/`) are adapted from their authors' models, under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and my changes are under it too, as are the manifest and
  `CREDITS.md`, which describe them. Credit the authors
  wherever they're used, as CREDITS.md does.
- **The tools, the roster and the files about the repository** (`tools/`, `roster.json`, this README and the rest)
  are mine, under the MIT licence.

See [LICENSE.md](LICENSE.md).
