# PLA lens for uRAD Industrial (level sensing)

A 3D-printable PLA lens that narrows the field of view of uRAD Industrial
from **160° × 160°** to about **10° × 10°**, so the radar only sees what is
straight in front of it. It is designed for the
[High Accuracy Level Sensing](../README.md) application: tank and silo
level, liquid and bulk-solid level control, and any distance measurement
where reflections from walls or other objects next to the target must be
kept out of the beam.

The lens comes in two versions, both bolted to the board with the same
four screws:

| Open version | Closed version |
|:---:|:---:|
| <img src="images/open-isometric.png" width="300" alt="Open version of the lens mounted on uRAD Industrial"> | <img src="images/closed-isometric-front.png" width="260" alt="Closed version of the lens, front face"> |
| [`lens-urad-iwr-aop-open.stp`](lens-urad-iwr-aop-open.stp) | [`lens-urad-iwr-aop-closed.stp`](lens-urad-iwr-aop-closed.stp) |

## Why a lens

![Field of view of uRAD Industrial with and without the lens](images/field-of-view.svg)

On its own, the antenna-on-package of uRAD Industrial radiates over a very
wide angle (160° × 160°, see the [user manual](../../../docs/user-manual-en.pdf)).
That suits people tracking or area scanning, but in a tank it means that
walls, stirrers, ladders and inlet pipes return echoes as strong as the
surface you want to measure. The lens focuses the energy into a narrow beam
of about 10°:

- objects outside the beam are effectively invisible, so the strongest peak
  in the range profile is the surface you are pointing at;
- the energy is concentrated on the target, so the echo is stronger and
  the measurement more stable at longer distances.

## How it works

The lens is a plano-convex lens with a **hyperbolic profile**, 40 mm in
diameter and with a 10 mm focal length (design reference *D40 FL10*). The
curved face points towards the radar and the flat face points outwards:

- the antennas of the radar chip sit at the focal point: the chip package
  is 1 mm tall and the vertex of the lens is 11 mm from the front face of
  the board;
- a hyperbola is the profile that turns the spherical wave leaving the
  focal point into a plane wave, so the beam comes out collimated.

