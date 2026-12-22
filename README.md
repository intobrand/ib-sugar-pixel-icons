# Sugar Pixel Icons (`ib-sugar-pixel-icons`)

[Preview Sugar Pixel Icons](https://intobrand.design/icons/sugar-pixel) · 100 designs · v1.2.0

Install this skill:

```sh
npx skills add intobrand/ib-sugar-pixel-icons
```

Commercial end use is allowed under the [intobrand Free Commercial License](LICENSE.txt). Do not resell or redistribute the files as a standalone asset pack.

A collectible 100-icon pixel-art SVG library crafted on a crisp `28x28` integer pixel grid with 3-step sugar glaze shading, warm berry-cocoa outlines (`#4A233A`), single-cohesive-whole silhouettes, and balanced posture variation across front-facing symmetric, 45° diagonal, and organic 3/4 poses.

## Included Categories (100 Icons Total)

- **Food & Sweet Bakery (20)**: `honey-pancake`, `matcha-teapot`, `butter-croissant`, `cream-macaron`, `fruit-popsicle`, `berry-jam-jar`, `waffle-sandwich`, `peach-toast`, `bento-box`, `whisk-bowl`, `cheese-burger`, `ramen-bowl`, `sushi-roll`, `berry-cupcake`, `honey-jar`, `pizza-slice`, `melon-wedge`, `fried-shrimp`, `cozy-soup-pot`, `cookie-jar`
- **Cute Animals (20)**: `sleepy-shiba`, `bubble-ducky`, `happy-frog`, `baby-penguin`, `strawberry-snail`, `floppy-bunny`, `honey-bee`, `plump-corgi`, `mint-whale`, `peach-fox`, `taro-octopus`, `sleepy-koala`, `ladybug-charm`, `baby-chick`, `pastel-turtle`, `happy-hamster`, `sky-butterfly`, `pastel-piggy`, `peach-goldfish`, `panda-head`
- **Plants & Pocket Nature (20)**: `ribbon-bouquet`, `potted-succulent`, `cozy-mushroom`, `lucky-clover`, `acorn-charm`, `potted-cactus`, `sunflower-pot`, `maple-leaf`, `lavender-sprig`, `bonsai-tree`, `watering-can`, `pinecone-mini`, `bamboo-shoot`, `peach-fruit`, `monstera-leaf`, `terrarium-jar`, `sprout-pot`, `sakura-blossom`, `lotus-bud`, `pine-tree`
- **Toys & Playful Collectibles (20)**: `pixel-handheld`, `mini-skateboard`, `magic-potion`, `toy-car`, `toy-rocket`, `plush-dino`, `wooden-blocks`, `claw-capsule`, `toy-train`, `rubber-ball`, `pastel-yoyo`, `toy-drum`, `paper-windmill`, `plush-teddy`, `snow-globe`, `gift-box`, `game-controller`, `toy-robot`, `toy-airplane`, `mini-ukulele`
- **Cozy Desk, Travel & Keepsakes (20)**: `instant-camera`, `retro-radio`, `plush-backpack`, `cozy-lantern`, `sparkle-paintbrush`, `vintage-key`, `cassette-tape`, `fountain-pen`, `desk-lamp`, `sticker-notebook`, `vinyl-turntable`, `craft-scissors`, `pocket-compass`, `vintage-suitcase`, `roller-skate`, `paper-plane`, `candy-sailboat`, `camp-thermos`, `crystal-hourglass`, `wax-seal-scroll`

## Package Structure

- `SKILL.md` — Authoring & adjudication guide for extending the icon system
- `spec.json` — Machine-readable design tokens, palette, and grid contract
- `assets/manifest.json` — Full 100-icon categorized index
- `assets/icons/` — All 100 production-ready `28x28` crisp-edge SVG icons
- `assets/keyline-grid-28.svg` — Optical keyline guide
- `examples/` — 8 verified anchor SVGs
- `scripts/icon_audit.py` — Zero-dependency strict SVG validator

## Validation

```bash
python3 scripts/icon_audit.py assets/icons --mode expressive --safe-inset 1 --strict
```
