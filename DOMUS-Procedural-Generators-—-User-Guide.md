# DOMUS Procedural Generators — User Guide

Nov 26, 2026 · @Noah

## Getting started

Every DOMUS generator is a **Geometry Nodes modifier**: you add it to an object, pick options from its panel, and it builds Roman architecture out of the hand-made pieces in this pack. Nothing is baked, so you can change any setting at any time and the model updates.

### The Blender basics you need

- **Properties editor ▸ Modifiers (blue wrench tab)** — where every generator's settings live. Settings are grouped into collapsible panels (Size, Layout, Roof…).
- **Adding a generator** — select an object, then in the Modifiers tab choose **Add Modifier ▸ Geometry Nodes** and pick the group from the list (for example *Roman Stairs*). Easier still: duplicate one of the demo objects (**Shift+D**) and change its settings.
- **Object Mode and Edit Mode** — press **Tab** to switch. Several generators read a shape you draw in Edit Mode (a path or a floor plan).
- **Dropdowns** — fields such as *Wall*, *Column* or *Arch* list the pieces from the matching collection. Object fields (an eyedropper box) accept any object you pick.
- **Running a script** — a few jobs (tiling roofs, populating a town, refreshing lists) are text blocks. Open a **Text Editor** area, choose the text block from its dropdown, and press **Run Script** (▶ or Alt+P).
- **Save often** (Ctrl+S). Generators can be heavy, and a save before a big change is your undo.

### Where things are

- **The pack board** — the hand-made pieces, laid out by type (walls, doors, windows, arches, columns, mouldings, balustrades, props, roof pieces).
- **The generator panel** — to the right of the board, starting around x = 52 m: one ready-made demo object per generator. Each demo is a working example to copy.
- **Scripts** — the text blocks named after each generator ("… - Rebuild", "Make Roof Planes", "Populate").

**Dropdowns and pickers.** A dropdown chooses a building part from the kit's collections: walls, windows, doors, arches, balustrades, large doors and Column Builder parts. Moulding courses, ornaments and columns are object pickers instead: click the field (or use its eyedropper) and choose any object, in this file or appended from another. Clear a picker to leave that item out.

**Photogrammetry pieces.** Retopologized scans sit beside the hand-made pieces: **Fountain\_1\_LOD0\_Retopology** in Props (7,171 faces, against 44,411 for Fountain 1), **Architrave\_Ornate** in Moulding and Entablature, and the strips and ornaments in **Decorative Trim**. Use them in any picker like other pieces. To place the lighter fountain on street corners, set `FOUNTAIN = "Fountain_1_LOD0_Retopology.001"` at the top of Street Grid - Populate.

### Golden rules

1. **Copy a demo first.** Duplicate the demo, move it, then change settings. You keep a known-good original.
2. **Paths and plans are drawn flat** in Top view (numpad 7) at Z = 0, in metres. The kit's wall module is **2.75 m wide × 3 m tall × 0.5 m thick**.
3. **Apply scale** (Ctrl+A ▸ Scale) on any path or plan object you draw, so lengths are real metres.
4. **Roofs need one extra step.** Generators only make flat *roof planes*; run **Building Generator - Make Roof Planes** to turn them into tiled roofs (see *Roofs*).
5. **New pieces appear after a refresh.** If you add a piece to a collection, re-run that generator's script so it shows up in the dropdowns.
6. **Rebuild scripts keep your settings.** Running a generator's "Rebuild" script recreates its node group and puts every object's settings back.

## Column Builder

Stacks a base, a shaft and a capital from the **Columns** collection into one column. The result is used everywhere else a column is needed (runners, arcades, temples, houses).

**The old column building method is deprecated as of DOMUS 0.4.0.** Build every column with the Column Builder: every generator's Column and Support fields take a Column Builder object.

**Try it:** select **Column\_Builder**, open its modifier, and change the three dropdowns.

| Setting | What it does |
| --- | --- |
| Base | The foot of the column. |
| Shaft | The column body. |
| Capital | The top piece. Pieces are centred on each other automatically. |
| Total Height | Stretches the shaft so the whole column reaches this height. 0 keeps the pieces' own size. |

**Several column designs:** duplicate Column\_Builder (Shift+D), rename it (e.g. *Column\_Ionic*) and pick different pieces. Any other generator's *Column* field can then point at it.

**Adding pieces:** put the new mesh in the **Columns** collection with "base" or "cap" in its name (anything else counts as a shaft), then run the text block **Column Builder - Refresh Lists**. Your existing builders keep their choices.

## Moulding & Entablature Runner

Runs mouldings and entablature courses along a path you draw, mitring the corners, and can hang colonnades under it. There are two versions: **Roman Moulding Runner** (straight segments, demo *Moulding\_Runner\_Default*) and **Roman Curved Moulding Runner** (any curve, demo *Curved\_Runner\_Default*).

### Drawing the path

