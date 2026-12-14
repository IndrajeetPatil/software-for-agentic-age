# Building Software Products for the Agentic Age

[![Build and Deploy Presentation](https://github.com/IndrajeetPatil/software-for-agentic-age/actions/workflows/build-presentation-python.yaml/badge.svg)](https://github.com/IndrajeetPatil/software-for-agentic-age/actions/workflows/build-presentation-python.yaml)

This presentation covers what it takes for software products and websites to work well with AI agents:

- **Products agents can operate**: agent-friendly CLIs, stateless MCP servers (spec 2026-07-28), and how vendors expose both interfaces.
- **Software packages agents can learn to use**: on-demand skills, `llms.txt`, Markdown docs, and Context7 indexing.
- **Websites agents can read**: choosing whether to take part; robots.txt and Content Signals; `llms.txt` and Markdown for agents; structured data and trust signals; and WebMCP and agent-ready UI components, with a side-by-side video of two agents on a live site and a [ui-sdk rebuild](https://github.com/IndrajeetPatil/zeiss-ui-sdk), all on top of the SEO, semantic HTML, and accessibility basics that still matter.
- **Measuring readiness** with Cloudflare's [Is It Agent Ready?](https://isitagentready.com/) and Vercel's [Is Agentic](https://is-agentic.com/).

The slides are available here:<br>
<https://www.indrapatil.com/software-for-agentic-age/>

<img src="media/social-media-card.png" alt="Title slide: Building Software Products for the Agentic Age" width="600"/>

## Running locally

Install [uv](https://docs.astral.sh/uv/), [Quarto](https://quarto.org/), and [just](https://github.com/casey/just) (`brew install just` on macOS), then install the dependencies and preview the slides locally:

```bash
just install
just preview
```

## Acknowledgements

The visual design is inspired by [loot-drop.io](https://www.loot-drop.io/): a saturated yellow canvas, heavy ink outlines, hard offset shadows, tilted cards, and Space Grotesk / Space Mono type. Colours and fonts are defined once in [`_brand.yml`](_brand.yml) using Quarto's [brand.yml](https://quarto.org/docs/authoring/brand.html) support; [`style.css`](style.css) adds the component shapes.

### Image credits

| Image                                                  | Credit and licence                                                                                                                                                               |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`media/three-ways-in.webp`](media/three-ways-in.webp) | Original generated illustration; prompt in [`media/diagram-prompts.md`](media/diagram-prompts.md)                                                                                |
| [`media/gh-cli-home.webp`](media/gh-cli-home.webp)     | Screenshot of [cli.github.com](https://cli.github.com/), captured 7 Oct 2026                                                                                                     |
| [`media/context7-uv.webp`](media/context7-uv.webp)     | Screenshot of [context7.com/astral-sh/uv](https://context7.com/astral-sh/uv), captured 7 Oct 2026                                                                                |
| `media/isitagentready-*.webp`                          | Screenshots of Cloudflare's [isitagentready.com](https://isitagentready.com/), captured 7 Oct 2026                                                                               |
| `media/is-agentic-*.webp`                              | Screenshots of Vercel's [is-agentic.com](https://is-agentic.com/), captured 7 Oct 2026                                                                                           |
| `media/agent-journey-*`                                | Screen recording of [zeiss.com](https://www.zeiss.com/) and a [ui-sdk rebuild](https://github.com/IndrajeetPatil/zeiss-ui-sdk), recorded 20 Nov 2026                             |
| [`mermaid-icons.html`](mermaid-icons.html)             | Claude, Claude Code, Figma, React, and Tailwind CSS logos from [SVG Logos](https://github.com/gilbarbara/logos) by Gil Barbara, [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

Screenshots, recordings, and logos are used for commentary and remain the property of their owners; logos are trademarks of their owners.

## Licence

Repository-authored material is released under the [CC0 1.0 Universal](LICENSE) licence. Third-party images, recordings, and logos keep their own licences and terms.

## Feedback

Feedback and suggestions are welcome in [the issue tracker](https://github.com/IndrajeetPatil/software-for-agentic-age/issues).
