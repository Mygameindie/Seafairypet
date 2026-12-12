# Drawing clothes

## The canvas

- **851 × 1134 px, transparent background**: the same size as every body part in `images/parts/` (`head/`, `arms/`, `legs/`, `torso/`).
- Open `clothing_template.png` (the pet standing, exactly as it appears in the app) as the
  bottom layer, draw the garment on a new layer above it, then **hide the template and export
  only the garment layer** as a PNG.
- Draw the garment where it sits on the standing pet (arms out, legs apart). Don't move it,
  crop it or resize the canvas.
- The whole garment goes in **one file**. The app cuts it up along the body parts by itself.

## How it gets cut up (`clothing_guide.png`)

Every pixel of a garment moves with the body part under it:

| Area on the canvas | Moves with | Use it for |
|---|---|---|
| Above y = 578 (yellow) | head | hats, glasses, ears, hair clips |
| x < 346 or x > 505, y 606–846 (blue) | that arm | sleeves, gloves, bracelets (or draw each sleeve as its own picture: `<name>_arm_L.png` / `_arm_R.png`) |
| The rest of the middle, down to y = 892 (orange) | body | shirt, waist, belt, collar |
| Below y = 892, split down the middle at x = 425 (green) | left / right leg | pants, socks, shoes |

Clothes are always drawn over every body part.

Tips:
- **Sleeves:** draw each sleeve as its own picture, `<name>_arm_L.png` and
  `<name>_arm_R.png` (L = left side of the picture). Each turns with its arm in one piece.
  Example: `top2_arm_L.png`, `top2_arm_R.png`.
- **Pants:** draw both legs; each leg moves on its own. The waistband (above y = 892) stays
  on the body.
- **Skirts** would be split between the legs and tear, so mark them `hangs: true`
  in `outfit_config.js`. Then everything below the hips hangs from the body in one piece and
  the legs swing underneath. `blows: true` also makes it billow up while the pet falls.
- **Coat tails and capes:** put them in `<name>_under.png`. That layer is carried whole by
  the body (never split between the legs) and drawn under all the other clothes, so the legs
  swing in front of it. Example: `bodysuit1.png` is the suit, `bodysuit1_under.png` its tails.
- **`<name>_over.png`:** also carried whole by the body, drawn over its other clothes.
- Give garments an outline (black, like the body art). Colour tinting in the Dress Up panel
  works best on light/white garments.

## File names

Save into `images/` (not `images/parts/`). These names are already listed in `outfit_config.js`,
so each one shows up in Dress Up as soon as the file exists:

| Category (Dress Up tab) | Files now |
|---|---|
| Bottom Underwear / Boxers | `boxers1.png`, `boxers2.png` (swim trunks) |
| Top | `top2.png` + `top2_arm_L.png`, `top2_arm_R.png` |
| Pants / Skirt | `pants2.png` |
| Bodysuit | `bodysuit1.png` + `bodysuit1_under.png` (tails) + `bodysuit1_arm_L.png`, `bodysuit1_arm_R.png` |
| Shoes | `shoes2.png` |

Other names already listed in `outfit_config.js` (they show up as soon as the file
exists): `pants1`, `skirt1`, `top1`, `onepieceunderwear1`, `socks1`, `shoes1`, `glove1`,
`bunnysuitbow1`, `glasses1`, `ears1`. The Top Underwear, Dress and Hat lists are empty.

More of one kind: add the number (`top2.png`), then add `"top2"` to that list in
`outfit_config.js`. A new skirt that hangs: `{ id: "skirt2", hangs: true }`.

Layering (front to back): hat, ears, glasses, bunnysuit bow, glove, dress, bodysuit, top,
pants/skirt, shoes, socks, one-piece underwear, top underwear, bottom underwear.
