# Salon Prompt v1 - Glow & Co. Salon

## Prompt used

```
ROLE:
You are an expert website copywriter who writes for local beauty businesses.

CONTEXT:
- Business name: Glow & Co. Salon
- Type: Hair and beauty salon
- Location: Chennai, India
- Target audience: Women and men aged 18-45 who want a stylish, relaxing salon experience
- Services: Haircuts and styling, hair colouring, facials, bridal makeup, manicure and pedicure
- USP: Experienced stylists, premium products, and a relaxing atmosphere at affordable prices

TASK:
Write complete website copy with three parts:
1. Homepage
2. Services page
3. CTA section

TONE:
Polished, confident, and a little glamorous. Focus on transformation and feeling pampered.

FORMAT:
- Homepage: headline, subheadline, 3 benefit points, short "About us" paragraph
- Services page: one heading and a 2-sentence description for each service
- CTA section: headline, one supporting line, button text for booking an appointment

CONSTRAINTS:
- Use simple, easy words
- Maximum 150 words per section
- Do not invent fake awards, statistics, or customer reviews
- Make the copy ready to paste into a website
```

## Prompt logic

| Part of the prompt | Why I used it |
|---|---|
| ROLE | Makes the AI write like a professional copywriter for beauty businesses |
| CONTEXT (name, type, location) | Gives real business details so the copy is specific, not generic |
| CONTEXT (audience) | Helps choose the right words for women and men aged 18-45 |
| CONTEXT (services + USP) | Makes sure the copy talks about the real services and what makes the salon different |
| TASK | Gets homepage, services and CTA in one go |
| TONE | Polished and glamorous, focused on transformation and feeling pampered |
| FORMAT | Tells the AI exactly what each section must contain |
| CONSTRAINTS | Keeps words simple, limits length, avoids fake awards or reviews, and keeps the copy website-ready |

## Outputs
- `outputs/salon/homepage-v1.md`
- `outputs/salon/services-v1.md`
- `outputs/salon/cta-v1.md`