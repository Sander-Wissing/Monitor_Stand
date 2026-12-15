# Monitor Stand

A freestanding monitor/TV stand in 40-series 8-slot aluminium extrusion. It straddles a sim racing cockpit and holds either a single monitor or a 43" TV on a [universal VESA plate](https://github.com/Sander-Wissing/Vesa_Plate). Because it's freestanding, wheel force feedback isn't passed into the screen.

![Stand with a 43" TV over the cockpit](images/stand_front.png)

## Cut list

| Qty | Part | Length | Notes |
|---|---|---:|---|
| 2 | 4080 feet | 600 mm | Laid flat, with M8 levelling feet on T-nuts in the bottom slot |
| 2 | 4080 uprights | 1000 mm | 80 mm deep front to back, standing on the inner half of each foot |
| 1 | 4040 crossbar | 700 mm | Front flush with the uprights; slides up and down to set the height |
| 14 | 40-series corner brackets | | 3 per crossbar end (top, bottom, rear) and 4 per foot |

## Geometry

- **Clearance:** 700 mm between the uprights and between the feet. The feet point outwards, so they stay clear of the cockpit. Overall width is 860 mm.
- **Fit around the cockpit:** the cockpit is 600 mm wide at its cross-members, which leaves 50 mm spare on each side. It's about 680 mm wide at the wheel-stand uprights, which leaves only about 10 mm spare. Check this once the cockpit is built. To widen the stand, the crossbar is the only part to change.
- **Height:** the top of the uprights is about 1055 mm off the floor. Set the crossbar so the middle of the screen is at or just below eye level.

## Joints

- **Crossbar to upright:** corner brackets on the crossbar's top and bottom faces go to the upright's front inner slot, and one on its rear face goes to the rear inner slot.
- **Upright to foot:** the upright stands on the inner half of the foot. Brackets on its front and back faces go to the foot's inner slot, and two on its outer face go to the foot's outer slot.

All the load goes through aluminium and steel bolts, in line with the cockpit's design rule.

## Profile choice

2040 is fine for the crossbar: the sag over 700 mm is negligible. It's too flexible for the uprights with a 43" TV. The estimated sway frequency is about 8 Hz with 2040 uprights against about 29 Hz with 4080, before allowing for bracket flex.

## Files

| Path | What |
|---|---|
| `openscad/monitor_stand.scad` | Assembly model. Change `clear_w`, `upright_len`, `foot_len` and `bar_z` at the top. `show_tv`, `show_cockpit` and `which_plate` control the preview |
| `images/` | Renders from the front (with a 43" TV) and the rear |

The VESA plates, with cutting files and a drilling drawing, are in [Sander-Wissing/Vesa_Plate](https://github.com/Sander-Wissing/Vesa_Plate).