1. Duplicate the demo, press **Tab** for Edit Mode.
2. The path is the object's own edges (straight version) or its curve (curved version). Move, extrude (**E**) or delete vertices to shape it.
3. If you can't see the path in Edit Mode, turn off the modifier's **On Cage** / **Edit Mode** toggles in its header.
4. Mouldings sit on one side of the path. If they face the wrong way, tick **Reverse Side**.

### Settings

| Setting | What it does |
| --- | --- |
| Course 1 / 2 / 3 | Pickers for the stacked strips, bottom to top (architrave, frieze, cornice…). Click the field and choose any strip object, in this file or appended from another. An arrayed strip such as Egg\_and\_Dart repeats at its own spacing. Clear the field to leave a course out. |
| Course Outset | Pushes that course forward (+) or back (−) from the path. |
| Ornament | Picker: any small ornament object (Rosette, Flower, Metope…), repeated along the run. |
| Ornament Spacing / Scale | Gap between repeats; size of each. |
| Ornament End Margin / Slide | Keeps ornaments clear of the ends; shifts the whole row along the path. |
| Ornament Height / Outset | Where the ornament row sits up and forward. |
| Column | Any column object (usually a Column Builder). Columns are placed under the run. |
| Column Spacing / Offset | Distance between columns; shifts the row along the path. |
| Columns Under Ends | Pulls the end columns inward so they sit fully under the entablature. |
| Upper Column / Spacing / Offset | A second colonnade standing on top of the courses. |
| Upper Course 1 / 2 | Pickers for the courses on top of the upper colonnade. |

**Tip:** a portico is just a runner with a Column picked. A two-storey colonnade adds an Upper Column and Upper Courses.

## Arcade Generator

Builds a row of arches on supports along a path, with optional trim and courses above. **Roman Arcade** uses straight segments (demo *Arcade\_Default*); **Roman Curved Arcade** follows a curve (demo *Curved\_Arcade\_Default*). Draw the path exactly as for the runner.

| Setting | What it does |
| --- | --- |
| Arch | The arch piece, from the **Arches** collection. One arch per bay. |
| Arch Scale | Scales the arches (and so the bay width). |
| Raise Arches | Lifts the arches up off their supports. |
| Trim / Trim Height / Trim Outset | Picker: any ornament or strip object placed once per bay, and where it sits. |
| Top Course 1 / 2 (+ Outset) | Pickers: any moulding strips stacked above the arches. |
| Support | Picker: what the arches stand on, any Column Builder object or bare shaft. |
| Support Offset | Moves the supports forward or back. |
| X Offsets (straight version) | Slide each element (arch, trim, courses, supports) along the path. The curved version has *Arch Slide* and *Support Slide* instead. |
| Reverse Side | Flips which side the arcade faces. |

**Tip:** if arches sit on the ground, the chosen Support is empty — check the Column Builder still has its pieces selected.

## Building Generator

Turns a floor-plan outline into a building: walls, windows and doors laid in 2.75 m bays, upper floors, floors and stairs inside, a painted plaster finish, balconies and a roof. Demo: **Building\_Default**. A curved-wall version, **Roman Curved Wall Run** (demo *Curved\_Wall\_Run\_Default*), covers walls, windows, doors, upper floors and top courses on a curve.

### Drawing the outline

1. Duplicate Building\_Default and enter Edit Mode. The outline is the object's edges, drawn flat.
2. Make a closed loop for a whole building, or an open line for a single wall.
3. Each straight edge is split into bays as close to 2.75 m as possible, so lengths that are multiples of 2.75 m look best.
4. Bays are **numbered from the first vertex**, going round the path, starting at 1. You need these numbers for doors.
5. If walls stand outside the outline instead of inside, tick **Reverse Side**.
6. To mark the street side, select its vertices, create a vertex group called **Front** and click Assign.

### Ground floor and doors

| Setting | What it does |
| --- | --- |
| Wall / Window / Door | The pieces used for plain bays, window bays and door bays. |
| Window Every / Window Offset | A window in every Nth bay; Offset shifts which bays get them. 0 = no windows. |
| Ground Height Scale | Stretches the ground floor taller or shorter. |
| Door Bay 1–4 | Bay numbers that become doors (0 = unused). |
| Fill Doors / Fill Windows | Puts a door leaf and a window grate into the openings. |
| Centre On Path | Centres the wall on the line instead of standing it to one side. |

### Upper floors and top

| Setting | What it does |
| --- | --- |
| Upper Floors | How many storeys above the ground floor. |
| Upper Wall / Window / Window Every / Offset | The same as the ground floor, for every upper storey. |
| Upper Height Scale | Height of each upper storey (e.g. 0.8 for lower top floors). |
| Top Course 1 / 2 (+ Outset) | Pickers: any moulding strips run along the top of the wall, each with its own Outset. |

### Balustrade (balcony)

| Setting | What it does |
| --- | --- |
| Balustrade | The railing or shade piece, from **Balustrades\_Floors\_Shades** (None = no balcony). |
| Balustrade Floor | 0 = ground floor, 1 = first upper floor, and so on. |
| Balustrade Forward / Height | How far out from the wall face (default 0 m, flush with it), and how high above the floor. |
| Balustrade Front Only | Only along the **Front** vertex group. |

