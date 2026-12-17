# 3D Bible Museum · Open Blender models

<p align="center"><b>English</b> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

[![License: CC BY-SA 4.0](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue.svg)](LICENSE)

Editable Blender models of places in the Bible and early church history, with credit and an original link for every work they cite. They are the models behind the online museum at **[3dbiblemuseum.org](https://3dbiblemuseum.org)**.

**[Visit the museum](https://3dbiblemuseum.org)** · **[Walk through the Second Temple](https://3dbiblemuseum.org/jerusalem?lang=en)** · **[Check, correct or contribute](#check-correct-or-contribute)**

![The Second Temple porch and inner court](previews/second-temple.jpg)

| The Great Theatre, mid-first century | The Great Theatre, mid-second century | The Basilica of St John, late sixth century |
| --- | --- | --- |
| ![The theatre of Ephesus in Paul's time](previews/great-theatre-1st-century.jpg) | ![The remodelled Roman theatre](previews/great-theatre-2nd-century.jpg) | ![The domed basilica on Ayasuluk Hill](previews/basilica-of-st-john.jpg) |

## Models

| Place | Building | With its surroundings | Credits |
| --- | --- | --- | --- |
| Jerusalem, c. 66 CE | [second-temple.blend](models/01-jerusalem-second-temple/second-temple.blend) | [second-temple-surroundings.blend](models/01-jerusalem-second-temple/second-temple-surroundings.blend) | [Works cited](models/01-jerusalem-second-temple/CREDITS.md) |
| Ephesus, mid-first century | [great-theatre-1st-century.blend](models/02-ephesus/great-theatre-1st-century.blend) | [great-theatre-1st-century-surroundings.blend](models/02-ephesus/great-theatre-1st-century-surroundings.blend) | [Works cited](models/02-ephesus/CREDITS.md) |
| Ephesus, mid-second century | [great-theatre-2nd-century.blend](models/02-ephesus/great-theatre-2nd-century.blend) | [great-theatre-2nd-century-surroundings.blend](models/02-ephesus/great-theatre-2nd-century-surroundings.blend) | [Works cited](models/02-ephesus/CREDITS.md) |
| Ephesus, late sixth century | [basilica-of-st-john.blend](models/02-ephesus/basilica-of-st-john.blend) | [basilica-of-st-john-surroundings.blend](models/02-ephesus/basilica-of-st-john-surroundings.blend) | [Works cited](models/02-ephesus/CREDITS.md) |

The Second Temple and [Ephesus](https://3dbiblemuseum.org/ephesus?lang=en) are both open on the site. You can also download the models here.

The site, its audio guide and its films are in nine languages: English, Hebrew, Greek, German, Spanish, Portuguese, French, and Chinese in traditional and simplified characters.

## Open a model

Press **Code › Download ZIP** at the top of this page to get every model (about 200 MB). You do not need Git. For a single file, choose it above and press **Download raw file**. Use Blender 5.2 or later. Textures are packed inside each building file. A surroundings file links to the building beside it, so keep both in the same folder.

- One unit is one metre and Z points up.
- Collections separate reconstructed fabric from conjectural additions and display pieces.
- In a building file, each object carries an `id`, its `component` and a `title` in its custom properties.
- In the Second Temple, show one porch entrance at a time: `B · 14A`, or both `14B` collections. They follow different ancient accounts. The file opens with `14A`.
- In the same file, **Scene › Custom Properties › Walk openings** opens the temple doors and draws the front curtain aside.
- The inside of the Holy of Holies follows the Mishnah: two curtains, walls covered with gold sheets, and a low stone. Where the text gives no size or pattern, the detail is our proposal.
- The hall before it holds the lampstand, the table with its bread and the altar of incense. The Bible and rabbinic texts give their order. The exact distances are our choice.
- The high priest stands beside the great altar, with a sheep for the burnt offering, and again in the hall. Six other offerings are hidden in `B · 11B`. Show one at a time and hide the sheep.
- A surroundings file has markers on the timeline for seasons and hours of sunlight.

## How far to trust them

These are research-informed reconstructions, not surveys. Much of each building is lost. Where evidence runs out, the shape is our proposal, and scholars disagree about parts that we had to settle one way. The houses, trees and planting in the surroundings are illustrative. No author or institution in the credits has reviewed or endorsed this work, and no independent specialist has reviewed the models yet.

The models were made for 3D Bible Museum with OpenAI Codex, Anthropic’s Claude, Blender and Python. In the Second Temple, the high priest, some animals and the dishes of flour began as meshes generated with Tripo Studio. The sheep and the bull adapt CC0 models by Grab3D, and ProcThreeTree grew the trees in all the surroundings. The [credits](models/01-jerusalem-second-temple/CREDITS.md) list this material with its terms.

The translations on the site and of this page were made with AI assistance. Independent specialist review and native-speaker review of the seven newest languages are still pending: Hebrew, Greek, German, Spanish, Portuguese, French and Traditional Chinese.

## Check, correct or contribute

We would like specialists to test these models. If you work in archaeology, ancient history, biblical or Jewish studies, architecture or conservation, your judgement would help us most. Museums and experienced modellers are very welcome too.

- **Validate.** Check one measurement, one wall or a whole building against the evidence. Tell us what holds as well as what does not.
- **Correct.** Tell us what is wrong and which source shows it.
- **Contribute.** Bring a publication we missed, your own research, a better reading of a plan, or an idea for a new place.

Please [open an issue](https://github.com/leveo/3dbiblemuseum-open-source/issues/new) with the model, the object `id` and a source we can check. To write privately, use the [form on the site](https://3dbiblemuseum.org/about?kind=review#contribute) or email [contributions@3dbiblemuseum.org](mailto:contributions@3dbiblemuseum.org).

In the [Research view](https://3dbiblemuseum.org/jerusalem?lang=en&audience=research) of the Second Temple, each part shows its evidence, the other readings and what is still unknown. [How we work](https://3dbiblemuseum.org/about) explains our method and what AI did.

**What happens next.** We check each note against its source. Finished editions are exported here from the museum's workshop, so a fix appears with the next edition. For the same reason, please send changes to a `.blend` as an issue and not as a pull request.

We name you in the credits if you wish. What you send stays yours. By sending it, you allow us to use it in the exhibitions, in our publications and in these models under their licences.

## Licence

Copyright (C) 2026 3dbiblemuseum.

The models, textures and previews are licensed under [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). You may share and adapt them, also commercially, if you:

- give credit and link to the licence
- say what you changed
- share an adapted model under the same licence.

A credit line you can copy:

> 3dbiblemuseum, CC BY-SA 4.0, https://github.com/leveo/3dbiblemuseum-open-source

**Pictures and videos need only the credit line.** As an extra permission from us, anything you render from the models, such as a slide, a video or a printed page, does not have to carry the same licence.

This summary is not legal advice. [`LICENSE`](LICENSE) is authoritative.

The works in the credits belong to their authors and keep their own terms. Each `.blend` holds the same credits in a text block named `LICENCE AND CREDITS`.
