# Building Software Products for the Agentic Age

[![Build and Deploy Presentation](https://github.com/IndrajeetPatil/software-for-agentic-age/actions/workflows/build-presentation.yaml/badge.svg)](https://github.com/IndrajeetPatil/software-for-agentic-age/actions/workflows/build-presentation.yaml)

This presentation covers what it takes for software products and websites to work well with AI agents:

- **Products agents can operate**: agent-friendly CLIs, stateless MCP servers (spec 2026-07-28), and how vendors expose both interfaces.
- **Software packages agents can learn to use**: on-demand skills, `llms.txt`, Markdown docs, and Context7 indexing.
- **Websites agents can read**: choosing whether to take part; robots.txt and Content Signals; `llms.txt` and Markdown for agents; structured data and trust signals; and WebMCP and agent-ready UI components, with a side-by-side video of two agents on a live site and a [ui-sdk rebuild](https://github.com/IndrajeetPatil/zeiss-ui-sdk), all on top of the SEO and accessibility basics that still matter.
- **Measuring readiness** with Cloudflare's [Is It Agent Ready?](https://isitagentready.com/) and Vercel's [Is Agentic](https://is-agentic.com/).

The slides are available here:<br>
<https://www.indrapatil.com/software-for-agentic-age/>

<img src="media/social-media-card.webp" alt="Title slide: Building Software Products for the Agentic Age" width="600"/>

## Design

The visual design is inspired by [loot-drop.io](https://www.loot-drop.io/): a saturated yellow canvas, heavy ink outlines, hard offset shadows, tilted cards, and Space Grotesk / Space Mono type.
Colours and fonts are defined once in [`_brand.yml`](_brand.yml) using Quarto's [brand.yml](https://quarto.org/docs/authoring/brand.html) support; [`style.css`](style.css) adds the component shapes.

## Image credits

Third-party images keep their own licences; the [CC0](LICENSE) dedication covers only the original content of this repository.

| Image                                                        | Credit and licence                                                                                                                                                               |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`media/first-web-server.webp`](media/first-web-server.webp) | First web server at CERN by [Coolcaesar](https://commons.wikimedia.org/wiki/File:First_Web_Server.jpg), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), resized |
| [`media/three-ways-in.webp`](media/three-ways-in.webp)       | Original generated illustration; prompt in [`media/diagram-prompts.md`](media/diagram-prompts.md)                                                                             |
| [`media/gh-cli-home.webp`](media/gh-cli-home.webp)           | Screenshot of [cli.github.com](https://cli.github.com/), captured 7 Oct 2026                                                                                                     |
| [`media/context7-uv.webp`](media/context7-uv.webp)           | Screenshot of [context7.com/astral-sh/uv](https://context7.com/astral-sh/uv), captured 7 Oct 2026                                                                                |
| `media/isitagentready-*.webp`                                | Screenshots of Cloudflare's [isitagentready.com](https://isitagentready.com/), captured 7 Oct 2026                                                                               |
| `media/is-agentic-*.webp`                                    | Screenshots of Vercel's [is-agentic.com](https://is-agentic.com/), captured 7 Oct 2026                                                                                           |
| `media/agent-journey-*`                                      | Screen recording of [zeiss.com](https://www.zeiss.com/) and a [ui-sdk rebuild](https://github.com/IndrajeetPatil/zeiss-ui-sdk), recorded 20 Nov 2026                             |
| [`mermaid-icons.html`](mermaid-icons.html)                   | Claude, Claude Code, Figma, React, and Tailwind CSS logos from [SVG Logos](https://github.com/gilbarbara/logos) by Gil Barbara, [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

Screenshots, recordings, and logos are used for commentary and remain the property of their owners; logos are trademarks of their owners.

## Development

This project uses Python 3.15 (see `.python-version`) with [uv](https://docs.astral.sh/uv/) for dependency management, [Quarto](https://quarto.org/) for rendering slides, and [just](https://github.com/casey/just) as a command runner.

### Prerequisites

```bash
# Install just (macOS)
brew install just
```

### Setup

```bash
just install
```

### Just Commands

```bash
just help     # Show all available commands
just install  # Install Python dependencies and Quarto extensions
just update   # Update Python dependencies
just render   # Render slides to HTML
just preview  # Start a live preview with auto-reload
just open     # Alias for preview (live-reload dev server over localhost)
just clean    # Remove generated files and caches
just check    # Check the Quarto and Python setup
just          # Install dependencies and start live-reload preview
```

### Accessibility

`just install` and the shared CI workflow install the latest
[`quarto-revealjs-a11y`](https://github.com/mcanouil/quarto-revealjs-a11y) directly
from upstream with `quarto add mcanouil/quarto-revealjs-a11y --no-prompt`.
The extension handles browser zoom, slide isolation, focus indicators, link
underlines, reduced motion, and screen-reader announcements. Run `just install`
again after `just clean`, which removes installed extensions.

The `accessibility.html` helper handles scrollable code, slide-menu focus,
and vertical-slide semantics. The extension's slide-menu patch and accessibility
settings panel are disabled because they introduce ARIA and contrast failures.

Use `just axe` to preview with the accessibility report. Check slides, fragments,
and the menu in presentation and scroll views; the initial report does
not exercise every state. Normal builds omit the axe checker.

### Read aloud

Requires Quarto 1.11.9 or newer. `just install` installs the [Read Aloud extension](https://github.com/IndrajeetPatil/quarto-read-aloud). Select the speaker icon to hear the current slide’s notes, or the stop icon to cancel. Changing slides also stops speech. Voice availability depends on your browser and operating system.

## Feedback

Feedback and suggestions are welcome in [the issue tracker](https://github.com/IndrajeetPatil/software-for-agentic-age/issues).
