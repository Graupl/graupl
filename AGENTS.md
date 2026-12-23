# Project instructions

This repository owns the Graupl distribution, Sass forwarding entries, documentation, demo, and package smoke test.

Read and follow the [shared Graupl project instructions](https://github.com/Graupl/core/blob/1.x/AGENTS.md) before planning, implementing, or reviewing changes. Read `../core/AGENTS.md` when a sibling Graupl Core checkout is available, otherwise use the linked file. Those instructions also require reading Accessible Ecosystem Core's shared instructions.

Read the [contribution guidelines](.github/CONTRIBUTING.md), [AI contribution policy](.github/AI_CONTRIBUTIONS.md), and [accessibility policy](.github/ACCESSIBILITY.md). Use [Unslop](skills/unslop/SKILL.md) for documentation, comments, and explanations.

## Documentation site

- Use existing Graupl Sass values and the shared docs stylesheet for example layouts. Keep example controls inside LiveExample and place them before long previews when readers need them to use the example.
- Put default sample copy in `docs/example-copy/default.js`. The docs currently load theme overrides from `docs/example-copy/<theme>/exampleCopy.js`. Theme catalogs use a default export with the keys they override. Keep sample markup in the example and look up individual values inside computed source code. Use `exampleCopy.html("button.label")` for text inserted into HTML and `exampleCopy.get(key)` for raw values, such as image paths passed to `withBase`. Each missing override uses the default copy. Use `exampleCopy.setTheme(theme)` when the active site theme changes.
- Follow the [Accordion JavaScript customization example](docs/components/accordion.md#javascript-customization) for component options. Use LiveExample directly and build the HTML with `computed()` from the form values. Show the component's `data-graupl-*-options` attribute in the markup. Start the controls at the component defaults, explain each setting and its default beneath its control, and restore the form and preview on Reset.
- Use the constructor in live previews that need to own and dispose of their instances. Show the generator in the public Initialization snippet. Keep JavaScript customization near setup and put the generator and constructor references after the styling tables.
- Initialize interactive live examples after mount.
- When documenting a container-width fallback, give it a dedicated preview if it would be hard to see alongside other layout options. Look at existing demos in [index.html](index.html) for working markup. Let readers change the container width and use the actual container query to show the layout change.
- When previews override defaults, put a VitePress note immediately before the first preview it applies to. Explain which defaults the previews override and why.
- When a demo uses the docs site's own layout, explain what readers can see there that the scaled preview cannot show.

## Distribution checks

- Work from the repository root on the `1.x` development branch unless the task selects another branch. Graupl ships the framework distribution using the standalone Graupl Core package.
- The distribution smoke test is in `scripts/test-package.js`. Component tests and screenshot baselines live in [Graupl Core](https://github.com/Graupl/core).
- Rebuild the distribution after updating its Core dependency.
- Community pages in `docs/community/` include repository policies. Update the policy source under `.github/` and check the documentation build. Keep agent instructions, Unslop, and GitHub submission templates in the repository.
