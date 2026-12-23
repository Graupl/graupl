<script setup>
  import { computed } from "vue";
  import exampleCopy from "../vue-components/exampleCopy.js";
  import LiveExample from "../vue-components/LiveExample.vue";

  const examplePagination = computed(() => `
<nav aria-label="${exampleCopy.html("pagination.label")}">
  <ul class="pagination">
    <li class="pagination-item"><a class="pagination-link" href="?page=1" aria-label="Page 1">1</a></li>
    <li class="pagination-item"><a class="pagination-link" href="?page=2" aria-label="Page 2" aria-current="page">2</a></li>
    <li class="pagination-item"><a class="pagination-link" href="?page=3" aria-label="Page 3">3</a></li>
  </ul>
</nav>
  `);

  const exampleDirectionLinks = computed(() => `
<nav aria-label="${exampleCopy.html("pagination.firstPage")}">
  <ul class="pagination">
    <li class="pagination-item"><a class="pagination-link" role="link" aria-disabled="true">First</a></li>
    <li class="pagination-item"><a class="pagination-link" role="link" aria-disabled="true">Previous</a></li>
    <li class="pagination-item"><a class="pagination-link" href="?page=1" aria-label="Page 1" aria-current="page">1</a></li>
    <li class="pagination-item"><a class="pagination-link" href="?page=2" aria-label="Page 2">2</a></li>
    <li class="pagination-item"><a class="pagination-link" href="?page=3" aria-label="Page 3">3</a></li>
    <li class="pagination-item"><a class="pagination-link" href="?page=2" rel="next">Next</a></li>
    <li class="pagination-item"><a class="pagination-link" href="?page=3">Last</a></li>
  </ul>
</nav>
  `);

  const exampleSkippedPages = computed(() => `
<nav aria-label="${exampleCopy.html("pagination.skippedPages")}">
  <ul class="pagination">
    <li class="pagination-item"><a class="pagination-link" href="?page=1">First</a></li>
    <li class="pagination-item"><a class="pagination-link" href="?page=5" rel="prev">Previous</a></li>
    <li class="pagination-item pagination-ellipsis">
      <span aria-hidden="true">…</span>
      <span class="pagination-ellipsis-label">Pages 1 to 4 omitted</span>
    </li>
    <li class="pagination-item"><a class="pagination-link" href="?page=5" aria-label="Page 5">5</a></li>
    <li class="pagination-item"><a class="pagination-link" href="?page=6" aria-label="Page 6" aria-current="page">6</a></li>
    <li class="pagination-item"><a class="pagination-link" href="?page=7" aria-label="Page 7">7</a></li>
    <li class="pagination-item pagination-ellipsis">
      <span aria-hidden="true">…</span>
      <span class="pagination-ellipsis-label">Pages 8 to 12 omitted</span>
    </li>
    <li class="pagination-item"><a class="pagination-link" href="?page=7" rel="next">Next</a></li>
    <li class="pagination-item"><a class="pagination-link" href="?page=12">Last</a></li>
  </ul>
</nav>
  `);
</script>

# Pagination

The pagination component provides a set of classes to style links that navigate between pages of results or content.

## Base classes

Use `.pagination` on an unordered list inside a labelled navigation landmark. Add `.pagination-item` to each list item and `.pagination-link` to each link. Give each numbered link an accessible name, such as `aria-label="Page 1"`, and set `aria-current="page"` on the current page's link.

The pagination items wrap if there isn't enough room.

<live-example :source-code="examplePagination" />

## Direction links

