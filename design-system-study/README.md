# A design system study: tokens to a car screen

An unofficial study. Not affiliated with, endorsed by or made with anything from Porsche AG.

I read how the [Porsche Design System](https://designsystem.porsche.com) is put together and rebuilt the ideas from scratch: a small set of semantic tokens, a few components that only use those tokens, and one car screen built from the components. Day and night is one switch on the tokens, nothing else changes.

## Why not use the package

The Porsche Design System's code is Apache 2.0, but its fonts, icons and crest are covered by a separate assets licence. That licence allows them only for Porsche's own sites and apps, and it bans external apps that look like Porsche's. A public study that imports the package would break it. So this folder uses no Porsche code, font, icon, crest or colour values. It sets its own type, tokens and look.

## What I took from it

- **Semantic tokens, not raw colours.** Components ask for `--surface`, `--ink` or `--accent`, never a hex.
- **One theme switch.** Light and dark are two sets of the same names. Components don't know which is on.
- **State is part of the component.** Every component has its states (rest, hover, focus, disabled) defined once.
- **Spacing on one scale.** 4, 8, 16, 24, 40. Nothing else.

## Run it

Open `index.html`. No libraries, no build step. All numbers are sample data. Made with Claude Code.