### Floors and stairs

| Setting | What it does |
| --- | --- |
| Floors / Floor Thickness / Floor Material | A floor slab at every storey. |
| Top Ceiling | A slab over the top storey (e.g. under a flat roof). |
| Stairs | Internal stairs between storeys, with an opening cut in each floor above. |
| Stair Layout / Turn / Corner | Shape of each flight, which way it turns, and which inside corner it sits in. |
| Stair Width / Step Height / Tread Depth | Size of the stairs (steps are counted to land exactly on each floor). |
| Stair Rotation / Offset | Turn or nudge the stairwell from its corner. |
| Stair Walls / Material / Stairs To Roof | Side walls on the flights, their material, and an extra flight up to the roof. |

### Finish

| Setting | What it does |
| --- | --- |
| Wall Finish | **Painted Plaster** gives every plastered face one seamless plaster; **As Modelled** keeps each piece's own materials. |
| Plaster Colour / Upper Plaster Colour | Tints for the ground and upper floors (white = the texture's own colour). |
| Band / Band Height / Band Colour | A painted dado band (Pompeian red by default) on the ground floor, all floors, or none. |
| Plaster Texture Size | Metres per repeat of the plaster texture. |

### Roof

| Setting | What it does |
| --- | --- |
| Roof Style | None, Flat, Gable or Compluvium (four slopes falling inward to an opening). |
| Roof Pitch / Turn Ridge | Slope (22° by default); swap which way a gable ridge runs. |
| Roof Overhang / Roof Raise | Eaves overhang; lift or lower the roof. |
| Opening Size | Compluvium: size of the central opening. |
| Strut Size | Timber depth: the roof sits this far above the walls. |
| Gable Ends / Struts Clear Pediment | Pediment over each gable end; keeps the timbers inside it. |
| Show Roof Planes | Preview the roof planes. |

The roof is only planes until you run **Make Roof Planes** — see the next section.

## Roofs

Tiled roofs are made in two steps: a generator (Building, Temple, Floor-Plan House) decides the roof's shape as flat **roof planes**, then a script turns each plane into its own object with a timber frame and Roman tiles (tegulae and imbrices).

### Making tiled roofs

1. In Object Mode, select the building(s), temple(s) or house(s). Select nothing to do every one in the scene.
2. In the Text Editor, open **Building Generator - Make Roof Planes** and press **Run Script**.
3. Each slope becomes an object called *\<building>*Roof*\<n>* in the **Roof Planes** collection, with two modifiers: **Roman Roof Struts** (timbers) above **Roman Roof Tiles** (tiles).
4. **Re-run the script after changing a roof's shape, pitch, storeys or outline.** Existing planes are updated in place, so your tile settings are kept; planes no longer needed are removed.

Slopes that lie in the same plane and touch (for example a row of shops) are merged into one plane, so the tiles run across them without seams. The roof planes are not parented to the building: if you move a building, re-run the script.

Roof planes are parented to their building, so moving or rotating a building carries its roof with it. Re-run Make Roof Planes only after you change the building's plan or settings.

Clicking a roof selects the roof plane, not the building. Make Roof Planes works out which building that roof belongs to and rebuilds only that one. With nothing selected, it rebuilds every roof in the scene.

### Tile settings (Roman Roof Tiles)

| Panel | Settings |
| --- | --- |
| Tegula | Length, top and bottom width, thickness, flange width and height, overlap between rows, lift, seam gap |
| Imbrex | Length, bottom and top radius, thickness, overlap, lift |
| Variation | Rotation and position jitter, Seed (for a hand-laid look) |
| Materials | Tegula and imbrex materials |
| Seams | Cut Edge Tiles (trims tiles at the roof edge), Edge Margin, Clip Volume (set automatically), Keep Roof Base (keep the flat plane under the tiles) |

### Timber settings (Roman Roof Struts)

| Setting | What it does |
| --- | --- |
| Strut Size | Thickness of the square timbers. |
| Rafter Spacing | Distance between rafters running down the slope. |
| Purlin Spacing | Horizontal timbers under the rafters; 0 = none. |
| Edge Beams | Timbers along every edge: eaves, ridge, hips. |
| Tie Beams / Truss Spacing | Level ties and posts (trusses); on by default for gables and temples. |
| Gable Inset | Keeps timbers this far in from the gable ends, so they hide behind a pediment. Set automatically. |
| Strut Material | The wood material. |

### Tiling any plane by hand

You can tile any flat plane you model yourself: select it and run **Roof Tile Generator**. The lowest edge is treated as the eaves. Add a **Roman Roof Struts** modifier above the tiles for timbers.

### Conical roofs

For round buildings and towers, add **Roman Conical Roof Tiles** to an object (demo *Conical\_Roof*). Set **Radius**, **Height**, **Top Opening Radius** (0 for a closed point), **Sweep Angle** (360° for a full cone, less for a part cone) and **Roof Base** (a solid cone under the tiles). The tegula and imbrex sizes work as above; rings of tiles halve in number as the cone narrows.

## Dome Generator

Builds a drum wall with a dome on top as one seamless shell, sized to the kit's module (5.5 m across, 3 m wall, 0.5 m thick). A half dome makes an apse or exedra; a full one makes a rotunda. Demo: **Dome\_Default**.

| Setting | What it does |
| --- | --- |
| Diameter / Wall Height / Wall Thickness | Size of the drum. |
| Dome Height Scale | 1 = a hemisphere; lower for a flatter dome. |
| Sweep Angle | 180° = half dome (apse), 360° = full rotunda. |
| Oculus Radius | Opening at the top (0 = closed). |
| Segments / Rings / Smooth | Smoothness around and up the dome; smooth shading. |
| Texture Size / Outside / Inside Material | Plaster outside and painted plaster inside by default. |
| Course 1 / 2 | Pickers: any moulding strip objects. |
| Moulding Placement | **Front Arch** (across the open front of a half dome), **Around Outside** or **Around Inside**. |
| Moulding Raise / Outset | Height and projection of the mouldings. |
| Column / Column Forward / Column Inset | Picker: any column object, set either side of the opening, and where it stands. |

## Stairs Generator

Builds a flight of stairs from scratch: straight, L-shaped, U-shaped (switchback) or spiral. The stairs start at the object's origin and climb along +Y; rotate the object to point them another way. Demos: **Stairs\_Straight**, **Stairs\_L\_Shaped**, **Stairs\_U\_Shaped**, **Stairs\_Spiral**.

| Setting | What it does |
| --- | --- |
| Rise | Total height climbed. 3 m reaches one DOMUS storey. |
| Step Height | Target height of each step. The count is rounded so the last step lands exactly at the Rise. |
| Tread Depth / Width | Depth of each step; width of the flight. |
| Layout | Straight, L-Shaped, U-Shaped or Spiral. L and U get a landing halfway. |
| Turn | Which way L, U and spiral stairs turn. |
| Flight Gap | U-shaped: space between the two flights. |
| Spiral Inner Radius / Spiral Turn / Central Column | Spiral only: size of the centre, how far it winds (360° = one full turn), and a solid column. |
| Underside | **Solid** (built up from the ground), **Stepped Slab** (each step a separate block) or **Sloped Slab** (a smooth sloping underside). |
| Slab Thickness | Depth of stone under the steps for the slab undersides. |
| Walls / Wall Height / Wall Thickness | Side walls that slope with the flight: none, left, right or both. |
| Step Material / Wall Material / Texture Size | Materials and their pattern size. |

The Building Generator, Temple and Floor-Plan House use this generator internally, so improvements here show up there too.

## Theatre & Amphitheatre Generator

Builds tiered seating from scratch: a half-round theatre (demo **Theatre\_Default**, opening towards −Y) or a full oval amphitheatre (demo **Amphitheatre\_Default**). Stairs cut through the seating between sections.

### Shape

| Setting | What it does |
| --- | --- |
| Shape | **Half** (theatre) or **Full** (amphitheatre). |
| Sweep Angle | Half theatres: how far round the seating goes (180° = a semicircle). |
| Inner Radius X / Y | Size of the orchestra or arena. Different values make an oval. |

### Tiers

| Setting | What it does |
| --- | --- |
| Tiers / Seat Height / Seat Depth | Number of seating rows and the size of each. |
| Base Tiers / Base Tier Height / Depth | Wide, low rows at the bottom for the best seats. |
| Walkway Width | The walkway between the base tiers and the seating above. |
| Podium Height | A wall around the arena under the first row (amphitheatres). |

### Sections and stairs

| Setting | What it does |
| --- | --- |
| Sections | Number of wedges of seating; a staircase runs between each. |
| Stair Width | Width of each staircase (two half-height steps per row). |
| Stairs In Base Tiers | Carry the stairs down through the base tiers too. |
| Exits / Exit Height | An opening through the outer wall at the top of each staircase, with a lintel. |

### Outer wall, floor and materials

| Setting | What it does |
| --- | --- |
| Outer Wall Height / Thickness | The wall around the top of the seating. |
| Floor | Paves the orchestra or arena. |
| Segment Length | Smoothness of the curves (smaller = smoother but heavier). |
| Texture Size / materials | Separate materials for seats, base tiers, wall and floor. |

## Temple Generator

Builds a complete Roman temple: podium, front stairs, colonnade, cella (the inner room), entablature, pediments and a roof. It faces −Y: the stairs run out in front of the object's origin, and the temple extends back along +Y. Demo: **Temple\_Default**. Make the roof tiled with **Make Roof Planes** (see *Roofs*).

### Plan

| Setting | What it does |
| --- | --- |
| Plan Type | **Prostyle**: columns across the front porch only. **Pseudoperipteral**: half-columns set into the cella walls all round (like the Maison Carrée). **Peripteral**: a free-standing colonnade all round. |
| Columns Across | 4, 6 or 8 columns across the front are typical. |
| Porch Depth / Cella Length | Depth of the open porch and of the cella, counted in column bays. |
| Column Spacing | Centre-to-centre distance between columns. |

### Columns, podium and stairs

| Setting | What it does |
| --- | --- |
| Column / Column Height | Any column object, scaled evenly to this height. |
| Engaged Columns | Pseudoperipteral: cuts the side and back columns flush into the walls as half-columns. |
| Podium Height / Podium Margin | Height of the podium, and how far it reaches past the columns. |
| Stair Width / Step Height / Tread Depth | The front stairs (width as a share of the podium front). |
| Cheek Wall Height / Podium Material | Walls flanking the stairs; the podium's stone. |

### Cella

| Setting | What it does |
| --- | --- |
| Wall Thickness / Wall Material | The cella walls. |
| Door | A doorway from the **Large\_Doors** collection, scaled to Door Height. None = a plain opening of Door Width. |
| Door Width / Door Height | Size of the doorway. |
| Door Columns / Door Column | Half-columns either side of the door. |
| Door Entablature | An entablature across the door and its columns. |

### Entablature and roof

| Setting | What it does |
| --- | --- |
| Course 1 / 2 / 3 | Pickers for the entablature courses: any moulding strip objects. |
| Reverse Entablature | Flip it if the mouldings face inwards. |
| Cella Entablature | Crowns the cella walls too. |
| Roof Pitch / Roof Overhang / Strut Size | Roof slope, overhang and timber depth. |
| Pediment / Struts Clear Pediment | The pediment object over each end; keeps roof timbers behind it. |
| Show Roof Planes | Preview the roof planes. |

## Round Temple Generator

Builds a round temple like those of Vesta and Hercules Victor: a **Tholos** (round cella inside a ring of columns) or a **Monopteros** (the ring of columns alone). Add the **Roman Round Temple** modifier to any mesh object; the temple is centred on its origin with the door facing −Y. Demos: **Round\_Temple\_Tholos** and **Round\_Temple\_Monopteros**. Rebuild with the text block **Round Temple Generator**. The roof is built in, so there is no need to run Make Roof Planes.

| Setting | What it does |
| --- | --- |
| Plan | **Tholos** or **Monopteros**. |
| Columns / Colonnade Radius | How many columns stand in the ring (Hercules Victor has 20), and the radius to their axes. The ring turns so the door always looks out between two columns. |
| Column / Column Height / Column Diameter | Picker for any column object, scaled to the height; Column Diameter keeps a stretched column slender (0 keeps its own proportions). |
| Base | **Front Stairs** (a round podium with a flight up to the door) or **Steps All Round** (a stepped base). |
| Podium Height / Margin / Stair Width / Step Height / Tread Depth / Material | Size of the podium, how far it reaches past the columns, and the steps. |
| Cella Radius / Wall Thickness / Wall Material | The round cella wall (Tholos only). |
| Door / Door Width / Door Height | A doorway from the Large\_Doors collection, or a plain opening; a lintel spans it. |
| Course 1–3 / Reverse Entablature | Pickers for the entablature courses, bent round the colonnade. |
| Roof | **Conical Tiles** (tegulae and imbrices on a cone), **Dome**, or **None**. |
| Roof Pitch / Roof Overhang / Dome Height Scale / Roof Material | Slope of the cone, how far the roof reaches past the columns, and the dome's shape and outside material. |

## Floor-Plan House

Draw a house as a flat plan, one face per room, colour each room with a room material, and the **Roman Domus Plan** modifier builds the whole house: walls, doors, floors, upper storeys, stairs, an atrium with its pool, a garden with a colonnade, and roofs. Demo: **Domus\_Plan\_Default**. (The older *Domus\_Default* is superseded by this one.)

### Drawing a plan, step by step

1. Add a plane (**Shift+A ▸ Mesh ▸ Plane**), or duplicate Domus\_Plan\_Default to start from a working plan.
2. Go to Top view (numpad 7), press **Tab** for Edit Mode, and shape the outline. Split it into rooms with **Knife (K)** or **Loop Cut (Ctrl+R)**. Rooms must share their corner vertices with their neighbours.
3. Keep it flat at Z = 0. Rooms can have more than four sides, but the **Atrium** and **Garden** work best as rectangles.
4. The street side is the edge with the lowest Y, unless you mark it with a **Front** vertex group.
5. Apply scale (**Ctrl+A ▸ Scale**) in Object Mode.
6. Add the **Roman Domus Plan** modifier, then tag the rooms (below).
7. When you're happy, run **Make Roof Planes** for tiled roofs.

### Tagging rooms

In Edit Mode, select a room's face, open **Material Properties**, pick the room material from the slot list and click **Assign**. Add each room material to the object's slots first (the **+** button, then browse to it). Each tag has its own colour so the plan reads at a glance.

| Material | What gets built |
| --- | --- |
| Atrium | The main hall: an inward-sloping roof round an opening, with an impluvium pool below. |
| Garden | The peristyle: an open court with a covered walk, a colonnade and a planted bed. |
| Fauces | The entrance passage, with the street door. |
| Taberna | A shop, fully open to the street. |
| Tablinum | The reception room, open to the atrium and the garden. |
| Scalae | A stair room: U-shaped stairs up to every storey. |
| Cubiculum, Triclinium, Store, Culina, Room | Closed rooms (bedroom, dining room, store, kitchen, general room). |

You can duplicate a material (e.g. *Cubiculum.001*) for a different colour; re-run **Domus Plan Generator** afterwards so it's recognised. Any other material counts as a plain closed room.

### Doors and walls

Doors are automatic: every room gets a doorway onto the atrium or garden it touches. The fauces gets the street door, shops are open to the street, and the tablinum is open to atrium and garden. Rooms that touch no court get no ground-floor door unless you add one.

To override, select the **two vertices** at the ends of an edge and assign them to a vertex group (**Object Data ▸ Vertex Groups**):

- **Door** — a doorway on that edge.
- **Wall** — a solid wall (blocks an automatic door).
- **Open** — no wall at all.

Every house plan (the demo and every populated plot) already has empty **Door**, **Wall**, **Open** and **Front** groups, so you only need to select the vertices, pick the group and click **Assign**; **Remove** takes them out again. Empty groups change nothing. On a plan you draw yourself, create the groups with the **+** button and rename them exactly as written (capital first letter).

The door goes in the wall bay nearest the middle of the edge. To place it elsewhere along a long wall, subdivide the edge first (**Edge ▸ Subdivide**) and assign only the short piece. Outer walls stand just inside the plan outline; inner walls are centred on the plan lines.

### Storeys

Each room type has its own slider in the **Storeys** panel (1–3), e.g. *Taberna Storeys*. A wall is as tall as the taller room beside it, and upper storeys get floors, windows and walls over open shop fronts. To give a single room a different height, either add a number to its material name (*Cubiculum 2*) or select the face and use **Mesh ▸ Set Attribute** with an integer face attribute named **storeys**. Those override the slider.

People reach upper floors through a **Scalae** room. Make it at least about 2.5 m × 4 m, or the stairs will poke through the walls.

### Settings

| Panel | Settings |
| --- | --- |
| Walls | Wall, Window, Window Every/Offset (ground floor), Upper Wall, Upper Window, Upper Window Every, Fill Windows, Door, Fill Doors, Top Course (picker), Reverse Walls (flips which face of the pieces looks out), Wall Thickness (0.5 m), Storey Height (3.6 m) |
| Finish | Wall Finish, Band, Band Colour, Band Height, Band On Upper Storeys, Plaster Colour, Upper Plaster Colour, Plaster Texture Size — as in the Building Generator |
| Rooms and floors | Floor Thickness, Floor Material, Floor Inset (keeps slab edges inside the walls), Foundation Depth / Material (solid masonry under the ground floor, for sloping sites), Ceilings (closes each room under its roof), Ceiling Material |
| Atrium | Compluvium Inset (width of roof round the opening), Impluvium and its material, Tetrastyle Atrium (four columns at the opening's corners) |
| Garden | Portico Depth, Column, Column Spacing, Course 1–3 (pickers), Reverse Entablature, Garden Bed, Plant (any object to scatter; empty = simple shrubs), Plant Density, Seed |
| Roof | Roof Pitch (courts), Room Roof Pitch (rooms, about 6°, falling towards their court or the street), Strut Size, Show Roof Planes |
| Balcony | Balustrade, Balustrade Forward (0 = flush with the wall), Balustrade Height, Balustrade Front Only — a balcony along the street at first-floor level |
| Scalae | Stair Width, Stair Step Height, Stair Tread Depth, Stair Clearance (gap from the walls), Stair Material |

## Street Grid & Town Builder

Draw a whole town quarter as one flat plan, tag each area with a material, and two tools do the rest: the **Roman Street Grid** modifier builds the ground (streets, pavements, plazas), and the **Street Grid - Populate** script puts a building on every plot. Demo: **Street\_Grid\_Default**.

### Drawing the town

1. Duplicate Street\_Grid\_Default, or start from a plane, and work in Top view in Edit Mode.
2. Cut the plan into areas, one face each, sharing vertices with their neighbours. Plots are treated as rectangles.
3. Tag each face with a material (Material Properties ▸ slot ▸ Assign):

| Material | What you get |
| --- | --- |
| Street | Paved road at ground level, with rows of stepping stones across it. |
| Pavement | A raised footway with stone kerbs. |
| Plaza | An open paved square. |
| Domus | An atrium house with garden, scaled to the plot. |
| Insula | An apartment block: shops along the front, an entrance passage, three storeys of rooms round a light-well (deep plots) or a row of rooms (shallow plots), balconies. |
| Tabernae | A row of two-storey shops (about 4.5 m each) with balconies. |
| Thermopolium | A street-food bar: counter, stove, jars and table in the shop, an oven and basin in the rooms behind. |
| Hortus | A walled public garden with a portico and a street door. |
| Templum | A temple sized to the plot, facing the street. |

### Populating the plots

1. Select the street grid (or nothing, for every grid in the scene).
2. Run the text block **Street Grid - Populate**.
3. Neighbouring faces with the same tag join into one plot of any shape. Each plot gets a child object set out square to its longest street side: courts and room ranges stay straight inside the largest rectangle that fits, and the outer rooms stretch to the plot's real, slanted outline. Plots under 12 m² become a single shop or room. Houses, insulae, shops, thermopolia and gardens are ordinary Floor-Plan House objects — open them in Edit Mode and change rooms, tags and sliders freely. Temples are Temple Generator objects. It all works in real metres whatever the grid's scale or rotation. On sloping ground each building sits level on the highest corner of its plot, with a masonry foundation (Foundation Depth) down to the lowest; a temple gets a taller podium instead.
4. Roofs are tiled automatically, and one **Fountain 1** is placed on a street corner.
5. Everything is parented to the plan, so moving the plan moves the town, and each roof is parented to its building.

**Re-running Populate** keeps every building whose plot and tag are unchanged, so your edits survive. New plots get buildings and removed plots lose theirs. At the top of the script you can set **REBUILD = True** (regenerate everything), **TILE\_ROOFS** (tile new roofs), **FOUNTAIN** ("" for no fountain) and **PROPS** (the collection the thermopolium fittings come from).

### Ground settings (Roman Street Grid)

| Setting | What it does |
| --- | --- |
| Kerb Height | Height of pavements and plots above the street (0.3 m). |
| Plaza Height | Height of plazas. |
| Stepping Stones / Stone Spacing / Stone Size | Rows of stepping stones across streets, their spacing along the street, and their size. |
| Street / Pavement / Kerb / Plaza / Plot Material | Surface materials. |

### Furniture from the Props collection

The thermopolium is furnished with linked copies of the **Props** objects (Thermopolia\_Counter, Oven 2, Thermopolia\_Pillar 1, Amphora 1 and 2, Table\_Small, Oven, Basin). Edit the original in the Props collection and every copy updates. Props are placed with their −Y side facing the street.

## Lararium (House Shrine) Generator

Builds a household shrine: a miniature temple front (from the Temple Generator) around a niche (an arched niche comes from the Dome Generator), on a podium or a pedestal, with an optional altar, steps and basin. It faces −Y with its back on +Y, so set it against a wall. Sizes are real metres. Demos: **Lararium\_Wall** (on a pedestal, half-columns, arched niche) and **Lararium\_Garden** (on the ground, free columns, square niche, steps and basin).

| Setting | What it does |
| --- | --- |
| Width / Column Height / Depth | Distance between the columns, their height, and front-to-back depth. |
| Podium Height | The small podium the columns stand on. |
| Pedestal Height | A solid pedestal raising the shrine off the floor (0 = on the ground). |
| Column Style | **Columns** (a little porch), **Half Columns** (set into the front) or **None** (plain piers). |
| Column | Any column object or Column Builder. |
| Niche Shape | **Arched** (half dome), **Square** (box recess) or **Flat** (back panel). |
| Niche Width / Height / Depth | Size of the niche as shares of the space available. |
| Altar | A small altar block in the niche. |
| Steps | Steps up the front (only when Pedestal Height is 0). |
| Basin / Basin Depth / Basin Height | A basin in front, as on garden and fountain shrines. |
| Course 1–3 (pickers) / Reverse Entablature | The entablature, as on the Temple. |
| Roof Pitch / Overhang / Thickness, Pediment | The little gable roof and its pediment. |
| Materials | Podium, walls, niche inside, roof, altar and basin. |

## Arch Generator

Builds a Roman honorific or triumphal arch: one or three openings, columns, an entablature, an attic with an inscription panel, and half-domed statue niches. Add the **Roman Arch** modifier to any mesh object; the arch stands centred on its origin, the passage running along Y and the front facing −Y. Demos: **Arch\_Single** (like the Arch of Titus) and **Arch\_Triple** (like Septimius Severus). Rebuild with the text block **Arch Generator**.

### Openings

| Setting | What it does |
| --- | --- |
| Openings | **Single** arch, or **Triple**: a tall central arch between two lower side arches. |
| Span / Arch Height | Width of the central opening; ground to the top of its arch. |
| Side Span / Side Arch Height | Triple only: the same for each side opening. |
| Pier Width | Width of every solid pier beside and between the openings. |
| Depth | Front to back: the length of the passage. |

### Columns

| Setting | What it does |
| --- | --- |
| Columns | **Engaged** half-columns set into the piers, **Free-standing** columns standing proud (the entablature is carried out over them), or **None**. |
| Columns Per Pier | **Pair** frames a niche on each pier; **Single** puts one column mid-pier (no pier niches then). |
| Column | Picker: any column object, e.g. a Column Builder. It is scaled to stand from the pedestals up to the entablature. |
| Column Diameter | Shaft width after scaling, so a stocky column does not swell when stretched (0 keeps its own proportions). |
| Pedestals / Pedestal Height | A block under each column. |
| Both Faces | Columns, arch mouldings, niches and the inscription panel on the back face too. |

### Arch details, entablature and attic

| Setting | What it does |
| --- | --- |
| Archivolt / Keystone | A moulded band round each arch, and a projecting keystone at its top. |
| Course 1–3 / Reverse Entablature | Pickers for the entablature courses, run right round the arch. |
| Order Height | Ground to the underside of the entablature (the top of the columns). |
| Attic Height | The attic storey above the entablature, with a cornice (0 for none). |
| Inscription Panel | A raised panel on the attic for the dedication. |

### Niches and statues

| Setting | What it does |
| --- | --- |
| Pier Niches / End Niches / Niches Over Side Arches | Half-domed niches in the piers, in the two end faces, and (Triple) above each side arch. |
| Niche Width / Height / Sill | Size of each niche and its height off the ground. The width narrows by itself to fit between paired columns. |
| Statue / Statue Size | Picker: any statue object, placed in every niche and scaled to fit (empty = none). |
| Body, Passage, Niche, Inscription Material | Materials for the masonry, the inside of the openings, the niches and the panel. |

**Tip:** the openings and niches are cut with a Boolean, so a scene full of arches slows the viewport. Keep one arch per object and switch off niches you will not see.

## Your own pieces, troubleshooting and reference

### Adding your own pieces

The generators read the pack's collections, so new pieces can be swapped in without touching any nodes.

- **Walls, windows and doors** — name the object starting with *Wall*, *Window* or *Door*, model it 2.75 m wide × 3 m tall × 0.5 m thick, with its front facing −Y. Then re-run **Building Generator - Rebuild**.
- **Columns** — any column object can go straight into a generator's Column or Support picker. To use a new base, shaft or capital inside the Column Builder, put it in **Columns**, with *base* or *cap* in the name for bases and capitals, and run **Column Builder - Refresh Lists**.
- **Mouldings and ornaments** — no list to update: every course and ornament field is a picker, so any object works, including one appended from another file. For a repeating strip, make its Array modifier the last in the stack with Realize Instances off; the runner then repeats one copy at the array's own spacing. Model strips along X, front facing −Y.
- **Arches** — put them in **Arches**; run **Arcade Generator - Rebuild**.
- **Balustrades** — put them in **Balustrades\_Floors\_Shades**; run **Building Generator - Rebuild**.
- **Large doors** for temples — put them in **Large\_Doors**; run **Temple Generator**.
- Always **apply scale** and avoid negative scales on new pieces. Rotation set on the object is respected.

### Troubleshooting

| Problem | Fix |
| --- | --- |
| A dropdown is blank or missing a new piece | Re-run that generator's script; settings are kept. |
| Walls stand outside the outline | Tick **Reverse Side** (Building Generator) or **Reverse Walls** (house). |
| Mouldings or an entablature face inwards | Tick **Reverse Side** / **Reverse Entablature**. |
| The roof is flat, grey or missing tiles | Run **Make Roof Planes** with the building selected. |
| The roof is out of date after a change | Run **Make Roof Planes** again. |
| Tiles stick up out of a roof | Re-run Make Roof Planes (it now merges touching slopes). |
| A door doesn't appear | Check the bay number (Building Generator), or add a **Door** vertex group on that edge (house). |
| Stairs poke through a wall | Make the room bigger, or reduce Stair Width. |
| Nearby geometry vanishes when zoomed in | Lower the viewport's **Clip Start** (N panel ▸ View). |
| Blender is slow | Hide roof planes you aren't working on; lower Segments, Rings or Segment Length; turn off Stepping Stones or Garden Bed while editing. |
| Something went wrong after a script | Ctrl+Z, or reopen your last save. Save before running scripts. |

### Reference: scripts

| Text block | What it does |
| --- | --- |
| Column Builder - Refresh Lists | Rebuilds the column dropdowns from the Columns collection. |
| Moulding Runner - Rebuild | Rebuilds the moulding runners' shared parts (course and ornament fields are pickers). |
| Arcade Generator - Rebuild | Rebuilds the arcade. |
| Curved Generators - Rebuild | Rebuilds the curved runner, arcade and wall run. |
| Building Generator - Rebuild | Rebuilds the Building Generator and its piece lists. |
| Building Generator - Make Roof Planes | Turns roof planes into tiled roof objects (buildings, temples, houses). |
| Roof Tile Generator | Tiles any selected flat plane. |
| Roof Strut Generator | Rebuilds the roof timber modifier. |
| Conical Roof Tile Generator | Rebuilds the conical roof. |
| Dome Generator | Rebuilds the dome. |
| Stairs Generator | Rebuilds the stairs. |
| Theatre Generator | Rebuilds the theatre. |
| Temple Generator | Rebuilds the temple and its door list. |
| Arch Generator | Rebuilds the honorific arch. |
| Round Temple Generator | Rebuilds the round temple. |
| Domus Plan Generator | Rebuilds the floor-plan house and the room materials. |
| Street Grid Generator | Rebuilds the street grid and the area materials. |
| Street Grid - Populate | Puts buildings on the plots of a street grid. |

Every "Rebuild" script keeps the settings on objects already using that generator, and makes a demo only if none exists.