Use `.pagination-link` for links to the first, previous, next, and last pages as needed. Use [disabled links](../base/link.md#states) for unavailable destinations. Leave out the `href` attribute and add `role="link"` and `aria-disabled="true"`.

<live-example :source-code="exampleDirectionLinks" />

## Skipped pages

Add `.pagination-ellipsis` alongside `.pagination-item` to indicate skipped pages. Set `aria-hidden="true"` on the ellipsis and use `.pagination-ellipsis-label` to provide a visually hidden label describing the skipped range.

<live-example :source-code="exampleSkippedPages" />

## Variants

By default, there are no variants available for pagination.

If you are [compiling your own version of Graupl](../compiling-graupl.md), you can set the pagination module's `$themeable` variable to `true` to generate the `.primary`, `.secondary`, and `.tertiary` variants. Add the variant class alongside `.pagination`.

## Installation

### Stylesheets

The full `graupl.css` stylesheet includes these styles. To load them separately, use one of the options below.

::: code-group

```html [Local]
<link rel="stylesheet" href="./dist/css/component/pagination.css">
```

```html [CDN]
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@graupl/core@1.0.0-rc.0/dist/css/component/pagination.css">
```

```scss [Sass]
@use "pkg:@graupl/core/component/pagination.scss";
```

:::

## Custom Properties

The following custom properties can be used to customize the pagination component:

| Property                                                      | Description                                                         | Default Value                                                                                                                                                                                                                 |
| ------------------------------------------------------------- | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--graupl-pagination-justify-content`                         | The horizontal alignment of the pagination items.                   | `center`                                                                                                                                                                                                                      |
| `--graupl-pagination-margin-x`                                | The horizontal margin of the pagination list.                       | `var(--graupl-spacer-0)`                                                                                                                                                                                                      |
| `--graupl-pagination-margin-y`                                | The vertical margin of the pagination list.                         | `var(--graupl-spacer-0)`                                                                                                                                                                                                      |
| `--graupl-pagination-margin`                                  | The margin of the pagination list.                                  | `var(--graupl-pagination-margin-y) var(--graupl-pagination-margin-x)`                                                                                                                                                         |
| `--graupl-pagination-padding-x`                               | The horizontal padding of the pagination list.                      | `var(--graupl-spacer-0)`                                                                                                                                                                                                      |
| `--graupl-pagination-padding-y`                               | The vertical padding of the pagination list.                        | `var(--graupl-spacer-0)`                                                                                                                                                                                                      |
| `--graupl-pagination-padding`                                 | The padding of the pagination list.                                 | `var(--graupl-pagination-padding-y) var(--graupl-pagination-padding-x)`                                                                                                                                                       |
| `--graupl-pagination-column-gap`                              | The column gap of the pagination list.                              | `var(--graupl-spacer-2)`                                                                                                                                                                                                      |
| `--graupl-pagination-row-gap`                                 | The row gap of the pagination list.                                 | `var(--graupl-spacer-2)`                                                                                                                                                                                                      |
| `--graupl-pagination-gap`                                     | The gap of the pagination list.                                     | `var(--graupl-pagination-row-gap) var(--graupl-pagination-column-gap)`                                                                                                                                                        |
| `--graupl-pagination-link-padding-x`                          | The horizontal padding of pagination links and ellipses.            | `var(--graupl-button-padding-x)`                                                                                                                                                                                              |
| `--graupl-pagination-link-padding-y`                          | The vertical padding of pagination links and ellipses.              | `var(--graupl-button-padding-y)`                                                                                                                                                                                              |
| `--graupl-pagination-link-padding`                            | The padding of pagination links and ellipses.                       | `var(--graupl-pagination-link-padding-y) var(--graupl-pagination-link-padding-x)`                                                                                                                                             |
| `--graupl-pagination-link-border-top-width`                   | The top border width of a pagination link.                          | `var(--graupl-button-border-top-width)`                                                                                                                                                                                       |
| `--graupl-pagination-link-border-right-width`                 | The right border width of a pagination link.                        | `var(--graupl-button-border-right-width)`                                                                                                                                                                                     |
| `--graupl-pagination-link-border-bottom-width`                | The bottom border width of a pagination link.                       | `var(--graupl-button-border-bottom-width)`                                                                                                                                                                                    |
| `--graupl-pagination-link-border-left-width`                  | The left border width of a pagination link.                         | `var(--graupl-button-border-left-width)`                                                                                                                                                                                      |
| `--graupl-pagination-link-border-width`                       | The border width of a pagination link.                              | `var(--graupl-pagination-link-border-top-width) var(--graupl-pagination-link-border-right-width) var(--graupl-pagination-link-border-bottom-width) var(--graupl-pagination-link-border-left-width)`                           |
| `--graupl-pagination-link-border-top-style`                   | The top border style of a pagination link.                          | `var(--graupl-button-border-top-style)`                                                                                                                                                                                       |
| `--graupl-pagination-link-border-right-style`                 | The right border style of a pagination link.                        | `var(--graupl-button-border-right-style)`                                                                                                                                                                                     |
| `--graupl-pagination-link-border-bottom-style`                | The bottom border style of a pagination link.                       | `var(--graupl-button-border-bottom-style)`                                                                                                                                                                                    |
| `--graupl-pagination-link-border-left-style`                  | The left border style of a pagination link.                         | `var(--graupl-button-border-left-style)`                                                                                                                                                                                      |
| `--graupl-pagination-link-border-style`                       | The border style of a pagination link.                              | `var(--graupl-pagination-link-border-top-style) var(--graupl-pagination-link-border-right-style) var(--graupl-pagination-link-border-bottom-style) var(--graupl-pagination-link-border-left-style)`                           |
| `--graupl-pagination-link-border-top-left-radius`             | The top left border radius of a pagination link.                    | `var(--graupl-button-border-top-left-radius)`                                                                                                                                                                                 |
| `--graupl-pagination-link-border-top-right-radius`            | The top right border radius of a pagination link.                   | `var(--graupl-button-border-top-right-radius)`                                                                                                                                                                                |
| `--graupl-pagination-link-border-bottom-right-radius`         | The bottom right border radius of a pagination link.                | `var(--graupl-button-border-bottom-right-radius)`                                                                                                                                                                             |
| `--graupl-pagination-link-border-bottom-left-radius`          | The bottom left border radius of a pagination link.                 | `var(--graupl-button-border-bottom-left-radius)`                                                                                                                                                                              |
| `--graupl-pagination-link-border-radius`                      | The border radius of a pagination link.                             | `var(--graupl-pagination-link-border-top-left-radius) var(--graupl-pagination-link-border-top-right-radius) var(--graupl-pagination-link-border-bottom-right-radius) var(--graupl-pagination-link-border-bottom-left-radius)` |
| `--graupl-pagination-link-transform`                          | The transform of a pagination link.                                 | `none`                                                                                                                                                                                                                        |
| `--graupl-pagination-link-visited-transform`                  | The transform of a visited pagination link.                         | `var(--graupl-pagination-link-transform)`                                                                                                                                                                                     |
| `--graupl-pagination-link-focus-transform`                    | The transform of a focused pagination link.                         | `var(--graupl-pagination-link-transform)`                                                                                                                                                                                     |
| `--graupl-pagination-link-hover-transform`                    | The transform of a hovered pagination link.                         | `var(--graupl-pagination-link-transform)`                                                                                                                                                                                     |
| `--graupl-pagination-link-active-transform`                   | The transform of an active pagination link.                         | `scale(0.95)`                                                                                                                                                                                                                 |
| `--graupl-pagination-link-disabled-transform`                 | The transform of a disabled pagination link.                        | `none`                                                                                                                                                                                                                        |
| `--graupl-pagination-link-transition`                         | The transition of a pagination link.                                | `var(--graupl-button-transition)`                                                                                                                                                                                             |
| `--graupl-pagination-link-transition-reduced-motion`          | The transition of a pagination link when reduced motion is enabled. | `var(--graupl-button-transition-reduced-motion)`                                                                                                                                                                              |
| `--graupl-pagination-link-current-font-weight`                | The font weight of the current page link.                           | `var(--graupl-font-weight-bold)`                                                                                                                                                                                              |
| `--graupl-pagination-link-text-decoration`                    | The text decoration of a pagination link.                           | `none`                                                                                                                                                                                                                        |
| `--graupl-pagination-link-visited-text-decoration`            | The text decoration of a visited pagination link.                   | `var(--graupl-pagination-link-text-decoration)`                                                                                                                                                                               |
| `--graupl-pagination-link-focus-text-decoration`              | The text decoration of a focused pagination link.                   | `var(--graupl-pagination-link-text-decoration)`                                                                                                                                                                               |
| `--graupl-pagination-link-hover-text-decoration`              | The text decoration of a hovered pagination link.                   | `none`                                                                                                                                                                                                                        |
| `--graupl-pagination-link-active-text-decoration`             | The text decoration of an active pagination link.                   | `var(--graupl-pagination-link-hover-text-decoration)`                                                                                                                                                                         |
| `--graupl-pagination-link-current-text-decoration`            | The text decoration of the current page link.                       | `underline`                                                                                                                                                                                                                   |
| `--graupl-pagination-link-disabled-text-decoration`           | The text decoration of a disabled pagination link.                  | `none`                                                                                                                                                                                                                        |
| `--graupl-pagination-link-text-decoration-thickness`          | The text decoration thickness of a pagination link.                 | `var(--graupl-border-width)`                                                                                                                                                                                                  |
| `--graupl-pagination-link-visited-text-decoration-thickness`  | The text decoration thickness of a visited pagination link.         | `var(--graupl-pagination-link-text-decoration-thickness)`                                                                                                                                                                     |
| `--graupl-pagination-link-focus-text-decoration-thickness`    | The text decoration thickness of a focused pagination link.         | `var(--graupl-pagination-link-text-decoration-thickness)`                                                                                                                                                                     |
| `--graupl-pagination-link-hover-text-decoration-thickness`    | The text decoration thickness of a hovered pagination link.         | `var(--graupl-border-width)`                                                                                                                                                                                                  |
| `--graupl-pagination-link-active-text-decoration-thickness`   | The text decoration thickness of an active pagination link.         | `var(--graupl-pagination-link-hover-text-decoration-thickness)`                                                                                                                                                               |
| `--graupl-pagination-link-current-text-decoration-thickness`  | The text decoration thickness of the current page link.             | `var(--graupl-pagination-link-text-decoration-thickness)`                                                                                                                                                                     |
| `--graupl-pagination-link-disabled-text-decoration-thickness` | The text decoration thickness of a disabled pagination link.        | `var(--graupl-border-width)`                                                                                                                                                                                                  |
| `--graupl-pagination-link-text-decoration-style`              | The text decoration style of a pagination link.                     | `solid`                                                                                                                                                                                                                       |
| `--graupl-pagination-link-visited-text-decoration-style`      | The text decoration style of a visited pagination link.             | `var(--graupl-pagination-link-text-decoration-style)`                                                                                                                                                                         |
| `--graupl-pagination-link-focus-text-decoration-style`        | The text decoration style of a focused pagination link.             | `var(--graupl-pagination-link-text-decoration-style)`                                                                                                                                                                         |
| `--graupl-pagination-link-hover-text-decoration-style`        | The text decoration style of a hovered pagination link.             | `solid`                                                                                                                                                                                                                       |
| `--graupl-pagination-link-active-text-decoration-style`       | The text decoration style of an active pagination link.             | `var(--graupl-pagination-link-hover-text-decoration-style)`                                                                                                                                                                   |
| `--graupl-pagination-link-current-text-decoration-style`      | The text decoration style of the current page link.                 | `var(--graupl-pagination-link-text-decoration-style)`                                                                                                                                                                         |
| `--graupl-pagination-link-disabled-text-decoration-style`     | The text decoration style of a disabled pagination link.            | `solid`                                                                                                                                                                                                                       |
| `--graupl-pagination-link-color`                              | The text colour of a pagination link.                               | `var(--graupl-button-color)`                                                                                                                                                                                                  |
| `--graupl-pagination-link-visited-color`                      | The text colour of a visited pagination link.                       | `var(--graupl-pagination-link-color)`                                                                                                                                                                                         |
| `--graupl-pagination-link-focus-color`                        | The text colour of a focused pagination link.                       | `var(--graupl-pagination-link-color)`                                                                                                                                                                                         |
| `--graupl-pagination-link-hover-color`                        | The text colour of a hovered pagination link.                       | `var(--graupl-button-hover-color)`                                                                                                                                                                                            |
| `--graupl-pagination-link-active-color`                       | The text colour of an active pagination link.                       | `var(--graupl-pagination-link-hover-color)`                                                                                                                                                                                   |
| `--graupl-pagination-link-current-color`                      | The text colour of the current page link.                           | `var(--graupl-pagination-link-hover-color)`                                                                                                                                                                                   |
| `--graupl-pagination-link-disabled-color`                     | The text colour of a disabled pagination link.                      | `var(--graupl-button-disabled-color)`                                                                                                                                                                                         |
| `--graupl-pagination-link-background`                         | The background colour of a pagination link.                         | `var(--graupl-button-background)`                                                                                                                                                                                             |
| `--graupl-pagination-link-visited-background`                 | The background colour of a visited pagination link.                 | `var(--graupl-pagination-link-background)`                                                                                                                                                                                    |
| `--graupl-pagination-link-focus-background`                   | The background colour of a focused pagination link.                 | `var(--graupl-pagination-link-background)`                                                                                                                                                                                    |
| `--graupl-pagination-link-hover-background`                   | The background colour of a hovered pagination link.                 | `var(--graupl-button-hover-background)`                                                                                                                                                                                       |
| `--graupl-pagination-link-active-background`                  | The background colour of an active pagination link.                 | `var(--graupl-pagination-link-hover-background)`                                                                                                                                                                              |
| `--graupl-pagination-link-current-background`                 | The background colour of the current page link.                     | `var(--graupl-pagination-link-hover-background)`                                                                                                                                                                              |
| `--graupl-pagination-link-disabled-background`                | The background colour of a disabled pagination link.                | `var(--graupl-button-disabled-background)`                                                                                                                                                                                    |
| `--graupl-pagination-link-border-color`                       | The border colour of a pagination link.                             | `var(--graupl-button-border-color)`                                                                                                                                                                                           |
| `--graupl-pagination-link-visited-border-color`               | The border colour of a visited pagination link.                     | `var(--graupl-pagination-link-border-color)`                                                                                                                                                                                  |
| `--graupl-pagination-link-focus-border-color`                 | The border colour of a focused pagination link.                     | `var(--graupl-pagination-link-border-color)`                                                                                                                                                                                  |
| `--graupl-pagination-link-hover-border-color`                 | The border colour of a hovered pagination link.                     | `var(--graupl-button-hover-border-color)`                                                                                                                                                                                     |
| `--graupl-pagination-link-active-border-color`                | The border colour of an active pagination link.                     | `var(--graupl-pagination-link-hover-border-color)`                                                                                                                                                                            |
| `--graupl-pagination-link-current-border-color`               | The border colour of the current page link.                         | `var(--graupl-pagination-link-hover-border-color)`                                                                                                                                                                            |
| `--graupl-pagination-link-disabled-border-color`              | The border colour of a disabled pagination link.                    | `var(--graupl-button-disabled-border-color)`                                                                                                                                                                                  |
| `--graupl-pagination-link-text-decoration-color`              | The text decoration colour of a pagination link.                    | `var(--graupl-pagination-link-color)`                                                                                                                                                                                         |
| `--graupl-pagination-link-visited-text-decoration-color`      | The text decoration colour of a visited pagination link.            | `var(--graupl-pagination-link-visited-color)`                                                                                                                                                                                 |
| `--graupl-pagination-link-focus-text-decoration-color`        | The text decoration colour of a focused pagination link.            | `var(--graupl-pagination-link-focus-color)`                                                                                                                                                                                   |
| `--graupl-pagination-link-hover-text-decoration-color`        | The text decoration colour of a hovered pagination link.            | `var(--graupl-pagination-link-hover-color)`                                                                                                                                                                                   |
| `--graupl-pagination-link-active-text-decoration-color`       | The text decoration colour of an active pagination link.            | `var(--graupl-pagination-link-active-color)`                                                                                                                                                                                  |
| `--graupl-pagination-link-current-text-decoration-color`      | The text decoration colour of the current page link.                | `var(--graupl-pagination-link-current-color)`                                                                                                                                                                                 |
| `--graupl-pagination-link-disabled-text-decoration-color`     | The text decoration colour of a disabled pagination link.           | `var(--graupl-pagination-link-disabled-color)`                                                                                                                                                                                |

## Sass variables

The following Sass variables can be used to customize the generation of the pagination component:

| Variable                                          | Description                                                                                   | Default Value                                                        |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `$selector-base`                                  | The selector base for the component.                                                          | `"."`                                                                |
| `$modifier-selector-base`                         | The selector base for component modifiers.                                                    | `"."`                                                                |
| `$generate-base-theme-map`                        | Whether to include the default pagination theme mappings.                                     | `true`                                                               |
| `$themeable`                                      | Whether to generate pagination theme variants.                                                | `false`                                                              |
| `$pagination-selector-base`                       | The selector base for the pagination list.                                                    | `"."`                                                                |
| `$pagination-selector`                            | The selector for the pagination list.                                                         | `"pagination"`                                                       |
| `$pagination-theme-selector-base`                 | The selector base for the pagination theme.                                                   | `"."`                                                                |
| `$pagination-theme-selector-prefix`               | The selector prefix for the pagination theme.                                                 | `""`                                                                 |
| `$pagination-item-selector-base`                  | The selector base for pagination items.                                                       | `"."`                                                                |
| `$pagination-item-selector`                       | The selector for pagination items.                                                            | `"pagination-item"`                                                  |
| `$pagination-link-selector-base`                  | The selector base for pagination links.                                                       | `"."`                                                                |
| `$pagination-link-selector`                       | The selector for pagination links.                                                            | `"pagination-link"`                                                  |
| `$pagination-ellipsis-selector-base`              | The selector base for pagination ellipses.                                                    | `"."`                                                                |
| `$pagination-ellipsis-selector`                   | The selector for pagination ellipses.                                                         | `"pagination-ellipsis"`                                              |
| `$pagination-ellipsis-label-selector-base`        | The selector base for visually hidden pagination range labels.                                | `"."`                                                                |
| `$pagination-ellipsis-label-selector`             | The selector for visually hidden pagination range labels.                                     | `"pagination-ellipsis-label"`                                        |
| `$pagination-link-initial-transform`              | The initial transform of a pagination link.                                                   | `none`                                                               |
| `$pagination-link-final-transform`                | The transform of a pagination link while pressed.                                             | `scale(0.95)`                                                        |
| `$pagination-link-disabled-transform`             | The disabled transform of a pagination link.                                                  | `none`                                                               |
| `$pagination-link-initial-text-decoration`        | The text decoration of a pagination link.                                                     | `none`                                                               |
| `$pagination-link-final-text-decoration`          | The text decoration of a hovered pagination link.                                             | `none`                                                               |
| `$pagination-link-disabled-text-decoration`       | The text decoration of a disabled pagination link.                                            | `none`                                                               |
| `$pagination-link-current-text-decoration`        | The text decoration of the current page link.                                                 | `underline`                                                          |
| `$pagination-link-initial-text-decoration-style`  | The text decoration style of a pagination link.                                               | `solid`                                                              |
| `$pagination-link-final-text-decoration-style`    | The text decoration style of a hovered pagination link.                                       | `solid`                                                              |
| `$pagination-link-disabled-text-decoration-style` | The text decoration style of a disabled pagination link.                                      | `solid`                                                              |
| `$pagination-theme-mappings`                      | A map of properties and color shades used to generate all pagination variants.                | `map.merge($-pagination-theme-mappings, $pagination-theme-mappings)` |
| `$pagination-theme-map`                           | A map of all properties, colors, and color shades used to generate all pagination variants.   | `map.deep-merge($-pagination-theme-map, $pagination-theme-map)`      |
