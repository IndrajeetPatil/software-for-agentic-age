# Illustration prompts

Prompts for original raster illustrations in the presentation. Each image's generation and conversion details appear with its prompt.

## Slide: `cli-or-mcp.webp`

Generated and revised twice with the built-in image generation tool on 1 December 2026, then converted to WebP with `cwebp -q 90 -m 6`.

Alt text: A yellow CLI route links a developer's terminal and credentials to a software tool. A green MCP route connects an agent through a shared server with per-user identities and governance.

```text
Use case: infographic-diagram
Asset type: wide raster illustration for a Quarto RevealJS presentation slide.
Primary request: illustrate the choice between a command-line interface and MCP as two ways an AI agent can reach software capabilities.
Scene/backdrop: flat warm paper #FAFAF5, wide landscape composition with generous margins.
Subject: one AI agent on the right, two distinct access paths leading to the same software capability: on the left a developer terminal connected directly with a key; in the middle a governed tool connection routed through a host, with a user identity token and a small audit ledger. Make the direct CLI path feel local and hands-on; make the MCP path feel centrally governed and suitable for multiple users. Clear arrows and distinct routes, no overlap.
Style/medium: crisp, minimal neo-brutalist editorial illustration; heavy #0A0A0A outlines, hard black offset shadows, flat geometric forms, slightly tilted paper cards, simple legible symbols. Match a polished presentation graphic.
Color palette: paper #FAFAF5, cream #F5F5F0, ink #0A0A0A, yellow #FFD600, green #00C853, restrained pink #FF4081.
Composition/framing: approximately 16:9 horizontal; balanced visual weight, clear separation between both paths, objects large enough to read when projected.
Constraints: no words, letters, numbers, logos, gradients, texture, 3D, photorealism, decorative clutter, or frame. Keep every object and shadow fully in frame.
```

Revision prompt, applied to the generated illustration:

```text
Preserve the current illustration, composition, characters, routes, symbols, palette, and neo-brutalist drawing style. Make the two access routes self-explanatory by adding concise, crisp labels. On the upper yellow terminal route, add the label "CLI" with the smaller annotation "local · developer credentials". On the lower green shared-server route, add the label "MCP" with the smaller annotation "governed · per-user access". Place each label on a small flat paper plaque with a heavy black outline and crisp hard offset shadow, aligned near its corresponding route in clear open space; label text must be correctly spelled, high contrast, and large enough to read when projected. Keep labels separate from, and never touching, the existing illustrations and arrows. Use bold clean sans-serif lettering, ink #0A0A0A on warm paper #FAFAF5, with restrained yellow/green accents matching the corresponding paths. Only add the two specified labeled plaques; do not alter or remove existing objects, arrows, people, robot, symbols, colours, or path directions. No other words, logos, frame, gradients, texture, or photorealism. Keep everything fully in frame.
```

Label-plaque revision prompt, applied to the labelled illustration:

```text
Preserve the attached illustration exactly: composition, characters, robot, routes, arrows, key, server, ID badge, wrench hexagon, three users, audit book, gear card, palette, heavy #0A0A0A outlines, hard black offset shadows, and flat neo-brutalist drawing style. Change only the two label plaques. Remove the coloured vertical bar on the left edge of each plaque so every plaque is a plain warm-paper (#FAFAF5) rectangle with a uniform 3px-style heavy black outline on all four sides and a hard black offset shadow; no coloured edges, stripes, accent bars, glows, or coloured borders. Keep the exact text, spelling, and hierarchy: large bold "CLI" with smaller "local · developer credentials"; large bold "MCP" with smaller "governed · per-user access". Ink #0A0A0A bold sans-serif lettering, high contrast, legible when projected. No other words, logos, gradients, texture, photorealism, or frame. Keep everything fully in frame.
```

## Same product, new user: `product-user-paths.webp`

```text
Use case: infographic-diagram
Asset type: wide raster diagram for a Quarto RevealJS presentation.
Primary request: recreate this exact two-row flowchart in the project's neo-brutalist brand. Diagram only, no slide title.
Scene/backdrop: flat solid paper #FAFAF5, clean generous margins, wide landscape canvas approximately 2.6:1.
Style: crisp flat graphic, heavy #0A0A0A ink outlines, hard black shadows offset down and right, very slight card tilts, Space Grotesk-style bold sans-serif labels and Space Mono-style small labels. No gradients, texture, 3D or decorative clutter.
Palette: paper #FAFAF5, cream #F5F5F0, ink #0A0A0A, pink #FF4081, yellow #FFD600, green #00C853.
Composition: two horizontal rows with clear left-to-right arrows. Both rows start at the same left edge and end with matching green product cards aligned at the same right edge. Top row has three nodes: white rounded Human card -> cream GUI card -> green Your product card. Bottom row has four nodes: white rounded Human card -> pink AI agent card -> yellow Text interfaces card -> green Your product card. Adjust widths to leave clear arrow space; bottom labels stay legible. Thick black single-headed arrows point right, never cross labels or touch text.
Text (verbatim): top row "Human"; "GUI" with subtitle "buttons, forms, pages"; "Your product". Bottom row "Human"; "AI agent"; "Text interfaces" with subtitle "CLI, MCP, API, Markdown"; "Your product".
Constraints: preserve all six forward connections, exactly seven nodes, all text exact and large enough for a presentation. No extra captions, icons, row labels, source, watermark or frame. Leave only modest outer margins. Entire diagram in frame.
```

## Slide: `three-ways-in.webp`

Generated with the built-in image generation tool on 28 November 2026, then converted to WebP with `cwebp -q 90 -m 6`.

```text
Create a wide landscape editorial illustration for a presentation slide, following a neo-brutalist visual system. Flat warm paper background (#FAFAF5); heavy black ink outlines (#0A0A0A); hard, crisp black offset shadows; bright yellow (#FFD600), vivid green (#00C853), and pink (#FF4081) accents; simple geometric shapes; bold, clean forms; generous negative space; slightly tilted paper cards, no gradients, no texture, no 3D, no photorealism. Scene: one shared software product represented by a large central black-outlined yellow hub, with three distinct pathways connecting to it from three small interface stations arranged clearly across the top: (1) a clean HTTP request/document symbol, (2) a terminal prompt symbol, (3) linked nodes representing a tool server. From the hub, one clear arrow leads to a small AI agent symbol on the right, with a tiny person icon behind it to imply delegated use. Make every path visually distinct, balanced and easy to parse at a glance, avoid overlapping shapes, keep substantial spacing between every outlined object and its hard shadow. Do not include any words, letters, numbers, logos, frames, badges, or captions. All objects fully inside the image.
```
