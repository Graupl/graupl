<script setup>
import { computed, nextTick, useTemplateRef, watch } from "vue";
import { useData } from "vitepress";
import { isActive } from "vitepress/dist/client/shared.js";
import { normalizeLink } from "vitepress/dist/client/theme-default/support/utils.js";

const props = defineProps({
  sidebar: { type: Array, required: true },
});
const { frontmatter, hash, page } = useData();
const pager = useTemplateRef("pager");

function resolveLink(override, neighbor) {
  if (override === false) return undefined;

  const options = typeof override === "string" ? { text: override } : override;
  const link = options?.link ?? neighbor?.link;
  if (typeof link !== "string" || !link) return undefined;

  return {
    link,
    text: options?.text ?? neighbor?.docFooterText ?? neighbor?.text ?? link,
  };
}

const pages = computed(() => {
  if (page.value.isNotFound) return {};

  const links = props.sidebar.flatMap(({ items }) => items);
  const index = links.findIndex(({ link }) =>
    isActive(page.value.relativePath, link)
  );
  const { prev, next } = frontmatter.value;

  return {
    previous: resolveLink(prev, index > 0 ? links[index - 1] : undefined),
    next: resolveLink(next, index >= 0 ? links[index + 1] : undefined),
  };
});

function findDestination(fragment) {
  const article = document.querySelector(".docs-content-container > main");

  if (fragment) {
    try {
      const section = document.getElementById(
        decodeURIComponent(fragment.slice(1))
      );
      if (article?.contains(section)) return section;
    } catch {
      // A malformed fragment can still lead to the article.
    }
  }

  return article?.querySelector("h1");
}

watch(
  [() => page.value.relativePath, hash],
  async ([relativePath, fragment]) => {
    const focusedLink = document.activeElement;
    if (!pager.value?.contains(focusedLink)) return;

    await nextTick();
    // VitePress scrolls to fragments in an animation frame after rendering.
    await new Promise(requestAnimationFrame);
    if (
      page.value.relativePath !== relativePath ||
      hash.value !== fragment ||
      (document.activeElement !== focusedLink &&
        document.activeElement !== document.body)
    ) {
      return;
    }

    // Preserve the scroll position VitePress chose for the new page.
    const destination = findDestination(fragment);
    const bounds = destination?.getBoundingClientRect();
    if (bounds && bounds.bottom > 0 && bounds.top < window.innerHeight) {
      destination.focus({ preventScroll: true });
    }
  }
);
</script>

<template>
  <nav
    v-if="pages.previous || pages.next"
    ref="pager"
    class="docs-page-navigation"
    aria-label="Previous and next pages"
  >
    <a
      v-if="pages.previous"
      class="button"
      :href="normalizeLink(pages.previous.link)"
      rel="prev"
    >
      <span class="text-sm">Previous page</span>
      <span>{{ pages.previous.text }}</span>
    </a>
    <a
      v-if="pages.next"
      class="button"
      :href="normalizeLink(pages.next.link)"
      rel="next"
    >
      <span class="text-sm">Next page</span>
      <span>{{ pages.next.text }}</span>
    </a>
  </nav>
</template>
