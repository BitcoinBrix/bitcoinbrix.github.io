# Bitcoin Brix

Brick-built Bitcoin models. The instructions, parts lists and design files are free for personal, non-commercial use.

Designed by Alistair (Bitcoin Brix). The website is [bitcoinbrix.com](https://www.bitcoinbrix.com), served from this repository.

## Genesis Coin

A brick-built Bitcoin coin for display, around 2,500 pieces. Everything is in [`genesis-coin/`](genesis-coin/).

<img src="genesis-coin/images/genesis-coin-alpha1-built.jpg" alt="The built Genesis Coin: an orange brick-built coin with a white Bitcoin symbol, on a black stand" width="420">

*The first build, alpha 1.*

| Version | Pieces | Status | 3D design page |
|---|---|---|---|
| [alpha 1](genesis-coin/alpha1/) | 2,667 | Built | [Open](https://bitcoinbrix.github.io/genesis-coin/alpha1/bitcoin-genesis-coin-alpha1-design.html) |
| [alpha 1 roof kit](genesis-coin/alpha1-roof-kit/) | 159 | Built, on the alpha 1 model | |
| [alpha 2](genesis-coin/alpha2/) | 2,539 | Roof section built; the rest is designed and checked on screen, not yet built | [Open](https://bitcoinbrix.github.io/genesis-coin/alpha2/bitcoin-genesis-coin-alpha2-design.html) |

Each folder has the design page (3D viewer and parts list) and a BrickLink wanted list. The building instructions and the Studio / LDraw model files are still to be added. These are alpha designs, so expect changes.

### Notes from the first build

- The roof section was too fragile in alpha 1: pieces at the top of the rim were held by a single point of contact. I rebuilt it to the alpha 2 roof, which is what the [roof kit](genesis-coin/alpha1-roof-kit/) does.
- I added a brace to steady the tower of blocks: one Orange 1×6 plate from a tower block to the wall. It works, but it could be improved.

The full list of problems found on the first build is in [alpha 1](genesis-coin/alpha1/); what alpha 2 changes in response is in [alpha 2](genesis-coin/alpha2/).

## The website

This repository is also the website. `index.html` is the landing page, and it is plain static HTML with no build step, so it can be served as it is:

- Vercel serves it at [bitcoinbrix.com](https://www.bitcoinbrix.com) and redeploys on every push to `main`. `vercel.json` tells it there is no framework and nothing to build.
- GitHub Pages also serves it at [bitcoinbrix.github.io](https://bitcoinbrix.github.io).

## Licence

Copyright © 2026 Alistair (Bitcoin Brix).

Everything in this repository is licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](LICENSE).

You may:

- build the models for yourself
- copy and share the files
- modify the designs and share your versions

Provided that you:

- credit Bitcoin Brix and link back to this repository
- do not use the designs, or anything adapted from them, commercially. That includes selling the instructions, or kits and built models made from them
- release anything you adapt under the same licence

This summary does not replace the [licence](LICENSE). For commercial use, ask first by opening an issue.

## Trademarks

LEGO® is a trademark of the LEGO Group, which does not sponsor, authorise or endorse this project.

The Bitcoin logo is in the public domain.