The lens axis is aligned with the antennas of the radar chip, **not** with
the centre of the board: it is 2.5 mm and 5.0 mm off the centre of the hole
pattern.
Because of this offset, the lens fits correctly in only one orientation (see
[Assembly](#assembly)).

## Versions

| | Open version | Closed version |
|---|---|---|
| File | [`lens-urad-iwr-aop-open.stp`](lens-urad-iwr-aop-open.stp) | [`lens-urad-iwr-aop-closed.stp`](lens-urad-iwr-aop-closed.stp) |
| Description | Lens with four integrated pillars; the board stays exposed | Lens integrated into the front face of a housing that surrounds the board |
| Overall size | 46.1 × 48.1 × 27 mm | 55.5 × 55.5 × 28.5 mm |
| PLA volume (mass at 100 % infill) | 13.0 cm³ (≈ 16 g) | 24.9 cm³ (≈ 31 g) |
| Board access | Free on all sides | Rear open (2 × 5 pin header); slot in the wall for the micro-USB connector |
| Side lobes | As designed | Can be reduced further with aluminium tape on the side walls (optional, see below) |
| Choose it when | You want the smallest, lightest assembly, or the board goes inside your own enclosure | You want the board protected on the front and sides, with a flat front face for panel or flange mounting, or the lowest side lobes |

Both versions have the same lens, focal distance and mounting holes, so
the main beam (about 10°) is the same.

### Open version

<img src="images/open-front.png" width="340" alt="Open version seen from the lens side, with the board behind it">

![Open version, dimensioned drawing](images/open-drawing.svg)

### Closed version

<img src="images/closed-isometric-rear.png" width="340" alt="Closed version seen from the rear, with the board mounted inside">

![Closed version, dimensioned drawing](images/closed-drawing.svg)

#### Optional: aluminium tape on the side walls

Not all the energy leaving the antennas goes through the lens: part of it
leaves sideways and forms **side lobes**, which can pick up echoes from
tank walls or nearby structures. To reduce them, cover the **outer side
walls** of the closed version with adhesive aluminium tape, which acts as a
metallic shield around the board:

- tape the four side walls only, keeping the tape clear of the micro-USB
  slot;
- **never** cover the front face (the lens): the beam has to go through it;
- make sure the tape does not touch the board, the connectors or the
  screws.

Dimensions in mm, measured on the STEP models. The radar board (dashed
green) and the micro-USB connector are drawn for orientation only.

## Printing

| Setting | Recommendation |
|---|---|
| Material | **PLA**, plain (no metal or carbon-fibre fillers) |
| Infill | **100 %** (solid) |
| Orientation | Flat outer face of the lens on the bed: no supports needed |
| Layer height | 0.2 mm or less; 0.1–0.15 mm gives a smoother lens surface |

The lens focuses the beam because the wave travels more slowly through
PLA than through air. The design assumes **solid** PLA: with partial infill,
the air inside the part lowers the refractive index, moves the focal point
and widens the beam. For the same reason, do not paint the lens or cover
it with anything metallic, and keep it free of dents and large printing
defects.

## Assembly

You need **4 × M2.5 × 8 mm socket-head screws** and **4 × M2.5 nuts**. Each pillar has a
Ø5.5 mm bore, 25 mm deep, that ends in a 2 mm floor with a Ø3.1 mm through
hole:

1. Hold the lens against the **front** of the board (the side with the
   radar chip and the micro-USB connector) with the right orientation:
   seen from the lens side, the micro-USB connector is at the top left, as
   in the drawings. In the closed version, the micro-USB connector lines
   up with the slot in the wall.
2. Drop a screw into each bore from the lens side, through the board, and
   fit the nut on the back (pin header side). The 8 mm length covers the
   2 mm floor, the 1.5 mm board and the nut. The screw head (Ø4.5 mm) fits
   the bore, and you need a long 2 mm hex key to reach it.
3. Tighten gently: PLA cracks if over-tightened.

Check the orientation before tightening: seen through the lens, its centre
must fall over the radar chip (the black square), on the half of the chip
closest to the micro-USB connector. If the lens is rotated, the antennas
are no longer at the focal point and the beam is deflected.

## Using it with the level sensing application

The lens does not need a different firmware or any change in the client:
use the [level sensing application](../README.md) as usual. With the lens
fitted:

- **Aim carefully.** With a 10° beam, the lens axis must be perpendicular
  to the surface: a few degrees of tilt on a flat liquid surface sends the
  echo away from the radar.
- **Exclude the lens echo.** The lens itself reflects a little energy, a few
  centimetres from the antenna. Start the range of interest beyond it (for
  example `--range 0.1 10`) so that it does not take one of the three
  peaks.
- **Calibrate the offset** (see below).

### Calibration

Two effects shift the readings with the lens fitted, so calibrate the
offset once for each assembly:

- the application measures distances from the antenna, not from the lens
  face (27 mm further out, 28.5 mm with the closed version) or from the
  reference you actually need (a tank flange, for example);
- the wave travels more slowly through the 16 mm of PLA at the centre of
  the lens, which makes every reading longer. The theoretical estimate is
  about 1 cm, but the exact value depends on the PLA and on the print.

Procedure:

1. Mount the radar with the lens in its final position, aimed
   perpendicular to a flat target (a metal plate, or the liquid surface
   itself) at a known distance *D*, measured from your reference point.
2. Measure without offset, averaging several frames, and note the
   strongest range *R*:

   ```bash
   urad-level-sensing --model IWR --control-port COM8 --data-port COM7 --range 0.1 10 -n 50
   ```

3. The offset is *D − R* (negative if the radar reads long). Use it in
   every measurement from then on:

   ```bash
   urad-level-sensing --model IWR --control-port COM8 --data-port COM7 --range 0.1 10 --offset -0.012
   ```

   (`-0.012` is only an example: use your own *D − R*.)

Recalibrate if you print a new lens, change the material or move the
reference point.

## Files

| File | Content |
|---|---|
| [`lens-urad-iwr-aop-open.stp`](lens-urad-iwr-aop-open.stp) | 3D model (STEP AP214) of the open version, one solid, units mm |
| [`lens-urad-iwr-aop-closed.stp`](lens-urad-iwr-aop-closed.stp) | 3D model (STEP AP214) of the closed version, one solid, units mm |
| [`images/`](images) | Renders, dimensioned drawings and the field-of-view diagram used in this page |

To check the fit with your own mechanics, use the board's 3D model:
[`mechanical/3d-model-urad-iwr-aop-v2x-lite.stp`](../../../mechanical/3d-model-urad-iwr-aop-v2x-lite.stp).
In the lens models, the lens axis is the Z axis and the front face of the
board is at Z = 0; in the board model, the origin is the centre of the
board, on its front face. To place a lens on the board, move the lens model
by (−2.5, −5.0, 0) mm.
