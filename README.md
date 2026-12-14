# Model a V-Groove Drill Guide for 3D Printing

_AI disclosure: An AI assistant prepared this version from the Reactor 3D Team’s original tutorial and modeling screenshots._

This CAD exercise builds a 60 × 30 × 24 mm guide body with a full-length V-groove and a stepped seat for a separate metal sleeve. The sleeve reference fits flush and guides a nominal 6 mm bit. The workflow covers accurate sketch coordinates, a subtractive cut and a centered counterbore.

## Inspect the assembled guide

Open the two-part model below in the [STEP file viewer](https://web3dcad.com/en/step-file-viewer). The sleeve starts at the 8 mm shoulder and rises 16 mm to the top of the 24 mm body. Rotate the model and look into the V-groove from below to check that the bore exits into the groove.

## What to check on the finished model

If the groove stops early, check the 64 mm cutter and its X−32 position. If the wrong body disappears, recheck the target/tool order. If the sleeve protrudes, check its 16 mm height and Z8 base position. If the seat is off center, recheck the two coordinate fields in Advanced settings.

## CAD fit and printed fit

The dimensions are CAD targets. Measure the real metal sleeve and print a small seat test piece before committing to the full body. Adjust the seat diameter separately to preserve the other dimensions and tool axis. Printed fit, sleeve retention and drilling accuracy still need practical testing before use.

## Practice model and source

[Download the two-part STEP model](v-groove-drill-guide.step). The body and sleeve are separate solids. [Upstream STEP resource](https://api.web3dcad.com/tutorials/en/3d-printed-drill-guide/resources/4fdb2de6-37f4-4f5d-9a1a-2cf8130ce50b/download).

Original tutorial by the Reactor 3D Team: [Model a Drill Guide for 3D Printing](https://web3dcad.com/en/tutorials/3d-printed-drill-guide).

More CAD practice at the [Reactor 3D homepage](https://web3dcad.com/en).
