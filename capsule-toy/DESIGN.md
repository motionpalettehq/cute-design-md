# DESIGN.md: Capsule Toy

A glossy, night-time, slightly cheeky look for toys, snacks, stickers, small shops, drops and anything sold as a surprise. Made by Motion Palette (motionsites.tech/capsule-toy). Free to use in your own and client projects.

## 1. Theme and mood
A red toy machine outside an old sweet shop, just after rain. The street is dark, the machine shines, and something is rattling inside. The page dares you to touch it. Never calm, never corporate.

## 2. Colours and roles
| Name | Hex | Use |
|---|---|---|
| Night | #0A1536 | Page background, always with light on it, never flat |
| Wet blue | #1D357F | Second background tone, light from the right |
| Enamel red | #D4112B | Top bar, main button |
| Deep red | #7A0518 | Hard lower edges, the bottom of the headline's edge |
| Lamp | #FFCF3F | Headline, second button |
| Lantern | #FF8A3C | Warm glow in the background, small headings |
| Paper | #FFFFFF | Sticker edges, labels, slips of paper |
| Slip ink | #40101A | Text on paper and on the second button |

Text on night is white or #DFE7FF. Capsule halves can be any bright toy colour: #FF5A6E, #FFB52E, #38B6E8, #43C078, #FF86B8. No white page background. No purple. No gradient on letters.

## 3. Typography
- One family: Zen Maru Gothic (700 and 900). Fallback: system-ui.
- Headline: 900, 6 to 7% of the page width beside a tall product, or 10% on its own. Line height 1, letter spacing -0.05em, one or two short lines, Lamp yellow.
- The headline is a shop sign. Stack solid text shadows straight down: 0.03em #FF4A3D, 0.055em #D4112B, 0.085em #A80A20, 0.11em #7A0518, then one soft dark shadow and a faint orange glow.
- Section headings: the same yellow with the same edge, about half the headline size and never under 28px.
- Body: 700, 16px or larger, line height 1.5.

## 4. Components
- Main button: red pill, 1em by 1.7em padding, a white shine along the top inside edge, a hard 5px Deep red edge below. Pressing moves it down 4px and shortens the edge to 1px. One per screen. The send button of a form is also this one.
- Second button: the same shape in Lamp yellow, edge #B97A00.
- Item: a glossy sticker of the real product with a thick white cut-out edge, inside a round capsule. The top half is clear with two white highlights. The bottom half is coloured and see-through. Keep the product's face above the seam. A small white paper label sits low on the front, below the face.
- No product pictures yet? Draw each one simply: the product's own shape and colours, a dark outline, one shine, a small face, and a white outline 6% of its width around everything.
- Slip of paper: for longer text and forms. White, 10px corners, a thick red stripe down the left side. Form fields inside it are at least 48px tall with a 2px Slip ink outline and the label above.
- No cards for products. No line icons.

## 5. Layout
- One tall object rules the first screen, almost as tall as the screen: a machine, a jar, a vending box or your biggest product. Put it on the right. Headline, one short line and two buttons go on the left.
- Below them, three capsules in a row. Roll each one to its own angle, between 20 degrees left and 20 degrees right. Labels tilt 2 or 3 degrees and stay readable.
- Further down, let capsules of different sizes sit on the wet ground, each with its label and one line of text. Links and the form come last, on a slip of paper.

## 6. Depth
Two lights: warm orange lanterns from the left, cool blue from the right. Shiny things get a white highlight at the top left. Objects on the ground leave a blurred, darker reflection below them. Shadows are navy, never grey.

## 7. Motion
- At rest, nothing moves except one ring of light around the thing to press.
- On press: the tall object squashes for 0.4 seconds, one capsule rolls out, wobbles twice, cracks open, and the product pops out a little too big, then settles. The whole thing takes under 2 seconds.
- On hover or tap, a capsule wobbles once (0.7 seconds). The others stay still.
- Move only transform and opacity. For prefers-reduced-motion, show the product straight away.

## 8. Words
- Talk like a kid pulling someone's sleeve. About four words for the headline, then one rule of the game.
- Give each product a name and one odd fact.
- Never use: unlock, curated, seamless, discover, experience.
- Good: "Go on. Turn it." Bad: "Unlock the future of collectibles."
- The good one belongs to the toy shop. Write a new line that only this shop could say.

## 9. Do and don't
- Do hide one thing. A capsule that hasn't been opened yet is more fun than a full list.
- Do say what people will pay and what they will get before they order. The surprise is for fun, never for the price. If they are not buying a random item, let the machine suggest one and let them choose.
- Don't use glass panels, thin outlines, stock icons or fade-up on scroll.
- Don't add a second typeface.

## 10. Phone
Headline first and centred, 13 to 15% of the screen width. Then the short line, the two buttons, the three capsules, then the tall object in the middle at about 40% of the screen height. Buttons are at least 44px tall. Tap replaces hover.

## Prompt to start with
Read DESIGN.md first. Build a one-page website for [what you sell] in that style. Replace the toys with my products, and keep my links and forms working.