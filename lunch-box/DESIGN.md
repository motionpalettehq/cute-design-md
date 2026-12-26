# DESIGN.md: Lunch Box

A cute, loud, hand-packed look for shops, cafes, toys, stickers and anything you can hold. Made by Motion Palette (motionsites.tech/lunchbox). Free to use in your own and client projects.

## 1. Theme and mood
A lunch laid out on a sunny picnic table. Everything is an object you could pick up. The food is asleep, so the page whispers until someone touches it. Never corporate, never minimal.

## 2. Colours and roles
| Name | Hex | Use |
|---|---|---|
| Table green | #63C9A4 | Page background, always with light and leaf shadows on it, never flat |
| Leaf | #0F5A4B | Headline outline, large text on green |
| Deep leaf | #063F34 | Any text under 20px on green |
| Rice | #FFFFFF | Headline fill, secondary buttons |
| Berry | #D8265C | The main button, one per screen |
| Berry dark | #8F0F38 | Hard lower edge of the main button |
| Yolk | #FFD21F | Name tags and small labels |

Take new colours from the product. No purple. No gradient on letters.

## 3. Typography
- One family: M PLUS Rounded 1c (700, 800 and 900). Fallback: system-ui.
- Headline: 900, 11 to 12% of the page width, line height 1.04, letter spacing -0.05em, two short lines, white with a 0.17em Leaf outline drawn behind the fill (paint-order: stroke fill). If the outline of one line covers the letters of the next, draw the outline as a separate layer below.
- Section headings: the same white letters and outline, about 40% of the headline size and never under 28px.
- Body: 700, 16px or larger, line height 1.5.

## 4. Components
- Button: full pill, 1em by 1.7em padding, hard 5px lower edge in Berry dark, or in Leaf for white buttons. Pressing moves it down 4px and shortens the edge to 1px.
- Item: a real product picture on a plate or tray. The product is almost as wide as its plate. A name tag sits on the front edge.
- Form fields: white, pill shaped, at least 48px tall, with a 3px Leaf outline and the label above.
- No photos of the products yet? Draw them simply: one rounded shape in the product's own colour, a highlight on the left, closed curved eyes, a tiny smile and two pink cheeks.
- No white cards. No icon tiles.

## 5. Layout
- Headline first, then one short line, then the buttons, then the products in a row of three along the bottom.
- Tilt the plates between 4 degrees left and 5 degrees right. Tilt the headline 2 degrees left. Keep the text upright enough to read.
- Further down the page, show one product at a time beside its name and funny fact, and switch sides each time. Links and the form come last.

## 6. Depth
Light comes from the top left. Every object has a soft green-black shadow below it: 0 10px 10px rgba(8,60,50,.4). Shadows are never grey.

## 7. Motion
- At rest: products breathe (scale 1.025 by 0.955, 3.2 seconds), each at its own time. A small "z" floats up.
- On hover or tap: only that one opens its eyes and hops once (0.62 seconds, squash, jump, squash, settle).
- Animate transform and opacity only. The button edge may change size, because it is tiny. Stop all of it for prefers-reduced-motion.

## 8. Words
- Talk like the person at the counter. Six words or fewer for the headline.
- Never use: elevate, seamless, unlock, crafted, experience.
- Good: "Shh. Lunch is sleeping." Bad: "Elevate your lunch experience."
- The good one belongs to the lunch shop. Write a new joke that only this shop could make.

## 9. Do and don't
- Do give each product a sleepy face and one funny fact.
- Do keep one main button.
- Don't use stock icons, glass panels, grey shadows or fade-up on scroll.
- Don't add a second typeface.

## 10. Phone
Headline: 13 to 15% of the screen width. Keep three products in a row down to 360px, with name tags of one or two short words. Buttons are at least 44px tall. Tap replaces hover.

## Prompt to start with
Build a one-page website for [what you sell] using this DESIGN.md. Replace the lunch with my products, and keep my links and forms working.