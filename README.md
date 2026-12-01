# env — a living application

One fixed link, a page that keeps improving: https://doigtman.github.io/env/

The link given in the application form, https://doigtman.github.io/cantor-trajectory-watermarking/, still works: it redirects here and keeps `?v=<id>`.

Each visit lands at random on one of 7 versions of "env" (the application form as its reader sees it), each through a different filter. Each version is a node; `?v=<id>` opens a given node.

| id | filter | text |
|---|---|---|
| blueprint | blueprint | standard |
| old-print | sepia + grain | standard |
| night-scan | grayscale + scanlines | standard (without the closing belief) |
| more-than-smart | duotone | standard + "why a link" (deadline turned into an advantage) |
| acid | acid (chip: "I've already taken acid ;)") | standard + short note + "all spiritual experiences are interesting…" (leads to a joke, to come) + "Welcome to Self-Evolving Land" sign |
| art-nouveau | Art Nouveau | as more-than-smart + the "more than optimal" oxymoron-pleonasm |
| delacroix | after Delacroix | as art-nouveau |

## Graph

The page is a graph with typed nodes and labelled edges, all in `index.html`:

- `VERSIONS`: the nodes. Each has a `type`, a key of `TYPES`.
- `TYPES`: the kinds of branch. For now: `reader` (the form as its reader sees it), `me` (the form as I see it), `meta` (what the reader thinks I believe they see). All current nodes are `reader`.
- `EDGES`: the arrows, `{from, to, label}`, with a free text label. The page lists the arrows leaving the current node. An edge may later point to nodes that have nothing to do with the application.

To add a node, add it to `VERSIONS` (and its texts); to add an arrow, add it to `EDGES`. Author: Jean Camille d'Ornano.
