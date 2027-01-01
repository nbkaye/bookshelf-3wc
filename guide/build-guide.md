# Build guide

Steps are in the order I would do them. Where I did not record a detail, I say so.

## 1. Cut the cabinets

- One 4 x 8 ft sheet of 18.25 mm Baltic birch makes both cabinets. A local shop cut it on a CNC router.
- Use the [cut file](../drawings/bookshelf-3wc-cut-file-inches.dxf) and its [notes](../drawings/cut-file-notes.md).
- Measure the sheet before you finalize the file. Baltic birch sold as 3/4 in is thinner than 19 mm. The rabbets, miters and outside panel sizes all depend on the real thickness.
- The top, bottom and sides are mitered at 45 degrees. The front and rear panels sit in rabbets. The two cabinets are mirror images.
- Tell the shop the pilot hole depths in writing. A flat drawing does not carry them.

| Driver | Pilot, as drawn | Depth from rebate floor | Screw |
|---|---|---|---|
| Tweeter | 2.5 mm | 11 mm | M3.5 x 16 |
| Midrange | 2.5 mm | 7 mm | M4 x 12 |
| Woofer | 2.5 mm | 11 mm | M4 x 16 |

The midrange screw is shorter because the opening is chamfered at the back. A 16 mm screw breaks through the chamfer.

**The tweeter does not mirror.** Its terminals sit at the same angle to its screw holes in both cabinets, so the terminal notches must not be mirrored from left to right. I rotated them 20 degrees clockwise on both baffles to put the screw holes at 45 degrees.

## 2. Line the panels

![Bitumen and felt fitted to the panels](../photos/felt-and-bitumen-fitted.jpg)

1. Pencil the outline of the partition, port wood and midrange box on each inside face. Check the outlines against the real parts.
2. Cut the bitumen and felt to the sizes in [felt-and-bitumen.md](felt-and-bitumen.md). Label each piece with its letter, on tape.
3. Glue the bitumen to bare wood. Its own adhesive is not enough. I used Henry 356 flooring adhesive.
4. Spread adhesive on the bitumen. Wait 10 to 20 minutes until it is tacky, then press the felt on.
5. Leave the panels for 24 hours before handling. Allow 48 hours in a cold or damp shop.

Keep both layers clear of every joint.

## 3. Glue up the cabinets

The method follows the [Ebel Holztechnik photos](https://www.ebelholztechnik.de/galerien/index.php/category/460-scan_speak_bookshelf_3wc):

1. Lay the four shell panels in a row against a straightedge, outside face up. The row is about 57 in long.
2. Tape across each miter. Clear packing tape stretches and pulls the joint closed. Painter's tape does not.
3. Flip the row and glue the joints with Titebond III. Open time is 8 to 10 minutes.
4. Set the internal parts and the front and rear panels, then fold the shell around them.
5. Tape the last corner and clamp. Check for square.
6. Clamp for about 30 minutes. Full strength takes 24 hours.

This is the method I planned from. I did not record the glue-up itself, so dry fit everything and settle your own clamping order first.

## 4. Build the crossovers

Build and test both boards on the bench before they go into a cabinet. Use the [step-by-step crossover guide](https://nbkaye.github.io/bookshelf-3wc/crossover/) or the [written version](../crossover/crossover-guide.md), with the values from your kit. What helped:

- Lay out every real part dry before gluing any of them.
- Solder in a fixed order and number the joints.
- Measure each capacitor before soldering. Once it is in the circuit, the other parts skew the reading.
- Test each finished board with a meter before connecting a driver. Both of mine passed.

## 5. Fit the drivers dry

Try each driver in its rebate before veneering, because the trim bit follows the rebate wall. The clearance on my drawing was only 0.25 mm per side.

My woofer rebates needed about 1 mm more diameter. I planned to open them with a sanding drum in a Dremel, held level by a base and run to a pencil line. I did not record the final method.

## 6. Veneer

Material: black ash with a peel-and-stick (PSA) backing. See the [cutting layout](../drawings/veneer-layout.pdf).

![Veneer layout](../drawings/veneer-layout.png)

The top, side 1, bottom and side 2 of each cabinet come from one strip, so the grain wraps around the box. The seam falls between side 2 and the top. Front and back have vertical grain when the cabinet stands on end.

1. Keep the veneer flat in the shop for 72 hours.
2. Sand the birch and remove the dust. Brush on dewaxed shellac (Zinsser SealCoat), scuff with 220, and wait 24 hours.
3. Apply the pieces in this order: **back, bottom, sides, top, front.** The front goes last so no seam shows from the listening position.
4. Peel back about 2 in of liner, align, and tack that edge. Pull the liner away a few inches at a time.
5. Press hard with a stiff scraper, along the grain. A roller does not press hard enough.
6. Trim each piece flush before the next one covers its edge.

**Trimming inside the driver rebates.** I bought an Amana MR0102 miniature flush trim bit. It did not work as sold. The nut below the bearing hit the rebate floor and held the cutter above the veneer. The plan was to shorten the stud and nut with a Dremel, leaving the bearing in place. The terminal cup rebates are only 2 mm deep, which is too shallow for this bit, so use a knife there.

I did not record how the shortened bit performed, so test it on scrap first.

## 7. Drill and finish

1. Drill the rear screw holes, any missing driver pilots, and the hole for the midrange wire.
2. Sand the veneer lightly with fine paper. Sanding through exposes the backing.
3. Stain the exposed edges before sealing.
4. Seal the veneer, at least 48 hours after applying it.

I did not record the stain, the sealer over the veneer or the number of coats. Test your finish on a veneer offcut.

## 8. Final assembly

1. Mount the crossover boards.
2. Run the midrange wire and seal around it with silicone. The midrange chamber must be airtight.
3. Add the remaining batting: white for general fill, black at the port mouth.
4. Check polarity against the kit schematic, then solder the driver wires. The wide tab on the woofer is positive.
5. Measure at the rear terminals before connecting an amplifier.
6. Screw in the drivers.

![Finished speaker, front view](../photos/finished-speaker-front.jpg)

![Finished speaker, showing the front and side veneer](../photos/finished-speaker-angle.jpg)

I did not record the amount of batting or the position of the board inside the cabinet.

## What I would tell the next builder

- Check the screw length for every driver. The screws in my kit were too long for all three.
- Measure the plywood first. Everything else follows from it.
- Test router bits in a scrap rebate before touching the cabinet.
- Take a photo at every step.
