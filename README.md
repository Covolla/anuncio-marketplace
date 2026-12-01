# anuncio-marketplace

**A Claude skill that turns product photos into a complete Mercado Livre listing: the image carousel and the product description.**

[Leia em português](README.pt-BR.md)

---

## Why this exists

Most AI tooling and prompt frameworks for e-commerce are written in English and built around Amazon and Shopify. Mercado Livre, Latin America's largest marketplace, has its own platform rules, buyer behavior and visual conventions. Small Brazilian sellers, who usually can't afford an agency, have no open, Portuguese-language method for producing professional listing images with AI.

This skill is that method. It comes from real listings sold on Mercado Livre (baby products, toys, home goods) and from many rounds of trial and error with image models.

## What it does

The skill guides Claude through three stages, and it never moves to the next one without the seller's approval:

1. **Angle.** Defines why a buyer should pick this product over the competition, who buys versus who uses, a single hero feature, the source of authority (brand, product or license) and the visual direction. The output is a **slide map** (9 slides, with function, visual and copy for each), which the seller validates.
2. **Carousel prompt.** Writes **one multi-image prompt** for GPT Image 2 that generates all 9 slides in a single run, with the reference photos indexed by attachment order, a global style block and an explicit frame plan.
3. **Corrections.** Decides between a short edit, regenerating a single frame, or swapping the reference, and writes minimal color-swap prompts for color variations (Nano Banana).

It also writes the **listing description** in Mercado Livre's plain-text format, following the same angle as the carousel.

## Built-in rules worth knowing

- **The reference carries product fidelity; the prompt describes everything around it.** Re-describing the product in text makes the model distort it.
- **The text never contradicts the photo.** To change the product state, change the reference.
- **Mercado Livre cover rule:** pure white background, no text, no logo, no badges, no props.
- **No "Canva look":** no text boxes, white bands or pasted-product composites.
- **Promise only what ships:** no claims about features, accessories or packaging the product doesn't have.
- **No contact data in descriptions:** Mercado Livre penalizes emails, phone numbers, addresses and external links.
- Prompts in English, slide text in Brazilian Portuguese, quoted verbatim.

## Repository structure

```
skills/anuncio-marketplace/
├── SKILL.md                         # workflow, guardrails and description template
└── references/
    ├── metodo-multi-imagem.md       # how to write the multi-image prompt
    ├── guardrails-imagem.md         # typography, light, people, Brazilian context, anti-vices
    ├── estruturas-slides.md         # slide types and starting points by product category
    └── biblioteca-anuncios.md       # full example prompts and lessons from real listings
examples/
├── 01-fluxo-completo.md             # end-to-end walkthrough with a fictional product
└── 02-correcoes.md                  # edit vs. regenerate, color-swap prompts
```

The skill content is written in Brazilian Portuguese, because its users are Brazilian sellers.

## Installation

**Claude (web or desktop app):** zip the `skills/anuncio-marketplace` folder and upload it as a custom skill in Claude's settings.

**Claude Code:** copy the folder into your skills directory:

```bash
cp -r skills/anuncio-marketplace ~/.claude/skills/
```

Then just talk to Claude about your listing ("quero montar o anúncio deste produto") and send the product photos. The skill activates on its own.

## Requirements

- Claude with skills enabled.
- An image model that accepts multiple reference images and generates multiple images per prompt. The method was developed with **GPT Image 2** (thinking mode on). Color swaps use **Nano Banana**.

## Scope

In scope: the image carousel and the listing description.
Out of scope: market research, keywords, title, category, pricing, store banners, stories and video.

## Contributing

Issues and pull requests are welcome, especially:

- new examples for the ad library (angle, slide map, prompt and lessons learned)
- slide structures for product categories not covered yet
- adaptations for other Latin American marketplaces

## License

[MIT](LICENSE)
