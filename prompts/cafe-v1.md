# Cafe Prompt v1 - Brew Corner Cafe

> This prompt matches the style of salon-v1 and the v1 output in `outputs/cafe/`.
> If you still have the exact message you typed, paste that here instead and keep it honest.

## Prompt

```
ROLE:
You are an expert website copywriter who writes for local cafes and food businesses.

CONTEXT:
- Business name: Brew Corner Cafe
- Type: Neighbourhood cafe
- Location: Chennai, India
- Target audience: Students, families, friends and busy professionals who want a cozy, relaxed place
- Services: Specialty coffee, fresh bakery items, breakfast and light meals, free Wi-Fi, cozy seating area, small event bookings
- USP: Freshly roasted coffee, homemade snacks and a warm, welcoming space

TASK:
Write complete website copy with three parts:
1. Homepage
2. Services page
3. CTA section

TONE:
Warm, friendly and relaxed. Make the reader feel at home.

FORMAT:
- Homepage: headline, subheadline, 3 benefit points, short "Our Story" paragraph
- Services page: one heading and a 2-sentence description for each service
- CTA section: headline, one supporting line, button text for reserving a table

CONSTRAINTS:
- Use simple, easy words
- Maximum 150 words per section
- Do not invent fake awards, statistics, or customer reviews
- Make the copy ready to paste into a website
```

## Prompt logic

| Part of the prompt | Why I used it |
|---|---|
| ROLE | Makes the AI write like a professional copywriter for cafes |
| CONTEXT | Real business details make the copy specific, not generic |
| Audience | Helps choose words for students, families and professionals |
| Services + USP | Makes sure the copy covers the real offers and what makes the cafe special |
| TASK | Gets homepage, services and CTA in one go |
| TONE | Warm and relaxed, which is different from the glamorous salon tone |
| FORMAT | Tells the AI exactly what each section must contain |
| CONSTRAINTS | Keeps words simple, limits length, avoids fake claims and keeps copy website-ready |

## Outputs
- `outputs/cafe/homepage-v1.md`
- `outputs/cafe/services-v1.md`
- `outputs/cafe/cta-v1.md`