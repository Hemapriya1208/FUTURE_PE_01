# FUTURE_PE_01 - AI Website Copy Generator for Local Businesses
**Task 1:** AI Website Copy Generator for Local Businesses

## About this task
In this task I used structured prompts to create complete website copy (Homepage + Services + CTA) for two local businesses in Chennai. I wrote two versions for each business, and I kept the prompts, outputs and screenshots so the whole workflow can be checked.

| Business | Type | Tone | Website |
|---|---|---|---|
| Glow & Co. Salon | Hair and beauty salon | Polished, confident, a little glamorous | https://forceful-challenge-676435.framer.app/ |
| Brew Corner Cafe | Neighbourhood cafe | Warm, friendly, relaxed | One-page website (see `screenshots/cafe-v2-*`) |

## Tools used
- Claude / ChatGPT / Gemini (prompting and copy generation)
- Framer AI (salon website)
- Claude (cafe one-page website)
- VS Code and GitHub (documentation)

## Repository structure
```
FUTURE_PE_01/
├── README.md
├── prompts/
│   ├── salon-v1.md
│   ├── salon-v2.md
│   ├── cafe-v1.md
│   └── cafe-v2.md
├── outputs/
│   ├── salon/   (homepage, services, cta - v1 and v2)
│   └── cafe/    (homepage, services, cta - v1 and v2)
└── screenshots/
    ├── salon-v1-*.png, salon-v2-*.png   (hero, benefits, services, cta)
    └── cafe-v1-*.png, cafe-v2-*.png     (hero, benefits, services, cta)
```

## Prompt logic
Every prompt follows the same structure:

| Part | Why I used it |
|---|---|
| **Role** | Makes the AI write like a professional copywriter for local businesses |
| **Context** | Real business name, location, audience, services and USP, so the copy is specific |
| **Task** | Asks for Homepage, Services page and CTA section in one go |
| **Tone** | Matches the brand (glamorous for the salon, cozy for the cafe) |
| **Format** | Says exactly what each section must contain |
| **Constraints** | Simple words, word limits, no fake awards or reviews, website-ready copy |

## Business 1: Glow & Co. Salon
- **Prompts:** `prompts/salon-v1.md`, `prompts/salon-v2.md`
- **Outputs:** `outputs/salon/` (homepage, services, cta for v1 and v2)
- **Screenshots:** `screenshots/salon-v1-*` and `screenshots/salon-v2-*`
- **Live site:** https://forceful-challenge-676435.framer.app/

## Business 2: Brew Corner Cafe
- **Prompts:** `prompts/cafe-v1.md`, `prompts/cafe-v2.md`
- **Outputs:** `outputs/cafe/` (homepage, services, cta for v1 and v2)
- **Screenshots:** `screenshots/cafe-v1-*` and `screenshots/cafe-v2-*`
- *v1 images show the text output of the first prompt. v2 images are screenshots of the final one-page website.*

## What changed from v1 to v2
- Copy became shorter and easier to read on a phone.
- The long "Our Story" paragraph in the cafe v1 was replaced by a short intro line.
- Benefits and services were shown as cards.
- The CTA got a second button (cafe: "Reserve a Table" and "Visit Us Today").

## Tone adaptation
The same prompt structure gives different results for different businesses. The salon copy is polished and glamorous, with a focus on transformation. The cafe copy is warm and relaxed, with a focus on feeling at home.

## What I learned
- Giving the AI a role, real business details, audience and tone makes the copy far more specific.
- Format and constraints (word limits, no fake claims) keep the copy simple and website-ready.
- A second version, with feedback on length and layout, improves the copy a lot.
