# Figma Community listing

Paste into **Manage skills → figma-specsheet → ⋯ → Publish → Publish to: Community**.

**Name** — `figma-specsheet`

**Tagline** — Spec sheets that don't rot: build, audit and re-audit component docs.

**Category** — Design systems

**Support contact** — https://github.com/alfremiranda/figma-specsheet/issues

**Thumbnail** — `0-thumbnail.png`

**Images, in order** — `1-build.png`, `2-tokens.png`, `3-audit.png`, `4-checks.png`, `5-modes.png`

## Description

Spec sheets get written once, the component changes, and nobody notices. This skill builds the sheet from the live component, so a later run can compare the two and tell you what moved.

Select a component and run:

/figma-specsheet document this component
/figma-specsheet audit this component

WHAT YOU GET
One frame with thirteen sections: header, component, anatomy, modes, variants, sizes, states, tokens, spec, accessibility, content, do and don't, changelog.

WHAT IT CHECKS
• Text contrast for each variant, in light and dark
• Colors, spacing, radius and type with no token behind them
• Missing focus, hover, pressed and disabled states
• States that should be separate properties
• Changes since the sheet was built, and which variants they affect

WHAT IT WON'T DO
• Edit your component. Problems are listed on the sheet, and you decide.
• Overwrite a sheet. Rebuilding archives the old one first.
• Invent facts. What it can't find is marked "not recorded".

GOOD TO KNOW
• Run it in the file where the component lives, not where it's used.
• A build takes about 5 minutes and an audit 1 to 2.
• Dark mode is documented when your variables have one.
• It doesn't measure focus rings drawn as effects, or layers hidden by default. Accessibility and usage notes are written by the agent, so review them.

Free and open source (MIT). A fuller edition for Claude Code is on GitHub: github.com/alfremiranda/figma-specsheet

Example component in the images: Button, from Figma's Simple Design System.
