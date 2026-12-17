<script setup>
  import { computed } from "vue";
  import LiveExample from "./vue-components/LiveExample.vue";
  import exampleCopy from "./vue-components/exampleCopy.js";

  const example = computed(() => `<div class="display-flex flex-wrap g-5">
  <section aria-label="${exampleCopy.html("customizing.label")}" style="--graupl-button-border-radius: 2rem; --graupl-button-border-width: 4px;">
    <button type="button" class="button">${exampleCopy.html("customizing.firstButton")}</button>
  </section>
  <button type="button" class="button">${exampleCopy.html("customizing.secondButton")}</button>
</div>`);
</script>

# Customizing Graupl

Most of Graupl's styles, from colors and spacing to borders and displays, can be changed with CSS custom properties. When you set one that Graupl uses, its styles pick up your value and change accordingly.

Each reference page in this documentation site lists the available properties and their defaults.

## Change a button's border

The first button already has rounded corners and a thicker border. Edit the code to change `2rem` to `0` for square corners, or change `4px` to `1px` for a thinner border.

You can also move the custom styles to the surrounding `<div>` to see the change take place on both buttons.

<live-example :source-code="example" />

See the [Button custom properties](./base/button.md#custom-properties) for more options.

## Change an icon's color

If you use [Graupl Icons](https://github.com/Graupl/icons), icons match the text color by default. For example, when a button's text changes color on hover, its icon does too.

To change the icon's color without changing the text, set `--graupl-icon-color` on the element with `.icon`, `.icon-before`, or `.icon-after`.

Set `--graupl-icon-hover-color` to change the icon color on hover. The active state uses the same color unless you set `--graupl-icon-active-color`.

```css
.button.icon-before {
  --graupl-icon-hover-color: light-dark(gold, navy);
}
```

With `.icon-before` or `.icon-after` on the button, hovering anywhere on the button changes the icon color. If the button contains a separate `.icon` element, the hover color applies when the pointer is over that element.

With Graupl's default selectors, `[aria-current="true"]` and `.current` use `--graupl-icon-current-color`. The disabled state takes precedence over other states.

| Property                       | Description                             | Default Value                    |
| ------------------------------ | --------------------------------------- | -------------------------------- |
| `--graupl-icon-color`          | Default icon color.                     | `currentColor`                   |
| `--graupl-icon-visited-color`  | Icon color for visited links.           | `var(--graupl-icon-color)`       |
| `--graupl-icon-focus-color`    | Icon color when focus is visible.       | `var(--graupl-icon-color)`       |
| `--graupl-icon-hover-color`    | Icon color on hover.                    | `var(--graupl-icon-color)`       |
| `--graupl-icon-active-color`   | Icon color while the element is active. | `var(--graupl-icon-hover-color)` |
| `--graupl-icon-selected-color` | Icon color for selected items.          | `var(--graupl-icon-color)`       |
| `--graupl-icon-current-color`  | Icon color for the current item.        | `var(--graupl-icon-color)`       |
| `--graupl-icon-disabled-color` | Icon color for disabled elements.       | `var(--graupl-icon-color)`       |

## Configure Sass

To change Sass defaults or control which styles Graupl generates, see [Compiling Graupl](./compiling-graupl.md).
