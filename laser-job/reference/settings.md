# laser-job reference

## Settings that have been burned

One machine: a 44 W diode head with fixed focus 1/4 in below its shroud. Treat these as
starting points on anything else.

| material | step | power | speed | notes |
|---|---|---|---|---|
| wood just over 1/4 in | cut | 100 % | 508 mm/min (20 in/min) | one pass, focus 4 mm deep; about a dozen spots stayed attached |
| wood | engrave | 75 % | 4,000 mm/min, 0.1 mm lines | reported 1/8 in deep or more on end-grain pecan |
| 9 oz veg-tan leather | engrave, wet | 30 % | 9,000 mm/min, 0.1 mm lines | chars when dry |
| 9 oz veg-tan leather | cut | 100 % | 1,500 mm/min | 2 passes |

Guesses, never burned: 3/8 in wood at 20 in/min in 3-4 passes; a 40 % clean-up pass.
The maker advises never cutting slower than 10 in/min because of fire.

For a shallower engraving use less power; on pecan, 15-75 % differed mainly in depth,
not shade. The controller's power override scales the cuts too, so change it in the file.

## Art rules

- SVG with group `engrave` (black fills) and group `cut` (red paths or circles only).
- Text converted to paths. The biggest red shape is the outline.
- Engraved strokes at least 0.25 mm wide at the finished size, and gaps the same.
  Replace fine texture with a simple open pattern.
- At least 4 mm of material between cuts in wood 1/4 in or thicker.
- Cut-outs under about 5 mm: prefer engraving them. They come loose early, get extra
  heat at every corner, and are too small for a coping saw to rescue.

## Checks before handing over

- The builder prints `PASS`: dialect, full speed while engraving, closed loops, laser
  off at every stop, Z moves only with the laser off, cuts on the red lines.
- The picture matches the art, including every transform on groups and shapes.
- The finished size and head travel fit the stock and miss the clamps.
- The program in the user's folder is the one that was checked (compare checksums).

## Run sheet

1. X0 Y0 at the center of the whole shape, including any loop. Say so plainly, and give
   the reach in each direction in inches.
2. Z0 with the laser focused on the surface. Height moves are absolute, so a leftover Z0
   can drive the head into the work.
3. Scrap underneath, not cloth: the beam comes out the bottom. Paper tape on the back
   protects it and helps hold loose pieces. Never vinyl or PVC tape (chlorine fumes).
4. Power override 100 %, air assist on, extinguisher near, someone there throughout.
5. First stop, before any burning: position is right and Z reads zero.
6. Stop before the first cut: head lowered; shroud and clamps are clear.
7. Every later stop: is it through, is anything loose or tipped? End the job when it is
   through. A few attached spots are quicker to finish by hand than with another pass.
8. After an early end the head is still low: raise Z before moving X or Y.
9. Don't jog at a stop; the controller's behavior on resume isn't documented.

## Mistakes already made

| mistake | guard |
|---|---|
| Group transform in the SVG ignored, cuts 1.1 mm off, other checks passed | compare finished cuts with a separate rendering of the art |
| Engraving depth not considered until late | ask about depth before choosing power |
| Run-up too short, row ends burned dark | use the repo's raster generator, which computes it |
| Dialect written from memory, file loaded empty | reuse the repo's writer; no `%`, numbered lines, CRLF |
| Older copy of the code used | fetch and check every branch |
